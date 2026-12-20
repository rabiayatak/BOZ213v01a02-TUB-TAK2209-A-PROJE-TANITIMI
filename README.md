# BOZ213-TUB-TAK-2209-A-PROJE-DOSYASI-VE-SUNUMU
BU DEPODA, TUBİTAK 2209-A PROJE DOSYAM VE VİDEOLU PROJE SUNUMUM YER ALMAKTADIR.

Proje İsmi: Programlama Laboratuvarlarında Yardım İstemeyen Öğrencinin Sessiz Öğrenme Çıkmazı: Yapay Zekâ Destekli Yüz ve Davranış İşaretlerinin Zamansal Doğrulaması

Konusu: Programlama laboratuvarlarında bazı öğrenciler, ne yapacaklarını bilemeden takılır ancak yetersiz görünmekten çekindikleri için yardım istemez. Sessizce bekleyen bu öğrenciler fark edilmeden çıkmaza girer. Bu projede söz konusu durum "sessiz öğrenme çıkmazı" olarak adlandırılmakta ve web tabanlı bir programlama dersinde, dersin olağan akışı bozulmadan incelenmektedir. Çalışma bu durumun görünür kılınabilmesi için gerekli ölçülebilir işaretleri araştıran bir pilot niteliğindedir.

Amacı: Laboratuvarda eğitmen aynı anda herkesin ekranını izleyemez ve çoğunlukla el kaldıran öğrenciye yönelir. "Uzun süredir kodda ilerleme yok" bilgisi de tek başına yeterli değildir, çünkü ilerlemeyen öğrenci takılmış olabileceği gibi düşünerek de çalışıyor olabilir. Projenin amacı, öğrencinin davranış ve yüz hareketlerinden yapay zekâ desteğiyle çıkarılan, eğitmenin sınıfta da görebileceği işaretlerin, takılan öğrenciyi düşünen öğrenciden yalnızca süreye dayanan kurala göre daha iyi ayırt edip edemediğini sınamaktır. Bu işaretler duygu tanısı olarak değil, gözlenebilir hareketler olarak ele alınmaktadır.

Diğer Çalışmalardan Farkı: Önceki çalışmalar takılan öğrenciyi ya yalnızca kod kayıtlarındaki ilerlemesiz süreye bakarak ya da nabız sensörü gibi ek cihazlarla belirlemeye çalışmıştır. Öğrencinin takılıp takılmadığına da çoğunlukla dışarıdan bir araştırmacı veya uzman karar vermiştir. Bu projede dört temel fark vardır:

Öğrencinin o anki durumunu öğrencinin kendisi bildirir (ders sonu görev bazlı form).
Hiçbir ek cihaz gerekmez; öğrencinin kendi dizüstü bilgisayarı yeterlidir.
Yardım istemeyen öğrenci ayrıca ele alınır ve işaretlerin "yalnızca süre" kuralına gerçekten ek katkı sağlayıp sağlamadığı varsayılmaz, sınanır.
Ortaya çıkan kural, önceden kayda alınarak dondurulur ve daha sonraki bir derste yeniden sınanır; tek seferlik bir sonuçla yetinilmez.

Nasıl Yapılacak? Proje dört ayda dört aşamada yürütülecektir. İlk ayda Python ile kayıt programı, ders çıkış formu ve MediaPipe tabanlı işaret çıkarma programı hazırlanacak, etik kurul onayının ardından küçük bir pilotla denenecektir. İkinci ayda Ankara Üniversitesi'nde yaklaşık 25 gönüllü öğrenciyle, dersin olağan akışı bozulmadan üç laboratuvar oturumunda kamera (sesiz), ekran, tuş türü ve kod dosyası değişiklikleri kaydedilecek, öğrenciler her oturum sonunda her görev için takılıp kalıp kalmadıklarını ve yardım isteyip istemediklerini bir formla bildirecektir. Üçüncü ayda kayıtlardan altı gözlenebilir işaret ve ilerlemesiz süre yapay zekâyla otomatik çıkarılıp form yanıtlarıyla görev düzeyinde tek tabloda birleştirilecektir. Dördüncü ayda işaretlerin çıkmazla ilişkisi karma etkili lojistik regresyonla incelenecek, "yalnızca süre" kuralı ile "süre ve en az iki işaret" kuralı ilk iki oturumun verisiyle çapraz doğrulamayla karşılaştırılacak, kurallar dondurulup üçüncü oturumda yeniden sınanarak fark %95 güven aralığıyla raporlanacaktır. Videolar internetsiz bilgisayarda işlenip analizden sonra silinecek, sonuç olumsuz olsa da önkayıtlı plana göre raporlanacaktır.

Kullanılan Uygulamalar: Projede kullanılan araçların tamamı ücretsiz ve açık kaynaklıdır.

Python: Kayıt programı, verilerin düzenlenmesi ve tüm istatistiksel analizler Python ile yürütülür.
OpenCV, mss, pynput, watchdog: Sırasıyla kamera görüntüsünü (ses olmadan), ekranı, tuş türlerini (basılan harfler değil) ve kod dosyası değişikliklerini kaydeder.
MediaPipe: Google'ın açık kaynaklı yapay zekâ kütüphanesidir. Kayıttan kaş çatma, baş yönü ve el konumunu otomatik ölçer. İşleme internetsiz bilgisayarda yapılır, görüntü üçüncü taraflara gönderilmez.
Yapay zekâ dil modeli: Öğrencilerin formdaki açık uçlu yanıtlarını (yardım istememe nedenleri gibi) temalara ayırır ve analiz kodlarının yazımında yardımcı olur. Aynı model ve sabit ayar kullanılır; sonuçlar araştırmacının ayrıca kodladığı bir alt örnekle karşılaştırılır.

Hedefleri:

Üç laboratuvar oturumunda en az 20 öğrenciden veri toplamak; görevlerin en az %85'inin değerlendirilebilir olmasını ve üçüncü oturumda en az 20 çıkmaz görevi elde edilmesini sağlamak.
Takılma anlarını ve yardım istenmeyen anları (sessiz çıkmaz) saymak, öğrencilerin neden yardım istemediğini betimlemek.
İşaretlerin "yalnızca süre" kuralını gerçekten geliştirip geliştirmediğini, dondurulmuş kuralın sonraki oturumdaki performansıyla ortaya koymak.
Eğitmenler için "hangi işaretler görülünce hangi öğrenciye gidilmeli" sorusunu yanıtlayan kısa bir "sessiz çıkmaz gözlem rehberi" hazırlamak ve bulguları hakemli bir yayına dönüştürmek.

İleride Neyi Hedefliyor? Bu proje ilk adımdır. Sonuçlar olumlu çıkarsa eğitmenin ekranında takılan öğrencileri anlık gösteren gerçek zamanlı bir sistem ve canlı laboratuvarda yapılacak sınamalar geliştirilebilir. Yöntem ek cihaz ve lisans ücreti gerektirmediği için her okulun programlama laboratuvarında uygulanabilir. Proje sonunda üretilecek videosuz, anonim işaret veri seti ve açık kaynaklı yazılım, devam çalışmalarına hazır bir altyapı sağlayacaktır. Uzun vadeli amaç, sessizce takılan hiçbir öğrencinin fark edilmeden dersten kopmamasıdır.
