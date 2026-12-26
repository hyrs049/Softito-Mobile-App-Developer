# CSS Temelleri — Kapsamlı Ders Notları

---

## 1. CSS Nedir ve HTML'e Bağlama Yöntemleri

**CSS (Cascading Style Sheets)**, HTML içeriğine görsel stil veren; renk, boyut, konumlandırma ve animasyon gibi özellikleri yöneten bir dildir. "Cascade" kavramı, uygulanan stillerin belirli bir öncelik sırasına göre üstten alta doğru aktarılmasını ifade eder.

### CSS Bağlama Yöntemleri ve Sektörel Karşılaştırma

CSS, HTML dokümanına 3 farklı yöntemle bağlanabilir:

1. **Harici CSS (External - Önerilen):** `<link rel="stylesheet" href="style.css">` etiketi ile HTML `<head>` alanında bağlanır.
2. **Dahili CSS (Internal):** HTML sayfasının `<head>` bölümüne `<style> ... </style>` etiketleri arasına yazılır.
3. **Satır İçi CSS (Inline):** Doğrudan HTML etiketinin içine `style="..."` özniteliği olarak yazılır.

| Yöntem | Söz Dizimi / Örnek | Mobil / Performans Etkisi | Sektörel Kullanım ve Tavsiye |
| :--- | :--- | :--- | :--- |
| **1. Inline CSS** | `<div style="color: red;">` | HTML dosyasını şişirir, önbellekleme (cache) yapılamaz, kod tekrarı yaratır. | Kesinlikle önerilmez; yalnızca dinamik JavaScript hesaplamalarında zorunluysa kullanılır. |
| **2. Internal CSS** | `<style> body { ... } </style>` | Tek sayfada kalır; çok sayfalı projelerde yükleme süresini yavaşlatır. | Tek sayfalık açılış sayfalarında (landing page) veya e-posta şablonlarında tercih edilir. |
| **3. External CSS** | `<link rel="stylesheet" href="style.css">` | Tarayıcı dosyayı önbelleğe (cache) alır; HTTP/2 ile hızlı indirilir. | **Kurumsal standarttır.** Tek bir dosya tüm sayfalarda yeniden indirilmeden kullanılır. |

---

### CSS Söz Dizimi, Kural Yapısı ve Direktifler

* **Temel Kural Yapısı:** Bir CSS kuralı **seçici (selector)**, **özellik (property)** ve **değerden (value)** oluşur:
  ```css
  seçici {
    özellik: değer;
    özellik2: değer2;
  }
  ```
  *Örnek:* `h1 { color: #1A1A5E; font-size: 32px; font-weight: bold; text-align: center; }`
* **Yorum Satırları:** CSS yorumları yalnızca `/* yorum */` şeklinde yazılır; C style `//` satır yorumları CSS'te **çalışmaz**.
* **Önemli Direktifler:**
  * `@import`: Başka bir CSS dosyasını içere aktarır (yüklemeyi yavaşlattığı için dikkatli kullanılmalıdır).
  * `@charset`: Dosyanın karakter setini belirler (ör. `@charset "UTF-8";`).
  * `@media`: Duyarlı (responsive) tasarım sorgularını başlatır.

---

## 2. Seçiciler (Selectors), Specificity (Özgüllük) ve Öncelik Kuralları

### CSS Seçici Türleri ve Kombinatorler

* **Temel Seçiciler:**
  * **Evrensel Seçici (`*`):** Tüm elemanları seçer (ör. `* { box-sizing: border-box; }`).
  * **Etiket (Tag) Seçicisi:** Doğrudan HTML etiketini hedefler (ör. `p { color: #333; }`).
  * **Sınıf (Class) Seçicisi (`.`):** Belirli sınıfa sahip elemanları seçer (ör. `.kart { background: white; }`, zincirleme: `.kart.aktif`).
  * **ID Seçicisi (`#`):** Sayfada benzersiz (tek) olan elemanı seçer (ör. `#anasayfa { padding: 40px; }`).
  * **Nitelik (Attribute) Seçicileri (`[...]`):**
    * `[type=email]`: Nitelik değerine tam uyanları seçer.
    * `[href^=https]`: Belirtilen değerle **başlayanları** seçer.
    * `[href$=.pdf]`: Belirtilen değerle **bitenleri** seçer.
  * **Gruplandırma (`,`):** Birden fazla seçiciye aynı stili verir (ör. `h1, h2, h3 { font-family: sans-serif; }`).

* **Kombinatorler (İlişki Seçicileri):**
  * `div p`: Torun (descendant) seçici — `div` içindeki tüm `p` elemanları.
  * `div > p`: Doğrudan çocuk (child) seçici — `div`'in bir alt seviyesindeki `p` elemanları.
  * `h1 + p`: Hemen sonraki bitişik kardeş (adjacent sibling) seçici.
  * `h1 ~ p`: `h1`'den sonra gelen tüm kardeş `p` elemanları (general sibling).

* **Sözde Sınıflar (Pseudo-classes):**
  * Etkileşim ve Durum: `a:hover`, `a:visited`, `a:active`, `input:focus`.
  * Yapısal: `li:first-child`, `li:last-child`, `li:nth-child(2n)` (rritmik listeler/ardışık satırlar için).
  * Mantıksal Hariç Tutma: `p:not(.gizli)`, `:not(.active)`.
  * Erişilebilirlik: `:focus-visible` (fare tıklamalarında mavi halka oluşturmaz; klavye Tab gezinmesinde odak çerçevesini gösterir).

* **Sözde Elemanlar (Pseudo-elements):**
  * `::first-line`: Paragrafın ilk satırını hedefler.
  * `::first-letter`: Paragrafın ilk harfini hedefler.
  * `::before` ve `::after`: DOM'a ekstra HTML etiketi eklemeden dekoratif çizgiler, sayaçlar veya arka plan katmanları ekler.
  * `input::placeholder`: Yer tutucu metnin stilini ayarlar.

---

### Specificity (Özgüllük Puanı) Hesabı ve Cascade Yönetimi

Bir elemana birden fazla kural uygulandığında **Specificity (Özgüllük)** puanı yüksek olan kural kazanır. Eşitlik durumunda CSS dosyasında **en son yazılan kural** geçerli olur.

\\[\text{Puan Hiyerarşisi: } !important > \text{Inline Style} > \text{ID} > \text{Class / Attribute / Pseudo-class} > \text{Tag / Pseudo-element} > \text{Universal (*)}\\]

| Seçici Örneği | Inline (\\(1000\\)) | ID (\\(100\\)) | Class / Attr / Pseudo (\\(10\\)) | Tag / Pseudo-elem (\\(1\\)) | Specificity Puanı |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `* { }` | 0 | 0 | 0 | 0 | **0-0-0** |
| `li { }` | 0 | 0 | 0 | 1 | **0-0-1** |
| `li + a { }` | 0 | 0 | 0 | 2 | **0-0-2** |
| `.sinif { }` | 0 | 0 | 1 | 0 | **0-1-0** |
| `p.sinif { }` | 0 | 0 | 1 | 1 | **0-1-1** |
| `#id { }` | 0 | 1 | 0 | 0 | **1-0-0** |
| `style="..."` (Inline) | 1 | 0 | 0 | 0 | **Kazanır (\\(1000\\))** |
| `!important` | \\(\infty\\) | \\(\infty\\) | \\(\infty\\) | \\(\infty\\) | **Her zaman ezer!** |

> **Kritik Notlar:**
> * `!important` kullanımı specificity hesaplarını tamamen geçersiz kılar. Kurumsal projelerde `!important` kullanmak **yasaktır**; spesificity savaşlarına girmek yerine seçicileri iyileştirmek gerekir.
> * Modern CSS'te `@layer base, theme, utilities;` direktifi ile kural çakışmaları ve öncelikler katmanlar halinde yönetilebilir.

---

## 3. Box Model (Kutu Modeli) ve Kutu Yönetimi

CSS'teki her HTML elemanı dikdörtgen bir kutu olarak işlenir. Kutu modeli içten dışa 4 ana katmandan oluşur:

1. **Content (İçerik):** Metin veya görsellerin yer aldığı genişlik (`width`) ve yükseklik (`height`) alanı.
2. **Padding (İç Boşluk):** İçerik ile sınır (border) arasındaki boşluk. Tıklama ve dokunma alanını genişletir.
3. **Border (Kenarlık/Sınır):** Kutunun dış çerçevesi.
4. **Margin (Dış Boşluk):** Kutunun diğer elemanlarla arasındaki mesafeyi belirler.

```
+-----------------------------------+
| MARGIN (Dış Boşluk)               |
|  +-----------------------------+  |
|  | BORDER (Kenarlık)           |  |
|  |  +-----------------------+  |  |
|  |  | PADDING (İç Boşluk)   |  |  |
|  |  |  +-----------------+  |  |  |
|  |  |  | CONTENT         |  |  |  |
|  |  |  | (width x height)|  |  |  |
|  |  |  +-----------------+  |  |  |
|  |  +-----------------------+  |  |
|  +-----------------------------+  |
+-----------------------------------+
```

---

### Kutu Boyutlandırma: `content-box` vs `border-box`

* **`box-sizing: content-box` (Varsayılan Sorunlu Yapı):** Verilen `width` değeri yalnızca içeriği kapsar. Kutuya verilen `padding` ve `border` genişliğe **eklenir**, bu da elemanın dışa taşmasına neden olur.
  * *Hesap:* \\(Total\ Width = width + padding\_left + padding\_right + border\_left + border\_right\\)
* **`box-sizing: border-box` (Modern Standart ve Çözüm):** Verilen `width` değerinin içine `padding` ve `border` dahildir. Kutu dışa doğru büyümez.

