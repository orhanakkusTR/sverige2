# 04 — Public Web Sitesi

## Amaç

- Organik trafik kazanmak (SEO)
- Ziyaretçileri kayıtlı kullanıcıya dönüştürmek
- Güven inşa etmek (kim olduğumuz, neden güvenilir)
- Sıkça sorulan soruları cevaplamak ve destek yükünü azaltmak

## Sayfalar

| URL | Tip | Render | Amaç |
|---|---|---|---|
| `/` | Landing | SSG + ISR | Ana karşılama, dönüşüm |
| `/om-oss` | Statik | SSG | Hakkımızda, ekip, misyon |
| `/priser` | Statik+DB | SSR | Fiyat paketleri |
| `/faq` | Statik | SSG | SSS |
| `/kontakt` | Form | SSR | İletişim formu |
| `/blogg` | Liste | ISR (1 saat) | Blog yazıları listesi |
| `/blogg/[slug]` | Detay | ISR (1 saat) | Blog yazısı |
| `/villkor` | Statik | SSG | Kullanım koşulları |
| `/integritetspolicy` | Statik | SSG | Gizlilik politikası |
| `/cookies` | Statik | SSG | Çerez politikası |
| `/logga-in` | Form | SSR | Giriş |
| `/registrera` | Form | SSR | Kayıt |
| `/glomt-losenord` | Form | SSR | Şifre sıfırlama isteği |
| `/aterstall-losenord/[token]` | Form | SSR | Yeni şifre |
| `/verifiera/[token]` | Action | SSR | Email doğrulama |

## Landing Page (`/`)

### Yapı (yukarıdan aşağı)

**1. Header / Navigation**
- Logo (sol)
- Menü: Hem, Om oss, Priser, FAQ, Blogg
- Sağda: "Logga in" (link) + "Kom igång" (primary CTA)
- Mobile: Hamburger menü

**2. Hero Section**
- Başlık: **"Bli redo för medborgarskapsprovet"**
- Alt başlık: "Studera systematiskt, öva med riktiga frågor och klara provet med självförtroende."
- 2 CTA: "Börja gratis" (primary) + "Se hur det fungerar" (secondary, scroll)
- Görsel: İsveç bayrağı ile soyut/profesyonel illüstrasyon (sağda)
- Sosyal kanıt: "Över X studenter har redan börjat" (sayı dinamik)

**3. Problem & Çözüm**
- Sol: "Provet är obligatoriskt — och tiden är begränsad"
- Sağ: 3 kısa benefit (Strukturerat innehåll / Verkliga övningsfrågor / Personlig statistik)

**4. Çalışma Modları Showcase**
4 kart, her biri:
- İkon
- Başlık ("Provsimulering", "Ämnesquiz", "Studiekort", "Anpassad träning")
- Kısa açıklama
- Görsel/animasyon (her mod için screenshot)

**5. Nasıl Çalışır?**
3 adım:
1. Registrera dig gratis
2. Välj din studieplan (kort, quiz, prov)
3. Klara provet med självförtroende

**6. Sosyal Kanıt**
- 3-6 testimonial (yorum)
- "Som rekommenderats av..." logo şeridi (varsa)

