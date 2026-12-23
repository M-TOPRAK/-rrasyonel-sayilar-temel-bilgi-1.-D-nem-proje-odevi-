# İrrasyonel Sayılar: Ortaya Çıkışı ve Matematikteki Yeri

Web Teknolojileri dersi dönem ödevi (Seçenek A - Bireysel Web Sitesi).

## Açıklama
İrrasyonel sayıların nasıl ortaya çıktığını ve matematikteki yerini anlatan, HTML5 ve CSS3 ile hazırlanmış 7 sayfalık bir bilgi sitesidir.

## Sayfalar
- `index.html` - Ana sayfa: sayıların temel keşfi
- `irrasyonel.html` - İrrasyonel sayılar: ön yüzde ortaya çıkışı ve temel özellikleri, arka yüzde örnekler (√2, π, e ve altın oran tablosu)
- `kok2.html` - √2, bulunan ilk irrasyonel sayı
- `pi.html` - π sayısı: keşfedilişi ve matematikteki yeri
- `e.html` - e sayısı: keşfedilişi ve matematikteki yeri
- `altin.html` - Altın oran
- `iletisim.html` - İletişim formu (bağlantısı her sayfanın en altında)

## Diğer dosyalar
- `style.css` - Tüm sayfaların ortak tasarımı
- `logo.svg` - Sol üstteki logo: kök işareti, 2 rakamı ve sonsuz rakamları anımsatan üç nokta
- `sayi-turleri.svg`, `sayi-dogrusu.svg`, `kare.svg`, `karekok-sarmali.svg`, `pi-cokgen.svg`, `e-barlar.svg`, `altin.svg` - Sayfalardaki şekiller
- `formul-*.png` - Arka yüzlerdeki 15 formül resmi

## Açılır bölümler
Kaynaklar, zaman çizelgeleri ve formüller açılır kapanır kutulardır. HTML'in `<details>` ve `<summary>` etiketleriyle yapıldı, JavaScript kullanılmadı.

## Alt menü
Ekranın altında sayfayı takip eden yuvarlak köşeli bir menü vardır. Dokununca yukarı doğru açılır ve "Ana sayfa" ile "İrrasyonel sayılar" satırlarını, altında da π, e, √2 ve altın oran bağlantılarını gösterir. Bu da `<details>` etiketiyle yapıldı. İletişim bağlantısı her sayfanın en altındadır.

## İki yüzlü sayfalar
İrrasyonel Sayılar, √2, π, e ve altın oran sayfalarının her biri iki yüzlüdür. Ön yüzde sayının ortaya çıkışı ve matematikteki yeri, arka yüzde önemli formüllerin ayrıntılı anlatımı vardır (İrrasyonel Sayılar sayfasında arka yüz örneklerdir). Yüzler `radio` düğmeleri ve CSS ile değişir, JavaScript kullanılmadı. Sayfanın altındaki yuvarlak düğme (Örnekler / Kullanımlar / Keşif) yüzü çevirir.

## Formül resimleri
Formülleri düz yazıyla göstermek zor olduğu için arka yüzdeki formüller resimdir (`formul-*.png`). Bir formül resmine dokununca ayrıntılı anlatımı açılır.

## Tasarım fikri
Sitenin renkleri, boyutları ve şekilleri, bulunan ilk irrasyonel sayı olan √2 = 1,41421356237309504880... sayısının değerlerinden türetildi.