```css
/* Projelerde Tüm Elemanların Kutu Modelini Sıfırlama */
*, *::before, *::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

---

### Kısayollar ve Metin Taşmasını Engelleme

* **Margin & Padding Kısayolları:**
  * `margin: 10px;` \\(\rightarrow\\) Tüm yönler.
  * `margin: 10px 20px;` \\(\rightarrow\\) Üst-Alt | Sağ-Sol.
  * `margin: 10px 20px 15px;` \\(\rightarrow\\) Üst | Sağ-Sol | Alt.
  * `margin: 5px 10px 15px 20px;` \\(\rightarrow\\) Saat yönü (Üst, Sağ, Alt, Sol).
  * **Önemli Fark:** `margin` negatif değer alabilirken, `padding` **negatif değer alamaz**. `margin: 0 auto;` blog veya konteyner kutularını yatayda ortalar.
* **Metin Taşmasını Engelleme (Truncate Text):** Uzun metinlerin veya IBAN/sipariş numaralarının dışa taşmasını önlemek için 3'lü kural seti uygulanır:
  ```css
  .truncate-text {
    white-space: nowrap;    /* Alt satıra geçmeyi engeller */
    overflow: hidden;       /* Taşanı gizler */
    text-overflow: ellipsis;/* Sığmayan kısmın sonuna üç nokta (...) koyar */
    max-width: 250px;
  }
  ```
* **Ders Ödevi Notu:** Düğmelere veya resimlere `border-radius: 9999px` verilmesinin sebebi tam kapsül (pill) şekli elde etmektir; `%50` verildiğinde elips bozunmaları yaşanabileceği için sabit piksel tercih edilir.

---

## 4. Renkler ve Tipografi

### CSS Renk Tanımlama Formatları

CSS'te renkler farklı formatlarda tanımlanabilir:

* **İsimle:** `color: red;`, `color: cornflowerblue;`.
* **HEX (Onatılı):** `#29ABE2` (6 haneli), `#29ABE2CC` (8 haneli: son 2 hane Opaklık/Alpha), `#09F` (kısaltma).
* **RGB / RGBA:** `rgb(41, 171, 226)` veya saydamlık için `rgba(41, 171, 226, 0.5)` / `rgb(0 0 0 / 50%)`.
* **HSL:** Sezgisel Ton, Doygunluk, Parlaklık formatı: `hsl(200, 76%, 52%)` veya `hsl(200 76% 52% / 0.8)`.
* **OKLCH:** Modern geniş gamut renk uzayı: `oklch(67% 0.18 243)`.
* **CSS Değişkeni:** `color: var(--mavi);`.

---

### Tipografi Özellikleri ve Akışkan Font Boyutlandırma

Google Fonts gibi dış kaynaklar `@import url("...")` ile CSS'e aktarılır.

```css
body {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  font-size: 16px;     /* Temel boyut (1rem = 16px) */
  line-height: 1.6;    /* Satır aralığı */
  color: #333;
}

h1 {
  font-size: 2.5rem;   /* 40px */
  font-weight: 700;    /* Kalınlık */
  letter-spacing: -0.02em; /* Harf arası boşluk */
  text-transform: uppercase; /* Harf dönüştürme */
  text-decoration: underline;/* Altı çizili */
}

p {
  /* clamp(min, ideal, max) — Media query olmadan akışkan (fluid) font boyutu */
  font-size: clamp(14px, 2vw, 18px);
  word-spacing: 0.05em;
  text-align: justify;
}
```

---

## 5. Düzen Sistemleri: Flexbox (1D) vs CSS Grid (2D)

### Flexbox (Tek Yönlü Düzen — 1D)

Flexbox, elemanları tek bir eksen (satır **veya** sütun) üzerinde esnek bir şekilde dizmek için kullanılır.

* **Container Özellikleri:**
  * `display: flex;`: Flex modunu başlatır.
  * `flex-direction`: `row` (sol \\(\rightarrow\\) sağ), `row-reverse`, `column` (üst \\(\rightarrow\\) alt), `column-reverse`.
  * `justify-content` (Ana Eksen Hizalama): `flex-start`, `flex-end`, `center`, `space-between`, `space-around`, `space-evenly`.
  * `align-items` (Çapraz Eksen Hizalama): `stretch`, `flex-start`, `flex-end`, `center`, `baseline`.
  * `flex-wrap`: `nowrap` (tek satıra sıkıştırır), `wrap` (sığmayan elemanı alt satıra kaydırır).
  * `gap`: Elemanlar arasındaki boşluk (ör. `gap: 16px;`).

* **Item (Çocuk Eleman) Özellikleri:**
  * `flex-grow`: Esnek büyüme oranı (`0` varsayılan, `1` boş alanı doldurur).
  * `flex-shrink`: Küçülme oranı (`1` küçülebilir, `0` sabit kalır).
  * `flex-basis`: Başlangıç temel boyutu (ör. `200px`).
  * `flex`: Kısayol kullanımı (`flex: flex-grow flex-shrink flex-basis` \\(\rightarrow\\) `flex: 1 1 auto;` veya `flex: 1;`).
  * `align-self`: Tek bir elemanın çapraz eksendeki hizalamasını ezmesini sağlar.
  * `order`: Elemanların görsel sıralamasını değiştirir.

---

### CSS Grid (İki Yönlü Düzen — 2D)

CSS Grid, aynı anda hem satır hem de sütun aksında çalışan 2 boyutlu bir ızgara sistemidir.

* **Container Özellikleri:**
  * `display: grid;`: Grid modunu başlatır.
  * `grid-template-columns`: Sütun yapılandırması (ör. `grid-template-columns: 200px 1fr 1fr;` veya `repeat(3, 1fr);`).
  * `grid-template-rows`: Satır yapılandırması.
  * `grid-template-areas`: Görsel metin şablonu tanımlama.
  * `gap`, `row-gap`, `column-gap`: Izgara hücreleri arası boşluklar.
  * `place-items: center;`: Hem yatay hem dikeyde içerikleri tek satırda ortalar.

* **Item Özellikleri ve Birimler:**
  * `fr` (Fractional Unit): Izgara içindeki serbest alanın pay oranıdır.
  * `grid-column`: `1 / 3` (1. çizgiden 3. çizgiye kadar kapla) veya `span 2` (2 sütun kapla).
  * `grid-area`: `grid-template-areas` içinde tanımlanan isme bağlanır.

---

### Mülakat ve Teori Soruları (Flexbox & Grid)

1. **Flexbox ile CSS Grid Arasındaki Mimari Fark Nedir ve Ne Zaman Hangisi Seçilmelidir?**
   * **Flexbox 1D (tek boyutlu)**, **Grid 2D (iki boyutlu)** bir sistemdir.
   * Flexbox bir raftaki kitaplar gibidir; elemanlar sıraya dizilir, satır dolunca alta geçer ancak alt satır üst satırdan habersizdir. **İçerik odaklıdır**.
   * Grid ise Excel tablosu veya satranç tahtası gibidir; satır ve sütun aynı anda planlanır. **Yerleşim (iskelet) odaklıdır**.
   * Menü çubuğu, buton grupları veya bir kartın iç öğeleri için **Flexbox**; sayfa genel iskeleti, kart galerisi ve dashboard ekranları için **Grid** seçilmelidir. Pratikte ana iskelet Grid ile kurulup kart içleri Flexbox ile düzenlenir.

2. **CSS Grid'deki `fr` Birimi Neden Yüzde (%) Ölçüsüne Göre Daha Güvenilirdir?**
   * `%` hesabı üst kutunun toplam genişliğini baz alır ancak elemanlar arasındaki `gap` (boşluk) değerini hesaba katmaz. Örneğin 3 sütuna `%33.3` verip aralarına `20px` boşluk koyarsanız toplam genişlik `%100 + 40px` olur ve **sayfa taşar**.
   * `fr` birimi ise tarayıcı önce toplam `gap` boşluklarını düşer, **kalan net alanı** belirtilen oranlara göre paylaştırır. Taşma riski yaşanmaz.

3. **`auto-fit` ve `minmax()` Birleşimi Responsive Tasarımda Nasıl Çalışır?**
   * `grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));` ifadesinde:
     `minmax(250px, 1fr)` sütunun en az `250px`, en çok boş kalan eşit pay kadar olacağını söyler. `auto-fit` ise bu sığdırmaya göre otomatik sütun açar.
   * Ekran \\(1000px\\) iken 4 sütun, \\(500px\\) iken 2 sütun, \\(300px\\) iken 1 sütun kendiliğinden oluşur; **medya sorgusu (`@media`) yazma ihtiyacını ortadan kaldırır**. Boş kalan sütun alanları otomatik kapatılır.

4. **`grid-template-areas` Özelliğinin Kurumsal Avantajı Nedir?**
   * Sayfa düzeninin kod içinde neredeyse bir çizim gibi okunmasını sağlar:
     ```css
     grid-template-areas:
       "header  header"
       "sidebar main"
       "footer  footer";
     ```
   * Projeye sonradan katılan geliştiriciler düzeni anında kavrar (bakım kolaylığı).
   * HTML yapısının sırasına bağımlı değildir; mobil ekrana geçildiğinde HTML değiştirilmeden sadece bu alan haritası değiştirilerek yerleşim güncellenir.

---

## 6. Konumlandırma (Position) ve Görünürlük (Display)

### Position (Konumlandırma) Değerleri

`position` özelliği, elemanın sayfa akışındaki yerini ve referans noktasını belirler.

| Değer | Sayfa Akışından Kopar mı? | Kullanım Alanı ve Referans Noktası |
| :--- | :---: | :--- |
| **`static`** | **Hayır** | Varsayılan değerdir. Normal HTML akışına uyar. `top`, `left`, `z-index` **çalışmaz**. |
| **`relative`** | **Hayır** | Eleman kendi normal konumuna göre `top`, `left` vb. ile kaydırılır. İçindeki `absolute` elemanlara **referans noktası** oluşturur. |
| **`absolute`** | **Evet (Kopar)** | Normal akıştan çıkar. Kendine en yakın `position` verilmiş (`relative`, `absolute`, `fixed`) ebeveynine göre konumlanır. |
| **`fixed`** | **Evet (Kopar)** | Normal akıştan çıkar. Doğrudan tarayıcı penceresine (viewport) sabitlenir. Sayfa kaysa da yeri değişmez (ör. mobil alt menü, sabit navbar). |
| **`sticky`** | **Kısmen** | Normal kayar; belirlenen kaydırma eşiğine (`top: 0`) ulaştığında sayfaya yapışır. |

---

### Z-Index Hiyerarşisi ve Önemli Kurallar

