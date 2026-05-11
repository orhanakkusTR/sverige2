# 03 — Authentication ve Authorization

## Özet

- **Kütüphane**: Auth.js v5 (NextAuth)
- **Strategy**: JWT session (stateless, hızlı, ölçeklenebilir)
- **Providers (MVP)**: 
  - Credentials (email + şifre)
  - Google OAuth (opsiyonel, hızlı kayıt için)
- **Providers (Faz 2)**: BankID
- **Şifre hash**: bcrypt (cost factor 12)
- **Token süresi**: 30 gün (remember me default), 24 saat (default)

## Roller

```ts
enum Role {
  ADMIN    // Tam yetki, admin paneline erişim
  STUDENT  // Öğrenci paneline erişim (aktif erişim varsa)
  GUEST    // Kayıtlı ama henüz ödeme yapmamış
}
```

**Önemli**: `STUDENT` rolü kullanıcının ödediği anlamına gelmez. Öğrenci paneline erişim **`AccessPeriod`** üzerinden kontrol edilir. Rol sadece yetki düzeyini belirler.

Akış: Kayıt → `GUEST` → Ödeme → `AccessPeriod` oluşur → middleware aktif erişimi onaylar → panele girer. Role ödeme sonrası `STUDENT`'a yükseltilebilir (opsiyonel; biz role'u sadece admin/non-admin için kullanacağız).

**Basitleştirilmiş yaklaşım (uygulayacağımız):**
- Tüm yeni kayıtlar varsayılan olarak `STUDENT` rolü alır
- Erişim kontrolü her zaman `AccessPeriod` tablosuna bakılarak yapılır
- `ADMIN` sadece elle DB'den veya seed ile atanır

## Kayıt Akışı (Registrera)

```
1. Kullanıcı /registrera sayfasına gelir
2. Form: ad, soyad, email, şifre, şifre tekrar, KVKK onay
3. Client-side validation (Zod + react-hook-form)
4. Server Action: registerUser(input)
   ├── Zod ile re-validate
   ├── Email zaten kayıtlı mı?
   ├── Şifreyi bcrypt ile hashle
   ├── User oluştur (role: STUDENT, emailVerified: null)
   ├── VerificationToken oluştur
   └── Resend ile email gönder ("Verifiera din e-postadress")
5. /registrera/bekrafta sayfasına yönlendir
   "Vi har skickat ett e-postmeddelande till {email}..."
6. Kullanıcı emaildeki linke tıklar (/verifiera/[token])
7. Server: token geçerli mi, süre dolmamış mı?
8. emailVerified = now()
9. /logga-in?verified=1 sayfasına yönlendir
```

### Validation kuralları

```ts
const RegisterSchema = z.object({
  firstName: z.string().min(2, "Förnamn måste vara minst 2 tecken"),
  lastName:  z.string().min(2, "Efternamn måste vara minst 2 tecken"),
  email:     z.string().email("Ogiltig e-postadress"),
  password:  z.string()
                .min(8, "Lösenordet måste vara minst 8 tecken")
                .regex(/[A-Z]/, "Måste innehålla en versal")
                .regex(/[0-9]/, "Måste innehålla en siffra"),
  passwordConfirm: z.string(),
  acceptTerms: z.literal(true, { errorMap: () => ({ message: "Du måste acceptera villkoren" }) }),
}).refine(d => d.password === d.passwordConfirm, {
  message: "Lösenorden matchar inte",
  path: ["passwordConfirm"],
});
```

## Giriş Akışı (Logga in)

```
1. Kullanıcı /logga-in sayfasına gelir
2. Form: email, şifre, "Kom ihåg mig" checkbox
3. Auth.js signIn("credentials", { email, password })
4. Auth.js → authorize() callback:
   ├── User'ı email ile bul
   ├── Yoksa: null döndür (generic "Felaktig e-post eller lösenord")
   ├── deletedAt varsa: null döndür
   ├── emailVerified null ise: hata "E-postadressen är inte verifierad"
   ├── bcrypt.compare(password, passwordHash)
   ├── Eşleşmezse: null döndür
   └── Eşleşirse: { id, email, role, name } döndür
5. JWT oluşturulur, cookie set edilir
6. Yönlendirme:
   ├── Role ADMIN ise → /admin
   ├── Aktif AccessPeriod varsa → /app
   └── Yoksa → /app/kop (ödeme sayfası)
```

