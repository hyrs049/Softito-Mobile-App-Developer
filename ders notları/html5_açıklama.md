
---

### 1. Belge ve Yapı Tanımlamaları

*   **`<!DOCTYPE html>`**
    *   **Ne işe yarar:** Belge türü bildirimidir. Tarayıcıya bu web sayfasının modern **HTML5** standartlarına uygun olarak işlenmesi gerektiğini bildirir.
    *   **Ekranda nasıl görünür:** Arka planda çalışır; ekranda herhangi bir görsel karşılığı veya metin çıktısı yoktur.
*   **`<html lang="en">`**
    *   **Ne işe yarar:** Web sayfasının tüm içeriğini kapsayan ana (root) etiketidir. `lang="en"` niteliği, sayfa dilinin İngilizce olduğunu arama motorlarına ve ekran okuyuculara bildirir.
    *   **Ekranda nasıl görünür:** Doğrudan ekranda görünmez, sayfadaki tüm görsel ögeleri kendi içinde barındırır.

---

### 2. Başlık ve Meta Bilgiler (`<head>`)

*   **`<head>` ... `</head>`**
    *   **Ne işe yarar:** Sayfa hakkında teknik bilgilerin (meta veriler, karakter seti, başlık, harici dosya bağlantıları) yer aldığı bölümdür.
    *   **Ekranda nasıl görünür:** İçindeki ögeler (sekme başlığı hariç) sayfa gövdesinde/ekranında **görünmez**.
*   **`<meta charset="UTF-8">`**
    *   **Ne işe yarar:** Sayfanın karakter kodlamasını **UTF-8** (Türkçe karakterler dahil evrensel karakter seti) olarak belirler.
    *   **Ekranda nasıl görünür:** Görsel bir nesne değildir; ancak metinlerin ve özel harflerin ekranda bozuk görünmesini engeller.
*   **`<!--- bu bölüm mobil geliştiriciler için çok ama çok önemli satırlardan oluşur--->`**
    *   **Ne işe yarar:** HTML yorum/açıklama satırıdır. Kod yazan geliştiricinin kendine veya ekibine not bırakmasını sağlar.
    *   **Ekranda nasıl görünür:** Tarayıcı tarafından çalıştırılmaz ve ekranda **hiç görünmez**.
*   **`<meta name="viewport" content="width=device-width, initial-scale=1.0">`**
    *   **Ne işe yarar:** Mobil cihaz uyumluluğu (**Responsive Tasarım**) için en kritik satırdır. Sayfa genişliğini cihazın kendi ekran genişliğine (`width=device-width`) eşitler ve başlangıç yakınlaştırma oranını `1.0` yapar.
    *   **Ekranda nasıl görünür:** Metin olarak görünmez ancak sayfanın mobil ekranlarda küçücük kalmasını engelleyerek ekrana tam oturmasını ve okunabilir kalmasını sağlar.
*   **`<title>Document</title>`**
    *   **Ne işe yarar:** Sayfanın başlığını belirler.
    *   **Ekranda nasıl görünür:** Sayfanın gövde alanında görünmez; doğrudan **tarayıcının en üst sekme (tab) çubuğunda** "Document" yazısı olarak görünür.

---

### 3. Gövde ve İçerik Yapısı (`<body>`)

*   **`<body>` ... `</body>`**
    *   **Ne işe yarar:** Kullanıcıya sunulacak tüm görsel içeriklerin (metinler, resimler, menüler) toplandığı ana gövdedir.
    *   **Ekranda nasıl görünür:** Tarayıcı penceresindeki **tüm beyaz/görünür alanı** temsil eder.
*   **`<!--kötü spagetti div açıp kapatma örneği---->`**
    *   **Ne işe yarar:** Yorum satırıdır, geliştiriciye kodun yapısı hakkında bilgi verir.
    *   **Ekranda nasıl görünür:** Ekranda görünmez.
*   **`<div class="header">`**
    *   **Ne işe yarar:** `<div>` (division), içeriği gruplamak için kullanılan anlamsız/jenerik bir blok kutusudur. `class="header"` ile CSS veya JavaScript ile erişebilmek için özel bir sınıf adı verilmiştir.
    *   **Ekranda nasıl görünür:** Varsayılan olarak şeffaftır. Ekranın solundan sağına kadar uzanan boş bir blok alanı kaplar.
*   **`<div class="menu">....</div>`**
    *   **Ne işe yarar:** Üst bilgi (header) içinde menü alanını tutmak için açılmış alt div kutusudur.
    *   **Ekranda nasıl görünür:** İçindeki `....` metni ekranda düz metin olarak görünür.
*   **`<div class="content">`**
    *   **Ne işe yarar:** Sayfanın ana içerik alanını gruplayan kapsayıcı kutudur.
    *   **Ekranda nasıl görünür:** CSS ile renk veya boyut verilmediği sürece görsel bir sınır göstermez; içindeki ögeleri dikey hizada tutar.
*   **`<div class="haber-kutusu">...</div>`**
    *   **Ne işe yarar:** İçerik alanındaki spesifik bir haber bileşenini kapsamak için açılmış kutudur.
    *   **Ekranda nasıl görünür:** İçindeki `...` metni ekranda sıradan bir metin satırı olarak görünür.
*   **`<div class="footer">...</div>`**
    *   **Ne işe yarar:** Sayfanın alt bilgi (footer) alanını gruplayan div kutusudur.
    *   **Ekranda nasıl görünür:** İçindeki `...` metni sayfanın alt kısmında blok metin olarak görünür.
*   **`</html>`**
    *   **Ne işe yarar:** HTML belgesinin bittiğini gösteren kapanış etiketidir.

---

### 🚨 Neden "Spagetti Div / Div Çorbası" Olarak Adlandırılıyor?

Koddaki yorum satırında da belirtildiği gibi, her alanı sadece `<div>` etiketleriyle oluşturup `class="header"`, `class="footer"` şeklinde isimlendirmek **HTML4 döneminden kalma eski bir alışkanlıktır**. Arama motorları (SEO) ve ekran okuyucular hangi div'in gerçekten bir menü, hangisinin haber veya alt bilgi olduğunu anlayamaz.

**HTML5 ile bu kod semantik (anlamsal) etiketlerle şöyle yazılmalıdır:**
*   `<div class="header">` yerine ➔ **`<header>`**
*   `<div class="menu">` yerine ➔ **`<nav>`**
*   `<div class="content">` yerine ➔ **`<main>`**
*   `<div class="haber-kutusu">` yerine ➔ **`<article>`** veya **`<section>`**
*   `<div class="footer">` yerine ➔ **`<footer>`**

---

---
Harika bir kod! Önceki örnekteki "div çorbası" yapısının aksine, bu kod tamamen **HTML5 Semantik (Anlamsal) Standartlarına** uygun, arama motorları (SEO) ve erişilebilirlik (ekran okuyucular) için mükemmel yazılmış modern bir yapı.

Önceki açıklamamızda yer alan (`<!DOCTYPE html>`, `<html>`, `<head>`, `<meta>`, `<title>`, `<body>`) etiketlerini atlayıp, bu koddaki **yeni geçen tüm etiketleri, nitelikleri (attribute) ve ne işe yaradıklarını** aynı detayla inceleyelim:

---

### 1. Semantik Sayfa Düzeni Etiketleri

*   **`<header>` ... `</header>`**
    *   **Ne işe yarar:** Sayfanın veya bir makalenin/bölümün üst bilgi (başlık, logo, ana menü) alanını tanımlayan semantik etikettir.
    *   **Ekranda nasıl görünür:** Kendi başına görsel bir sınır çizmez; bloğun baş tarafında yer alır ve içindeki ögeleri dikey/yatay olarak kapsar.
*   **`<main>` ... `</main>`**
    *   **Ne işe yarar:** Sayfanın **birincil ve benzersiz ana içeriğini** kapsar. Bir HTML belgesinde sadece bir tane `<main>` etiketi olmalıdır.
    *   **Ekranda nasıl görünür:** Sayfanın orta/ana gövde alanını temsil eder, içindeki tüm blokları tek bir ana çatı altında tutar.
*   **`<article id="haberler">`**
    *   **Ne işe yarar:** Kendi başına bağımsız, taşınabilir ve anlamlı olan içerik bloklarını (haber, blog yazısı, ürün kartı) belirtir. `id="haberler"` niteliği ise bu bloğa özel bir kimlik verir.
    *   **Ekranda nasıl görünür:** Blok düzeyinde bir kutu oluşturur. İçindeki başlık, metin ve görselleri bir haber kartı gibi gruplar.
*   **`<section id="...">`**
    *   **Ne işe yarar:** Sayfa veya makale içindeki tematik bölümleri (örneğin "Mühendislik Yorumları" veya "Kurslar" bölümü) ayırmak için kullanılır. Genellikle kendi başlığı (`<h1>`-`<h6>`) olur.
    *   **Ekranda nasıl görünür:** Sayfada mantıksal bir alt bölüm açar. Arka plan veya kenarlık verilmedikçe şeffaf bir kapsayıcıdır.
*   **`<aside>` ... `</aside>`**
    *   **Ne işe yarar:** Ana içerikle doğrudan ilgili olan ancak yan bilgi, reklam veya ilgili bağlantılar içeren **yan menü / kenar çubuğu (sidebar)** alanını belirtir.
    *   **Ekranda nasıl görünür:** Varsayılan HTML'de alt alta görünür; ancak CSS ile genellikle sayfanın sağ veya sol tarafına hizalanan kenar çubuğu olarak konumlandırılır.
