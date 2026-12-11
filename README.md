# Tını

Sade bir müzik çalar (Windows).

- Dosyalar ya da klasörler pencereye sürüklenerek listeye eklenir; liste aranabilir, sıralanabilir ve M3U olarak dışa aktarılabilir.
- Parçalar arasında yumuşak geçiş, karışık çalma ve tekrar; klavyedeki medya tuşları pencere arka plandayken de çalışır.
- Bir parçanın istenen bölümü yeniden kodlanmadan, kalite kaybı olmadan kesilip yeni dosya olarak kaydedilebilir (MP3 ve WAV).
- Yinelenen ya da diskte artık bulunmayan dosyalar tek seferde listeden temizlenir.
- Farklı renk temaları; son ayarları ve kaldığı parçayı hatırlar.

## İndirme ve kullanım

1. [Sürümler](https://github.com/berquai/tini/releases/latest) sayfasından `Tini-1.0.0.zip` dosyasını indirin.
2. Zip'i bir klasöre çıkarın.
3. `Tini\Tini.exe` dosyasını çalıştırın. Kurulum gerekmez.

Program imzalı olmadığı için Windows ilk açılışta "Windows bilgisayarınızı korudu" uyarısı gösterebilir: **Ek bilgi → Yine de çalıştır**.

Ayarlar ve çalma listesi `%APPDATA%\Tini` klasöründe tutulur. Program internete bağlanmaz.

## Notlar

Bu depoda yalnızca derlenmiş program bulunur.

Tını; Python, [Qt for Python (PySide6)](https://www.qt.io/qt-for-python) ve Qt Multimedia'nın kullandığı [FFmpeg](https://ffmpeg.org) kitaplıklarıyla hazırlanmıştır. Bu bileşenler kendi lisanslarıyla (Python Software Foundation License; Qt ve PySide6 için LGPLv3; FFmpeg için LGPL) dağıtılır ve programın `_internal` klasöründe ayrı dosyalar olarak durur; kaynak kodlarına bağlantılardaki resmi sitelerden ulaşılabilir.

© 2026 Berkay Çelik · [berkaycelik.net](https://berkaycelik.net/uygulamalar.html#tini) · info@berkaycelik.net
