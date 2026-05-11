# 07 — Sınav Motoru

## Tasarım Prensipleri

1. **Server tek doğruluk kaynağıdır.** Skor hesaplama, süre kontrolü, soru sırası — hepsi server'da.
2. **Cevaplar immutable.** Bir kez verilen cevap değişmez; deneme bittiğinde sonuç kilitlenir.
3. **Sınav durumu DB'de.** Sayfa yenilense, browser kapansa, geri dönüldüğünde state restore edilir.
4. **Cheating yapısal olarak engellenmiş.** Doğru cevaplar client'a gönderilmez (sınav bitmeden).
5. **Deterministik test edilebilir.** Soru seçimi seed'li (testler için reproducible).

## Çalışma Modları Karşılaştırması

| Mod | Soru Seçimi | Süre | Skor | DB Kaydı | Sonuç Sayfası |
|---|---|---|---|---|---|
| **Flashcard** | Konu kartları | Yok | Yok | FlashcardReview | Yok (sürekli akar) |
| **Topic Quiz** | Konudan rastgele 10-20 | Yok (önerilen) | Var | UserAnswer + ExamAttempt | Var |
| **Full Simulation** | Şablona göre 40 | Var (45-60 dk) | Var, geçti/kaldı | UserAnswer + ExamAttempt | Detaylı |
| **Adaptif** | Algoritmaya göre 15 | Yok | Var | UserAnswer + ExamAttempt | İlerleme karşılaştırması |

## Sınav Başlatma (`startExam`)

```ts
// src/server/services/examService.ts
type StartExamInput = {
  userId: string;
  examTemplateId?: string;  // null ise adaptif
  type: ExamType;
};

async function startExam(input: StartExamInput) {
  // 1. Aktif erişim kontrolü
  if (!(await hasActiveAccess(input.userId))) {
    throw new Error("NO_ACTIVE_ACCESS");
  }

  // 2. Şablonu yükle (varsa)
  const template = input.examTemplateId
    ? await db.examTemplate.findUniqueOrThrow({ 
        where: { id: input.examTemplateId, published: true } 
      })
    : null;

  // 3. Soruları seç
  let questionIds: string[];
  if (input.type === "ADAPTIVE") {
    questionIds = await selectAdaptiveQuestions(input.userId, 15);
  } else if (template) {
    questionIds = await selectQuestionsForTemplate(template);
  } else {
    throw new Error("INVALID_INPUT");
  }

  // 4. ExamAttempt oluştur
  const attempt = await db.examAttempt.create({
    data: {
      userId: input.userId,
      examTemplateId: template?.id,
      type: input.type,
      questionIds,
      status: "IN_PROGRESS",
      startedAt: new Date(),
    },
  });

  return { attemptId: attempt.id, questionIds };
}
```

## Soru Seçim Stratejileri

### A. Random from Subject

```ts
async function selectFromSubject(subjectId: string, count: number): Promise<string[]> {
  // PostgreSQL native random — bizim ölçeğimizde (~1000 soru) yeterli
  const questions = await db.$queryRaw<{ id: string }[]>`
    SELECT id FROM "Question"
    WHERE "subjectId" = ${subjectId} 
      AND published = true 
      AND "deletedAt" IS NULL
    ORDER BY random()
    LIMIT ${count}
  `;
  return questions.map(q => q.id);
}
```

### B. Manual (template'ten)

```ts
async function selectFromTemplate(templateId: string): Promise<string[]> {
  const examQuestions = await db.examQuestion.findMany({
    where: { examTemplateId: templateId },
    orderBy: { sortOrder: "asc" },
    select: { questionId: true },
  });
  const ids = examQuestions.map(eq => eq.questionId);
  
  const template = await db.examTemplate.findUnique({ where: { id: templateId } });
  return template?.shuffleQuestions ? shuffle(ids) : ids;
}
```

### C. Adaptif Algoritma

