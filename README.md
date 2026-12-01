# 🍐 Armut · Aile Bütçesi

Adres: https://ilknurturkmen1984-ai.github.io/armut/

## 1. GitHub'a yükle
1. **armut** deposu → **Add file → Upload files** → zip'teki her şeyi sürükle (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `icons` klasörü) → **Commit changes**.
2. İlk kezse: **Settings → Pages** → Branch `main` / `(root)` → **Save**.
3. 2–3 dakika sonra adres açılır.

⚠️ **Armut-veri.json dosyasını GitHub'a YÜKLEME.** Depo herkese açık; banka verilerin orada görünür.

## 2. Google ayarı (bir kez)
console.cloud.google.com → **Google Auth Platform → Clients** → YKS-LGS Takip'te kullandığın istemci:
- Authorized JavaScript origins: `https://ilknurturkmen1984-ai.github.io` (zaten var)
- Authorized redirect URIs → **+ Add URI**: `https://ilknurturkmen1984-ai.github.io/armut/`
- **Save**. Ayarın oturması 5 dakika sürebilir.

## 3. İlk açılış
- **Bilgisayarda:** adresi aç → **📂 İlk veriyi yükle** → Drive'daki Armut klasöründen indirdiğin `Armut-veri.json`'u seç → **🔄 Drive'a bağlan**. Drive'ında **Armut Uygulama** klasörü açılır.
- **Telefonda:** adresi aç → **🔄 Drive'a bağlan** (dosya yükleme yok) → Paylaş / ⋮ → **Ana ekrana ekle**.

## 4. Günlük kullanım
- Sağ üstteki düğme: yeşil **Drive'da** = eşitlendi. Kırmızı **Eşitle** = Google oturumu bitti (1 saatte bir), dokun → izin ver → geri döner ve eşitler.
- Oturum yokken de giriş yapabilirsin; bu cihazda kalır, sonraki **Eşitle**'de Drive'a gider.
- Telefonda ve bilgisayarda girilenler birleştirilir, birbirini silmez.
- Her gün ilk eşitlemede `armut_yedek_GÜN.json` yedeği alınır. Ayarlar'da elle yedek ve bilgisayara indirme var.
