<!--
  Bir sonraki sürümün notları. Kullanıcının fark edeceği her değişiklikte PR'da buraya bir madde ekle.
  "Sürüm yayınla" bu dosyayı docs/releases/v<sürüm>.md yapar ve boş şablona döndürür; başlık, İndir ve
  Gereksinim satırlarını kendisi ekler. Hiç madde yoksa notlar birleşen PR başlıklarından üretilir.
  Boş kalan bölüm yayına girmez.
-->

### Yenilikler

### Düzeltmeler

- Güvenlik: Vidra artık .NET 10 ile geliyor. Önceki sürümlerin içindeki .NET 9 Kasım 2026'da destekten çıktı ve yeni güvenlik yamalarını almıyordu; güncellemen önerilir.
- Güvenlik: yt-dlp, ffmpeg ve Deno indirildikten sonra yayıncının sha256 özetiyle karşılaştırılır; uyuşmayan dosya kurulmaz.
- Bilgisayarda birden çok kullanıcı aynı anda Vidra açtığında, tarayıcıdan ya da ikinci açılıştan gönderilen bağlantının ulaşmaması düzeltildi.
