Endüstri 4.0 bileşenlerinden olan siber fiziksel sistemler üretim süreçlerine entegre edildiklerinde sistemlerin üretim stratejileri ve prosedürlere uygun olarak işlem yapmaları gerekmektedir. Bu süreçleri  yöneten sistemler genel anlamda ERP (Enterprise resource planning – Endüstriyel kaynak planlaması) sistemleri ile stratejik olarak yönetilmektedir. Otomasyon piramidi olarak adlandırılan bu süreç yönetimi yaklaşımı [6] 3 ana katmanda yer alan 5 süreç ile özetlenmektedir. En alt katman olan kontrol katmanında yer alan siber fiziksel sistemler ın geçmişte PLC sistemleri ile kontrol edilirken günümüzde yaygınlaşan IoT teknolojileri ile ağa kendi kendine bağlanıp veri akışı yapabilen cihazların sayısı artmaktadır.

Bu değişim sistemin simülasyonu, ölçeklenmesi ve takip edilmesi konularında değişiklikleri de beraberinde getirmektedir. Dijital ikiz yaklaşımı bu alanlarda yapılacak çalışmalara ışık tutan bir yöntem olarak ortaya çıkmaktadır. Dijital ikizi düzgün verilerle oluşturulmuş sistemlerin operasyon ömürlerinden optimizasyonlarına birçok işlem kolaylıkla yapılabilmektedir. Ayrıca bileşenlerinin dijital ikizleri oluşturulup takip edilen fiziksel yapıların birbirleri ile olan etkileşimleri, süreç içeerisindeki rollerinin takibi ve optimizasyonu gibi gelişmeler kolaylaşmaktadır.

Dijital ikizlerin oluşturulması [7] işlemi 5 bileşenli olarak sınıflandırılmaktadır: fiziksel kısım, sanal kısım, bağlantı, veri ve servis. Sistemlerin dijital hallerine gerçek dünyadan aktarılan veriler işletmenin büyük resmine bakışı kolaylaştırma fonksiyonu sebebiyle önem taşımaktadır. Verilerin doğru aktarımı ise sistemin sürekliliği düşünüldüğünde de faydalı olabilecek bir avantajdır. İşlevini herhangi bir sebeple yerine getiremeyen, geçici problem yaşayan ya da arıza yaşanan bir bileşendeki problemin hızlı  tespiti, arızanın giderilmesi ya da geçici çözümlerin devreye alınması dijital ikiz konsepti ile mümkün olabilmektedir. 

Dijital ikizlerin avantajları ise şunlardır: [8]

    • Prototip üretimi ve yeniden dizayn süreçlerinin hızlandırılması
    • Maliyetlerin düşürülmesi
    • Problemlerin ya da sistem planlarının tahmininin kolaylaşması
    • Çözüm optimizasyonu ve bakımların geliştirilmesi
    • Erişilebilirliğin arttırılması
    • Fiziksel benzerlerine göre daha güvenli olması
    • Harcanan zamanın azaltılması
    • Dokümantasyon ve iletişimin kolaylaşması
    • Eğitim süreçlerinin kolaylaştırılması
    • Simülasyonlardan daha güvenilir sonuçlar alınması
    • Daha dinamik olması
    • Öz denetim mekanizmalarının daha güçlü olması
    • Identifiable
    • Ölçeklenebilirlik ve fiziksel özelliklerin testlerinin daha kolay yapılabilmesi
    • Multidisipliner çalışmalar için kolaylıklar sunması
    • Hiyerarşik yapılanma imkanı



Dijital İkiz ve Sistem Yaklaşımı

Fiziksel bileşenlerin oluşturulan dijital ikizlerinin birbirleriyle ve insanlarla olan etkileşimleri şüphesiz işleyişin doğru ilerlemesi için önem arz etmektedir. Büyük bir üretim ortamında, ham maddelerin temininden bunun üretim ortamına lojistiğine, uygun şartlarda depolanmasından üretim ortamına iletilmesine, üretim süreçlerinin kontrol ve takibinden ürünlerin depolanması ve son kullanıcıya ulaştırılmasına kadar birden çok sistemin koordinasyonunun sağlanması gerekmektedir. Sonrasında ise var ise bayilerdeki stok durumlarının takibi, ürün bakım ve garanti süreçlerinin takibi, ürün hayat döngüsü süreçlerinin doğru bir şekilde yönetilmesi müşteri memnuniyeti açısından önem arz etmektedir.

Dijital ikizlerin sistem yaklaşımı ile genel yapıdaki anlık verilerinin tek bir ekrandan görülebilmesi önemlidir ancak belirli sanal bileşenlere aktarılan verilerin geçmiş değerlerinin kendine has özellikleri ile görüntülenmesi de önemli olabilmektedir. Örneğin deprem anında elektrik altyapısını kesintiye uğratıp ek zararların önüne geçmeyi hedefleyen bir sisteme geçmiş deprem verilerinin aktarıldığını düşünelim. Birden fazla coğrafi lokasyondan kesinti yapılabilen bir durum senaryosunda belirli şiddette  depremler için küçük bir bölgenin, daha yüksek şiddette olan depremler için ise çevre yerleşimlerdeki sistemlerde de önlemler alınacağını düşünelim. Bu verilerin koordinat bilgisi ile bir harita üzerinde görüntülenebilmesi değerlendirme yapacak uzmanlara yardımcı olabilecektir. Bu tür dijital ikiz değerlendirmelerinde kullanılabilecek bir araç Grafana’dır. Grafana açık kaynak kodlu ve web tabanlı bir veri görselleştirme aracıdır.