*   **`<footer>` ... `</footer>`**
    *   **Ne işe yarar:** Sayfanın veya ilgili bölümün alt bilgi (telif hakkı, iletişim, adres, hızlı linkler) alanını tanımlar.
    *   **Ekranda nasıl görünür:** Sayfanın en alt kısmında yer alan kapsayıcı bir blok olarak durur.

---

### 2. Başlık, Metin ve Vurgu Etiketleri

*   **`<h1>`, `<h2>`, `<h3>` (Başlık Etiketleri)**
    *   **Ne işe yarar:** Hiyerarşik başlık sıralamasıdır. `<h1>` en önemli ana başlığı (sayfada 1 tane olmalıdır), `<h2>` alt başlıkları, `<h3>` ise 2. seviye alt başlıkları temsil eder.
    *   **Ekranda nasıl görünür:** Tarayıcı tarafından varsayılan olarak **koyu (bold)** ve puntoları büyüklük sırasına göre (`h1` > `h2` > `h3`) iri metinler olarak gösterilir. Her biri yeni bir satırdan başlar.
*   **`<p>` (Paragraf Etiketi)**
    *   **Ne işe yarar:** Düzenli metin ve paragraf blokları oluşturur.
    *   **Ekranda nasıl görünür:** Metni normal puntoyla yazar ve alt/üst kısmına otomatik olarak bir miktar paragraf boşluğu (margin) bırakır.
*   **`<strong>`**
    *   **Ne işe yarar:** İçindeki metnin anlamsal olarak **önemli ve vurgulu** olduğunu belirtir.
    *   **Ekranda nasıl görünür:** Metni **koyu (bold)** olarak gösterir.
*   **`<time datetime="2026-09-17">`**
    *   **Ne işe yarar:** Tarih veya zaman bilgisini makine tarafından okunabilir hale getirir. `datetime` niteliği arama motorlarının ve takvimlerin tarihi doğru anlamasını sağlar.
    *   **Ekranda nasıl görünür:** Etiket içindeki "17 Eylül 2026" metni normal bir yazı gibi görünür; `datetime` kısmı ekranda gizlidir.
*   **`<blackquote>` (Doğrusu: `<blockquote>`)**
    *   **Ne işe yarar:** Başka bir kaynaktan veya kişiden yapılan uzun alıntıları belirtir.
    *   **Ekranda nasıl görünür:** Tarayıcı bu paragrafı sağdan ve soldan **içeriye doğru girintileyerek (indent)** alıntı olduğunu görsel olarak belli eder.

---

### 3. Menü, Bağlantı (Link) ve Erişilebilirlik

*   **`<nav aria-label="Ana Menü">`**
    *   **Ne işe yarar:** Sayfanın ana gezinme bağlantılarını tutar. `aria-label="Ana Menü"` niteliği, görme engelli kullanıcıların ekran okuyucularına bu menünün amacını sesli olarak bildirir.
    *   **Ekranda nasıl görünür:** Görsel olarak sıradan bir kutudur, CSS ile üst menü çubuğuna dönüştürülür.
*   **`<ul>` ve `<li>` (Sırasız Liste)**
    *   **Ne işe yarar:** `<ul>` (unordered list) maddeli liste başlatır; `<li>` (list item) ise listenin her bir elemanını temsil eder.
    *   **Ekranda nasıl görünür:** Her bir `<li>` öğesi bir alt satıra geçer ve sol başında varsayılan olarak **siyah içi dolu bir nokta (bullet)** görünür.
*   **`<a href="#haberler">` (Sayfa İçi Link)**
    *   **Ne işe yarar:** Sayfa içi çapa (anchor) linkidir. Tıklandığında kullanıcıyı sayfadan çıkarmadan `id="haberler"` olan elemana kaydırır.
    *   **Ekranda nasıl görünür:** Mavi renkli ve altı çizili metin olarak görünür.
*   **`<a href="..." target="_blank">` (Dış Link)**
    *   **Ne işe yarar:** Harici bir web sitesine bağlantı verir. `target="_blank"` niteliği linkin **yeni bir tarayıcı sekmesinde** açılmasını sağlar.
    *   **Ekranda nasıl görünür:** Mavi renkli, altı çizili tıklanabilir metin olarak görünür.
*   **`<a href="mailto:info@kodvance.com">`**
    *   **Ne işe yarar:** E-posta bağlantısıdır. Tıklandığında kullanıcının varsayılan e-posta uygulamasını (Outlook, Apple Mail vb.) açar.
    *   **Ekranda nasıl görünür:** Tıklanabilir e-posta adresi metni olarak görünür.
*   **`<address>`**
    *   **Ne işe yarar:** İletişim, adres, e-posta veya yazar bilgilerini belirtir.
    *   **Ekranda nasıl görünür:** İçindeki metinler varsayılan olarak **eğik (italik)** yazılır.
*   **`<br>`**
    *   **Ne işe yarar:** Satır sonu etiketi. Kapatma etiketi yoktur (`<br>`). Metni bir alt satıra indirir.
    *   **Ekranda nasıl görünür:** Görsel öge değildir; sadece bir alt satıra geçiş (enter) sağlar.

---

### 4. Medya ve Görsel Etiketleri

*   **`<figure>` ... `</figure>`**
    *   **Ne işe yarar:** Fotoğraf, diyagram veya kod örneği gibi görsel medyayı ve onun açıklamasını tek bir bağımsız birim olarak gruplar.
    *   **Ekranda nasıl görünür:** İçindeki resmi ve açıklamayı hafif sağa/sola girintili blok olarak tutar.
*   **`<img src="..." alt="..." width="100%" loading="lazy">`**
    *   **Ne işe yarar:** Sayfaya görsel/resim ekler.
        *   `src`: Resim dosyasının yolunu belirtir.
        *   `alt`: Resim yüklenemezse veya ekran okuyucu okurken kullanılan alternatif metindir.
        *   `width="100%"`: Resmin genişliğini kapsayıcısının genişliğine tam oturtur.
        *   `loading="lazy"`: **HTML5 performans özelliğidir.** Resim ekrana yaklaşana kadar yüklemeyi geciktirerek sayfa açılışını hızlandırır.
    *   **Ekranda nasıl görünür:** Belirtilen resim ekranda kapsayıcısını %100 dolduracak şekilde görünür.
*   **`<figcaption>`**
    *   **Ne işe yarar:** `<figure>` içindeki görselin başlığını veya alt yazısını tanımlar.
    *   **Ekranda nasıl görünür:** Resmin hemen altında (veya üstünde) daha küçük puntoyla açıklama metni olarak görünür.

---

### 5. Tablo (Table) Mimarisi Etiketleri

*   **`<table border="1" width="100%">`**
    *   **Ne işe yarar:** Izgara yapısında veri tablosu oluşturur. `border="1"` kenarlık çizgilerini açar, `width="100%"` tabloyu ekran genişliğine yayar.
    *   **Ekranda nasıl görünür:** Sınırları çizgili, ekranı kaplayan bir veri tablosu çerçevesi oluşturur.
*   **`<thead>` ... `</thead>`**
    *   **Ne işe yarar:** Tablonun başlık sütunlarını tutan üst bölümüdür.
    *   **Ekranda nasıl görünür:** Tablonun en üst satır bloğunu oluşturur.
*   **`<tbody>` ... `</tbody>`**
    *   **Ne işe yarar:** Tablonun asıl veri satırlarının bulunduğu ana gövde alanıdır.
    *   **Ekranda nasıl görünür:** Tablonun orta kısmındaki veri satırlarını kapsar.
*   **`<tfoot>` ... `</tfoot>`**
    *   **Ne işe yarar:** Tablonun en alt dipnot, toplam veya özet satırlarını tutar.
    *   **Ekranda nasıl görünür:** Tablonun en alt satır bloğudur.
*   **`<tr>` ve `<td>`**
    *   **Ne işe yarar:** `<tr>` (table row) yeni bir tablo satırı açar; `<td>` (table data) ise o satır içindeki tek bir veri hücresidir.
    *   **Ekranda nasıl görünür:** `<tr>` satır oluşturur, `<td>` ise çizgiyle ayrılmış kutucuk/hücre olarak görünür.
*   **`<td colspan="4">`**
    *   **Ne işe yarar:** `colspan` (column span) hücre birleştirme niteliğidir. `colspan="4"` bu tek hücrenin yan yana **4 sütun genişliğinde** yer kaplamasını sağlar.
    *   **Ekranda nasıl görünür:** Tablonun altındaki hücre tek parça halinde 4 sütun boyunca uzanır.

---

---


### 1. CSS ile Canlı Doğrulama ve Bot Tuzağı Kuralları

*   **`input:user-invalid`**
    *   **Ne işe yarar:** HTML5'in kullanıcı dostu psödo (yalancı) sınıfıdır. Klasik `:invalid`'den farklı olarak, kullanıcı henüz kutuya dokunmadan/yazmaya başlamadan hata göstermez. Yalnızca kullanıcı alanla etkileşime geçip **hatalı veya eksik** bir veri bıraktığında tetiklenir.
    *   **Ekranda nasıl görünür:** Hatalı girdi yapıldığı an kutunun kenarlığı kırmızı (`#ef4444`), arka planı ise hafif açık kırmızı (`#fef2f2`) olur.
*   **`input:user-valid`**
    *   **Ne işe yarar:** Kullanıcı belirlediğiniz Regex ve zorunluluk kurallarına **tamamen uygun (geçerli)** bir veri girdiğinde tetiklenir.
    *   **Ekranda nasıl görünür:** Doğru girdi sağlandığı an kutunun kenarlığı yeşil (`#10b981`), arka planı ise ferahlatıcı açık yeşil (`#f0fdf4`) olur.