```ts
async function selectAdaptiveQuestions(userId: string, count: number): Promise<string[]> {
  // 1. Kullanıcının konu bazlı performansını al
  const subjectProgress = await db.userSubjectProgress.findMany({
    where: { userId },
    include: { subject: true },
  });
  
  // 2. Hiç çalışmamışsa: her konudan eşit dağılım
  if (subjectProgress.length === 0) {
    return selectFromAllSubjects(count);
  }
  
  // 3. Zayıf konulara daha çok ağırlık ver
  // Score: 100 - accuracy (yüksek = daha çok soru gerekir)
  const weights = subjectProgress.map(p => ({
    subjectId: p.subjectId,
    weight: 100 - p.accuracyPercent,
    questionsAttempted: p.questionsAttempted,
  }));
  
  // 4. Hiç görmediği veya az gördüğü konulara ekstra ağırlık
  weights.forEach(w => {
    if (w.questionsAttempted < 5) w.weight += 30;
  });
  
  // 5. Ağırlığa göre soru dağılımını hesapla
  const totalWeight = weights.reduce((sum, w) => sum + w.weight, 0);
  const distribution = weights.map(w => ({
    subjectId: w.subjectId,
    questionCount: Math.max(1, Math.round((w.weight / totalWeight) * count)),
  }));
  
  // 6. Her konudan soru çek
  const allQuestionIds: string[] = [];
  for (const d of distribution) {
    const ids = await selectQuestionsForUserInSubject(userId, d.subjectId, d.questionCount);
    allQuestionIds.push(...ids);
  }
  
  return shuffle(allQuestionIds).slice(0, count);
}

async function selectQuestionsForUserInSubject(
  userId: string, 
  subjectId: string, 
  count: number
): Promise<string[]> {
  // Öncelik sırası:
  // 1. Daha önce yanlış cevaplanmış (en son yanlış)
  // 2. Hiç görmediği
  // 3. Doğru cevapladığı (en eski tarihli)
  // Son 24 saatte sorulanlar hariç tutulur (çeşitlilik)
  
  const recentQuestionIds = await db.userAnswer.findMany({
    where: { 
      userId, 
      createdAt: { gte: new Date(Date.now() - 24*60*60*1000) },
      question: { subjectId },
    },
    select: { questionId: true },
    distinct: ["questionId"],
  }).then(rows => rows.map(r => r.questionId));
  
  const result = await db.$queryRaw<{ id: string }[]>`
    SELECT q.id
    FROM "Question" q
    LEFT JOIN LATERAL (
      SELECT "isCorrect", "createdAt"
      FROM "UserAnswer"
      WHERE "userId" = ${userId} AND "questionId" = q.id
      ORDER BY "createdAt" DESC
      LIMIT 1
    ) ua ON true
    WHERE q."subjectId" = ${subjectId}
      AND q.published = true
      AND q."deletedAt" IS NULL
      AND NOT (q.id = ANY(${recentQuestionIds}))
    ORDER BY 
      CASE WHEN ua."isCorrect" = false THEN 1 
           WHEN ua IS NULL THEN 2 
           ELSE 3 END,
      ua."createdAt" ASC NULLS FIRST,
      random()
    LIMIT ${count}
  `;
  
  return result.map(r => r.id);
}
```

## Cevap Kaydetme (`saveAnswer`)

