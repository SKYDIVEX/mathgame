# MathGame — Dosya Haritası ve Yapay Zekâ Ajanı Yönergesi

> **BU DOSYAYI İLK OKU.** Herhangi bir kod değişikliği yapmadan önce aşağıdaki kuralların tamamını sırayla uygula. Hiçbir adımı atlama.

`index.html` sadece HTML iskeletidir. Tüm kod `css/` ve `js/` altındadır ve **`index.html`'deki sırayla** yüklenir. Tüm dosyalar klasik `<script>` etiketidir (ES module değil, global scope ortaktır).

| Klasör / Dosya | Görevi |
|---|---|
| `js/config.js` | `WORKER_URL`, `APP_VERSION`, hata yakalayıcılar, `mgOnReady` kapısı (**en önce yüklenir**) |
| `js/core/` | i18n, state/kayıt, DOM referansları, ses, yardımcılar |
| `js/ui/` | ekran geçişi, modallar, ayarlar, giriş ekranı, ripple |
| `js/game/` | oyun motoru (matematik + absürt), sayaç yamaları |
| `js/features/` | ekonomi, klan, başarımlar, istatistik/efektler, tema, günlük görevler, arka plan kütüphanesi |
| `js/auth/` | Firebase/Worker giriş, oturum, PIN |
| `js/admin/` | admin paneli, rozetler, süper admin |
| `js/social/` | sohbet, genel profil, etkinlik, duyuru/anket, geri bildirim, meydan okuma, klan sohbet |
| `js/boot/init.js` | açılış (INIT) — **tüm modüllerden sonra** çalışır |
| `js/patches/` | v3.1 / v3.2 yamaları |
| `js/boot/ready.js` | en son; `mgOnReady` ile bekleyen işleri serbest bırakır |

---

## 1. YASAKLAR (ASLA YAPMA)
1. **Veri silme:** Kullanıcı (`users`), liderlik tablosu (`leaderboard`), klan (`clans`) veya başarım (`achievements`) verilerini **ASLA silme**.
2. **Canlı oturumları bozma:** Giriş/auth akışını (`fb_`, `/firebase-login`, `TOKEN_SECRET` vb.) kullanıcı açıkça onaylamadan değiştirme.
3. **Gizli bilgi yazma:** API anahtarı, token, şifre veya gizli değişkenleri koda, commit mesajına ya da GitHub Release notuna **ASLA yazma**.
4. **Açık sızdırma:** GitHub Release açıklamasında veya `README.md` içinde *"XSS açığı kapatıldı"*, *"token bypass düzeltildi"* gibi **zafiyet/sömürü detayı ASLA yazma**.
   - ❌ YANLIŞ: `"admin-panel.js ve feedback'teki XSS açığı kapatıldı."`
   - ✅ DOĞRU: `"Arayüz ve veri görüntüleme güvenliği iyileştirildi."`
5. **Dosya sırasını bozma:** Bir dosyanın en üstünde (fonksiyon dışında) çalışan kod, kendisinden **sonra** yüklenen bir dosyadaki fonksiyon veya değişkeni çağırmaz.

---

## 2. SÜRÜM NUMARASI SEÇİMİ (TABLOYA BAK, TAHMİN ETME)
Önce `js/config.js` içindeki mevcut `APP_VERSION` değerini oku (örn. `v4.2`). Sonra yaptığın değişikliğe göre **yalnızca şu 4 satırdan birini** seç:

| Değişiklik Büyüklüğü | Örnek İşler | Kural | Örnek |
|---|---|---|---|
| **Küçük (Patch)** | Tek bir hata düzeltmesi, yazım/renk/boşluk ayarı | 3. sayıyı `+1` yap (yoksa `.1` ekle) | `v4.2` → `v4.2.1` <br> `v4.2.1` → `v4.2.2` |
| **Orta (Minor)** | Birden fazla hata düzeltmesi veya ufak özellik | 2. sayıyı `+1` yap (3. sayıyı sil) | `v4.2` → `v4.3` <br> `v4.2.3` → `v4.3` |
| **Orta–Üst** | Büyük özellik paketi veya kapsamlı ekran yenileme | 2. sayı **5–9 (5 dahil)** ise **10** yap; **0–4** ise **5** yap | `v4.2` → `v4.5` <br> `v4.4` → `v4.5` <br> `v4.5` → `v4.10` <br> `v4.8` → `v4.10` |
| **Büyük (Major)** | Baştan aşağı yeni mimari / yeni nesil sürüm | 1. sayıyı `+1` yap, 2. sayıyı `0` yap | `v4.3` → `v5.0` |