*   **`.err { display: none; ... }`**
    *   **Ne işe yarar:** Hata mesajı içeren `<span>` elemanlarını başlangıçta gizlemek için kullanılır.
    *   **Ekranda nasıl görünür:** Normal şartlarda ekranda **hiç görünmez**.
*   **`input:user-invalid + .err { display: block; }` (Kardeş Seçici)**
    *   **Ne işe yarar:** Bitişik kardeş seçicisidir (`+`). "Eğer bir input alanı kullanıcının hatalı girdisi nedeniyle geçersizse (`:user-invalid`), hemen ardından gelen `.err` sınıfına sahip elemanı görünür yap" anlamına gelir.
    *   **Ekranda nasıl görünür:** Kullanıcı kutuyu hatalı doldurduğu anda, kutunun tam altında kırmızılı hata uyarı metni belirir. Kullanıcı doğru yazınca otomatik kaybolur.
*   **`.hp-trap { display: none; }` (Honeypot / Bot Tuzağı)**
    *   **Ne işe yarar:** Otomatik spambot'ları yakalamak için kurulan bir güvenlik yöntemidir. Gerçek insanlar bu alanı CSS ile gizlendiği için görmez ve boş bırakır. Ancak formları otomatik tarayan botlar HTML kodundaki tüm alanları doldurma eğiliminde olduğundan bu alanı doldururlar. Sunucu tarafında `bot_check` doluysa istek doğrudan engellenir.
    *   **Ekranda nasıl görünür:** Ekranda **tamamen gizlidir**, hiçbir şekilde görünmez.

---

### 2. Form Mimarisi ve Güvenlik Nitelikleri (Attributes)

*   **`<form action="/kayıt" method="POST">`**
    *   **Ne işe yarar:** `action="/kayıt"`, form gönderildiğinde verilerin sunucudaki hangi adrese işleneceğini belirtir. `method="POST"` ise hassas verilerin (TC, telefon, şifre) URL üzerinde görünmeden, HTTP isteğinin gövdesinde (body) güvenli şekilde taşınmasını sağlar.
*   **`<input type="..." tabindex="-1" autocomplete="off">`**
    *   **`tabindex="-1"`:** Klavyedeki `Tab` tuşuyla gezen gerçek bir kullanıcının gizli bot tuzağı alanına yanlışlıkla odaklanmasını engeller.
    *   **`autocomplete="off"`:** Tarayıcının otomatik doldurma (autofill) özelliğinin bu gizli alana veri yazmasını engeller.
*   **`inputmode="numeric"`**
    *   **Ne işe yarar:** Mobil uygulama ve web geliştiricileri için çok kritik bir HTML5 özelliğidir.
    *   **Ekranda nasıl görünür:** Mobil cihazda (iOS/Android) kullanıcı bu kutuya dokunduğu anda ekranda standart klavye yerine **sadece rakamlardan oluşan Numpad (Sayısal Klavye)** açılır.
*   **`maxlength="11"` ve `minlength="8"`**
    *   **Ne işe yarar:** `maxlength="11"`, kutuya 11 karakterden fazla yazılmasını engeller. `minlength="8"`, en az 8 karakter girilmesini şart koşar.
    *   **Ekranda nasıl görünür:** 11 karakter yazıldıktan sonra klavyeden basılan yeni tuşları kutu kabul etmez, yazılmasına izin vermez.
*   **`placeholder="05304729260"`**
    *   **Ne işe yarar:** Kullanıcıya nasıl bir veri yazması gerektiğiyle ilgili örnek rehber metin gösterir.
    *   **Ekranda nasıl görünür:** Kutunun içinde silik gri renkli yazı olarak durur; kullanıcı tıklayıp harf/rakam yazmaya başladığı an kaybolur.
*   **`title="..."`**
    *   **Ne işe yarar:** Form kurala uymadığında gösterilecek ipucudur.
    *   **Ekranda nasıl görünür:** Kullanıcı fareyle kutunun üzerinde beklediğinde tooltip olarak veya formu hatalıyken göndermeye çalıştığında tarayıcının uyarı baloncuğunda görünür.
*   **`type="tel"` ve `type="password"`**
    *   **`type="tel"`:** Telefon numarası girdisi olduğunu belirtir, mobil cihazlarda arama tuşlarını öne çıkarır.
    *   **`type="password"`:** Şifre kutusudur. Yazılan karakterleri ekranda maskeler (nokta `●●●●` veya yıldız `****` şeklinde görünür).

---

### 3. Düzenli İfadeler (Regex / Pattern) Derinlemesine Analizi

Koddaki `pattern="..."` niteliği, formun sunucuya gitmeden önce tarayıcı içinde katı kurallarla doğrulanmasını sağlar:

1.  **TC Kimlik Doğrulama Regex `pattern="^{1}{9}{1}$"`:**
    *   `^` : Metnin başlangıcını temsil eder.
    *   `{1}` : İlk hane mutlaka **1-9** arasında bir rakam olmalıdır (TC Kimlik No 0 ile başlayamaz).
    *   `{9}` : Takip eden 9 hane **0-9** arasındaki herhangi bir rakam olabilir.
    *   `{1}` : 11. ve son hane **mutlaka çift sayı** (0, 2, 4, 6 veya 8) olmalıdır.
    *   `$` : Metnin sonunu temsil eder.
    *   **Sonuç:** 11 haneli olmayan, 0 ile başlayan veya tek sayıyla biten girdilerde alanı anında kırmızılı hataya düşürür.

2.  **Telefon Numarası Regex `pattern="^(+90|0)?5{2}{3}{2}{2}$"`:**
    *   `^(+90|0)?` : Numara opsiyonel olarak `+90` veya `0` ile başlayabilir.
    *   `5` : Operatör kodu mutlaka **5** ile başlamalıdır.
    *   `{2}{3}{2}{2}` : Devamında 10 haneli standart Türkiye cep telefonu formatını şart koşar.

3.  **Güçlü Şifre Regex `pattern="^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%?&])[A-Za-z\d@$!%?&]{8,}$"`:**
    *   `(?=.*[a-z])` : Şifre içinde **en az bir küçük harf** olmak zorundadır (Lookahead kontrolü).
    *   `(?=.*[A-Z])` : **En az bir büyük harf** olmak zorundadır.
    *   `(?=.*\d)` : **En az bir rakam** olmak zorundadır.
    *   `(?=.*[@$!%?&])` : **En az bir özel karakter** (`@`, `$`, `!`, `%`, `?`, `&`) olmak zorundadır.
    *   `[A-Za-z\d@$!%?&]{8,}` : Tüm bu karakterlerin toplam uzunluğu **en az 8 karakter** olmalıdır.

---




---

### 1. Form Kapsayıcısı ve Başlık

*   **`<h3>Mobil Sanal Klavye Girişleri</h3>`**
    *   **Ne işe yarar:** Formun ne hakkında olduğunu belirten 3. derece alt başlıktır.
    *   **Ekranda nasıl görünür:** Sayfadaki normal metinlerden daha büyük, belirgin ve koyu (bold) yazılır.
*   **`<form id="mobileForm" autocomplete="on">`**
    *   **Ne işe yarar:** Form elemanlarını bir arada tutan ana kapsayıcıdır. `id="mobileForm"` JavaScript ve CSS ile forma erişmeyi sağlar. `autocomplete="on"` niteliği, tarayıcının form genelinde otomatik doldurma önerilerini açık tutmasını sağlar.
    *   **Ekranda nasıl görünür:** Görsel bir sınırı veya çizgisi yoktur; içindeki tüm alanları paket halinde tutar.

---

### 2. Ad Soyad Alanı (Otomatik Büyük Harf)

*   **`<div class="form-group">`**
    *   **Ne işe yarar:** Etiket (label), girdi kutusu (input) ve alt ipucunu (hint) tek bir grup altında birleştiren düzen kutusudur.
    *   **Ekranda nasıl görünür:** CSS'teki `margin-bottom: 16px;` kuralı sayesinde bir sonraki form alanıyla arasına 16 piksellik dikey boşluk koyar.
*   **`<label for="txtName">Ad Soyad (Otomatik Büyük Harf)</label>`**
    *   **Ne işe yarar:** Form elemanının başlığıdır. `for="txtName"` niteliği ile `id="txtName"` olan kutuya bağlanır. Kullanıcı metne tıkladığında imleç otomatik olarak kutunun içine odaklanır.
    *   **Ekranda nasıl görünür:** Kutunun üstünde, koyu renkli ve 13px boyutunda bir metin olarak durur.
*   **`<input type="text" id="txtName" name="full_name" placeholder="Selehaddin ÇİFTÇİ" autocomplete="name" autocapitalize="words" enterkeyhint="next">`**
    *   **Ne işe yarar:** 
        *   `type="text"`: Standart metin kutusu açar.
        *   `name="full_name"`: Form gönderildiğinde verinin sunucuya `full_name` anahtarıyla gitmesini sağlar.
        *   `placeholder="Selehaddin ÇİFTÇİ"`: Kutu boşken örnek isim gösterir.
        *   `autocomplete="name"`: Tarayıcıda saklanan isim önerisini çıkarır.
        *   `autocapitalize="words"`: Mobilde yazarken her kelimenin ilk harfini otomatik büyük yapar.
        *   `enterkeyhint="next"`: Mobil klavyedeki Enter tuşunu "İleri / Sonraki" simgesine dönüştürür.
    *   **Ekranda nasıl görünür:** İçinde silik gri isim yazan, yuvarlatılmış köşeli gri çerçeveli bir metin kutusu olarak görünür.