* `z-index` özelliği elemanların üst üste binme sırasını belirler.
* **Kural 1:** `z-index` **yalnızca** `position` değeri `static` olmayan (`relative`, `absolute`, `fixed`, `sticky`) elemanlarda çalışır.
* **Kural 2 (Ebeveyn Sınırı):** Bir üst ebeveynin `z-index` değeri `1` ise, onun içindeki alt elemanın `z-index` değerini `99999` yapsanız dahi, yan ebeveynin `z-index: 2` değerine sahip elemanının **üstüne çıkamaz**. Alt eleman ebeveyninin katman sınırına takılır.

---

### Display (Görünürlük) Değerleri

* `block`: Bütün satır genişliğini kaplar, alttan yeni satır başlatır (ör. `div`, `p`).
* `inline`: Yalnızca içeriği kadar yer kaplar, yan yana dizilir. `width` ve `height` **almaz** (ör. `span`, `a`).
* `inline-block`: Yan yana dizilir **ama** `width` ve `height` değerlerini kabul eder (ör. `img`, `button`).
* `flex` / `grid`: Elemanı esnek kapsayıcıya çevirir.
* `none`: Elemanı tamamen gizler; **sayfadaki kapladığı alan da yok olur** (`visibility: hidden` alanı korur ama içeriği gizler).
* `contents`: Kapsayıcı kutuyu siler, çocuk elemanları bir üst seviyeye taşır.

---

## 7. Geçişler (Transitions), Dönüşümler (Transform) ve Animasyonlar

### Transition ve Transform Özellikleri

* **Transition (Yumuşak Geçiş):** Bir özelliğin değişimini zamana yayarak akıcı hale getirir.
  * *Söz Dizimi:* `transition: [özellik] [süre] [timing-function] [gecikme];`
  * *Örnek:* `transition: background 0.3s ease, transform 0.2s ease-out;`
  * Timing Fonksiyonları: `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier(...)`.
* **Transform (Dönüşüm):** Elemanı döndürme, ölçekleme veya taşıma işlemleridir.
  * `transform: translateX(20px) translateY(-10px);`
  * `transform: rotate(45deg);` (döndürme)
  * `transform: scale(1.1);` (boyutu %110 yapma)
  * `transform: translate(-50%, -50%);` (kendi boyutunun yarısı kadar geriye kaydırıp tam merkeze oturtma).

---

### `@keyframes` ve Kesintisiz Animasyonlar

```css
/* Animasyon Adımlarının Tanımlanması */
@keyframes kaydir {
  0%   { transform: translateX(-100%); opacity: 0; }
  60%  { transform: translateX(10%); }
  100% { transform: translateX(0); opacity: 1; }
}

.kart {
  /* Kurallar */
  animation-name: kaydir;
  animation-duration: 0.5s;
  animation-timing-function: ease;
  animation-iteration-count: infinite; /* Sonsuz döngü */
  animation-direction: alternate;
  animation-fill-mode: forwards;
  /* Kısayol: */
  animation: kaydir 0.5s ease infinite;
}
```

> **Mülakat Soru & Cevabı (Kesintisiz Animasyon):** Bir CSS animasyonunun sonsuza kadar durmadan çalışması için `animation-iteration-count: infinite;` kullanılır. Animasyonun başa dönerken sıçrama (jump) yapmaması için `@keyframes` içindeki `%0` ve `%100` durumlarının görsel açıdan **aynı karede** eşitlenmesi gerekir.

---

### Animasyon Performansı ve GPU Hızlandırma

> **Kritik Mülakat Sorusu:** Animasyon yaparken neden `margin-top`, `left`, `top`, `width` yerine `transform` ve `opacity` tercih edilmelidir?
>
> * Tarayıcı ekrandaki görseli çizerken 3 ana aşamadan geçer:
>   1. **Layout (Düzen):** Elemanların konum ve boyutlarının hesaplanması.
>   2. **Paint (Boyama):** Piksel bazlı renk ve arka planın çizilmesi.
>   3. **Composite (Birleştirme):** Katmanların ekran kartı üzerinde üst üste koyulması.
> * `top`, `left`, `width`, `margin` değişimleri en pahalı aşama olan **Layout** aşamasını tetikler. Bir eleman kaydığında etrafındaki tüm elemanların konumu baştan hesaplanır.
> * `transform` ve `opacity` ise doğrudan en son aşama olan **Composite** katmanında çalışır. Donanım ivmelenmesi (GPU) kullandığı için animasyonlar saniyede **60 FPS** akıcılığında kalır ve mobil cihazların pil tüketimini düşürür.

---

## 8. Responsive (Duyarlı) Tasarım ve Modern Teknikler

### Mobile-First vs Desktop-First Mimarisi

* **Mobile-First (`min-width` — Önerilen Yaklaşım):**
  * Kod yazımına en küçük ekran (telefon) stil kurallarıyla başlanır.
  * Ekran genişledikçe `@media (min-width: 768px)` sorgularıyla yeni özellikler eklenir.
  * *Avantajı:* Telefonlar sadece kendi ihtiyaç duydukları sade kodu yükler, sayfa hızlı açılır. Günümüz web trafiğinin çoğunluğu mobilden geldiği için öncelik mobildedir.
* **Desktop-First (`max-width`):**
  * Kod yazımına masaüstü boyutlarıyla başlanır, ekran küçüldükçe stiller ezilerek küçültülür. Kod çöpü ve performans kaybı oluşturur.

---

### Media Query Söz Dizimi ve Özel Sorgular

```css
/* Mobile-First Standart Breakpoint Yapısı */

/* Mobil (Varsayılan Stiller < 768px) */
.kart { width: 100%; }

/* Tablet (>= 768px) */
@media (min-width: 768px) {
  .kart { width: 50%; }
}

/* Masaüstü (>= 1024px) */
@media (min-width: 1024px) {
  .kart { width: 33.33%; }
}

/* Diğer Özel Sorgular */
@media print { /* Yazıcı çıktısı için */ }
@media (prefers-color-scheme: dark) {
  body { background: #0f172a; color: white; } /* Karanlık Mod */
}
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; } /* Harekete duyarlı kullanıcılar için animasyon kapatma */
}
```

---

### Modern Responsive Birimleri ve Container Queries

* **Viewport Birimleri:**
  * `vw` / `vh`: Viewport genişlik ve yüksekliğinin `%1`'i.
  * `svh` / `dvh`: Mobil tarayıcılarda adres çubuğunun açılıp kapanma durumuna uyum sağlayan akıllı yükseklik birimleri.
* **`@container` (Container Query):** Stilleri ekran (viewport) genişliğine göre değil, elemanın içinde bulunduğu **kapsayıcı kutunun** genişliğine göre değiştirir.
  ```css
  @container (min-width: 400px) {
    .kart { display: flex; }
  }
  ```

---

## 9. CSS Değişkenleri, Modern Özellikler ve CSS Mimarileri

### CSS Custom Properties (Değişkenler) ve `calc()`

```css
/* Değişken Tanımlama (Kök dizinde) */
:root {
  --renk-birincil: #1565C0;
  --renk-ikincil: #29ABE2;
  --bosluk-md: 16px;
  --yaricap: 8px;
}

.buton {
  background: var(--renk-birincil);
  padding: var(--bosluk-md);
  border-radius: var(--yaricap);
}

/* calc() Hesaplama Fonksiyonu */
.icerik {
  width: calc(100% - 48px);
  height: calc(100vh - 80px); /* Fixed Navbar yüksekliğini düşme */
}
```

---

### Sass, BEM Metodolojisi ve CSS Mimarileri

* **Sass (CSS Ön İşlemcisi):**
  * Değişken tanımlama (`$mavi: #1565C0;`).
  * Yeniden kullanılabilir kod blokları (`@mixin` ve `@include`).
  * Yuvalama (Nesting) ve `@each` döngüleri.

* **BEM Metodolojisi (Block - Element - Modifier):**
  * **Block:** Bağımsız bileşen (ör. `.kart`).
  * **Element (`__`):** Bloğun bağımsız kullanılamayan iç parçası (ör. `.kart__baslik`, `.kart__buton`).
  * **Modifier (`--`):** Bloğun veya elemanın durum/görünüm varyantı (ör. `.kart--buyuk`, `.kart__buton--disabled`).

```html
<!-- BEM Kullanım Örneği -->
<div class="kart kart--buyuk">
  <h2 class="kart__baslik">Başlık</h2>
  <button class="kart__buton kart__buton--disabled">Buton</button>
</div>
```

---

## 10. Çerçeve ve Mobil Teknolojiler Entegrasyonu (Flutter & React Native)

### Mülakat Soru 9: Flutter'da CSS Grid ve Flexbox Karşılıkları

* **Flexbox Karşılığı:** Flutter'da `Row` ve `Column` widget'larıdır. Esnek paylandırma için `Expanded` ve `Flexible`, satır dolduğunda alta kaydırmak için `Wrap` kullanılır. `MainAxisAlignment` \\(\rightarrow\\) `justify-content`, `CrossAxisAlignment` \\(\rightarrow\\) `align-items` karşılığıdır.
* **CSS Grid Karşılığı:** `GridView`, `GridView.count` ve `GridView.extent` yapılarıdır. `SliverGridDelegateWithMaxCrossAxisExtent` mantığı, CSS Grid'deki `auto-fit` + `minmax()` ikilisine en yakın yapılandırmadır.

---

### Mülakat Soru 10: React Native'de CSS Grid Kullanımı ve 3 Sütunlu Izgara

* Standart React Native projelerinde tarayıcı bulunmadığı için **CSS Grid doğrudan kullanılamaz**. Düzen motoru (Yoga) **Flexbox** mantığıyla çalışır ve varsayılan yön dikeydir (`column`).
* **3 Sütunlu Izgara Oluşturmak İçin 3 Yöntem:**
  1. `FlatList` bileşenine `numColumns={3}` parametresi vermek.
  2. Kapsayıcı `View` içine `flexDirection: "row"` ve `flexWrap: "wrap"` yazıp iç elemanlara `width: "33.3%"` vermek.
  3. `useWindowDimensions` kancası (hook) ile ekran genişliğini okuyup sütun genişliğini dinamik hesaplamak.

---