---

## 3. YAYINLARKEN GÜNCELLENMESİ ZORUNLU 4 DOSYA
Eski sürüm `OLD` (örn. `4.2`), yeni sürüm `NEW` (örn. `4.3`) olsun. **Dördünü de** güncellemeden işi bitirme:

1. **`js/config.js`:** `var APP_VERSION = 'vNEW';` yap.
2. **`index.html`:** Görünen tüm `vOLD` metinlerini `vNEW` yap **VE** tüm `?v=OLD` ifadelerini `?v=NEW` yap (bul-değiştir ile).
3. **`sw.js`:** `CACHE_NAME` içindeki `vOLD` değerini `vNEW` yap **VE** tüm `?v=OLD` ifadelerini `?v=NEW` yap (bul-değiştir ile).
4. **`README.md`:** Üstteki sürüm metnini `vNEW` yap ve en üste güvenli (açık detayı içermeyen) `## vNEW Değişiklikleri` maddelerini ekle.

> **Yeni dosya eklediysen:** Hem `index.html` içine `<script>`/`<link>` (sonunda `?v=NEW` ile) **hem de** `sw.js` içindeki `OFFLINE_URLS` listesine (sonunda `?v=NEW` ile) ekle.

---

## 4. ADIM ADIM İŞ AKIŞI (SIRAYLA YAP)
- [ ] **Adım 1:** `MODULES.md` ve `js/config.js` dosyalarını okuyup mevcut sürümü (`APP_VERSION`) not et.
- [ ] **Adım 2:** Bölüm 2'deki tablodan yeni sürüm numarasını (`vNEW`) belirle.
- [ ] **Adım 3:** İstenen kod değişikliklerini yap. (Bölüm 1'deki yasakları ihlal etme.)
- [ ] **Adım 4:** Değiştirdiğin **her `.js` dosyası** (ve `sw.js`) için sözdizimi kontrolü çalıştır:
  ```bash
  node --check dosya_yolu.js
  ```
  Hata varsa düzeltmeden devam etme.
- [ ] **Adım 5:** Bölüm 3'teki **4 dosyanın tamamında** sürüm ve `?v=NEW` güncellemelerini yap. Kontrol komutu:
  ```bash
  grep -oE '\?v=[0-9.]+' index.html sw.js | sort | uniq -c
  ```
  Çıktıda eski `?v=OLD` kalmamalı, hepsi `?v=NEW` olmalı.
- [ ] **Adım 6:** Değişiklikleri anlamlı bir commit mesajıyla GitHub'a gönder (`vNEW: ...`).
- [ ] **Adım 7:** GitHub **Releases** bölümünde **tam olarak `vNEW` etiketiyle** yeni bir Release oluştur. Açıklamasında:
  - Yalnızca kullanıcıların göreceği/hissedeceği değişiklikleri kısa maddelerle yaz.
  - Güvenlik düzeltmesi varsa sadece genel ifade kullan (*"Güvenlik ve kararlılık iyileştirildi"*).
  - Hiçbir dosya adı, açık türü veya token yazma.

---

## 5. KENDİ KENDİNİ KONTROL ET (BİTİRMEDEN ÖNCE)
- [ ] `node --check` tüm değiştirilen JS dosyalarında hatasız geçti mi?
- [ ] `index.html` ve `sw.js` içinde hiç eski `?v=` kaldı mı? (Hayır olmalı.)
- [ ] `js/config.js`, `index.html`, `sw.js` ve `README.md` aynı sürümü mü gösteriyor?
- [ ] Kullanıcı/liderlik verilerine ve canlı oturumlara dokunulmadı mı?
- [ ] GitHub Release `vNEW` etiketiyle ve güvenlik açığı detayı olmadan yayınlandı mı?