*   **`<div class="hint">autocapitalize="words" her kelimenin ilk harfini büyük yapar</div>`**
    *   **Ne işe yarar:** Kullanıcıya bu alanın özelliğini açıklayan yardımcı metindir.
    *   **Ekranda nasıl görünür:** Kutunun hemen altında 11px boyutunda, silik gri renkte küçük yazı olarak görünür.

---

### 3. E-Posta Alanı (Düzeltme Kapalı)

*   **`<label for="txtEmail">Eposta (düzeltme kapalı)</label>`**
    *   **Ne işe yarar:** `for="txtEmail"` niteliğiyle e-posta kutusuna bağlanan etikettir.
    *   **Ekranda nasıl görünür:** Kutunun üstünde küçük koyu metin olarak görünür.
*   **`<input type="email" id="txtEmail" name="email" placeholder="selehaddin@kodvance.com" autocomplete="email" autocapitalize="none" enterkeyhint="next">`**
    *   **Ne işe yarar:**
        *   `type="email"`: E-posta formatını zorunlu kılar, mobilde klavyeye `@` ve `.com` tuşlarını ekler.
        *   `autocapitalize="none"`: İlk harfin yanlışlıkla büyük başlamasını engeller.
        *   `autocomplete="email"`: Kayıtlı e-posta adreslerini önerir.
        *   `enterkeyhint="next"`: Klavyede sonraki kutuya geçiş tuşu gösterir.
    *   **Ekranda nasıl görünür:** İçinde silik e-posta adresi yazan giriş kutusu olarak görünür.
*   **`<div class="hint">@ ve .com tuşları eklenir</div>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** Kutunun altında 11px gri renkte ipucu metni olarak görünür.

---

### 4. Kredi Kartı Numarası Alanı (Sayısal Klavye)

*   **`<label for="txtCard">Kredi kartı numarası(sayısal tuş takımı)</label>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** Kredi kartı kutusunun üst etiketidir.
*   **`<input type="text" id="txtCard" name="card_number" placeholder="1234 5678 9012 3456" autocomplete="cc-number" inputmode="numeric" maxlength="19" enterkeyhint="next">`**
    *   **Ne işe yarar:**
        *   `autocomplete="cc-number"`: Güvenli cüzdandaki kartları önerir ve mobilde "Kartı Kamerayla Tara" seçeneğini çıkarır.
        *   `inputmode="numeric"`: Mobilde yön tuşları olmayan doğrudan rakam tuş takımını (Numpad) açar.
        *   `maxlength="19"`: Boşluklarla birlikte en fazla 19 karakter yazılmasına izin verir.
        *   `enterkeyhint="next"`: Klavyede sonraki alana geçiş tuşunu gösterir.
    *   **Ekranda nasıl görünür:** İçinde 16 haneli örnek kart numarası yazan geniş metin kutusu olarak görünür.
*   **`<div class="hint">inputmode="numeric sayısal tuş takımı açar ok tuşları çıkmaz</div>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** Kutunun altındaki açıklama yazısıdır.

---

### 5. Para Transferi Tutarı Alanı (Ondalık Klavye)

*   **`<label for="txtAmount">Para transferi tutarı</label>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** Tutar alanının etiketidir.
*   **`<input type="text" id="txtAmount" name="amount" placeholder="1.250,50" inputmode="decimal" enterkeyhint="next">`**
    *   **Ne işe yarar:**
        *   `inputmode="decimal"`: Mobilde rakamların yanında **nokta (.) veya virgül (,)** olan finansal sayı klavyesini açar.
        *   `placeholder="1.250,50"`: Ondalıklı tutar formatına örnek gösterir.
    *   **Ekranda nasıl görünür:** Standart metin kutusu şeklinde görünür.
*   **`<div class="hint">Mobilde virgüllü noktalı ondalık sayı klayesini açar</div>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** Kutunun altındaki gri açıklama metnidir.

---

### 6. SMS Doğrulama Kodu Alanı (OTP)

*   **`<label for="txt0tp">Sms DoĞrulama Kodu</label>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** SMS kodu alanının başlığıdır.
*   **`<input type="text" id="txt0tp" placeholder="123456" inputmode="numeric" maxlength="6" autocomplete="one-time-code" enterkeyhint="done">`**
    *   **Ne işe yarar:**
        *   `inputmode="numeric"`: Sadece rakam klavyesini açar.
        *   `maxlength="6"`: Tam 6 hane girildikten sonra yeni rakam yazılmasını engeller.
        *   `autocomplete="one-time-code"`: Telefona gelen SMS'teki şifreyi klavye üzerinde tek tıkla doldurma önerisi olarak çıkarır.
        *   `enterkeyhint="done"`: Mobil klavyedeki Enter tuşunu **"Bitti / Tamam (tik simgesi)"** moduna sokar.
    *   **Ekranda nasıl görünür:** İçinde silik "123456" yazan kısa metin kutusudur.
*   **`<div class="hint">Sms geldiğinde klavyede kodu doldur onerisi çıkarır</div>`**
    *   **Ne işe yarar / Ekranda nasıl görünür:** Kutunun altındaki küçük gri rehber yazıdır.

---

---

Paytr 3D Secure ödeme kartı bileşeninin bu HTML kod bloğundaki tüm satırları, etiketleri ve nitelikleri (attribute) adım adım **ders notu formatında**, ne işe yaradıkları ve ekranda nasıl göründükleriyle inceleyelim:

---

### 1. Kart Kapsayıcısı ve Tutar Başlığı

*   **`<main class="card">`**
    *   **Ne işe yarar:** Sayfanın birincil ana içeriğini belirten semantik kapsayıcıdır. `class="card"` ile CSS tarafında kart görünümü (gölge, kenarlık yuvarlatma, arka plan) verilmesi sağlanır.
    *   **Ekranda nasıl görünür:** Ekranın ortasında derli toplu bir kart/kutu alanı oluşturur.
*   **`<h2>Paytr 3D Secure</h2>`**
    *   **Ne işe yarar:** Ödeme formunun başlığıdır.
    *   **Ekranda nasıl görünür:** Koyu (bold) ve belirgin boyutta ana başlık olarak görünür.
*   **`<p style="font-size: 12px; color: #cba5e1; margin-bottom: 16px"><strong>Tutar 1.250.00 $</strong></p>`**
    *   **Ne işe yarar:** Ödenecek toplam tutarı gösteren paragraftır. Inline (satır içi) CSS ile boyutu ve leylak/mor tonundaki rengi ayarlanmıştır. `<strong>` etiketi tutar bilgisine anlamsal önem kazandırır.
    *   **Ekranda nasıl görünür:** 12px boyutunda morumsu renkte, **Tutar 1.250.00 \$** şeklinde koyu metin olarak görünür.

---

### 2. Form Mimarisi ve Dinamik Hesaplayıcı

*   **`<form action="/odeme" method="POST" oninput="outTaksit.value=calcMonthly(rngTaksit.value)">`**
    *   **Ne işe yarar:** Ödeme verilerini toplayan ana formdur.
        *   `action="/odeme"`: Form gönderildiğinde verilerin işleneceği sunucu adresi.
        *   `method="POST"`: Kart verilerini HTTP paketinin gövdesinde güvenli taşır.
        *   `oninput="..."`: **Form düzeyinde canlı dinleyicidir.** Form içindeki slider hareket ettirildiği anda `calcMonthly()` JavaScript fonksiyonunu çalıştırır ve sonucu `<output>` etiketine canlı yazar.
    *   **Ekranda nasıl görünür:** Görsel bir sınırı yoktur, içindeki tüm form elemanlarını paket halinde tutar.

---

### 3. Kart Bilgileri Giriş Alanları

*   **Kart Sahibi Alanı:**
    *   `<label for="cName">Kart Sahibi:</label>` ➔ Kutunun üstündeki etiket metnidir.
    *   `<input type="text" id="cName" name="card_name" required placeholder="Selehaddin Çiftçi" autocapitalize="characters">`
        *   `required`: Kutunun boş bırakılmasını engeller.
        *   `autocapitalize="characters"`: Mobilde klavyeyi **sürekli BÜYÜK HARF (Caps Lock)** modunda açar ve yazılan harfleri otomatik büyük harfe çevirir.
        *   **Ekranda nasıl görünür:** İçinde silik örnek isim yazan metin kutusudur; yazılan harfler büyük görünür.
*   **Kart Numarası Alanı:**
    *   `<label for="cNum">Kart Numarası:</label>` ➔ Etiket metni.
    *   `<input type="text" id="cNum" name="card_num" required inputmode="numeric" maxlength="19" placeholder="0000 0000 0000 0000">`
        *   `inputmode="numeric"`: Doğrudan sayısal tuş takımını (Numpad) açar.
        *   `maxlength="19"`: Boşluklarla birlikte en fazla 19 karakter girilmesini sağlar.
        *   **Ekranda nasıl görünür:** İçinde 16 haneli örnek numara yazan metin kutusu.
*   **Son Kullanma Tarihi ve CVV (Yan Yana Kolonlar - `<div class="row">`):**
    *   `<input type="text" name="card_exp" id="cExp" required inputmode="numeric" maxlength="5" placeholder="12/24">`
        *   `maxlength="5"`: "AA/YY" formatında en fazla 5 karaktere izin verir.
    *   `<input type="password" name="cCvv" id="cCvv" required inputmode="numeric" maxlength="3" placeholder="***">`
        *   `type="password"`: Güvenlik için girilen 3 haneli CVV kodunu ekranda maskeler (`***` şeklinde gösterir).

---

### 4. Taksit Seçimi ve İnteraktif Hesaplama Kutusu

*   **`<div style="display: flex; justify-content: space-between; ...">`**
    *   **Ne işe yarar:** Flexbox düzenidir. Sol tarafa taksit sayısını, sağ tarafa ise hesaplanan tutarı zıt köşelere hizalar.
