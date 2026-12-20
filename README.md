# BOZ213-TUB-TAK-2209-A-PROJE-DOSYASI-VE-SUNUMU
BU DEPODA, TUBİTAK 2209-A PROJE DOSYAM VE VİDEOLU PROJE SUNUMUM YER ALMAKTADIR.

Proje İsmi: : Programlama Laboratuvarlarında Yardım İstemeyen Öğrencinin Sessiz Öğrenme Çıkmazı: Yapay Zekâ Destekli Yüz ve Davranış İşaretlerinin Zamansal Doğrulaması

Konusu:
Programlama laboratuvarında bazı öğrenciler takılır ama el kaldırmaz. Yetersiz görünmekten çekinir, sessizce bekler, kimse de fark etmez. Bu projede bu durumu "sessiz öğrenme çıkmazı" olarak adlandırıyoruz ve web tabanlı programlama dersinde inceliyoruz.

Amacı:
Eğitmen aynı anda herkesin ekranına bakamıyor, o yüzden çoğu zaman el kaldırana gidiyor. "Uzun süredir kodda ilerleme yok" bilgisi de tek başına yetmiyor, çünkü öğrenci takılmış olabileceği gibi sadece düşünüyor da olabilir. Projenin amacı, öğrencinin davranışlarına ve yüz hareketlerine bakarak takılan öğrenciyi düşünen öğrenciden ayırıp ayıramayacağımızı görmek.

Diğer Çalışmalardan Farkı:
Daha önceki çalışmalar takılan öğrenciyi ya yalnızca kod kayıtlarına bakarak ya da nabız sensörü gibi ek cihazlarla bulmaya çalışmış. Öğrencinin takılıp takılmadığına da genellikle dışarıdan bakan biri karar vermiş. Bu projede üç fark var:

Öğrencinin o an ne durumda olduğunu öğrencinin kendisi söylüyor.
Hiçbir ek cihaz gerekmiyor; öğrencinin kendi dizüstü bilgisayarı yeterli.
Ortaya çıkan kural daha sonraki bir derste yeniden deneniyor, yani tek seferlik bir sonuçla yetinilmiyor.

Nasıl Yapılacak?
Proje dört ayda dört aşamada yürütülecektir. İlk ayda Python ile kayıt programı, ders çıkış formu ve MediaPipe tabanlı işaret çıkarma programı hazırlanacak, etik kurul onayının ardından küçük bir pilotla denenecektir. İkinci ayda Ankara Üniversitesi'nde yaklaşık 25 gönüllü öğrenciyle, dersin olağan akışı bozulmadan üç laboratuvar oturumunda kamera (sesiz), ekran, tuş türü ve kod dosyası değişiklikleri kaydedilecek, öğrenciler her oturum sonunda her görev için takılıp kalıp kalmadıklarını ve yardım isteyip istemediklerini bir formla bildirecektir. Üçüncü ayda kayıtlardan altı gözlenebilir işaret ve ilerlemesiz süre yapay zekâyla otomatik çıkarılıp form yanıtlarıyla görev düzeyinde tek tabloda birleştirilecektir. Dördüncü ayda işaretlerin çıkmazla ilişkisi karma etkili lojistik regresyonla incelenecek, "yalnızca süre" kuralı ile "süre ve en az iki işaret" kuralı ilk iki oturumun verisiyle çapraz doğrulamayla karşılaştırılacak, kurallar dondurulup üçüncü oturumda yeniden sınanarak fark %95 güven aralığıyla raporlanacaktır. Videolar internetsiz bilgisayarda işlenip analizden sonra silinecek, sonuç olumsuz olsa da önkayıtlı plana göre raporlanacaktır.

Kullanılan Uygulamalar:
Projede kullanılan araçların hepsi ücretsiz ve Python tabanlı:

Python: Kayıt programı, verilerin düzenlenmesi ve tüm analizler Python ile yapılıyor.
MediaPipe: Google'ın yapay zekâ kütüphanesidir; kamera görüntüsünden kaş, baş ve el hareketlerini otomatik ölçüyor.
OpenCV: Videoları kare kare okuyor.
Yapay zekâ dil modeli: Öğrencilerin yazdığı yorumları "takılmış", "düşünüyor", "ilerliyor" diye sınıflandırıyor.


Hedefleri:

En az 20 öğrenciden veri toplamak.
Takılma anlarını ve yardım istenmeyen anları saymak, öğrencilerin neden yardım istemediğini öğrenmek.
İşaretlerin "sadece süre" kuralını gerçekten geliştirip geliştirmediğini ortaya koymak.
Eğitmenler için "hangi işaretleri görünce hangi öğrenciye gitmeli" sorusunu cevaplayan kısa bir gözlem rehberi hazırlamak.

İleride Neyi Hedefliyor?
Bu proje ilk adım. Sonuçlar olumlu çıkarsa ileride eğitmenin ekranında takılan öğrencileri anlık gösteren bir sistem geliştirilebilir. Ek cihaz ve ücret gerektirmediği için yöntem her okulun programlama laboratuvarında uygulanabilir. Uzun vadedeki amaç, sessizce takılan hiçbir öğrencinin fark edilmeden dersten kopmaması.
