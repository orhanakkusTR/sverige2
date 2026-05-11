# CLAUDE.md

> Bu dosya Claude Code'un her oturumda proje bağlamını korumasını sağlar.
> Tüm geliştirmeler bu dosyadaki kurallara uygun yapılmalıdır.

## Proje Adı

**Medborgarskapsprov Platform** — İsveç vatandaşlık sınavı (Medborgarskapsprov) için online hazırlık platformu.

## Kısa Özet

İsveç'in yeni vatandaşlık yasası ile zorunlu hale gelen Medborgarskapsprov için hazırlık platformu. Kullanıcılar konulara çalışır, kart (flashcard) yapar, konu bazlı quiz çözer, tam deneme sınavlarına girer ve adaptif modda eksiklerine odaklanır.

**Arayüz dili: Sadece İsveççe (Svenska).** Kod içi yorumlar Türkçe yazılabilir, ancak kullanıcıya görünen tüm metinler İsveççe olmalıdır.

## Teknoloji Stack

| Katman | Teknoloji | Versiyon |
|---|---|---|
| Framework | Next.js (App Router) | 15.x |
| Dil | TypeScript | 5.x (strict mode) |
| UI | Tailwind CSS + shadcn/ui | latest |
| ORM | Prisma | 5.x |
| Veritabanı | PostgreSQL | 16 |
| Auth | Auth.js (NextAuth v5) | beta |
| Ödeme | Stripe | latest |
| Email | Resend + React Email | latest |
| Dosya Depolama | DigitalOcean Spaces (S3 uyumlu) | - |
| Container | Docker + docker-compose | - |
| Deployment | DigitalOcean Droplet + Managed PostgreSQL | - |
| Analytics | Plausible (GDPR-uyumlu) | - |
| Hata Takibi | Sentry | - |

## Üç Ana Bileşen

1. **Public Web Sitesi** (`/`) — SEO odaklı tanıtım sitesi, kayıt sayfası
2. **Öğrenci Paneli** (`/app`) — Ödemiş üyelerin çalışma alanı
3. **Admin Paneli** (`/admin`) — İçerik ve kullanıcı yönetimi

## İş Modeli

