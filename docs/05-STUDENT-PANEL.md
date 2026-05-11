# 05 — Öğrenci Paneli (Student App)

## Erişim Şartları

- Auth gerekli (login olmuş)
- **Aktif `AccessPeriod` olmalı** — yoksa `/app/kop` sayfasına yönlendirilir
- Admin paneline erişimi olan kullanıcı da öğrenci paneline girebilir

## Layout

```
┌────────────────────────────────────────────────────────────┐
│  Topbar:  Logo | (mobile menu) |     |    Profile menu ▾  │
├──────────┬─────────────────────────────────────────────────┤
│          │                                                 │
│ Sidebar  │              Main content area                  │
│          │                                                 │
│  Hem     │                                                 │
│  Ämnen   │                                                 │
│  Kort    │                                                 │
│  Quiz    │                                                 │
│  Prov    │                                                 │
│  Anpassad│                                                 │
│  Statistik                                                  │
│  Inställn│                                                 │
│          │                                                 │
│  ─────   │                                                 │
│  Tillgång│                                                 │
│  går ut: │                                                 │
│  15 dgr  │                                                 │
└──────────┴─────────────────────────────────────────────────┘
```

- Desktop: sidebar sürekli açık (240px)
- Mobile: hamburger ile slide-in drawer
- Topbar profil menüsü: "Mitt konto", "Logga ut"

## Sayfalar

### 1. Dashboard (`/app`)

**Hoş Geldin Bandı**
- "Välkommen tillbaka, {firstName}!"
- Erişim süresi: "Du har 45 dagar kvar"
- İlerleme durumu: "Du har bemästrat 12 av 25 ämnen"

**Hızlı Eylem Kartları (4 adet)**
- 📚 Studera ämnen → /app/amnen
- 🎴 Öva med kort → /app/kort
- ✍️ Gör en quiz → /app/quiz
- 🏆 Provsimulering → /app/prov

**Continue Where You Left Off**
- En son çalışılan konu/lesson
- En son sınav skoru
- "Fortsätt →" butonu

**Bu Hafta İstatistik**
- Sorulara cevap sayısı
- Doğruluk oranı
- Çalışılan dakika
- Streak (kaç gün üst üste çalışıldı)

**Önerilen Çalışma**
- Adaptif algoritma → "Du kan förbättra dig på: Lagar och rättigheter"
- "Starta anpassad träning →"

### 2. Konular Listesi (`/app/amnen`)

- Grid layout (3 sütun desktop, 1 sütun mobile)
- Her kart:
  - Icon + renk
  - Konu adı
  - Lesson sayısı
  - Soru sayısı
  - İlerleme bar'ı (UserSubjectProgress'ten)
  - Mastery durumu: "Inte påbörjad" / "Pågående" / "Bemästrad"
- Tıklayınca → `/app/amnen/[slug]`

### 3. Konu Detay (`/app/amnen/[slug]`)

**Üst kısım**
- Breadcrumb: Hem / Ämnen / {Subject.title}
- Konu başlığı + açıklama
- Konu istatistikleri (kişisel)

**Lessons Listesi**
- Numaralandırılmış lesson kartları
- Her kart: başlık, tahmini süre (örn. "5 min läsning")
- Tamamlandı mı işareti (lokal: lessonViewed event)

**Konuya Özel Aksiyonlar**
- "Öva med kort" → /app/kort/{slug}
- "Starta quiz" → /app/quiz/{slug}

### 4. Lesson Görüntüleyici (`/app/amnen/[slug]/[lessonSlug]`)

- Reading mode layout (max-width 720px, generous line-height)
- Başlık + tahmini süre + "Tamamla işaretle" butonu
- Markdown render (react-markdown + remark-gfm)
  - Headings, listeler, tablolar, blockquote, kod, görseller
  - Görseller responsive
- Sayfa sonu:
  - "← Föregående lektion" / "Nästa lektion →" navigasyonu
  - "Testa dig själv" CTA → konu quiz'i

### 5. Flashcards (`/app/kort`)

**Konu Seçim Sayfası**
- Konuları grid'de listele
- Her konu: kart sayısı, "Senast studerade" tarihi
- Tıklayınca → `/app/kort/[ämneSlug]`

