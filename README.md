# Alican Client

Bombom için 4 hesabı tek pencerede oynatan Windows client'ı.

## İndir

[**Son sürümü indir**](https://github.com/alicayne/alican-client-releases/releases/latest) → `Alican-Client-Setup-x.y.z.exe` dosyasını indirip çalıştır. Kurulum tek tıkla biter, uygulama kendini açar.

> İlk açılışta Windows "Bilgisayarınız korundu" uyarısı çıkabilir. **Ek bilgi → Yine de çalıştır** de.

**Gereksinim:** Windows 10 / 11, 64-bit. Ayrıca Flash veya başka bir program kurmana gerek yok.

## Özellikler

### Çoklu client
- **4 hesap aynı anda**, her biri ayrı oturumla (hesaplar birbirine karışmaz).
- **Düzenler:** 1'li, 2'li (yan yana), 3'lü (1 büyük + 2 küçük), 4'lü (2x2).
- Client'ları **sürükleyerek yer değiştir**, çift tıklayarak tek başına büyüt.
- **Geniş / Oranlı** görünüm: oyun alanını tam doldur ya da oranı koru.
- Düzen ve yerleşim kapatıp açınca hatırlanır.

### Hesaplar
- Hesapları kaydet, menüden **tek tıkla gir**.
- **Toplu ekle:** `isim:kullanici:sifre` satırlarıyla.
- Hesaplar **bu bilgisayara özel şifrelenir** (Windows DPAPI); dosya başka PC'ye taşınsa açılmaz.

### Kullanışlı araçlar
- **Ekran görüntüsü:** tek client ya da hepsi birden.
- **Ses:** tek client'ın ya da hepsinin sesini kapat/aç.
- **Hatırlatıcılar:** saat kur (bir kez, her gün, seçili günler), zamanı gelince sesli bildirim; "kaç dk önce" uyarısı.
- **Tümünü yenile** ya da tek client'ı yenile.
- **Bug bildir:** sorunu yaz, tek tıkla geliştiriciye gönder.

### Puzzle yardımcısı (token gerekir)
- Oyunda doğrulama puzzle'ı çıkınca kodu okuyup ekranın üstünde **öneri** olarak gösterir.
- **Puzzle kaydı:** çıkan puzzle'lar, tahmin, güven oranı ve sonuç listesi.

### Otomatik güncelleme
- Yeni sürüm çıkınca uygulama kendini günceller.
- Her güncelleme **ayrı bir anahtarla imzalıdır**; imzası tutmayan dosya kurulmaz.

## Kısayollar

| Tuş | İşlev |
|---|---|
| `F5` | Tıklanan client'ı yenile |
| `F9` | Tıklanan client'ın ekran görüntüsü |
| `Ctrl+F9` | Tüm client'ların ekran görüntüsü |
| `Ctrl+1` … `Ctrl+4` | Client 1–4'ü büyüt |
| `Ctrl+0` | 4'lü düzene dön |
| `Ctrl+M` | Tüm sesleri kapat/aç |
| `F11` | Tam ekran |

## Sorun mu var?

Uygulamada **Bug bildir** butonunu kullan ya da bu sayfada [Issue aç](https://github.com/alicayne/alican-client-releases/issues).
