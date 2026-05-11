# BUILD-STEPS — Adım Adım Geliştirme Planı

Bu dosya, Claude Code'a vereceğin **sıralı prompt'ları** içerir. Her adım izole, test edilebilir, commitlenebilir bir parça üretir.

## Kullanım

1. Yeni VS Code projesini aç.
2. `CLAUDE.md` ve `docs/` klasörünü projeye kopyala.
3. Aşağıdaki adımları **sırayla** Claude Code'a ver.
4. Her adımdan sonra:
   - `npm run typecheck`
   - `npm run lint`
   - Çalışıyorsa commit et
   - Sonraki adıma geç
5. Hata olursa düzelt → commit → devam.

**Önemli:** Her prompt'un başına şu satırı ekle:
> "Önce CLAUDE.md ve docs/ klasöründeki ilgili dokümanları oku. Sonra şu işi yap:"

---

## ADIM 1 — Proje Başlatma

```
Önce CLAUDE.md ve docs/01-ARCHITECTURE.md dosyalarını oku.

Sonra:
1. Mevcut klasörde Next.js 15 projesi oluştur (TypeScript, App Router, Tailwind, src/ dizini, ESLint, import alias @/).
2. Aşağıdaki paketleri yükle:
   - @prisma/client, prisma (devDep)
   - next-auth@beta, @auth/prisma-adapter
   - bcrypt, @types/bcrypt
   - stripe
   - resend, @react-email/components
   - @aws-sdk/client-s3
   - zod
   - react-markdown, remark-gfm, remark-directive
   - lucide-react
   - clsx, tailwind-merge
3. shadcn/ui başlat (npx shadcn@latest init), New York stili, slate base.
4. Klasör yapısını oluştur (boş):
   - src/app/(public), src/app/(student), src/app/(admin), src/app/api
   - src/components/{ui,public,student,admin,shared}
   - src/lib, src/server/{actions,queries}, src/emails, src/types
5. .env.example oluştur (docs/03 + docs/09'daki tüm env değişkenleri).
6. .gitignore: .env.local, .env.production
7. README.md kısa proje özeti + kurulum adımları.

ÇIKTI: Oluşturduğun dosyaları özetle.
```

**Commit:** `chore: project bootstrap with Next.js, Prisma, Auth.js, Stripe, Tailwind`

---

## ADIM 2 — Prisma Schema

```
docs/02-DATABASE-SCHEMA.md oku.

1. prisma/schema.prisma — dokümandaki TAM şema (tüm modeller, enum'lar, ilişkiler, index'ler).
2. src/lib/db.ts — Prisma client singleton (dev hot reload koruması ile).
3. docker-compose.yml — sadece postgres servisi (port 5432, env'den DATABASE_URL).
4. .env.local — DATABASE_URL local docker postgres.

Migration ÇALIŞTIRMA, sadece şemayı hazırla.

ÇIKTI: schema.prisma özeti + docker-compose.yml.
```

**Elle:** `docker-compose up -d postgres && npx prisma migrate dev --name init`

**Commit:** `feat: database schema with Prisma`

---

## ADIM 3 — Seed Data

```
docs/02-DATABASE-SCHEMA.md ve docs/00-PROJECT-OVERVIEW.md oku.

prisma/seed.ts oluştur:
1. 3 paket: Bas (199 SEK / 90 gün), Standard (299 SEK / 180 gün), Premium (449 SEK / 365 gün). Öre cinsinden.
2. 6 subject (demokrati, historia, geografi, samhalle, lagar, kultur) — İsveççe isim ve açıklama.
3. Her subject için 1 örnek lesson (Markdown).
4. Her subject için 3 örnek soru (MULTIPLE_CHOICE).
5. Admin user: admin@medborgarskapsprov.se / Admin123! (bcrypt, role ADMIN, emailVerified).
6. Test student: test@example.com / Test1234! (aktif Standard pass ile).
7. System settings: site_name, support_email.

package.json'a "prisma.seed": "tsx prisma/seed.ts" ekle. tsx devDep.

ÇIKTI: seed.ts + çalıştırma talimatı.
```

**Elle:** `npx prisma db seed`

**Commit:** `feat: seed data`

---

## ADIM 4 — Auth.js Kurulumu

