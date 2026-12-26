# Kemal Batın Kayabaşı · Kişisel Portfolyo

Projelerimi, öğrenme sürecimi ve Simurg Roket Takımı ile biriktirdiğim anıları paylaştığım kişisel web sitem.

**[Siteyi ziyaret et →](https://batin376.github.io/portfolyo/)**

HTML, CSS ve JavaScript ile geliştirildi. GitHub Pages üzerinde yayımlanır; derleme veya paket kurulumu gerektirmez.

## Site hakkında

- **Giriş:** Kısa bir tanıtım, profil fotoğrafı ve uzay temalı hareketli bir arka plan.
- **Hakkımda:** Bilgisayar mühendisliği eğitimim, ilgi alanlarım ve bu siteyi oluşturma amacım.
- **Kullandığım Teknolojiler:** Yazılım dilleri, araçlar ve üzerinde çalıştığım alanlar.
- **Simurg Roket Takımı:** TEKNOFEST sürecinde aviyonik ve yazılım alanındaki deneyimlerim ve fotoğraf galerisi.
- **Satrançta Hata Tahmini** bölümünde 10.000 Lichess maçındaki ciddi hata oranlarını önceki hamle, kalan süre ve Elo puanına göre karşılaştırabilirsin.
- **Kafe Oyunları** bölümünde masadaki QR kodla katılabildiğimiz beş oyunluk prototipin giriş ve lobi ekranlarını inceleyebilirsin.
- **Kapanış ve iletişim:** Gelecek projelere kısa bir not, iletişim seçenekleri ve sade bir footer.

## Özellikler

- Masaüstü ve mobil ekranlara uyumlu tasarım.
- İleri ve geri yönde, eşit hızda oynayan karadelik videosu.
- Klavye ve dokunma desteğiyle fotoğraf galerisi ve büyütülmüş görünüm.
- Animasyonları duraklatma kontrolü ve sistemin hareket azaltma tercihine destek.
- Görünümden çıkan veya arka planda kalan videoyu duraklatma.

## Kullanılan teknolojiler

| Teknoloji | Kullanım |
| --- | --- |
| HTML5 | Sayfa yapısı ve içerik |
| CSS3 | Duyarlı düzen, görsel tema ve geçişler |
| JavaScript | Gezinme, galeri ve video kontrolleri |
| GitHub Pages | Statik site yayını |

## Yerel geliştirme

Depoyu klonla ve proje klasörüne geç:

```sh
git clone https://github.com/batin376/portfolyo.git
cd portfolyo
```

Python yüklüyse yerel sunucuyu başlat:

```sh
python -m http.server 5500
```

Ardından [localhost:5500](http://localhost:5500/) adresini aç. Alternatif olarak VS Code'daki Live Server eklentisini kullanabilirsin.

## Dosya yapısı

```text
portfolyo/
├── index.html       # Sayfa yapısı ve ana metinler
├── styles.css       # Tema ve ekran boyutlarına uyum
├── script.js        # Gezinme ve fotoğraf galerisi
├── content.js       # Hakkımda metni, satranç verileri ve galeri görselleri
├── black-hole.js    # Video oynatma ve hareket tercihleri
├── assets/          # Fotoğraflar, video ve diğer görseller
└── .nojekyll        # GitHub Pages için doğrudan statik yayın
```

## Yayın

Site, `main` dalının kök dizininden GitHub Pages ile yayımlanır. Bu dala gönderilen değişiklikler yayın süreci tamamlandığında siteye yansır.

**[Canlı site](https://batin376.github.io/portfolyo/) · [GitHub profilim](https://github.com/batin376)**

