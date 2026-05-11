# 02 — Veritabanı Şeması

## Genel Yaklaşım

- **PostgreSQL 16** + **Prisma ORM**
- Tüm ID'ler `cuid()` (sıralı değil, güvenli)
- Tüm tablolarda `createdAt` ve `updatedAt`
- Silmesi gereken kritik veriler için soft delete (`deletedAt`)
- Para birimleri **integer** olarak `öre` cinsinden tutulur (299.00 SEK = 29900)
- Tarih/zaman **UTC** saklanır, gösterimde `sv-SE`'ye çevrilir
- Enum'lar Postgres native enum olarak (Prisma `enum` ile)

## Entity-Relationship Özeti

```
User ─────────┬─── AccessPeriod (ödemeler)
              ├─── Payment
              ├─── UserAnswer
              ├─── ExamAttempt
              ├─── FlashcardReview
              └─── UserSubjectProgress

Subject ──────┬─── Lesson (1:N)
              ├─── Question (1:N)
              └─── Flashcard (1:N)

Question ─────┬─── QuestionOption (1:N — şıklar)
              ├─── UserAnswer (N:N user ile)
              └─── ExamQuestion (N:N exam template ile)

ExamTemplate ─┬─── ExamQuestion (manuel seçim için)
              └─── ExamAttempt (kullanıcı denemeleri)

ExamAttempt ──── UserAnswer (sınav cevapları)
```

## Tüm Modeller (Prisma Şeması)

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ============================================================
// KULLANICI VE YETKİ
// ============================================================

enum Role {
  ADMIN
  STUDENT
  GUEST
}

