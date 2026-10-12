**🌐 Language / Dil:** [English](README.md) | Türkçe

# STDERP — Savunma Sanayi Süreç Takip Yazılımı Tanıtım Sayfası

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.8-7952B3?logo=bootstrap&logoColor=white)
![Durum](https://img.shields.io/badge/Tür-Statik%20Web%20Sitesi-orange)

**STDERP**, savunma sanayinde faaliyet gösteren firmaların üretim, tedarik ve operasyon süreçlerini uçtan uca yönetmesi için **Hetabil Yazılım** tarafından geliştirilen, MIL ve ISO standartlarına uygun bir süreç takip yazılımıdır.

Bu depo, STDERP'in **tanıtım (landing) sayfasını** içerir. Sayfa; yazılımın amacını, modüllerini, raporlama yeteneklerini ve standart uyumluluğunu ziyaretçiye anlatmak için hazırlanmıştır. Proje, Hetabil Yazılım'daki staj sürecinde geliştirilmiştir.

> **Not:** Bu depo STDERP uygulamasının kaynak kodunu değil, yazılımı tanıtan statik web sayfasını içerir.

---

## İçindekiler

1. [Sayfada neler var?](#1-sayfada-neler-var)
2. [Ekran görüntüleri](#2-ekran-görüntüleri)
3. [Kullanılan teknolojiler](#3-kullanılan-teknolojiler)
4. [Proje yapısı](#4-proje-yapısı)
5. [Kurulum ve çalıştırma](#5-kurulum-ve-çalıştırma)
6. [Sayfayı özelleştirme](#6-sayfayı-özelleştirme)
7. [İletişim](#7-iletişim)

---

## 1. Sayfada neler var?

Sayfa yukarıdan aşağıya şu bölümlerden oluşur:

| # | Bölüm | İçerik |
|---|-------|--------|
| 1 | **Üst bar ve menü** | İletişim bilgileri (e-posta, telefon, konum), Hetabil logosu ve Ana Sayfa / Hizmetler / Projeler / İletişim bağlantıları |
| 2 | **Proje başlığı ve giriş** | STDERP'in tek paragraflık tanıtımı |
| 3 | **Stratejik Süreçler, Akıllı Yönetim** | 4 özellik kartı: Entegre Süreç Yönetimi, Kalite & Standart Uyumluluğu, Tam İzlenebilirlik ve Raporlama, Özelleştirilebilir Modüller |
| 4 | **Projeden Görüntüler** | 8 görselden oluşan, 3 saniyede bir otomatik ilerleyen carousel |
| 5 | **Modüler Yapı** | 12 modülün kart görünümü |
| 6 | **Uluslararası Standartlara Uyumluluk** | MIL-STD ve ISO 9001 vurgusu |
| 7 | **24 Farklı Raporlama Türü** | Desteklenen tüm rapor başlıkları |
| 8 | **İletişim ve alt bilgi** | E-posta, adres, telefon ve telif bilgisi |

### Yazılımın 12 modülü

1. **Temel Tanımlamalar** — cari, personel, tezgah, malzeme, takım gibi ana veriler
2. **Teklif** — maliyet hesaplama, yapılabilirlik analizi, tekliften siparişe dönüşüm
3. **Sipariş** — müşteri siparişlerinin kaydı ve takibi
4. **Satın Alma** — malzeme/hizmet talepleri ve tedarikçi yazışmaları
5. **Stok** — depo ve stok hareketleri, kritik seviyede otomatik satın alma tetikleme
6. **İş Emri Hazırlama** — üretim emirleri, rota ve reçete yönetimi
7. **Kalite** — girdi kontrolü, uygunsuzluk yönetimi, ölçüm takibi, kalibrasyon, tedarikçi puanlama
8. **Sevkiyat** — sevk emri, irsaliye ve teslim tutanağı
9. **Yan Sanayi** — dış operasyondaki parçaların takibi
10. **Üretim Veri Girişi** — sahadan iş başlatma, bitirme ve fire girişi
11. **Ekipman Yönetimi** — kesici takım, aparat, tutucu ve kalıp takibi
12. **Raporlar** — sipariş, üretim, kalite, maliyet, personel ve tezgah bazlı analiz

### 24 raporlama türü

<details>
<summary>Tüm rapor başlıklarını göster</summary>

- Teklif Performans Raporu
- Sipariş Performans Raporu
- Satın Alma Performans Raporu
- Yan Sanayide Olan Parçalar Raporu
- Sevkiyat Listesi
- Üretim Fazlası Parça Raporu
- Açık Kapalı Sipariş Listesi
- Devam Eden Operasyon Listesi
- Biten Operasyon Listesi
- Tahmini Maliyet Raporu
- Fire Nedeni Dağılım Raporu
- Kapasite Raporu
- Denetim Bekleyen Parçalar
- Tedarikçi Değerlendirme
- Personel Çalışma Raporu
- Personel Gün Bazlı Toplam Çalışma
- Personel Yıl-Ay Bazlı Toplam Çalışma
- Tezgâh Çalışma Raporu
- Anlık Tezgâh Durum Listesi
- Hatalı Parça – Hurda Raporu
- Personelde Olan Kesici Takım Listesi
- Açık Sipariş Ciro Raporu
- Tarihsel Fiyat Analiz Raporu
- Parça Malzeme Sorgulama

</details>

---

## 2. Ekran görüntüleri

Sayfadaki "Projeden Görüntüler" bölümünde kullanılan görseller `images/project-examples/` klasöründedir.

| | | |
|---|---|---|
| ![Örnek 1](images/project-examples/example1.jpeg) | ![Örnek 2](images/project-examples/example2.jpeg) | ![Örnek 3](images/project-examples/example3.jpeg) |
| ![Örnek 4](images/project-examples/example4.jpeg) | ![Örnek 5](images/project-examples/example5.jpeg) | ![Örnek 6](images/project-examples/example6.jpeg) |
| ![Örnek 7](images/project-examples/example7.jpeg) | ![Örnek 8](images/project-examples/example8.jpeg) | |

---

## 3. Kullanılan teknolojiler

| Teknoloji | Kullanım amacı |
|-----------|----------------|
| **HTML5** | Sayfa iskeleti (`header`, `main`, `section`, `footer`, `address` gibi anlamsal etiketler) |
| **CSS3** | Özel stiller: gradyanlar, kart düzenleri, flexbox, sabit üst bar (`style.css`) |
| **Bootstrap 5.3.8** | Carousel bileşeni için CSS ve JS paketi (CDN üzerinden, jsDelivr) |
| **Google Fonts** | *Inter* ve *Space Grotesk* yazı tipleri |

Derleme adımı, paket yöneticisi veya backend yoktur; sayfa doğrudan tarayıcıda çalışır.

---

## 4. Proje yapısı

```text
STDERP/
├── index.html                  # Tek sayfa: tüm içerik burada
├── style.css                   # Özel stil dosyası
├── README.md                   # English documentation
├── README.tr.md                # Türkçe dokümantasyon
└── images/
    ├── favicon.png             # Tarayıcı sekmesi ikonu ve alt bilgi logosu
    ├── HETABIL-RENKLI.svg      # Hetabil logosu (üst menü)
    ├── title-background.png    # Başlık alanı arka planı
    ├── studio-picture.png      # "Uluslararası Standartlara Uyumluluk" bölümü görseli
    └── project-examples/       # Carousel görselleri
        ├── example1.jpeg
        ├── ...
        └── example8.jpeg
```

---

## 5. Kurulum ve çalıştırma

Ek bir kurulum gerekmez. Aşağıdaki yöntemlerden birini seçebilirsiniz.

### Yöntem A — Doğrudan tarayıcıda açma (en hızlısı)

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/berkaycinar-dev/STDERP.git
   ```
2. Proje klasörüne girin:
   ```bash
   cd STDERP
   ```
3. `index.html` dosyasına çift tıklayın veya tarayıcıya sürükleyin.

### Yöntem B — Yerel sunucu ile çalıştırma

1. Depoyu klonlayıp klasöre girin (Yöntem A, adım 1–2).
2. Klasörde basit bir sunucu başlatın (Python yüklüyse):
   ```bash
   python -m http.server 8000
   ```
3. Tarayıcıda `http://localhost:8000` adresini açın.

### Yöntem C — VS Code Live Server

1. VS Code'da klasörü açın.
2. **Live Server** eklentisini yükleyin.
3. `index.html` üzerinde sağ tıklayıp **Open with Live Server** seçeneğini kullanın.

> **İnternet bağlantısı gerekir:** Bootstrap (CSS ve JS) ve Google Fonts CDN üzerinden yüklenir. Çevrimdışı çalışmada sayfa yazı tipleri ve Bootstrap stilleri olmadan görüntülenir.

---

## 6. Sayfayı özelleştirme

| Yapmak istediğiniz | Düzenlenecek yer |
|--------------------|------------------|
| Başlık ve giriş metnini değiştirmek | `index.html` → `project-info` bölümü |
| Özellik kartlarını düzenlemek | `index.html` → `info-cards` bölümü |
| Modül eklemek/çıkarmak | `index.html` → `modul-card-container` içindeki `card` blokları |
| Rapor listesini güncellemek | `index.html` → `reporting-types` içindeki `reporting-type` blokları (başlıktaki "24" sayısını da güncelleyin) |
| Carousel görselini değiştirmek | `images/project-examples/` altındaki dosyayı aynı adla değiştirin |
| Carousel hızını ayarlamak | `index.html` → `#carouselExample` üzerindeki `data-bs-interval` (milisaniye) |
| İletişim bilgilerini güncellemek | `index.html` → üst bar (`address`), `contact` ve `footer` bölümleri |
| Renk ve boşlukları değiştirmek | `style.css` |

---

## 7. İletişim

STDERP'i detaylı incelemek ve firmanıza özel düzenlemeler için **Hetabil Yazılım** ile iletişime geçebilirsiniz.

- **E-posta:** [info@hetabil.com](mailto:info@hetabil.com)
- **Telefon:** +90 312 911 12 57
- **Adres:** İvedik OSB Mah. 2224. Cad. No:1/116, Yenimahalle / Ankara — Teknopark Ankara TGB Yerleşkesi
- **Web:** [hetabil.com](https://hetabil.com)

© Hetabil Yazılım 2022 – 2026. Tüm hakları saklıdır.
