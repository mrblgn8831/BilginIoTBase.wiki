Lojistik zincirinin IoT cihazları ile takip edilebildiği bir ortamda sahadan alınan konum verilerinin harita üzerinde tek bir konsoldan takibi Grafana ile mümkündür. Tasarlanan yapıda saha cihazlarından gelen anlık konum verileri merkezi veritabanına kaydedilmekte ve kayıtlar belirlenen süre kadar veritabanında saklanmaktadır. Veriler 3 ana sınıfa ayrılmış ve takipleri tek bir konsoldaki 3 ekran üzerinden yapılmaktadır. Bunlar:

    1) Tedarik Lojistiği
    2) Bayi Lojistiği
    3) Üretim Lojistiği

4 farklı lokasyonda üretim yapan örnek firmanın 45 ürününün bayiliğini yapan 12 lokasyona yapılan lojistik faaliyetleri simülasyonu yapılarak verilerin canlı takibi yapılmıştır.

Simülasyon Bileşenleri:
    1. IoT Verileri
    2. Merkezi Takip Veritabanı
    3. Merkezi Karar Destek Sistemi
    4. Ödeme Takip Sistemi
    5. Yönetim Arayüzü (Web Tabanlı)
    6. Takip Arayüzü

Sistem Türkiye içerisinde devam eden lojistik faaliyetlerinin planlanması ve takibini sağlamak amacıyla hazırlanmıştır. Merkezi yönetim arayüzünde bir modül olarak yapılandırılan Lojistik sistemi talep yönetimi ve üretim planlama sistemleri ile entegre çalışmaktadır. Sahadan canlı konum bilgisi alarak Grafana arayüzüne veri aktarımı yapılmaktadır. Nakliye araçlarının canlı takibi ile blokzincir mantığında katedilen mesafeye ve ön tanımlı ulaşım sürelerine riayet edilmesine bağlı olarak tespit edilen ücretin oransal kısmı belirlenen ödeme sistemi üzerinden lojistik firmasına iletilmektedir.

Eğer üretim için de bir lojistik faaliyeti gerekli ise sistem bunun tamamlanması için tavsiyelerde bulunmakla birlikte arz-talep durumunu takip ederek uyarı mesajları/epostaları yollayabilmektedir. Örneğin; 500 birim Ürün1’in üretilmesi için 80 birim ham madde 1, 150 birim ham madde 2, 100 birim ham madde 3, 200 birim ham madde 4 gerekli ise öncelikle depolardaki durum kontrol edilerek eksik maddelerin temini için planlama yapılmaktadır. Temin için lojistik faaliyeti gerekli ise lojistik kaynaklarından uygun durumda olanı tespit edilerek arayüzden öneri olarak sunulmaktadır.

Üretim süreci ve stoklama durumuna göre ürünlerin ülke içi lojistiği için bölgelerden ve bayilerden gelen talepler öncelikli olmak üzere; bayilerin muhtemel talepleri sistem üzerinden takip edilebilmektedir. Bu değerler ile bayilerin geçmiş dönemlerdeki talepleri değerlendirilerek stok yönetim sistemine girdi sağlanmaktadır. 

Sistem Bileşenleri:
    1. IoT Verileri
Lojistiğine karar verilen ürünlerin hangi depodan ya da üretim biriminden alınarak hangi bayiye   aktarılacağı sisteme girimesi sonrası lojistiğin firmanın kendi araçları ile yapılması planlanmış ise yerleşik IoT cihazları aktive edilmektedir. Eğer lojistik için dış kaynak kullanımı planlanmış ise araçların firma birimine ulaşması ile birlikte mobil uygulama ve mobil IoT cihazı araca teslim edilmektedir. Bu cihazlar ise sistemde kayıtlı ve yetkilendirilmiş cihazlar olduklarından merkezi sisteme canlı olarak veri aktarımı yapabilmektedir.

    2. Merkezi Takip Veritabanı
Kullanıcı cihazları ve IoT cihazlarından veri alan merkezi takip veritabanı lojistik için gerekli temel coğrafik verilerin bulunduğu sistemdir. Canlı olarak gelen verileri kaydederek anlık ve süreçsel verileri barındırmaktadır.


    3. Merkezi Karar Destek Sistemi
Merkezi veritabanındaki verileri kullanarak lojistik faaliyetlerinin planlanması ve lojistik bileşenlerin takibi amacıyla programlanmış yazılım birimidir.

    4. Ödeme Takip Sistemi
Merkezi karar destek sistemindeki bilgiler ışığında alınan canlı konum verilerine dayalı olarak belirlenen ücretlerin oransal aktarımını yapan sistemdir. Sistem blokzincir mantığında çalışmakta olup güvenilirlik için banka sistemleri ile API bağlantısı ile çalışan bir sistem olarakta kurgulanabilir.

    5. Yönetim  Arayüzü
Genel yönetim arayüzünde bir modül olarak yapılandırılan Lojistik sistemi web tabanlı bir uygulamadır. İç ağda erişilebilen, kullanıcı girişi ile yetkilendirilmiş bilgilere erişim sağlayan bir uygulamadır. Grafana alt yapısıyla canlı verileri görselleştiren bu uygulama ile işlemler planlanabilmekte ve planların gerçekleşmesi takip edilebilmektedir.

    6. Takip Arayüzü
3 ana bileşeni (tedarik, bayi, üretim lojistiği) tek bir ekrandan kontrol imkanı  sağlayan bu arayüz bileşenler için farklı planlama araçları barındırmaktadır. 