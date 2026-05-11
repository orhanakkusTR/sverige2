# 06 — Admin Paneli

## Erişim

- Sadece `role === ADMIN` kullanıcılar
- Middleware seviyesinde kontrol
- URL: `/admin/*`
- Layout farklı (sidebar farklı, branding farklı)

## Layout

- Sol sidebar (sabit)
- Topbar: arama, bildirimler, admin profili
- Geniş içerik alanı (tablolar için)
- Breadcrumb her sayfanın üstünde

## Sayfalar

### 1. Admin Dashboard (`/admin`)

**Üst Metrik Kartları (KPI)**
- Toplam kullanıcı sayısı
- Aktif erişimli kullanıcı sayısı
- Bu ayki gelir (SEK)
- Bu ayki yeni kayıt
- Bu ayki ödeme sayısı
- Ortalama sınav skoru

**Grafikler**
- Son 30 gün yeni kayıt (line chart)
- Son 30 gün gelir (bar chart)
- Aktif vs pasif kullanıcı (donut chart)
- En çok çalışılan konular (horizontal bar)

**Son Aktiviteler Feed'i**
- Yeni kayıtlar (son 10)
- Yeni ödemeler (son 10)
- Yeni iletişim mesajları (varsa unread badge)

**Hızlı Eylemler**
- "Lägg till ny fråga"
- "Lägg till ny lektion"
- "Visa nya kontaktmeddelanden"

### 2. Kullanıcılar (`/admin/anvandare`)

**Liste Görünümü**
- Tablo sütunları: ID, Ad Soyad, Email, Rol, Aktif erişim, Kayıt tarihi, Son giriş
- Filtreler: rol, aktif erişim durumu, kayıt tarih aralığı
- Arama: email/ad ile
- Sıralama: her sütun tıklanabilir
- Pagination: 25/50/100 kayıt
- Toplu eylem: seçili kullanıcılara email gönder (faz 2)

**Kullanıcı Detay (`/admin/anvandare/[id]`)**
- Profil bilgileri
- Erişim geçmişi (AccessPeriod'lar)
- Ödeme geçmişi
- Sınav istatistikleri
- Son aktivite logu
- Eylemler:
  - Şifre sıfırlama emaili gönder
  - Rolü değiştir (STUDENT ↔ ADMIN)
  - Manuel erişim ver/uzat
  - Hesabı sil (soft delete)
  - Veriyi export et

### 3. Konular (`/admin/amnen`)

**Liste Görünümü**
- Tablo: Sıra, İkon, Adı, Slug, Lesson sayısı, Soru sayısı, Yayında mı, İşlemler
- Drag-and-drop ile sıralama
- "Lägg till ämne" butonu

**Konu Ekle/Düzenle**
- Form alanları:
  - Slug (otomatik üretilir, manuel düzeltilebilir)
  - Başlık
  - Açıklama (textarea)
  - İkon (lucide-react seçici)
  - Renk (color picker)
  - Sıra (number)
  - Published (toggle)
- "Spara" / "Avbryt"

### 4. Lektioner (`/admin/lektioner`)

**Liste Görünümü**
- Filtre: konu seçimi
- Tablo: Sıra, Başlık, Konu, Süre, Yayında mı, Son güncelleme
- "Lägg till lektion"

**Lektion Ekle/Düzenle**
- Konu seçimi (dropdown)
- Başlık
- Slug
- Tahmini süre (dk)
- **Markdown editörü** (CodeMirror veya simple textarea + preview)
  - Toolbar: bold, italic, heading, link, image, list
  - Görsel yükleme: DO Spaces'a upload, URL döner
  - Live preview (yan yana)
- Published toggle
- Sıra
- "Spara"

### 5. Sorular (`/admin/fragor`)

**Liste Görünümü**
- Filtreler: konu, zorluk, tür (single/multi/TF), yayında mı
- Arama: soru metni içinde
- Tablo: ID, Konu, Tür, Zorluk, Soru özeti, Şık sayısı, Yayında mı
- Sıralama
- "Lägg till fråga" / "Importera frågor (CSV/JSON)"

**Soru Ekle/Düzenle**
- Konu seçimi
- Tür: SINGLE / MULTI / TRUE_FALSE (radio)
- Zorluk: easy/medium/hard
- Soru metni (textarea)
- Açıklama (cevaptan sonra gösterilir, textarea)
- Görsel (opsiyonel, upload)
- Kaynak referansı (örn. "Migrationsverket 2024")
- Tag'lar (multi-input)
- **Şıklar** (dinamik liste, en az 2):
  - Her şık: metin + isCorrect checkbox + sıra
  - "Lägg till alternativ"
- Published toggle
- "Spara" / "Förhandsgranska" (öğrenci görünümü preview)

**Toplu İçe Aktarma (`/admin/fragor/import`)**
- CSV veya JSON format
- Şablon dosya indirme linki
- Upload → preview tablo → validation hataları göster
- "Importera" → batch insert
- Sonuç: "245 av 250 frågor importerade. 5 fel."

CSV format örneği:
```csv
subjectSlug,type,difficulty,textSv,option1,option1Correct,option2,option2Correct,option3,option3Correct,option4,option4Correct,explanationSv,source
demokrati,SINGLE_CHOICE,MEDIUM,Vad är demokrati?,Folkstyre,true,Diktatur,false,Monarki,false,Anarki,false,Demokrati betyder folkstyre,Migrationsverket
```

### 6. Sınav Şablonları (`/admin/prov`)

**Liste Görünümü**
- Tablo: Başlık, Tür, Soru sayısı, Süre, Geçme puanı, Yayında
- "Skapa ny provmall"

**Provmall Ekle/Düzenle**
- Başlık + slug
- Açıklama
- Tür: TOPIC_QUIZ / FULL_SIMULATION / ADAPTIVE
- Konu (TOPIC_QUIZ ise)
- Soru sayısı
- Süre (dakika, opsiyonel)
- Geçme puanı (yüzde)
- Soru karıştırma (toggle)
- Şık karıştırma (toggle)
- Soru seçim stratejisi:
  - "Random from subject" — konudan rastgele
  - "Random from all" — tüm sorulardan rastgele
  - "Manual" — el ile seç
- Manual seçim ise: arama + ekle arayüzü (sortable list)
- Published toggle

### 7. Flashcard'lar (`/admin/kort`)

(Yapı sorular ile çok benzer, daha basit form)
- Liste: konu filtresi, tablo, ekleme
- Form: konu, ön yüz, arka yüz, görsel, tag'lar, sıra
- Toplu import (CSV)

### 8. Ödemeler (`/admin/betalningar`)

**Liste Görünümü**
- Tablo: Tarih, Kullanıcı, Paket, Tutar, Durum, Stripe ID, İşlemler
- Filtreler: durum (success/failed/refunded), tarih aralığı, paket
- Sıralama
- Toplam gelir özetleri üstte (bugün, bu hafta, bu ay)

**Ödeme Detay**
- Stripe link'i (Stripe Dashboard'a)
- Müşteri detayı
- Iade butonu (Stripe API ile, onay modali)
- Fatura linki
- Audit log

### 9. Paketler (Access Plans) (`/admin/paket`)

- Mevcut paketleri listele
- Her paket: ad, süre, fiyat, aktif mi, Stripe Price ID
- Yeni paket ekle:
  - Stripe'da Price oluşturulur (API ile)
  - DB'ye stripePriceId ile birlikte kaydedilir
- Düzenleme: yeni Stripe Price oluşturulur (Stripe Prices immutable), eski deactivate

### 10. Blog Yönetimi (`/admin/blogg`)

**Liste**
- Tablo: başlık, yazar, durum, yayım tarihi
- Filtre: published/draft

