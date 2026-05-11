# 09 — Payment Integration (Stripe)

Stripe Checkout ile **tek seferlik ödeme**. Subscription DEĞİL — kullanıcı paket alır, süresi DB'de takip edilir.

## Neden Stripe Subscription Değil?

| Senaryo | Subscription | One-time + DB |
|---|---|---|
| Otomatik yenileme | ✓ | ✗ |
| Kullanıcı kontrolü | Düşük | Yüksek |
| Webhook karmaşıklığı | Yüksek (10+ event) | Düşük (2 event) |
| İade yönetimi | Karmaşık | Basit |
| Fiyat değiştirme | Mevcut etkilenir | Sadece yeni satış |
| **Bizim senaryomuz** | ❌ | ✅ |

## Ödeme Akışı

```
1. /panel/kop → "Välj Standard" tıkla
2. Server Action: createCheckoutSession(packageId)
   - Stripe Checkout Session (mode: "payment")
   - metadata: { userId, packageId, paymentId }
3. Kullanıcı Stripe'a redirect
4. Ödeme yapar
5. STRIPE WEBHOOK: POST /api/webhooks/stripe
   - Event: checkout.session.completed
   - İmza doğrula
   - Payment → COMPLETED
   - AccessPeriod oluştur (expiresAt = now + durationDays)
   - Email gönder (Resend)
   - Audit log
6. Kullanıcı /panel/kop/lyckades?session_id=... → başarı sayfası
```

## Kod Yapısı

### Stripe Client

```typescript
// src/lib/stripe.ts
import Stripe from "stripe";

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: "2024-12-18.acacia",
  typescript: true,
});
```

### Checkout Session

```typescript
// src/server/actions/payment.ts
"use server";

export async function createCheckoutSession(packageId: string) {
  const session = await auth();
  if (!session?.user) return { error: "Du måste vara inloggad" };

  const pkg = await db.package.findUnique({ where: { id: packageId } });
  if (!pkg || !pkg.isActive) return { error: "Paketet är inte tillgängligt" };

  // Pending Payment kaydı
  const payment = await db.payment.create({
    data: {
      userId: session.user.id,
      packageId: pkg.id,
      amountSEK: pkg.priceSEK,
      currency: "SEK",
      status: "PENDING",
    },
  });

  const checkoutSession = await stripe.checkout.sessions.create({
    mode: "payment",
    payment_method_types: ["card"],
    line_items: [
      {
        price_data: {
          currency: "sek",
          product_data: {
            name: pkg.name,
            description: pkg.description,
          },
          unit_amount: pkg.priceSEK, // 29900 = 299 SEK
        },
        quantity: 1,
      },
    ],
    customer_email: session.user.email!,
    metadata: {
      userId: session.user.id,
      packageId: pkg.id,
      paymentId: payment.id,
    },
    success_url: `${process.env.NEXTAUTH_URL}/panel/kop/lyckades?session_id={CHECKOUT_SESSION_ID}`,
    cancel_url: `${process.env.NEXTAUTH_URL}/panel/kop/avbruten`,
    locale: "sv",
  });

  await db.payment.update({
    where: { id: payment.id },
    data: { stripeSessionId: checkoutSession.id },
  });

  return { url: checkoutSession.url };
}
```

### Webhook Handler

```typescript
// src/app/api/webhooks/stripe/route.ts
import { NextRequest, NextResponse } from "next/server";
import Stripe from "stripe";

export async function POST(req: NextRequest) {
  const body = await req.text();
  const signature = req.headers.get("stripe-signature");

  if (!signature) return NextResponse.json({ error: "No signature" }, { status: 400 });

  let event: Stripe.Event;
  try {
    event = stripe.webhooks.constructEvent(body, signature, process.env.STRIPE_WEBHOOK_SECRET!);
  } catch (err) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  // Idempotency: aynı event tekrar gelirse atla
  const exists = await db.auditLog.findFirst({
    where: {
      action: "STRIPE_WEBHOOK",
      metadata: { path: ["eventId"], equals: event.id },
    },
  });
  if (exists) return NextResponse.json({ received: true, duplicate: true });

  try {
    switch (event.type) {
      case "checkout.session.completed":
        await handleCheckoutCompleted(event.data.object as Stripe.Checkout.Session);
        break;
      case "charge.refunded":
        await handleRefund(event.data.object as Stripe.Charge);
        break;
    }

    await db.auditLog.create({
      data: {
        action: "STRIPE_WEBHOOK",
        metadata: { eventId: event.id, eventType: event.type },
      },
    });

    return NextResponse.json({ received: true });
  } catch (error) {
    console.error("Webhook error:", error);
    return NextResponse.json({ error: "Handler error" }, { status: 500 });
  }
}

async function handleCheckoutCompleted(session: Stripe.Checkout.Session) {
  const { userId, packageId, paymentId } = session.metadata!;
  if (!userId || !packageId || !paymentId) throw new Error("Missing metadata");

  const pkg = await db.package.findUnique({ where: { id: packageId } });
  if (!pkg) throw new Error("AccessPlan not found");

  // Mevcut aktif pass varsa, üzerine ekle
  const existingPass = await db.accessPass.findFirst({
    where: {
      userId,
      status: "ACTIVE",
      expiresAt: { gt: new Date() },
    },
    orderBy: { expiresAt: "desc" },
  });

  const startsAt = existingPass ? existingPass.expiresAt : new Date();
  const expiresAt = new Date(startsAt.getTime() + pkg.durationDays * 24 * 60 * 60 * 1000);

  await db.$transaction(async (tx) => {
    const payment = await tx.payment.update({
      where: { id: paymentId },
      data: {
        status: "COMPLETED",
        stripePaymentIntentId: session.payment_intent as string,
        stripeCustomerId: session.customer as string,
        completedAt: new Date(),
      },
    });

    await tx.accessPass.create({
      data: {
        userId,
        packageId,
        status: "ACTIVE",
        startsAt,
        expiresAt,
        paymentId: payment.id,
      },
    });
  });

  // Email
  const user = await db.user.findUnique({ where: { id: userId } });
  if (user) {
    await sendPaymentSuccessEmail({
      to: user.email,
      name: user.name || "vän",
      packageName: pkg.name,
      expiresAt,
      amountSEK: pkg.priceSEK,
    });
  }
}

async function handleRefund(charge: Stripe.Charge) {
  const paymentIntentId = charge.payment_intent as string;
  const payment = await db.payment.findFirst({
    where: { stripePaymentIntentId: paymentIntentId },
    include: { accessPass: true },
  });
  if (!payment) return;

  await db.$transaction([
    db.payment.update({ where: { id: payment.id }, data: { status: "REFUNDED" } }),
    ...(payment.accessPass
      ? [db.accessPass.update({
          where: { id: payment.accessPass.id },
          data: { status: "REFUNDED" },
        })]
      : []),
  ]);
}
```

