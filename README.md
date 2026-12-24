# PanelTranslate

Görsellerdeki metinleri OCR ile algılayıp Türkçe çeviri için düzenlenebilir metin olarak sunan, tarayıcı tabanlı mini uygulama.

## Özellikler
- PNG, JPG ve WEBP görsel yükleme ve önizleme
- Tesseract.js ile tarayıcıda OCR
- Algılanan metni düzenleme, kopyalama ve TXT olarak indirme
- Mobil uyumlu arayüz

## Çalıştırma
GitHub Pages ile yayınlamak için Settings → Pages → Deploy from a branch → main / (root) seç.

## Çeviri
Bu ilk sürüm OCR metnini çıkarır; otomatik Türkçe çeviri servisi henüz bağlı değildir. Otomatik çeviri için sunucu tarafında korunan bir API anahtarı ve güvenli proxy eklenmelidir. API anahtarını istemci tarafına koymayın.

## Gizlilik
Görsel OCR için tarayıcıdan Tesseract.js'e verilir; uygulama kodu görseli kendi sunucusuna yüklemez. Tesseract kütüphanesi CDN üzerinden yüklenir.