```
docs/03-AUTH-FLOW.md oku.

1. src/lib/auth.ts — Auth.js v5 config (Credentials + Google, PrismaAdapter, JWT, callbacks).
2. src/app/api/auth/[...nextauth]/route.ts — handlers.
3. src/middleware.ts — route protection.
4. src/lib/validators.ts — Zod: loginSchema, registerSchema, resetPasswordSchema.
5. src/types/next-auth.d.ts — Session ve User tiplerini genişlet (role, id).
6. src/server/actions/auth.ts — registerUser, requestPasswordReset, resetPassword.
7. src/server/queries/access.ts — hasActiveAccess, getActiveAccessPass.
8. src/lib/email.ts — Resend stub fonksiyonlar (Adım 5'te şablonlar).

ÇIKTI: oluşturulan dosyalar listesi + dikkat noktaları.
```

**Commit:** `feat: Auth.js setup`

---

## ADIM 5 — Email Şablonları

```
src/emails/ klasöründe React Email componentleri (İsveççe):

1. welcome.tsx — kayıt sonrası + verification link.
2. verification.tsx — email doğrulama.
3. password-reset.tsx — şifre sıfırlama.
4. payment-success.tsx — ödeme onayı.

Tasarım: temiz, minimal, brand mavi (#005FA9) accent.

src/lib/email.ts fonksiyonlarını gerçek şablonlarla bağla.

ÇIKTI: her email'in önizleme özeti.
```

**Commit:** `feat: React Email templates`

---

## ADIM 6 — Public Layout

```
docs/04-PUBLIC-SITE.md oku.

1. src/app/(public)/layout.tsx — Header + Footer wrapper.
2. src/components/public/layout/Header.tsx — Logo, nav, "Logga in" + "Registrera" butonlar, mobil hamburger.
3. src/components/public/layout/Footer.tsx — 3 kolon, copyright, sosyal medya.
4. src/components/public/layout/MobileMenu.tsx — slide-in.
5. src/components/public/layout/CookieBanner.tsx — 3 buton, localStorage.
6. globals.css'e brand renkleri (CSS variables).
7. Tailwind config'e brand renkleri.
8. tailwindcss-typography plugin.

shadcn/ui: button, dropdown-menu, sheet.

ÇIKTI: yarn dev'de ne göreceğim.
```

**Commit:** `feat: public layout`

---

## ADIM 7 — Ana Sayfa + Statik

```
docs/04-PUBLIC-SITE.md sayfa detayları.

1. src/app/(public)/page.tsx — Ana sayfa (Hero, yeni yasa, özellik kartları, nasıl çalışır, konu önizleme, fiyat teaser, FAQ özet, final CTA).
2. src/components/public/home/ — her bölüm ayrı component.
3. /om-oss/page.tsx
4. /sa-fungerar-det/page.tsx
5. /faq/page.tsx — kategorili akordeon.
6. /kontakt/page.tsx — form + Server Action.
7. /villkor, /integritetspolicy, /cookies — taslak.

Tüm metinler İsveççe. SEO meta her sayfada.

shadcn/ui: accordion, card, separator.

ÇIKTI: hangi URL'lere bakılacak.
```

**Commit:** `feat: home and static pages`

---

## ADIM 8 — Auth Sayfaları

```
docs/03-AUTH-FLOW.md oku.

1. (public)/(auth)/layout.tsx — sade layout.
2. /logga-in/page.tsx — login form.
3. /registrera/page.tsx — register form (email, password, password confirm, terms).
4. /glomt-losenord/page.tsx
5. /aterstall-losenord/page.tsx (?token=xxx)
6. /verifiera-email/page.tsx
7. /verifiera-email-skickad/page.tsx

Her form Server Action. shadcn/ui: form, input, label, alert.

ÇIKTI: end-to-end kayıt akışı.
```

**Commit:** `feat: auth pages`

---

## ADIM 9 — Fiyatlandırma

```
docs/04-PUBLIC-SITE.md priser bölümü.

1. /priser/page.tsx — 3 paket kartı, karşılaştırma tablosu, SSS, garanti notu.
2. PriceCard.tsx — Server Component, DB'den paket çek.
3. ComparisonTable.tsx
4. "Välj" butonu: logged-out → /registrera, logged-in → /panel/kop.

Schema.org Product structured data.

ÇIKTI: paketler DB'den geliyor mu doğrula.
```

**Commit:** `feat: pricing page`

---

## ADIM 10 — Öğrenci Panel Layout + Dashboard

