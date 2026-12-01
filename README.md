# 🏯 Shogi Akademi — Japon Satrancı Eğitim, Yapay Zeka & Canlı Arena (PWA)

**Shogi Akademi**, Avrupa Shogi Federasyonları Birliği (**FESA**) resmi oyun kurallarına tam uyumlu, adım adım Shogi öğreten, yapay zeka motoruna karşı pratik imkânı sunan ve **Firebase Realtime Database & Authentication** altyapısıyla gerçek zamanlı çok oyunculu maçlara olanak tanıyan mobil uyumlu (PWA) web uygulamasıdır.

---

## 📂 Dosya Yapısı (Klasörsüz Tek Dizin)

Tüm dosyalar GitHub Pages'e sürükle-bırak yöntemiyle tek seferde yüklenebilmesi için ana dizinde yer alır:

```text
├── index.html              # Ana uygulama, yapay zeka, ses sistemi ve Firebase Arena
├── manifest.json           # Mobil PWA uygulama kimliği ve ikon tanımları
├── sw.js                   # Çevrimdışı önbellekleme ve mobil kurulum Service Worker dosyası
├── icon-64.png             # Tarayıcı sekme ikonu (64x64)
├── apple-touch-icon.png    # iOS Ana Ekran ikonu (180x180)
├── icon-192.png            # Android / Chrome PWA ikonu (192x192)
├── icon-512.png            # Android / Chrome yüksek çözünürlüklü PWA ikonu (512x512)
└── README.md               # Kurulum ve kullanım kılavuzu
```

---

## 🚀 GitHub Pages Kurulumu

1. Bu klasördeki **8 dosyanın tamamını** yeni bir GitHub deposunun (repository) ana dizinine sürükleyip yükleyin.
2. GitHub deponuzda **Settings → Pages** sekmesine gidin.
3. **Source** kısmından `Deploy from a branch` seçeneğini işaretleyin, dal olarak `main` (veya `master`) ve klasör olarak `/ (root)` seçip **Save** butonuna basın.
4. Birkaç dakika içinde uygulamanız `https://kullaniciadiniz.github.io/depo-adiniz/` adresinde yayına girecektir.
