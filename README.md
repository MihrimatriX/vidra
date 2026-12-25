<p align="center"><img src="docs/icon.png" width="72" alt=""></p>

<h1 align="center">Vidra</h1>

<p align="center">Windows için sade ve hızlı video, playlist, kanal ve müzik indirici. <a href="https://github.com/yt-dlp/yt-dlp">yt-dlp</a> üzerine kurulu.</p>

<p align="center">
  <a href="https://github.com/MihrimatriX/vidra/releases/latest/download/Vidra-Setup.exe"><b>Kurulumu indir</b></a> ·
  <a href="https://github.com/MihrimatriX/vidra/releases/latest/download/Vidra-Portable.exe">Taşınabilir sürüm</a> ·
  <a href="https://mihrimatrix.github.io/vidra/">Web sitesi</a>
</p>

<p align="center"><a href="https://github.com/MihrimatriX/vidra/actions/workflows/ci.yml"><img src="https://github.com/MihrimatriX/vidra/actions/workflows/ci.yml/badge.svg" alt="CI"></a></p>

![Vidra](docs/screenshots/light-01-indir.png)

- **Orijinal kalite:** YouTube'daki akışlar dönüştürülmeden kaydedilir; bir seçim yeniden kodlamaya yol açıyorsa (MP3, kesin kesim) ekranda yazar
- **Tek video, Shorts, canlı yayın:** kalite, biçim, kodek, altyazı, klip kesme, SponsorBlock
- **Playlist ve kanal:** Videolar / Shorts / Canlı / Playlistler / Kurslar / Üyeler sekmeleri, filtreler, seçerek indirme; liste kartlarında video sayısı ve üyelere özel videolar
- **Üyelere özel içerik:** üye olduğun kanalların üyelere özel videoları ve playlistleri
- **Müzik modu:** MP3/FLAC, kare kapak, ses eşitleme, sanatçı/albüm/parça etiketleri
- **Kuyruk ve geçmiş:** ayrı sekmeler, eşzamanlı indirme, duraklat/sürdür, bitince uyut, **zamanlanmış başlangıç**, istatistikler; yt-dlp çıktısı ayrı **İndirme günlüğü** sayfasında
- **Video kartları:** playlist, kanal, arama ve kütüphanede kart ızgarası; her kartta **YouTube'da aç**, kanal adına tıklayınca kanal uygulamada açılır
- **Sepet ve çoklu liste:** birden çok playlisti tek seferde seç; farklı playlist, kanal ve aramalardan videoları sepette topla, biçimi bir kez seçip hepsini indir
- **Tarayıcı eklentisi (Chrome/Edge/Brave):** YouTube oturumunu Vidra ile sürekli eşitler, böylece hesaptan atılma biter; YouTube'da sağ tık › "Vidra ile indir"
- **Birden çok hesap:** uygulama içi girişle eklenen hesaplar arasında tek tıkla geçiş
- **Araştırma için:** playlist/kanal listesini Excel'e (CSV) aktar, altyazıdan zaman damgasız metin döküm (.txt), yorumlar (.info.json)
- **Komut paleti (Ctrl+K):** sayfalar, eylemler, hesap akışları ve geçmiş tek kutudan bulanık aranır (`gecmis` → Geçmiş); bağlantı yapıştırınca açar, yazdığını YouTube'da arar
- **Sürükle-bırak:** tarayıcıdan bağlantıyı, masaüstündeki `.url` kısayolunu ya da bağlantı listesi `.txt` dosyasını pencereye bırak; kütüphanedeki kartı da dışarı (klasöre, uygulamaya) sürükleyebilirsin
- **Geri alınabilir işlemler:** geçmişten kaldırma, geçmişi temizleme, sepeti boşaltma, kuyruğu boşaltma alttaki bildirimden **Geri al** ile döner; silinen dosyalar geri dönüşüm kutusuna gider
- **Sağ tık menüleri:** kuyruktaki iş, geçmiş satırı ve kütüphane kartında; görev çubuğunda toplam ilerleme ve duraklat/sürdür düğmeleri
- **Dublaj / ses dili:** çok dilli videolarda istediğin ses izi (YouTube'un otomatik dublajı dahil); yoksa orijinal ses iner
- **En çok izlenen kısım:** YouTube'un "en çok tekrar oynatılan" grafiği klip ekranında; en çok izlenen 30 sn, 1 dk ya da en iyi 3 an tek tıkla klip olur; birden çok aralık, her biri ayrı dosya
- **Canlı yayın ve prömiyer:** başlamamış yayın için "Başlayınca indir", süren yayında "Baştan kaydet"
- **Gizli mod:** geçmişe ve indirme arşivine iz bırakmadan indir (komut paleti ya da kenar çubuğu)
- **Uyumayı engelle:** indirme sürerken ve zamanlanmış başlangıç beklenirken bilgisayar uykuya geçmez
- **Ek yt-dlp argümanları** (ileri düzey) ve **uygulama içi güncelleme** (yeni sürümü indirir, sha256 ile doğrular, tek tıkla kurup yeniden açar; kurulu ve taşınabilir sürümde)

<table>
<tr>
<td><img src="docs/screenshots/dark-04-komut-paleti.png" alt="Komut paleti"><br><sub>Komut paleti (Ctrl+K)</sub></td>
<td><img src="docs/screenshots/dark-02-klip-heatmap.png" alt="Klip ve en çok izlenen grafiği"><br><sub>En çok izlenen kısım ve çoklu kesim</sub></td>
</tr>
<tr>
<td><img src="docs/screenshots/dark-06-kuyruk.png" alt="Kuyruk"><br><sub>Kuyruk: toplam ilerleme, toplu işlemler</sub></td>
<td><img src="docs/screenshots/light-10-kutuphane.png" alt="Kütüphane"><br><sub>Kütüphane: sıralama, sürükle-bırak</sub></td>
</tr>
</table>

Tüm ekran görüntüleri (açık/koyu): [`docs/screenshots/`](docs/screenshots/)

Windows 10 1809+ / 11 (x64). Kurulum yönetici izni istemez; yt-dlp, ffmpeg ve Deno ilk açılışta otomatik indirilir ve yayıncının sha256 özetiyle doğrulanır.
Uygulama imzalı olmadığı için SmartScreen uyarısında **Ek bilgi → Yine de çalıştır** demen gerekebilir.

---

## Geliştirme

.NET 10 (LTS) + WPF + CommunityToolkit.Mvvm. Tüm yt-dlp mantığı platformdan bağımsız `Vidra.Core` kütüphanesinde;
arayüz `Vidra.App` (WPF) içinde. yt-dlp, ffmpeg/ffprobe ve Deno ilk açılışta uygulamanın kendisi tarafından
`%LOCALAPPDATA%\Vidra\bin` altına indirilir — kullanıcı hiçbir şey kurmaz, yönetici izni gerekmez.

```powershell
dotnet run --project src/Vidra.App            # geliştirme
dotnet test                                    # 317 birim testi (Core)
dotnet publish src/Vidra.App -c Release -r win-x64 -o publish   # tek, bağımsız Vidra.exe (~175 MB)

# Küçük sürüm (.NET 10 Desktop Runtime kurulu makineler için, ~3 MB):
dotnet publish src/Vidra.App -c Release -r win-x64 -p:SelfContained=false -p:PublishReadyToRun=false -o publish-fd

# Sürüm dosyaları → dist/Vidra-Setup.exe + dist/Vidra-Portable.exe (Inno Setup 6 gerekir: winget install JRSoftware.InnoSetup)
pwsh installer/build.ps1
pwsh installer/make-icon.ps1                   # ikonu yeniden üret (renk/şekil değişince)
```

**Sürüm yayınlama:** Kullanıcının fark edeceği değişiklikleri PR'da `docs/releases/next.md`'ye madde olarak ekle.
Yayınlamak için Actions › **Sürüm yayınla** › *Run workflow* ve **artır** seçimi: `minor` (0.6.0 → 0.7.0, varsayılan),
`patch` (0.6.1), `major` (1.0.0) ya da `elle` (`Directory.Build.props`'taki sürüm ve hazır `docs/releases/v<sürüm>.md`).
Workflow sürümü son `v*` etiketinden hesaplar, `Directory.Build.props`'a yazar, `next.md`'yi `docs/releases/v<sürüm>.md`
yapar (madde yoksa birleşen PR başlıklarından üretir), Windows'ta testleri çalıştırıp iki exe'yi derler ve açılışını dener;
hepsi geçerse sürüm commit'ini `main`'e push'lar ve `v<sürüm>` sürümünü bu dosyalarla yayınlar. Yerelde hazırlamak için (dosyaları değiştirir, commit atmaz):
`pwsh installer/prepare-release.ps1 -Bump patch`. Uygulama içi güncelleme bu sürümün `Vidra-Setup.exe` / `Vidra-Portable.exe` dosyalarını indirir; dosya adlarını değiştirme.

Kurulum yönetici izni istemez (`%LOCALAPPDATA%\Programs\Vidra`), Başlat menüsüne ve isteğe bağlı masaüstüne kısayol
ekler, Ayarlar › Uygulamalar'dan kaldırılabilir. Kaldırınca ayarlar ve geçmiş silinmez; yeni sürüm eskisinin üzerine kurulur.

Geliştirme gereksinimleri: Windows 10 1809+ / 11, .NET 10 SDK, Microsoft Edge WebView2 Runtime (Windows 11'de hazır gelir).

**Ekran görüntüleri:** Debug derlemesinde `Vidra.exe --screenshot-tour <klasör>` örnek verilerle (Blender açık filmleri) ekranları
açık/koyu temada PNG'ye çizer (`Services/ScreenshotTour.cs`, yalnızca Debug). `.github/workflows/screenshots.yml` bunu
`feature/**` dallarında Windows'ta çalıştırıp `docs/screenshots/` altına işler.

## Ekranlar

| Ekran | Neler var |
|---|---|
| **İndir** | Tek kutu: bağlantı yapıştır ya da yaz ve ara (birden çok link → hepsi kuyruğa); boşken **son indirilenler** (oynat ya da farklı kalitede yeniden aç); çok dilli videolarda **ses dili**; canlı yayında **baştan kaydet**, başlamamış yayında **başlayınca indir**. Video / Sadece ses; kalite kartları (boyut, kodek); biçim **Orijinal**/MP4/MKV/WebM; ses Orijinal/MP3/M4A/FLAC/WAV; **dönüştürme satırı** (kopyalanıyor mu, neyin yeniden kodlandığı). "Diğer seçenekler" altında: kodek (H.264/VP9/AV1), ≤30 fps, altyazı dilleri, **klip kesme** (anahtar karede kopyalayarak ya da kesin kesim; **birden çok aralık**, **"en çok tekrar oynatılan" grafiği** ve en çok izlenen kısmı öneren düğmeler), SponsorBlock, bölümler, hazır ayarlar, akış tablosu. |
| **Ara** | YouTube'da arama; sonuçtan tek tıkla analiz, kuyruğa ya da sepete ekleme; YouTube'da aç, kanala git. |
| **Playlist & kanal** | **Sabitlenen / Katıl (üye) kanallarım** (tek tıkla Kurslar/Playlistler/Üyeler/Videolar açılışı + `Ctrl+K`) ve **son açılanlar**; Videolar/Shorts/Canlı/Playlistler/**Kurslar**/**Üyeler** sekmeleri; playlist ve kurs kartlarında **video sayısı, süre, indirilmiş ilerleme çubuğu ve üyelere özel rozeti** (kalıcı disk önbelleğiyle anında yüklenir); liste ızgarasında arama (`Ctrl+F`), eksik/üye filtreleri, sıralama, sağ tık menüsü ("Eksikleri hemen indir", "Takip et", "Sabitle"); videolarda kart/satır görünümü, sıralama, **`Shift+tık` aralık seçimi**, sağ tıkla **"İndir ekranında analiz et"**; alt çubukta açılır **kurs seçenekleri** (profil, biçim, altyazı, **metin döküm `.txt`**, **açıklama `.description`**, **`.m3u8` kurs oynatma listesi**, **ters sıra / eskiden yeniye**, özel klasör); **Takip et** (Üyeler sekmesi ve uzun kurs klasör takibi dahil); CSV dışa aktarma. |
| **Sepet** | Farklı playlist, kanal ve aramalardan toplanan videolar (diskte saklanır); video/ses, kalite ve ses biçimi bir kez seçilir, hepsi birlikte kuyruğa girer. |
| **Kuyruk & geçmiş** | Eşzamanlılık ±, duraklat/sürdür/iptal/tekrar dene, sıranın başına/sonuna al, **hatalıların hepsini tekrar dene**, **kuyruğu boşalt** (geri alınabilir), toplam ilerleme yüzdesi, canlı hız grafiği, "komutu kopyala" (çerez yolu maskelenir), **bitince uyut**, **şu saatte başlat** (kapanıştan sonra da geçerli); geçmişte filtre/arama, oynat (çift tık), klasörde göster, tekrar indir (arşivi atlayarak), **farklı kalitede indir**, bağlantıyı kopyala, YouTube'da aç, dosyayı geri dönüşüm kutusuna taşı (sağ tık). Bitmemiş işler kapanışta kaydedilir, açılışta duraklatılmış olarak geri gelir. Kuyruk ve geçmiş ayrı sekmelerde, ikisi de pencereyi doldurur. |
| **İndirme günlüğü** | Kenar çubuğunda yok: işin sağ tık ya da ⋯ menüsünden, hata kutusundaki "Günlük"ten, komut paletinden ya da Ayarlar › Bileşenler'den açılır. Kuyruktaki işlerin yt-dlp çıktısı canlı akar; günlüğü ya da komutu kopyala. |
| **Kütüphane** | **Dosyalar** ve **Kurslar & Listeler** görünümleri: diskte hâlâ duran indirmeler kart olarak (arama, filtre, sıralama, sürükle-bırak); Kurslar görünümünde indirilen dersler sırayla gruplanır, **"İzlendi" (✓)** işareti, **"Sonraki dersi oynat"**, **".m3u8 oluştur"** ve **"Yeni ders kontrol et"** bulunur. |
| **İstatistik** | Toplam indirme, boyut ve süre; video/ses dağılımı; bu hafta; son 14 günün grafiği; en çok indirilen kanallar. |
| **Hesabım** | **Tarayıcı eklentisi** (kurulum ve eşitleme durumu); **birden çok hesap** (ekle, adlandır, geç, kaldır); **uygulama içi YouTube girişi** (WebView2), oturum testi, çıkış; hesap akışları: Abonelikler, Daha sonra izle, Beğenilenler, Geçmiş, Playlistlerim; takip edilen listeler (Üyeler sekmesi ve kurslar dahil, **"Hepsini şimdi kontrol et"**) ve kontrol aralığı; nazik mod. |
| **Ayarlar** | Çerez kaynağı (Vidra hesabı / Firefox / Chrome / Edge / Brave / cookies.txt), tarayıcı profili; klasör ve dosya adı şablonları (önizlemeli, **`%(playlist_channel)s` destekli hazır kurs şablonları**, **kurs/playlist önbellek temizleme**); format varsayılanları; -N/-R/hız sınırı/proxy, **ek yt-dlp argümanları** (Vidra'nın yönettiği bayraklar reddedilir); tema (açık/koyu/sistem), pano izleme, bildirimler, tepsi, **uyumayı engelle**, **güncelleme denetimi**; bileşen sürümleri, yt-dlp güncellemesi (kararlı/nightly), yeniden indirme. |

Ayrıca: sistem tepsisi + baloncuk bildirimleri (tepsi ipucunda canlı kuyruk durumu), pano izleme (yoklamasız, `AddClipboardFormatListener`), tek örnek (ikinci açılış bağlantıyı mevcut pencereye iletir: `Vidra.exe <url>`), koyu başlık çubuğu, pencere konumu ve boyutu hatırlanır.

### Klavye kısayolları

| Kısayol | İş |
|---|---|
| `Ctrl+K` | Komut paleti (↑↓ gez, Enter çalıştır, Esc kapat) |
| `Ctrl+1` … `Ctrl+9` | İndir, Ara, Playlist & kanal, Sepet, Kuyruk, Kütüphane, İstatistik, Hesabım, Ayarlar (`Ctrl+,` de Ayarlar) |
| `Ctrl+L` | İndir ekranındaki bağlantı kutusuna git |
| `Ctrl+F` | Bu ekrandaki arama kutusuna git (yoksa komut paleti) |
| `Ctrl+V` | Metin kutusu dışındayken: panodaki bağlantıyı hangi ekrandan olursa olsun aç |

## Mimari

```
src/Vidra.Core/                      (net10.0 — Windows'a bağımlı değil, Linux'ta test edilir)
  Models/        DownloadOptions (değişmez record), AppSettings, CookieSource (JSON polimorfik), DownloadJob (gözlemlenebilir), HistoryEntry
  YtDlp/         YtDlpArgs (saf: ayar → argüman listesi), ExtraArgs (ek argüman doğrulama), OutputParser, ProbeParser (-J → model), YtDlpService, YouTubeUrl, Templates
  Process/       IProcessRunner + ProcessRunner (ArgumentList, UTF-8, süreç ağacını öldürme)
  Queue/         DownloadQueue (eşzamanlılık, duraklat = öldür + .part'tan devam, geçmiş, bekleyen işler), QueueProgress (toplam ilerleme)
  Follow/        FollowService (takip edilen listeleri aralıkla kontrol, arşivle karşılaştır)
  Auth/          NetscapeCookies (cookies.txt yazıcı, oturum algılama)
  Browser/       BrowserBridge (eklentiyle native messaging: çerçeveleme, çerez listesi → cookies.txt)
  Export.cs      Playlist → CSV (formül enjeksiyonuna karşı), WebVTT → düz metin döküm
  Fuzzy.cs       Komut paleti için Türkçe harf duyarsız bulanık eşleştirme
  Heatmap.cs     "En çok tekrar oynatılan" grafiğinden en iyi, çakışmayan klip pencereleri
  AppUpdate.cs   GitHub releases/latest → yeni sürüm var mı
  Tools/         ToolManager (bileşenleri indir/güncelle/sürüm oku)
  Storage/       AppPaths, JsonStore (atomik yazma), SettingsStore (debounce), ArchiveStore
src/Vidra.App/                       (net10.0-windows — WPF)
  Themes/        Light/Dark paletleri (DynamicResource), Styles (tüm kontrol şablonları), Icons (çizgi ikon geometrileri)
  Views/         DownloadView, SearchView, PlaylistView, QueueView, StatsView, AccountView, SettingsView, LoginWindow (WebView2)
  ViewModels/    her ekran için bir VM (CommunityToolkit.Mvvm kaynak üreticileri)
  Services/      ThemeService, AccountService, ClipboardWatcher, TrayService, PowerService, LinkDrop (sürükle-bırak)
tests/Vidra.Core.Tests/              xUnit: argümanlar, ayrıştırma, probe, çerezler, kuyruk (sahte süreç), depolama, canlı yt-dlp (isteğe bağlı)
```

**Neden bu ayrım?** yt-dlp entegrasyonunun %90'ı saf fonksiyon: argüman üretimi, çıktı ayrıştırma, JSON eşleme.
Bunlar Core'da olduğu için UI olmadan, hızlı ve deterministik test edilir. Kuyruk `IProcessRunner` üzerinden
sahte bir yt-dlp ile test edilir. Canlı test için: `VIDRA_BIN_DIR=<yt-dlp/ffmpeg/deno klasörü> dotnet test`.

**İlerleme takibi:** yt-dlp'nin insan okunur çıktısını regex'le kazımak yerine `--progress-template` ile makine okunur
satırlar (`VIDRA:dl|…`) basılır; bitmiş dosya yolu `--print after_move:` ile alınır.

**Kalite seçimi:** `-f bv*+ba/b -S res:1080,fps:30,vcodec:h264,acodec:m4a` — sıralama, `-f "bv[height<=1080]"`
filtrelerinden dayanıklıdır. yt-dlp `-S` alanlarını kendi varsayılan sıralamasının *önüne* koyar; bu yüzden "En iyi"
seçiliyken de `res` en başa yazılır, yoksa kodek tercihi çözünürlüğü ezer (4K varken 1080p H.264 iner).

**Dönüştürme:** video ve ses her zaman kopyalanarak birleştirilir. **Orijinal** biçimde kodek ve kap zorlanmaz
(`--merge-output-format` yok): VP9/AV1 + Opus → WebM (kapak gömülecekse MKV), H.264 + AAC → MP4. Yeniden kodlama
yalnızca şu durumlarda olur ve indirme ekranında yazar: ses MP3/FLAC/WAV'a dönüştürülürken ve klipte **kesin kesim**
(`--force-keyframes-at-cuts`) açıkken. M4A/Opus seçilince o kodekteki akış seçildiği için ses kopyalanır.

## YouTube girişi nasıl çalışır

1. Hesabım → "YouTube'a giriş yap" ayrı bir WebView2 profili (`%LOCALAPPDATA%\Vidra\WebLogin`) ile Google giriş sayfasını açar.
2. youtube.com'a dönüldüğünde `SAPISID`/`SID` çerezleri varsa `CookieManager.GetCookiesAsync` ile okunur ve
   `%LOCALAPPDATA%\Vidra\youtube-cookies.txt` (Netscape biçimi) yazılır; yt-dlp'ye `--cookies` ile verilir.
3. Oturum tarayıcından **ayrı** olduğu için YouTube'un tarayıcıda yaptığı çerez yenilemesi onu geçersiz kılmaz.
4. Google gömülü tarayıcıda girişi reddederse ("Bu tarayıcı güvenli olmayabilir") pencere "Tarayıcıdan al" seçeneği sunar.
5. Çıkış: çerez dosyası ve WebView2 profil klasörü silinir.

## Bilinen sınırlar ve notlar

- **Bot doğrulaması / 429:** veri merkezi ve VPN IP'lerinde YouTube "Sign in to confirm you're not a bot" der; uygulama
  bunu ayrı bir hata türü olarak gösterir ve girişe yönlendirir. Ev bağlantısında genelde sorun olmaz.
- **YouTube sınırları:** 429, "try again later" ya da bot doğrulaması gelince Vidra kuyruğu bekletir (5 → 15 → 45 → 60 dk),
  süre dolunca işleri kendiliğinden yeniden dener ve bir süre tek tek indirir; kenar çubuğundaki **YouTube durumu** geri sayımı gösterir.
  Ağ ve 403 hatalarında yalnızca o iş 30 sn / 2 dk sonra yeniden denenir. yt-dlp günde bir kez, kuyruk boşken kendiliğinden güncellenir.
- **PO token (deneysel):** YouTube bazı videolarda PO token ister; yoksa 403 ya da "Requested format is not available" görülür.
  Ayarlar › Bileşenler'den [bgutil-ytdlp-pot-provider](https://github.com/Brainicism/bgutil-ytdlp-pot-provider) 2.0.2
  kurulabilir: eklenti `yt-dlp-plugins` klasörüne, betik `bgutil-pot/server` klasörüne iner ve token'lar Vidra'nın Deno'suyla
  (betik modu, ayrı sunucu yok) üretilir; `mweb` istemcisi varsayılanlara eklenir. Varsayılan kapalı.
- **Hesap riski:** yt-dlp ekibi, çerezle yoğun indirmenin hesabın/IP'nin işaretlenmesine yol açabileceği konusunda uyarıyor.
  Nazik mod (Kapalı / **Dengeli** / Güvenli) istekler arasına bekleme ekler; saatlik sınıra yaklaşınca kendiliğinden Güvenli'ye geçer.
  Mümkünse ikincil bir hesap kullan.
- **Chromium tarayıcı çerezleri:** Windows'ta Chrome/Edge açıkken çerez veritabanını kilitleyebilir; Firefox ya da uygulama içi giriş daha güvenilir.
- `Playlistlerim` (`feed/playlists`) akışının yt-dlp desteği sürüme göre değişebilir; boş dönerse yt-dlp'yi güncelle.
- **Üyeler sekmesi:** yt-dlp kanalın `/membership` sekmesini okuyamadığı için Vidra kanal kimliğinden (`UC…`) üyelere özel
  listeyi (`UUMO…`) açar; bunun için kanalın videolar sekmesine bir ek sorgu yapılır.
- **Kurslar sekmesi** yalnızca kurs yayımlayan kanallarda vardır; yoksa "Bu kanalda Kurslar sekmesi yok" yazar. Ücretli kursların
  videoları satın alınmadan indirilemez.
- **Liste kartlarındaki sayılar** için her liste ayrıca okunur (YouTube liste ızgarasında video sayısını vermez); çok listeli
  kanallarda bu birkaç dakika sürebilir. Okunan liste açılırken ya da indirilirken yeniden okunmaz.
- Yalnızca indirme hakkına sahip olduğun içerikleri indir; YouTube Kullanım Şartları geçerlidir.

## Lisans

[MIT](LICENSE). İlk açılışta indirilen yt-dlp, ffmpeg ve Deno kendi lisanslarıyla dağıtılır.
