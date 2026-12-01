# 🏯 Shogi Akademi — Japon Satrancı Eğitim, Yapay Zeka & Canlı Arena (PWA)

**Shogi Akademi**, Avrupa Shogi Federasyonları Birliği (**FESA**) resmi oyun kurallarına tam uyumlu, sıfırdan başlayanlara adım adım Shogi öğreten, yapay zeka motoruna karşı pratik imkânı sunan ve **Firebase Realtime Database & Authentication** altyapısıyla gerçek zamanlı çok oyunculu maçlara olanak tanıyan mobil uyumlu (PWA) web uygulamasıdır.

---

## ✨ Özellikler

* **🌐 Canlı Çok Oyunculu Arena (Firebase):** Oda kodu oluşturma, arkadaşa oda kodu gönderip katılma, gerçek zamanlı hamle senkronizasyonu, canlı rakip durumu ve sohbet/tebrik mesajları.
* **🤖 Yapay Zeka Motoru (Minimax + Alpha-Beta):** 3 zorluk seviyesi (*Başlangıç*, *Orta*, *Usta*), 3 hamle hızı (*Yavaş*, *Normal*, *Hızlı*) ve canlı en iyi hamle önerici.
* **🎓 6 Adımlı İnteraktif Akademi:** Tahta düzeni, Altın/Gümüş Generaller, Terfi (Promotion), Ejderha Kral/At, Taş İndirme (*Drop*) ve FESA yasakları (*Nifu*, *Uchifuzume*).
* **🔍 Büyük Taş Ansiklopedisi & Kanji Testi:** Görsel hafıza ipuçları, çift dilli (**Türkçe / Japonca**) sesli telaffuz ve 10 soruluk puanlı sınav.
* **🎨 Tema & Profil Sistemi:** 5 farklı uygulama renk teması, 5 farklı ahşap tahta dokusu, Kyu/Dan rütbe ilerlemesi ve mobil ana ekrana kurulabilir **PWA** desteği.

---

## 🚀 GitHub Pages Kurulumu

1. Bu klasördeki tüm dosyaları (`index.html`, `manifest.json`, `sw.js`, `README.md` ve `icons/` klasörü) yeni bir GitHub deposuna (repository) yükleyin.
2. GitHub deponuzda **Settings → Pages** sekmesine gidin.
3. **Source** kısmından `Deploy from a branch` seçeneğini işaretleyin, dal olarak `main` (veya `master`) ve klasör olarak `/ (root)` seçip **Save** butonuna basın.
4. Birkaç dakika içinde uygulamanız `https://kullaniciadiniz.github.io/depo-adiniz/` adresinde yayına girecektir.

---

## 🔥 Firebase Canlı Çok Oyunculu Arena Kurulumu (Adım Adım)

Canlı çok oyunculu arenayı aktif etmek için ücretsiz bir Firebase projesi bağlamanız yeterlidir:

### 1. Firebase Projesi Oluşturma
1. [Firebase Console](https://console.firebase.google.com/) adresine gidin ve **Add project** (Proje ekle) diyerek projenizi oluşturun.
2. Sol menüden **Build → Authentication** bölümüne girin, **Get started** deyin ve **Sign-in method** sekmesinden **Anonymous** (Anonim) ile **Email/Password** sağlayıcılarını etkinleştirin (**Enable → Save**).

### 2. Realtime Database Oluşturma
1. Sol menüden **Build → Realtime Database** bölümüne girin ve **Create Database** butonuna tıklayın.
2. Sunucu konumunu seçip **Start in test mode** ile başlatın.
3. **Rules (Kurallar)** sekmesinde odaların güvenliği için şu kuralları kullanabilirsiniz:
```json
{
  "rules": {
    "shogi_rooms": {
      ".read": "auth != null",
      ".write": "auth != null"
    },
    "shogi_users": {
      "$uid": {
        ".read": "auth != null",
        ".write": "auth != null && auth.uid == $uid"
      }
    }
  }
}
```

### 3. Web Uygulaması Yapılandırma Kodunu Alma ve Uygulamaya Girme
1. Firebase Console'da sol üstteki **⚙️ Project Settings** (Proje Ayarları) sayfasına girin.
2. En alttaki **Your apps** bölümünden `</>` (Web) ikonuna tıklayın, uygulamaya bir isim verip kaydedin.
3. Ekranda görünen `firebaseConfig` nesnesini kopyalayın (`apiKey`, `authDomain`, `databaseURL`, `projectId`, `storageBucket`, `messagingSenderId`, `appId`).
4. Uygulama içinde **🌐 Canlı Arena** sekmesindeki **"🔧 Firebase Bağlantı Ayarları"** paneline bu bilgileri yapıştırıp **Kaydet ve Bağlan** butonuna tıklayın (veya doğrudan `index.html` içindeki `DEFAULT_FIREBASE_CONFIG` alanına kalıcı olarak yazın).

---

## 📱 Mobil Cihaza Uygulama Olarak Yükleme (PWA)

* **Android (Chrome):** GitHub Pages bağlantısını açın → Sağ üst köşedeki **⋮ (Üç Nokta)** menüsüne dokunun → **"Ana ekrana ekle"** veya **"Uygulamayı yükle"** seçeneğini onaylayın.
* **iOS / iPhone / iPad (Safari):** Bağlantıyı Safari ile açın → Alt bardaki **Paylaş (↑)** simgesine dokunun → **"Ana Ekrana Ekle"** seçeneğine dokunun.

---

## 📂 Dosya Yapısı

```text
├── index.html          # Tüm oyun motoru, yapay zeka, ses sistemi ve Firebase Arena arayüzü
├── manifest.json       # Mobil PWA uygulama kimliği ve ikon tanımları
├── sw.js               # Çevrimdışı önbellekleme ve mobil kurulum Service Worker dosyası
├── README.md           # Kurulum ve Firebase yapılandırma rehberi
└── icons/              # Mobil ve masaüstü uygulama ikonları (64, 180, 192, 512 px)
```