```
docs/05-STUDENT-PANEL.md oku.

1. (student)/layout.tsx — auth + AccessPass kontrolü (admin bypass), sidebar + header.
2. StudentSidebar.tsx — nav linkler.
3. StudentHeader.tsx — search, pass durumu, user dropdown.
4. /panel/page.tsx — Dashboard:
   - Hoş geldin selamı
   - Aktif pass kartı (kalan gün)
   - Bugünün önerisi
   - 4 hızlı eylem kartı
   - Son aktivite (V1.0 boş state)
5. src/server/queries/dashboard.ts — getDashboardData(userId).

shadcn/ui: progress, badge.

ÇIKTI: test@example.com ile /panel'i göstereceğin akış.
```

**Commit:** `feat: student panel layout + dashboard`

---

## ADIM 11 — Subjects + Lessons (Read)

```
docs/05-STUDENT-PANEL.md oku.

1. /panel/amnen/page.tsx — subject kart grid.
2. /panel/amnen/[slug]/page.tsx — subject detay + lesson listesi + "Konu quiz".
3. /panel/amnen/[slug]/lektion/[id]/page.tsx — lesson okuma:
   - Markdown render (react-markdown + remark-gfm + remark-directive)
   - Custom directive bileşenleri: ::info, ::warning, ::tip, ::example
   - "Markera som klar" butonu
   - Önceki/Sonraki navigasyon
4. src/server/actions/lesson.ts — markLessonComplete, updateLessonProgress.
5. src/components/shared/MarkdownContent.tsx — reusable renderer (prose).

ÇIKTI: seed örnek lessonlara URL.
```

**Commit:** `feat: subjects and lessons reading`

---

## ADIM 12 — Sınav Motoru Backend

```
docs/07-EXAM-ENGINE.md TAMAMINI oku.

1. src/lib/sm2.ts — calculateSM2.
2. src/lib/adaptive.ts — selectAdaptiveQuestions.
3. src/lib/exam-distribution.ts — MOCK_EXAM_DISTRIBUTION.
4. src/server/actions/exam.ts:
   - startTopicQuiz, startFullMock, startAdaptive
   - saveAnswer, submitExam, abandonExam
   - cleanupAbandonedAttempts (lazy)
5. src/server/queries/exam.ts:
   - getActiveAttempt
   - getAttemptForSolving (isCorrect/explanation YOK)
   - getAttemptResult (submit sonrası tam veri)
   - getExamHistory
6. src/lib/exam-helpers.ts — formatTime, calculateScore.

ÖNEMLİ:
- isCorrect + explanation submit OLMADAN client'a gönderilmez
- Tüm action'larda auth + ownership check
- submitExam transaction + question stats update

ÇIKTI: her fonksiyon 1 cümle.
```

**Commit:** `feat: exam engine - topic quiz, full mock, adaptive, SM-2`

---

## ADIM 13 — Sınav Çözüm UI

```
docs/05-STUDENT-PANEL.md sınav bölümü.

1. /panel/prov/page.tsx — Sınav merkezi (3 mod kartı + son skorlar).
2. /panel/prov/nytt/page.tsx — yeni sınav (URL ?type=...):
   - Moda göre form
   - Server Action → attemptId → redirect
3. /panel/prov/[attemptId]/page.tsx — Server Component, attempt + sorular (isCorrect yok) çek, ExamSolver'a ilet.
4. ExamSolver.tsx (client):
   - Soru gösterimi
   - Önceki/Sonraki/Hoppa över
   - Soru grid (cevaplananlar yeşil)
   - ExamTimer (varsa)
   - Auto-save (debounced)
   - "Slutför" → submitExam → redirect
5. ExamTimer.tsx — geri sayım, 5dk uyarı, 0'da auto-submit.
6. QuestionCard.tsx — radio seçenekler.
7. /panel/prov/resultat/[attemptId]/page.tsx:
   - Toplam skor + geçti/kaldı
   - Konu bazlı breakdown
   - Tüm sorular: cevabın, doğru, açıklama
   - "Gör om", "Träna svaga", "Tillbaka"

shadcn/ui: radio-group, dialog.

ÇIKTI: E2E test akışı.
```

**Commit:** `feat: exam solving UI`

---

## ADIM 14 — Flashcard Sistemi

