# Spotify Widget

OBS yayınlarında Spotify'da çalan şarkıyı canlı olarak gösteren, mevsimlere göre görünümü değişen şeffaf bir tarayıcı widget'ı.

**Canlı widget:** https://kiyanc.github.io/Spotify-Widget/

## Özellikler

- Çalan şarkının adı, sanatçısı ve albüm kapağı
- Şarkı ilerleme çubuğu ve süre bilgisi
- Hareketli ses görselleştiricisi
- Mevsime göre otomatik tema ve parçacık efektleri:
  - Kış: kar taneleri
  - İlkbahar: kiraz çiçekleri, laleler, papatyalar ve pembe tonlarda bahar efektleri
  - Yaz: güneş ve sahil temalı semboller
  - Sonbahar: dökülen yapraklar
- Şeffaf arka plan; OBS sahnelerine uygundur
- Spotify bağlantısı için OAuth 2.0 Authorization Code with PKCE kullanır
- Ayrı bir sunucu kurmaya gerek yoktur

## OBS'de Kurulum

1. OBS'yi açın ve widget'ı eklemek istediğiniz sahneyi seçin.
2. Kaynaklar bölümündeki + simgesine tıklayın.
3. Tarayıcı (Browser) kaynağını seçin ve bir isim verin.
4. URL alanına şu adresi yapıştırın:  
   https://kiyanc.github.io/Spotify-Widget/
5. Genişliği 650, yüksekliği 155 olarak ayarlayın.
6. Tamam diyerek kaynağı ekleyin.

## Spotify'a Bağlanma

1. Widget kartına tıklayın.
2. Açılan Spotify sayfasında hesabınızla giriş yapın.
3. İstenen izinleri inceleyip onaylayın.
4. İşlem tamamlandığında widget'a geri dönülür ve çalan şarkı görüntülenir.

Bağlantı bilgileri kullandığınız tarayıcının yerel depolama alanında tutulur. OBS'de kullanıyorsanız bağlantıyı OBS Tarayıcı kaynağı içinden yapmanız gerekir. Tarayıcı verilerini temizlerseniz yeniden bağlanmanız gerekebilir.

## Sorun Giderme

- **Spotify bağlantısı bekleniyor:** Widget kartına tıklayıp Spotify bağlantısını tamamlayın.
- **Yönlendirme / redirect hatası:** Spotify yetkilendirmesinin https://kiyanc.github.io/Spotify-Widget/ adresine dönmesine izin verildiğinden emin olun.
- **Şarkı görünmüyor:** Spotify'da bir şarkı çaldığından ve bağlantı izninin verildiğinden emin olun. Widget bilgileri yaklaşık 5 saniyede bir yeniler.

## Kendi Sürümünü Yayınlamak

1. Depoyu GitHub hesabınıza fork edin.
2. Spotify Developer Dashboard üzerinden kendi uygulamanızı oluşturun.
3. Uygulamanızın Redirect URI alanına kendi GitHub Pages adresinizi tam olarak ekleyip kaydedin.
4. index.html dosyasındaki CLIENT_ID değerini kendi Spotify uygulamanızın Client ID değeriyle değiştirin.
5. Depo ayarlarından Pages bölümünü açıp main dalını ve kök klasörü yayın kaynağı olarak seçin.

**Güvenlik:** Bu proje PKCE akışını kullanır; Spotify Client Secret kod içine eklenmemelidir. Client ID gizli değildir. Kendi sürümünüzü yayınlarken Redirect URI adresinin Spotify Developer Dashboard'daki adresle birebir aynı olması gerekir.

---

Açık kaynak kişisel proje. Katkı ve geri bildirimlere açıktır.