### Renkler (RGB)
Her rakam 28 ile çarpılarak R, G, B değerine çevrildi (en büyük rakam 9 × 28 = 252, yani 255'i geçmez). Noktadan sonraki rakamlar: 4142135623730950488016887242096980785696718753769...

| Renk | Rakamlar | R | G | B | Kod |
|------|----------|---|---|---|-----|
| 1 | 4 1 4 | 112 | 28 | 112 | #701c70 |
| 2 | 2 1 3 | 56 | 28 | 84 | #381c54 |
| 3 | 5 6 2 | 140 | 168 | 56 | #8ca838 |
| 4 | 3 7 3 | 84 | 196 | 84 | #54c454 |

Bu 4 renk açıklıklarına göre sıralanıp şu rolleri aldı:

- `--ana` (menü, başlıklar, bağlantılar): en koyu renk, #381c54
- `--vurgu` (başlık altı çizgisi, bilgi kutusu çizgisi): ikinci en koyu renk, #701c70
- `--vurgu2` (aktif menü çizgisi): üçüncü renk, #8ca838
- `--acik` (sayfa arka planı): en açık rengin %88 beyazla karıştırılmışı, #eaf8ea
- `--metin` (yazı rengi): en koyu rengin %40'ı, #160b22
- `--vurgu2-acik` (kapalı açılır kutu): vurgu2'nin %80 beyazla karıştırılmışı, #e8eed7
- `--vurgu-acik` (açık açılır kutu): vurgu'nun %90 beyazla karıştırılmışı, #f1e8f1

### Boyutlar
Sıradaki her rakam için (rakam + 1) × 4 px kullanıldı. Satır aralığı 1,414 (√2) ve sayfa genişliği √2 × 40rem = 56,57rem.

| Sıra | Rakam | Değer | Nerede kullanıldı |
|------|-------|-------|-------------------|
| 1 | 4 | 20px | sayfa yan boşluğu |
| 2 | 1 | 8px | başlık ve alt bilgi dikey boşluğu |
| 3 | 4 | 20px | menü bağlantıları arası |
| 4 | 2 | 12px | menü iç boşluğu |
| 5 | 1 | 8px | bilgi kutusu sol çizgisi |
| 6 | 3 | 16px | h2 üst boşluğu |
| 7 | 5 | 24px | şekil (görsel) üst ve alt boşluğu |
| 8 | 6 | 28px | h1 yazı boyutu |
| 9 | 2 | 12px | tablo hücre boşluğu |
| 10 | 3 | 16px | form etiketi üst boşluğu |
| 11 | 7 | 32px | alt bilgi üst boşluğu |
| 12 | 3 | 16px | düğme iç boşluğu |
| 13 | 0 | 4px | aktif menü alt çizgisi |
| 14 | 9 | 40px | ana içerik alt boşluğu |
| 15 | 5 | 24px | yüz çevirme düğmesinin üst ve alt boşluğu |
| 16 | 0 | 4px | açılır kutuların sol çizgisi |
| 17 | 4 | 20px | alt menünün köşe yuvarlaklığı |
| 18 | 8 | 36px | alt menü satırlarının yüksekliği |

### Şekiller
- `kare.svg`: karenin kenarı 100 birim, köşegeni √2 × 100 = 141,42 birimdir.
- `sayi-dogrusu.svg`: 1 birim = 170 px. √2 noktası 30 + 170 × 1,4142 = 270,4 px konumundadır.
- `karekok-sarmali.svg`: her dik üçgenin bir dik kenarı 1 birimdir (1 birim = 28 px). Köşegenler √2, √3, √4... √17 uzunluğundadır.
- `pi-cokgen.svg`: çemberin yarıçapı 80, içteki altıgenin çevresi 6 × 80 = 480, dıştakinin çevresi 6 × 2 × 80 × tan 30° = 554,3 olduğundan π, 480/160 = 3 ile 554,3/160 = 3,46 arasındadır.
- `e-barlar.svg`: 1 birim = 60 px. Sütunlar (1 + 1/n)^n değerleridir.
- `altin.svg`: uzun kenar 161,8, kısa kenar 100; kareler 100, 61,8, 38,2, 23,6, 14,6 birim.
- `sayi-turleri.svg`: kümeler iç içe elipslerle gösterildi.

Tabloda ve listede olmayan değerler (yazı tipi, gri çizgiler vb.) elle seçildi.

## Kaynaklar
MacTutor History of Mathematics (St Andrews), Scientific American, Wikipedia, Princeton University Press, MAA, Brilliant.org, Spektrum SciLogs

## Öğrenci
Ad Soyad: **Mesut Toprak**