```
docs/05-STUDENT-PANEL.md flashcard + docs/07 SM-2.

1. src/server/actions/flashcard.ts — rateFlashcard (SM-2 + upsert).
2. src/server/queries/flashcard.ts:
   - getDueFlashcards (due + yeni mix)
   - getDeckList (tüm deck'ler + progress)
   - getDeckCards
3. /panel/flashcards/page.tsx — deck listesi + "Studera idag".
4. /panel/flashcards/idag/page.tsx — tüm due kartlar.
5. /panel/flashcards/studera/[deckId]/page.tsx — deck çalışma.
6. FlashcardStudy.tsx (client) — state machine:
   - Kart önyüz
   - "Visa svar"
   - 4 değerlendirme butonu
   - rateFlashcard → sonraki kart
   - Bitince özet
7. FlashcardItem.tsx (flip animation opsiyonel).

ÇIKTI: SM-2'nin ilk 3 review'daki davranışı tablo ile.
```

**Commit:** `feat: flashcard system with SM-2`

---

## ADIM 15 — Stripe Ödeme

```
docs/09-PAYMENT-INTEGRATION.md TAMAMINI oku.

1. src/lib/stripe.ts — Stripe client.
2. src/server/actions/payment.ts — createCheckoutSession.
3. /api/webhooks/stripe/route.ts — webhook handler:
   - constructEvent imza doğrulama
   - Idempotency (AuditLog'da event.id)
   - checkout.session.completed → handleCheckoutCompleted
   - charge.refunded → handleRefund
4. src/lib/stripe-handlers.ts — transaction içinde.
5. /panel/kop/page.tsx — paket seçim (aktif pass varsa "Förläng" mesajı).
6. /panel/kop/lyckades/page.tsx — başarı, PENDING ise auto-refresh.
7. /panel/kop/avbruten/page.tsx — iptal.

ÖNEMLİ:
- Çoklu pass: existing varsa yeni pass o tarihten başlar (uzar)
- Webhook idempotent
- Transaction: Payment update + AccessPass create

ÇIKTI: test akışı (stripe listen, test kart, beklenen DB).
```

**Commit:** `feat: Stripe checkout with webhooks`

---

## ADIM 16 — Hesap Sayfaları

```
docs/05-STUDENT-PANEL.md hesap bölümü.

1. /panel/konto/page.tsx — profil:
   - Email görüntüle
   - İsim düzenleme
   - "Ta bort konto" (modal + soft delete)
2. /panel/konto/prenumeration/page.tsx — pass detayları + geçmiş + "Förläng".
3. /panel/konto/losenord/page.tsx — şifre değiştir.
4. src/server/actions/account.ts:
   - updateProfile, changePassword
   - requestAccountDeletion (deletedAt + 30 gün hard delete cron stub)

ÇIKTI: GDPR uyumu açıklaması.
```

**Commit:** `feat: account management`

---

## ADIM 17 — İstatistikler

```
1. recharts yükle.
2. src/server/queries/stats.ts:
   - getUserStats
   - getDailyAccuracy
   - getSubjectPerformance
   - getExamScoreTrend
3. /panel/statistik/page.tsx:
   - 4 KPI kart
   - Line chart: 30 gün doğruluk
   - Radar chart: konu performansı
   - Line chart: sınav trendi
   - Tahmini hazırlık mesajı
4. src/components/student/stats/ — chart componentleri.

Boş data state'i de işle.

ÇIKTI: recharts seçimi gerekçesi.
```

**Commit:** `feat: statistics with charts`

---

## ADIM 18 — Admin Layout + Dashboard

```
docs/06-ADMIN-PANEL.md oku.

1. (admin)/layout.tsx — auth + role ADMIN check.
2. AdminSidebar.tsx — gruplu nav.
3. AdminHeader.tsx — "Admin" badge, "Visa som student".
4. /admin/page.tsx:
   - 4 KPI kart
   - 30 gün kayıt + satış grafiği
   - Hızlı aksiyon butonları
   - Son aktivite
5. src/server/queries/admin/dashboard.ts.

ÇIKTI: admin/student rolleri doğrula.
```

**Commit:** `feat: admin layout + dashboard`

---

## ADIM 19 — Admin Kullanıcı Yönetimi

```
1. DataTable.tsx — TanStack Table tabanlı (@tanstack/react-table yükle).
2. /admin/anvandare/page.tsx — liste + filtreler.
3. /admin/anvandare/[id]/page.tsx — 5 sekme (Genel, Aboneliği, Sınav geçmişi, Ödemeler, Audit).
4. src/server/actions/admin/users.ts:
   - grantManualAccessPass(userId, packageId, durationDays?, reason)
   - changeUserRole, softDeleteUser, hardDeleteUser
5. Tüm admin işlemleri AuditLog.

shadcn/ui: tabs, dialog.

ÇIKTI: Manuel pass verme flow test.
```

