# Günlüğüm

Ruh haline göre sayfa açan, Apple Pencil ile yazmaya uygun kişisel günlük uygulaması. Fiziksel defter tutmaya üşenenler için. iPad ana ekranına eklenince uygulama gibi açılır.

**Canlı site:** https://egemencelee.github.io/gunluk/

## Nasıl çalışır?

Uygulamayı açınca "Bugün kendini nasıl hissediyorsun?" sorusu gelir. Seçtiğin ruh haline göre renkli bir sayfa açılır ve o güne özel 3 soru sorar. Sayfanın üstüne Apple Pencil ile elle yazılır, çizilir.

- **5 ruh hali:** Neşe, Üzüntü, Öfke, Kaygı, Sıkkınlık. Her birinin kendi rengi ve 7 soruluk havuzu var.
- **Happy Tracklist:** 7 kategoride günlük yapılanlar. Noktalara dokununca renk seçilir, her satırın yanında not satırı vardır.
- **Müzik kutusu, bilet alanları, gittiğim yerler, 3 fotoğraf alanı** ve geniş bir serbest alan.
- **Araçlar:** kalem, vurgulayıcı, silgi, geri al. Apple Pencil çizer, parmakla çizim ayrıca açılır.
- **Sticker'lar:** kirpi, sosis köpek ve diğer tatlı şeyler.
- Önceki günlere geri dönülebilir.

## Gizlilik

Yazılanlar, çizimler ve fotoğraflar hiçbir sunucuya gönderilmez, hepsi cihazın tarayıcısında (IndexedDB) saklanır. Bu depoda yalnızca uygulamanın boş hali bulunur.

## iPad'e kurulum

1. Siteyi **Safari**'de aç.
2. Paylaş → **Ana Ekrana Ekle**.
3. Bundan sonra hep ana ekrandaki ikondan aç.

## Nasıl geliştirildi?

Fikir, ruh halleri, sorular, kategoriler ve tasarım kararları bana ait. Kod, yapay zeka (Claude) ile birlikte geliştirildi. Sticker görselleri internetten alınan fotoğraflardan hazırlandı, kişisel kullanım içindir.

## Teknik

Tek dosyalık (`index.html`) saf JavaScript uygulaması, kütüphane yok. Dosyalar: `index.html`, `manifest.webmanifest`, `sw.js` (çevrimdışı önbellek), `icon-*.png`, `og.png` (paylaşım kapağı).