### Başarı Sayfası

```typescript
// src/app/(student)/panel/kop/lyckades/page.tsx
export default async function SuccessPage({ searchParams }) {
  const { session_id } = await searchParams;
  const session = await auth();

  if (!session_id) return <div>Ogiltigt sessions-ID</div>;

  const payment = await db.payment.findFirst({
    where: {
      stripeSessionId: session_id,
      userId: session!.user!.id,
    },
    include: { package: true, accessPass: true },
  });

  if (!payment) return <div>Betalningen kunde inte hittas</div>;

  if (payment.status === "PENDING") {
    return (
      <div>
        <h1>Vi behandlar din betalning...</h1>
        <p>Det här tar normalt bara några sekunder.</p>
        <meta httpEquiv="refresh" content="3" />
      </div>
    );
  }

  if (payment.status === "FAILED") return <div>Betalningen misslyckades</div>;

  return (
    <div>
      <h1>🎉 Tack för ditt köp!</h1>
      <p>Du har nu tillgång till {payment.package.name}.</p>
      <p>Aktiv till: {formatDate(payment.accessPass!.expiresAt)}</p>
      <Link href="/panel">Börja studera →</Link>
    </div>
  );
}
```

## Webhook Setup

### Production
1. Stripe Dashboard → Developers → Webhooks → Add endpoint
2. URL: `https://medborgarskapsprov.se/api/webhooks/stripe`
3. Events: `checkout.session.completed`, `charge.refunded`
4. Signing secret → `STRIPE_WEBHOOK_SECRET` env'e

### Development
```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```
CLI çıktısındaki `whsec_...` secret'ı `.env.local`'a ekle.

## Vergi (Moms)

İsveç'te dijital eğitim hizmetleri **%25 moms**.

**V1:** Fiyatlar **moms dahil** gösterilir ("Pris inkl. moms"). Aylık muhasebede 1/5'i moms olarak ayrılır.

**V1.1:** Stripe Tax kullan — VAT numarası alan kurumsal müşteriler için.

## İade Politikası

**Yasal:** 14 gün cayma hakkı, eğer içeriği kullanmaya başlamadıysa.

**Uygulama:**
- İlk lesson/sınav → "kullanmaya başladı" sayılır
- 14 gün + kullanmamış → otomatik iade
- Aksi: müşteri hizmetleri kararı

**Admin refund:**
1. "İade et" butonu (sebep zorunlu)
2. `stripe.refunds.create({ payment_intent: ... })`
3. Webhook `charge.refunded` gelir
4. AccessPeriod → REFUNDED, erişim kesilir
5. Email: "Din återbetalning är behandlad, pengarna kommer inom 5-10 dagar."

## Multi-Pass Davranışı

Aktif pass üzerine yeni alırsa:
- Yeni pass mevcut pass bitiminden başlar
- Örnek: 30 gün kalan Standard + Premium → 30 + 365 = 395 gün
- Başarı sayfasında belirgin gösterilir

## Test Kartları

```
Başarılı: 4242 4242 4242 4242
3D Secure: 4000 0027 6000 3184
Reddedilen: 4000 0000 0000 9995

Tarih: gelecek (12/30)
CVC: 123
ZIP: 12345
```

## Çevre Değişkenleri

```env
STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

Production: `pk_live_...` / `sk_live_...`

## Güvenlik

- ✅ Webhook imza doğrulama (constructEvent)
- ✅ Idempotency (event.id audit log'da)
- ✅ Server Action içinde auth() kontrol
- ✅ Metadata cross-check
- ✅ HTTPS zorunlu (prod)
- ✅ Refund admin role check + 2FA (V1.1)

## Monitoring

- Stripe Dashboard webhook delivery
- Failed webhook → email alert (V1.1)
- Sentry: webhook handler errors
- Cron alert: `WHERE status = 'PENDING' AND createdAt < now() - 1 hour`

## Sonraki Adım

`10-DEPLOYMENT.md` dosyasını oku → DigitalOcean deployment.