**Commit:** `feat: admin user management`

---

## ADIM 20 — Admin İçerik (Subjects, Lessons)

```
1. /admin/amnen/page.tsx — drag-drop sıralama.
2. /admin/amnen/ny ve [id] — subject CRUD.
3. MarkdownEditor.tsx — reusable:
   - Sol: textarea
   - Sağ: canlı önizleme
   - Toolbar: bold, italic, heading, list, link, image, table, directives
4. ImageUploader.tsx — DO Spaces drag-drop.
5. src/lib/s3.ts — DO Spaces client (AWS SDK).
6. /api/upload/route.ts — image upload (admin only).
7. /admin/lektioner/page.tsx — filtreli liste.
8. /admin/lektioner/ny ve [id] — lesson editör.
9. src/server/actions/admin/content.ts.

ÇIKTI: markdown editör senkron çalışıyor.
```

**Commit:** `feat: admin content for subjects and lessons`

---

## ADIM 21 — Admin Soru Yönetimi

```
1. /admin/fragor/page.tsx — DataTable, filtreler, toplu eylemler.
2. /admin/fragor/ny ve [id] — soru editör:
   - Konu, tip, zorluk
   - Markdown metin + görsel
   - Seçenekler (MC: 2-4, TF: sabit)
   - Açıklama, kaynak, tag'ler
   - İstatistik yan panel
3. /admin/fragor/importera/page.tsx — CSV import:
   - Template indirme
   - Upload + önizleme + validation
   - "Importera" → batch
4. src/server/actions/admin/questions.ts:
   - CRUD, bulkPublishQuestions, importQuestionsFromCSV

ÇIKTI: CSV template örnek.
```

**Commit:** `feat: admin question management + bulk import`

---

## ADIM 22 — Admin Flashcards + Sınav

```
1. /admin/flashcards/page.tsx — deck listesi.
2. /admin/flashcards/[deckId]/page.tsx — kartlar + ekleme.
3. FlashcardForm.tsx — modal (front, back, hint, image).
4. CSV bulk import (front,back,hint).
5. /admin/prov/page.tsx — Exam listesi.
6. /admin/prov/ny ve [id] — Exam oluşturma (tip, başlık, soru sayısı, süre, geçer not).
7. src/server/actions/admin/flashcards.ts, admin/exams.ts.

ÇIKTI: TOPIC_QUIZ exam tanımla.
```

**Commit:** `feat: admin flashcards + exams`

---

## ADIM 23 — Admin Ödemeler + Paketler

```
1. /admin/betalningar/page.tsx — DataTable, filtreler, "Stripe'da aç", "İade et".
2. src/server/actions/admin/payments.ts:
   - refundPayment (Stripe refund + AccessPass REFUNDED)
   - resendReceipt
3. /admin/paket/page.tsx — 3 paket kartı, fiyat/süre düzenleme.
4. src/server/actions/admin/packages.ts:
   - updatePackage (Stripe Price oluştur)
5. /admin/statistik/page.tsx — detaylı stats.

ÇIKTI: iade test kart ile.
```

**Commit:** `feat: admin payments + packages + stats`

---

## ADIM 24 — Admin Blog + Ayarlar

```
1. /admin/blogg/page.tsx — blog listesi.
2. /admin/blogg/ny ve [id] — blog editör.
3. /blogg/page.tsx — public blog listesi.
4. /blogg/[slug]/page.tsx — public blog yazı (SSG + ISR).
5. /admin/installningar/page.tsx — SystemSetting key-value.
6. /admin/loggar/page.tsx — AuditLog filtreli.
7. src/server/actions/admin/blog.ts, admin/settings.ts.

ÇIKTI: blog public'te görünüyor.
```

**Commit:** `feat: admin blog + settings`

---

## ADIM 25 — SEO + Sitemap

```
1. next-sitemap yükle ve config.
2. Tüm public sayfalarda OG + Twitter meta.
3. JSON-LD structured data:
   - / → Organization
   - /priser → Product
   - /faq → FAQPage
   - Blog → BlogPosting
4. robots.txt (/panel, /admin disallow).
5. public/og-image.png placeholder.
6. Performance:
   - Tüm görseller next/image
   - Font preload (Inter)
   - Lazy load below-the-fold
7. Lighthouse hedef: 90+ Performance, 95+ A11y, 100 SEO.

ÇIKTI: lighthouse raporu özeti.
```

