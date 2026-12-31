# Spotify Widget

OBS yayınlarında Spotify'da çalan parçayı gösteren, mevsimlere göre görünümü değişen şeffaf tarayıcı widget'ı.

**Canlı widget:** https://kiyanc.github.io/Spotify-Widget/

## Özellikler

- Şarkı adı, sanatçı ve albüm kapağı
- Şarkı ilerleme çubuğu ve süre bilgisi
- Hareketli ses görselleştiricisi
- Mevsime göre otomatik tema ve parçacık efektleri:
  - **Kış:** kar taneleri
  - **İlkbahar:** kiraz çiçekleri, laleler ve bahar sembolleri
  - **Yaz:** güneş ve sahil temalı semboller
  - **Sonbahar:** dökülen yapraklar
- Şeffaf arka plan; OBS Browser kaynağıyla uyumlu
- Spotify hesabını her kullanıcının kendisinin bağladığı OAuth 2.0 + PKCE akışı
- Spotify verileri yaklaşık **2 saniyede bir** kontrol edilir

## OBS'ye Kurulum

1. OBS'yi açın ve widget'ı ekleyeceğiniz sahneyi seçin.
2. **Kaynaklar** bölümündeki **+** simgesine tıklayın.
3. **Tarayıcı (Browser)** kaynağını seçin ve yeni kaynak oluşturun.
4. Aşağıdaki Spotify bağlantı adımlarında alacağınız kişisel kodu URL'ye ekleyin:

   `https://kiyanc.github.io/Spotify-Widget/?code=KENDİ_BAĞLANTI_KODUNUZ`

5. **Genişlik:** `650` — **Yükseklik:** `155` olarak ayarlayın.
6. Kaynağı eklemek için **Tamam**'a tıklayın.
7. Widget görünmüyorsa Browser kaynağına sağ tıklayıp **Yenile** seçeneğini kullanın.

## Spotify Hesabını Bağlama

Spotify bağlantısını OBS'nin küçük etkileşim penceresinden değil, normal bir web tarayıcısından tamamlayın.

1. Bu bağlantıyı normal tarayıcıda açın:  
   https://spotify-widget-auth.kiyancarap1912.workers.dev/login
2. Spotify hesabınızla giriş yapın.
3. İstenen **şu anda çalan parçayı görüntüleme** iznini onaylayın.
4. İşlem sonunda ekranda size özel 12 karakterli bir bağlantı kodu gösterilir.
5. OBS'deki Browser kaynağının URL'sini şu biçimde düzenleyin:

   `https://kiyanc.github.io/Spotify-Widget/?code=12_KARAKTERLİ_KODUNUZ`

6. `12_KARAKTERLİ_KODUNUZ` bölümünü kendi kodunuzla değiştirin ve kaynağı yenileyin.

Her kullanıcı kendi Spotify hesabını bağlamalı ve kendi kodunu kullanmalıdır. Bağlantı kodu hesabınıza ait özel bir anahtar gibi davranır: **kimseyle paylaşmayın, herkese açık ekran görüntülerinde göstermeyin ve herkese açık bağlantılara eklemeyin.** Kodunuzu yanlışlıkla paylaşırsanız Spotify hesabınızın uygulama erişim izinlerini gözden geçirin.

## Sorun Giderme

- **Spotify bağlantısı bekleniyor:** OBS Browser URL'sinde `?code=` bölümünün ve kişisel bağlantı kodunuzun bulunduğunu kontrol edin.
- **Bağlantı kodu bulunamadı veya süresi doldu:** Spotify bağlantısını yeniden başlatıp yeni kod alın ve OBS URL'sini güncelleyin.
- **Şu anda müzik çalmıyor:** Spotify'da bir parça başlatın; widget yalnızca o anda çalan parçayı gösterir.
- **Sunucuya ulaşılamıyor:** İnternet bağlantınızı kontrol edip OBS Browser kaynağını yenileyin.
- **Şarkı bilgisi gecikmeli geliyor:** Widget verileri yaklaşık 2 saniyede bir kontrol eder. Spotify ve ağ kaynaklı ek gecikmeler olabilir.

## Teknik Bilgiler

- Ön yüz: HTML, CSS ve JavaScript; GitHub Pages üzerinden yayınlanır.
- Bağlantı servisi: Cloudflare Worker ve KV depolaması.
- Yetkilendirme: Spotify OAuth 2.0 Authorization Code with PKCE.
- İzin kapsamı: `user-read-currently-playing`.
- Erişim belirteçleri tarayıcıdaki widget'a verilmez; bağlantı servisi tarafından yönetilir.

## Kendi Kopyanı Yayınlamak

Bu depo, yukarıdaki Cloudflare bağlantı servisine ve onun GitHub Pages alan adı için ayarlanmış CORS iznine bağlıdır. Depoyu fork edip yalnızca GitHub Pages üzerinden yayınlamak, bağımsız bir kopya oluşturmak için yeterli değildir.

Kendi alan adınızda bağımsız bir sürüm çalıştırmak için kendi Spotify Developer uygulamanızı, HTTPS yönlendirme adresinizi, Cloudflare Worker'ınızı ve KV alanınızı yapılandırmanız; Worker'daki izin verilen kaynak adresini de kendi yayın adresinize göre ayarlamanız gerekir. Spotify yönlendirme adresi, Developer Dashboard'da kayıtlı adresle birebir eşleşmelidir. Client Secret'ı hiçbir zaman herkese açık HTML/JavaScript dosyalarına veya GitHub deposuna koymayın.

Resmî belgeler:
- [Spotify Authorization Code with PKCE](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow)
- [Spotify Authorization](https://developer.spotify.com/documentation/web-api/concepts/authorization)

---

Açık kaynak kişisel proje. Katkı ve geri bildirimlere açıktır.
