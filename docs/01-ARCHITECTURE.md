# 01 — Teknik Mimari

## Üst Seviye Mimari

```
┌─────────────────────────────────────────────────────────────────┐
│                          KULLANICILAR                            │
│   Ziyaretçi    │    Öğrenci (ödemiş)    │    Admin              │
└────────┬───────────────┬───────────────────┬───────────────────┘
         │               │                   │
         ▼               ▼                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Cloudflare (CDN + DDoS)                       │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────────┐
│              Next.js 15 Uygulaması (DigitalOcean)                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐   │
│  │ Public Site  │  │  Student App │  │  Admin Panel         │   │
│  │  /           │  │  /app/*      │  │  /admin/*            │   │
│  │  (SSG+SSR)   │  │  (SSR)       │  │  (SSR + RBAC)        │   │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────────────┘   │
│         │                  │                  │                  │
│         └──────────────────┴──────────────────┘                  │
│                            │                                     │
│  ┌──────────────────────────────────────────────────────┐       │
│  │           API Routes & Server Actions                 │       │
│  │  /api/auth/*  /api/stripe/*  /api/exam/*  /api/...   │       │
│  └──────────────────────────┬───────────────────────────┘       │
└─────────────────────────────┼─────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐
│  PostgreSQL  │    │  Stripe API      │    │  Resend (Email)  │
│  (Managed)   │    │  Checkout +      │    │  React Email     │
│              │    │  Webhooks        │    │                  │
└──────────────┘    └──────────────────┘    └──────────────────┘
        │
        ▼
┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐
│  DO Spaces   │    │  Sentry          │    │  Plausible       │
│  (Static     │    │  (Error)         │    │  (Analytics)     │
│   files)     │    │                  │    │                  │
└──────────────┘    └──────────────────┘    └──────────────────┘
```

## Katmanlar ve Sorumluluklar

### 1. Sunum Katmanı (Next.js App Router)

**Public Site** (`src/app/(public)/`)
- SSG/ISR ile yüksek hız ve SEO
- Statik sayfalar (landing, om-oss, priser, faq)
- Blog yazıları (içerik pazarlama)
- Kayıt/giriş formları
- robots.txt, sitemap.xml otomatik üretimi

**Student App** (`src/app/(student)/app/`)
- SSR (her zaman güncel veri)
- Middleware ile auth + ödeme kontrolü
- Dashboard, konu görüntüleyici, sınav motoru
- Client component'lar interaktif kısımlarda (timer, flashcard flip)

**Admin Panel** (`src/app/(admin)/admin/`)
- SSR + RBAC (sadece ADMIN rolü)
- CRUD ekranları
- Markdown editör (içerik için)
- Toplu içe aktarma (CSV/JSON soru import)

### 2. API Katmanı

