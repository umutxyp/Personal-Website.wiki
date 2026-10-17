# Türkçe Rehber

![Personal Website: Umut Bayraktar'ın Next.js 16 portfolyo sitesi](images/banner.png)

Bu depo, [Codeshare](https://codeshare.me) kurucusu **Umut Bayraktar**'ın kişisel portfolyo sitesinin ([umutbayraktar.vercel.app](https://umutbayraktar.vercel.app)) kaynak kodudur. Site **Next.js 16**, **Once UI**, **TypeScript** ve **MDX** ile yazılmıştır ve MIT lisansıyla açık kaynaktır. Depoyu fork edip kendi adınızı, bağlantılarınızı ve projelerinizi ekleyerek kendi portfolyonuz olarak yayınlayabilirsiniz.

> **Not:** Depo, Umut'un kendi içeriğiyle (biyografisi, projeleri, bağlantıları) gelir. Bu rehber, her parçanın hangi dosyada olduğunu gösterir; böylece hepsini kendi bilgilerinizle değiştirebilirsiniz. Her bölümün sonunda, daha ayrıntılı anlatım için İngilizce sayfalara bağlantı bulunur.

---

## Neler sunuyor?

- **Kişisel bilgiler tek dosyada:** adınız, unvanınız, biyografiniz, sosyal bağlantılarınız, deneyimleriniz, galeriniz ve GitHub kullanıcı adınız tek bir dosyada, `src/resources/site-data.tsx` içinde toplanır.
- **Dosya olarak projeler:** her proje tek bir `.mdx` dosyası. Üst kısmı (front matter) `/work` sayfasındaki kartı, altındaki metin ise vaka çalışması (case study) sayfasını oluşturur.
- **Canlı proje kapakları:** proje kartları, projenin kendi sitesinin güncel ekran görüntüsünü gösterebilir. Chromium bu görüntüyü build sırasında alır ve haftada bir yeniler.
- **Canlı sayılar:** metne `%proje.anahtar%` biçiminde bir token yazarsınız; sayı build sırasında bir istatistik sayfasından okunur ve haftada bir yenilenir.
- **GitHub sayfası:** `/github`, herkese açık depolarınızı listeler; profilinizde sabitlediğiniz (pinned) depolar en üstte görünür.
- **Özenli görünüm:** açık / koyu tema, telefonlarda ekranın altına inen yüzen bir menü ve hafif arka plan efektleri.
- **SEO ve paylaşım:** sayfa meta verileri, Schema.org, otomatik üretilen Open Graph görselleri, `sitemap.xml` ve `robots.txt`.
- **İsteğe bağlı şifreli sayfalar:** tek satırlık bir ayar ve bir ortam değişkeniyle istediğiniz sayfayı basit bir şifreyle koruyabilirsiniz.

---

## Gereksinimler

| Ne | Sürüm |
|---|---|
| **Node.js** | **22.17 veya üstü (22.x serisi) ya da 24 ve üstü.** `package-lock.json` içindeki `@sparticuz/chromium` 153.0.0 bunu gerektiriyor. |
| **npm** | Node.js ile birlikte gelen sürüm |
| **Git** | Kodu klonlamak için (isterseniz GitHub'dan ZIP de indirebilirsiniz) |
| **İnternet** | Kurulum ve build sırasında gerekir: paketler ve fontlar indirilir, canlı sayılar ve GitHub verisi okunur, proje sitelerinin ekran görüntüleri alınır. |

Sürümünüzü kontrol etmek için:

```bash
node -v
```

Node.js'i [nodejs.org](https://nodejs.org) adresinden (LTS sürümü) veya [nvm](https://github.com/nvm-sh/nvm) ile kurabilirsiniz: `nvm install --lts`. Ayrıntılar: [Installation](Installation).

---

## Kurulum

1. Depoyu klonlayın (kendi portfolyonuz için önce **Fork** edip kendi kopyanızı klonlamanız önerilir):
   ```bash
   git clone https://github.com/umutxyp/Personal-Website.git
   ```
2. Klasöre girin:
   ```bash
   cd Personal-Website
   ```
3. Paketleri kurun:
   ```bash
   npm install
   ```
4. Geliştirme sunucusunu başlatın:
   ```bash
   npm run dev
   ```
5. Tarayıcıda [http://localhost:3000](http://localhost:3000) adresini açın.

### Komutlar

| Komut | Ne yapar |
|---|---|
| `npm run dev` | Geliştirme sunucusunu başlatır (`next dev`) |
| `npm run build` | Üretim için build alır (`next build`) |
| `npm start` | Üretim build'ini sunar; varsayılan port 3000 (`next start`) |
| `npm run biome-write` | Tüm dosyaları Biome ile biçimlendirir |
| `npm run lint` | Çalışmaz: Next.js 16 `next lint` komutunu kaldırdı. Yerine `npx @biomejs/biome lint .` kullanın. |
| `npm run export` | Çalışmaz: güncel Next.js sürümlerinde `next export` komutu yok, site zaten bir sunucuya ihtiyaç duyar. |

---

## Yapılandırma

| Dosya | İçinde ne var |
|---|---|
| `src/resources/site-data.tsx` | Alan adınız (`meta.baseURL`), kişisel bilgiler (`person`), ana sayfa metni (`hero`), sosyal bağlantılar (`social`), Hakkımda içeriği (`about`), galeri (`gallery`), GitHub ayarları (`github`) |
| `src/resources/content.tsx` | Sayfa başlıkları, açıklamaları ve Hakkımda sayfasında hangi bölümlerin görüneceği |
| `src/resources/once-ui.config.ts` | Hangi sayfaların açık olduğu (`routes`), şifreli sayfalar (`protectedRoutes`), renkler (`style`), fontlar, arka plan efektleri (`effects`) |
| `src/app/work/projects/*.mdx` | Projeler |
| `.env.local` | Ortam değişkenleri |

### Ortam değişkenleri

| Değişken | Gerekli mi | Ne işe yarar |
|---|---|---|
| `PAGE_ACCESS_PASSWORD` | Yalnızca şifreli sayfa kullanıyorsanız | Şifreli sayfaların şifresi |
| `CHROMIUM_PATH` | Hayır | Ekran görüntüleri için bilgisayarınızda kurulu Chrome/Chromium'un yolu. Boşsa `@sparticuz/chromium` kullanılır. |

Bunları proje kökündeki `.env.local` dosyasına yazın, örneğin:

```env
PAGE_ACCESS_PASSWORD=guclu-bir-sifre
```

> **Uyarı:** Depoda `PAGE_ACCESS_PASSWORD` değerini içeren, commit edilmiş bir `.env` dosyası var ve `.gitignore` `.env` dosyalarını dışarıda bırakmıyor. Next.js `.env` dosyasını da okur; yani kendi değerinizi girmezseniz şifre, herkese açık depoda herkesin görebildiği değer olur. Kendi şifrenizi `.env.local` dosyasına (ya da barındırma hizmetinizin ayarlarına) yazın; bu değerler `.env` dosyasındakinin önüne geçer. Commit etmeden önce de `.gitignore` dosyasına `.env*.local` satırını ekleyin.

Tüm ayarlar ve varsayılan değerleri: [Configuration](Configuration).

---

## Siteyi kendinize uyarlama

1. **Alan adı:** `site-data.tsx` içinde `meta.baseURL` değerini kendi adresinizle değiştirin (sonunda `/` olmadan).
2. **Kimlik:** `person` bloğunda adınızı, unvanınızı, e-postanızı, saat diliminizi (`Etc/UTC` gibi bir IANA saat dilimi adı), dillerinizi ve biyografinizi yazın. `public/images/avatar.jpg` dosyasını kendi fotoğrafınızla değiştirin; bu dosya tarayıcı sekmesinin simgesi olarak da kullanılır.
3. **Ana sayfa:** `hero.headline` ve `hero.subline` metinlerini yazın. Örnek metindeki `%beatra.users%` gibi token'lar Umut'un ürün sayılarını getirir; bunları silin.
4. **Sosyal bağlantılar:** `social` listesini düzenleyin. `icon` değeri `src/resources/icons.ts` içindeki anahtarlardan biri olmalı (`github`, `linkedin`, `email`, `instagram` vb.).
5. **Hakkımda (About) sayfası:** `about` altında `introDescription`, `experiences`, `studies` ve `technical` alanlarını doldurun. Bir bölümü gizlemek için `content.tsx` içinde ilgili `display` değerini `false` yapın.
6. **Projeler:** örnek projeleri silip kendi projelerinizi ekleyin (aşağıya bakın).
7. **Galeri:** `gallery` listesine kendi görsellerinizin yollarını yazın. Silinen projelerin `/screenshots/<slug>` satırlarını da kaldırın.
8. **GitHub:** `github.username` değerini kendi kullanıcı adınız yapın.
9. **Görünüm:** `once-ui.config.ts` içindeki `style` bloğunda `brand`, `accent` ve `neutral` renklerini değiştirin.
10. **Alt bilgi (footer):** `src/components/Footer.tsx` içindeki `umutxyp` adını ve bağlantısını değiştirin.

Adım adım ve örnek kodlarla: [Make It Yours](Customization).

---

## Proje ekleme

1. Kapak görselini `public/images/projects/` klasörüne koyun (kartlar 16:10 oranında gösterilir).
2. `src/app/work/projects/projem.mdx` dosyasını oluşturun. Dosya adı adres olur: `/work/projem`.
3. Üst kısmı doldurun:
   ```mdx
   ---
   title: "Projem"
   publishedAt: "2026-01-15"
   order: 1
   summary: "Projeyi bir iki cümleyle anlatan kısa metin."
   images:
     - "/images/projects/projem.jpg"
   link: "https://projem.com"
   ---

   ## Ne yapıyor?

   Vaka çalışmasını buraya Markdown veya MDX ile yazın.
   ```
4. `npm run dev` ile [http://localhost:3000/work](http://localhost:3000/work) adresine bakın.

- Projeler `order` değerine göre küçükten büyüğe sıralanır. `order` olmayan projeler en sona, en yeni `publishedAt` tarihi önde olacak şekilde dizilir.
- Front matter'ın altına metin yazmazsanız kartta "Read case study" bağlantısı çıkmaz.
- `link` (veya `screenshotUrl`) varsa ve `images` listesinde en az bir görsel bulunuyorsa kapak, o sitenin canlı ekran görüntüsüyle değiştirilir. Kendi kapağınızı korumak için `screenshot: false` ekleyin. Build sırasında ekran görüntüsü alınamazsa `images` içindeki ilk görsel kullanılır.

Tüm alanlar: [Adding Projects](Adding-Projects).

---

## Şifreli sayfalar

1. `once-ui.config.ts` içinde `protectedRoutes` nesnesine sayfanın tam yolunu ekleyin: `"/about": true`.
2. `PAGE_ACCESS_PASSWORD` değişkenini ayarlayın.

Eşleşme birebirdir: `/work` yolunu korumak `/work/projem` sayfasını korumaz. Doğru şifre girildiğinde bir saat geçerli bir çerez oluşturulur. Bu yalnızca basit bir kapıdır; gizli bilgiler için kullanmayın. Ayrıntılar: [Pages and Features](Pages-and-Features#password-protected-pages).

---

## Yayınlama

**Vercel (önerilen):**

1. Kodu GitHub'a gönderin (fork ettiyseniz zaten orada).
2. [vercel.com](https://vercel.com) üzerinde **Add New → Project** ile depoyu içe aktarın.
3. Proje ayarlarında Node.js sürümü olarak **22.x** veya **24.x** seçin.
4. Gerekiyorsa `PAGE_ACCESS_PASSWORD` değişkenini ekleyin, ardından **Deploy** düğmesine tıklayın.

**Kendi sunucunuz:**

```bash
npm ci
npm run build
npm start
```

Site 3000 portunda açılır. Ayrıntılar: [Deployment](Deployment).

---

## Sık karşılaşılan sorunlar

| Sorun | Çözüm |
|---|---|
| `npm run lint` hata veriyor | `npx @biomejs/biome lint .` kullanın. |
| Yeni eklediğim sayfa 404 veriyor | Sayfanın yolunu `once-ui.config.ts` içindeki `routes` nesnesine `true` olarak ekleyin. |
| Metinde `%proje.anahtar%` gibi bir yazı görünüyor | Bu token tanınmıyor; düz metinle değiştirin. |
| Terminalde `screenshot <slug> <- <url> failed:` yazıyor | Ekran görüntüsü alınamadı; geliştirme ve build sırasında yerine kapak görseli kullanılır. Windows ve macOS'ta bu normaldir; isterseniz `CHROMIUM_PATH` ayarlayın. |
| GitHub sayfası "GitHub rate limits prevented loading repositories" diyor | GitHub API'si yanıt vermedi; `github.username` değerini kontrol edip biraz bekleyin. Veri bir saat önbellekte tutulur. |
| Ana sayfanın paylaşım görseli yok | `public/images/og/home.jpg` dosyasını ekleyin. |

Daha fazlası ve SSS: [Troubleshooting](Troubleshooting).

---

## Diğer sayfalar (İngilizce)

[Home](Home) · [Installation](Installation) · [Configuration](Configuration) · [Make It Yours](Customization) · [Pages and Features](Pages-and-Features) · [Adding Projects](Adding-Projects) · [Deployment](Deployment) · [Troubleshooting](Troubleshooting) · [Contributing](Contributing)

---

**Personal Website**, [Codeshare](https://codeshare.me) kurucusu [Umut Bayraktar](https://github.com/umutxyp) tarafından tasarlanıp geliştirilmektedir. MIT lisansıyla yayımlanır.
