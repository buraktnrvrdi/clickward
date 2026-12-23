# Clickward

![Clickward](images/kapak.jpg)

**Reklam bütçesini kötü niyetli tıklamalardan koruyan takip sistemi ve yönetim paneli.**
[English](#english)

Bir oto kurtarma işletmesi için geliştirdim. Müşterilerinin çoğu Google reklamlarından geliyor ve her tıklama para yazıyor. Müşteri olmayan birinin reklama defalarca tıklaması bütçeyi eritiyor. Aceleyle engellemek de gerçek bir müşteriyi kaybettirebilir.

Clickward ziyaretleri izler, şüpheli olanları nedenleriyle gösterir, engelleme kararını işletme sahibine bırakır.

> Kaynak kodu kapalıdır. Bu sayfa yalnızca tanıtım içindir. Görüntülerdeki işletme, IP adresleri ve sayılar örnek veridir.

## Panel

![Genel bakış](images/ozet.jpg)

![Anahtar kelime raporu](images/kelimeler.jpg)

<img src="images/telefon.jpg" alt="Telefonda genel bakış" width="300">

![Giriş ekranı](images/giris.jpg)

## Neler yapıyor?

- **Şüpheli tıklama tespiti:** Birkaç işareti birlikte değerlendirir ve her ziyaretin neden şüpheli bulunduğunu düz Türkçeyle yazar.
- **Müşteriyi koruyan öneriler:** Arama ya da WhatsApp düğmesine basılmış bir IP için "müşteri olabilir" uyarısı verir. Kimse kendiliğinden kara listeye alınmaz.
- **Google Ads eşitlemesi:** Kara listedeki IP'leri reklam hesabının hariç tutma listesine aktaran bir betik içerir.
- **Canlı ziyaretçiler:** O an sitede kimin, hangi sayfada olduğunu gösterir.
- **Anahtar kelime raporu:** Hangi kelimenin müşteri getirdiğini, hangisinin yalnızca para harcadığını ayırır.
- **VPN kontrolü:** VPN ve veri merkezi ağlarından gelen ziyaretleri tanır, istenirse siteye girişlerini engeller.
- **Telegram bildirimleri:** Şüpheli hareketi ve günlük özeti telefona gönderebilir.
- **Kişisel veri:** Ziyaret kayıtları belirli bir süre sonra otomatik silinir.

## Nasıl çalışıyor?

```mermaid
flowchart LR
    A[İşletmenin sitesi] -->|küçük takip betiği| B[Next.js API]
    B --> C[Değerlendirme]
    C --> D[(Supabase)]
    D --> E[Yönetim paneli]
    E -->|onaylanan IP'ler| F[Google Ads betiği]
    C --> G[Telegram]
```

Takip betiğinin hiçbir bağımlılığı yok. Veritabanına yalnızca sunucu erişir, panel oturum açmadan görüntülenemez.

## Teknolojiler

Next.js · TypeScript · Tailwind CSS · Supabase (PostgreSQL) · Vercel · Google Ads Scripts · Telegram Bot API · Vitest

---

## English

**Click-fraud tracking and a dashboard that protects a small business's ad budget.**

I built it for a roadside towing company. Most of its customers come from Google Ads, and every click costs money. Someone who is not a customer can drain the budget by clicking again and again, while blocking too eagerly can cost a real customer.

Clickward records visits, shows which ones look suspicious and why, and leaves the decision to block with the owner.

> The source code is private. This page is a showcase only. The business, IP addresses and figures in the screenshots are sample data.

- **Suspicious click detection:** weighs several signals together and explains each flag in plain language.
- **Suggestions that protect customers:** warns when an IP has also tapped the call or WhatsApp button. Nobody is added to the blocklist automatically.
- **Google Ads sync:** includes a script that copies blocked IPs to the ad account's exclusion list.
- **Live visitors:** shows who is on the site right now and on which page.
- **Keyword report:** separates keywords that bring customers from those that only spend money.
- **VPN check:** recognises visits from VPN and data-centre networks and can block them from the site.
- **Telegram alerts:** can send suspicious activity and a daily summary to your phone.
- **Personal data:** visit records are deleted automatically after a set period.

---

© 2026 Burak Tanrıverdi. Tüm hakları saklıdır. / All rights reserved.
[Portfolyo / Portfolio](https://buraktnrvrdi.github.io/)
