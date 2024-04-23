Sistemin İşleyişi 

1. Talebin alınması
Talepler iki türlü alınmaktadır. Birincisi tüm Türkiye'ye açık web portalından, ikincisi ise bayi kanalıyla. Bayi kanalından girilen siparişler yetkili kullanıcılar vasıtasıyla sisteme aktarılmaktadır. Web portalından alınan taleplerde ise kullanıcı adres bilgisi girmeye ve telefon numarasını doğrulamaya zorlanmaktadır. Teyitli telefon numarasına sipariş üst bilgileri e-posta ve SMS yoluyla iletilmektedir. Bayi arayüzü üzerinden girilen talepler ise e-posta ile bilgilendirilmektedir.

### Mail kodu

Bayi taleplerinde minimum sipariş limiti bulunmaktadır. Bu limit bir üründen minimum sayı kadar ya da tek siparişte minimum 10 adet farklı ürünün siparişi şeklindedir. Sipariş desisinin kontrolü sonrası nakliye türü belirlenmektedir.

Sipariş desisinin 100 kg altı olduğu durumlarda sistem teslim adresinin konumuna göre kargo firmalarını önermektedir. Eğer sipariş adresinin bağlı bulunduğu bayiye yakın zamanda bir teslimat planlanmakta ise sipariş sahibine tahmini ulaşma süresi bilgilendirmesi yapılmaktadır. Bu bilgilendirme eğer kullanıcı tarafından onaylanırsa bayi siparişlerine eklenerek bayi kanalıyla nakliyesi yapılmaktadır.

2. Temin Süreci
Taleplerin toplanması sonrası temin süreci işletilmektedir. İki alt süreçle yürütülen bu işlemler son kullanıcı ya da bayi siparişi olmasına göre farklılaşmaktadır.
    a) Son Kullanıcı Talebi
Son kullanıcı talepleri desi 100 kg'ın altında olduğu sürece kargo üzerinden nakliye edilmektedir. Talebin hangi depo ya da bayiden temin edileceği stok takip programı ile tespit edilmektedir.

    b) Bayi Talebi
Bayi talepleri minimum sipariş miktarı altında ise kargo firmalarından dış kaynak kullanımı ile karşılanırken minimum sipariş miktarı üzerinde ise lojistik planlama süreci ile ulaştırılmaktadır.

3. Paketleme Süreci
Lojistik planlaması yapılan siparişler paketlenerek ilgili nakliye aracına teslim edilmektedir. Nakliye aracının ebatları göz önünde bulundurularak azami güvenli taşıma adedi ve desisi de bu sürecin bir parçası olduğundan veri tabanında ürünlerin bu bilgileri önceden kayıtlı olmalıdır.

4. Lojistik Süreci
Nakliye rotası tespit edilen ve paketlenen ürünlerin araca yüklenmesi işlemi agv'ler aracılığıyla yapıldıktan sonra mobil cihazlar araca bağlanır. Yönetim konsolundan cihaza erişim testi yapılabilir. Erişim teyidi sonrası rota cihaza yüklenerek izleme moduna alınır. Varsayılan ayarlamalarla cihazın 3 dakika periyotlarla konum yollaması beklenmektedir.

Konum verilerinin ağ bağlantı problemleri sebebiyle iletilememesi durumunda cihaz üzerinde bulunan bellek alanında saklanmakta ve 10 dk aralıklarla yeniden yollaması denenmektedir. Şehirlerarası yolculukta iki ödeme noktası arası mesafe olan 50 km'nin ortalama 33 dakikada geçilmesi ön görüldüğünden bu aralıkta 11 konum verisi yollanması, tünele girilmesi ya da şebeke bağlantısının kopması gibi durumlarda 3 kez geçmiş yollanamayan verilerin tekrar yollanmasının denenmesi ön görülmektedir.

5. Teslimat Onayı ve Geri Bildirim
Lojistik operasyonu tamamlanan ürünlerin doğru bir şekilde teslim edildiğinin onayı amacıyla sistemde müşteri onay bildirimi vardır. Bayi dışı onaylamalar ise e-posta yoluyla alınmaktadır. Ürün ya da teslimat ile ilgili geri dönüş bildirimleri yine aynı e-posta üzerinden web konsol aracılığıyla alınabilmektedir. İlgili geri bildirimler varsayılan ayarlarda operasyon yöneticisine iletilmektedir.