*   **`<span>Taksit:<span id="lblTaksit">1 Taksit</span></span>`**
    *   **Ne işe yarar:** Anlık seçili taksit sayısını ekranda tutan alandır.
    *   **Ekranda nasıl görünür:** "1 Taksit" metni olarak görünür, slider kaydırıldıkça canlı değişir.
*   **`<output name="outTaksit" id="outTaksit">1x 1.250.00$</output>`**
    *   **Ne işe yarar:** HTML5'in **hesaplanmış sonuçları göstermek için tasarlanmış özel semantik etiketidir**.
    *   **Ekranda nasıl görünür:** Başlangıçta "1x 1.250.00\$" yazar; slider kaydırıldıkça hesaplanan aylık taksit tutarını canlı yansıtır.
*   **`<input type="range" id="rngTaksit" min="1" max="6" value="1" oninput="...">`**
    *   **Ne işe yarar:** 1 ile 6 taksit arasında kaydırılabilir taksit çubuğudur (slider).
        *   `min="1"` & `max="6"`: Minimum ve maksimum taksit sınırları.
        *   `oninput="..."`: Slider her hareket ettiğinde `lblTaksit` alanındaki yazıyı ("2 Taksit", "3 Taksit" vb.) günceller.
    *   **Ekranda nasıl görünür:** Üzerinde sürüklenebilir düğmesi olan yatay bir kaydırma çubuğu olarak görünür.

---

### 5. Sözleşme Linki ve Gönderme Butonu

*   **`<a href="javascript:void(0)" onclick="document.getElementById('modalSozlesme').showModal()">3D Secure Sözleşmesi</a>`**
    *   **Ne işe yarar:** `href="javascript:void(0)"` tıklandığında sayfanın yukarı kaymasını engeller. `onclick="...showModal()"` tıklandığı an `modalSozlesme` ID'li pencereyi ekranda açar.
    *   **Ekranda nasıl görünür:** Tıklanabilir mavi/altı çizili sözleşme bağlantısı olarak görünür.
*   **`<button type="submit">Güvenli Ödeme Yap</button>`**
    *   **Ne işe yarar:** Form doğrulama kurallarından geçerse verileri sunucuya gönderen buton.
    *   **Ekranda nasıl görünür:** Tıklanabilir ödeme butonu olarak görünür.

---

### 6. HTML5 Pop-up / Modal Yapısı (`<dialog>`)

*   **`<dialog id="modalSozlesme">`**
    *   **Ne işe yarar:** HTML5'in harici kütüphane gerektirmeyen **yerleşik modal (pop-up) pencere etiketidir**.
    *   **Ekranda nasıl görünür:** Sayfa ilk yüklendiğinde gizlidir; linke tıklandığında ekranın ortasında açılır pencere olarak belirir.
*   **`<h4>3D Secure Güvenlik Protokolü</h4>`** ➔ Pop-up içindeki başlık.
*   **`<p style="font-size: 12px; color: black;">...</p>`** ➔ Güvenlik açıklama metni.
*   **`<button onclick="document.getElementById('modalSozlesme').close()">Kapat</button>`**
    *   **Ne işe yarar:** `.close()` metodu ile açık olan modal pencereyi kapatır.
    *   **Ekranda nasıl görünür:** Pop-up'ın en altında geniş bir "Kapat" butonu olarak görünür.

---







HTML5 Canvas (Tuval) teknolojisine giriş yapan bu kısa ve öz koddaki tüm etiketleri, nitelikleri ve stil tanımlarını **ders notu formatında** inceleyelim:




### 3. HTML5 Tuval / Çizim Alanı (`<canvas>`)

*   **`<canvas id="myTuval" width="320" height="140" style="border: 2px dashed #94a3b8; border-radius: 8px;"></canvas>`**
    *   **Ne işe yarar:** **HTML5 Canvas API** bileşenidir. Web sayfasında dinamik 2D/3D grafikler, şekiller, çizimler, grafikler veya oyun sahneleri oluşturmak için boş bir tuval alanı tanımlar. `<canvas>` etiketi tek başına görsel çizim yapmaz; bir çizim çerçevesi sunar, içi JavaScript ile doldurulur.
    *   **`id="myTuval"`:** JavaScript tarafında `document.getElementById('myTuval')` koduyla bu tuvala erişip çizim motorunu (`getContext('2d')`) çalıştırmak için verilen benzersiz kimliktir.
    *   **`width="320"` ve `height="140"` (Çözünürlük Nitelikleri):**
        *   *Kritik Detay:* Tuvalin **gerçek piksel çözünürlüğünü** belirler (320px genişlik, 140px yükseklik). CSS ile boyut vermek çizimi esnetip pikselleştirebilirken, bu HTML nitelikleri çizimin çözünürlük kalitesini korur.
    *   **`style="border: 2px dashed #94a3b8; border-radius: 8px;"` (Görsel Stil):**
        *   `border: 2px dashed #94a3b8;`: Tuvalin nerede başlayıp bittiğini göstermek için etrafına 2px kalınlığında, **kesikli çizgili (dashed)** gri-mavi bir çerçeve çizer.
        *   `border-radius: 8px;`: Çerçevenin dik köşelerini **8 piksel yumuşatarak ovalleştirir**.
    *   **Ekranda nasıl görünür:** Ekranda 320x140 piksel boyutlarında, etrafı kesikli gri-mavi çizgilerle çevrili, köşeleri oval, içi henüz boş (şeffaf) bir çizim kutusu olarak görünür.

---



---
HTML5'in herhangi bir JavaScript kütüphanesi gerektirmeden tarayıcıda doğrudan grafiksel gösterge çizen **yerleşik ölçüm ve ilerleme etiketlerinin** yer aldığı bu koddaki **yeni geçen ögeleri** ders notu formatında inceleyelim:

---

### 1. `<progress>` Etiketi (İlerleme Çubuğu)

*   **`<progress id="p1" value="75" max="100">75%</progress>`**
    *   **Ne işe yarar:** Bir görevin tamamlanma oranını (profil doluluğu, dosya yükleme, indirme süreci) gösteren yerleşik **ilerleme çubuğu (progress bar)** etiketidir.
    *   **`value="75"`:** İlerlemenin şu anki mevcut durumunu (75 birim) belirtir.
    *   **`max="100"`:** İlerlemenin ulaşabileceği maksimum hedef değeri (100 birim) belirtir.
    *   **İçindeki `75%` Metni:** Eski tarayıcılarda bu etiket desteklenmediğinde gösterilecek **yedek (fallback) metindir**. Modern tarayıcılarda bu yazı gizlenir, yerine doğrudan dolgu çubuğu çizilir.
    *   **Ekranda nasıl görünür:** İçerisi %75 oranında renkli (varsayılan olarak mavi/yeşil) dolmuş yatay bir yüklenme çubuğu olarak görünür.

---

### 2. `<hr>` Etiketi (Yatay Ayırıcı Çizgi)

*   **`<hr style="margin: 16px 0; border: 0; border-top: 1px solid #e2e8f0;">`**
    *   **Ne işe yarar:** `hr` (horizontal rule), içerikler arasında konu geçişi veya görsel ayrım sağlamak için kullanılan yatay çizgi etiketidir. Kapatma etiketine ihtiyaç duymaz (`<hr>`).
    *   **Görsel Stilleri:**
        *   `margin: 16px 0;`: Çizginin altından ve üstünden 16 piksellik dikey boşluk bırakır.
        *   `border: 0; border-top: 1px solid #e2e8f0;`: Tarayıcının varsayılan kabartmalı eski çizgi stilini sıfırlayıp yerine modern, 1 piksel kalınlığında açık gri düz bir çizgi çizer.
    *   **Ekranda nasıl görünür:** İki alan arasında şık, açık gri yatay bir ayırıcı çizgi olarak görünür.

---

### 3. `<meter>` Etiketi (Ölçüm / Seviye Göstergesi)

*   **`<meter value="10" id="m1" min="0" max="100" low="20" high="80" optimum="90"></meter>`**
    *   **Ne işe yarar:** Belli sınırlar arasındaki **sabit bir skalanın veya kapasitenin anlık durumunu** (batarya seviyesi, disk alanı, sıcaklık, oy oranı) ölçmek için kullanılır. `<progress>` etiketinden farkı; bir görevin ilerlemesini değil, anlık nicel seviyeyi göstermesidir.
    *   **Nitelikleri (Attributes):**
        *   `value`: Anlık ölçülen değer (örneklerde `10` ve `90`).
        *   `min="0"` & `max="100"`: Ölçümün en alt ve en üst sınırları.
        *   `low="20"`: Kritik düşük eşik sınırı (20 ve altı düşük kabul edilir).
        *   `high="80"`: Yüksek eşik sınırı (80 ve üstü yüksek kabul edilir).
        *   `optimum="90"`: Bu ölçüm için **en ideal / hedef değer** (90 seviyesi idealdir).

*   **Tarayıcının Sıfır JavaScript ile Otomatik Renklendirme Mantığı:**
    Tarayıcılar `low`, `high` ve `optimum` değerlerine bakarak çubuğun rengini **otomatik belirler**:
    1.  **Kritik Düşük Seviye (`value="10"`):** Anlık değer (10), `low="20"` sınırının altında kaldığı ve `optimum="90"` hedefinden uzak olduğu için tarayıcı bunu **otomatik olarak KIRMIZI / SARIMSI** renkle uyarır.
    2.  **İdeal Seviye (`value="90"`):** Anlık değer (90), `optimum="90"` hedefiyle örtüştüğü ve `high="80"` sınırının üzerinde kaldığı için tarayıcı bunu **otomatik olarak YEŞİL** renkle gösterir.