**Commit:** `feat: SEO + performance`

---

## ADIM 26 — Monitoring

```
1. @sentry/nextjs yükle + config.
2. ErrorBoundary global (app/error.tsx, app/global-error.tsx).
3. Plausible Analytics script.
4. /api/health endpoint.
5. Stripe webhook errors → Sentry.
6. Server Action errors → Sentry capture.

ÇIKTI: test error gönder.
```

**Commit:** `feat: Sentry + Plausible`

---

## ADIM 27 — Production Deployment

```
docs/10-DEPLOYMENT.md oku.

1. Dockerfile (multi-stage).
2. next.config.ts: output: "standalone".
3. docker-compose.prod.yml (app + caddy).
4. Caddyfile.
5. scripts/deploy.sh.
6. scripts/db-backup.sh.
7. .env.production.example.
8. .dockerignore.
9. README.md deployment talimatları.

10. CHECKLIST.md:
    - [ ] DO Droplet/DB/Spaces oluşturuldu
    - [ ] Domain DNS ayarlandı
    - [ ] SSH key kuruldu
    - [ ] UFW + fail2ban
    - [ ] Docker kuruldu
    - [ ] Repo clone
    - [ ] .env.production dolduruldu
    - [ ] İlk migration
    - [ ] Seed (admin user)
    - [ ] Stripe live webhook
    - [ ] Resend domain doğrulandı
    - [ ] Sentry project
    - [ ] Plausible domain
    - [ ] Test ödeme
    - [ ] SSL aktif
    - [ ] Backup cron

ÇIKTI: deployment adımları sıralı.
```

**Commit:** `feat: production deployment config`

---

## ADIM 28 — Final Test + İçerik

**Manuel iş, kod değil:**

1. **E2E manuel test:**
   - Kayıt → email doğrulama → giriş
   - Paket satın al (test kart) → AccessPass
   - Lesson okuma → tamamlama
   - 3 sınav modu → submit → sonuç
   - Flashcard → SM-2 doğru çalışıyor mu
   - İstatistik
   - Admin: CRUD ekranları
   - Admin: manuel pass + iade
   - Logout

2. **İçerik üretimi (Claude ile):**
   - Resmi belgeleri paylaş
   - Lesson taslakları üret
   - Soru havuzu (30+ per konu)
   - Flashcard deck'leri

3. **Hukuki gözden geçirme:**
   - Şartlar, gizlilik, çerez politikası

4. **Pre-launch:**
   - 5-10 beta tester
   - Geri bildirim
   - Kritik bug fix

5. **Launch!**

---

## Genel İpuçları

### Her adımdan önce
- İlgili dokümanları oku.
- Mevcut kodu kontrol et.
- Beklenmeyen değişiklik varsa Claude Code'a sor.

### Her adımdan sonra
```bash
npm run typecheck
npm run lint
git add . && git commit -m "..."
```

### Hata aldığında
1. Hata mesajını tam ver.
2. Önceki adımı değiştirme — yeni adım olarak işle.
3. Migration konfliği: `npx prisma migrate reset` (dev'de).

### Performans
- `npm run build` her büyük adımdan sonra.
- Bundle size kontrol.

### Versiyon kontrolü
- Feature branch'ler.
- PR ile main'e merge.
- Tag: `v0.1.0`, `v0.2.0`, `v1.0.0`.

---

## Tahmini Süreler

| Adımlar | Süre |
|---|---|
| 1-5 (temel altyapı) | 1-2 gün |
| 6-9 (public site) | 1-2 gün |
| 10-14 (öğrenci paneli + sınav + flashcard) | 4-6 gün |
| 15 (Stripe) | 1-2 gün |
| 16-17 (hesap + istatistik) | 1 gün |
| 18-24 (admin paneli) | 4-6 gün |
| 25-27 (SEO + monitoring + deployment) | 2-3 gün |
| 28 (test + içerik) | 5-10 gün |
| **TOPLAM** | **~3-5 hafta kod + 1-2 hafta içerik** |

---

## V1.1 Yol Haritası

- Daha fazla içerik (500+ soru)
- Forum / community
- Mobil PWA optimizasyonu
- Swish ödeme
- BankID giriş
- Çoklu dil (Engelska, Arabiska, Persiska)
- Push notification (hatırlatma)
- Affiliate programı
- B2B (SFI kursları için toplu lisans)

Başarılar! 🚀
