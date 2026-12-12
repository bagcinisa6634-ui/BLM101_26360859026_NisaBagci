# BLM101_26360859026_NisaBagci
Bursa Teknik Üniversitesi Bilgisayar Mühendisliğine Giriş Dönem Projesi

## Öğrenci Bilgileri
**Ad**: Nisa  
**Soyad**: Bağcı  
**Öğrenci Numarası**: 26360859026  

## Proje Konusu  
Python ile ppm formatında görsel oluşturan program yapma.  

## Kurulum Ve Çalıştırma  

### Gereksinimler
**Python sürümü**: 3.14 veya üzeri  
**Çıktı görselini görüntüleme**: Oluşturulan ppm dosyalarını doğrudan Visual Studio Code içinde açmak için **PBM/PPM/PGM Viewer for Visual Studio Code** eklentisi kullanılabilir.

### Kurulum Adımları
 Repoyu bilgisayarınıza klonlayın:  
 '''bash  
   git clone <REPO_LINKI>  
   cd <REPO_KLASOR_ADI>  

### Çalıştırma 
Ana dosyayı çalıştırmak için terminale **"src/gorsel_olusturma.py"** yazınız.


## Proje Ve Algoritma Açıklaması  

### Kod Mimarisi  
**Dosya ve Klasör Yapısı:** Programı oluşturan asıl kodların hepsi src dosyasının içinde bulunan gorsel_olusturma.py'nin içinde bulunmaktadır. Program çalıştırıldığında **"ciktigorsel.ppm"** dosyasını üretir. Proje modüler (fonksiyon tabanlı) bir yapıya sahiptir.  

### Fonksiyonların Amaçları  
**renk_secme:** Bu fonksiyonun amacı kullanıcıdan alınan renk değerlerini saklamak. Program sürekli tekrar çalışatırılabileceğinden ve renklerin sürekli tekrar kullanılması gerekeceğinden dolayı bu fonksiyonu oluşturdum.  Kullanılan if else yapıları rgb değerlerinin aralığını belirtmek içindir. RGB değerleri 0-255 arasında olacağından dolayı kullanıcı bu değerler harici bir değer girdiğinde değeri tekrar istemektedir. try-except yapısı ise hata alındığında o hatayı yakalayarak kodun bitmemesi içindir. Tanımlanan değerler int türünden olduğundan dolayı sayı harici bir şey girildiğinde valueerror yaşanmaktadır. Bu yapı ile beraber böyle bir durum oluştuğunda kullanıcıya değerin geçersiz olduğu ve tekrar girilmesi söylenir. Böylece hata ile kod sonlanmamış olur.

**ppm_gorsel_olustur:** Asıl görseli oluşturan, kullanıcının desen seçeneğini alan kısmın hepsi bu fonksiyonun içindedir. Bu kısımda iilk olarak kullanıcıdan seçim değeri alınır. Ardından yükseklik, genişlik ve kullanılacak renklerin RGB değerleri alınır. Ardından kullanıcının seçtiği değerlere göre desen çizilir. Görsel oluşturma işlemi tamamlandıktan sonra kullanıcıya yeni bir görsel oluşturmak isteyip istemediği sorulur. Program buna göre sonlandırılır. renk_secme fonksiyonunda olduğu gibi burada da alınan değerlerde try-except yapısı kullanılmıştır. 

## Algoritmanın Mantığı
kullanıcıdan aldığı desen türü, boyut ve iki RGB rengine göre P3 (ASCII) PPM formatında piksel tabanlı görseller üretir. renk_secme fonksiyonu her renk kanalı için 0–255 aralığında tam sayı doğrulaması yaparken, ppm_gorsel_olustur fonksiyonu PPM başlığını oluşturup iç içe döngülerle piksel renklerini hesaplar ve ciktigorsel.ppm dosyasına yazar. Satranç tahtası, yatay iki renkli bayrak, yatay gradyan, çapraz çizgi ve çapraz örüntü olmak üzere beş farklı desen seçeneği sunar ve döngü sayesinde art arda görsel üretilmesini sağlar. 

## Örnek Çalıştırma

===================================================
=== PPM Görsel Oluşturucu (Pixel Art Generator) ===
===================================================
Desen seçenekleri: 
1) Satranç Tahtası Deseni
2) Renkli Bayrak (2 Yatay Çizgi) Deseni
3) İki Renk Arası Gradyan (Geçiş) Deseni
4) Çapraz Çizgi Deseni
5) Çapraz Örüntü Deseni

Desen numarasını seçiniz (1, 2, 3, 4, 5): 5

Görsel yüksekliğini (pixel) giriniz: 50

Görsel genişliğini (pixel) giriniz: 50

1. Renk için rgb değerlerini giriniz(0-255): 
Kırmızı (R): 130
Yeşil (G): 238
Mavi (B): 128

2. Renk için rgb değerlerini giriniz(0-255): 
Kırmızı (R): 255
Yeşil (G): 105
Mavi (B): 180

'ciktigorsel.ppm' başarıyla oluşturuldu!

Başka bir görsel oluşturmak ister msiniz? (e/h): h
Program sonlandırılıyor.

![Örnek Çıktı](assets/ciktigorsel_ornek.png)







   