---



HTML5'te dış kaynakları (YouTube videoları, haritalar veya harici web siteleri) sayfaya gömmek için kullanılan **`<iframe>` (Inline Frame)** etiketini ve içerdiği tüm gelişmiş nitelikleri (attributes) ders notu formatında inceleyelim:

---

### 1. `<iframe>` Etiketinin Temel Mantığı

*   **`<iframe> ... </iframe>`**
    *   **Ne işe yarar:** Mevcut HTML sayfanızın içinde bağımsız bir pencere açarak başka bir web sitesini, videoyu veya haritayı **içeri gömmeyi (embed)** sağlar.
    *   **Ekranda nasıl görünür:** Belirlenen boyutlarda, içinde harici bir web sayfası veya medya oynatıcısı çalışan bir çerçeve/kutu olarak görünür.

---

### 2. Koddaki `<iframe>` Niteliklerinin (Attributes) Detaylı Analizi

*   **`src="..."` (Kaynak Adresi)**
    *   **Ne işe yarar:** Çerçevenin içinde görüntülenecek içeriğin URL bağlantısıdır (Örn: YouTube embed adresi veya `https://kodusta.com`).
    *   **Ekranda nasıl görünür:** Belirtilen adresteki web sitesi veya video oyuncusu doğrudan çerçevenin içinde yüklenir.
*   **`width="..."` ve `height="..."` (Boyut Tanımlamaları)**
    *   **Ne işe yarar:** İframe penceresinin piksel cinsinden genişliğini ve yüksekliğini belirler (YouTube örneğinde 560x315, Harita/Site örneğinde 600x450 piksel).
    *   **Ekranda nasıl görünür:** Çerçevenin ekranda kaplayacağı alanı sabitler.
*   **`title="YouTube video player"` (Erişilebilirlik)**
    *   **Ne işe yarar:** Görme engelli kullanıcıların kullandığı ekran okuyuculara (screen reader) bu çerçevenin ne olduğunu tanımlar. SEO ve erişilebilirlik (accessibility) açısından standart bir zorunluluktur.
    *   **Ekranda nasıl görünür:** Ekranda metin olarak görünmez, arka planda yardımcı teknolojiler tarafından okunur.
*   **`frameborder="0"`**
    *   **Ne işe yarar:** İframe etrafındaki varsayılan eski gri kenarlık çizgisini kaldırır (HTML4 döneminden kalmadır).
    *   **Ekranda nasıl görünür:** Çerçevenin etrafındaki kaba çizgiyi yok eder.
*   **`allow="..."` (API ve İzin Politikaları - Feature Policy)**
    *   **Ne işe yarar:** Güvenlik nedeniyle tarayıcının harici iframe'e hangi cihaz ve tarayıcı özelliklerini kullanma yetkisi verdiğini tek tek belirler:
        *   `accelerometer`: Cihazın ivmeölçer sensörüne erişim verir.
        *   `autoplay`: Videonun otomatik başlamasına izin verir.
        *   `clipboard-write`: Kullanıcının panosuna kopyalama yapmasına izin verir.
        *   `encrypted-media`: Şifreli/DRM korumalı videoların oynatılmasına izin verir.
        *   `gyroscope`: Jiroskop (yön/açı) sensörünü kullanma izni verir.
        *   `picture-in-picture`: Videonun **Resim içinde Resim (PiP)** modunda (ekranın köşesinde küçük yüzen pencere) oynatılmasına izin verir.
        *   `web-share`: Mobil cihazlarda yerel "Paylaş" menüsünü tetiklemesine izin verir.
    *   **Ekranda nasıl görünür:** Görsel öge değildir; YouTube video oyuncusundaki butonların ve donanım özelliklerinin sorunsuz çalışmasını sağlar.
*   **`referrerpolicy="strict-origin-when-cross-origin"` (Güvenlik / Gizlilik)**
    *   **Ne işe yarar:** İframe yüklenirken sizin sitenizin hassas URL adres bilgilerinin karşı tarafa ne kadarının gönderileceğini kısıtlayan bir gizlilik protokolüdür.
    *   **Ekranda nasıl görünür:** Ekranda görünmez, arka planda HTTP istek güvenliğini sağlar.
*   **`allowfullscreen`**
    *   **Ne işe yarar:** İframe içindeki videonun **Tam Ekran** moduna geçmesine izin verir.
    *   **Ekranda nasıl görünür:** Video oyuncusunun sağ altındaki tam ekran ikonunu aktif hale getirir; basıldığında video tüm ekranı kaplar.
*   **`style="border:0;"`**
    *   **Ne işe yarar:** Modern CSS yöntemidir; kenarlıkları tamamen sıfırlayarak çerçevenin temiz görünmesini sağlar.
    *   **Ekranda nasıl görünür:** Kenarlıksız, tasarıma tam entegre pencere sunar.
*   **`loading="lazy"` (Tembel Yükleme - Performans Özelliği)**
    *   **Ne işe yarar:** **HTML5'in en önemli performans özelliklerinden biridir.** Sayfa ilk açıldığında ağır olan iframe içeriğini (örneğin 600x450'lik web sitesini) hemen yüklemez. Kullanıcı sayfayı aşağı kaydırıp iframe ekrana yaklaşana kadar yüklemeyi erteler.
    *   **Ekranda nasıl görünür:** Sayfa ilk açılış hızını ciddi oranda artırır ve veri tasarrufu sağlar.

---


HTML5'te tarayıcının varsayılan oynatıcısı yerine özel tasarlanmış bir **HTML5 Video Player (Özel Medya Oynatıcı)** arayüzünü oluşturan bu koddaki **yeni medya niteliklerini, kaynak yönetimini ve kontrol mimarisini** ders notu formatında inceleyelim:

---

### 1. HTML5 `<video>` Etiketi ve Mobil/Performans Nitelikleri

*   **`<video id="myVideo" playsinline webkit-playsinline preload="metadata">`**
    *   **Ne işe yarar:** Sayfaya video oynatıcısı ekleyen ana medyadır. `controls` niteliği eklenmediği için tarayıcının varsayılan oynat/durdur çubuğu gizlenmiştir; böylece tamamen kendi tasarladığımız özel kontrol paneli (`custom-controls`) kullanılır.
    *   **`playsinline` & `webkit-playsinline` (Mobil/iOS için Kritik):** iPhone ve Safari mobil tarayıcılarında video başlatıldığında videonun tam ekran moduna fırlayıp ("patlayıp") cihazın kendi oynatıcısına geçmesini engeller. Videonun web sayfasının **kendi düzeni içinde (inline)** oynamasını sağlar. `webkit-` eki eski iOS sürümleriyle uyumluluk içindir.
    *   **`preload="metadata"` (Performans & Veri Tasarrufu):** Sayfa ilk yüklendiğinde devasa boyutlu video dosyasının tamamını indirmez. Yalnızca videonun toplam süresi, boyutları ve ilk kare önizlemesi gibi **üst bilgilerini (metadata)** indirir. Kullanıcı "Oynat" butonuna basana kadar internet kotasını korur.
    *   **Ekranda nasıl görünür:** Belirtilen boyutlarda videonun ilk karesi görünür; üstünde varsayılan kontrol çubuğu olmaz.

---

### 2. Çoklu Kaynak Yönetimi (`<source>`) ve Yedekleme (Fallback)

*   **`<source src="..." type="video/webm">`**
    *   **Ne işe yarar:** Farklı tarayıcıların farklı video formatlarını/kodlayıcılarını (codec) desteklemesi durumuna karşı **çoklu video formatı sunmayı** sağlar.
    *   **Çalışma Mantığı:** Tarayıcı yukarıdan aşağıya doğru kaynakları tarar. İlk sıradaki `.mp4` formatını destekliyorsa onu oynatır. Desteklemiyorsa ikinci sıradaki `.webm` formatına geçer.
    *   **`type="video/webm"` (MIME Type):** Tarayıcıya dosyayı henüz indirmeden formatını bildirir; desteklenmiyorsa boşuna indirme isteği (HTTP request) atılmasını engeller.
*   **Yedek Metin ("Tarayıcınız HTML5 video etiketini desteklemiyor.")**
    *   **Ne işe yarar:** Çok eski tarayıcılarda `<video>` etiketi hiç tanınmıyorsa bu yazı ekranda görünür. Modern tarayıcılarda tamamen gizlidir.

---

### 3. Zaman Bilgileri ve Sarmak Çubuğu (`timeline-container`)

*   **`<span id="currentTime">00.00</span>` & `<span id="durationTime">00.00</span>`**
    *   **Ne işe yarar:** Videonun anlık oynatılan süresini (`currentTime`) ve toplam uzunluğunu (`durationTime`) tutan sayaç alanlarıdır.
    *   **Ekranda nasıl görünür:** JavaScript tarafında `timeupdate` ve `loadedmetadata` dinleyicileri bağlandığında `01:15 / 03:40` şeklinde canlı süreleri gösterir.
*   **`<input type="range" id="progressBar" class="progress-bar" min="0" max="100" value="0">`**
    *   **Ne işe yarar:** Videoyu ileri-geri sarmak (scrubbing) ve o anki ilerleme yüzdesini canlı izlemek için kullanılan kaydırıcı çubuktur (slider).
    *   **Ekranda nasıl görünür:** Video oynadıkça soldan sağa doğru yavaşça dolan ve sürüklenebilen zaman çubuğu olarak görünür.

---

### 4. Özel Oynatıcı Buton Grubu ve JavaScript API Köprüleri

