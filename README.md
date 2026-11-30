# betha-Cut
Tamamen yerel çalışan, koyu temalı, modern bir masaüstü ses kırpma uygulaması.
PySide6 arayüzü ve FFmpeg ses motoru kullanır. Temel işlevler internet
bağlantısı gerektirmez; yalnızca açılışta isteğe bağlı sürüm denetimi için
uzak API'ye bağlanır. Sistemde FFmpeg yoksa ve pakete gömülü araç
bulunmuyorsa, uygulama araçları ilk çalıştırmada bir kerelik olarak indirir.
Veritabanı, kullanıcı hesabı, reklam veya telemetri içermez.

## Özellikler

- MP3, WAV, FLAC, OGG, M4A, AAC, OPUS ve AIFF dosyalarını açma
- Dosyadan gerçekten çözülen genlik verisiyle dalga formu çizimi
- Başlangıç/bitiş işaretçilerini fareyle sürükleme, dalga formunu sürükleyerek seçim yapma
- Dalga formunda yakınlaştırma (tekerlek veya kaydırıcı), Shift + sürükleme,
  yatay iki parmak kaydırma veya alt kaydırma çubuğu ile gezinme
- Zaman alanları, seçim ve dalga formu arasında çift yönlü senkronizasyon
- Yalnızca seçilen bölümü oynatma; seçim sonunda otomatik durma
- Oynat/duraklat/durdur, seçim başına/sonuna gitme, ses seviyesi
- Dalga formuna tıklayarak oynatma konumunu taşıma; Boşluk tuşuyla
  tıklanan andan oynatma/duraklatma
- Gerçek kırpma ve yeniden kodlama: MP3, WAV, FLAC, OGG, M4A
- MP3 ve M4A için bitrate seçimi; WAV/FLAC için bitrate kontrolü gizlenir
- Orijinal dosyayı asla değiştirmeme, geçici dosya ile güvenli yazma
- Var olan çıktı için üzerine yazma onayı
- Uzun işlemlerde arka plan işçileri, ilerleme çubuğu ve iptal edilebilir kapanış
- Çok dilli arayüz: yerleşik Türkçe ve İngilizce; JSON dosyası yükleyerek
  yeni dil ekleme, dil değişimini çalışma anında tüm arayüze uygulama
- Dosya / Düzen / Yardım menüleri; Hakkında penceresinde iletişim ve web
  bağlantıları; "Tümünü Seç" ile dalga formunda dosyanın tamamını seçme
- Açılışta arka planda yeni sürüm denetimi; güncelleme varsa sürüm notlarıyla
  **İndir** / **İptal** penceresi (İndir, indirme sayfasını tarayıcıda açar)
- FFmpeg sistemde yoksa, SHA-256 doğrulamalı ve ilerleme göstergeli bir
  kerelik araç indirme; araçlar kullanıcı klasöründe saklanır
- Beklenmeyen hatalarda kullanıcı dostu pencere, açılır teknik ayrıntılar,
  dönen günlük dosyası ve "Geliştiriciye Bildir" butonu
- QtAwesome (Font Awesome 5) ikonları
- Tek dosya düzenleme; yeni dosya açıldığında önceki güvenle kapatılır
