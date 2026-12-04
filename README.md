# Kuyu Kroki Hazırlama

`kuyu-kroki.html` tek dosyalık bir programdır. Kurulum gerekmez: dosyayı Chrome veya Edge ile açın.

## Check Shot Ölçü Krokisi
1. Kuyu noktasının WGS84 (elipsoid) ve ED50 (ortometrik) koordinatlarını girin.
2. Check shot noktasının WGS84 koordinatlarını girin. ED50 değerlerini boş bırakırsanız program hesaplar.
3. **PDF / Yazdır** düğmesine basın ve yazıcı olarak "PDF olarak kaydet"i seçin.

## Kaydırma Krokisi
1. Kuyu adını, il, ilçe ve köy bilgilerini girin.
2. Asıl kuyunun koordinatlarını iki datumda da girin.
3. Her alternatifi ya koordinatıyla ya da asıl kuyudan **açı + mesafe** vererek ekleyin.
4. İkinci sayfa, noktaları ve mesafeleri uydu görüntüsü üzerinde gösterir. Bu sayfa için internet gerekir.
   **KML (Google Earth)** düğmesi aynı çizimi Google Earth'te açılacak dosya olarak indirir.

## Hesap yöntemi
- UTM hesapları: WGS84, 6° dilim, DOM 27/33/39/45 seçilebilir.
- Açı: grid (UTM) kuzeyine göre, saat yönünde. İsterseniz coğrafi kuzey seçilebilir. 1 grad = 0.9°.
- Mesafe: varsayılan arazi (yer) mesafesidir. Vincenty elipsoid mesafesi ortalama yüksekliğe indirgenir.
  Elipsoid mesafesi (Google Earth) veya UTM grid mesafesi de seçilebilir.
- ED50 dönüşümü: asıl kuyunun iki datumdaki koordinat farkı (ΔX, ΔY, ΔH) diğer noktalara uygulanır.
  Birkaç km içinde bu fark sabittir. Elle girdiğiniz ED50 değeri her zaman hesaplananın yerine kullanılır.

Proje **Projeyi kaydet / Proje aç** ile .json dosyası olarak saklanabilir. Son girilen veriler tarayıcıda da kalır.