**Flashcard Çalışması (`/app/kort/[ämneSlug]`)**
- Tam ekran kart görünümü
- Ön yüz: soru/kavram
- "Visa svar" butonu → kart döner (CSS flip animasyonu)
- Arka yüz: cevap + açıklama
- 4 değerlendirme butonu (basit SRS):
  - 🔴 Igen (1 dk sonra tekrar)
  - 🟠 Svår (10 dk)
  - 🟡 Bra (1 gün)
  - 🟢 Lätt (3 gün)
- Her değerlendirme `FlashcardReview` kaydı oluşturur
- Klavye kısayolları: Space (çevir), 1-4 (değerlendir), ← → (geç)
- Üstte ilerleme: "3 / 25 kort"
- Bitince: "Bra jobbat! Du har studerat 25 kort idag."

### 6. Quiz (`/app/quiz`)

**Quiz Seçim Sayfası**
- "Vilket ämne vill du öva på?"
- Konu kartları grid'de
- Her kartın altında: "10 frågor, ca 5 min"
- "Slumpmässig quiz" seçeneği (tüm konulardan karışık)

**Quiz Çözme (`/app/quiz/[ämneSlug]`)**
- Üstte progress bar: "Fråga 3 av 10"
- Soru kartı:
  - Soru metni (büyük)
  - Görsel (varsa)
  - Şıklar (radio veya checkbox)
- Alt: "Nästa fråga →" butonu
- "Hoppa över" linki
- Cevap işaretlendiğinde butonda "Svara" yazıyor
- Cevapladıktan sonra:
  - Doğru/yanlış işareti
  - Açıklama (varsa)
  - "Nästa fråga" butonu aktif
- Bitince: otomatik `/app/quiz/resultat/[id]`'ye yönlendir

**Quiz Sonuç (`/app/quiz/resultat/[id]`)**
- Skor (büyük): "8 / 10 — 80%"
- Bra/Lyckat mesajı veya iyileştirme önerisi
- Soruları gözden geçir (akkordion):
  - Yeşil/kırmızı renkli kart
  - Kullanıcının cevabı
  - Doğru cevap
  - Açıklama
- "Gör en ny quiz" / "Tillbaka till dashboard" CTA'lar

### 7. Tam Deneme Sınavı (`/app/prov`)

**Prov Seçim Sayfası**
- Aktif `ExamTemplate`'leri listele (FULL_SIMULATION türü)
- Her kart: başlık, soru sayısı, süre, geçme puanı
- "Mina tidigare resultat" tablosu altta
- "Starta prov" CTA → onay modali (geri dönüş yok uyarısı)

**Prov Çözme (`/app/prov/[attemptId]`)**

Layout — özel: minimal, dikkat dağıtmayan
- Üstte timer (büyük, sağda) — 00:45:00 formatında
- Soru no: "Fråga 12 av 40"
- Soru + şıklar (quiz ile benzer)
- Alt:
  - "← Föregående" / "Nästa →"
  - "Markera för översyn" (sonra dönmek için)
- Sol altta: soru index grid'i (1-40), tıklayarak atlama
- Renkler: gri (cevaplanmamış), mavi (cevaplanmış), sarı (markeret), kırmızı (mevcut)
- Sağ üstte: "Avsluta provet" — onay modali

**Süre Yönetimi**
- Timer client + server'da
- Server-side ground truth: `startedAt` + `durationMinutes`
- Süre dolarsa otomatik submit → status=TIMED_OUT
- Son 5 dk: timer kırmızıya döner + bildirim
- Sayfayı yenileme: state DB'den restore edilir (tüm cevaplar kayıtlı)

**Prov Sonuç (`/app/prov/resultat/[id]`)**
- Geçti/Kaldı badge (yeşil/kırmızı)
- Skor: "32 / 40 — 80%"
- Geçme puanı karşılaştırması
- Süre: "Du använde 38 minuter av 60"
- Konu bazlı dökümü (bar chart):
  - Demokrati: 9/10
  - Historia: 7/10
  - vs.
- Tüm sorular akkordion ile gözden geçirilebilir
- "Gör ett nytt prov" / "Studera dina svaga ämnen" CTA'lar

