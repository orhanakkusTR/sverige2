# 08 — Content Structure

İçerik (subject, lesson, question, flashcard) için **resmi formatı ve hazırlama rehberi**. Resmi belgeleri sen ileride paylaştığında bu dosya güncellenir.

## Resmi Müfredat Kaynakları

- **Migrationsverket** — vatandaşlık şartları, sınav formatı
- **Skolverket** — vuxenutbildning müfredatı
- **Riksdagen** — siyasi sistem ve yasama
- **SCB** — demografi ve istatistikler
- **Försäkringskassan** — sosyal güvenlik
- **Sveriges Domstolar** — hukuk sistemi

> **Not:** Resmi belgelerden alıntı yaparken **paraphrase** edilir. Her lesson ve question için kaynak referansı `sourceReference` alanında saklanır.

## Subject Listesi — Önerilen

| Slug | İsim (sv) | Kapsam |
|---|---|---|
| `demokrati` | Demokrati och politiska system | Demokrasi, hükümet, riksdag, partiler, seçim |
| `historia` | Sveriges historia | İsveç tarihi (Viking'den günümüze) |
| `geografi` | Sveriges geografi | Coğrafya, iller, doğa, iklim, nüfus |
| `samhalle` | Samhälle och vardagsliv | Toplum, eğitim, sağlık, ekonomi, iş |
| `lagar` | Lagar och rättigheter | Haklar, yasalar, mahkemeler, polis, eşitlik |
| `kultur` | Kultur och traditioner | Bayramlar, gelenekler, dil, sanat, spor |

## Lesson Markdown Format

### Standart Lesson Şablonu

```markdown
# Riksdagen och Sveriges politiska system

## Vad är Riksdagen?

Riksdagen är Sveriges högsta beslutande organ — det är där landets lagar 
bestäms. Den består av **349 ledamöter** som väljs vart fjärde år.

:::info Visste du att...
Riksdagen har funnits sedan 1435, vilket gör den till en av de äldsta 
parlamenten i världen.
:::

## Hur väljs Riksdagen?

Allmänna val hålls den andra söndagen i september vart fjärde år. Alla 
svenska medborgare som fyllt 18 år har rösträtt.

### Valsystem

Sverige använder ett **proportionellt valsystem**. Mandaten fördelas i 
proportion till antalet röster varje parti får.

För att komma in i Riksdagen måste ett parti få minst **4% av rösterna** 
i hela landet, eller 12% i en valkrets.

## Riksdagens uppgifter

- Stiftar lagar
- Beslutar om statens budget
- Kontrollerar regeringen
- Beslutar om skatter
- Granskar EU-frågor

:::warning Viktigt
Det är **Riksdagen** som stiftar lagar, inte regeringen. Regeringen 
föreslår och verkställer.
:::

![Riksdagshuset i Stockholm](/content/images/riksdagshuset.jpg)

## Sammanfattning

- Riksdagen har 349 ledamöter
- Val hålls vart fjärde år
- 4%-spärr för att komma in
- Riksdagen stiftar lagar och kontrollerar regeringen
- Talmannen leder Riksdagen

---

**Källa:** Riksdagen.se, Skolverket
```

### Özel Markdown Bileşenleri

`remark-directive` plugin ile custom syntax:

```markdown
:::info Visste du att...
Bilgi kutusu.
:::

:::warning Viktigt
Önemli uyarı.
:::

:::tip Studietips
Çalışma ipucu.
:::

:::example Exempel
Örnek senaryo.
:::
```

Admin Markdown editöründe toolbar butonu olarak yer alır.

### Lesson Yazma Rehberi

**Uzunluk:** 800-1500 kelime. 8-12 dk okunabilir.

**Yapı:**
1. Net başlık (slug ile uyumlu)
2. Giriş paragrafı
3. 3-5 ana bölüm (H2)
4. Görsel veya tablo (uygun yerde)
5. Sammanfattning
6. Källa

**Dil seviyesi:** B1-B2 İsveççe. Kısa cümleler (max 20 kelime), etken yapı.

**Görseller:** Max 3 per lesson, WebP, alt text zorunlu, 1200x630 veya 800x600.

## Question Format

### MULTIPLE_CHOICE

```yaml
subject: demokrati
type: MULTIPLE_CHOICE
difficulty: EASY
question: Hur många ledamöter har Sveriges riksdag?
options:
  - text: 349
    correct: true
  - text: 250
    correct: false
  - text: 400
    correct: false
  - text: 200
    correct: false
explanation: |
  Sveriges riksdag består av 349 ledamöter. Detta antal har varit oförändrat 
  sedan 1976 då enkammarriksdagen infördes.
source: Riksdagen.se
tags: [riksdagen, demokrati]
```

### TRUE_FALSE

```yaml
subject: lagar
type: TRUE_FALSE
difficulty: MEDIUM
question: I Sverige får alla över 16 år rösta i riksdagsval.
options:
  - text: Rätt
    correct: false
  - text: Fel
    correct: true
explanation: |
  Rösträtt i riksdagsval gäller från 18 års ålder.
source: Vallagen (2005:837)
tags: [rösträtt, val, ålder]
```

### Soru Yazma Rehberi

**Soru metni:**
- 1-3 cümle
- Çift olumsuz YASAK
- Resmi ton

**Seçenekler:**
- 4 seçenek (MC), 2 (TF)
- Yaklaşık eşit uzunluk
- "Tümü" / "Hiçbiri" kullanma
- Yanlış seçenekler **plausible** — mantıklı yanılma

**Zorluk seviyeleri:**
- **EASY:** Doğrudan ezber, %80+ doğruluk beklenir
- **MEDIUM:** Anlama gerektirir, %50-80
- **HARD:** Uygulama/çıkarım, <%50

**Açıklama:** 2-3 cümle. "Doğru cevap X" değil — **NEDEN** olduğunu açıklar.

### Kalite Kontrol Listesi

- [ ] Tek doğru cevap mı?
- [ ] Seçenekler aynı kategoriden mi?
- [ ] Dilbilgisel doğru mu?
- [ ] Açıklama eğitici mi?
- [ ] Kaynak doğru mu?
- [ ] Tag'ler doğru mu?
- [ ] Zorluk gerçekçi mi?
- [ ] Resmi belgeyle çelişmiyor mu?

## Flashcard Format

### Kart Tipleri

**Tanım:**
```
Önyüz: Vad är "rösträtt"?
Arkayüz: Rätten att rösta i allmänna val. I Sverige från 18 års ålder.
```

**Tarihli olay:**
```
Önyüz: När fick kvinnor rösträtt i Sverige?
Arkayüz: 1921
İpucu: I början av 1920-talet
```

**Sayı:**
```
Önyüz: Hur många kommuner finns det i Sverige?
Arkayüz: 290 kommuner
```

**Çoklu detay:**
```
Önyüz: Vad är Sveriges tre statsmakter?
Arkayüz: 
1. Den lagstiftande (Riksdagen)
2. Den verkställande (Regeringen)
3. Den dömande (Domstolarna)
```

### Flashcard Yazma Rehberi

- **Tek kavram** per kart. 5 şey öğretme.
- **Kısa.** Önyüz 1 cümle, arkayüz max 3 cümle / 5 madde.
- **Atomik.** "Stockholm'un nüfusu nedir ve hangi yıl kuruldu?" YANLIŞ → 2 kart.
- **İki yönlü düşün.** "Sveriges huvudstad = Stockholm" → iki ayrı kart.

## İçerik Üretim İş Akışı

```
1. Resmi belge oku → notlar al (paraphrase)
   ↓
2. Lesson taslağı yaz (Markdown)
   ↓
3. Görseller hazırla
   ↓
4. Lesson'dan 5-10 soru türet
   ↓
5. Lesson'dan 10-20 flashcard türet
   ↓
6. Admin panelinden upload + review
   ↓
7. Yayınla
```

## Claude İle İçerik Üretimi

Sen resmi belgeleri verdiğinde, ben şunları üretebilirim:
- **Lesson taslakları** (Markdown)
- **Soru havuzları** (her lesson'dan 10-15)
- **Flashcard deck'leri** (her lesson'dan 15-25)
- **Tag taksonomisi**
- **Konu özetleri** (blog için)

**Belge formatı:** PDF, Word, düz metin. Hangi konu ve hedef seviye dağılımı belirt.

## İçerik Migration Plan (V1)

| Konu | Lesson | Soru | Flashcard |
|---|---|---|---|
| Demokrati | 6 | 50 | 80 |
| Historia | 5 | 40 | 60 |
| Geografi | 4 | 30 | 50 |
| Samhälle | 5 | 40 | 60 |
| Lagar | 4 | 30 | 50 |
| Kultur | 3 | 20 | 40 |
| **TOPLAM** | **27** | **210** | **340** |

V1.1: 500+ soru hedefi.

## İçerik Güncelleme Stratejisi

- Yasa değişikliği → ilgili lesson + soru güncellenir
- Her 3 ayda full content audit
- %30 altı doğruluk → soru revize (muhtemelen kötü yazılmış)
- Yıllık tam gözden geçirme

## Sonraki Adım

`09-PAYMENT-INTEGRATION.md` dosyasını oku → Stripe entegrasyonu.
