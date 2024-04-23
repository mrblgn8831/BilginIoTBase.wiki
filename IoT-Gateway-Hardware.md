GERÇEKLEŞTİRİLEN IoT AĞ GEÇİDİ

Tasarlanan IoT ağ geçidi 4 ana bileşenden oluşmaktadır.

    1) İç ağ geçidi
    2) Kontrol mikro işlemcisi
    3) SD kart
    4) Dış ağ geçidi

İç ağdan MQTT ile veri alışverişi yapan iç ağ geçidi aldığı verileri öncelikle kontrol işlemcisine aktararak dahili donanıma kaydetmektedir. Dış ağ geçidindeki olası problemler ve ağ kesintisine karşı bir güvenlik önlemi olarak tasarlanan bu özellik ek olarak sistemin kayıt defteri olarak işlevselliğini arttırmaktadır. Kontrol işlemcisinin en temel işlevleri ise iç ve dış ağ geçitleri arasındaki senkronizasyonu sağlamak, gelen/giden mesajların kayıt altına alınması, iki donanımda meydana gelebilecek yazılımsal hatalara donanımsal müdahale (reset), şifreleme işlemlerinin gerçekleştirilmesi, QoS işlevlerinin yerine getirilmesi olarak sayılabilir. Dış ağ geçidi ise iç sistemin dış dünya sistemi ile veri haberleşmesini sağlamaktadır.

Bu mimari ile DMZ yaklaşımı IoT ağlarına uygulanabilir duruma gelmektedir. Sistem genel bakışta iki ağ arayüzüne sahip bir sunucu gibi davranmaktadır. Şifreleme iş yüklerinin CPU birimlerine getirdiği yük düşünüldüğünde bu işlevlerin bir donanım üzerinde gerçekleştirilmesi siber-fiziksel sistemlerin daha verimli çalışmasına olanak sunmaktadır. 3. bölümde ele alınan şifreleme işlemlerinin MQTT haberleşmesine etkileri incelendiğinde her bir IoT düğümünün bu gecikmeyi yaşaması durumunda ortaya çıkacak verimsizlik bertaraf edilmektedir. Ayrıca güvenlik işlevlerinin asenkron olarak yapılabilmesine imkan tanıyan bu yapı ile birçok özellik kullanılabilir duruma gelmektedir.

Cihazların kodlamasında C++ temelli Arduino IDE ve Python kullanılmıştır. Python kodlu cihazların fiziksel erişim ile kodlarının alınabilmesi sebebiyle ikinci bir programlama dili daha tercih edilmiştir. Sistemin beyni olarak işlev gören kontrolör mikroişlemci bu dil ile programlanmıştır. Cihazlar arasındaki iletişim ise analog destekli dijital haberleşme olarak tasarlanmıştır. Güvenliğe ek bir güçlendirme sağlayan bu özellik sayesinde cihazın fiziksel olarak ele geçirilip işlemlerinin incelenmesi durumunda bile haberleşme çözülemeyecektir.

Dış ağ geçidine yüklenen dijital sertifikalar ile MQTT haberleşmesinin TLS destekli yapılması sağlanmıştır. Bu sayede güvenlik güçlendirilmiş, etkiye açık genel ulaşımdaki ağlardan veri sızıntısı için önlem alınıştır. Ayrıca TLS ile şifrelenen ağ katmanı üzerinde akan verilerin cloud sistemi ve kontrolör mikroişlemci arasındaki zaman tabanlı şifreleme algoritması ile şifrelenmesi sayesinde veriler güven altına alınmıştır. Bu algoritma ile üretilen anahtar saatte bir karşılıklı olarak onay verilen bir mekanizma ile yenilenmektedir. Matematiksel fonksiyonu sadece bu iki sistemde yer alan mantıkla çalıştığı için doğru sistemlerin birbiri ile haberleşmesi garanti altına alınmaktadır. Araya girme saldırısı yaşansa bile veriyi ele geçiren kötü niyetli cihazlar için bu veri anlamsız olacaktır.

Dijital ikiz konsepti ile kolayca takip edilebilen ve faaliyetleri kontrol altına alınabilen sistemler oluşturulabilmesi için bu yapı kontrolör vazifesini yerine getirebilecektir. Sisteme müdahale yapılabilmesine imkan sağlayan dış ağ haberleşmesi ile iç sistemde yaşanan verimsizliklere müdahale imkanı da doğmaktadır.




Şekil 1: Tasarlanan IoT Ağ Geçidi


TLS Destekli MQTT Haberleşmesi

TLS şifrelemesi günümüz bilgisayar dünyasında genel kabul gören bir şifreleme yöntemidir. Bu şifeleme ile ağ katmanı güvenliği sağlanmakta, hassas verilerin ele geçirilmesi önlenmektedir. MQTT protokolü ise 3 farklı TLS haberleşmesi ile çalışabilmektedir. [5]

    1. Dijital imza üzerinden TLS
    2. İstemci sertifikası üzerinden TLS
    3. Ön paylaşımlı anahtar üzerinden TLS

 Bu yapıda 2 nolu yöntem tercih edilmiştir. Bu yöntemde istemci MQTT broker cihazında oluşturulan sertifikaya sahip olmalıdır. Bu sertifikanın oluşturulması için Debian tabanlı linux istemcide çalışan openssl aracı kullanılmıştır. Sertifikanın oluşturulma adımları şu şekildedir:

    1. Komut ile sertifika oluşturulma süreci başlatılır:
openssl req -new -x509 -days 180 -extensions v3_ca -keyout ca_mqtt.key -out ca_mqtt.crt

    2. Sertifikanın son kullanıcılar tarafından tanınabilmesi için ilgili bilgiler girilir.

Resim 1: TLS Sertifika Bilgileri

    3. ca_mqtt.crt ve ca_mqtt.key dosyaları ile MQTT haberleşmesi şifrelenebilecektir

MQTT broker’da oluşturulacak dinleme komutu bu dosyalar kullanılarak şu şekilde başlatılabilir: