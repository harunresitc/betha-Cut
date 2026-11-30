# betha Cut

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Python](https://img.shields.io/badge/python-3.10+-green.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg)
![License](https://img.shields.io/badge/license-Proprietary-red.svg)

**Tamamen yerel çalışan, koyu temalı, modern bir masaüstü ses kırpma uygulaması.**

Temel işlevler internet bağlantısı gerektirmez; yalnızca açılışta isteğe bağlı sürüm denetimi için uzak API'ye bağlanır.

---

## ✨ Özellikler

- 🎵 **Desteklenen formatlar**: MP3, WAV, FLAC, OGG, M4A, AAC, OPUS, AIFF
- 📊 **Gerçek dalga formu**: Ses dosyasından çözülen genlik verisiyle profesyonel görselleştirme
- 🖱️ **Fareyle düzenleme**: Başlangıç/bitiş işaretçilerini sürükleme, dalga formu seçimi
- 🔍 **Zoom ve gezinme**: Fare tekerleği, Shift + sürükleme, yatay kaydırma
- ▶️ **Gerçek oynatma**: Seçili bölümü dinleme, oynat/duraklat/durdur
- ✂️ **Hassas kırpma**: FFmpeg ile gerçek kırpma ve yeniden kodlama
- 🎨 **Modern arayüz**: Koyu tema, QtAwesome ikonları
- 🌍 **Çok dilli**: Türkçe ve İngilizce (JSON ile yeni dil ekleme)
- 🔄 **Otomatik güncelleme**: Açılışta arka planda yeni sürüm denetimi
- 🔒 **Güvenli**: Orijinal dosyayı asla değiştirmez

---

## 📸 Ekran Görüntüleri
<img width="1422" height="952" alt="Ekran-goruntusu-2026-10-30-230334-1" src="https://github.com/user-attachments/assets/da9dbea1-a618-4faa-8c9a-2f6cd56fa126" />
> *Ekran görüntüleri buraya eklenecek*

---


---

## 📦 Paketlenmiş Sürümler

https://bethateknoloji.com.tr/betha-cut/

## 🔧 Teknik Detaylar

### Ses Motoru

- **FFmpeg**: Ses çözme, metadata okuma, kırpma ve dışa aktarma
- **QtMultimedia**: Oynatma motoru
- **NumPy**: Dalga formu verisi işleme

### FFmpeg Keşif Sırası

1. `SESKIRPICI_FFMPEG` / `FFMPEG_BINARY` ortam değişkenleri
2. `bin/<platform>/` (ör. `bin/windows-x64/`)
3. Kullanıcı araç klasörü (otomatik indirilen)
4. `bin/` klasörü
5. `PATH` ve yaygın kurulum dizinleri

### Araç İndirme

Sistemde FFmpeg yoksa ve pakete gömülü değilse:
- Otomatik indirme penceresi
- SHA-256 doğrulaması
- İlerleme göstergesi
- İptal edilebilir

---

## 🌍 Çok Dilli Destek

Yerleşik diller: **Türkçe**, **İngilizce**

Yeni dil eklemek için:

1. `locales/tr.json` dosyasını kopyalayın
2. JSON içindeki metinleri çevirin
3. Araç çubuğundan **Dil dosyası yükle…** ile yükleyin

Örnek dil dosyası:

```json
{
  "code": "de",
  "name": "Deutsch",
  "strings": {
    "app.name": "Audio Trimmer",
    "toolbar.open": "Datei öffnen",
    "status.ready": "Bereit."
  }
}
```

---

## 📊 Desteklenen Formatlar

### Giriş
MP3, WAV, FLAC, OGG, M4A, AAC, OPUS, AIFF

### Çıkış
| Format | Kodlayıcı | Bitrate |
|--------|-----------|---------|
| MP3    | libmp3lame | 320/256/192/128 kbps |
| WAV    | pcm_s16le | - |
| FLAC   | flac | - |
| OGG    | libvorbis | - |
| M4A    | aac | 320/256/192/128 kbps |

---

## 🐛 Hata Raporlama

Beklenmeyen hatalar otomatik olarak yakalanır ve kullanıcı dostu bir pencerede gösterilir.

Teknik detaylar:
- Tam hata izi (traceback)
- Sistem bilgileri
- Uygulama sürümü
- Kütüphane sürümleri

**Rapor gönderme**: `bethateknoloji@gmail.com`

Günlük dosyası konumları:
- **Windows**: `%APPDATA%\SesKirpici\betha Cut\logs\betha-cut.log`
- **macOS**: `~/Library/Application Support/SesKirpici/betha Cut/logs/betha-cut.log`
- **Linux**: `~/.local/share/SesKirpici/betha Cut/logs/betha-cut.log`

---

## ⚠️ Bilinen Sınırlamalar

- Aynı anda tek dosya düzenleme
- Kırpma yeniden kodlama yapar (akış kopyalama kullanılmaz)
- WAV çıktısı 16-bit PCM
- Ses efektleri, filtreler, miksaj özellikleri yok
- Otomatik araç indirme şu anda yalnızca Windows için tanımlı

---

## 📜 Lisans

Bu proje telif hakkı koruması altındadır. İndirip kullanabilirsiniz, kaynak kod verilmemektedir.

FFmpeg ikili dosyaları GPL lisansı altındadır.

---

## 📞 İletişim

- **E-posta**: bethateknoloji@gmail.com
- **Web**: https://bethateknoloji.com.tr/betha-cut/

---

## 🙏 Teşekkürler

- **FFmpeg**: https://ffmpeg.org
- **Qt/PySide6**: https://www.qt.io
- **QtAwesome**: https://github.com/spyder-ide/qtawesome
- **BtbN FFmpeg Builds**: https://github.com/BtbN/FFmpeg-Builds

---

**Not**: Proje aktif geliştirme aşamasındadır. Önerileriniz için issue açabilirsiniz.