model User {
  id              String   @id @default(cuid())
  email           String   @unique
  emailVerified   DateTime?
  passwordHash    String?
  firstName       String?
  lastName        String?
  role            Role     @default(GUEST)
  preferredLocale String   @default("sv") // ileride çoklu dil için
  marketingOptIn  Boolean  @default(false)
  
  // Auth.js fields
  accounts        Account[]
  sessions        Session[]

  // İlişkiler
  accessPeriods         AccessPeriod[]
  payments              Payment[]
  examAttempts          ExamAttempt[]
  userAnswers           UserAnswer[]
  flashcardReviews      FlashcardReview[]
  userSubjectProgress   UserSubjectProgress[]
  passwordResetTokens   PasswordResetToken[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
  deletedAt       DateTime?

  @@index([email])
  @@index([role])
}

model Account {
  // Auth.js OAuth Provider account (Google vs.) için
  id                String  @id @default(cuid())
  userId            String
  type              String
  provider          String
  providerAccountId String
  refresh_token     String? @db.Text
  access_token      String? @db.Text
  expires_at        Int?
  token_type        String?
  scope             String?
  id_token          String? @db.Text
  session_state     String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@unique([provider, providerAccountId])
}

model Session {
  // Auth.js Session (DB strategy kullanılırsa)
  id           String   @id @default(cuid())
  sessionToken String   @unique
  userId       String
  expires      DateTime
  user         User     @relation(fields: [userId], references: [id], onDelete: Cascade)
}

model VerificationToken {
  // Auth.js email verification
  identifier String
  token      String   @unique
  expires    DateTime

  @@unique([identifier, token])
}

model PasswordResetToken {
  id        String   @id @default(cuid())
  token     String   @unique
  userId    String
  expires   DateTime
  usedAt    DateTime?
  
  user      User     @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  createdAt DateTime @default(now())

  @@index([token])
  @@index([userId])
}

// ============================================================
// ÖDEME VE ERİŞİM
// ============================================================

enum AccessStatus {
  ACTIVE
  EXPIRED
  REFUNDED
  CANCELLED
}

model AccessPlan {
  // Admin tarafından oluşturulan paketler
  id              String   @id @default(cuid())
  name            String   // "3 ay erişim"
  slug            String   @unique
  description     String?
  durationDays    Int      // 90
  priceInOre      Int      // 29900 (299 SEK)
  currency        String   @default("SEK")
  stripePriceId   String?  @unique // Stripe'ta oluşturulan price
  active          Boolean  @default(true)
  sortOrder       Int      @default(0)

  payments        Payment[]
  accessPeriods   AccessPeriod[]

  createdAt       DateTime @default(now())
  updatedAt       DateTime @updatedAt
}

enum PaymentStatus {
  PENDING
  SUCCEEDED
  FAILED
  REFUNDED
}

model Payment {
  id                      String        @id @default(cuid())
  userId                  String
  accessPlanId            String
  amountInOre             Int
  currency                String        @default("SEK")
  status                  PaymentStatus @default(PENDING)
  
  // Stripe ile ilişki
  stripeCheckoutSessionId String?       @unique
  stripePaymentIntentId   String?       @unique
  stripeChargeId          String?
  
  // Fatura bilgileri (Stripe'tan gelir)
  receiptUrl              String?
  
  metadata                Json?
  
  user                    User          @relation(fields: [userId], references: [id])
  accessPlan              AccessPlan    @relation(fields: [accessPlanId], references: [id])
  accessPeriod            AccessPeriod?
  
  paidAt                  DateTime?
  refundedAt              DateTime?
  createdAt               DateTime      @default(now())
  updatedAt               DateTime      @updatedAt

  @@index([userId])
  @@index([status])
  @@index([stripeCheckoutSessionId])
}

model AccessPeriod {
  // Kullanıcının aktif veya geçmiş erişim dönemleri
  id            String        @id @default(cuid())
  userId        String
  accessPlanId  String
  paymentId     String        @unique
  
  startsAt      DateTime
  expiresAt     DateTime
  status        AccessStatus  @default(ACTIVE)
  
  user          User          @relation(fields: [userId], references: [id])
  accessPlan    AccessPlan    @relation(fields: [accessPlanId], references: [id])
  payment       Payment       @relation(fields: [paymentId], references: [id])
  
  createdAt     DateTime      @default(now())
  updatedAt     DateTime      @updatedAt

  @@index([userId, expiresAt])
  @@index([status])
}

// ============================================================
// İÇERİK: KONULAR VE LEKTİONLAR
// ============================================================

model Subject {
  id            String     @id @default(cuid())
  slug          String     @unique // "demokrati", "historia", "lagar"
  title         String     // "Demokrati och politik"
  description   String?    @db.Text
  iconName      String?    // lucide-react ikon adı
  color         String?    // "#3b82f6"
  sortOrder     Int        @default(0)
  published     Boolean    @default(false)

  lessons       Lesson[]
  questions     Question[]
  flashcards    Flashcard[]
  userProgress  UserSubjectProgress[]

  createdAt     DateTime   @default(now())
  updatedAt     DateTime   @updatedAt

  @@index([slug])
  @@index([published])
}

model Lesson {
  id            String   @id @default(cuid())
  subjectId     String
  slug          String   
  title         String
  contentMd     String   @db.Text  // Markdown içerik
  estimatedMin  Int?     // Tahmini okuma süresi
  sortOrder     Int      @default(0)
  published     Boolean  @default(false)

  subject       Subject  @relation(fields: [subjectId], references: [id], onDelete: Cascade)

  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  @@unique([subjectId, slug])
  @@index([subjectId])
  @@index([published])
}

// ============================================================
// SORU BANKASI
// ============================================================

enum QuestionType {
  SINGLE_CHOICE   // Tek doğru cevap
  MULTI_CHOICE    // Birden fazla doğru cevap
  TRUE_FALSE      // Doğru/Yanlış
}

enum DifficultyLevel {
  EASY
  MEDIUM
  HARD
}

model Question {
  id              String          @id @default(cuid())
  subjectId       String
  type            QuestionType    @default(SINGLE_CHOICE)
  difficulty      DifficultyLevel @default(MEDIUM)
  
  textSv          String          @db.Text  // Soru metni (İsveççe)
  explanationSv   String?         @db.Text  // Açıklama (cevaptan sonra gösterilir)
  imageUrl        String?         // Opsiyonel görsel
  
  source          String?         // "Migrationsverket 2024" gibi referans
  tags            String[]        // Aramada kullanılır
  
  published       Boolean         @default(false)
  deletedAt       DateTime?

  subject         Subject         @relation(fields: [subjectId], references: [id])
  options         QuestionOption[]
  userAnswers     UserAnswer[]
  examQuestions   ExamQuestion[]

  createdAt       DateTime        @default(now())
  updatedAt       DateTime        @updatedAt

  @@index([subjectId])
  @@index([difficulty])
  @@index([published])
}

model QuestionOption {
  id          String   @id @default(cuid())
  questionId  String
  textSv      String   @db.Text
  isCorrect   Boolean  @default(false)
  sortOrder   Int      @default(0)

  question    Question @relation(fields: [questionId], references: [id], onDelete: Cascade)
  userAnswers UserAnswerOption[]

  @@index([questionId])
}

// ============================================================
// SINAV ŞABLONLARI
// ============================================================

enum ExamType {
  TOPIC_QUIZ        // Konu bazlı quiz
  FULL_SIMULATION   // Tam deneme sınavı
  ADAPTIVE          // Adaptif (dinamik üretilir)
}

model ExamTemplate {
  id                String       @id @default(cuid())
  slug              String       @unique
  title             String       // "Provsimulering 1"
  description       String?      @db.Text
  type              ExamType
  subjectId         String?      // Sadece TOPIC_QUIZ için
  
  questionCount     Int          // Kaç soru sorulacak
  durationMinutes   Int?         // Süre (null = süresiz)
  passingScore      Int          // Geçme yüzdesi (örn. 75)
  
  shuffleQuestions  Boolean      @default(true)
  shuffleOptions    Boolean      @default(true)
  
  // Soru seçim stratejisi:
  // - "random_from_subject": konudan rastgele questionCount kadar
  // - "manual": ExamQuestion ile elle eklenmiş
  // - "random_all": tüm sorulardan rastgele
  selectionStrategy String       @default("random_from_subject")
  
  published         Boolean      @default(false)

  examQuestions     ExamQuestion[]
  examAttempts      ExamAttempt[]

  createdAt         DateTime     @default(now())
  updatedAt         DateTime     @updatedAt

  @@index([type])
  @@index([published])
}

model ExamQuestion {
  // Manuel sınav şablonları için pivot
  id              String       @id @default(cuid())
  examTemplateId  String
  questionId      String
  sortOrder       Int          @default(0)

  examTemplate    ExamTemplate @relation(fields: [examTemplateId], references: [id], onDelete: Cascade)
  question        Question     @relation(fields: [questionId], references: [id])

  @@unique([examTemplateId, questionId])
  @@index([examTemplateId])
}

// ============================================================
// SINAV DENEMELERİ (Kullanıcı oturumu)
// ============================================================

enum ExamAttemptStatus {
  IN_PROGRESS
  COMPLETED
  ABANDONED
  TIMED_OUT
}

model ExamAttempt {
  id              String              @id @default(cuid())
  userId          String
  examTemplateId  String?             // Adaptif sınav için null
  type            ExamType            // ExamTemplate'tan kopyalanır (template silinse bile kalır)
  
  status          ExamAttemptStatus   @default(IN_PROGRESS)
  
  questionIds     String[]            // Bu denemede sorulan sorular (sırasıyla)
  
  scorePercent    Int?                // 0-100
  scoreCorrect    Int?
  scoreTotal      Int?
  passed          Boolean?
  
  durationSeconds Int?                // Aslında geçen süre
  
  startedAt       DateTime            @default(now())
  completedAt     DateTime?
  
  user            User                @relation(fields: [userId], references: [id])
  examTemplate    ExamTemplate?       @relation(fields: [examTemplateId], references: [id])
  answers         UserAnswer[]

  createdAt       DateTime            @default(now())
  updatedAt       DateTime            @updatedAt

  @@index([userId, status])
  @@index([userId, createdAt])
  @@index([examTemplateId])
}

// ============================================================
// KULLANICI CEVAPLARI
// ============================================================

model UserAnswer {
  // Bir kullanıcının bir soruya verdiği cevap (sınav veya quiz veya bağımsız)
  id              String      @id @default(cuid())
  userId          String
  questionId      String
  examAttemptId   String?     // Sınav dışındaysa null
  
  isCorrect       Boolean
  timeSpentMs     Int?        // Cevap için harcanan süre
  
  user            User              @relation(fields: [userId], references: [id])
  question        Question          @relation(fields: [questionId], references: [id])
  examAttempt     ExamAttempt?      @relation(fields: [examAttemptId], references: [id])
  selectedOptions UserAnswerOption[]
  
  createdAt       DateTime    @default(now())

  @@index([userId, questionId])
  @@index([examAttemptId])
  @@index([userId, createdAt])
}

model UserAnswerOption {
  // Çoktan seçmeli cevaplar için pivot (kullanıcının seçtiği şıklar)
  id              String         @id @default(cuid())
  userAnswerId    String
  questionOptionId String

  userAnswer      UserAnswer     @relation(fields: [userAnswerId], references: [id], onDelete: Cascade)
  questionOption  QuestionOption @relation(fields: [questionOptionId], references: [id])

  @@unique([userAnswerId, questionOptionId])
}

// ============================================================
// FLASHCARDS (KORT)
// ============================================================

model Flashcard {
  id          String   @id @default(cuid())
  subjectId   String
  
  frontSv     String   @db.Text  // Soru / kavram
  backSv      String   @db.Text  // Cevap / açıklama
  
  imageUrl    String?
  tags        String[]
  
  sortOrder   Int      @default(0)
  published   Boolean  @default(false)

  subject     Subject  @relation(fields: [subjectId], references: [id])
  reviews     FlashcardReview[]

  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  @@index([subjectId])
  @@index([published])
}

enum FlashcardRating {
  AGAIN     // Tekrar göster (zor)
  HARD
  GOOD
  EASY
}

model FlashcardReview {
  // Kullanıcının bir kartı kaç kez ve nasıl değerlendirdiği (basit SRS için altyapı)
  id              String          @id @default(cuid())
  userId          String
  flashcardId     String
  
  rating          FlashcardRating
  
  // Basit SRS (sonraki gösterilme tarihi)
  nextReviewAt    DateTime?
  intervalDays    Int?            @default(1)
  easeFactor      Float?          @default(2.5)
  
  user            User      @relation(fields: [userId], references: [id])
  flashcard       Flashcard @relation(fields: [flashcardId], references: [id])
  
  createdAt       DateTime  @default(now())

  @@index([userId, flashcardId])
  @@index([userId, nextReviewAt])
}

// ============================================================
// KULLANICI İLERLEMESİ (denormalize cache)
// ============================================================

model UserSubjectProgress {
  // Bir kullanıcının bir konudaki performans özeti (kolay sorgu için)
  id                  String   @id @default(cuid())
  userId              String
  subjectId           String
  
  questionsAttempted  Int      @default(0)
  questionsCorrect    Int      @default(0)
  accuracyPercent     Float    @default(0)  // 0-100
  
  lastStudiedAt       DateTime?
  
  user                User     @relation(fields: [userId], references: [id])
  subject             Subject  @relation(fields: [subjectId], references: [id])
  
  createdAt           DateTime @default(now())
  updatedAt           DateTime @updatedAt

  @@unique([userId, subjectId])
  @@index([userId])
}

// ============================================================
// SİSTEM AYARLARI VE LOG
// ============================================================

model SystemSetting {
  // Admin'in değiştirebileceği site ayarları
  key       String   @id  // "maintenance_mode", "default_plan_id" vs.
  value     String   @db.Text
  updatedAt DateTime @updatedAt
}

model AuditLog {
  // Kritik admin işlemleri için (kullanıcı silme, fiyat değiştirme vs.)
  id        String   @id @default(cuid())
  userId    String?  // Kim yaptı
  action    String   // "USER_DELETED", "PRICE_CHANGED" vs.
  target    String?  // Hedef ID
  details   Json?
  
  ipAddress String?
  userAgent String?
  
  createdAt DateTime @default(now())

  @@index([userId, createdAt])
  @@index([action])
}

// ============================================================
// BLOG (SEO için)
// ============================================================

model BlogPost {
  id            String   @id @default(cuid())
  slug          String   @unique
  title         String
  excerpt       String?  @db.Text
  contentMd     String   @db.Text
  coverImageUrl String?
  
  metaTitle       String?
  metaDescription String?
  
  published     Boolean  @default(false)
  publishedAt   DateTime?
  
  authorName    String   @default("Redaktionen")
  
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  @@index([slug])
  @@index([published, publishedAt])
}

// ============================================================
// İLETİŞİM FORMU
// ============================================================

enum ContactStatus {
  NEW
  IN_PROGRESS
  RESOLVED
}

model ContactMessage {
  id          String        @id @default(cuid())
  name        String
  email       String
  subject     String?
  message     String        @db.Text
  
  status      ContactStatus @default(NEW)
  adminNote   String?       @db.Text
  
  createdAt   DateTime      @default(now())
  updatedAt   DateTime      @updatedAt

  @@index([status, createdAt])
}
```

## Önemli Hesaplamalar (Türetilmiş Veriler)

### "Aktif erişim mi?" sorgusu

```ts
// src/server/services/subscriptionService.ts
export async function hasActiveAccess(userId: string): Promise<boolean> {
  const now = new Date();
  const active = await db.accessPeriod.findFirst({
    where: {
      userId,
      status: "ACTIVE",
      startsAt: { lte: now },
      expiresAt: { gt: now },
    },
    select: { id: true },
  });
  return !!active;
}
```

### Kullanıcı genel doğruluk yüzdesi

```sql
SELECT 
  COUNT(*) FILTER (WHERE "isCorrect") * 100.0 / NULLIF(COUNT(*), 0) AS accuracy
FROM "UserAnswer"
WHERE "userId" = $1;
```

### Zayıf konular (adaptif algoritma için)

```sql
SELECT 
  s.id, s.title, p."accuracyPercent"
FROM "Subject" s
LEFT JOIN "UserSubjectProgress" p 
  ON p."subjectId" = s.id AND p."userId" = $1
WHERE s.published = true
ORDER BY COALESCE(p."accuracyPercent", 0) ASC
LIMIT 3;
```

## Seed Verisi (geliştirme için)

`prisma/seed.ts`:
- 1 admin kullanıcı (`admin@medborgarskapsprov.se`)
- 3 test öğrenci (biri aktif erişimli, biri süresi dolmuş, biri ödeme yapmamış)
- 5 konu (Demokrati, Historia, Lagar, Samhälle, Vardagsliv)
- Her konuda 2 lesson
- Her konuda 10 soru (4 şıklı)
- Her konuda 5 flashcard
- 3 ExamTemplate (TOPIC_QUIZ, FULL_SIMULATION, ADAPTIVE)
- 1 AccessPlan (3 ay - 299 SEK)

## Index Stratejisi

| Tablo | Index | Sebep |
|---|---|---|
| User | email | Login lookup |
| AccessPeriod | (userId, expiresAt) | Erişim kontrolü |
| UserAnswer | (userId, questionId) | Soru tekrar etmeme |
| UserAnswer | (userId, createdAt) | Aktivite listesi |
| Question | (subjectId, published) | Konu sorularını çekme |
| ExamAttempt | (userId, createdAt) | Geçmiş sınavlar |

## Yedekleme Stratejisi

- DigitalOcean Managed PostgreSQL: günlük otomatik backup (7 gün retention)
- Haftalık manuel `pg_dump` → DO Spaces
- Geri yükleme prosedürü `10-DEPLOYMENT.md` içinde dokümante

## Sonraki Adım

`docs/03-AUTH-FLOW.md` → kayıt, giriş, rol akışları detaylı.