- **Tek seferlik ödeme**: 3 ay erişim için 299 SEK (varsayılan, admin'den değiştirilebilir)
- Birden fazla paket tanımlanabilir (örn. 1 ay 149 SEK, 3 ay 299 SEK, 6 ay 499 SEK)
- Stripe Checkout ile ödeme
- Faz 2: Swish entegrasyonu

## Sınav Çalışma Modları

1. **Flashcards (Kort)** — Soru-cevap kartları ile hızlı tekrar
2. **Konu Bazlı Quiz (Ämnesquiz)** — Tek konudan 10-20 soru
3. **Tam Deneme Sınavı (Provsimulering)** — 40+ soru, süreli, gerçek sınav formatı
4. **Adaptif Mod (Anpassad träning)** — Yanlış yapılan konulara odaklanan algoritma

## Klasör Yapısı

```
medborgarskapsprov-platform/
├── CLAUDE.md                          # Bu dosya
├── README.md                          # Public README
├── docs/                              # Tüm planlama ve mimari dokümantasyonu
│   ├── 00-PROJECT-OVERVIEW.md
│   ├── 01-ARCHITECTURE.md
│   ├── 02-DATABASE-SCHEMA.md
│   ├── 03-AUTH-FLOW.md
│   ├── 04-PUBLIC-SITE.md
│   ├── 05-STUDENT-PANEL.md
│   ├── 06-ADMIN-PANEL.md
│   ├── 07-EXAM-ENGINE.md
│   ├── 08-CONTENT-STRUCTURE.md
│   ├── 09-PAYMENT-INTEGRATION.md
│   ├── 10-DEPLOYMENT.md
│   └── BUILD-STEPS.md
├── prisma/
│   ├── schema.prisma
│   ├── migrations/
│   └── seed.ts
├── src/
│   ├── app/
│   │   ├── (public)/                  # Public web sitesi
│   │   │   ├── page.tsx               # Landing
│   │   │   ├── om-oss/
│   │   │   ├── priser/
│   │   │   ├── kontakt/
│   │   │   ├── faq/
│   │   │   ├── blogg/
│   │   │   ├── logga-in/
│   │   │   └── registrera/
│   │   ├── (student)/                 # Öğrenci paneli
│   │   │   └── app/
│   │   │       ├── page.tsx           # Dashboard
│   │   │       ├── amnen/             # Konular
│   │   │       ├── kort/              # Flashcards
│   │   │       ├── quiz/              # Quiz
│   │   │       ├── prov/              # Tam deneme
│   │   │       ├── anpassad/          # Adaptif
│   │   │       ├── statistik/
│   │   │       └── installningar/
│   │   ├── (admin)/                   # Admin paneli
│   │   │   └── admin/
│   │   │       ├── page.tsx
│   │   │       ├── anvandare/
│   │   │       ├── amnen/
│   │   │       ├── lektioner/
│   │   │       ├── fragor/
│   │   │       ├── prov/
│   │   │       ├── betalningar/
│   │   │       └── statistik/
│   │   └── api/                       # API routes
│   │       ├── auth/[...nextauth]/
│   │       ├── stripe/
│   │       │   ├── checkout/
│   │       │   └── webhook/
│   │       ├── exam/
│   │       └── admin/
│   ├── components/
│   │   ├── ui/                        # shadcn/ui bileşenleri
│   │   ├── public/                    # Landing page bileşenleri
│   │   ├── student/                   # Panel bileşenleri
│   │   ├── admin/                     # Admin bileşenleri
│   │   └── exam/                      # Sınav motoru bileşenleri
│   ├── lib/
│   │   ├── auth.ts                    # Auth.js config
│   │   ├── db.ts                      # Prisma client
│   │   ├── stripe.ts
│   │   ├── email.ts
│   │   ├── adaptive.ts                # Adaptif algoritma
│   │   └── utils.ts
│   ├── server/                        # Server-only kod
│   │   ├── actions/                   # Server actions
│   │   └── services/                  # İş mantığı
│   └── types/                         # TypeScript tipleri
├── public/
│   └── locales/sv/                    # İsveççe metinler (i18n)
├── docker-compose.yml
├── docker-compose.prod.yml
├── Dockerfile
├── .env.example
└── package.json
```

## Geliştirme Kuralları

### Genel
- **App Router** kullanılacak, Pages Router asla.
- **Server Components** varsayılan, sadece gerektiğinde `"use client"`.
- **Server Actions** form submit'leri için tercih edilecek.
- **TypeScript strict mode** açık olacak.
- Magic string yok — sabitler `src/lib/constants.ts` içinde.
- Hiçbir secret kod içinde olmayacak — sadece `.env`.

### Dil ve Lokalizasyon
- Tüm kullanıcıya görünen metinler İsveççe.
- `public/locales/sv/*.json` dosyalarında tutulacak.
- Tarih formatı: İsveç (`sv-SE`, örn. `2026-05-11`).
- Para birimi: SEK.
- Hiçbir İngilizce veya Türkçe metin kullanıcıya gösterilmeyecek.

### Veritabanı
- Prisma migration'ları her şema değişikliğinde commit edilecek.
- Tablolarda her zaman `id` (cuid), `createdAt`, `updatedAt`.
- Soft delete gereken yerlerde `deletedAt` field'i.
- Index'ler performans-kritik alanlara eklenecek.

### Auth ve Yetki
- Üç rol: `ADMIN`, `STUDENT`, `GUEST` (kayıtlı ama ödeme yapmamış).
- Öğrenci paneline erişim: aktif `AccessPeriod` (ödeme yapılmış ve süresi dolmamış) gerekli.
- Admin paneline erişim: sadece `ADMIN` rolü.
- Middleware seviyesinde rol kontrolü.

### Ödeme
- Stripe Checkout (kendi form değil).
- Webhook tek doğruluk kaynağı (`stripe/webhook`).
- Test mode için `.env.local`'de ayrı keyler.
- Faturalar Stripe tarafında oluşturulacak.

### Sınav Motoru
- Cevaplar her zaman veritabanına kaydedilir (offline tolerance).
- Süreli sınavlarda timer server-side validate edilir.
- Sınav sonuçları immutable — değiştirilemez.
- Soru havuzundan rastgele seçim seed'li (test edilebilir).

### Kod Stili
- Prettier + ESLint (TypeScript).
- Conventional Commits (`feat:`, `fix:`, `chore:` vs.).
- Her commit anlamlı tek bir değişiklik.

## Güvenlik

- CSRF koruması Next.js'in built-in mekanizmasıyla.
- Rate limiting auth ve API endpoint'lerinde.
- SQL injection — Prisma kullanıldığı için otomatik korunur.
- XSS — React otomatik escape eder, `dangerouslySetInnerHTML` yasak.
- Şifreler bcrypt ile hashlenecek.
- HTTPS zorunlu (production).
- GDPR uyumu — kullanıcı veri silme hakkı (admin panelden).

## Test ve Kalite

- **Vitest** unit testler için.
- **Playwright** end-to-end testler için (kritik akışlar: kayıt, ödeme, sınav).
- Her sınav motoru fonksiyonu için unit test zorunlu.

## Önemli Komutlar

```bash
# Development
npm run dev                          # localhost:3000
docker-compose up -d                 # PostgreSQL'i başlat
npx prisma migrate dev               # Migration uygula
npx prisma studio                    # DB GUI
npm run seed                         # Test verisi ekle

# Production
docker-compose -f docker-compose.prod.yml up -d --build
```

## Geliştirme Sırası

Geliştirme sırası **mutlaka `docs/BUILD-STEPS.md`** dosyasındaki adımları takip eder. Adım atlanmaz, sıra değiştirilmez. Her adım tamamlandıktan sonra commit yapılır ve bir sonraki adıma geçilir.

## Referans Dokümanlar

Detaylı bilgi için:
- Mimari: `docs/01-ARCHITECTURE.md`
- Veritabanı: `docs/02-DATABASE-SCHEMA.md`
- Sınav motoru: `docs/07-EXAM-ENGINE.md`
- Build adımları: `docs/BUILD-STEPS.md`

## İletişim

Proje sahibi: Johnson