```ts
type SaveAnswerInput = {
  userId: string;
  examAttemptId: string;
  questionId: string;
  selectedOptionIds: string[];
  timeSpentMs?: number;
};

async function saveAnswer(input: SaveAnswerInput) {
  return await db.$transaction(async (tx) => {
    // 1. Attempt'ı doğrula
    const attempt = await tx.examAttempt.findUniqueOrThrow({
      where: { id: input.examAttemptId },
    });
    if (attempt.userId !== input.userId) throw new Error("FORBIDDEN");
    if (attempt.status !== "IN_PROGRESS") throw new Error("ATTEMPT_CLOSED");
    if (!attempt.questionIds.includes(input.questionId)) {
      throw new Error("QUESTION_NOT_IN_ATTEMPT");
    }
    
    // 2. Süre kontrolü (varsa)
    if (attempt.examTemplateId) {
      const template = await tx.examTemplate.findUnique({ 
        where: { id: attempt.examTemplateId } 
      });
      if (template?.durationMinutes) {
        const elapsedMin = (Date.now() - attempt.startedAt.getTime()) / 1000 / 60;
        if (elapsedMin > template.durationMinutes) {
          throw new Error("TIME_EXPIRED");
        }
      }
    }
    
    // 3. Cevabın doğruluğunu hesapla
    const options = await tx.questionOption.findMany({
      where: { questionId: input.questionId },
    });
    const correctIds = options.filter(o => o.isCorrect).map(o => o.id).sort();
    const selectedSorted = [...input.selectedOptionIds].sort();
    const isCorrect = arraysEqual(selectedSorted, correctIds);
    
    // 4. Mevcut cevap varsa sil (kullanıcı değiştiriyor olabilir)
    await tx.userAnswer.deleteMany({
      where: {
        userId: input.userId,
        examAttemptId: input.examAttemptId,
        questionId: input.questionId,
      },
    });
    
    // 5. Yeni cevabı yaz
    await tx.userAnswer.create({
      data: {
        userId: input.userId,
        questionId: input.questionId,
        examAttemptId: input.examAttemptId,
        isCorrect,
        timeSpentMs: input.timeSpentMs,
        selectedOptions: {
          create: input.selectedOptionIds.map(oid => ({ 
            questionOptionId: oid 
          })),
        },
      },
    });
    
    return { saved: true };
  });
}
```

## Sınav Bitirme (`submitExam`)

```ts
async function submitExam(userId: string, attemptId: string) {
  return await db.$transaction(async (tx) => {
    const attempt = await tx.examAttempt.findUniqueOrThrow({
      where: { id: attemptId },
      include: { answers: true, examTemplate: true },
    });
    
    if (attempt.userId !== userId) throw new Error("FORBIDDEN");
    if (attempt.status !== "IN_PROGRESS") throw new Error("ALREADY_SUBMITTED");
    
    // 1. Skor hesapla
    const totalQuestions = attempt.questionIds.length;
    const correctCount = attempt.answers.filter(a => a.isCorrect).length;
    const scorePercent = Math.round((correctCount / totalQuestions) * 100);
    const passed = attempt.examTemplate 
      ? scorePercent >= attempt.examTemplate.passingScore 
      : null;
    
    // 2. Süre hesapla
    const durationSeconds = Math.floor(
      (Date.now() - attempt.startedAt.getTime()) / 1000
    );
    
    // 3. ExamAttempt güncelle
    const updated = await tx.examAttempt.update({
      where: { id: attemptId },
      data: {
        status: "COMPLETED",
        completedAt: new Date(),
        scorePercent,
        scoreCorrect: correctCount,
        scoreTotal: totalQuestions,
        passed,
        durationSeconds,
      },
    });
    
    // 4. UserSubjectProgress'i güncelle
    await updateSubjectProgress(tx, userId, attempt.answers);
    
    return updated;
  });
}
```

## UserSubjectProgress Güncelleme

```ts
async function updateSubjectProgress(tx: any, userId: string, answers: UserAnswer[]) {
  const questionToSubject = await tx.question.findMany({
    where: { id: { in: answers.map(a => a.questionId) } },
    select: { id: true, subjectId: true },
  });
  const map = new Map(questionToSubject.map((q: any) => [q.id, q.subjectId]));
  
  const subjectStats = new Map<string, { total: number; correct: number }>();
  for (const a of answers) {
    const sid = map.get(a.questionId);
    if (!sid) continue;
    const s = subjectStats.get(sid) ?? { total: 0, correct: 0 };
    s.total++;
    if (a.isCorrect) s.correct++;
    subjectStats.set(sid, s);
  }
  
  for (const [subjectId, { total, correct }] of subjectStats) {
    const existing = await tx.userSubjectProgress.findUnique({
      where: { userId_subjectId: { userId, subjectId } },
    });
    
    const newAttempted = (existing?.questionsAttempted ?? 0) + total;
    const newCorrect = (existing?.questionsCorrect ?? 0) + correct;
    const newAccuracy = (newCorrect / newAttempted) * 100;
    
    await tx.userSubjectProgress.upsert({
      where: { userId_subjectId: { userId, subjectId } },
      create: {
        userId,
        subjectId,
        questionsAttempted: newAttempted,
        questionsCorrect: newCorrect,
        accuracyPercent: newAccuracy,
        lastStudiedAt: new Date(),
      },
      update: {
        questionsAttempted: newAttempted,
        questionsCorrect: newCorrect,
        accuracyPercent: newAccuracy,
        lastStudiedAt: new Date(),
      },
    });
  }
}
```