Tasarımda yer alan bu butonlar, varsayılan tarayıcı kontrolleri yerine JavaScript üzerindeki **HTML5 Media Element API** metodlarına bağlanmak üzere kurgulanmıştır:

*   **`<button id="btnPlay">Oynat</button>`** ➔ JavaScript'teki `video.play()` ve `video.pause()` fonksiyonlarını tetikleyerek videoyu başlatır veya duraklatır.
*   **`<button id="btnMute">Sesli</button>`** ➔ JavaScript'teki `video.muted = true/false` özelliğini değiştirerek sesi anında keser veya açar.
*   **`<button id="btnSpeed" class="speed-badge">1.0x</button>`** ➔ JavaScript'teki `video.playbackRate` değerini (örn: `1.25`, `1.5`, `2.0`) değiştirerek videoyu hızlandırır veya yavaşlatır.
*   **`<button id="btnPip">Pip</button>` (Picture-in-Picture)** ➔ HTML5'in gelişmiş Web API özelliğidir. JavaScript'teki `video.requestPictureInPicture()` metodunu çağırarak videoyu **ekranın sağ alt köşesinde yüzen bağımsız küçük bir pencereye** dönüştürür. Kullanıcı sayfayı kaydırsa bile video ekranda görünmeye devam eder.
*   **`<button id="btnFull">Tam Ekran</button>`** ➔ HTML5 Fullscreen API ile (`videoBox.requestFullscreen()`) video kapsayıcısını tüm monitör ekranını kaplayacak şekilde büyütür.

---


Sıkça Sorulan Sorular (SSS) ve indirim kuponu popup'ını içeren bu kod bloğundaki **yeni geçen HTML5 etiketlerini ve CSS özelliklerini** ders notu formatında inceleyelim:

---

### 1. Akordiyon / Katlanabilir İçerik Etiketleri (`<details>` ve `<summary>`)

*   **`<details>` ... `</details>`**
    *   **Ne işe yarar:** HTML5 ile gelen, herhangi bir JavaScript kütüphanesine (Bootstrap, jQuery vb.) ihtiyaç duymadan **sıfır JS ile çalışan yerleşik katlanabilir (akordiyon) alan** etikettir. Sıkça Sorulan Sorular (SSS) veya gizlenebilir detay açıklamaları için idealdir.
    *   **Ekranda nasıl görünür:** Varsayılan olarak kapalı durur. Sol tarafında küçük bir siyah ok simgesiyle tıklanabilir bir başlık gösterir.
*   **`<details open>` (Açık Başlatma Niteliği)**
    *   **Ne işe yarar:** `open` niteliği eklendiğinde, ilgili katlanabilir kutunun **sayfa ilk açıldığında doğrudan açık/genişletilmiş** olarak gelmesini sağlar.
    *   **Ekranda nasıl görünür:** Sayfa ilk yüklendiğinde ok simgesi aşağı dönük durur ve altındaki yanıt metni (`<p>`) ekranda görünür vaziyettedir.
*   **`<summary>` ... `</summary>`**
    *   **Ne işe yarar:** `<details>` kutusunun tıklanabilir başlık / özet metnini tanımlar. Bu metne tıklandığında altındaki gizli paragraf açılır veya kapanır.
    *   **Ekranda nasıl görünür:** Yanında ok simgesi olan, üzerine tıklandığında içeriği açıp kapatan belirgin bir başlık satırı olarak görünür.

---

### 2. Tıklanabilirlik ve Arayüz Stilleri

*   **`cursor: pointer;`**
    *   **Ne işe yarar:** Kullanıcı fareyle butonun üzerine geldiğinde fare imlecini değiştiren CSS kuralıdır.
    *   **Ekranda nasıl görünür:** Standart ok şeklindeki ok imlecini **tıklama el işaretine (işaret parmağı simgesi)** dönüştürerek elemanın tıklanabilir olduğunu kullanıcıya hissettirir.
*   **Modal Tetikleme Yapısı (`<dialog>`):**
    *   Önceki dersimizde açıkladığımız `<dialog>` modal yapısını burada da görüyoruz. `onclick="document.getElementById('indirimModal').showModal()"` komutu ile butona basıldığı an indirim kuponu kutusu ekranın ortasında açılır pencere olarak belirir. `close()` butonu ile kapatılır.

---


Müşteri arıza ve destek kayıt formunu temsil eden bu kod bloğundaki **yeni geçen etiketleri, nitelikleri (attribute) ve arkasındaki Web Storage (localStorage) mantığını** ders notu formatında inceleyelim:

---

### 1. Çok Satırlı Metin Kutusu (`<textarea>`)

*   **`<textarea id="txtDesc" name="desc" rows="4" placeholder="Cihazınızın arızasını detaylandırın"></textarea>`**
    *(Koddaki küçük harf dizim hatasına dikkat: `<textrea>` yerine doğru yazımı `<textarea>` etiketidir).*
    *   **Ne işe yarar:** Tek satırlı standart `<input>` kutularının aksine, kullanıcının uzun açıklamalar, adresler veya mesajlar yazabileceği **çok satırlı metin giriş alanıdır**.
    *   **`rows="4"` Niteliği:** Metin kutusunun dikey yüksekliğini belirler. Kutusunun varsayılan olarak **4 satır yüksekliğinde** görünmesini sağlar. Kullanıcı daha fazla yazarsa sağ tarafta dikey kaydırma çubuğu (scrollbar) belirir.
    *   **Ekranda nasıl görünür:** İçine birden fazla satır yazı yazılabilen, sağ alt köşesinden çekilip boyutlandırılabilen geniş bir metin kutusu olarak görünür.

---

### 2. Rozet ve Bilgi Etiketi (`<span>`)

*   **`<span class="badge">Otomatik offline kayıt aktif</span>`**
    *   **Ne işe yarar:** `<span>` etiketi, satır içi (inline) bir kapsayıcıdır. Metnin belirli bir kısmını veya bir durumu gruplayıp CSS ile rozet (badge), etiket veya vurgu haline getirmek için kullanılır.
    *   **Ekranda nasıl görünür:** Kendi başına yeni bir satıra geçmez; yanındaki ögelerle aynı satırda durur. CSS ile arka plan rengi verilerek küçük bir durum rozeti (uyarı/bilgi kutucuğu) olarak görünür.

---

### 3. Buton Tipleri Arasındaki Fark (`type="submit"` vs `type="button"`)

*   **`<button type="submit" class="btn-submit">Kaydı Tamamla</button>`**
    *   **Ne işe yarar:** Formun ana gönder butonudur. Tıklandığında form verilerini toplar ve sunucuya (`action` adresine) gönderir.
*   **`<button type="button" id="btnClear" class="btn-clear">Taslağı Sıfırla</button>`**
    *   **Ne işe yarar:** **`type="button"` niteliği hayati önem taşır.** Varsayılan form gönderme (submit) davranışını tamamen iptal eder. Sayfayı yenilemeden veya formu göndermeden, sadece JavaScript tıklama olaylarını (`onclick`) çalıştırmak için kullanılır.
    *   **Kullanım Amacı:** Bu örnekte tarayıcıda saklanan taslağı/localStorage verisini temizlemek veya formu sıfırlamak için kurgulanmıştır.

---

### 4. Dinamik Durum Kutusu (`<div id="statusLog">`)

*   **`<div class="status-msg" id="statusLog"></div>`**
    *   **Ne işe yarar:** İçi boş bir kapsayıcı kutudur.
    *   **Ekranda nasıl görünür:** Sayfa ilk açıldığında boş olduğu için ekranda yer kaplamaz veya görünmez. JavaScript tarafında kullanıcı yazı yazdıkça *"Taslak kaydedildi..."* veya *"Taslak silindi"* şeklinde canlı uyarı mesajlarını ekrana basmak için kullanılır.

---

### 5. Kodun Arka Planındaki HTML5 Web Storage (`localStorage`) Mantığı

Koddaki *"Tarayıcıyı kapatsanız bile bunlar kayıt olarak kalacaktır"* ifadesi, HTML5'in en güçlü özelliklerinden biri olan **`localStorage` (Yerel Depolama API'ı)** konusuna işaret eder:

*   **`localStorage` Nedir?:** Kullanıcı formu doldururken yazılan verilerin (ad, cihaz, arıza detayı) sunucuya gitmeden doğrudan **kullanıcının kendi tarayıcısının hafızasına** (5-10 MB kapasite) kaydedilmesini sağlar.
*   **Avantajı:** Kullanıcı interneti kopsa, sekmeyi kapatsa veya bilgisayarı yeniden başlatsa bile formdaki veriler kaybolmaz. Sayfa tekrar açıldığında JavaScript bu verileri `localStorage`'dan okuyup kutulara geri doldurur.
*   **`sessionStorage` ile Farkı:** `sessionStorage` sekme kapatıldığı an verileri silerken, `localStorage` kullanıcı elle silmediği sürece süresiz saklar.

---

İncelediğimiz pratik kod örnekleri, **1.jpeg, 2.jpeg, 3.jpeg, 4.jpeg** el notları ve **html5-temelleri.pptx** ders slaytları doğrultusunda hazırlanan **Kapsamlı HTML5 Ders Özeti** aşağıdadır:

---

### 1. HTML5 Temel Yapısı ve Semantik Mimarisi

HTML5, eski HTML4 standartlarında yaşanan ve her alanın `<div>` etiketleriyle gruplandığı "div çorbası" (div soup) karmaşasına son vererek içeriklerin anlamını tarayıcılara ve arama motorlarına açıklayan **semantik (anlamsal) etiket yapısını** getirmiştir.

