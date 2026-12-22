# Animerazuku — geliştirme sürümü

## Açma
`index.html` dosyasını tarayıcıda aç. Daha sağlıklı yerel test için klasörde terminal açıp `python -m http.server 8000` komutunu çalıştır ve `http://localhost:8000` adresine git.

## Bu sürümde
- Ana sayfa ve ayrı sayfalar: keşfet, karakterler, anime dünyası, topluluk, sana özel, hakkımızda
- Anime arama, tür filtresi ve sıralama
- Ana sayfada özellikle seçilen Berserk, Vinland Saga, Bleach, Attack on Titan ve Demon Slayer
- Uygun internet bağlantısında Jikan API üzerinden otomatik anime kapak görselleri; bağlantı olmazsa tasarlanmış CSS kapakları
- Tarayıcıda saklanan favoriler ve yorumlar (localStorage)
- Basit öneri aracı, rastgele anime ve demo sohbet asistanı
- Mobil uyumlu menü ve açık/koyu tema
- Temel SEO başlıkları/açıklamaları, robots.txt ve sitemap.xml taslağı

## Henüz canlı servis olmayan özellikler
Bu sürüm ön yüz prototipidir. Gerçek üyelik/giriş, merkezi veritabanı, kalıcı yorumlar, gerçek yapay zekâ chatbotu ve Google Analytics ölçümü henüz bağlı değildir. Bunlar için güvenli backend, veritabanı, AI API anahtarı ve GA4 ölçüm kimliği gerekir. API anahtarları asla tarayıcı koduna yazılmamalıdır. Domain alındığında sitemap ve robots dosyalarındaki örnek adres gerçek domain ile değiştirilmeli.

## Not
Anime adları ve açıklamalar tanıtım amaçlı örnek içeriktir. Anime görselleri Jikan API üzerinden, MyAnimeList kataloğundaki görsel bağlantılarıyla yüklenir. Görsellerin hakları ilgili hak sahiplerine aittir; yayına almadan önce görsel kullanım koşulları kontrol edilmelidir. İnternet veya API erişimi olmazsa CSS kapakları gösterilir.
