# HatayApp

**City guide and community platform for Hatay, Türkiye.** Live at **[www.hatayapp.com](https://www.hatayapp.com)** · [English version](https://www.hatayapp.com/en)

[English](#english) · [Türkçe](#türkçe)

![HatayApp home page](docs/home.jpg)

> This repository is a project showcase. The application runs in production, so its source code is kept private. I am happy to walk through the code in an interview.

## English

HatayApp brings locals and visitors together in one place: a community feed, reviews of local businesses, and a travel guide covering the districts of Hatay. I designed, built and deployed it on my own, from the interface to the server.

### Features

- **Community feed (Meydan):** posts with photos, comments and likes
- **Local businesses:** profiles by category and district, star ratings, business applications
- **Travel guide:** places by category and district, with practical tips and directions
- **Two languages:** Turkish and English pages
- **Accounts:** sign-up, sessions, one-time recovery code for password reset, notifications
- **Admin panel:** users, posts, businesses, reports, archive and audit log
- **SEO:** per-page metadata, sitemap and JSON-LD structured data

### Tech stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript |
| Backend | Next.js route handlers |
| Database | SQLite (better-sqlite3) with versioned migrations |
| Images | sharp: resizing, WebP conversion, location metadata removal |
| Infrastructure | Ubuntu 24.04, nginx, systemd, HTTPS with automatic renewal |

### Architecture

```mermaid
flowchart LR
    U[Browser] -->|HTTPS| N[nginx<br/>TLS, rate limiting]
    N --> A[Next.js app<br/>pages and API]
    A --> D[(SQLite)]
    A --> I[Uploaded images<br/>WebP]
    D --> B[Daily backups]
    I --> B
```

### Engineering notes

- Passwords are hashed with scrypt; recovery codes are stored only as hashes.
- State-changing requests are checked for same-site origin, and sensitive endpoints are rate limited.
- Deployment is scripted: the release is built on the server, then switched over, and the last three releases are kept for rollback.
- Sample accounts are labelled as samples in the interface and excluded from search engines.

### Screenshots

| Travel guide | District page |
|---|---|
| ![Travel guide](docs/travel-guide.jpg) | ![District page](docs/district.jpg) |

![English home page](docs/home-en.jpg)

## Türkçe

**Hatay için şehir rehberi ve topluluk platformu.** Yayında: **[www.hatayapp.com](https://www.hatayapp.com)**

HatayApp, Hataylıları ve şehre gelenleri tek yerde buluşturur: topluluk akışı, esnaf değerlendirmeleri ve Hatay'ın ilçelerini kapsayan gezi rehberi. Arayüzden sunucuya kadar tasarımını, geliştirmesini ve yayına alınmasını tek başıma yaptım.

### Özellikler

- **Meydan (topluluk akışı):** fotoğraflı paylaşım, yorum ve beğeni
- **Esnaf:** kategori ve ilçeye göre profiller, yıldızlı değerlendirme, işletme başvurusu
- **Gezi rehberi:** kategori ve ilçeye göre yerler, pratik bilgiler ve yol tarifi
- **İki dil:** Türkçe ve İngilizce sayfalar
- **Hesaplar:** kayıt, oturum, şifre sıfırlama için tek seferlik kurtarma kodu, bildirimler
- **Yönetim paneli:** kullanıcılar, paylaşımlar, işletmeler, şikâyetler, arşiv ve işlem kayıtları
- **SEO:** sayfaya özel etiketler, site haritası ve JSON-LD yapısal veri

### Teknolojiler

- **Ön yüz:** Next.js 16 (App Router), React 19, TypeScript
- **Arka uç:** Next.js API uçları, SQLite (better-sqlite3), sharp
- **Altyapı:** Ubuntu 24.04, nginx, systemd, otomatik yenilenen HTTPS, günlük yedek

### Teknik notlar

- Şifreler scrypt ile özetlenir; kurtarma kodları yalnızca özet olarak saklanır.
- Veri değiştiren isteklerde kaynak kontrolü, hassas uçlarda istek sınırı vardır.
- Yüklenen fotoğraflar küçültülür, WebP'ye çevrilir ve konum bilgisi silinir.
- Yayına alma betiklerle yapılır; geri dönüş için son üç sürüm saklanır.

> Bu repo projenin tanıtımıdır. Uygulama canlıda çalıştığı için kaynak kodu kapalıdır; görüşmede kod üzerinden anlatabilirim.

---

**Yusuf Emre Çelik** · [GitHub](https://github.com/Ysfemre) · [LinkedIn](https://www.linkedin.com/in/yusufemrecelikk/)

Photo credits / Fotoğraf kaynakları: [hatayapp.com/fotograf-kaynaklari](https://www.hatayapp.com/fotograf-kaynaklari)

© 2026 Yusuf Emre Çelik. All rights reserved.