### Rate Limiting

Brute force koruması:
- **IP başına**: 10 deneme / 15 dakika
- **Email başına**: 5 deneme / 15 dakika
- Aşılırsa: HTTP 429, "För många försök. Försök igen om 15 minuter."

Implementasyon: In-memory LRU cache (MVP), sonra Redis (Upstash).

## Şifre Sıfırlama

```
1. Kullanıcı /glomt-losenord sayfasında email girer
2. Server Action: requestPasswordReset(email)
   ├── User var mı? Yoksa bile success döndür (enumeration koruması)
   ├── Önceki PasswordResetToken'ları iptal et
   ├── Yeni token oluştur (cuid, 1 saat geçerli)
   └── Resend ile email: "Återställ ditt lösenord"
3. Generic mesaj: "Om e-postadressen finns hos oss skickar vi en länk."
4. Kullanıcı email'deki linke tıklar: /aterstall-losenord/[token]
5. Form: yeni şifre, tekrar
6. Server: token geçerli mi, kullanılmış mı, süresi dolmuş mu?
7. Yeni şifreyi hashle, User güncelle, token'ı kullanılmış işaretle
8. /logga-in?reset=1 sayfasına yönlendir
```

## Auth.js Konfigürasyonu

```ts
// src/lib/auth.ts
import NextAuth from "next-auth";
import Credentials from "next-auth/providers/credentials";
import Google from "next-auth/providers/google";
import { PrismaAdapter } from "@auth/prisma-adapter";
import bcrypt from "bcryptjs";
import { db } from "./db";
import { LoginSchema } from "./validations";

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(db),
  session: { strategy: "jwt", maxAge: 30 * 24 * 60 * 60 }, // 30 gün
  pages: {
    signIn: "/logga-in",
    error: "/logga-in",
    verifyRequest: "/registrera/bekrafta",
  },
  providers: [
    Credentials({
      async authorize(credentials) {
        const parsed = LoginSchema.safeParse(credentials);
        if (!parsed.success) return null;
        
        const { email, password } = parsed.data;
        const user = await db.user.findUnique({ where: { email } });
        
        if (!user || !user.passwordHash || user.deletedAt) return null;
        if (!user.emailVerified) {
          throw new Error("EMAIL_NOT_VERIFIED");
        }
        
        const match = await bcrypt.compare(password, user.passwordHash);
        if (!match) return null;
        
        return {
          id: user.id,
          email: user.email,
          name: `${user.firstName ?? ""} ${user.lastName ?? ""}`.trim(),
          role: user.role,
        };
      }
    }),
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.role = (user as any).role;
        token.id = (user as any).id;
      }
      return token;
    },
    async session({ session, token }) {
      if (token && session.user) {
        (session.user as any).id = token.id;
        (session.user as any).role = token.role;
      }
      return session;
    },
  },
});
```

## Middleware (Yol Koruması)

```ts
// src/middleware.ts
import { NextResponse } from "next/server";
import { auth } from "@/lib/auth";

export default auth(async (req) => {
  const { pathname } = req.nextUrl;
  const session = req.auth;

  // Public yollar
  const publicPaths = ["/", "/om-oss", "/priser", "/faq", "/kontakt", "/blogg", "/villkor", "/integritetspolicy"];
  const authPaths = ["/logga-in", "/registrera", "/glomt-losenord", "/aterstall-losenord", "/verifiera"];
  
  // Auth sayfaları — giriş yapmışsa /app'e at
  if (authPaths.some(p => pathname.startsWith(p))) {
    if (session?.user) {
      return NextResponse.redirect(new URL("/app", req.url));
    }
    return NextResponse.next();
  }
  
  // Admin panel
  if (pathname.startsWith("/admin")) {
    if (!session?.user) {
      return NextResponse.redirect(new URL("/logga-in?callbackUrl=/admin", req.url));
    }
    if ((session.user as any).role !== "ADMIN") {
      return NextResponse.redirect(new URL("/app", req.url));
    }
    return NextResponse.next();
  }
  
  // Student panel
  if (pathname.startsWith("/app")) {
    if (!session?.user) {
      return NextResponse.redirect(new URL("/logga-in?callbackUrl=" + pathname, req.url));
    }
    
    // Ödeme sayfası kendisi serbest (erişim yoksa buraya gelinir)
    if (pathname === "/app/kop") {
      return NextResponse.next();
    }
    
    // Aktif erişim kontrolü — DB query yapmak için API route veya server component'a ertele
    // Middleware'de DB query yapmamak için: JWT'ye accessExpiresAt eklenebilir
    // veya layout.tsx server component'ta kontrol edilir
    return NextResponse.next();
  }
  
  return NextResponse.next();
});

export const config = {
  matcher: ["/((?!api|_next|static|favicon.ico|robots.txt|sitemap.xml).*)"],
};
```