**Blog Yazısı Ekle/Düzenle**
- Başlık
- Slug
- Excerpt (özet)
- Kapak görseli (upload)
- Markdown editörü (lesson ile aynı)
- Meta title, meta description (SEO)
- Yazar adı
- Published toggle + publishedAt datetime

### 11. İletişim Mesajları (`/admin/meddelanden`)

**Liste**
- Filtre: durum (NEW, IN_PROGRESS, RESOLVED)
- Tablo: tarih, ad, email, konu, durum
- Yeni mesajlar topbar'da kırmızı badge

**Mesaj Detay**
- Mesaj içeriği
- "Yanıtla" (mailto: link veya admin notu + email gönder)
- Durum değiştirme dropdown
- Admin notu (internal)

### 12. İstatistikler (`/admin/statistik`)

**Genel**
- Toplam kullanıcı, aktif kullanıcı (DAU/WAU/MAU)
- Toplam gelir (tüm zamanlar)
- Aylık gelir trendi
- Dönüşüm oranı (kayıt → ödeme)
- Ortalama kullanıcı ömrü (LTV)

**İçerik**
- En çok cevaplanan sorular
- En düşük doğruluk oranlı sorular (içerik problemi olabilir)
- En çok başarısız olunan konular
- En çok tamamlanan sınavlar

**Performans**
- Sayfa hızları (Plausible'dan)
- Hata oranları (Sentry'den)

**Export**
- "Exportera CSV" butonu — istatistikleri indir

### 13. Sistem Ayarları (`/admin/installningar`)

- Site adı, logo
- Default paket
- Email gönderici adresi
- Bakım modu (toggle — site banner gösterir)
- Webhook test endpoint'leri
- Stripe API key durumu (test/live göstergesi)

### 14. Audit Log (`/admin/aktivitetslogg`)

- Tablo: tarih, admin, eylem, hedef, IP
- Filtre: eylem türü, admin, tarih
- Detay açıklaması (JSON)

## Markdown Editör Detayı

İki seçenek:
**A) Basit (MVP)**: Textarea + react-markdown ile live preview
**B) Gelişmiş (Faz 2)**: TipTap veya MDXEditor

MVP için A:
- Sol panel: textarea (monospace)
- Sağ panel: rendered preview
- Toolbar: bold, italic, h2, h3, link, list, image upload, code

Görsel upload:
- "Bild" toolbar butonu
- File picker → DO Spaces'a upload (server action)
- URL üretilir, `![](url)` markdown'a insert edilir

## Yetki Kontrolü (Defense in Depth)

1. **Middleware**: `/admin/*` için role check
2. **Layout**: `/admin/layout.tsx`'da tekrar `auth()` + role check
3. **Server Actions**: her admin action'ın başında `requireAdmin()`
4. **API Routes**: aynı kontrol

```ts
async function requireAdmin() {
  const session = await auth();
  if (!session?.user || session.user.role !== "ADMIN") {
    throw new Error("UNAUTHORIZED");
  }
  return session.user;
}
```

## Audit Log Eylemleri

Şu işlemler **mutlaka** AuditLog'a yazılır:
- USER_CREATED (manuel)
- USER_DELETED
- USER_ROLE_CHANGED
- ACCESS_GRANTED_MANUALLY
- PAYMENT_REFUNDED
- PRICE_CHANGED
- QUESTION_BULK_IMPORTED
- SETTING_CHANGED

## UI Bileşenleri

shadcn/ui:
- DataTable (with tanstack/react-table)
- Dialog (form modalleri için)
- Tabs
- Toast (sonner)
- Calendar (date range picker)
- Combobox (multi-select için tag'lar)
- ScrollArea (uzun listeler)

## Performance

- Pagination zorunlu (büyük tablolar)
- Server-side filtreleme ve sıralama
- Cursor-based pagination kullanıcı listesi için (büyüyebilir)
- Optimistic UI: silme/düzenleme anında UI güncellenir

## Sonraki Adım

`docs/07-EXAM-ENGINE.md` → sınav motoru iç işleyişi.
