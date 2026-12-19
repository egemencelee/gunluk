# Günlüğüm

Tek kişilik, el yazısıyla not almaya uygun bir günlük uygulaması. iPad'de Apple Pencil ile yazmak için tasarlandı, ana ekrana eklenince uygulama gibi açılır.

**Canlı site:** https://egemencelee.github.io/gunluk/

## Neler var?

- **Ruh hali ile açılış:** "Bugün kendini nasıl hissediyorsun?" sorusuna 5 renkten biri seçilir: Neşe, Üzüntü, Öfke, Kaygı, Sıkkınlık. Seçime göre renkli bir sayfa açılır.
- **Günün soruları:** Her ruh hali için 7 soru var, her yeni gün rastgele 3'ü seçilir.
- **Happy Tracklist:** 7 kategoride günlük yapılanlar. Noktalar dokununca istenen renge boyanır, her satırın yanında nokta nokta not satırı vardır.
- **Müzik kutusu, bilet alanları, gittiğim yerler.**
- **3 fotoğraf alanı** ve geniş bir serbest alan.
- **Çizim araçları:** kalem, vurgulayıcı, silgi, geri al. Apple Pencil çizer, parmak istenirse açılır.
- **Sticker'lar:** kirpi, sosis köpek ve diğer tatlı şeyler.
- Önceki günlere geri dönülebilir.

## Gizlilik

Yazılanlar, çizimler ve fotoğraflar hiçbir sunucuya gönderilmez. Hepsi cihazın tarayıcısında (IndexedDB) saklanır. Bu depoda yalnızca uygulamanın boş hali bulunur.

## iPad'e kurulum

1. Siteyi **Safari**'de aç.
2. Paylaş → **Ana Ekrana Ekle**.
3. Bundan sonra hep ana ekrandaki ikondan aç.

## Teknik

Tek dosyalık (`index.html`) saf JavaScript uygulaması. Dosyalar: `index.html`, `manifest.webmanifest`, `sw.js` (çevrimdışı önbellek), `icon-*.png`.