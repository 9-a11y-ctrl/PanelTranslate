# PanelTranslate

Görsellerdeki metinleri OCR ile algılayıp Türkçeye çeviren, tarayıcı tabanlı mini uygulama.

## Özellikler
- PNG, JPG ve WEBP görsel yükleme ve önizleme
- Tesseract.js ile İngilizce, Japonca, Fransızca, Almanca ve İspanyolca OCR
- MyMemory üzerinden Türkçe makine çevirisi
- Çıkan çeviriyi düzenleme, kopyalama ve TXT olarak indirme
- Mobil uyumlu arayüz

## Yayınlama (GitHub Pages)
1. Depoda **Settings → Pages** sayfasını aç.
2. **Build and deployment → Source** ayarını **GitHub Actions** yap.
3. `main` dalına yapılan her push otomatik yayın başlatır.
4. Site adresi: https://9-a11y-ctrl.github.io/PanelTranslate/

## Gizlilik ve kullanım sınırları
- Görsel OCR işlemi tarayıcıda Tesseract.js ile yapılır; görsel dosyası uygulamanın sunucusuna yüklenmez.
- Türkçeye çeviri için OCR ile çıkarılan metin MyMemory API'ye gönderilir.
- MyMemory'nin ücretsiz, anonim kullanım kotası günlük 5.000 karakterdir; her API isteğinde metin 500 bayt ile sınırlıdır. Uygulama metni küçük parçalara ayırarak gönderir. Kota ve teknik ayrıntılar için [resmî API belgelerine](https://mymemory.translated.net/doc/spec.php) ve [kullanım limitlerine](https://mymemory.translated.net/doc/usagelimits.php) bakın.
- Makine çevirisi hatalı olabilir. Özellikle çizgi roman diyaloglarında çıkan metni gözden geçirmeniz önerilir.
