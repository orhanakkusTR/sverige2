# 00 — Proje Genel Bakış

## Vizyon

İsveç'te yeni vatandaşlık yasası ile zorunlu hale gelen **Medborgarskapsprov** (vatandaşlık sınavı) için en kapsamlı, güvenilir ve kullanıcı dostu online hazırlık platformu olmak.

## Problem

İsveç vatandaşlığı için aday olan kişiler artık zorunlu bir bilgi sınavına girmek durumunda. Bu sınav:
- İsveç tarihi, toplumu, demokrasisi, hukuku ve günlük yaşamı kapsıyor
- İsveççe diline ve İsveç kültürüne hâkimiyet ölçüyor
- Resmi kaynaklar dağınık ve sistematik çalışma materyali sınırlı
- Aday kitlesi: yetişkin göçmenler, ana dili İsveççe olmayanlar

## Çözüm

Tek bir platform üzerinden:
- **Konu anlatımları** (lektioner) — Resmi içeriklerden derlenmiş, sistematik
- **Flashcard sistemi** — Hızlı tekrar için kartlar
- **Konu bazlı quiz'ler** — Kısa, odaklı testler
- **Tam deneme sınavları** — Gerçek sınav simülasyonu
- **Adaptif çalışma modu** — Bireysel zayıf noktalara odaklanan algoritma
- **İlerleme takibi** — Detaylı istatistikler ve görselleştirme

## Hedef Kitle

- **Birincil**: İsveç vatandaşlığı için başvuran yetişkinler
- **İkincil**: SFI öğrencileri, vatandaşlık dersi veren kurumlar
- **Yaş**: 18-60
- **Dil seviyesi**: B1-C1 İsveççe
- **Cihaz**: %60 mobil, %40 masaüstü (tahmin)

## Başarı Kriterleri (İlk 6 Ay)

| Metrik | Hedef |
|---|---|
| Toplam kayıt | 2,000+ |
| Ödeme yapan kullanıcı | 300+ (conversion %15) |
| Tamamlanan deneme sınavı | 1,500+ |
| Aylık aktif kullanıcı | 800+ |
| NPS skoru | 50+ |
| Sayfa hızı (Lighthouse) | 90+ |
| SEO — "medborgarskapsprov" anahtar kelimesi | İlk 5 |

## Kapsam (MVP)

### MVP'ye Dahil
- ✅ Public web sitesi (landing, hakkımızda, fiyat, FAQ, blog)
- ✅ Email/şifre ile kayıt ve giriş
- ✅ Stripe Checkout ile tek seferlik ödeme
- ✅ 4 çalışma modu (flashcard, quiz, tam deneme, adaptif)
- ✅ Konu anlatımı görüntüleyici (Markdown rendering)
- ✅ İlerleme istatistikleri
- ✅ Admin paneli (içerik + kullanıcı + ödeme yönetimi)
- ✅ Email bildirimleri (kayıt, şifre sıfırlama, ödeme onayı)
- ✅ İsveççe arayüz
- ✅ Mobile responsive

### MVP Sonrası (Faz 2)
- ⏳ Swish ödeme entegrasyonu
- ⏳ BankID ile giriş
- ⏳ Mobil uygulama (React Native veya PWA optimizasyon)
- ⏳ Topluluk forumu / Q&A
- ⏳ Canlı dersler / webinarlar
- ⏳ Sertifika (sınava hazır olduğuna dair)
- ⏳ Çoklu dil (sadece destek arayüzü — İngilizce, Arapça, Farsça)
- ⏳ Referans programı (arkadaşını davet et)

### Kapsam Dışı
- ❌ İsveççe dil öğretimi (SFI değiliz)
- ❌ Diğer ülkelerin vatandaşlık sınavları
- ❌ Birebir özel ders
- ❌ Resmi sınav kaydı (Migrationsverket işi)

## Rakipler ve Konumlandırma

| Rakip Türü | Bizim Farkımız |
|---|---|
| Ücretsiz YouTube içerikleri | Sistematik, ölçülebilir, sertifika |
| PDF kitap satışı | İnteraktif, adaptif, mobile-friendly |
| SFI dersleri | Sadece sınav odaklı, hızlı |
| Diğer prov platformları | Kapsamlı çoklu çalışma modları, modern UX |

## Hukuki Hususlar

- **GDPR uyumu**: kullanıcı verisi silme hakkı, açık rıza, veri minimizasyonu
- **Bokföringslagen**: Faturalama ve muhasebe (Stripe + İsveçli muhasebeci ile)
- **Konsumentköplagen**: Ödeme öncesi açık fiyat, iade politikası
- **Yasal uyarı**: Bu platform resmi bir Migrationsverket hizmeti **değildir**. Bağımsız hazırlık materyalidir.
- **İçerik kaynakları**: Migrationsverket, Skolverket, Riksdagen, regeringen.se gibi resmi açık kaynaklardan derlenecek; telif hakkı ihlali yapılmayacak.

## Riskler

| Risk | Olasılık | Etki | Önlem |
|---|---|---|---|
| Resmi sınav formatının değişmesi | Orta | Yüksek | Esnek soru/sınav modeli, hızlı içerik güncellemesi |
| Düşük dönüşüm oranı (kayıt → ödeme) | Orta | Yüksek | Freemium içerik, A/B test, ücretsiz örnek sınav |
| Stripe/ödeme problemleri | Düşük | Orta | Test ortamı, fallback bilgilendirme |
| İçerik telif hakkı sorunu | Düşük | Yüksek | Sadece kamuya açık resmi kaynaklar, kendi yazımız |
| Performans (çok soru, çok kullanıcı) | Düşük | Orta | Index, cache, CDN, monitoring |

## Bütçe Tahmini (Aylık, MVP)

| Kalem | Tahmini Maliyet (SEK) |
|---|---|
| DigitalOcean Droplet (4GB) | ~250 |
| DigitalOcean Managed PostgreSQL | ~150 |
| DigitalOcean Spaces (dosya) | ~50 |
| Resend (email, 3000/ay free) | 0 |
| Stripe (transaction fee) | ~1.5% + 1.80 SEK / işlem |
| Sentry (free tier) | 0 |
| Plausible Analytics | ~90 |
| Domain + SSL | ~10 |
| **Toplam (sabit)** | **~550 SEK/ay** |

İlk 300 ödeme = ~90,000 SEK gelir; %5 ödeme komisyonu ~4,500 SEK düşer.

## Zaman Çizelgesi (Tahmini)

| Faz | Süre | Kapsam |
|---|---|---|
| **Faz 1 — Temel altyapı** | 1 hafta | Proje setup, DB, auth |
| **Faz 2 — Public site** | 1 hafta | Landing, statik sayfalar, kayıt |
| **Faz 3 — Öğrenci paneli** | 2 hafta | Dashboard, içerik, sınav motoru |
| **Faz 4 — Admin paneli** | 1 hafta | CRUD ekranları |
| **Faz 5 — Ödeme + production** | 1 hafta | Stripe, deployment, son testler |
| **Toplam** | **~6 hafta** | MVP yayında |

## Sonraki Adım

`docs/01-ARCHITECTURE.md` dosyasını oku → teknik mimari ve sistem tasarımı.