*   **`<!DOCTYPE html>`:** Belgenin HTML5 standartlarında işlenmesi gerektiğini belirten modern belge türü bildirimidir.
*   **`<html lang="tr">`:** Sayfanın ana dilini arama motorlarına ve ekran okuyuculara bildirir.
*   **`<meta name="viewport" content="width=device-width, initial-scale=1.0">`:** Mobil cihazlarda sayfanın cihaz ekran genişliğine uyum sağlamasını sağlayan responsive tasarım satırıdır.
*   **Sayfa Düzeni Semantik Etiketleri:**
    *   **`<header>`:** Sayfanın veya bir makalenin başlık, logo ve üst bilgi alanıdır.
    *   **`<nav>`:** Ana gezinme bağlantılarını ve menüleri tutar.
    *   **`<main>`:** Sayfada yalnızca 1 kez kullanılan benzersiz birincil içerik alanıdır.
    *   **`<article>`:** Kendi başına bağımsız, taşınabilir ve anlamlı içerik bloklarıdır (haber, blog yazısı).
    *   **`<section>`:** Tematik içerik gruplarıdır; genellikle kendi başlığı (`<h2>`, `<h3>`) bulunur.
    *   **`<aside>`:** Ana içerikle ilişkili yan panel (sidebar) veya ek kaynak alanıdır.
    *   **`<footer>`:** Telif hakkı, iletişim ve alt bilgi alanıdır.
    *   **`<figure>` & `<figcaption>`:** Görsel ve medyalara açıklayıcı alt yazılar ekleyen kapsayıcı gruptur.
    *   **`<time datetime="YYYY-MM-DD">`:** Tarih verilerini makinelerce okunabilir kılar.

---

### 2. Gelişmiş Form Mimarisi, Mobil Klavye ve Doğrulama Kuralları

HTML5 ile 15'ten fazla yeni `input` türü, mobil cihaz entegrasyonları ve JavaScript gerektirmeyen yerleşik form doğrulama kuralları tanımlanmıştır.

*   **Mobil Klavye ve Girdi Kontrolleri (`inputmode` & `autocapitalize`):**
    *   `inputmode="numeric"`: Mobil cihazlarda yön tuşları olmayan doğrudan rakam klavyesini açar.
    *   `inputmode="decimal"`: Para transferleri için virgüllü/noktalı finansal klavyeyi açar.
    *   `autocapitalize="words"`: Her kelimenin ilk harfini otomatik büyük yapar (Ad-Soyad için).
    *   `autocapitalize="characters"`: Tüm harfleri büyük harfe zorlar (Kredi kartı üzerindeki isimler için).
    *   `autocapitalize="none"`: Otomatik büyük harf yapmayı kapatır (E-posta ve şifreler için).
    *   `enterkeyhint`: Mobil klavyedeki Enter tuşunun işlevini ve simgesini değiştirir (`next`, `done`, `send`).
    *   `autocomplete="one-time-code"`: SMS ile gelen doğrulama kodlarını (OTP) klavyede otomatik öneri olarak çıkarır.
*   **HTML5 Yerleşik Form Doğrulamaları (Constraint Validation):**
    *   `required`: Alanın boş bırakılmasını engeller.
    *   `minlength` / `maxlength`: Karakter sayısı alt ve üst sınırlarını belirler.
    *   `min` / `max` / `step`: Sayısal ve tarih girdileri için aralık ve adım miktarlarını kontrol eder.
    *   `pattern`: Düzenli ifadeler (Regex) ile katı veri kontrolü sağlar (TC Kimlik No, telefon, güçlü şifre doğrulamaları).
*   **UX / CSS Doğrulama Seçicileri:**
    *   `input:user-invalid`: Kullanıcı etkileşime geçip hatalı veri bıraktığında çalışan görünüm seçicisidir.
    *   `input:user-valid`: Kurallara tam uyan geçerli girdilerde çalışan görünüm seçicisidir.

---

### 3. Multimedya Entegrasyonu ve Video Player Mimarisi

HTML5; Flash gibi harici eklentilere ihtiyaç duymadan yerleşik `<video>` ve `<audio>` etiketleriyle multimedya oynatımını standartlaştırmıştır.

*   **`<video>` Etiketi ve Nitelikleri:**
    *   `playsinline`: iOS ve Safari cihazlarda videonun tam ekrana fırlamasını engelleyip sayfa düzeni içinde oynamasını sağlar.
    *   `preload="metadata"`: Sayfa açılışında videonun tamamı yerine yalnızca süre ve boyut gibi üst bilgilerini indirerek performans ve kota tasarrufu sağlar.
    *   `poster="..."`: Video başlamadan önce gösterilecek kapak görselini belirler.
    *   `<source src="..." type="...">`: Farklı tarayıcı uyumlulukları için alternatif video formatları sunar (`.mp4`, `.webm`, `.ogg`).
*   **Özel Kontrol Paneli CSS Konumlandırma Mimarisi:**
    *   Özel video kontrol çubukları (`.custom-controls`), video kapsayıcısı üzerinde `position: absolute; bottom: 0; left: 0; right: 0;` CSS kuralları ve yarı saydam degrade arka planlarla (`linear-gradient`) alt kısma sabitlenir.
*   **Medya Etkinlik Dinleyicileri (Event Listeners):**
    *   `timeupdate`, `progress`, `ended`, `volumechange`, `waiting` gibi olaylarla canlı süreler, dolum oranları ve ses değişimleri takip edilir.

---

### 4. Veri Depolama Yöntemleri (Web Storage Karşılaştırması)

HTML5, istemci tarafında veri saklamak için geleneksel çerezlerin (cookies) ötesine geçen güçlü depolama alanları sunar.

| Özellik | Cookies (Çerezler) | sessionStorage | localStorage | IndexedDB |
| :--- | :--- | :--- | :--- | :--- |
| **Kapasite Limiti** | ~4 KB | ~5 MB | ~5 - 10 MB | 250 MB+ (Diskin %60'ına kadar) |
| **Ömür / Kalıcılık** | `expires` / `max-age` tarihine kadar | Sekme kapatılana kadar | Kodla silinene kadar kalıcı | Kodla silinene kadar kalıcı |
| **Erişim Yöntemi** | Sunucuya HTTP ile taşınır | Senkron (Thread bloklayabilir) | Senkron (Thread bloklayabilir) | Tam Asenkron (Thread kilitlenmez) |
| **Veri Tipi** | Sadece String (`key=value`) | Sadece String (`key=value`) | Sadece String (`key=value`) | JS Nesneleri, Blob, File, Array |
| **Tipik Kullanım** | JWT, Oturum kimlikleri | Çok adımlı formlar, geçici veriler | Tema, kullanıcı tercihleri, taslaklar | Büyük offline veritabanları, medya |

---

### 5. Görsel Çizim ve Grafikler (Canvas API & SVG)

HTML5, web sayfalarında piksel ve vektör düzeyinde dinamik grafikler oluşturmayı sağlar.

*   **Canvas API (`<canvas>`):**
    *   JavaScript ile piksel düzeyinde 2D ve WebGL 3D grafikler, oyun sahneleri ve veri görselleştirmeleri çizer.
    *   `getContext('2d')` bağlamı üzerinden `fillRect()`, `strokeRect()`, `arc()`, `beginPath()`, `fillText()`, `drawImage()` gibi metotlarla çalışır.
    *   Çözünürlüğü HTML üzerindeki `width` ve `height` nitelikleriyle ayarlanmalıdır.
*   **SVG (Scalable Vector Graphics):**
    *   HTML içine doğrudan gömülebilen, kalitesi bozulmadan ölçeklenebilen vektörel grafik ve ikon mimarisidir.

---

### 6. İnteraktif ve Etkileşimli HTML5 Bileşenleri

JavaScript kütüphanelerine gerek kalmadan doğrudan HTML5 ile çalışan modern arayüz elemanları:

*   **`<details>` & `<summary>`:** Sıfır JavaScript ile çalışan katlanabilir akordiyon / SSS kutusu oluşturur. `open` niteliği varsayılan olarak açık gelmesini sağlar.
*   **`<dialog>`:** Yerleşik pop-up / modal pencere etiketidir. JavaScript'in `.showModal()` metodu ile açılır, `.close()` metodu ile kapatılır.
*   **`<progress>` & `<meter>`:** İlerleme çubuğu (`progress`) ve dinamik olarak renk değiştiren (kırmızı/yeşil) seviye ölçüm göstergesi (`meter`) çizer.
*   **`<picture>`:** Farklı ekran boyutlarına ve modern formatlara (WebP) uygun responsive resim sunumunu yönetir.

---

### 7. Gelişmiş Web API'ları, SEO ve Performans Teknikleri

HTML5, web uygulamalarını masaüstü seviyesinde işlevselliğe ulaştırır:

*   **Script Yükleme Stratejileri:**
    *   `defer`: HTML ayrıştırmasını (parsing) kesmeden betiği arka planda indirir ve DOM tamamlandığında çalıştırır.
    *   `async`: Betiği indirildiği an ayrıştırmayı durdurarak çalıştırır (analitik kodları için).
*   **Performans & Lazy Loading:**
    *   `loading="lazy"`: Görsellerin ve iframe'lerin ekrana yaklaşana kadar yüklenmesini erteleyerek ilk açılış hızını artırır.
*   **Gelişmiş Web API'ları:**
    *   **Geolocation API:** `navigator.geolocation.getCurrentPosition()` ile kullanıcı konumunu alır.
    *   **Drag & Drop API:** `draggable="true"` ile ögeleri sürükleyip bırakmayı sağlar.
    *   **Web Workers:** Ağır hesaplamaları arka plan iş parçacığına (`Worker`) aktararak kullanıcı arayüzünün (UI) donmasını engeller.

---

