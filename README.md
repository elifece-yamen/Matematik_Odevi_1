Matematik-1 Dersi Ödev Çözüm Programı 

(C)Bu proje, Kırklareli Üniversitesi Mühendislik Fakültesi Yazılım Mühendisliği Bölümü

Matematik-1 dersi ödevi kapsamında yer alan 10 adet türev ve uygulama sorusunun çözüm adımlarını ve sayısal hesaplamalarını gösteren C programlama dili uygulamasıdır.
Özellikler Adım Adım Çözüm Gösterimi: Her soru için başlangıç fonksiyonu, uygulanan türev kuralı (kuvvet kuralı, bölüm kuralı, logaritmik türev, parametrik türev vb.) ve türevi alınmış nihai fonksiyon ekrana açıkça yazdırılır.
Sayısal Hesaplamalar: Değer sorulan problemlerde (2, 4, 5, 7 ve 10. sorular) türev ifadesi elde edildikten sonra ilgili nokta değerleri yerine konarak sonuçlar hesaplanır.
Harici Kütüphane Bağımsızlığı: Standart <stdio.h> dışında harici bir matematik kütüphanesi (-lm vb. bağlayıcı ayarları) gerektirmeden tüm derleyicilerde (Dev-C++, GCC, Clang vb.) doğrudan derlenip çalışabilmesi için üs alma (usAl) ve karekök (karekok - Newton yöntemi) fonksiyonları kod içinde tanımlanmıştır.
Etkileşimli Menü: Kullanıcı 1 ile 10 arasındaki herhangi bir soruyu tek tek inceleyebilir veya 11 seçeneği ile tüm soruların çözümlerini art arda görüntüleyebilir.

Kurulum ve Çalıştırma

1. Dev-C++ ile ÇalıştırmaDev-C++ programını açın ve yeni bir kaynak dosyası (Ctrl + N) oluşturun veya mevcut main.c dosyanızı açın.
 Kaynak kodun tamamını yapıştırıp dosyayı .c uzantısıyla kaydedin (Ctrl + S).Üst menüden Execute -> Compile & Run seçeneğine tıklayın veya klavyeden F11 tuşuna basın.

2. Terminal (GCC) ile Çalıştırma
Komut satırında kaynak dosyanın bulunduğu dizine giderek aşağıdaki komutları çalıştırın:gcc main.c -o matematik1_odev
./matematik1_odev


Kullanım

Program çalıştırıldığında konsol ekranında bir seçim menüsü açılır:
1 - 10: İlgili sorunun adım adım çözümünü ve sonucunu gösterir.
11: 1'den 10'a kadar tüm soruların çözümlerini sırayla listeler.
0: Programı sonlandırır.