### Aktif Erişim Kontrolü — İki Yaklaşım

**A) Layout server component'ta** (basit, MVP için):
```tsx
// src/app/(student)/app/layout.tsx
export default async function StudentLayout({ children }) {
  const session = await auth();
  if (!session?.user) redirect("/logga-in");
  
  const hasAccess = await hasActiveAccess(session.user.id);
  if (!hasAccess && !pathname.startsWith("/app/kop")) {
    redirect("/app/kop");
  }
  
  return <StudentShell>{children}</StudentShell>;
}
```

**B) JWT'de cache'li alan** (performans için, Faz 2):
- JWT'ye `accessExpiresAt` field'i eklenir
- Login ve ödeme sonrası refresh edilir
- Middleware'de hızlıca kontrol edilebilir

MVP'de **A yaklaşımı** ile başlanacak.

## Session Yönetimi

- **Strategy**: JWT
- **Storage**: HttpOnly secure cookie (`next-auth.session-token`)
- **Süre**: 30 gün (sliding — her istekte yenilenir)
- **Logout**: Cookie silinir, server tarafında token blacklist gerekmez (JWT stateless)
- **Çoklu cihaz**: Aynı kullanıcı 5+ cihazda giriş yapabilir (limit yok)

## Auth.js Tip Genişletme

```ts
// src/types/next-auth.d.ts
import { Role } from "@prisma/client";
import "next-auth";

declare module "next-auth" {
  interface Session {
    user: {
      id: string;
      email: string;
      name?: string | null;
      role: Role;
    };
  }
}

declare module "next-auth/jwt" {
  interface JWT {
    id: string;
    role: Role;
  }
}
```

## Email Şablonları (İsveççe)

`src/emails/` (React Email):
- `VerifyEmail.tsx` — "Verifiera din e-postadress"
- `WelcomeEmail.tsx` — Doğrulama sonrası
- `PasswordReset.tsx` — "Återställ ditt lösenord"
- `PaymentConfirmation.tsx` — "Bekräftelse av betalning"
- `AccessExpiringSoon.tsx` — "Din åtkomst går snart ut"

## Güvenlik Kontrol Listesi

- [x] Şifreler bcrypt cost=12 ile hashlenir
- [x] Email doğrulama zorunlu
- [x] Rate limiting (login, register, password reset)
- [x] Generic hata mesajları (enumeration koruması)
- [x] HttpOnly + Secure + SameSite=Strict cookies
- [x] CSRF Auth.js built-in
- [x] Password reset token'ları tek kullanımlık, 1 saat
- [x] Audit log (kritik işlemler)
- [x] Account lockout? — Yok (rate limit yeterli, sonra eklenebilir)
- [x] 2FA? — MVP'de yok, Faz 2

## GDPR

- Kayıt sırasında açık rıza (KVKK onay checkbox + link)
- Kullanıcı her zaman /app/installningar'dan veri export edebilir (JSON)
- Hesap silme talebi → admin'e bildirim → kullanıcı verisi anonimize/silinir
- Soft delete (deletedAt) ile başlangıçta — sonra zamanlı job'la hard delete

## Test Edilecek Akışlar (Playwright)

1. Kayıt → email doğrulama → giriş → çıkış
2. Şifre sıfırlama uçtan uca
3. Yanlış şifre → rate limit tetikleme
4. Admin sayfasına student giremiyor
5. Aktif erişimi olmayan öğrenci /app/quiz'e giremiyor

## Sonraki Adım

`docs/04-PUBLIC-SITE.md` → public web sitesi içerikleri ve SEO.