**Server Actions** (form submit'leri)
- Kayıt, giriş, profil güncelleme
- Cevap kaydetme
- Admin CRUD işlemleri

**API Routes** (`src/app/api/`)
- `/api/auth/[...nextauth]` — Auth.js
- `/api/stripe/checkout` — Checkout session oluştur
- `/api/stripe/webhook` — Stripe events (ödeme onayı, iade vs.)
- `/api/exam/start` — Sınav başlatma
- `/api/exam/submit` — Sınav bitirme
- `/api/admin/import` — Toplu içerik yükleme

### 3. İş Mantığı Katmanı (`src/server/`)

```
src/server/
├── actions/                    # Server actions
│   ├── auth.ts
│   ├── exam.ts
│   ├── flashcard.ts
│   └── admin.ts
└── services/                   # Saf iş mantığı
    ├── examService.ts          # Sınav oluşturma, skorlama
    ├── adaptiveService.ts      # Adaptif algoritma
    ├── progressService.ts      # İlerleme hesaplamaları
    ├── subscriptionService.ts  # Erişim süresi kontrolü
    └── statisticsService.ts    # Raporlama
```

### 4. Veri Katmanı

**Prisma + PostgreSQL**
- Tüm DB erişimi Prisma üzerinden
- Şema `prisma/schema.prisma` içinde
- Migration'lar git'e commit
- Detay → `02-DATABASE-SCHEMA.md`

### 5. Harici Servisler

| Servis | Rolü |
|---|---|
| Stripe | Ödeme + fatura |
| Resend | Transactional email |
| DO Spaces | Statik dosyalar (görsel, PDF) |
| Sentry | Hata izleme |
| Plausible | Trafik analizi |

## Route Yapısı

```
PUBLIC (herkes erişebilir)
├── /                          → Landing page
├── /om-oss                    → Hakkımızda
├── /priser                    → Fiyatlar
├── /faq                       → Sıkça sorulan sorular
├── /kontakt                   → İletişim
├── /blogg                     → Blog ana sayfası
├── /blogg/[slug]              → Blog yazısı
├── /villkor                   → Kullanım koşulları
├── /integritetspolicy         → Gizlilik politikası
├── /logga-in                  → Giriş
├── /registrera                → Kayıt
├── /glomt-losenord            → Şifre sıfırlama
└── /aterstall-losenord/[token] → Yeni şifre belirleme

STUDENT (auth + aktif erişim gerekli)
├── /app                       → Dashboard
├── /app/amnen                 → Konu listesi
├── /app/amnen/[slug]          → Konu anlatımı
├── /app/kort                  → Flashcard ana sayfa
├── /app/kort/[ämneSlug]       → Konu flashcard'ları
├── /app/quiz                  → Quiz seçimi
├── /app/quiz/[ämneSlug]       → Quiz çözme
├── /app/quiz/resultat/[id]    → Quiz sonuç
├── /app/prov                  → Tam deneme ana sayfa
├── /app/prov/[id]             → Sınav çözme (timer)
├── /app/prov/resultat/[id]    → Sınav sonuç
├── /app/anpassad              → Adaptif mod
├── /app/statistik             → İstatistikler
├── /app/installningar         → Hesap ayarları
└── /app/kop                   → Erişim satın al (süresi dolmuşsa)

ADMIN (sadece ADMIN rolü)
├── /admin                     → Admin dashboard
├── /admin/anvandare           → Kullanıcılar
├── /admin/amnen               → Konular
├── /admin/lektioner           → Konu anlatımları
├── /admin/fragor              → Soru bankası
├── /admin/prov                → Sınav şablonları
├── /admin/betalningar         → Ödemeler
├── /admin/statistik           → Genel istatistikler
└── /admin/installningar       → Sistem ayarları (fiyat, paketler)
```

## Auth ve Yetkilendirme Akışı

```
Kullanıcı isteği
       │
       ▼
┌──────────────┐
│  Middleware  │ (src/middleware.ts)
└──────┬───────┘
       │
       ▼
   Hangi route?
       │
   ┌───┴────┬─────────┬──────────┐
   ▼        ▼         ▼          ▼
 /admin    /app    /api/admin  /api/exam
   │        │         │          │
   ▼        ▼         ▼          ▼
 ADMIN?   STUDENT?  ADMIN?    AUTH var mı?
   │        │         │          │
   ▼        ▼         ▼          ▼
 Aktif    Aktif     Aktif      Aktif erişim mi?
 mi?     access?    mi?
   │        │         │
   ▼        ▼         ▼
  Aç      Aç       Aç     → 403/redirect
```

Detay → `03-AUTH-FLOW.md`

## Veri Akışı Örnekleri

### Örnek 1: Tam deneme sınavı başlat

```
1. Öğrenci /app/prov sayfasını açar
2. SSR: Aktif erişim kontrolü (middleware)
3. SSR: Mevcut sınav şablonları listelenir
4. Öğrenci "Provsimulering 1" seçer
5. Server Action: examService.startExam(userId, examTemplateId)
6. DB: ExamAttempt oluştur, status=IN_PROGRESS
7. Sorular rastgele seed ile çekilir (40 adet)
8. Client'a yönlendirme: /app/prov/[attemptId]
9. Client component: timer başlar, sorular gösterilir
10. Her cevap → Server Action ile DB'ye yazılır
11. Süre bitince veya kullanıcı bitir der → submitExam
12. examService.calculateScore(attemptId)
13. ExamAttempt: status=COMPLETED, score, completedAt
14. Sonuç sayfasına yönlendir
```

### Örnek 2: Stripe ile ödeme

Detay → `09-PAYMENT-INTEGRATION.md`

## Performans Stratejisi

| Alan | Strateji |
|---|---|
| Public sayfalar | SSG / ISR (revalidate: 1 saat) |
| Konu anlatımları | SSG (build time), revalidate manuel |
| Sınav listesi | SSR + Next cache (5 dakika) |
| Soru havuzu | DB query + Redis cache (sonradan) |
| Statik dosyalar | DO Spaces + CDN |
| Görseller | Next/Image — WebP, lazy load |
| Font'lar | next/font ile self-host |

## Güvenlik Stratejisi

| Tehdit | Önlem |
|---|---|
| CSRF | Next.js Server Actions built-in CSRF |
| XSS | React escape + CSP headers |
| SQL Injection | Prisma parameterized queries |
| Brute force (login) | Rate limit (5 deneme/15dk) |
| Session hijack | HttpOnly + Secure + SameSite=Strict cookies |
| Webhook spoof | Stripe signature verification |
| Sınav kopyalama | Server-side scoring, cevaplar client'a verilmez |
| Şifre güvenliği | bcrypt (cost=12), min 8 karakter |

## Ortam (Environment)

Üç ortam:
- `development` — Local docker-compose
- `staging` — DO Droplet (staging.medborgarskapsprov.se)
- `production` — DO Droplet (medborgarskapsprov.se)

`.env` değişkenleri her ortamda farklı. `.env.example` git'te.

## Bağımlılıklar (package.json — özet)

```json
{
  "dependencies": {
    "next": "^15.0.0",
    "react": "^19.0.0",
    "react-dom": "^19.0.0",
    "@prisma/client": "^5.20.0",
    "next-auth": "5.0.0-beta",
    "@auth/prisma-adapter": "latest",
    "stripe": "^17.0.0",
    "@stripe/stripe-js": "^4.0.0",
    "resend": "^4.0.0",
    "@react-email/components": "latest",
    "bcryptjs": "^2.4.3",
    "zod": "^3.23.0",
    "react-hook-form": "^7.53.0",
    "@hookform/resolvers": "^3.9.0",
    "tailwindcss": "^3.4.0",
    "class-variance-authority": "latest",
    "lucide-react": "latest",
    "react-markdown": "^9.0.0",
    "remark-gfm": "^4.0.0",
    "date-fns": "^4.0.0",
    "@sentry/nextjs": "^8.0.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "prisma": "^5.20.0",
    "@types/node": "^22.0.0",
    "@types/react": "^19.0.0",
    "@types/bcryptjs": "^2.4.6",
    "eslint": "^9.0.0",
    "eslint-config-next": "^15.0.0",
    "prettier": "^3.3.0",
    "vitest": "^2.0.0",
    "@playwright/test": "^1.48.0"
  }
}
```

## Sonraki Adım

`docs/02-DATABASE-SCHEMA.md` → veritabanı yapısı detaylı.