## 11. CSS Hızlı Başvuru (Cheat Sheet) & Ders Ekleri

### Hızlı Özet Tablosu

* **Seçiciler:** `*` (Evrensel), `.cls` (Sınıf), `#id` (ID), `a:hover` (Sözde sınıf), `p::before` (Sözde eleman), `div > p` (Doğrudan çocuk), `[type=email]` (Nitelik).
* **Box Model:** `margin` (Dış boşluk - negatif olabilir), `padding` (İç boşluk - negatif olamaz), `box-sizing: border-box` (Tavsiye edilen standart).
* **Position:** `relative` (Akışta ofset), `absolute` (En yakın relative ebeveyne sabit), `fixed` (Viewport'a sabit), `sticky` (Kaydırınca yapışan).
* **Layout:** `display: flex` (1D esnek), `display: grid` (2D ızgara), `fr` (Kesir payı birimi).

---

### Ek Kod Görseli Notu (Ders Dışı Java Birim Testi Kaydı)

Kaynak görselleri arasında yer alan Java kodu (JUnit birim testi) referans olarak aşağıda kaydedilmiştir:

```java
public void paraGonder(int amount) {
    if (balance < amount) {
        throw new IllegalArgumentException("Bakiye yetersiz");
    }
    if (amount <= 0) {
        throw new IllegalArgumentException("Withdraw amount must be greater than zero");
    }
    balance -= amount;
}

@Test
void paraGonder_BasariliIslem_BakiyeDusmeli() {
    account.paraGonder(40);
}
```

---





 **Flexbox** düzeni ve temiz bir **CSS sıfırlama (reset)** mantığı

Aşağıda, koddaki tüm CSS kurallarını blok blok, her bir özelliğin **ne anlama geldiğini** ve **ekranda ne işe yaradığını** detaylıca açıklıyorum:

---

### 1. Evrensel Sıfırlama Kuralı (Reset & Box Model)

```css
*,
*::before,
*::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
```

* **`*`, `*::before`, `*::after` (Seçiciler):** Sayfadaki **istisnasız tüm HTML elemanlarını** ve onların öncesine/sonrasına eklenen sözde elemanları (pseudo-elements) seçer.
* **`box-sizing: border-box;`**
  * **Anlamı:** Kutu modelini değiştirir. Kutuya verilen `padding` (iç boşluk) ve `border` (kenarlık) değerlerini genişliğe (`width`) dahil eder.
  * **Ekranda Ne İşe Yarar?:** Elemanlara iç boşluk veya kenarlık verdiğinde kutunun dışa doğru büyüyüp düzeni ve ekranı bozmasını engeller.
* **`margin: 0;` & `padding: 0;`**
  * **Anlamı:** Tüm elemanların varsayılan dış ve iç boşluklarını sıfırlar.
  * **Ekranda Ne İşe Yarar?:** Farklı tarayıcıların (Chrome, Safari, Firefox vb.) `<h2>`, `<p>`, `<body>` gibi etiketlere kendi kafasına göre verdiği tutarsız boşlukları kaldırır. Sayfayı tertemiz bir tuval haline getirir.

---

### 2. Filtre Kapsayıcısı (`.chip-container`)

```css
.chip-container {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin-bottom: 30px;
}
```

* **`display: flex;`**
  * **Anlamı:** Kapsayıcıyı Flexbox moduna alır.
  * **Ekranda Ne İşe Yarar?:** İçindeki tüm `.chip` butonlarını otomatik olarak **yan yana** dizer.
* **`flex-wrap: wrap;`**
  * **Anlamı:** Esnek elemanların satıra sığmadığında alt satıra geçmesine izin verir.
  * **Ekranda Ne İşe Yarar?:** Mobil uyumluluk (responsive) sağlar. Ekran daraldığında sığmayan butonlar (örneğin "Oyun Konsolu", "Aksesuar") kırılıp bir alt satıra düzgünce kayar.
* **`gap: 10px;`**
  * **Anlamı:** Flex elemanlarının arasına dikey ve yatay boşluk koyar.
  * **Ekranda Ne İşe Yarar?:** Butonların birbirine yapışmasını önler, aralarına sabit **10 piksellik** estetik bir mesafe koyar.
* **`margin-bottom: 30px;`**
  * **Anlamı:** Kutunun alt tarafına dış boşluk ekler.
  * **Ekranda Ne İşe Yarar?:** Bu bölüm ile altındaki diğer içerik (`<h2>` başlığı) arasında **30 piksellik** bir mesafe bırakır.

---

### 3. Filtre Etiketleri / Butonları (`.chip`)

```css
.chip {
    background: white;
    padding: 8px 16px;
    border-radius: 20px;
    border: 1px solid #cbd5e1;
    font-size: 14px;
    font-weight: 500;
    color: #334115;
}
```

* **`background: white;`** \\(\rightarrow\\) Arka plan rengini düz beyaz yapar.
* **`padding: 8px 16px;`** \\(\rightarrow\\) Kutu içine dikeyde **8px**, yatayda **16px** iç boşluk verir. Metnin çerçevenden nefes almasını sağlar.
* **`border-radius: 20px;`** \\(\rightarrow\\) Köşeleri **20 piksel** ovalleştirir. Kutuyu tam bir **kapsül (pill)** şekline sokar.
* **`border: 1px solid #cbd5e1;`** \\(\rightarrow\\) Etrafına 1 piksel kalınlığında, düz çizgi şeklinde açık gri bir çerçeve çizer.
* **`font-size: 14px;`** \\(\rightarrow\\) Yazı boyutunu 14 piksel yapar.
* **`font-weight: 500;`** \\(\rightarrow\\) Yazıyı hafif kalın (medium) yapar.
* **`color: #334115;`** \\(\rightarrow\\) Yazı rengini koyu zeytin/yeşilimsi bir tona ayarlar.
* **Ekranda Ne İşe Yarar?:** "Akıllı Telefon", "Bilgisayar" gibi düz metinleri modern, şık ve tıklanabilir hissi veren profesyonel birer **etiket butonuna (chip)** dönüştürür.

---

### 4. Navigasyon / Kart Başlığı (`.card-header`)

```css
.card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: white;
    padding: 16px 20px;
    border-radius: 12px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}
```

* **`display: flex;`** \\(\rightarrow\\) Sol taraftaki metin grubu (`<div>`) ile sağ taraftaki "Düzenle" butonunu yan yana getirir.
* **`justify-content: space-between;`**
  * **Anlamı:** Elemanları ana eksende iki uç tarafa iter.
  * **Ekranda Ne İşe Yarar?:** Kullanıcı profil bilgilerini **en sola**, "Düzenle" butonunu **en sağa** yapıştırır; aradaki tüm boşluğu otomatik olarak doldurur.
* **`align-items: center;`**
  * **Anlamı:** Elemanları dikey eksende ortalar.
  * **Ekranda Ne İşe Yarar?:** Yükseklikleri farklı olan metin bloğu ile butonu dikeyde tam olarak aynı hizaya getirir.
* **`background: white;`** \\(\rightarrow\\) Kartın arka planını beyaz yapar.
* **`padding: 16px 20px;`** \\(\rightarrow\\) Kartın içine üst-alttan 16px, sağ-soldan 20px iç boşluk koyar.
* **`border-radius: 12px;`** \\(\rightarrow\\) Kartın 4 köşesini 12 piksel yuvarlatır.
* **`box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);`** \\(\rightarrow\\) Kartın altına hafif, gözü yormayan yumuşak bir gölge ekler (Y ekseninde 2px aşağıda, 8px bulanıklıkta, %5 opaklıkta siyah).
* **Ekranda Ne İşe Yarar?:** Mobil uygulamalarda ve web sitelerinde sıkça gördüğümüz, havada süzülen şık bir profil/navigasyon kartı oluşturur.

> ⚠️ **Küçük Bir Kod Düzeltme İpucu:** 
> HTML kodunda `<div class="card-reader">` yazılmış. CSS dosyasında ise `.card-header` tanımlanmış. Sınıf adları eşleşmediği için bu stil şu an kartınıza yansımayacaktır. HTML'deki sınıf adını `class="card-header"` olarak güncellerseniz stil hemen aktif olacaktır!

---

### 5. HTML İçindeki Satır İçi (Inline) Stiller

HTML etiketlerinin içine yazılan `style="..."` kodları:

1. **`h3` etiketi (`style="font-size: 16px;"`):**
   * Metin boyutunu 16 piksel yaparak başlığı belirginleştirir.
2. **`p` etiketi (`style="color: #64748b; font-size: 13px;"`):**
   * Metin rengini silik bir gri-mavi (`#64748b`) ve boyutunu 13 piksel yaparak ikincil (daha az önemli) bilgi olduğunu gösterir.
3. **`button` etiketi (`style="background: #4f46e5; color: white; border: none; padding: 8px 14px; border-radius: 8px;"`):**
   * **`background: #4f46e5;`** \\(\rightarrow\\) Buton arka planını mor/mavi (indigo) yapar.
   * **`color: white;`** \\(\rightarrow\\) Buton üzerindeki "Düzenle" yazısını beyaz yapar.
   * **`border: none;`** \\(\rightarrow\\) Tarayıcının siyah kaba buton kenarlığını kaldırır.
   * **`padding: 8px 14px;`** \\(\rightarrow\\) Buton metninin etrafına iç boşluk verir.
   * **`border-radius: 8px;`** \\(\rightarrow\\) Butonun köşelerini 8 piksel yuvarlatır.

---



Bu kod örneğin, ders notlarımızın **3. Bölümünde (Box Model ve Kutu Yönetimi)** detaylandırdığımız iki kritik konuyu harika bir şekilde uygulamalı olarak gösteriyor: **`content-box` ile `border-box` arasındaki devasa fark** ve **mobil ekranlarda metin taşmasını önleme (truncate text) tekniği**.





---

### 1. Global Reset (Evrensel Sıfırlama Kuralı)

```css
*,
*::before,
*::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}
```
* Yorum satırında da belirtildiği gibi her modern web projesinin **1. kuralıdır**. Sayfadaki tüm elemanların varsayılan dış/iç boşluklarını sıfırlar ve varsayılan kutu modelini `border-box` olarak ayarlar.

---

### 2. Sayfa Gövdesi (`body`)

```css
body {
    font-family: 'Times New Roman', Times, serif;
    padding: 20px;
    background-color: #f8fafc;
}
```
* **`font-family: 'Times New Roman', ...;`** \\(\rightarrow\\) Sayfadaki tüm yazılara tırnaklı (serif) klasik font ailesini uygular.
* **`padding: 20px;`** \\(\rightarrow\\) Sayfa içeriğinin cihaz ekranının sıfır noktasına yapışmasını engeller; tüm yönlerden **20 piksellik** bir iç nefes alma alanı bırakır.
* **`background-color: #f8fafc;`** \\(\rightarrow\\) Arka planı gözü yormayan, modern ve çok açık gri/mavi bir tona boyar.

---

### 3. Kapsayıcı Dış Kutu (`.box-container`)

```css
.box-container {
    width: 100%;
    max-width: 400px;
    margin: 0 auto;
}
```
* **`width: 100%;`** \\(\rightarrow\\) Küçük ekranlarda (örneğin mobilde) kutunun ekran genişliğinin tamamını kaplamasını sağlar.
* **`max-width: 400px;`** \\(\rightarrow\\) Ekran ne kadar genişlerse genişlesin, kutunun genişliğinin **400 pikseli geçmesini engeller**.
* **`margin: 0 auto;`** \\(\rightarrow\\) Üstten ve alttan `0` boşluk bırakırken, sağ ve soldan otomatik (`auto`) boşluk bırakarak kutuyu ekranın **tam ortasına** hizalar.

---

### 4. Taşma Problemini Gösteren Kutu (`.broken-box`)

```css
.broken-box {
    box-sizing: content-box;
    width: 100%;
    padding: 24px;
    border: 6px solid #ef4444;
    background-color: #fee2e2;
    margin-bottom: 30px;
}
```
* **`box-sizing: content-box;`** \\(\rightarrow\\) Global reset'teki `border-box` kuralını ezerek elemanı tarayıcıların varsayılan **sorunlu kutu modeline** döndürür.
* **`width: 100%;` + `padding: 24px;` + `border: 6px solid #ef4444;`**
  * **Kritik Matematik Hesabı:** `content-box` modelinde verilen %100 genişliğe (400px) ek olarak; **sağ-sol padding (24px + 24px = 48px)** ve **sağ-sol kenarlık (6px + 6px = 12px)** **dışarı doğru eklenir**.
  * **Kutunun Toplam Dış Genişliği:** \\(400px + 48px + 12px = \mathbf{460px}\\) olur!
* **Ekranda Ne İş Yarar / Ne Yapar?:** Kutu, içinde bulunduğu 400px'lik ana kapsayıcıdan **60 piksel dışarı taşar**. Ekranda sağa doğru taşan kaba, açık kırmızı arka planlı ve kırmızı çerçeveli hatalı bir görünüm oluşturur.

---

### 5. Düzeltilmiş Kurtarıcı Kutu (`.fixed-box`)

```css
.fixed-box {
    box-sizing: border-box;
    width: 100%;
    padding: 24px;
    border: 6px solid #10b981;
    background-color: #d1fae5;
    margin-bottom: 12px;
}
```
* **`box-sizing: border-box;`** \\(\rightarrow\\) Kutu modelini güvenli moda sokar.
* **`width: 100%;` + `padding: 24px;` + `border: 6px solid #10b981;`**
  * **Kritik Matematik Hesabı:** `border-box` sayesinde 24px iç boşluk ve 6px yeşil kenarlık %100'lük (400px) genişliğin **içinde eritilir**. İçerik alanı kendiliğinden \\(400px - 60px = \mathbf{340px}\\) alanına çekilir.
* **Ekranda Ne İşe Yarar?:** Kutu dışa doğru **hiç büyümez**. Yeşil çerçevesi ve tatlı yeşil arka planıyla tam 400px sınırında, mobil uyumlu ve hizanı bozmayan kusursuz bir görünüm sunar.

---

### 6. Metin Taşmasını Engelleme (`.truncat-text`)

```css
.truncat-text {
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    max-width: 250px;
    background: white;
    padding: 8px;
    border-radius: 6px;
    margin-top: 12px;
    border: 1px solid #cbd5e1;
}
```

* **Metin Sıkıştırmanın Altın Kural Üçlüsü:**
  1. **`white-space: nowrap;`** \\(\rightarrow\\) Metnin alt satıra geçmesini engeller, tek satırda kalmaya zorlar.
  2. **`overflow: hidden;`** \\(\rightarrow\\) 250 piksel sınırından dışarı taşan metin kısmını görünmez yapar (gizler).
  3. **`text-overflow: ellipsis;`** \\(\rightarrow\\) Sığmayıp gizlenen kısmın sonuna otomatik olarak **üç nokta (...)** koyar.
* **`max-width: 250px;`** \\(\rightarrow\\) Metin kutusuna maksimum 250 piksel genişlik sınırı koyar.
* **`background: white;` & `padding: 8px;` & `border-radius: 6px;`** \\(\rightarrow\\) Beyaz arka plan, 8px iç boşluk ve 6px yuvarlatılmış köşeler verir.
* **Ekranda Ne İşe Yarar?:** HTML'deki çok uzun `Lorem ipsum...` paragrafını ekrandan taşırmaz; şık bir şekilde `Lorem ipsum dolor sit amet...` olarak 250px içine sığdırır. Kullanıcı fare ile üzerine geldiğinde HTML'deki `title="..."` sayesinde metnin tamamını ipucu baloncuğunda okuyabilir.

---

> 💡 **Küçük Bir Kod İpucu:** Sınıf adını `.truncat-text` yerine standart olan `.truncate-text` şeklinde yazmak projedeki okunabilirliği artıracaktır.



Bu yeni kod bloğunda, daha önce açıkladığımız temel kurallardan (Reset, temel Flexbox, basit gölge ve yuvarlatmalar) farklı olarak **modern web tasarımının ileri seviye teknikleri** (CSS Değişkenleri, Cam Efekti, Renk Geçişleri, İntrakratif Hover Animasyonları ve Sticky Konumlandırma) yer alıyor.

Önceki açıklamalarda yer almayan tüm **yeni CSS kurallarını**, ne anlama geldiklerini ve ekranda ne işe yaradıklarını aşağıda bulabilirsin:

---

### 1. CSS Değişkenleri / Custom Properties (`:root` ve `var()`)

```css
:root {
    --primary: #4338ca;
    --primary-dark: #312e81;
    --accent: #10b981;
    --bg: #0f172a;
    --surface: #1e293b;
    --surface-light: #334155;
    --text: #f8fafc;
    --text-muted: #94a3b8;
}
```

* **`:root` (Kök Dizin Seçicisi):** Bütün HTML dokümanını temsil eden en üst seviye seçicidir. Değişkenlerin tüm CSS dosyası içinde geçerli (global) olmasını sağlar.
* **`--degisken-adi`:** CSS'te değişken tanımlama söz dizimidir. Projenin renk paletini tek bir merkezde toplar.
* **`var(--degisken-adi)` Kullanımı:** İlgili rengi çağırmak için kullanılır (ör. `background-color: var(--bg);`).
* **Ekranda Ne İşe Yarar?:** İleride projenin temasını (örneğin karanlık moddan aydınlık moda) değiştirmek istediğinde yüzlerce satır kodu değiştirmek yerine sadece `:root` içindeki renk kodlarını değiştirerek tüm uygulamanın renklerini anında güncellemeni sağlar.

---

### 2. Viewport Yüksekliği ve Mobil Kasa Yapısı (`body`, `.phone-container`)

* **`min-height: 100vh;` (`body` içinde):**
  * **Anlamı:** `vh` (Viewport Height), ekran yüksekliğinin yüzde biridir (`100vh` = ekran yüksekliğinin %100'ü).
  * **Ekranda Ne İşe Yarar?:** Sayfanın en az kullanıcının ekran boyutu kadar yüksek olmasını sağlar. İçerik az olsa bile arka planın yarım kalmasını engeller.
* **`display: flex; flex-direction: column;` (`.phone-container` içinde):**
  * **Anlamı:** Kapsayıcıyı dikey flex moduna alır (`column`).
  * **Ekranda Ne İşe Yarar?:** İçindeki elemanları (Üst bar, Bakiye kartı, Hızlı butonlar, İşlem geçmişi) yukarıdan aşağıya doğru bir mobil uygulama akışı şeklinde alt alta dizer.
* **`overflow: hidden;` (`.phone-container` içinde):**
  * **Anlamı:** Kutunun 28 piksellik yuvarlatılmış köşelerinden dışarı taşan tüm içerikleri otomatik olarak keser.
  * **Ekranda Ne İşe Yarar?:** Üst bar veya alt elemanların dik açılı köşelerinin mobil çerçevenin dışına sızmasını ve estetiği bozmasını önler.

---

### 3. Yapışkan Üst Bar, Z-Index ve Cam Efekti (`.top-bar`)

```css
.top-bar {
    position: sticky;
    top: 0;
    z-index: 50;
    background: rgba(30, 41, 59, 0.9);
    backdrop-filter: blur(10px);
}
```

* **`position: sticky; top: 0;`**
  * **Anlamı:** Elemanı akışta tutar ancak sayfa aşağı kaydırıldığında ekranın en üstüne (`top: 0`) ulaştığı anda orada **yapışıp sabit kalmasını** sağlar.
  * **Ekranda Ne İşe Yarar?:** Kullanıcı geçmiş işlemleri aşağı doğru kaydırarak incelerken üstteki profil ve bildirim alanının ekrandan kaybolmayıp her zaman görünür kalmasını sağlar.
* **`z-index: 50;`**
  * **Anlamı:** Katman sırasını belirler.
  * **Ekranda Ne İşe Yarar?:** Sayfa kaydırıldığında alttaki kartların ve metinlerin üst barın **arkasından geçmesini**, üst barın daima en üstte görünmesini sağlar.
* **`background: rgba(30, 41, 59, 0.9);`**
  * **Anlamı:** `0.9` değeri sayesinde arka plana %90 opaklık (%10 hafif şeffaflık) verir.
* **`backdrop-filter: blur(10px);` (Bulanık Cam Efekti / Frosted Glass):**
  * **Anlamı:** Bu kutunun **arkasında kalan** içerikleri 10 piksel bulanıklaştırır.
  * **Ekranda Ne İşe Yarar?:** iOS ve modern arayüzlerde gördüğümüz, arkadaki yazılar kaydıkça üst barın altında buğulu/buzlu bir cam varmış gibi hissettiren premium görünümü oluşturur.

---

### 4. Tam Daire Profil İkonu (`.avatar`)

```css
.avatar {
    width: 40px;
    height: 40px;
    border-radius: 50%;
}
```

* **`border-radius: 50%;`**
  * **Anlamı:** Genişliği ve yüksekliği eşit olan (`40px x 40px`) bir kutunun köşelerini %50 oranında bükerek **kusursuz bir daire** elde etmeyi sağlar.
  * **Ekranda Ne İşe Yarar?:** Kullanıcı profil baş harfini veya fotoğrafını dairesel bir profil ikonuna dönüştürür.

---

### 5. Renk Geçişi (Gradient) ve Mutlak Rozet Konumu (`.balance-card`, `.card-chip-badge`)

```css
.balance-card {
    background: linear-gradient(135deg, var(--primary), var(--primary-dark));
    position: relative;
}

.card-chip-badge {
    position: absolute;
    top: 20px;
    right: 20px;
    letter-spacing: 1px;
}
```

* **`background: linear-gradient(135deg, ...);`**
  * **Anlamı:** Çaprazlama (135 derece açıyla) bir renkten diğer renge yumuşak bir renk geçişi oluşturur.
  * **Ekranda Ne İşe Yarar?:** Bakiye kartına koyu mor/mavi tonlarında estetik ve derinlikli bir kredi kartı görünümü kazandırır.
* **`position: relative;` (Ebeveyn) & `position: absolute;` (Çocuk):**
  * **Anlamı:** `.card-chip-badge` rozetini normal sayfa akışından çıkarır ve `position: relative` verilmiş olan `.balance-card` kutusunu kendisine referans alır.
  * **Ekranda Ne İşe Yarar?:** Çip/rozet görselini kartın içerik akışından bağımsız olarak **tam sağ üst köşeden 20px içeriye** sabit bir noktaya çiviler.
* **`letter-spacing: 1px;`**
  * **Anlamı:** Harflerin arasındaki mesafeyi 1 piksel açar. Rozet üzerindeki küçük metnin okunabilirliğini artırır.

---

### 6. İnteraktif Butonlar ve Hover Animasyonu (`.quick-actions`, `.icon-circle`, `:hover`, `transform`)

```css
.quick-actions {
    justify-content: space-around;
}

.icon-circle {
    transition: all 0.2s ease;
}

.action-btn:hover .icon-circle {
    background: var(--primary);
    transform: translateY(-3px);
}
```

* **`justify-content: space-around;`**
  * **Anlamı:** Butonları yatayda eşit aralıklarla ve kenarlarda da dengeli boşluk bırakacak şekilde dağıtır.
* **`cursor: pointer;` (`.action-btn` içinde):**
  * **Anlamı:** Fare ile butonun üzerine gelindiğinde ok simgesini **tıklama el işaretine** çevirir.
* **`transition: all 0.2s ease;`**
  * **Anlamı:** Stilde bir değişiklik olduğunda (renk veya konum gibi) bu değişimi pat diye değil, **0.2 saniyelik** tatlı bir ivmeyle akıcı hale getirir.
* **`.action-btn:hover .icon-circle` (İlişkili Hover Seçicisi):**
  * **Anlamı:** Fare `.action-btn` butonunun üzerine geldiğinde (`:hover`), butonun içindeki `.icon-circle` dairesini hedefler.
* **`transform: translateY(-3px);`**
  * **Anlamı:** Elemanı dikey eksende (Y ekseni) **3 piksel yukarı** kaydırır.
  * **Ekranda Ne İşe Yarar?:** Kullanıcı hızlı işlem butonlarından birinin (Para Gönder, Yükle vb.) üzerine geldiğinde, buton dairesinin rengi morlaşır ve ikon hafifçe yukarı zıplayarak kullanıcıya "tıklanabilir" mikro-etkileşim hissi verir.


  Bu kod bloğu, modern mobil arayüzlerde **Position (Konumlandırma)** ve **Z-Index (Katmanlama)** hiyerarşisinin nasıl kurulduğunu gösteren mükemmel bir mimari örnektir.

Önceki örneklerde açıklamadığımız veya bu koda özel olan **yeni konumlandırma mantıklarını** ve **katman mimarisini** aşağıda adım adım açıklıyorum:

---

### 1. Sistem Fontu ve Alt Menü Çakışma Önleyici (`body`)

```css
body {
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, ...;
    background: #0f172a;
    color: white;
    padding-bottom: 80px;
}
```

* **`font-family: system-ui, ...;` (Yerel Sistem Font Dizilimi):**
  * **Anlamı:** Dışarıdan Google Fonts gibi ek font indirmeden, cihazın kendi yerel fontunu (iOS'ta *San Francisco*, Android'de *Roboto*, Windows'ta *Segoe UI*) çağırır.
  * **Ekranda Ne İşe Yarar?:** Sayfanın milisaniyeler içinde çok hızlı yüklenmesini sağlar ve kullanıcının işletim sistemine %100 yerel (native) bir uygulama hissi verir.
* **`padding-bottom: 80px;` (Kritik UX Çözümü):**
  * **Anlamı:** Sayfanın en altına 80 piksellik bir iç boşluk ekler.
  * **Ekranda Ne İşe Yarar?:** Sayfanın en altına `position: fixed; bottom: 0` ile çakılan alt navigasyon barı (`.bottom-navi`) ekran alanının en altını kapatacaktır. Bu 80px boşluk olmasaydı, kullanıcı sayfayı en aşağı kaydırdığında **en son ürün kartının alt kısmı menünün arkasında kalıp gizlenirdi**. Bu kural ile içeriğin alt menüye çarpmadan rahatça okunması sağlanır.

---

### 2. Yapışkan Üst Başlık (`.mobile-header`)

```css
.mobile-header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(15,23,42,0.85);
    backdrop-filter: blur(12px);
}
```

* **`position: sticky; top: 0;` & `z-index: 100;`**
  * **Ekranda Ne İşe Yarar?:** Sayfa akışında başlar, aşağı kaydırıldığında üstte sabitlenir. `z-index: 100` değeri verilerek alttan kayarak gelen akış kartlarının (`.product-card`) başlığın arkasından geçmesi sağlanır.

---

### 3. Kart İçi Mutlak Rozet Konumlandırma (`.product-card` ve `.badge-discount`)

```css
.product-card {
    position: relative;
}

.badge-discount {
    position: absolute;
    top: 14px;
    right: 14px;
    box-shadow: 0 2px 8px rgba(239,68,68,0.5);
}
```

* **`position: relative;` (Referans Çapa) + `position: absolute;` (Hizalanan Çocuk):**
  * **Anlamı:** Ürün kartı kendisine `position: relative` alarak sınırlarını çizer. İndirim rozeti (`.badge-discount`) ise `position: absolute` ile kartın **sağ üst köşesinden 14px içeriye** çivilenir.
* **`box-shadow: 0 2px 8px rgba(239,68,68,0.5);` (Renkli Işıma/Glow Efekti):**
  * **Anlamı:** Gölgeye siyah yerine rozetin kendi kırmızı renginin şeffaf tonunu (`rgba(239,68,68, 0.5)`) verir.
  * **Ekranda Ne İşe Yarar?:** Rozetin etrafında kırmızımsı hafif bir neon/ışık parlaması oluşturarak dikkat çekiciliğini artırır.

---

### 4. Ekran Altına Çakılı Navigasyon Barı (`.bottom-navi`)

```css
.bottom-navi {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    z-index: 200;
}
```

* **`position: fixed; bottom: 0; left: 0; width: 100%;`**
  * **Anlamı:** Elemanı sayfa akışından tamamen çıkarır ve doğrudan **ekran penceresinin (viewport) en alt sol köşesine** çiviler. Genişliği `%100` yapılarak ekranı yatayda kaplaması sağlanır.
  * **Ekranda Ne İşe Yarar?:** Sayfa ne kadar aşağı veya yukarı kaydırılırsa kaydırılsın, mobil alt menü ekranın en altında sabit kalır.
* **`z-index: 200;`**
  * **Anlamı:** Katman seviyesini 200 yapar.
  * **Ekranda Ne İşe Yarar?:** Sayfadaki üst başlık (100) ve kartlar (1) kaydırıldığında alt menünün **altında kalır**. Alt menü daima en üst katmanda görünür.

---

### 5. Yüzen Eylem Butonu — FAB (`.fab-btn`)

```css
.fab-btn {
    position: fixed;
    bottom: 80px;
    right: 20px;
    z-index: 150;
}
```

* **`position: fixed; bottom: 80px; right: 20px;`**
  * **Anlamı:** Ekrana çivilenir ancak `bottom` değeri **80px** verilmiştir.
  * **Ekranda Ne İşe Yarar?:** Ekranın en altında 80px yüksekliğindeki `.bottom-navi` yer aldığı için, bu yüzen dairesel buton (ekle/artı butonu) tam olarak alt menünün **hemen üstünde, sağ köşede havada süzülür**.
* **`z-index: 150;`**
  * **Anlamı:** Katman değeri 150'dir. Üst başlıktan (100) ve ürün kartlarından yüksek, alt menüden (200) ise bir tık alt katmandadır. Sayfa kaydırıldığında içeriklerin üstünde süzülmeye devam eder.

---

### 💡 Katman (Z-Index) Mimarisinin Özeti

Bu koddaki derinlik (Z-Index) hiyerarşisi şu şekilde kurgulanmıştır:

1. **Katman 1 (`z-index: auto/1`):** `.feed` ve `.product-card` (Normal içerik ve ürünler).
2. **Katman 2 (`z-index: 100`):** `.mobile-header` (İçerik kayarken arkasında kalsın diye üstte).
3. **Katman 3 (`z-index: 150`):** `.fab-btn` (İçeriğin üstünde yüzen buton).
4. **Katman 4 (`z-index: 200`):** `.bottom-navi` (Her şeyin en üstünde duran alt navigasyon).

> ⚠️️ **Söz Dizimi Notu:** Kodun başında `**::after` şeklinde çift yıldız yazılmış. CSS'te çift yıldız geçersizdir; doğrusu tek yıldız olan `*::after` olmalıdır.

---
Bu kod bloğu, ders notlarımızın **2. Bölümünde (Specificity / Özgüllük Puanlaması)** işlediğimiz CSS kural çakışmalarını ve öncelik hiyerarşisini somut bir örnekle gösteren harika bir "CSS Öncelik Savaşı" simülasyonudur.

Daha önce açıklamadığımız **Specificity puanlama mantığını**, **`:active` durumunu** ve **dinamik parlaklık efektlerini** aşağıda adım adım açıklıyorum:

---

### 1. Specificity (Özgüllük Puanlaması) ve Öncelik Savaşları

HTML'de `<button id="submit-btn" class="btn-action">İşlemi Onayla</button>` etiketi aynı anda 4 farklı CSS kuralının hedefindedir. Tarayıcı hangi arka plan rengini uygulayacağına **Specificity (Özgüllük Puanı)** hesabına göre karar verir:

1. **`button` (Etiket Seçici):**
   * **Puan:** `0-0-0-1` (1 Puan).
   * **Ne Yapar?:** Butona temel gri (`gray`) rengini verir. En zayıf seçicidir.
2. **`.btn-action` (Sınıf Seçici):**
   * **Puan:** `0-0-1-0` (10 Puan).
   * **Ne Yapar?:** 10 puan, 1 puandan büyük olduğu için `button` kuralını **ezer** ve rengi mor (`var(--brand-primary)`) yapar.
3. **`button.btn-action` (Etiket + Sınıf Seçici):**
   * **Puan:** `0-0-1-1` (11 Puan).
   * **Ne Yapar?:** Puanı 11 olduğu için tek başına `.btn-action` (10 puan) kuralını **ezer**. Butona mor gölge (`box-shadow`) ekler.
4. **`#submit-btn` (ID Seçici - KAZANAN!):**
   * **Puan:** `0-1-0-0` (100 Puan).
   * **Ne Yapar?:** 100 puanlık devasa ağırlığıyla yukarıdaki tüm sınıf ve etiket kurallarını **tamamen ezer**.
   * **Ekranda Ne İşe Yarar?:** Butonun arka planı düz gri veya düz mor olmak yerine, 135 derece açılı mor-mavi renk geçişli (`linear-gradient`) şık bir renge boyanır.

---

### 2. Sistem Seviyesi Karanlık Mod Hazırlığı (`@media (prefers-color-scheme: dark)`)

```css
/* @media(prefers-color-scheme: dark) {
    :root {
        --bg-surface: #1e293b;
        --text-main: #f8fafc;
    }
} */
```

* **`prefers-color-scheme: dark` (Medya Sorgusu):**
  * **Anlamı:** Kullanıcının bilgisayarında veya telefonunda "Karanlık Mod" (Dark Mode) açık olup olmadığını otomatik algılar.
  * **Ekranda Ne İşe Yarar?:** Yorum satırından çıkarıldığında; kullanıcı cihazını gece modunda kullanıyorsa `:root` içindeki değişkenleri ezer. Sayfa arka planını siyaha/koyu griye (`#1e293b`), yazıları ise beyaza (`#f8fafc`) otomatik dönüştürür.

---

### 3. Dinamik Parlaklık Filtresi (`filter: brightness(1.1)`)

```css
.btn-action:hover {
    transform: translateY(-2px);
    filter: brightness(1.1);
}
```

* **`filter: brightness(1.1);`**
  * **Anlamı:** Elemanın o anki rengini **%10 oranında aydınlatır/parlatır**.
  * **Ekranda Ne İşe Yarar?:** Fare ile butonun üzerine gelindiğinde (`:hover`), tasarımcı her renk için ayrı ayrı daha açık bir hover renk kodu bulmak zorunda kalmaz. CSS, renk geçişli (gradient) arka planı kendiliğinden hafifçe parlatıp canlandırır.

---

### 4. Gerçekçi Tıklama Hissi (`.btn-action:active`)

```css
.btn-action:active {
    transform: translateY(0);
}
```

* **`:active` (Sözde Sınıf / Pseudo-class):**
  * **Anlamı:** Kullanıcının fare sol tuşuna bastığı **tam o tıklama anını** temsil eder.
* **`transform: translateY(0);`**
  * **Ekranda Ne İşe Yarar?:** Fare ile üzerine gelindiğinde (`:hover`) 2 piksel yukarı zıplayan (`translateY(-2px)`) buton, tıklandığı an tekrar orijinal konumuna (`0`) geri çöker. Bu sayede kullanıcıya gerçek bir **fiziksel butona basılıyormuş (active press)** hissi ve görsel geri bildirim verilir.

---

 **gelen/giden mesaj çiplerinin** ve **avatar hizalamalarının** Flexbox ile nasıl kurgulandığını gösteren harika bir örnektir.

Daha önce açıkladığımız kuralları tekrar etmeden, bu koddaki **yeni ve fark yaratan CSS tekniklerini** aşağıda detaylandırıyorum:

---

### 1. Avatarların Ezilmesini Önleme (`flex-shrink: 0;`)

```css
.avatar {
    flex-shrink: 0;
    width: 44px;
    height: 44px;
}
```

* **`flex-shrink: 0;` (Küçülmeyi Engelleme):**
  * **Anlamı:** Flexbox kapsayıcısı içindeki bir elemanın esneyip küçülme oranını `0` yapar (varsayılanı `1`'dir).
  * **Ekranda Ne İşe Yarar?:** Mesaj metni (`.message-content`) çok uzun olduğunda veya mobil ekran daraldığında, Flexbox otomatik olarak yer açmak için yanındaki avatarı sıkıştırmaya çalışır. `flex-shrink: 0` sayesinde avatar dairesi **asla ezilmez, büzüşmez** ve her zaman 44x44 piksellik kusursuz formunu korur.

---

### 2. Dikey Taban Hizalaması (`align-items: flex-end;`)

```css
.chat-row {
    display: flex;
    align-items: flex-end;
}
```

* **`align-items: flex-end;`**
  * **Anlamı:** Flex elemanlarını dikey eksende **en alt çizgiye** hizalar.
  * **Ekranda Ne İşe Yarar?:** Selahaddin Hoca'nın mesajı gibi uzun Paragraflarda mesaj balonu yukarı doğru büyür; ancak profil avatarı mesaj balonunun ortasında veya üstünde kalmak yerine, mesajlaşma uygulamalarında alışık olduğumuz gibi **mesajın en alt hizasına çakılır**.

---

### 3. Giden Mesaj Mantığı ve Ters Yönlendirme (`flex-direction: row-reverse;`)

```css
.chat-row.outgoing {
    flex-direction: row-reverse;
}

.chat-row.outgoing .message-content {
    background-color: #4f46e5;
    color: white;
}
```

* **`flex-direction: row-reverse;` (Ters Yönlü Flex Satırı):**
  * **Anlamı:** Flexbox'ın varsayılan soldan sağa (`row`) dizilim yönünü **sağdan sola** çevirir.
  * **Ekranda Ne İşe Yarar?:** HTML yapısını hiç değiştirmeden; Shahd'ın giden mesajında avatarı en sağa, mesaj balonunu ise onun soluna iter.
* **`chat-row.outgoing .message-content` (Zincirleme Seçici):**
  * **Anlamı:** Yalnızca `.outgoing` sınıfına sahip sohbet satırının içindeki mesaj balonunu hedefler.
  * **Ekranda Ne İşe Yarar?:** Shahd'ın mesaj balonunun arka planını mor (`#4f46e5`), yazısını ise beyaz yaparak gelen mesajdan görsel olarak anında ayrıştırır.

---

### 4. Mesaj Balonu Genişlik Sınırı (`max-width: 75%;`)

```css
.message-content {
    max-width: 75%;
}
```

* **`max-width: 75%;`**
  * **Anlamı:** Kutunun genişliğinin içinde bulunduğu alanın **%75'ini geçmesini engeller**.
  * **Ekranda Ne İşe Yarar?:** Mesaj ne kadar uzun olursa olsun balon ekranın tamamını kaplamaz. Karşı tarafta %25'lik boş bir alan bırakarak ekranın bir mesajlaşma penceresi olduğu hissini güçlendirir.

---


Bu CSS kodu, admin panellerinde ve analitik ekranlarında sıkça karşılaştığımız **dashboard (metrik/istatistik) kartlarının** modern CSS Grid ve esnek kart mimarisiyle nasıl inşa edildiğini gösteriyor.

Ders notlarımızda teorisini işlediğimiz **medya sorgusu yazmadan responsive tasarım (`auto-fit` + `minmax`)** tekniğinin harika bir uygulamasıdır.


---

### 1. Medya Sorgusuz Akışkan Izgara (`.metric-grid`)

```css
.metric-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 18px;
    max-width: 1100px;
    margin: 0 auto;
}
```

* **`grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));`**
  * **Anlamı:** `minmax(220px, 1fr)` her bir kartın en az **220 piksel** genişlikte olacağını, alan varsa eşit oranda (`1fr`) büyüyeceğini söyler. `auto-fit` ise `@media` sorgularına ihtiyaç duymadan ekrana kaç kart sığıyorsa o kadar sütun oluşturur.
  * **Ekranda Ne İşe Yarar?:** Geniş masaüstü ekranda 4 kart yan yana dizilirken, tablet ekranında 2'li, mobil ekranda ise 1'li satırlar kendiliğinden oluşur. Sayfa hiçbir cihazda dışarı taşmaz.
* **`max-width: 1100px; margin: 0 auto;`**
  * Izgara genişliğini maksimum 1100px ile sınırlandırır ve `margin: 0 auto` sayesinde geniş ekranlarda kart grubunu sayfanın **tam ortasına** sabitler.

---

### 2. Kart İç Düzeni ve Esnek Dikey Dağılım (`.metric-card`)

```css
.metric-card {
    background: var(--card-bg);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 22px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 160px;
}
```

* **`display: flex; flex-direction: column; justify-content: space-between;`**
  * **Anlamı:** Kartı dikey flex moduna sokar (`column`).
  * **Ekranda Ne İşe Yarar?:** Kart içindeki elemanları (Kart Etiketi, Büyük Rakam, Değişim Oranı) yukarıdan aşağıya dizer. `justify-content: space-between` ve `min-height: 160px` sayesinde kart başlığı **en üste**, değişim oranı metni ise **en alta** itilir. Tüm kartlar aynı hizada ve düzenli durur.

---

### 3. İnteraktif Kart Yükselme Efekti ve Söz Dizimi Düzeltmesi (`.metric-card:hover`)

```css
.metric-card:hover {
    transform: translateY(-4px);
    border-color: #3f3f46;
    box-shadow: 0 12px 24px -8px rgba(0, 0, 0, 0.5);
}
```

* **`transform: translateY(-4px);` & `box-shadow: ...`**
  * Fare ile kartın üzerine gelindiğinde kart 4 piksel yukarı kalkar, çerçeve rengi hafifçe aydınlanır ve alttan koyu bir gölge vererek kartın havada süzüldüğü hissini yaratır.

> ⚠️ **Önemli Söz Dizimi İpucu (CSS Hata Düzeltmesi):**
> Koddaki `transition: "transform", "border-color", "box-shadow" 0.2s ease;` satırındaki tırnak işaretleri (`"..."`) CSS standartlarına aykırıdır ve tırnaklar yüzünden geçiş efekti **çalışmaz**.
> 
> **Doğru Söz Dizimi:**
> ```css
> transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
> /* veya kısaca: */
> transition: all 0.2s ease;
> ```

---

### 4. Metin Formatlama ve Harf Aralıkları (`.card-label`, `.card-num`)

* **`text-transform: uppercase;` (`.card-label` içinde):**
  * **Ekranda Ne İşe Yarar?:** HTML'de küçük harfle yazılsa bile başlığı (ör. "toplam satışlar") otomatik olarak **BÜYÜK HARFE** ("TOPLAM SATIŞLAR") çevirir.
* **`letter-spacing: 0.6px;` vs `letter-spacing: -1px;`**
  * **Ekranda Ne İşe Yarar?:** Etikette harf aralarını açarak (0.6px) küçük yazının daha rahat okunmasını sağlar. `.card-num` sınıfındaki büyük rakamlarda ise harf aralarını sıkılaştırarak (-1px) sayıların daha vurucu ve profesyonel görünmesini sağlar.

---

### 5. Durum Değiştirici Sınıf / Modifier Class (`.card-growth.warn`)

```css
.card-growth {
    color: var(--success); /* Yeşil */
}

.card-growth.warn {
    color: var(--accent); /* Turuncu/Sarı */
}
```

* **`.card-growth.warn` (Birleşik Sınıf Seçicisi):**
  * **Anlamı:** HTML'de aynı anda **hem** `card-growth` **hem de** `warn` sınıflarına sahip olan elemanları seçer.
  * **Ekranda Ne İşe Yarar?:** Pozitif artış gösteren metrikler yeşil kalırken; HTML tarafında `<div class="card-growth warn">` yazılan uyarılı veya düşüşteki istatistiklerin rengi otomatik olarak turuncuya dönüştürülür.

---



Bu kod bloğu, ders notlarımızın **5. Bölümünde (CSS Grid)** ve **8. Bölümünde (Responsive Tasarım & Container Queries)** işlediğimiz **`grid-template-areas`** ile tam teşekküllü bir **Admin / CSMS (Şarj İstasyonu Yönetim Sistemi) Portal İskeleti** mimarisidir.



---

### 1. Monospace Yazılımcı Fontu ve Karanlık Tema (`body`)

```css
body {
    font-family: 'Courier New', Courier, monospace;
    background: #09090b;
    color: #f4f4f5;
}
```

* **`font-family: 'Courier New', ..., monospace;`**
  * **Anlamı:** Sabit genişlikli (monospace) karakter ailesini seçer. Tüm harfler ve rakamlar eşit piksel genişliğindedir.
  * **Ekranda Ne İşe Yarar?:** Portala bir **yazılımcı paneli, kod terminali veya teknik veri izleme ekranı (CSMS dashboard)** havası katar.
* **`background: #09090b;` & `color: #f4f4f5;`**
  * **Anlamı:** Siyaha yakın çok koyu bir arka plan üzerine zıt gri/beyaz metin koyar.
  * **Ekranda Ne İşe Yarar?:** Gece modu odaklı, göz yormayan yüksek kontrastlı modern bir ortam sunar.

---

### 2. Mobile-First (Önce Mobil) Izgara Düzeni (`.portal-shell`)

```css
.portal-shell {
    display: grid;
    grid-template-columns: 1fr;
    grid-template-areas: "header" "nav" "main" "footer";
    min-height: 100dvh;
    gap: 12px;
    padding: 12px;
}
```

* **`grid-template-columns: 1fr;`**
  * **Anlamı:** Mobil ekranlarda tüm ızgarayı tek bir sütundan oluşturur.
* **`grid-template-areas: "header" "nav" "main" "footer";`**
  * **Anlamı:** Izgara alanlarını dikey olarak yukarıdan aşağıya isimlerle haritalandırır.
  * **Ekranda Ne İşe Yarar?:** Mobilde bileşenleri sırasıyla **Üst Başlık \\(\rightarrow\\) Menü \\(\rightarrow\\) Ana İçerik \\(\rightarrow\\) Alt Bilgi** şeklinde tek bir sütunda akıcı biçimde alt alta dizer.
* **`min-height: 100dvh;` (Dynamic Viewport Height - Kritik Mobil Özellik):**
  * **Anlamı:** `dvh`, mobil tarayıcılarda (Safari, Chrome) adres çubuğu açılıp kapandıkça **dinamik olarak değişen gerçek ekran yüksekliğidir**.
  * **Ekranda Ne İşe Yarar?:** Klasik `100vh` mantığındaki gibi mobil tarayıcının adres çubuğunun ekranı aşağıya itip taşma (scroll) yapmasını engeller; portalın mobil ekrana %100 tam oturmasını sağlar.

---

### 3. Masaüstü Ekran Dönüşümü (`@media (min-width: 768px)`)

```css
@media (min-width: 768px) {
    .portal-shell {
        grid-template-columns: 240px 1fr;
        grid-template-rows: 60px 1fr 40px;
        grid-template-areas: 
            "nav header"
            "nav main"
            "nav footer";
    }
}
```

* **`grid-template-columns: 240px 1fr;`**
  * **Anlamı:** Ekran genişliği **768px ve üzerine** (tablet/bilgisayar) çıktığında ızgarayı 2 sütuna böler: Sol sütun sabit **240px** (sol menü için), sağ sütun ise **kalan tüm serbest alan (`1fr`)**.
* **`grid-template-rows: 60px 1fr 40px;`**
  * **Anlamı:** Satır yüksekliklerini ayarlar: Üst bar **60px**, alt bilgi **40px**, orta içerik alanı ise **kalan tüm dikey alan (`1fr`)**.
* **`grid-template-areas: "nav header" ...`**
  * **Ekranda Ne İşe Yarar?:** Mobilde en üstte duran `nav` menüsü, masaüstü ekrana geçildiği an **sol tarafa dikey bir sabit panel (sidebar)** olarak yapışır. Sağ tarafta ise üstte Header, ortada Main ve altta Footer haritalanır. HTML sıralamasını değiştirmeden mükemmel bir masaüstü portalı elde edilir.

---

### 4. Paneller ve Bağımsız İçerik Kaydırma (`header`, `nav`, `main`, `footer`)

* **`grid-area: header;` / `grid-area: nav;` vb.:**
  * **Anlamı:** Her HTML etiketini `grid-template-areas` haritasında ismi yazılan kutunun içine oturtur.
* **`main { overflow-y: auto; }`**
  * **Anlamı:** Sadece ana içerik alanına dikey kaydırma çubuğu verir.
  * **Ekranda Ne İşe Yarar?:** Portalda içerik ne kadar uzun olursa olsun, sol menü ve üst bar ekranda sabit kalır; kullanıcı sadece ortadaki `main` alanını aşağı/yukarı kaydırır.

---

### 5. Menü Etkileşimleri ve Aktif Sayfa Durumu (`.menu-item`)

```css
.menu-item {
    padding: 9px 12px;
    border: 1px solid transparent;
    border-radius: 8px;
    background: transparent;
    cursor: pointer;
    color: #a1a1aa;
    transition: all 0.15s ease;
}

.menu-item:hover {
    background: #27272a;
    color: #f4f4f5;
}

.menu-item.active {
    background: #27272a;
    font-weight: 600;
    color: #fafafa;
    border: 1px solid #3f3f46;
}
```

* **`border: 1px solid transparent;`**
  * **Anlamı:** Saydam (görünmeyen) 1 piksellik bir çerçeve koyar.
  * **Ekranda Ne İşe Yarar?:** Eleman aktif olduğunda (`.active`) etrafına çerçeve eklendiğinde butonun boyutu aniden büyüyüp yanındaki elemanları kaydırmasın (layout shift yapmasın) diye baştan yer ayırır.
* **`.menu-item:hover`** \\(\rightarrow\\) Fare ile üzerine gelindiğinde butonun arka planı hafifçe aydınlanır (`#27272a`).
* **`.menu-item.active`** \\(\rightarrow\\) Kullanıcının o an bulunduğu aktif sayfayı gösteren menü elemanının etrafına ince bir çizgi çeker, yazısını belirginleştirip kalınlaştırır (`font-weight: 600`).

---

### 6. Tipografi ve Okunabilirlik Kuralları

* **`line-height: 1.6;` (`.main-text` içinde):**
  * **Anlamı:** Metin satır aralığını yazı boyutunun 1.6 katı yapar. Paragrafların birbirine sıkışmasını önleyerek okumayı kolaylaştırır.
* **`letter-spacing: 0.8px;` (`.nav-title` içinde):**
  * **Anlamı:** Menü kategori başlıklarının harf aralarını açar. `text-transform: uppercase` ile birleştiğinde dashboard mantığında çok şık durur.

---