## Süre Yönetimi

İki yaklaşım:

**A) Lazy (MVP)**: Kullanıcı bir aksiyon yaptığında server süre kontrolü yapar; süre dolmuşsa otomatik submit ve status=TIMED_OUT.

**B) Cron job (Faz 2)**: Periyodik (her 5 dk) IN_PROGRESS olup süresi dolmuş attempt'ları kapatır.

MVP'de A kullanılır.

## Timer (Client + Server)

```tsx
// Client tarafı sadece UI için
function ExamTimer({ startedAt, durationMinutes, onExpire }) {
  const [remaining, setRemaining] = useState(0);
  
  useEffect(() => {
    const tick = () => {
      const elapsed = (Date.now() - new Date(startedAt).getTime()) / 1000;
      const total = durationMinutes * 60;
      const remain = Math.max(0, total - elapsed);
      setRemaining(remain);
      if (remain === 0) onExpire();
    };
    tick();
    const id = setInterval(tick, 1000);
    return () => clearInterval(id);
  }, [startedAt, durationMinutes]);
  
  return <div className={remaining < 300 ? "text-red-600" : ""}>
    {formatTime(remaining)}
  </div>;
}
```

Server her cevap kaydetme veya submit isteğinde süre kontrolünü tekrar yapar.

## Flashcard SRS (Spaced Repetition) — Basit SM-2

```ts
function calculateNextReview(
  rating: FlashcardRating, 
  currentInterval: number, 
  currentEase: number
): { intervalDays: number; easeFactor: number; nextReviewAt: Date } {
  let newEase = currentEase;
  let newInterval = currentInterval;
  
  switch (rating) {
    case "AGAIN":
      newInterval = 0;
      newEase = Math.max(1.3, currentEase - 0.2);
      break;
    case "HARD":
      newInterval = Math.max(1, Math.round(currentInterval * 1.2));
      newEase = Math.max(1.3, currentEase - 0.15);
      break;
    case "GOOD":
      newInterval = Math.round(currentInterval * currentEase);
      break;
    case "EASY":
      newInterval = Math.round(currentInterval * currentEase * 1.3);
      newEase = currentEase + 0.15;
      break;
  }
  
  const nextReviewAt = new Date(Date.now() + newInterval * 24 * 60 * 60 * 1000);
  return { intervalDays: newInterval, easeFactor: newEase, nextReviewAt };
}
```

## Test Edilecek Senaryolar (Vitest)

```ts
describe("examService", () => {
  it("doğru cevap doğru kaydedilir");
  it("yanlış cevap yanlış kaydedilir");
  it("multi-choice'da hepsi doğru seçilmeden doğru sayılmaz");
  it("aktif erişimi olmayan kullanıcı sınav başlatamaz");
  it("süre dolmuş sınava cevap kaydedilemez");
  it("zaten tamamlanmış sınav tekrar submit edilemez");
  it("başka kullanıcının attempt'ına cevap yazılamaz");
  it("skor hesaplama doğru çalışır");
  it("geçme puanı doğru karşılaştırılır");
});

describe("adaptiveService", () => {
  it("hiç çalışmamış kullanıcıya dengeli dağıtır");
  it("zayıf konulara daha çok ağırlık verir");
  it("son 24 saatte sorulan sorular tekrarlanmaz");
  it("yanlış cevaplanan sorulara öncelik verir");
});

describe("flashcardService", () => {
  it("AGAIN rating interval'ı sıfırlar");
  it("EASY rating interval'ı ease * 1.3 kadar uzatır");
  it("ease factor 1.3'ün altına düşmez");
});
```

## Veri Tutarlılığı

- Tüm yazma işlemleri transaction içinde
- ExamAttempt status atomik güncellenir
- UserSubjectProgress eventual consistency (race olabilir, tolere edilir)

## Sonraki Adım

`docs/08-CONTENT-STRUCTURE.md` → konu/içerik yapısı.
