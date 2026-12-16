<h1 align="center">💧 Sondaj Firması Sitesi</h1>

<p align="center"><b>Bir sondaj ve pompa firması için, içeriğini firmanın kendisinin yönettiği tanıtım sitesi.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-çerçevesiz-F7DF1E?style=flat&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Cloudflare-Pages%20·%20D1%20·%20R2-F38020?style=flat&logo=cloudflare&logoColor=white" alt="Cloudflare">
  <img src="https://img.shields.io/badge/otomatik%20test-48-43A047?style=flat" alt="48 otomatik test">
</p>

> Bu depo proje vitrinidir. Site yayın hazırlığında; firma adı ve kaynak kod paylaşılmıyor.

## İhtiyaç

Firma hizmetlerini, ürünlerini ve sahadaki işlerini internette göstermek, ama her fiyat değişikliğinde yazılımcıya bağlı kalmamak istiyordu. Müşterilerinin çoğu telefondan ve WhatsApp'tan ulaşıyordu.

## Site

- Telefona uygun 6 sayfa: Ana sayfa, Hizmetler, Ürünler, Galeri, Hakkımızda, İletişim
- Ürün kartından tek dokunuşla, ürün adı yazılı hazır WhatsApp mesajı
- Bilgileri sunucuda saklamayan, doğrudan WhatsApp'ta açılan teklif formu

## Yönetim paneli

- Ürün, fiyat ve stok yönetimi; ürün başına 6 fotoğrafa kadar
- Galeriye fotoğraf ve kısa video ekleme
- Müşteri yorumlarını yayınlamadan önce onaylama
- Çerez ve kişisel bilgi tutmayan ziyaretçi istatistikleri

## Güvenlik ve kalite

- Panele e-postaya gelen tek kullanımlık kodla giriş (Cloudflare Access)
- Yorum formunda bot koruması (Cloudflare Turnstile)
- İçerik güvenlik politikası (CSP), başka siteden gelen isteklere ve sahte dosyalara karşı kontroller
- 48 otomatik test, ayrıca XSS ve dört ekran genişliğinde taşma denetimi

## Altyapı

| Parça | Kullanım |
|---|---|
| Cloudflare Pages ve Functions | Site ve sunucu kodu |
| D1 (SQLite) | Ürünler, yorumlar, istatistikler |
| R2 | Fotoğraf ve videolar |

---

Geliştiren: [Alaaddin Aksoy](https://github.com/alaaddin61)