**7. Pris Section**
- Tek paket vurgulanır: "3 månaders full åtkomst — 299 SEK"
- Liste: dahil olanlar
- CTA: "Köp åtkomst nu"
- Kart fiyat dinamik (DB'den)

**8. FAQ Önizleme**
- 5-6 ana soru
- "Se alla vanliga frågor →" link

**9. CTA Bandı**
- "Redo att börja?"
- "Skapa konto gratis" CTA

**10. Footer**
- Kolonlar: Om oss, Resurser, Juridiskt, Kontakt
- Sosyal medya ikonları
- Mini logo + copyright + organisationsnummer

## Hakkımızda (`/om-oss`)

### Bölümler

1. **Vår mission** — Neden bu platformu kurduk
2. **Vad gör vi annorlunda** — Sistematik, modern, etkili
3. **Vårt innehåll** — Resmi kaynaklara dayalı, güncel
4. **Teamet** (opsiyonel) — Eğitim/yazılım uzmanlığı
5. **Värderingar** — Güvenilirlik, erişilebilirlik, kalite
6. **Kontakta oss** CTA

## Fiyat (`/priser`)

### Görüntü

- 1-3 paket kartı (DB'den, sortOrder ile)
- En popüler vurgu (badge "Mest populär")
- Her kart:
  - Paket adı (örn. "3 månader")
  - Fiyat (büyük, "299 SEK")
  - Süre (90 dagar)
  - Özellikler listesi (✓ ile)
  - CTA: "Välj detta" → /registrera (kayıtlıysa direkt checkout)

### Sıkça Sorulanlar (sayfa altında)

- Vad ingår i åtkomsten?
- Förlängs den automatiskt? **Nej, det är en engångsbetalning.**
- Kan jag få återbetalning?
- Är det säkert att betala?
- Får jag faktura?

## FAQ (`/faq`)

### Kategoriler

**Om provet**
- Vad är medborgarskapsprovet?
- Vem måste göra provet?
- När träder kravet i kraft?
- Var och hur gör jag provet?
- Hur många frågor är det?

**Om plattformen**
- Hur fungerar plattformen?
- Behöver jag betala för att komma igång?
- Hur länge har jag tillgång?
- Vilka studiemoduler finns?
- Är innehållet uppdaterat?

**Konto & betalning**
- Hur skapar jag ett konto?
- Hur betalar jag?
- Får jag kvitto/faktura?
- Glömt lösenord?
- Hur raderar jag mitt konto?

**Teknik**
- Funkar plattformen på mobil?
- Vilken webbläsare stöds?
- Måste jag installera en app?

### Format

- Accordion (tıklayınca açılır)
- Her sorunun ayrı bir `#id` ankörü olur (direkt linklenebilir)
- JSON-LD `FAQPage` schema markup (SEO için)

## İletişim (`/kontakt`)

- Form: ad, email, konu, mesaj
- Spam koruması: hCaptcha veya honeypot
- Submit → ContactMessage tablosuna kayıt + admin'e email bildirim
- Teşekkür mesajı: "Tack! Vi återkommer inom 1-2 arbetsdagar."

## Blog (`/blogg`)

### Niye blog?

- SEO için anahtar kelime çeşitliliği
- Hedef kitleye değer sunmak (içerik pazarlama)
- Sosyal medyada paylaşılacak içerik

### Anahtar kelime fikirleri

- "medborgarskapsprov 2026"
- "svenskt medborgarskap krav"
- "hur ansöker man om svenskt medborgarskap"
- "vanliga frågor medborgarskapsprov"
- "B1-svenska för medborgarskap"
- "Migrationsverket medborgarskap väntetid"

### Sayfa yapısı

**`/blogg`** — Liste
- En son yazılar (sayfa başına 10)
- Pagination
- Kategori filtreleme (faz 2)
- Her kart: kapak görseli, başlık, özet, tarih, "Läs mer →"

**`/blogg/[slug]`** — Detay
- Kapak görseli (full-width)
- Başlık + tarih + yazar
- İçerik (Markdown rendered)
- Sosyal paylaşım butonları
- "Relaterade artiklar" (3 adet)
- "Prenumerera" CTA (email listesi — opsiyonel)

## SEO Stratejisi

### Teknik

- `<title>` ve `<meta description>` her sayfada özelleştirilmiş
- Open Graph + Twitter Card meta'ları
- JSON-LD structured data:
  - `Organization` (footer'da)
  - `Website` + `SearchAction`
  - `FAQPage` (/faq'da)
  - `Article` (blog yazılarında)
  - `Product` + `Offer` (/priser'de)
  - `BreadcrumbList`
- `sitemap.xml` otomatik (Next.js `sitemap.ts`)
- `robots.txt` (admin/app dizinlerini disallow)
- Canonical URL'ler
- 301 redirect (gerekirse)

### İçerik

- Her sayfa için 1 ana anahtar kelime + 2-3 yardımcı
- H1 unique, başlık hiyerarşisi düzenli
- Alt text görsellerin hepsinde
- İç linkleme (blog → landing CTA, FAQ → priser vs.)
- Yavaş ama sürekli blog yazı yayını (haftada 1)

### Performans (Core Web Vitals)

- LCP < 2.5s (Next/Image, font preload)
- FID < 100ms (minimum JS, lazy load)
- CLS < 0.1 (image dimensions, font-display swap)
- Lighthouse hedef: 90+ her kategoride

## Tasarım Sistemi

### Renkler (İsveç bayrak referansı + modern dokunuş)

```css
--primary: #006AA7;       /* İsveç mavisi */
--primary-dark: #00529B;
--accent: #FECC02;        /* İsveç sarısı */
--accent-dark: #E5B800;
--bg: #FFFFFF;
--bg-muted: #F5F7FA;
--text: #1A2233;
--text-muted: #5A6C7D;
--success: #10B981;
--error: #EF4444;
--warning: #F59E0B;
```

### Tipografi

- Headings: **Inter** veya **Source Sans 3** (sans-serif, kolay okunur)
- Body: aynı font, 16px base, line-height 1.6
- next/font ile self-host

### Bileşenler

shadcn/ui base:
- Button (primary, secondary, ghost, outline)
- Card
- Input, Textarea, Select, Checkbox
- Accordion (FAQ için)
- Toast (bildirimler)
- Dialog (modaller)
- Skeleton (loading state)

## Sayfa Genişlik / Layout

- Container max-width: 1200px
- Mobile: 16px padding
- Desktop: 24-32px padding
- Breakpoints: 640 / 768 / 1024 / 1280

## Çerez Bildirimi

GDPR uyumlu cookie banner:
- İlk ziyarette gösterilir
- "Acceptera alla" / "Endast nödvändiga" / "Inställningar"
- Plausible Analytics zaten cookie kullanmıyor → sadece auth cookies
- Detay: `/cookies` sayfası

## Performans Optimizasyonları

- Images: Next/Image + WebP, görseller DO Spaces'tan CDN ile
- Fonts: `next/font/google` + `display: swap` + preload
- Critical CSS: Tailwind JIT ile zaten optimal
- Third-party scripts: `<Script strategy="lazyOnload" />`
- Public sayfaların hepsi ISR (revalidate: 3600)

## Erişilebilirlik (WCAG AA)

- Semantik HTML (`<nav>`, `<main>`, `<article>`, `<section>`)
- Alt text tüm görsellerde
- Focus visible (Tailwind ring)
- Renk kontrastı min 4.5:1
- Keyboard navigation çalışır
- aria-label kritik butonlarda
- "Hoppa till innehåll" skip link

## Analytics ve Conversion Takibi

Plausible olayları:
- `signup_clicked`
- `signup_completed`
- `pricing_viewed`
- `checkout_started`
- `payment_completed` (server-side webhook'tan da)

## Sonraki Adım

`docs/05-STUDENT-PANEL.md` → öğrenci paneli detaylı.
