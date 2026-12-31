# MathGame — SKYDIVEX

Modüler, PWA destekli ve çevrimdışı çalışabilen matematik & absürt sorular web oyunu (**v4.3**).

## Canlı Oyun
- **GitHub Pages:** `https://skydivex.github.io/mathgame/`

## Özellikler
- **Matematik Modu:** Seviyeye göre zorlaşan 4 işlem, eksik sayı ve denklem soruları.
- **Absürt Mod:** Yapay zeka destekli eğlenceli çoktan seçmeli sorular.
- **Meydan Okuma Modu:** Çırak, Savaşçı, Efsane ve Tanrı seviyelerinde süreye karşı yarış (misafir olarak da oynanabilir).
- **Ekonomi & Görevler:** Coin, elmas, jokerler, günlük/haftalık görevler ve başarımlar.
- **Sosyal:** Klan sistemi, liderlik tablosu, oyuncu arama ve profil sayfaları.
- **PWA:** Ana ekrana eklenebilir ve Service Worker (`sw.js`) ile çevrimdışı önbellek desteklidir.

## Proje Yapısı
Dosya haritası, sürüm artırma, güvenlik ve yayın kuralları için [MODULES.md](MODULES.md) dosyasına bakabilirsiniz.

## v4.3 Değişiklikleri
- Mobil cihazlarda oyun içi dikey kaydırma sorunu giderildi.
- Profil penceresinde üst alanın içerikle üst üste binmesi ve kapatma butonunun konum hatası düzeltildi.
- Arayüz ve veri görüntüleme güvenliği ile performans iyileştirmeleri yapıldı.
- Kod içi tekrar eden yapılandırma tanımları sadeleştirildi ve sürüm takibi merkezileştirildi.
- Önbellek ve uygulama sürümü `v4.3` olarak güncellendi.

## v4.1 Değişiklikleri
- Çıkarma denklem sorularındaki işaret hatası ve tam sayı cevap toleransı düzeltildi.
- Absürt Mod ↔ Matematik geçişinde `#rewardUI` elementinin silinme sorunu giderildi.
- `daily-tasks.js` içindeki çakışan eski `claimDailyReward` kaldırılarak `economy.js` sürümüyle birleştirildi.
- Eksik Türkçe çeviri anahtarları (`challenge_mode`, `challenge_sub`, `my_inventory`, `absurd_loading` vb.) eklendi.
- Misafir kullanıcıların Meydan Okuma modunu oynayabilmesi ve Profil'e tıkladığında giriş ekranının açılması sağlandı.
- Masaüstü sol menüde "Ana Menü" yönlendirmesi ve profil avatar `z-index` kesilme sorunu düzeltildi.
- İstek/şikayet listesinde metin güvenliği güçlendirildi.
- Mobilde hızlı dokunuşları yutan `touchend` `preventDefault()` kaldırıldı.
- Önbellek ve uygulama sürümü `v4.1` olarak güncellendi.

## Lisans
Bu proje [LICENSE](LICENSE) dosyası altındaki lisans koşullarına tabidir.