### 8. Adaptif Mod (`/app/anpassad`)

**Bilgilendirme + Başlat**
- "Anpassad träning fokuserar på dina svagaste områden"
- "Vi har identifierat 3 ämnen där du kan förbättra dig:"
  - Liste: Lagar (52% doğru), Historia (58%), Samhälle (65%)
- "Starta anpassad träning" → 15 soruluk dinamik quiz

**Çözüm Akışı**
- Quiz ile benzer ama:
  - Sorular runtime'da seçilir (adaptiveService)
  - Hangi konudan ne kadar — algoritma karar verir
- Sonuç sayfası: önceki ve sonraki accuracy karşılaştırması

Detay → `07-EXAM-ENGINE.md`

### 9. İstatistik (`/app/statistik`)

**Üst Özet Kartları**
- Toplam cevap sayısı
- Genel doğruluk yüzdesi
- Toplam çalışma süresi (dakika)
- Tamamlanan deneme sınavı sayısı

**Grafikler**
- Son 30 gün aktivite (line chart) — günlük cevap sayısı
- Konulara göre performans (bar chart)
- Zorluk seviyelerine göre (kolay/orta/zor)
- Sınav skorlarının trendi (line chart, son 10 prov)

**Konu Bazlı Detay Tablosu**
- Konu | Cevap sayısı | Doğru | Yanlış | % | Son çalışma
- Sıralanabilir

**Achievement Sistemi (opsiyonel, faz 2)**
- "İlk sınavını tamamladın"
- "7 gün streak"
- "%80+ skor"

### 10. Hesap Ayarları (`/app/installningar`)

**Tabs:**
- Profil — ad, soyad, email değiştirme
- Lösenord — şifre değiştirme
- Notifikasyonlar — email tercihleri (marketing opt-in)
- Tillgång — aktif erişim bilgisi, satın alma geçmişi
- Dataexport — JSON olarak verilerini indir
- Radera konto — hesabı sil (onay modali ile)

### 11. Ödeme Sayfası (`/app/kop`)

(Detay → `09-PAYMENT-INTEGRATION.md`)

- Aktif erişimi olmayan kullanıcıların yönlendirildiği sayfa
- Mevcut paketler listelenir
- "Köp" tıklayınca Stripe Checkout'a redirect
- Açıklama: "Tillgång till alla studieverktyg i 3 månader"

## State Yönetimi

- Server state: React Query (TanStack Query) — opsiyonel, çoğu yerde server component yeterli
- Client state: zustand (sınav sırasındaki state için — timer, cevaplar)
- Form state: react-hook-form + zod

## Bildirimler (Toasts)

shadcn `sonner` veya `<Toast />`:
- Cevap kaydedildi ✓
- Sınav başarıyla tamamlandı 🎉
- Bağlantı problemi (offline retry)
- Erişim süresi 7 gün içinde dolacak ⚠️

## Klavye Kısayolları

| Sayfa | Kısayol | Eylem |
|---|---|---|
| Flashcard | Space | Kartı çevir |
| Flashcard | 1-4 | Değerlendir |
| Flashcard | → | Sonraki kart |
| Quiz/Prov | 1-4 | Şık seç |
| Quiz/Prov | Enter | Onayla |
| Quiz/Prov | ← / → | Soru navigasyonu |

## Mobile UX Özellikleri

- Touch-friendly buton boyutları (min 44px)
- Flashcard swipe gestures (sol/sağ değerlendir)
- Bottom nav (alternatif olarak sidebar yerine)
- Sticky timer prov sırasında
- Soft keyboard ile çakışmama (form input'lar)

## Offline Tolerance

- Quiz/Prov cevapları her seferinde DB'ye kaydedilir
- Bağlantı koparsa: localStorage'a buffer + reconnect olunca senkronize
- "Bağlantı kuruldu, cevapların kaydedildi" toast

## Performans

- Sorular tek tek yüklenmez, sınav başlarken hepsi getirilir (cache)
- Görseller lazy load
- Lesson içeriği SSG (build time'da render, ISR ile güncellenir)

## Sonraki Adım

`docs/06-ADMIN-PANEL.md` → admin panel detaylı.
