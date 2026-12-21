# ☁️ Bulut Okey

Dört **gerçek oyuncu** için masa koduyla katılım, sunucu doğrulamalı taş çekme/atma, sohbet ve bitirme kontrolü içeren bağımsız çevrimiçi okey prototipi.

## Başlatma

1. Bilgisayarında **Node.js 18 veya üzeri** yüklü olsun.
2. Terminali bu klasörde aç.
3. `npm start` komutunu çalıştır.
4. Tarayıcıda `http://localhost:3000` aç.
5. Arkadaşlarınla internetten oynamak için sunucuyu Node.js destekleyen bir web barındırma hizmetine yayımla. Web sunucusu HTTPS üzerinden erişilebilir olmalı ve uzun süre açık HTTP (SSE) bağlantılarını desteklemeli.
6. İlk kişi masa oluşturup kodu paylaşır. Diğer 3 kişi **aynı sunucu adresini** açar ve kodla katılır. Dört oyuncu geldiğinde oyun başlar.

**Önemli:** İndirilen HTML dosyası tek başına çevrimiçi oyunu çalıştırmaz; `server.js` sunucusu çalışmalıdır. Bağlantı istemciye Server-Sent Events ile iletilir ve hareketler POST istekleriyle yapılır. Harici paket gerekmez.

## Sürüm sınırları

- Sunucu hafızasındaki masalar ve oturumlar yeniden başladığında silinir.
- Kimlik doğrulama kalıcı hesap değil, rastgele oluşturulan oturum anahtarıyla yapılır.
- Çift açma, puan sistemi, süre sınırı, taş gösterme/elden açma, ayrılan oyuncuyu değiştirme, moderasyon ve turnuvalar henüz yoktur.
- Üretim ortamında HTTPS, kalıcı veri deposu, istek hız sınırı, hesap sistemi ve detaylı güvenlik denetimi eklemek gerekir.
- Sunucudaki kazanma doğrulaması, 14 taşın geçerli perlere ayrılmasını sınar. Bu bir başlangıç sürümüdür; resmi/yerel oyun varyantlarının tüm kurallarını uygulamaz.
