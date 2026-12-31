# Spotify Widget

OBS yayınlarında Spotify'da çalan parçayı gösteren, mevsimlere göre görünümü değişen şeffaf tarayıcı widget'ı.

**Canlı widget:** https://kiyanc.github.io/Spotify-Widget/

## Widget Önizlemesi

![Spotify Widget kış temalı önizleme](assets/widget-preview.svg)

> Görsel, widget arayüzünü tanıtan temsili bir önizlemedir. OBS'deki canlı görünüm, bağlı Spotify hesabındaki şarkı ve mevcut mevsime göre değişir.

## Proje Müziği

🎵 [Justice – Flower In A Hurricane (feat. Tame Impala, SZA & King Gizzard & The Lizard Wizard)](https://open.spotify.com/track/4HCOHRCSQelz2GPX8iTamO)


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
- Her kullanıcının kendi Spotify hesabını bağladığı OAuth 2.0 + PKCE akışı
- Şarkı bilgileri yaklaşık **2 saniyede bir** kontrol edilir

## OBS'ye Kurulum

1. OBS'yi açın ve widget'ı ekleyeceğiniz sahneyi seçin.
2. **Kaynaklar** bölümündeki **+** simgesine tıklayın.
3. **Tarayıcı (Browser)** kaynağını seçin ve yeni kaynak oluşturun.
4. Spotify bağlantısını aşağıdaki adımlarla tamamladıktan sonra alacağınız kişisel kodu URL'ye ekleyin:

   `https://kiyanc.github.io/Spotify-Widget/?code=KENDİ_BAĞLANTI_KODUNUZ`

5. **Genişlik:** `650` — **Yükseklik:** `155` olarak ayarlayın.
6. **Tamam**'a tıklayın.
7. Widget görünmüyorsa Browser kaynağına sağ tıklayıp **Yenile** seçeneğini kullanın.

## Spotify Hesabını Bağlama

Spotify bağlantısını OBS'nin küçük etkileşim penceresinden değil, normal bir web tarayıcısından tamamlayın.

1. Normal tarayıcıda şu adresi açın:  
   https://spotify-widget-auth.kiyancarap1912.workers.dev/login
2. Spotify hesabınızla giriş yapın.
3. İstenen şu anda çalan parçayı görüntüleme iznini onaylayın.
4. İşlem sonunda size özel 12 karakterli bağlantı kodu gösterilir.
5. OBS'deki Browser kaynağının URL'sini şu biçimde düzenleyin:

   `https://kiyanc.github.io/Spotify-Widget/?code=12_KARAKTERLİ_KODUNUZ`

6. Kendi kodunuzu ekleyip kaynağı yenileyin.

## Gizlilik ve Hesap Güvenliği

Spotify Widget, kullanıcıların Spotify hesaplarına izinsiz erişmek veya hesaplarını yönetmek amacıyla geliştirilmemiştir.

- Spotify şifrenizi bu projeye yazmazsınız. Giriş ve izin onayı, Spotify'ın kendi resmî giriş sayfasında yapılır.
- Uygulama yalnızca `user-read-currently-playing` iznini ister. Bu izin, o anda çalan parçanın bilgilerini görüntülemek içindir.
- Widget; Spotify hesabınızın şifresini, e-posta adresinizi veya hesabınız üzerinde kontrol yetkisini istemez.
- Spotify erişim ve yenileme belirteçleri, şarkı bilgisini alabilmek için bağlantı servisi tarafından Cloudflare KV'de saklanır ve kullanılır. Bu nedenle teknik olarak bağlantı servisini işleten proje sahibi bu depolama altyapısının yöneticisidir; "hiçbir teknik erişim mümkün değildir" şeklinde bir garanti verilmez.
- Widget, Spotify hesabınızda şarkı çalma/durdurma, çalma listesi değiştirme veya profil bilgilerini düzenleme işlemleri yapmaz.
- İstediğiniz zaman Spotify hesap ayarlarınızdan uygulamanın erişimini kaldırabilirsiniz.

**Güvenlik önerisi:** Kişisel bağlantı kodunuzu kimseyle paylaşmayın. Bu kod, sizin Spotify bağlantınıza erişmek için kullanılabilir.

## Bağlantı Kodları ve Süreklilik

- Yeni sistemde oluşturulan bağlantı kodları KV depolamasında otomatik 30 günlük süreyle silinmez; normal şartlarda kodu 30 gün sonra yenilemeniz gerekmez.
- Yeni bir kod oluşturmak, önceki kodu kendiliğinden silmez. Her kod ayrı bir bağlantı olarak saklanır.
- **Önemli geçiş notu:** Güncellemeden önce oluşturulmuş eski kodlar, ilk oluşturuldukları zamanki 30 günlük sona erme süresini korur. Süresi dolarsa Spotify hesabını yeniden bağlayıp yeni sistemde yeni kod almanız gerekir.
- Kodun süresiz saklanması Spotify oturumunun sonsuza kadar geçerli olacağı anlamına gelmez. Spotify erişimi iptal ederse, yenileme belirteci geçersizleşirse veya kullanıcı uygulama erişimini kaldırırsa yeniden bağlanmak gerekebilir.
- Her kullanıcı kendi Spotify hesabını bağlamalı ve kendi kodunu kullanmalıdır.
- Bağlantı kodu hesabınıza erişim sağlayan özel bir anahtar gibi davranır. **Kimseyle paylaşmayın ve herkese açık ekran görüntülerinde göstermeyin.**

## Sorun Giderme

- **Spotify bağlantısı bekleniyor:** OBS Browser URL'sinde `?code=` bölümünün ve kişisel bağlantı kodunuzun bulunduğunu kontrol edin.
- **Bağlantı kodu bulunamadı:** Kodun doğru girildiğini kontrol edin. Eski kodun süresi dolmuş olabilir; bu durumda yeniden bağlanıp yeni kod alın.
- **Şu anda müzik çalmıyor:** Spotify'da bir parça başlatın.
- **Spotify oturumu yenilenemedi:** Spotify hesabını yeniden bağlayıp yeni bir kod alın.
- **Sunucuya ulaşılamıyor:** İnternet bağlantınızı kontrol edip OBS Browser kaynağını yenileyin.
- **Şarkı bilgisi gecikmeli geliyor:** Widget verileri yaklaşık 2 saniyede bir kontrol eder; Spotify ve ağ kaynaklı ek gecikmeler olabilir.

## Teknik Bilgiler

- Ön yüz: HTML, CSS ve JavaScript; GitHub Pages üzerinden yayınlanır.
- Bağlantı servisi: Cloudflare Worker ve KV depolaması.
- Yetkilendirme: Spotify OAuth 2.0 Authorization Code with PKCE.
- İzin kapsamı: `user-read-currently-playing`.
- Spotify erişim belirteçleri widget'ın ön yüzüne verilmez; bağlantı servisi tarafından yönetilir.
- Yeni bağlantı kayıtları için otomatik 30 günlük KV sona erme süresi kullanılmaz.

## Copyright & Ownership

© 2026 Kiyanc. All rights reserved.

Spotify Widget, Kiyanc tarafından özgün olarak geliştirilmiş bir projedir. Projenin özgün tasarımı, arayüz düzeni, mevsimsel görsel efektleri ve özel geliştirmeleri Kiyanc'a aittir.

Hak sahibinin önceden yazılı izni olmadan projenin kopyalanması, yeniden yayımlanması, değiştirilerek başka bir proje adı altında sunulması veya ticari amaçla dağıtılması için izin verilmemektedir.

Bu bildirim, Spotify veya kullanılan üçüncü taraf hizmetlerin marka ve fikrî mülkiyet haklarını kapsamaz.

## Kendi Kopyanı Yayınlamak

Bu depo, yukarıdaki Cloudflare bağlantı servisine ve onun GitHub Pages alan adı için ayarlanmış CORS iznine bağlıdır. Depoyu fork edip yalnızca GitHub Pages üzerinden yayınlamak bağımsız bir kopya oluşturmak için yeterli değildir.

Kendi sürümünüzü bağımsız çalıştırmak için kendi Spotify Developer uygulamanızı, HTTPS yönlendirme adresinizi, Cloudflare Worker'ınızı ve KV alanınızı yapılandırmanız; Worker'daki izin verilen kaynak adresini de kendi yayın adresinize göre ayarlamanız gerekir. Spotify yönlendirme adresi, Developer Dashboard'da kayıtlı adresle birebir eşleşmelidir. Client Secret'ı herkese açık HTML/JavaScript dosyalarına veya GitHub deposuna koymayın.

Resmî belgeler:
- [Spotify Authorization Code with PKCE](https://developer.spotify.com/documentation/web-api/tutorials/code-pkce-flow)
- [Spotify Authorization](https://developer.spotify.com/documentation/web-api/concepts/authorization)

---

Açık kaynak kişisel proje. Katkı ve geri bildirimlere açıktır.
