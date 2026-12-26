
**BEM (Block Element Modifier) CSS Mimarisi** ve `bem_mimari.html` dosyasının tüm kod, stil ve semantik yapısını en ince ayrıntısına kadar ele alan **kapsamlı ders çalışma notu** hazırlanmıştır.

---

# 🏗️ 1. BÖLÜM: BEM Mimarisi ve Temel CSS Prensipleri (Derinlemesine)

### 📌 BEM (Block Element Modifier) Mimarisi Nedir?
BEM, Yandex tarafından geliştirilen; CSS ve HTML kodlarını modüler, yeniden kullanılabilir, bakımı kolay ve ölçeklenebilir hale getiren bir sınıf adlandırma metodolojisidir.

BEM mimarisi üç ana bileşenden oluşur:

#### 1. Blok (Block)
* **Tanım:** Kendi başına bağımsız anlamı ve işlevi olan, sayfanın herhangi bir yerinde tek başına taşınıp kullanılabilen en dış bileşendir.
* **Sözdizimi:** `.blok-adi`
* **Kod Örnekleri:** `.product-item`, `.action-btn`, `.nav-menu`, `.card`
* **Kurallar:** Bloklar başka bir bloğun iç boşluğuna (`margin`/`padding`) bağlı kalmamalı, nerede kullanılırsa kullanılsın yapısı bozulmamalıdır.

#### 2. Eleman (Element)
* **Tanım:** Bir bloğun iç parçasıdır. Bloğa anlamsal olarak bağımlıdır ve blok dışına çıkarıldığında tek başına bir anlam ifade etmez.
* **Sözdizimi:** İki alt çizgi (`__`) ile bloğa bağlanır: `.blok-adi__eleman-adi`
* **Kod Örnekleri:** `.product-item__title`, `.product-item__image`, `.product-item__price`
* **Kritik Kural:** BEM'de derinlemesine eleman zinciri yapılmaz (örneğin `.product-item__body__title` **hatalıdır**; bunun yerine daima doğrudan bloğa bağlı `.product-item__title` kullanılır).

#### 3. Niteleyici / Varyasyon (Modifier)
* **Tanım:** Bir bloğun veya elemanın varsayılan görünümünü, boyutunu, rengini veya durumunu değiştiren alt tiptir.
* **Sözdizimi:** İki tire (`--`) ile eklenir: `.blok-adi--niteleyici` veya `.blok-adi__eleman-adi--niteleyici`
* **Kod Örnekleri:** `.product-item__tag--highlight`, `.action-btn--primary`, `.action-btn--disabled`

---

### 🚀 BEM Mimarisinin Sağladığı Avantajlar

1. **CSS Özgüllük (Specificity) Yönetimi ve Performans:**
   * Geleneksel CSS'te iç içe seçiciler yazılır (`article .card-body div h3`). Bu durum tarayıcının stilleri derlemesini yavaşlatır ve ileride stillerin birbirini ezmesine (*specificity savaşları*) yol açar.
   * BEM'de her eleman **tekil ve düz bir sınıf adı** aldığı için özgüllük skoru daima eşittir (0,0,1,0). Tarayıcı stilleri en yüksek performansla işler.

2. **Kod Çakışmalarının (Naming Collision) Önlenmesi:**
   * Ekip çalışmalarında genel `.title` veya `.btn` gibi isimler kullanıldığında başka bir geliştiricinin stili ezilebilir. `.product-item__title` kullanımı stilin yalnızca o bloğa özel kalmasını garanti eder.

3. **Modülerlik ve Esneklik:**
   * Bağımsız tasarlanan bir blok (örneğin `.action-btn`), e-ticaret kartında da, bir formun altında da, modal penceresinde de aynı şekilde çalışır.

---

### 🎨 Merkezi Temalandırma (`:root` CSS Variables)
CSS Değişkenleri (Custom Properties), projedeki renk, ölçü ve yarıçap gibi tekrarlayan değerleri tek merkezden yönetmeyi sağlar:
* **Erişim:** `--degisken-adi` şeklinde tanımlanır, `var(--degisken-adi)` ile kullanılır.
* **Erişilebilirlik:** Kök dizinde (`:root`) tanımlandığı için tüm belgeden erişilebilir. Gece Modu (*Dark Mode*) geliştirmelerinde sadece `:root` değerlerini değiştirmek tüm sayfayı anında günceller.

---

# 📜 2. BÖLÜM: `bem_mimari.html` Kodunun Satır Satır İncelemesi

Aşağıda `bem_mimari.html` belgesinin tüm HTML ve CSS satırları sırasıyla ve işlevleriyle açıklanmıştır:

---

### 🌐 1. HTML Belge Tanımları ve Meta Bilgileri
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bem Css Mimarisi</title>
```
* **`<!DOCTYPE html>`:** Tarayıcıya belgenin **HTML5** standartlarına uygun işleneceğini bildirir.
* **`<html lang="en">`:** Sayfa dilini İngilizce olarak belirtir (ekran okuyucular ve arama motorları için).
* **`<meta charset="UTF-8">`:** Türkçe ve evrensel tüm karakter setlerini (`UTF-8`) destekler.
* **`<meta name="viewport" content="width=device-width, initial-scale=1.0">`:** Sayfanın mobil cihazlarda ekran genişliğine otomatik uyum sağlamasını (**Responsive Design**) ayarlar.
* **`<title>Bem Css Mimarisi</title>`:** Sekme başlığı.

---

### ⚙️ 2. CSS Reset (Sıfırlama) ve Evrensel Kutu Modeli
```css
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```
* **`*, *::before, *::after`:** Sayfadaki tüm HTML elemanlarını ve onların öncel/sonralık sanal öğelerini seçer.
* **`box-sizing: border-box;`:** İç boşluk (`padding`) ve kenarlık (`border`) değerlerini elemanın toplam genişlik ve yüksekliğine dahil eder. Taşmaları önler.
* **`margin: 0; padding: 0;`:** Tarayıcıların varsayılan dış ve iç boşluklarını sıfırlayarak tüm tarayıcılarda tutarlı görünüm sağlar.

---

### 🎨 3. CSS Değişkenleri (`:root`)
```css
:root {
  --canvas: #f6f5f2;
  --surface: #ffffff;
  --line: #e4e2dd;
  --ink: #1a1918;
  --ink-muted: #73716b;
  --terracotta: #c85a32;
  --terracotta-soft: #faede8;
  --radius-sm: 8px;
  --radius-md: 14px;
}
```
* **`--canvas`:** Arka plan (tuval) rengi (kırık beyaz).
* **`--surface`:** Kart yüzey rengi (saf beyaz).
* **`--line`:** Çizgi ve kenarlık rengi.
* **`--ink` / `--ink-muted`:** Ana metin rengi (siyah/koyu gri) ve silik ikincil metin rengi.
* **`--terracotta` / `--terracotta-soft`:** Öne çıkan vurgu (kiremit) renkleri.
* **`--radius-sm` / `--radius-md`:** 8px ve 14px köşe yuvarlatma ölçüleri.

---

### 🖼️ 4. Gövde Stilleri (`body`)
```css
body {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: var(--canvas);
  font-family: "Times New Roman", Times, serif;
  padding: 24px;
  color: var(--ink);
}
```
* **`min-height: 100vh;`:** Sayfa yüksekliğini ekranın tam yüksekliğine (%100 Viewport Height) sabitler.
* **`display: flex; justify-content: center; align-items: center;`:** Kartı sayfanın tam ortasına (yatayda ve dikeyde) hizalar.
* **`background-color: var(--canvas);`:** Tuval arka plan rengini uygular.
* **`padding: 24px;`:** Mobil ekranlarda kartın kenarlara yapışmasını önleyen dış boşluk.

---

### 📦 5. BEM 1. Blok: Ürün Kartı (`.product-item`)
```css
.product-item {
  width: 100%;
  max-width: 380px;
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: var(--radius-md);
  overflow: hidden;
  box-shadow: 0 4px 20px -2px rgba(26, 25, 24, 0.05);
  transition:
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.product-item:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 32px -4px rgba(26, 25, 24, 0.08);
}
```
* **`max-width: 380px;`:** Kart esnektir ancak 380px'den fazla genişlemez.
* **`border-radius: var(--radius-md);`:** 14px köşe yuvarlatması.
* **`overflow: hidden;`:** Kartın içindeki görselin veya arka planın yuvarlatılmış köşelerden dışarı taşmasını engeller.
* **`transition` & `:hover`:** Fare kartın üzerine geldiğinde kart 4px yukarı kalkar (`translateY(-4px)`) ve gölgesi yumuşak bir şekilde derinleşir (UX animasyonu).

---

### 🖼️ 6. Kart Görseli ve Rozet Elemanları (`__visual`, `__image`, `__tag`)
```css
.product-item__visual {
  position: relative;
  height: 220px;
  background-color: #edebe6;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 56px;
}
```
* **`position: relative;`:** İçindeki rozetin (`.product-item__tag`) `position: absolute` ile buna göre konumlandırılmasını sağlar.

```css
.product-item__image {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}
```
* **`object-fit: cover;`:** Görselin en-boy oranını bozmadan 220px yüksekliğindeki alanı kırparak tam doldurmasını sağlar.

```css
.product-item__tag {
  position: absolute;
  top: 14px;
  left: 14px;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.6px;
  text-transform: uppercase;
  padding: 5px 10px;
  border-radius: 999px;
  background: var(--surface);
  color: var(--ink);
  border: 1px solid var(--line);
}

.product-item__tag--highlight {
  background: var(--terracotta-soft);
  color: var(--terracotta);
  border-color: rgba(200, 90, 50, 0.2);
}
```
* **`position: absolute; top: 14px; left: 14px;`:** Rozeti görselin sol üst köşesine sabitler.
* **`border-radius: 999px;`:** Tam hap (capsule) biçimi verir.
* **`.product-item__tag--highlight` (Modifier):** Öne çıkan etiketlerde zemin ve yazı rengini kiremit tonlarına dönüştürür.

---

### 📝 7. Kart İçeriği ve Alt Alan Elemanları (`__body`, `__title`, `__desc`, `__footer`, `__price`)
```css
.product-item__body {
  padding: 22px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
```
* **`display: flex; flex-direction: column; gap: 12px;`:** Metinleri dikey sıralar ve aralarına otomatik 12px boşluk ekler.

```css
.product-item__title {
  font-size: 18px;
  font-weight: 700;
  letter-spacing: -0.4px;
  color: var(--ink);
}

.product-item__desc {
  font-size: 13px;
  line-height: 1.6;
  color: var(--ink-muted);
}
```
* Başlık ve açıklama alanlarının font, renk ve satır yüksekliği (`line-height: 1.6`) düzenlemeleridir.

```css
.product-item__footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 12px;
  border-top: 1px solid var(--line);
  margin-top: 6px;
}

.product-item__price {
  font-size: 20px;
  font-weight: 800;
  color: var(--ink);
}
```
* **`justify-content: space-between;`:** Fiyatı sola, butonu sağa yaslar.
* **`border-top`:** Üst kısımla arasına ince ayırıcı bir çizgi çeker.

---

### 🔘 8. BEM 2. Blok: Bağımsız Buton Bloğu (`.action-btn`)
```css
.action-btn {
  padding: 10px 18px;
  border-radius: var(--radius-sm);
  font-size: 13px;
  font-weight: 600;
  border: 1px solid transparent;
  cursor: pointer;
  transition: all 0.2s ease;
}

.action-btn--primary {
  background: var(--ink);
  color: #ffffff;
}

.action-btn--primary:hover {
  background: var(--terracotta);
}
```
* **Mimari İncelik:** Buton `.product-item__btn` yapılmamıştır. Karttan bağımsız bir **Blok (`.action-btn`)** olduğu için sitenin her yerinde kullanılabilir.
* **`.action-btn--primary` (Modifier):** Siyah zeminli ana buton varyasyonudur. Fare üzerine gelince kiremit rengine (`--terracotta`) dönüşür.

---

### 🧱 9. Semantik HTML Gövde Yapısı (`<body>`)
```html
<body>
    <article class="product-item">
        <div class="product-item__visual">
           <img class="product-item__image"
                src="../../../images.jpg"
                alt="Meşe ağacından üretilmiş masif koltuk">
           <span class="product-item__tag product-item__tag--highlight">El yapımı</span>
        </div>
        <div class="product-item__body">
            <h3 class="product-item__title">Masif Koltuk</h3>
            <p class="product-item__desc">Meşe Ağacından günde 18 saat bilgisayarda duranlar için özel üretilmiş</p>
            <div class="product-item__footer">
                <span class="product-item__price">4.000</span>
                <button class="action-btn action-btn--primary">Sepete Ekle</button>
            </div>
        </div>
     </article>
</body>
</html>
```
* **`<article class="product-item">`:** Kart bağımsız bir içerik olduğu için semantik `<article>` etiketi seçilmiştir (SEO ve erişilebilirlik avantajı).
* **`product-item__tag product-item__tag--highlight`:** Hem temel eleman sınıfı hem de stil varyasyonu sağlayan modifier sınıfı yan yana uygulanmıştır.
* **`<button class="action-btn action-btn--primary">`:** Kartın içine yerleştirilmiş bağımsız buton bloğu kullanımı.

---

HTML ve BEM CSS mimarisinin tüm detayları bu şekildedir.



# 📌 
### 📝 Değişken Tanımlama Disiplini & Çalışma Mantığı *(24.09.2026 Notu)*
* **Çalışma Mimarisi:** JavaScript, JIT (*Just-In-Time*) derleme modülü ile çalışır ve V8 motoru C++ ile yazılmıştır.
* **Değişken Karşılaştırma Tablosu:**
  * **`var` (1995 ES1):** Tekrar tanımlamaya izin verir (hata yapmaya elverişlidir), değeri değiştirilebilir, **Function Scope** yapısındadır (blok dışına sızabilir).
  * **`let` (ES6):** Tekrar tanımlama yasaktır, değeri değiştirilebilir, **Block Scope** yapısındadır.
  * **`const` (ES6):** Tekrar tanımlama yasaktır, değeri sonradan değiştirilemez, **Block Scope** yapısındadır.
* **Altın Kural:** Varsayılan olarak her zaman **`const`** kullanılmalıdır; yalnızca değeri değişecek değişkenler için **`let`** tercih edilmelidir. **`var`** kullanımı kesinlikle bırakılmalıdır.
* **Not Edilen Ödevler ve Sorular:**
  * `console.log(NaN === NaN)` ifadesinin neden `false` döndüğü.
  * Fiyat/Sepet senaryosu (3 ayrı kod adımı: ön çalışma, fiyat ekleme ve fiyat kontrolü ile geri gönderme).
  * Fonksiyonları çalışır hale getirmenin temel prensibi.

---

### 🌳 DOM (Document Object Model) Mimarisi *(2.jpeg)*
* **DOM Hiyerarşisi (Ağaç Yapısı):** `Window` ➔ `Document` ➔ `HTML` ➔ (`Head` ➔ `Title` | `Body` ➔ `Header` / `Main` / `Section` / `div`).
* **Eleman Seçiciler:**
  * `getElementById("btn")`: Doğrudan ID üzerinden seçim.
  * `getElementsByClassName("btn")`: CSS sınıf adına göre seçim.
  * `querySelectorAll(".bot")` / `querySelectorAll("p")`: CSS sınıfı veya etiket adına göre toplu seçim.
  * `querySelector(".bot > h3")`: Karmaşık CSS seçicisi.
* **İçerik, Stil ve Sınıf Yönetimi:**
  * **`textContent`:** Sadece düz metni güvenli şekilde değiştirir (HTML çalıştırmadığı için **XSS** saldırılarına karşı güvenlidir).
  * **`innerHTML`:** HTML etiketlerini derleyerek içeriğe ekler (Kullanıcı girdisi ile kullanılırsa **XSS güvenlik açığı** oluşturur).
  * **`classList` Metodları:** `classList.add("aktif")`, `classList.remove("gizli")`, `classList.toggle("koyu-tema")`, `classList.contains("secili")` (varlık kontrolü).
  * **`style`:** Elemana doğrudan inline CSS uygular (ör. `style.backgroundColor = "white"`).
* **Olay Dinleyiciler (`addEventListener`):** `click`, `submit`, `input`, `change`, `keydown` olayları.

---

### 📦 Dizi İşlemleri & Mutasyon Ayrımı *(3.jpeg)*
* **Orijinal Diziyi Değiştiren Metodlar (Mutating):**
  * `push(item)`: Sona eleman ekler.
  * `pop()`: En sondaki elemanı siler ve silinen elemanı döner.
  * `unshift(item)`: Başa eleman ekler.
  * `shift()`: En baştan eleman siler.
  * `splice(başlangıç, adet, yeniler)`: Belirtilen indeksten eleman siler veya araya yeni eleman ekler.
* **Orijinal Diziyi Bozmayan Metodlar (Non-mutating):**
  * `slice(başlangıç, bitiş)`: Belirli aralığı kesip yeni dizi döner.
  * `concat(dizi2)`: İki diziyi birleştirir.
  * `includes(aranan)`: Elemanın dizide var olup olmadığını kontrol eder (`true`/`false`).
  * `indexOf(aranan)`: Elemanın indeksini döner (bulamazsa `-1`).
* **Pratik Ödev Notları:**
  1. Kodların satır satır ne işe yaradığının açıklanması.
  2. Form üzerinden ürün ekleme ve listeden ürün silme işlemleri.
  3. E-Ticaret kart yapısı oluşturma (ürün listeleme, ekleme/silme, kategoriye bölme).

---

### ⚡ JavaScript Asenkron Mimarisi & Event Loop *(4.jpeg)*
* **Senkron İşlem:** Kodlar sırasıyla yürütülür; uzun süren bir işlemde (ör. 3 saniyelik veri çekme) ekran ve kullanıcı arayüzü kilitlenir.
* **Asenkron İşlem:** Ağır işlemler arka planda yürütülür, işlem tamamlanınca callback tetiklenir; bu sırada UI (butonlar, animasyonlar) çalışmaya devam eder.
* **Event Loop (Olay Döngüsü) Bileşenleri:**
  1. **Call Stack (Çağrı Yığını):** Kodların LIFO (*Last In, First Out*) mantığıyla sırayla çalıştırıldığı tek kanallı yapı.
  2. **Web APIs:** Tarayıcıya havale edilen ağır işlemler (`setTimeout`, `fetch`, DOM olayları).
  3. **Callback Queue (Görev Kuyruğu):** `setTimeout` gibi zamanlayıcıların süresi dolunca sıraya girdiği yer.
  4. **Microtask Queue (Mikro Görev Kuyruğu):** `Promise` ve `async/await` gibi yüksek öncelikli işlemlerin girdiği alan.
  5. **Event Loop Mekanizması:** Call Stack boşaldığında, öncelikle **Microtask Queue**'daki, ardından **Callback Queue**'daki görevleri Call Stack'e aktarır.

---

### 💻 Kod Örnekleri ve Asenkron Akış Notları *(5.jpeg)*
* `console.log("1. sıra klinik bilgi alındı")` gibi senkron adımlarla başlayıp zamanlayıcılarla (`setTimeout`) devam eden yapı.
* **Mimari İlke:** Kod yapısı parçalı ve yönetilebilir olmalı, iş mantıkları callback veya Promise yapılarıyla bağlanmalıdır (ör. `ciltTipiAnalizEt` ➔ `uygunSerumBelirle` ➔ `fatura/stokKontrol`).
* `async / await` yapısı ile `new Promise((resolve, reject) => { ... })` döndüren fonksiyon kalıpları.

---

# 📘 2. BÖLÜM: Sunum Kaynağı Detaylı Çalışma Notları (*js-temelleri.pptx*)

### 1. Değişkenler, Veri Tipleri & Kapsam (Scope)
* **Veri Tipleri:** JavaScript dinamik tipli bir dildir. 
  * **7 İlkel (Primitive) Tip:** `String`, `Number`, `BigInt`, `Boolean`, `undefined`, `null`, `Symbol`.
  * **Karmaşık Tip:** `Object` (Diziler, fonksiyonlar ve tarihler de birer nesnedir).
* **Tip Kontrolü:** `typeof null` tarihsel bir hata nedeniyle `'object'` döndürür. Dizilerin kontrolü için `Array.isArray([])` kullanılmalıdır.
* **Hoisting & Temporal Dead Zone:** `var` ile tanımlanan değişkenler yukarı taşınır ve ilk değeri `undefined` olur. `let` ve `const` ise tanımlandıkları satıra kadar erişilemez durumda kalır (ReferenceError verir).

### 2. Operatörler & Kontrol Akışı
* **Karşılaştırma:** `==` gevşek eşitlik sağlayıp otomatik tip dönüşümü yapar. Tip ve değer kontrolünü birlikte yapan katı eşitlik **`===`** daima tercih edilmelidir.
* **Modern Operatörler:**
  * **Nullish Coalescing (`??`):** Yalnızca `null` veya `undefined` durumunda sağdaki değeri alır.
  * **Optional Chaining (`?.`):** Hiyerarşik nesnelerde `undefined` veya `null` hatası almadan güvenli erişim sağlar (`obj?.ozellik?.deger`).
* **Döngüler:** `for...of` dizi değerleri üzerinde dönerken, `for...in` nesne anahtarları (key) üzerinde döner.

### 3. Fonksiyonlar & İleri Seviye Konseptler
* **Fonksiyon Türleri:** Declarative (bildirimsel), Expression (ifade) ve Arrow (ok) fonksiyonlar.
* **`this` Bağlamı:** Arrow fonksiyonlarda `this` bulunduğu dış kapsama (lexical) bakarken, normal fonksiyonlarda çağıran nesneye bağlıdır.
* **Closure (Kapatma):** Bir iç fonksiyonun, dışındaki fonksiyon çalışmasını bitirse dahi onun değişkenlerine erişmeye devam edebilmesidir.
* **IIFE:** Tanımlandığı anda anında çalışan fonksiyon bloklarıdır `(function() { ... })()`.

### 4. Dizi & Nesne Metodları
* **Dizi Dönüştürücüler:** `map()` (yeni dizi üretir), `filter()` (şarta uyanları süzer), `reduce()` (tek bir değere indirger), `find()` (ilk uyanı bulur), `flat()` (iç içe dizileri düzleştirir).
* **Nesne Metodları:** `Object.keys()`, `Object.values()`, `Object.entries()`, `Object.assign()`, `Object.freeze()` (nesneyi salt okunur yapar) ve `structuredClone()` (derin kopya oluşturur).

### 5. DOM & Olay Yönetimi
* Eleman ekleme işlemlerinde `innerHTML` yerine **`textContent`** veya **`createElement()` / `appendChild()`** kullanılmalıdır.
* **Event Delegation:** Her alt elemana ayrı ayrı dinleyici eklemek yerine, olayları kapsayıcı (parent) elemandan dinleyerek performans kazanma tekniğidir.

### 6. Asenkron JavaScript (Promise & Async/Await)
* JavaScript tek iş parçacıklıdır (*single-threaded*).
* **Promise Yapıları:** `Promise.all()` (hepsi tamamlanınca), `Promise.race()` (ilk biten), `Promise.any()` (ilk başarılı olan).
* **Fetch API:** Sunucudan veri çekmek/göndermek için kullanılır, `try/catch` blokları ile hata kontrolü yapılır.

### 7. ES6+ ve Modern JS Özellikleri (ES2020 - ES2024)
* **Template Literals:** Backtick (`` ` ``) kullanarak dinamik metin birleştirme.
* **Destructuring & Spread/Rest:** Dizi ve nesne parçalama, `...` operatörü ile kopyalama/birleştirme.
* **Yeni Özellikler:** `Array.at(-1)` (sondan eleman alma), `Object.hasOwn()`, mantıksal atamalar (`||=`, `&&=`, `??=`).

### 8. OOP & Sınıflar (Class)
* ES6 sınıfları, prototip (*prototype*) zinciri üzerine kurulmuş sentaktik bir şekerdir.
* Özel alanlar **`#`** simgesi ile tanımlanır (ör. `#ad`).
* `extends` ve `super()` ile kalıtım sağlanır.

### 9. Hata Yönetimi & Performans
* `try / catch / finally` yapısı ile özel hatayı yönetme (`extends Error`).
* **Performans İpuçları:**
  * Döngülerin içinde DOM erişimi yapmaktan kaçınılmalıdır.
  * Arama girdileri için **Debounce**, kaydırma (scroll) olayları için **Throttle** teknikleri uygulanmalıdır.

---





---

### 1. Görsel Notlardaki Özel Soru ve Ödevlerin Detaylı Analizi

#### A. `console.log(NaN === NaN)` Neden `false` Döndürür?
* **IEEE 754 Standart Kuralı:** JavaScript'te `NaN` ("Not a Number" / Sayı Değil), matematiksel olarak tanımlanamayan veya geçersiz bir işlemin sonucunu temsil eder (örneğin `"metin" / 5` veya `Math.sqrt(-1)`).
* **Kendisine Eşit Olmama İlkesi:** IEEE 754 float standartına göre `NaN`, dünyadaki tüm geçersiz sonuçları temsil ettiği için **kendisi dahil hiçbir değere eşit değildir**. İki farklı geçersiz işlemin sonucu birbirine eşit sayılamaz.
* **Kontrol Yöntemi:** Bir değerin `NaN` olup olmadığını `===` ile kontrol edemezsiniz; bunun yerine **`Number.isNaN(deger)`** veya **`isNaN(deger)`** metodunu kullanmanız gerekir.

#### B. Fonksiyonları Çalışır Hale Getirmenin Mantığı ("Gece-Gündüz" Tetikleme)
* Fonksiyonlar bildirildiklerinde bellek adresinde pasif bir şablon olarak beklerler.
* Fonksiyonu aktif duruma geçirmek (çalıştırmak) için fonksiyon adının yanına **çağrı operatörü `()`** eklenmelidir (`fonksiyonAdi()`).
* **Tetikleme Senaryoları:** Fonksiyonlar senkron olarak doğrudan çağrılabileceği gibi; kullanıcı etkileşimleri (`click`, `submit`), zamanlayıcılar (`setTimeout`) veya ağ isteklerinin tamamlanmasıyla (Event Loop üzerinden) otomatik olarak tetiklenir.

#### C. Fiyat / Sepet Mimarisinin 3 Aşamalı Kod Mantığı
Ders notundaki sepet senaryosu şu 3 temel aşamadan oluşur:
1. **Ön Çalışma (Sepet / Ürün Durumu Başlatma):** Değişkenlerin ve dizi/nesne yapılarının tanımlanması (`const sepet = []`, `let toplamFiyat = 0`).
2. **Fiyat / Ürün Ekleme:** `push()` gibi mutasyon metodlarıyla diziye eleman eklenmesi ve sepet tutarının güncellenmesi (`sepet.push(urun)`, `toplamFiyat += urun.fiyat`).
3. **Fiyat Kontrolü ve Geri Gönderme:** Bütçe veya stok kontrolü yapılarak kullanıcıya `return` ile yanıt veya hata mesajı döndürülmesi.

#### D. Görsel 5'teki Asenkron Klinik / Randevu Senaryosu
Görseldeki el yazısı akışında gerçek hayat iş mantığı şu adımlarla kurgulanmıştır:
* **Adım 1:** `ciltTipiAnalizEt(danisanId)` ➔ Analiz sonucuna göre uygun tedavi belirlenir.
* **Adım 2:** `uygunSerumBelirle(analizSonucu)` ➔ Kullanılacak ürün/serum tespit edilir.
* **Adım 3:** `stokFaturaKontrol(serumId)` ➔ Fatura kesilir ve stok güncellenir.
* **Promise Döndüren Yapı:** `randevuOlustur` fonksiyonu `return new Promise((resolve, reject) => { ... })` kalıbı ile çalışır ve şablon metinler (Template Literals: `` `... \${danisanAd} ...` ``) kullanarak işlemin sonucunu bildirir.

---

### 2. Mimari ve Çalışma Prensipleri (Derinlemesine)

#### A. JavaScript Derleme & Bellek Mimarisi
* **JIT (Just-In-Time) Derleme:** V8 motoru (C++ ile yazılmıştır) JavaScript kodunu yorumlarken aynı anda arka planda sık çalışan blokları makine koduna derler ve optimize eder.
* **Hoisting (Yukarı Taşınma) & Temporal Dead Zone (TDZ):**
  * `var` ile tanımlanan değişkenler bildirim aşamasında en üste taşınır ve ilk değer olarak `undefined` alır.
  * `let` ve `const` da yukarı taşınır ancak **Temporal Dead Zone (Geçici Ölü Bölge)** içinde kalırlar. Tanımlandıkları satıra gelmeden erişilmeye çalışılırsa `ReferenceError` fırlatırlar.
* **Scope (Kapsam) Farkı:**
  * `var` ➔ **Function Scope** (Fonksiyon dışındaki `if` veya `for` bloklarının dışına sızar).
  * `let` ve `const` ➔ **Block Scope** (Sadece süslü parantezler `{}` içinde yaşar, dışarıya sızmaz).

#### B. DOM, Güvenlik (XSS) ve Olay Performansı
* **XSS (Cross-Site Scripting) Tehlikesi:** Kullanıcıdan alınan veriler `innerHTML` ile sayfaya basılırsa, kötü niyetli kişiler HTML içine `<script>` veya `onload` kodları enjekte edip kullanıcı oturumlarını çalabilir.
* **Güvenli Yaklaşım:** Düz metin güncellemelerinde daima **`textContent`** kullanılmalıdır. HTML elemanı eklenecekse `document.createElement()` ve `appendChild()` tercih edilmelidir.
* **Event Delegation (Olay Delegasyonu):** Dinamik bir listedeki 1000 elemanın her birine ayrı ayrı `addEventListener` eklemek bellek sızıntısına yol açar. Bunun yerine olay kapsayıcı üst elemana (`<ul>`) eklenir ve `e.target` ile tıklanan alt eleman tespit edilir.

#### C. Dizi Metodlarında Mutasyon (Değişim) Disiplini
* **Mutasyona Uğratanlar (Orijinal Diziyi Bozanlar):** `push()`, `pop()`, `unshift()`, `shift()`, `splice()`.
* **Orijinal Diziyi Korumalı Döndürenler (Immutability / Saf Metodlar):** `slice()`, `concat()`, `map()`, `filter()`, `reduce()`, `flat()`. Modern JavaScript'te verilerin yanlışlıkla değiştirilmesini önlemek için doğrudan mutasyondan kaçınılmalıdır.

#### D. Event Loop (Olay Döngüsü) Öncelik Sıralaması
Tarayıcıdaki yürütme önceliği şu şekildedir:
1. **Call Stack (Çağrı Yığını):** Senkron kodlar LIFO mantığıyla anında çalışır.
2. **Microtask Queue (Mikro Görev Kuyruğu - Yüksek Öncelik):** `Promise.then()`, `catch()`, `async/await` görevleri.
3. **Callback / Macrotask Queue (Görev Kuyruğu - Standart Öncelik):** `setTimeout`, `setInterval`, DOM tıklama olayları.
* **Altın Kural:** Call Stack boşaldığında, Event Loop öncelikle **Microtask Queue içindeki TÜM görevleri** bitirir, ardından Callback Queue'dan tek bir görev alıp Call Stack'e aktarır.

---

### 3. Modern JS (ES6+ / ES2024) ve Performans İpuçları

* **Optional Chaining (`?.`) & Nullish Coalescing (`??`):**
  * `obj?.kullanici?.ad` ➔ Nesne derinliklerinde `undefined`/`null` hatası almadan güvenli okuma yapar.
  * `deger ?? "Varsayılan"` ➔ Sadece değer `null` veya `undefined` ise sağdaki değeri alır (örneğin `0` veya `""` gibi geçerli durumları bozmaz).
* **Sınıflarda Özel Alanlar (`#private`):** `class` yapılarında `#ad` şeklinde tanımlanan değişkenlere sınıf dışından erişilemez, tam kapsülleme (encapsulation) sağlar.
* **Debounce ve Throttle (Performans Optimasyonu):**
  * **Debounce:** Arama kutusuna yazı yazılırken her harfte değil, kullanıcı yazmayı bitirip belirli bir süre bekledikten (ör. 300ms) sonra isteği tetikler.
  * **Throttle:** Sayfa kaydırma (scroll) gibi çok sık tetiklenen olayların belirli zaman aralıklarıyla (ör. 100ms'de bir) çalışmasını sağlayarak tarayıcının kilitlenmesini önler.

---

`js_ilk.html` dosyanızdaki tüm JavaScript kod bloklarını mantıksal bölümlere ayırarak, **kodun ne anlama geldiğini (kavramsal yapısını)** ve **konsolda/ekranda ne işe yarayıp nasıl bir çıktı ürettiğini** detaylıca açıklıyorum:

---

### 1. BÖLÜM: Değişken Kapsamı (Scope) ve Değiştirilemezlik (`const`)

```javascript
// 1. var felaketi parantez dinlemez dışarıya sızar
if(true){
    var tehlikeliSayi=999;
}
console.log("var sızdı mı?",tehlikeliSayi);

//2. let ve const kalkanı: Süslü parantez bir oda çıkış yasak çıkamaz
if(true){
    let guvenliSayi=42;
    const PI=3.1415;
    console.log("oda içi",guvenliSayi,PI);
}

// 3. Const değiştirilmezlik kuralı
const API_URL="https://www.kodusta.com/v1";
const arac={marka:"Togg",model:"T10x"};
arac.renk="Beyaz";
arac={baska:"obje"}; // HATA!
```

* **Ne Anlama Geliyor?**
  * **`var` (Function Scope):** `if` bloğunun süslü parantezlerini `{}` dinlemez, dışarı sızar ve küresel alana yayılır.
  * **`let` / `const` (Block Scope):** Tanımlandıkları süslü parantez `{}` bloğunun dışına asla çıkamazlar.
  * **`const` Obje Mutasyonu:** `const` ile tanımlanan bir objenin bellek adresi sabittir; dolayısıyla objenin kendisini tamamen değiştiremezsiniz (`arac = {}` yasaktır). Ancak objenin **içindeki özellikleri güncelleyebilir veya yeni özellik ekleyebilirsiniz** (`arac.renk = "Beyaz"` serbesttir).
* **Konsolda / Ekranda Ne İşe Yarar?**
  * `console.log("var sızdı mı?", tehlikeliSayi)` ➔ **`var sızdı mı? 999`** çıktısını verir (Kapsam dışından erişilebildiğini gösterir).
  * `console.log("oda içi", guvenliSayi, PI)` ➔ **`oda içi 42 3.1415`** çıktısını verir.
  * `arac.renk = "Beyaz"` ➔ `arac` nesnesine renk alanını ekler (`{marka: "Togg", model: "T10x", renk: "Beyaz"}`).
  * `arac = {baska: "obje"}` ➔ Konsolda **`Uncaught TypeError: Assignment to constant variable`** hatası fırlatır ve kodun çalışmasını durdurur.

---

### 2. BÖLÜM: Veri Tipleri ve `typeof` Kontrolü

```javascript
const isim="Selahaddin";            // String (Metin)
const bataryaKapasite=88.5;        // Number (Ondalıklı/Tam Sayı)
const sarjTamamlandi=false;        // Boolean (Mantıksal: true/false)
let sonrakiRandevu;                // undefined (Tanımlanmamış)
const servisNotu=null;             // null (Bilinçli boş)
const büyükSayi=64727638268745238n; // BigInt (Büyük tam sayı)
const gizliAnahtar=Symbol("id");   // Symbol (Eşsiz kimlik)

console.log(typeof isim);
console.log(typeof bataryaKapasite);
console.log(typeof sarjTamamlandi);
console.log(typeof sonrakiRandevu);
console.log(typeof servisNotu);
```

* **Ne Anlama Geliyor?**
  * JavaScript'teki 7 ilkel (primitive) veri tipini tanımlar ve `typeof` operatörü ile bellektek tipini sorgular.
  * `undefined`: Değişken bildirimi yapılmış ama henüz değer atanmamış kutudur.
  * `null`: Geliştiricinin bilinçli olarak "burası boş" dediği değerdir.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * Sırasıyla şu metinleri konsola yazdırır:
    * **`string`**
    * **`number`**
    * **`boolean`**
    * **`undefined`**
    * **`object`** *(Not: `typeof null` ifadesinin `object` dönmesi JavaScript'in ilk sürümlerinden kalan tarihsel bir bug'dır).*

---

### 3. BÖLÜM: Otomatik Tip Çevrimi (Implicit Coercion)

```javascript
console.log("5"+2);    // "52"
console.log("5"-2);    // 3
console.log("5"*"4");  // 20
console.log("bes"*2);  // NaN
```

* **Ne Anlama Geliyor?**
  * JavaScript zayıf tipli (weakly typed) bir dildir; farklı tipleri işleme soktuğunuzda otomatik dönüştürmeye çalışır.
  * **`+` Operatörü:** Yanında string metin varsa önceliği metin birleştirmeye (*string concatenation*) verir.
  * **`-` ve `*` Operatörleri:** Metinleri matematiksel sayıya dönüştürmeye zorlar.
  * Metin sayıya dönüştürülemiyorsa (`"bes"` gibi) işlem başarısız olur ve `NaN` (*Not a Number*) döner.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * Sırasıyla ekrana yazar:
    * **`"52"`** (Metin olarak birleşti)
    * **`3`** (Sayıya dönüştü ve çıkardı)
    * **`20`** (İki metin de sayıya dönüştü ve çarpıldı)
    * **`NaN`** (Matematiksel geçersiz işlem)

---

### 4. BÖLÜM: `NaN` (Not a Number) Özel Durum Kontrolü

```javascript
console.log(typeof NaN);
console.log(NaN === NaN);
console.log(Number.isNaN(NaN));
```

* **Ne Anlama Geliyor?**
  * `NaN`, mantıksal olarak geçersiz bir matematiksel sonucu temsil eder ancak tipi `number`'dır.
  * IEEE 754 standardı gereği `NaN`, **kendisi dahil hiçbir şeye eşit değildir**.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * Sırasıyla konsol çıktısı:
    * **`"number"`**
    * **`false`** (Eşitlik kontrolü yapılamaz)
    * **`true`** (`Number.isNaN()` ile doğru ve profesyonel kontrol yöntemi).

---

### 5. BÖLÜM: Manuel Tip Dönüştürme (Explicit Conversion)

```javascript
const stringFiyat="1473.33";
const sayiFiyat=Number(stringFiyat);
const pixelDegeri=parseInt("48px",10);
const metinSayi=String(2026);
```

* **Ne Anlama Geliyor?**
  * Metin olarak gelen verileri profesyonel ve güvenli yoldan dönüştürmeyi sağlar.
  * `Number()`: Metni doğrudan ondalıklı sayıya dönüştürür.
  * `parseInt("48px", 10)`: Metnin başındaki sayısal kısmı alır (`48`), metin karakterine (`px`) geldiğinde okumayı keser. İkinci parametre olan `10`, 10'luk sayı tabanını ifade eder.
  * `String()`: Veriyi metne dönüştürür.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * `stringFiyat` ➔ **`"1473.33"`** (Metin)
  * `sayiFiyat` ➔ **`1473.33`** (Hesaplanabilir sayı)
  * `pixelDegeri` ➔ **`48`** (Sayı)
  * `metinSayi` ➔ **`"2026"`** (Metin)

---

### 6. BÖLÜM: Katı Eşitlik (`===`) vs Gevşek Eşitlik (`==`)

```javascript
console.log(5 == "5");        // true
console.log(5 === "5");       // false 

console.log(0 == false);      // true
console.log(0 === false);     // false 
console.log(null == undefined); // true
console.log(null === undefined);// false
```

* **Ne Anlama Geliyor?**
  * **`==` (Gevşek Eşitlik):** Tipleri eşitlemek için arka planda otomatik dönüşüm yapar (Hata yapmaya çok elverişlidir, asla kullanılmamalıdır).
  * **`===` (Katı Eşitlik):** Hem **değeri** hem de **bellek/veri tipini** kontrol eder.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * `5 == "5"` ➔ **`true`** (Metin olan "5"'i sayı yapar).
  * `5 === "5"` ➔ **`false`** (biri `number`, diğeri `string`).
  * `0 == false` ➔ **`true`** (`false` değerini `0` sayısına çevirir).
  * `0 === false` ➔ **`false`** (biri `number`, diğeri `boolean`).
  * `null === undefined` ➔ **`false`** (farklı veri tipleri).

---

### 7. BÖLÜM: Metin Birleştirme ve Template Literals (ES6)

```javascript
const kullanici="Ersa Ergün";
const bakiye=1000;
const harcama=1000;

// Eski Yöntem (String Concatenation)
const eskiMesaj="Sayın "+ kullanici +", Kalan Bakiyeiz:"+ (bakiye-harcama) +"TL'dir."

// Modern Yöntem (Template Literals - Backtick)
const modernMesaj=`Sayın \${kullanici},
Bugünkü Harcamanız: \${harcama}£,
Kalan Bakiyeniz: \${bakiye-harcama}£
Durum:\${bakiye-harcama>1000 ? "Güvenli Bakiye" : "Kritik Bakiye"}`;
```

* **Ne Anlama Geliyor?**
  * Backtick (`` ` ``) sembolü ile tanımlanan Template Literals, metin içinde `${}` ifadeleriyle doğrudan değişken yazmayı, matematiksel işlem yapmayı ve ternary (üçlü) şart operatörü çalıştırmayı sağlar.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * `eskiMesaj` ➔ **`Sayın Ersa Ergün, Kalan Bakiyeiz:0TL'dir.`**
  * `modernMesaj` ➔ Konsolda alt alta satırlar halinde şu şık çıktıyı verir:
    ```text
    Sayın Ersa Ergün,
    Bugünkü Harcamanız: 1000£,
    Kalan Bakiyeniz: 0£
    Durum:Kritik Bakiye
    ```
    *(Kalan bakiye `0` olduğu ve `0 > 1000` şartı sağlanmadığı için ternary operatör "Kritik Bakiye" sonucunu üretir).*

---

### 8. BÖLÜM: Koşullu Durum Kontrolü (`if - else if`)

```javascript
const bataryaSeviyesi=30;
const istasyonUygunmu=true;
const bakiyeTl=100;
const minimumGirisTutari=500;

if(!istasyonUygunmu){
    console.log('İstasyon şuanda Servis dışı veya mesgul');
}else if(bakiyeTl<minimumGirisTutari){
    console.log(`bakiyeyetersiz! en az${minimumGirisTutari}gereklidir.Mevcut: ${bakiyeTl} £`);
}
```

* **Ne Anlama Geliyor?**
  * `!istasyonUygunmu` ➔ Değil (`NOT`) operatörüdür. `istasyonUygunmu` değeri `true` olduğu için `!true` ➔ `false` olur ve ilk `if` bloğu atlanır.
  * `else if (bakiyeTl < minimumGirisTutari)` ➔ `100 < 500` kontrolü **`true`** döndürdüğü için bu blok çalışır.
* **Konsolda / Ekranda Ne İşe Yarar?**
  * Konsola tam olarak şu mesajı basar:
    **`bakiyeyetersiz! en az500gereklidir.Mevcut: 100 £`**

---






 **Karmaşık Nesne Yapılarını (Nested Objects)**, **Nesne Metotlarını (Methods)**, **`this` Anahtar Kelimesinin Kullanımını** ve **Dahili Nesne Yardımcılarını (`Object.keys`, `Object.values`)** kapsayan harika bir Nesne Yönelimli Programlama (OOP) örneğidir.

Aşağıda kodun ne anlama geldiğini, kavramsal yapısını ve konsolda/ekranda ne işe yarayıp nasıl çıktılar ürettiğini satır satır inceliyoruz:

---

### 1. BÖLÜM: Kodun Yapısal ve Kavramsal Anlamı

#### A. Karmaşık Nesne (Nested Object) Tanımlaması
* `const istasyonYonetim = { ... }`: Bir şarj istasyonuna ait tüm bilgileri tek bir çatı altında toplayan nesne (object) tanımıdır.
* **Farklı Veri Tiplerinin Bir Arada Kullanımı:**
  * Metin (`kod`, `ad`)
  * Sayı (`kapasiteSoket`)
  * Dizi (`aktifSoketler` ➔ Dizi uzunluğu `.length` ile soket sayısı dinamik ölçülür)
  * İç İçe Nesne (`tarife` ➔ Nesne içinde nesne barındırma)
  * Fonksiyonlar/Metotlar (`musaitlikRaporu`, `geceTarifesiHesapla`)

#### B. `this` Anahtar Kelimesi
* Fonksiyonlar bir nesnenin içinde tanımlandığında artık **metot** olarak adlandırılır.
* Metot içindeki **`this`**, çalıştığı ana nesneye (`istasyonYonetim`) işaret eder. Böylece nesne dışındaki değişkenlere ihtiyaç duymadan kendi içerisindeki `kapasiteSoket` veya `aktifSoketler` verilerine erişebilir.

#### C. `Object.keys()` ve `Object.values()` Dahili Metodları
* `Object.keys(nesne)`: Bir nesnenin tanımlı tüm **anahtar (key)** isimlerini dizi olarak toplar.
* `Object.values(nesne)`: Bir nesnenin içerdiği tüm **değerleri (values)** dizi olarak toplar.

---

### 2. BÖLÜM: Satır Satır Kod Analizi ve Konsol/Ekran Çıktıları

```javascript
const istasyonYonetim = {
    kod: "TR-IST-006",
    ad: "Kadıköy Dc Hızlı Şarj",
    kapasiteSoket: 4,
    aktifSoketler: ["Soket-A", "Soket-B"],
    tarife: {
        birimTl: 12,
        geceIndırımYuzdesi: 20
    },
```
* **Anlamı:** İstasyonun temel özellikleri ve `tarife` adında iç içe geçmiş bir alt nesne tanımlanıyor. Toplam 4 soket var ve şu an 2 tanesi dolu (`"Soket-A"`, `"Soket-B"`).

---

```javascript
    musaitlikRaporu: function(){
        const bostaAdet = this.kapasiteSoket - this.aktifSoketler.length;
        return `${this.ad} istasyonunda ${bostaAdet} adet soket boştadır.`;
    },
```
* **Anlamı:** İstasyonun boş soket sayısını hesaplayan metot. 
* `this.kapasiteSoket` (4) değerinden `this.aktifSoketler.length` (2) değerini çıkarır (`4 - 2 = 2`) ve şablon metin (Template Literal) ile sonucu döner.
* **Çalıştırılması:** `console.log(istasyonYonetim.musaitlikRaporu());`
* **Konsol Çıktısı:**
  ```text
  Kadıköy Dc Hızlı Şarj istasyonunda 2 adet soket boştadır.
  ```

---

```javascript
    geceTarifesiHesapla: function(){
        const indirim = this.tarife.birimTl * (this.tarife.geceIndirimYuzdesi / 100);
        return this.tarife.birimTl - indirim;
    }
```
* **Anlamı:** Gece indirimli birim fiyatını hesaplayan metot. 12 TL üzerinden %20 indirim hesaplayıp düşer (`12 - 2.4 = 9.6`).
* **Çalıştırılması:** `console.log("Gece Birim Fiyat", istasyonYonetim.geceTarifesiHesapla(), " ₺");`
* **Konsol Çıktısı:**
  ```text
  Gece Birim Fiyat 9.6  ₺
  ```

---

```javascript
console.log("Keys", Object.keys(istasyonYonetim));
```
* **Anlamı:** `istasyonYonetim` nesnesinin ana dizinindeki tüm key (anahtar) isimlerini dizi olarak filtreleyip konsola yazdırır.
* **Konsol Çıktısı:**
  ```javascript
  Keys ["kod", "ad", "kapasiteSoket", "aktifSoketler", "tarife", "musaitlikRaporu", "geceTarifesiHesapla"]
  ```

---

```javascript
console.log("Values", Object.values(istasyonYonetim.tarife));
```
* **Anlamı:** Doğrudan `istasyonYonetim.tarife` alt nesnesinin değerlerini (`12` ve `20`) alarak diziye dönüştürür.
* **Konsol Çıktısı:**
  ```javascript
  Values
  ```

---

### ⚠️ Kodda Küçük Bir Yazım İnceliği (Aşırı Kritik İpucu)

Kod bloğunda gözden kaçabilecek küçük bir **harf uyumsuzluğu / Türkçe karakter duyarlılığı** bulunmaktadır:
* Nesne tanımı içinde key ismi büyük 'I' harfiyle **`geceIndırımYuzdesi`** olarak yazılmış.
* Ancak `geceTarifesiHesapla` metodunun içinde küçük 'i' harfiyle **`this.tarife.geceIndirimYuzdesi`** olarak çağrılmış.

JavaScript büyük/küçük harfe ve Türkçe karakterlere duyarlı (`case-sensitive`) olduğu için `this.tarife.geceIndirimYuzdesi` ifadesi `undefined` dönecektir ve matematiksel işlem sonucunda **`NaN` (Not a Number)** hatası üretebilir.

* **Düzeltme Önerisi:** Key adını `geceIndirimYuzdesi` (küçük i) şeklinde güncellerseniz kod sorunsuz `9.6 ₺` çıktısını verecektir.

---



modern JavaScript (ES6+) dünyasının en güçlü, en temiz ve özellikle **React / Vue gibi modern frontend kütüphanelerinde sıklıkla kullanılan 3 temel özelliğini** kapsar:

1. **Destructuring (Yapı Çözme / Parçalama)**
2. **Rest Operatörü (`...`)**
3. **Spread Operatörü (`...`)**

Şimdi kodunuzu konularına göre bölümlere ayırarak satır satır ve kavramsal olarak inceliyoruz:

---

### 1. BÖLÜM: Nesne (Object) Destructuring ve Varsayılan Değerler

```javascript
const aracVerisi = {
    marka: "Togg",
    model: "T10X",
    yil: 2026,
    batarya: {
        kapasiteKwh: 88.5,
        kimya: "NMC",
        garantiYil: 8
    },
    renk: "Gece Mavisi"
};

// Eski Yöntem
// const marka = aracVerisi.marka;
// const model = aracVerisi.model;

// Modern ES6 Yöntemi
const { marka, model, renk = "Beyaz" } = aracVerisi;
console.log(`Araç: ${model} | Renk: ${renk}`);
```

* **Ne Anlama Geliyor?**
  * **Eski Yöntem:** Bir nesne içindeki her bir özelliğe tek tek `aracVerisi.marka`, `aracVerisi.model` şeklinde erişip ayrı ayrı değişkenlere atamak gerekiyordu.
  * **Modern Yöntem (Destructuring):** Süslü parantez `{}` kullanarak tek bir satırda nesne içindeki anahtarları (keys) çıkarıp aynı isimde bağımsız değişkenlere dönüştürür.
  * **Varsayılan Değer (`renk = "Beyaz"`):** Eğer `aracVerisi` içinde `renk` alanı tanımlanmamış (`undefined`) olsaydı, değişken otomatik olarak `"Beyaz"` değerini alacaktı. Ancak nesne içinde `renk: "Gece Mavisi"` tanımlı olduğu için tanımlı olan değer öncelik alır.
* **Konsol Çıktısı:**
  ```text
  Araç: T10X | Renk: Gece Mavisi
  ```

---

### 2. BÖLÜM: İç İçe Nesne Parçalama ve Yeniden İsimlendirme (Renaming)

```javascript
const { batarya: { kapasiteKwh: bataryaBoyutu, kimya } } = aracVerisi;
console.log(`Batarya ${bataryaBoyutu} Kwh, Hücre Kimyasi: ${kimya}`);
```

* **Ne Anlama Geliyor?**
  * **İç İçe Geçiş:** `aracVerisi` içindeki `batarya` alt nesnesine doğrudan ulaşıp onun içindeki özellikleri tek satırda çıkarır.
  * **Yeniden İsimlendirme (`kapasiteKwh: bataryaBoyutu`):** Nesnedeki orijinal key adı `kapasiteKwh`'tır. Ancak koddaki değişken adını değiştirmek istediğimizde `orijinalIsim: yeniIsim` yapısını kullanırız. Artık `kapasiteKwh` adında değil, `bataryaBoyutu` adında bir değişkenimiz olur.
* **Konsol Çıktısı:**
  ```text
  Batarya 88.5 Kwh, Hücre Kimyasi: NMC
  ```

---

### 3. BÖLÜM: Fonksiyon Parametrelerinde Destructuring (React Props Mantığı)

```javascript
const araciEkranaBas = ({ marka, model, batarya: { kapasiteKwh } }) => {
    console.log(`Gelen Araç ${marka} ${model} [${kapasiteKwh}kwh]`);
};
araciEkranaBas(aracVerisi);
```

* **Ne Anlama Geliyor?**
  * Fonksiyon parametre kısmına tüm `aracVerisi` nesnesini almak yerine, **doğrudan ihtiyaç duyduğumuz alanları `{}` içinde parçalayarak alırız**.
  * Bu kullanım, React kütüphanesinde bileşenlere gelen **`props`** verisini karşılamanın standart ve profesyonel yoludur.
* **Konsol Çıktısı:**
  ```text
  Gelen Araç Togg T10X [88.5kwh]
  ```

---

### 4. BÖLÜM: Dizi (Array) Destructuring ve Rest Operatörü (`...`)

```javascript
const koordinatlar = [41.0082, 28.9785];
const [enlem, boylam] = koordinatlar;

const puanlar =;
const [birinci, ikinci, ...kalanlar] = puanlar;
console.log("Şampiyon", birinci, "İkinci", ikinci, "Kalanlar", kalanlar);
```

* **Ne Anlama Geliyor?**
  * **Dizi Destructuring:** Dizilerde sıralama önemli olduğu için köşeli parantez `[]` kullanılır. Sırasıyla 0. indeksteki eleman `enlem` (`41.0082`), 1. indeksteki eleman `boylam` (`28.9785`) değişkenine atanır.
  * **Rest Operatörü (`...kalanlar`):** İlk iki sırayı `birinci` (95) ve `ikinci` (88) olarak aldıktan sonra, geriye kalan tüm dizi elemanlarını toplayıp `kalanlar` adında **yeni bir dizi** olarak bir araya getirir.
* **Konsol Çıktısı:**
  ```text
  Şampiyon 95 İkinci 88 Kalanlar
  ```

---

### 5. BÖLÜM: Nesnelerde Spread Operatörü (`...`) ile Kopyalama / Büyütme

```javascript
const temelTarife = {
    kdvOrani: 0.20,
    paraBirim: "TL",
    geceTarifesiVar: true
};

const guncelTarife = {
    ...temelTarife,
    birimFiyat: 11.50,
    paraBirimi: "TRY"
};

console.log("Yeni tarife Nesnesi", guncelTarife);
```

* **Ne Anlama Geliyor?**
  * **Spread Operatörü (`...temelTarife`):** `temelTarife` nesnesinin içindeki tüm özellikleri alır ve `guncelTarife` nesnesinin içine **açar/saçar (kopyalar)**.
  * Ardından `birimFiyat: 11.50` ve `paraBirimi: "TRY"` alanlarını ekleyerek yeni ve genişletilmiş bir nesne oluşturur.
* **Konsol Çıktısı:**
  ```javascript
  Yeni tarife Nesnesi {
    kdvOrani: 0.2,
    paraBirim: "TL",
    geceTarifesiVar: true,
    birimFiyat: 11.5,
    paraBirimi: "TRY"
  }
  ```

---

### 🔍 Kod içi Küçük Bir Detay Notu:
`temelTarife` nesnesinde key adı `paraBirim` (sonunda 'i' yok) olarak yazılmışken, `guncelTarife` eklemesinde `paraBirimi` (sonunda 'i' var) yazılmıştır. JavaScript bu iki ismi farklı gördüğü için `guncelTarife` nesnesinde hem `paraBirim: "TL"` hem de `paraBirimi: "TRY"` alanı birlikte yer almıştır. Eğer amacınız var olan anahtarı güncellemek olsaydı, ikisinin de adı aynı olmalıydı (`paraBirim: "TRY"` gibi).

---


Gönderdiğiniz bu JavaScript kodu, tam anlamıyla gerçek hayat bir **E-Ticaret / Sipariş Yönetimi Paneli (Dashboard)** uygulamasının temelini oluşturuyor. Kod; veri yapısı (state), DOM eleman seçicileri ve dizi metodları ile istatistik (KPI) güncelleme mantığını kapsıyor.

Aşağıda kodun ne anlama geldiğini, kavramsal yapısını, ekranda/konsolda ne işe yaradığını ve koddaki ufak düzeltmeleri adım adım inceliyoruz:

---

### 1. BÖLÜM: Veri Yapısı (Geçici Hafıza / State) ve ID Sayacı

```javascript
let orders = [
    { id: 1, name: "Sehpa", category: "Mobilya", price: 6500 },
    { id: 2, name: "Abajür", category: "Aydınlatma", price: 7500 },
    { id: 3, name: "Koltuk", category: "Mobilya", price: 8500 },
    { id: 4, name: "Bulaşık Makinası", category: "Mutfak", price: 10000 },
    { id: 5, name: "Ocak", category: "Mutfak", price: 15000 }
];

let nextId = orders.length + 1;
```

* **Ne Anlama Geliyor?**
  * **`orders` Dizisi:** Uygulamanın sahte veritabanıdır (Mock Data). İçinde her biri bir ürünü/siparişi temsil eden 5 adet nesne (object) barındırır.
  * **`nextId = orders.length + 1`:** Veritabanlarındaki **Auto-Increment (Otomatik Artan ID)** mantığıdır. Şu an dizide 5 eleman olduğu için `5 + 1 = 6` değerini alır. Yeni bir ürün eklendiğinde ID'si direkt `6` olacak ve ardından sayaç 1 artırılacaktır.
* **Ekranda Ne İşe Yarar?**
  * Sayfa ilk yüklendiğinde ekranda listelenecek olan ilk varsayılan kartların kaynağıdır.

---

### 2. BÖLÜM: DOM Elemanlarını Bağlama (`document.getElementById`)

```javascript
const orderContainer = document.getElementById('orderContainer');
const orderForm = document.getElementById('orderForm');
const searchInput = document.getElementById('searchInput');
const categoryFilter = document.getElementById('categoryFilter');
const kpiCount = document.getElementById('kpiCount');
const kpiTotal = document.getElementById('kpiTotal');
const kpiAvg = document.getElementById('kpiAvg');
const prodName = document.getElementById('prodName');
const prodCat = document.getElementById('prodCat');
const prodPrice = document.getElementById('prodPrice');
```

* **Ne Anlama Geliyor?**
  * Tarayıcı HTML belgesini okuyup DOM ağacını oluşturduktan sonra, JavaScript tarafında bu HTML elemanlarına erişmek için **`document.getElementById()`** seçicisi kullanılır.
* **Elemanların Ekranda/Kodda Üstlendiği Görevler:**
  * `orderContainer`: Ürün kartlarının içine dinamik olarak basılacağı ana kapsayıcı `<div>`.
  * `orderForm`: Yeni sipariş ekleme formu.
  * `searchInput` & `categoryFilter`: Arama kutusu ve kategori filtresi.
  * `kpiCount`, `kpiTotal`, `kpiAvg`: Sayfanın üst alanındaki 3 adet istatistik (KPI - Key Performance Indicator) kutusunun `<h3>` etiketleri.
  * `prodName`, `prodCat`, `prodPrice`: Form içindeki input/select kutuları.

---

### 3. BÖLÜM: KPI Güncelleme Fonksiyonu (`updateKPIs`) ve Erken Dönüş (Early Return)

```javascript
const updateKPIs = (dataList) => {
    kpiCount.textContent = dataList.length;

    if (dataList.length === 0) {
        kpiTotal.textContent = "0 ₺";
        kpiAvg.textContent = "0 ₺";
        return;
    }
```

* **Ne Anlama Geliyor?**
  * **Modüler Parametre Yapısı (`dataList`):** Fonksiyona parametre olarak `dataList` verilmesi harika bir mimaridir. Bu sayede fonksiyon hem tüm `orders` listesi geldiğinde hem de arama/kategori filtresi uygulandığında eldeki filtrelenmiş veriye göre kartları güncelleyebilir.
  * **`textContent` Güvenliği:** `textContent` kullanılarak sadece düz sayı/metin yazdırılır; böylece HTML derlenmez ve **XSS güvenlik açıkları** engellenmiş olur.
  * **Erken Dönüş (Early Return / Guard Clause):** `if (dataList.length === 0)` kontrolü ile liste boşsa toplam ve ortalamaya "0 ₺" yazılıp `return` edilir. Böylece boş dizide hesaplama yapmaya çalışıp hata alma (ör. 0'a bölünme hatası) riski ortadan kaldırılır.

---

### 4. BÖLÜM: `reduce` ile Toplam Hesaplama ve `toLocaleString` Formatı

```javascript
const total = dataList.reduce((acc, curr) => acc + curr.price, 0);
kpiTotal.textContent = `${total.toLocaleString("tr-TR")} ₺`;
```

* **Ne Anlama Geliyor?**
  * **`reduce()` Metodu:** Dizideki tüm elemanları tek bir sayısal değere dönüştürür. `acc` (accumulator / biriktirici) `0` değerinden başlar. Her adımda o anki ürünün fiyatı (`curr.price`) `acc` değerine eklenir.
  * **`toLocaleString("tr-TR")`:** Sayıları yerel para birimi formatına dönüştürür. Örneğin `47500` sayısını Türkçe standartlarına uygun şekilde binlik ayraç ekleyerek **`"47.500"`** metnine çevirir.

---

### 🛠️ Koddaki Ufak Düzeltmeler ve Tamamlanmış Hal

Gönderdiğiniz kod parçacığında yorum satırları arasına sıkışmış ve eksik kalmış 2 küçük nokta bulunmaktadır:

1. `const total = ...` hesaplaması yorum satırı içinde kaldığı için `total` değişkeni tanımlanmamış görünüyor.
2. `kpiTotal.textContent` satırı üst üste iki kez yazılmış; ikincisinin **`kpiAvg` (Ortalama Fiyat)** hesaplaması olması gerekir.

**Fonksiyonun Tam ve Hata Yapmayan Düzeltilmiş Hali:**

```javascript
const updateKPIs = (dataList) => {
    // 1. Toplam Kayıt Sayısı
    kpiCount.textContent = dataList.length;

    // 2. Liste Boşsa Sıfırla ve Çık (Early Return)
    if (dataList.length === 0) {
        kpiTotal.textContent = "0 ₺";
        kpiAvg.textContent = "0 ₺";
        return;
    }

    // 3. Toplam Tutarı Hesapla
    const total = dataList.reduce((acc, curr) => acc + curr.price, 0);
    kpiTotal.textContent = `${total.toLocaleString("tr-TR")} ₺`;

    // 4. Ortalama Ürün Fiyatını Hesapla (Toplam Tutar / Eleman Sayısı)
    const avg = total / dataList.length;
    kpiAvg.textContent = `${avg.toLocaleString("tr-TR", { maximumFractionDigits: 2 })} ₺`;
};
```

---


### Ortalama Fiyat Yuvarlama ve Formatlama

```
const avg = total / dataList.length;
kpiAvg.textContent = `${Math.round(avg).toLocaleString("tr-TR")} ₺`;

```

* **Ne Anlama Geliyor?**
  * **total / dataList.length** **:** Toplam sipariş tutarını listedeki eleman sayısına bölerek ortalama ürün fiyatını bulur.
  * **Math.round(avg)** **:** Ondalıklı çıkan ortalama fiyatı en yakın tam sayıya yuvarlar (örneğin `9400.66` yerine `9401` yapar).
  * **toLocaleString("tr-TR")** **:** Sayıyı Türkçe binlik nokta ayracıyla formatlar.
* **Ekranda Ne İşe Yarar?**
  * Sayfanın üstündeki **"Ortalama Ürün Fiyatı"** KPI kutusuna kuruş detaylarıyla göz yormayan, net ve şık bir fiyat yazar (Örn: **9.400 ₺**).

---

### 2\. BÖLÜM: Render Motoru Başlangıcı ve Arama Metni Temizleme

```
const renderOrders = () =&gt; {
    const term = searchInput.value.toLowerCase().trim();
    const selectedCat = categoryFilter.value;

```

* **Ne Anlama Geliyor?**
  * **renderOrders** **:** Ekrana ürün kartlarını çizen ana fonksiyondur.
  * **searchInput.value** **:** Kullanıcının arama kutusuna yazdığı metni okur.
  * **toLowerCase()** **:** Metni tamamen küçük harfe çevirir. Böylece kullanıcı "SEHPA", "Sehpa" veya "sehpa" yazsa da arama mantığı etkilenmez (Case-insensitive arama).
  * **trim()** **:** Metnin başındaki ve sonundaki gereksiz boşlukları temizler (" koltuk " ➔ "koltuk").
  * **categoryFilter.value** **:** Kategori açılır menüsünden (select) seçilen değeri alır (Örn: `"Mobilya"` veya `"ALL"`).
* **Ekranda Ne İşe Yarar?**
  * Filtreleme yapılmadan önce kullanıcı girdilerini standart ve hatasız bir formata getirir.

---

### 3\. BÖLÜM: `filter()` Metodu ile Çoklu Şartlı Arama

```
const filtered = orders.filter(order =&gt; {
    const matchesName = order.name.toLowerCase().includes(term);
    const mathesCategory = selectedCat === "ALL" || order.category === selectedCat;
    return matchesName &amp;&amp; mathesCategory;
});

```

* **Ne Anlama Geliyor?**
  * **orders.filter()** **:** Ana veritabanı dizisindeki her ürünü tek tek dolaşarak bir süzgeçten geçirir.
  * **includes(term)** **:** Ürün adının içinde aranan kelimenin geçip geçmediğini kontrol eder (`true`/`false`). Örneğin `"oc"` yazıldığında `"Ocak"` ürünü eşleşir.
  * **selectedCat === "ALL" || order.category === selectedCat** **:** Eğer kullanıcı "Tüm Kategoriler" (`ALL`) seçeneğindeyse HEPSİNİ kabul eder; değilse sadece seçilen kategoriye ait ürünleri kabul eder.
  * **matchesName &amp;&amp; mathesCategory** **:** Mantıksal **VE (** **&amp;&amp;** **)** operatörü ile ürünün **hem arama kelimesine hem de seçili kategoriye aynı anda uymasını** şart koşar.
* **Ekranda Ne İşe Yarar?**
  * Ana `orders` dizisini bozmadan, anlık filtreye uyan ürünlerden oluşan **filtered** **adında yeni ve geçici bir dizi** üretir.

---

### 4\. BÖLÜM: DOM Temizleme ve Boş Durum (Empty State) Yönetimi

```
orderContainer.innerHTML = "";

if (filtered.length === 0) {
    orderContainer.innerHTML = `
    <div>
        Kriterlere Uygun Ürün Bulunamadı
    </div>
    `;
    updateKPIs([]);
    return;
}

```

* **Ne Anlama Geliyor?**
  * **orderContainer.innerHTML = ""** **:** Yeni kartlar basılmadan önce konteyneri sıfırlar. Bu işlem yapılmazsa her arama yapıldığında yeni sonuçlar eski sonuçların altına eklenir ve ekranda mükerrer (kopya) kartlar oluşur.
  * **Empty State (Boş Durum) Kontrolü:** Filtreleme sonucunda hiçbir ürün bulunamadıysa (`filtered.length === 0`), kullanıcıya boş bir ekran göstermek yerine bilgilendirici bir HTML mesajı basar.
  * **updateKPIs([])** **&amp;** **return** **:** İstatistikleri sıfırlar ("0 ₺") ve `return` diyerek fonksiyonu burada keser. Böylece aşağıdaki kart oluşturma kodlarının boş yere çalışması engellenmiş olur (Erken Dönüş / Guard Clause).
* **Ekranda Ne İşe Yarar?**
  * Arama kutusuna eşleşmeyen bir şey yazıldığında (Örn: "Televizyon") ekranda gri renkte *"Kriterlere Uygun Ürün Bulunamadı"* uyarısı çıkar ve KPI kutularındaki değerler sıfırlanır.

---

### 5\. BÖLÜM: Dinamik DOM Elemanı Oluşturma ve Data Attribute Kullanımı

```
filtered.forEach(order =&gt; {
    const item = document.createElement("article");
    item.className = "order-item";
    item.setAttribute("data-id", order.id);

    const badgeClass = order.category === "Mobilya" 
        ? "badge--mobilya" 
        : order.category === "Aydınlatma" 
        ? "badge--aydinlatma" 
        : "badge--seramik";

```

* **Ne Anlama Geliyor?**
  * **document.createElement("article")** **:** HTML belgesine doğrudan string basmak yerine hafızada (RAM) semantik ve güvenli bir `<article>` DOM elemanı oluşturur.
  * **item.className = "order-item"** **:** BEM mimarisine uygun olarak elemana CSS sınıfı atar.
  * **item.setAttribute("data-id", order.id)** **:** HTML5 **Data Attribute** özelliğidir. Elemanın üzerine `data-id="1"` gibi gizli bir kimlik bilgisi ekler. İleride silme veya güncelleme butonuna tıklandığında hangi ürünün tıklandığı bu id sayesinde anlaşılacaktır.
  * **İç İçe Ternary Operatörü (Badge Sınıf Seçimi):** Ürünün kategorisine göre renkli rozet sınıfını belirler:
    * Kategori "Mobilya" ise ➔ `"badge--mobilya"`
    * Kategori "Aydınlatma" ise ➔ `"badge--aydinlatma"`
    * İkisi de değilse (ör. "Mutfak") ➔ `"badge--seramik"`
* **Ekranda Ne İşe Yarar?**
  * Her bir sipariş için hafızada kart kabuğunu hazırlar, sınıfını verir ve kategorisine özel renkli rozet stilini belirler.

---

🔍 **Ufak Kod İnceliği Notu:** Kod parçanızdaki `mathesCategory` değişken isminde küçük bir imla hatası (`matches` yerine `mathes`) bulunmaktadır. JavaScript değişken ismini böyle kabul ettiği için kod yine de çalışır; ancak temiz kod standartları açısından `matchesCategory` olarak düzeltmek daha okunabilir olacaktır.



Sipariş Yönetimi Paneli uygulamanızın **kart şablonunu oluşturma**, **DOM ağacına bağlama** ve **form gönderimini kontrol altına alma** adımlarını kapsayan kod parçalarını adım adım inceliyoruz:

---

### 1. BÖLÜM: Template Literals ile Kart İçeriği Doldurma (`item.innerHTML`)

```javascript
item.innerHTML = `
    <div>
        <h5>\${order.name}</h5>
        <p>Birim Fiyat: \${order.price.toLocaleString("tr-TR")} ₺</p>
    </div>
    <div class="meta-box">
        <span class="badge \\({badgeClass}">\\){order.category}</span>
        <button class="btn-del" data-action="delete">Sil</button>
    </div>                
`;
```

* **Ne Anlama Geliyor?**
  * **Template Literals (Backtick `` ` ``):** Önceki adımda `document.createElement("article")` ile hafızada oluşturulan boş elemanın içini dinamik HTML metni ile doldurur.
  * **`${order.name}` & `${order.price.toLocaleString("tr-TR")}`:** Ürünün adını ve Türkçe binlik ayraçlı fiyatını HTML içine dinamik olarak gömer.
  * **`badgeClass` Entegrasyonu:** Bir önceki adımda kategorisine göre belirlediğimiz renk sınıfını (`badge--mobilya`, `badge--aydinlatma` vb.) `<span class="badge ...">` etiketine vererek kategorinin renkli görünmesini sağlar.
  * **`data-action="delete"`:** HTML5 **Data Attribute** özelliğidir. İleride olay yayılımı (Event Delegation) yöntemiyle tıklanan butonun silme butonu olup olmadığını anlamak için buton üzerine eklenmiş özel bir işaretçidir.
* **Ekranda Ne İşe Yarar?**
  * Ürün başlığını, fiyatını, renkli kategori rozetini ve sağ taraftaki kırmızı/gri **"Sil"** butonunu düzenli bir HTML yapısına dönüştürür.

---

### 2. BÖLÜM: DOM Ağacına Ekleme (`appendChild`) ve KPI Güncelleme

```javascript
orderContainer.appendChild(item);
updateKPIs(filtered);
```

* **Ne Anlama Geliyor?**
  * **`orderContainer.appendChild(item)`:** `item` adındaki ürün kartı bu satıra kadar sadece bilgisayarın geçici hafızasında (RAM) vardı. `appendChild()` komutu ile bu kart, HTML'deki `<div id="orderContainer">` kapsayıcısının içine fiziki bir alt eleman olarak eklenir.
  * **`updateKPIs(filtered)`:** Tüm kartlar ekrana basıldıktan sonra, eldeki güncel filtrelenmiş listeyi (`filtered`) alıp sayfa başındaki toplam tutar, sipariş sayısı ve ortalama fiyat kutularını anlık güncelleyen fonksiyona gönderir.
* **Ekranda Ne İşe Yarar?**
  * Ürün kartının tarayıcı ekranında gözle görülür şekilde belirmesini sağlar ve sayfanın en üstündeki özet istatistikleri o an ekranda kaç ürün varsa ona göre günceller.

---

### 3. BÖLÜM: Form Dinleyicisi (`submit`) ve `e.preventDefault()`

```javascript
orderForm.addEventListener("submit", (e) => {
    e.preventDefault();
});
```

* **Ne Anlama Geliyor?**
  * **`addEventListener("submit", ...)`:** HTML'deki `<form id="orderForm">` elemanını takibe alır. Kullanıcı "Siparişi Kaydet" butonuna tıkladığında veya form içindeki bir girdi kutusundayken `Enter` tuşuna bastığında bu fonksiyon tetiklenir.
  * **`e.preventDefault()` (Hayati Önemde):** Formların varsayılan davranışı, verileri sunucuya gönderip **sayfayı yeniden yüklemektir (refresh)**. Bu metod, tarayıcının sayfayı yenilemesini kesin olarak engeller.
* **Ekranda/Uygulamada Ne İşe Yarar?**
  * Eğer `e.preventDefault()` yazılmazsa, form gönderildiği an sayfa baştan yüklenecektir. Sayfa yenilendiğinde ise JavaScript hafızasındaki (RAM) `orders` dizisi sıfırlanacağı için kullanıcının eklediği yeni siparişler anında kaybolur. Bu kullanım, modern **Tek Sayfa Uygulamalarının (SPA - Single Page Application)** temel direğidir.

---

Sipariş Yönetimi Paneli uygulamanızın **yeni ürün ekleme**, **Olay Yetkilendirmesi (Event Delegation) ile ürün silme**, **canlı dinleyiciler (Event Listeners)** ve **ilk yükleme (Initial Render)** adımlarını içeren final kod parçasını detaylıca inceliyoruz:

---

### 1. BÖLÜM: Form Gönderimi ile Yeni Sipariş Ekleme

```javascript
const newOrder = {
    id: nextId++,
    name: prodName.value.trim(),
    category: prodCat.value,
    price: Number(prodPrice.value)
};

orders.push(newOrder);
orderForm.reset();
renderOrders();
```

* **Ne Anlama Geliyor?**
  * **`id: nextId++` (Post-Increment):** Sayacı önce o anki değeriyle (`6`) yeni siparişe `id` olarak atar, ardından değerini arka planda bir artırarak `7` yapar.
  * **`Number(prodPrice.value)`:** Input kutularından gelen veriler varsayılan olarak **metin (string)** tipindedir. Fiyatı `Number()` ile sayıya dönüştürmezsek, ileride `.reduce()` hesaplamalarında matematiksel toplama yerine metin birleştirme yapılır (Örn: `1000 + 500 = "1000500"` hatası oluşur).
  * **`orders.push(newOrder)`:** Hazırlanan yeni sipariş nesnesini `orders` dizisinin en sonuna ekler.
  * **`orderForm.reset()`:** Form içindeki tüm girdi kutularını sıfırlayarak boş varsayılan haline getirir.
  * **`renderOrders()`:** Yeni eleman eklenmiş güncel `orders` dizisine göre ekrandaki listeyi ve KPI kutularını anında yeniden çizer.
* **Ekranda Ne İşe Yarar?**
  * Kullanıcı formu doldurup "Kaydet"e bastığında form kutuları temizlenir, yeni ürün listenin altına eklenir ve en üstteki toplam sipariş sayısı ile tutarlar otomatik güncellenir.

---

### 2. BÖLÜM: Olay Yetkilendirmesi (Event Delegation) ve Eleman Silme

```javascript
orderContainer.addEventListener("click", (e) => {
    if (e.target.dataset.action === "delete") {
        const item = e.target.closest(".order-item");
        const id = Number(item.dataset.id);
        orders = orders.filter(order => order.id !== id);
        renderOrders();
    }
});
```

* **Ne Anlama Geliyor?**
  * **Event Delegation (Olay Yetkilendirmesi):** Sayfada henüz var olmayan (dinamik oluşan) her "Sil" butonuna tek tek `addEventListener` bağlamak bellek sızıntılarına (memory leak) yol açar. Bunun yerine olay kapsayıcı üst elemana (`orderContainer`) bağlanır ve tıklanan eleman denetlenir.
  * **`e.target.dataset.action === "delete"`:** Gerçekte tıklanan elemanın (`e.target`) üzerinde `data-action="delete"` olup olmadığını kontrol eder. Tıklanan yer sil butonu değilse işlem yapılmaz.
  * **`e.target.closest(".order-item")`:** Tıklanan sil butonundan başlayıp DOM ağacında yukarı doğru tırmanarak en yakın `.order-item` sınıfına sahip ana kart `<article>` elemanını yakalar.
  * **`orders.filter(order => order.id !== id)`:** `orders` dizisini süzerek, silinmek istenen `id` değerine **EŞİT OLMAYAN** diğer tüm ürünleri yeni diziye aktarır (silinecek ürünü diziden çıkarır).
* **Ekranda Ne İşe Yarar?**
  * Hangi kartın "Sil" butonuna basılırsa o kart ekrandan yumuşakça kaldırılır, silinen ürünün fiyatı toplam tutardan ve ortalamadan anında düşer.

---

### 3. BÖLÜM: Canlı Arama, Filtreleme ve İlk Yükleme (Initial Render)

```javascript
searchInput.addEventListener("input", renderOrders);
categoryFilter.addEventListener("change", renderOrders);

renderOrders();
```

* **Ne Anlama Geliyor?**
  * **`input` Olayı (`searchInput`):** Arama kutusuna her bir harf girildiğinde veya silindiğinde `renderOrders` fonksiyonunu tetikler. `change` olayından farklı olarak kullanıcının Enter'a basmasını veya kutudan çıkmasını beklemez.
  * **`change` Olayı (`categoryFilter`):** Kategori açılır listesinden (select) yeni bir kategori seçildiği an `renderOrders` fonksiyonunu tetikler.
  * **`renderOrders()` (İlk Çağrı):** Sayfa kodları yukarıdan aşağıya okunup bittiğinde, henüz kullanıcı hiçbir butona basmadan hafızadaki ilk 5 varsayılan siparişi ekrana basmak için fonksiyonu bir kez manuel çalıştırır.
* **Ekranda Ne İşe Yarar?**
  * Kullanıcı arama kutusuna harf yazdığı an liste canlı olarak süzülür, kategori değiştirildiğinde anında ekran yenilenir ve sayfa ilk açıldığında boş kalmayıp varsayılan ürünlerle yüklü gelir.

---

#
İncelediğimiz tüm kod parçaları bir araya geldiğinde; **State (Veri) ➔ DOM (Arayüz) ➔ Event (Etkileşim)** üçlüsünü mükemmel bir mimariyle yöneten **Tek Sayfa Uygulaması (SPA)** ortaya çıkmaktadır:

1. **Veri Yönetimi (State):** `orders` dizisi uygulamanın tek doğruluk kaynağıdır (Single Source of Truth).
2. **Arayüz Çizimi (Render Engine):** `renderOrders` fonksiyonu veri her değiştiğinde arayüzü sıfırdan ve tutarlı bir şekilde günceller.
3. **Performans ve Güvenlik:** Event Delegation kullanımı bellek performansını artırırken, `textContent` kullanımı XSS saldırılarına karşı tam koruma sağlar.



**JavaScript Asenkron Çalışma Mimarisi**, **Event Loop (Olay Döngüsü)**, **Callback Hell (Piramit Yapısı)** ve **Promise Yapısı** konularının birebir uygulamasıdır.

Koddaki 3 ana bölümü ne anlama geldiği, çalışma mantığı ve konsol çıktısı açısından adım adım inceliyoruz:

---

### 1. BÖLÜM: Event Loop (Olay Döngüsü) ve Görev Öncelikleri

```javascript
console.log("1.Sıra Klinik Sitesi Açıldı");

setTimeout(() => {
  console.log(
    "2.Sıram (zamanlayıcı): Randevu Hatırlatma Sms'i gönderildi(Macro Task)",
  );
}, 0); // 0ms olsa bile Web API tarafına gönderir

Promise.resolve().then(() => {
  console.log("3.Promise:Vıp müşteri öncelikli kaydı alındı(micro task)");
});

console.log("4.Resepsiyon işlemleri devam ediyor");
```

* **Ne Anlama Geliyor?**
  * **Call Stack (Senkron İcra):** `console.log("1.Sıra...")` ve `console.log("4.Resepsiyon...")` doğrudan Call Stack'e girer ve sırasıyla **anında çalışır**.
  * **Macrotask Queue (Zamanlayıcılar):** `setTimeout` süresi `0` milisaniye bile olsa JavaScript motoru tarafından tarayıcının **Web API** birimine havale edilir ve süresi dolunca **Callback Queue (Macrotask Queue)** alanına atılır.
  * **Microtask Queue (Promise Yapıları):** `Promise.resolve().then()` işlemi **Microtask Queue** (Mikro Görev Kuyruğu) alanına atılır.
  * **Event Loop Öncelik Kuralı:** Call Stack boşaldığı an Event Loop öncelikle **Microtask Queue'daki tüm işleri (Promise)** bitirir; en son **Macrotask Queue'daki işlere (setTimeout)** geçer.

* **Konsol Çıktı Sırası (Aşırı Kritik):**
  Ekranda kod yazılış sırasına göre değil, Event Loop önceliğine göre şu sıra ile basılır:
  1. **`1.Sıra Klinik Sitesi Açıldı`** *(Senkron - Anında)*
  2. **`4.Resepsiyon işlemleri devam ediyor`** *(Senkron - Anında)*
  3. **`3.Promise:Vıp müşteri öncelikli kaydı alındı(micro task)`** *(Microtask - Yüksek Öncelikli)*
  4. **`2.Sıram (zamanlayıcı): Randevu Hatırlatma Sms'i gönderildi(Macro Task)`** *(Macrotask - Standart Öncelikli)*

---

### 2. BÖLÜM: Callback Hell (Geri Çağırma Cehennemi)

```javascript
danisanbul("Selin Kaya", (danisan) => {
  ciltTipiAnalizEt(danisan.id, (analiz) => {
    uygunSerumBelirle(analiz.tip, (serum) => {
      stosDus(serum.id, (fatura) => {
        console.log("İşlem Tamamlandı", fatura);
      });
    });
  });
});
```

* **Ne Anlama Geliyor?**
  * Birbirine bağımlı asenkron adımları (Danışan Bul ➔ Analiz Et ➔ Serum Belirle ➔ Stok Düş) yürütmek için geleneksel Callback fonksiyonlarının iç içe kullanılmasıdır.
* **Yatttığı Problem (Neden Önerilmez?):**
  * Kod sağa doğru kayarak **"Pyramid of Doom" (Kader Piramidi)** yapısını oluşturur.
  * Okunması, bakımı ve hata yönetimi (`try/catch`) imkansız hale gelir. Modern JavaScript'te bu sorunu çözmek için **Promise** ve **`async/await`** yapılarına geçilmiştir.

---

### 3. BÖLÜM: Promise Mimarisi ve Asenkron Ağ Simülasyonu

```javascript
const randevuOlustur = (danisanAdi, hizmet, uzmanMusaitMi) => {
  return new Promise((resolve, reject) => {
    console.log(`${danisanAdi} için "${hizmet}" seansı sorgulanıyor`);

    setTimeout(() => {
      if (uzmanMusaitMi) {
        const randevuDetay = {
          takipNo: "BİO-" + Math.floor(1000 + Math.random() * 9000),
          danisan: danisanAdi,
          hizmet: hizmet,
          saat: "14:30",
          onaylandi: true,
        };
        resolve(randevuDetay); // Başarılı sonuç döndürür
      } else {
        reject(new Error("Seçilen Saatte uzman randevusu doludur")); // Hata döndürür
      }
    }, 5500); // 5.5 saniyelik sunucu gecikmesi (simülasyon)
  });
};
```

* **Ne Anlama Geliyor?**
  * **`new Promise((resolve, reject) => { ... })`:** Gelecekte tamamlanacak asenkron bir süreci temsil eder.
  * **`resolve(randevuDetay)`:** İşlem başarılıysa (`uzmanMusaitMi === true`), üretilen randevu nesnesini `.then()` bloğuna gönderir.
  * **`reject(new Error(...))`:** İşlem başarısızsa (`uzmanMusaitMi === false`), hata mesajını `.catch()` bloğuna gönderir.
  * **`Math.floor(1000 + Math.random() * 9000)`:** `BİO-4821` gibi 4 haneli rastgele bir takip numarası üretir.
  * **`setTimeout(..., 5500)`:** Sunucudan yanıt bekleme sürecini simüle eder *(Koddaki yorumda 1.5 saniye yazsa da parametre olarak `5500` ms yani 5.5 saniye ayarlanmıştır)*.

* **Çalıştırıldığında Ekranda / Konsolda Ne Olur?**
  1. Fonksiyon çağrıldığı an ekrana ilk olarak şu yazılır:  
     `Selin Kaya için "Cilt Bakımı" seansı sorgulanıyor`
  2. **5.5 saniye boyunca beklenir** (bu sırada ekran kilitlenmez, diğer işlemler devam eder).
  3. **Uzman Müsaitse (`true`):**  
     `{takipNo: "BİO-7392", danisan: "Selin Kaya", hizmet: "Cilt Bakımı", saat: "14:30", onaylandi: true}` nesnesi döner.
  4. **Uzman Müsait Değilse (`false`):**  
     `Error: Seçilen Saatte uzman randevusu doludur` hatası fırlatılır.

---


 **Promise Zincirlemesi (Promise Chaining)**, **`async / await` Yapısı**, **`try / catch / finally` Hata Yönetimi** ve **`Promise.all()` ile Paralel Asenkron İstek Yönetimi** konularını kapsayan asenkron mimari örneğidir

---

### 1. BÖLÜM: Promise Zincirlemesi (`.then()`, `.catch()`, `.finally()`)

```javascript
randevuOlustur("Meryem Tur", "Medikal Bakım", true)
  .then((randevu) => {
    console.log("Randevu Onaylandı", randevu);
    return `Kayıt No: ${randevu.takipNo}`; // bir sonraki then bölümüne aktarılır
  })
  .then((mesaj) => {
    console.log("Sms gönderildi->", mesaj);
  })
  .catch((hata) => {
    console.error("İşlem Başarısız", hata.message);
  })
  .finally(() => {
    console.log("Randevu Sorgulama Oturumu Kapatıldı/tamamlandı");
  });
```

* **Ne Anlama Geliyor?**
  * **Promise Chaining (Zincirleme):** İlk `.then()` bloğunda `return` edilen her değer, otomatik olarak çözümlenmiş (resolved) yeni bir Promise'e sarılarak bir sonraki `.then()` bloğuna parametre (`mesaj`) olarak aktarılır.
  * **`.catch()`:** İlk `randevuOlustur` çağrısında veya sonraki zincir adımlarında herhangi bir hata/reject oluşursa, akış anında `.catch()` bloğuna atlar.
  * **`.finally()`:** İşlem ister başarıyla sonuçlansın (`resolve`), ister hatayla bitsin (`reject`), her iki durumda da **en son çalışan temizlik bloğudur**.

* **Konsol Çıktısı ve Çalışma Mantığı (5.5 Saniye Sonra):**
  1. **5.5 saniye beklenir** (sunucu simülasyonu).
  2. Konsola ilk `.then()` çıktısı basılır:  
     `Randevu Onaylandı {takipNo: "BİO-4821", danisan: "Meryem Tur", ...}`
  3. İkinci `.then()` bloğu çalışır:  
     `Sms gönderildi-> Kayıt No: BİO-4821`
  4. En son `.finally()` çalışır:  
     `Randevu Sorgulama Oturumu Kapatıldı/tamamlandı`

---

### 2. BÖLÜM: `async / await` Yapısı ve Ardışık İş Akışı

```javascript
const seansUcretiHesapla = (hizmetTipi) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      const tarifeler = {
        "Lazer Epilasyon": 2800,
        "İğneli Epilasyon": 4500,
        Lipo: 6500,
      };
      resolve(tarifeler[hizmetTipi] || 1500);
    }, 1000);
  });
};

const randevuSureciBasla = async (danisan, hizmet) => {
  try {
    console.log(`1.Adım ${danisan} için işlem başlatılıyor`);
    const randevu = await randevuOlustur(danisan, hizmet, true);
    console.log(`2.Adım Randevu Onaylandı.Takip No:${randevu.takipNo}`);

    const tutar = await seansUcretiHesapla(hizmet);
    console.log(
      `3.Adım Seans Ücreti: ${tutar} ₺ Kdv dahildir.  Kayıt Tamamlandı!`,
    );

    return { basarili: true, takipNo: randevu.takipNo, toplam: tutar };
  } catch (err) {
    console.error("Hata oluştu:", err.message);
    return { basarili: false, hata: err.message };
  } finally {
    console.log("Seans Akışı tamamlandı");
  }
};

// Çalıştırma
randevuSureciBasla("Meryem Tur", "Lipo");
```

* **Ne Anlama Geliyor?**
  * **`seansUcretiHesapla`:** Nesne içinden tarife sorgular. Eğer gönderilen hizmet adı nesnede yoksa varsayılan olarak `|| 1500` TL döner. 1 saniye gecikmeli çalışır.
  * **`async / await` (Syntactic Sugar):** `.then()` zincirlerinin yerine kodu senkronmuş gibi **yukarıdan aşağıya sırayla** yazmamızı sağlar. `await` anahtar kelimesi, arkasındaki Promise çözülene kadar **sadece o fonksiyonun yürütülmesini duraklatır** (tarayıcı kilitlenmez).
  * **`try / catch / finally`:** `async` fonksiyonlarda hata yönetimi geleneksel `try/catch` bloklarıyla yapılır.

* **Konsol Çıktısı ve Zaman Çizelgesi (Timeline):**
  * **0. Saniye:**  
    `1.Adım Meryem Tur için işlem başlatılıyor`  
    `Meryem Tur için "Lipo" seansı sorgulanıyor` *(randevuOlustur içi)*
  * **5.5 Saniye Sonra:**  
    `2.Adım Randevu Onaylandı.Takip No:BİO-9182`
  * **6.5 Saniye Sonra (+1 saniye ücret hesaplama):**  
    `3.Adım Seans Ücreti: 6500 ₺ Kdv dahildir.  Kayıt Tamamlandı!`  
    `Seans Akışı tamamlandı`

---

### 3. BÖLÜM: `Promise.all()` ile Paralel Asenkron Veri Yükleme

```javascript
const fetchDoktorlar = () =>
  new Promise((res) =>
    setTimeout(() => res(["Dr.Bengünur", "Dr.Ahmet"]), 850),
  );
const fetchOdaMusaitlik = () =>
  new Promise((res) => setTimeout(() => res(["VIP ODA", "Lazer ODASI"]), 800));
const fetchGunlukKampanyalar = () =>
  new Promise((res) =>
    setTimeout(
      () => res(["%15 Sonbahar kampanyaı", "2 masaj alana 1 hediye"]),
      400,
    ),
  );

const verileriYukle = async () => {
  console.time("Paralel Yükleme Süresi");
  try {
    const [doktorlar, odalar, kampanyalar] = await Promise.all([
      fetchDoktorlar(),
      fetchOdaMusaitlik(),
      fetchGunlukKampanyalar(),
    ]);
    console.log("Doktorlar:", doktorlar);
    console.log("Odalar:", odalar);
    console.log("Kampanyalar:", kampanyalar);
  } catch (err) {
    console.error("Herhangi bir istek başarısız olursa hepsi düşer:", err);
  }
  console.timeEnd("Paralel Yükleme Süresi");
};
verileriYukle();
```

* **Ne Anlama Geliyor?**
  * **Performans İncisi (`Promise.all`):** Bu 3 istek sırayla (`await`) çalıştırılsaydı toplam bekleme süresi `850ms + 800ms + 400ms = 2050ms` (2 saniyeden fazla) sürecekti. `Promise.all()` ise **üç isteği aynı anda (paralel) başlatır**. Toplam bekleme süresi, en uzun süren isteğin süresi kadar (yaklaşık **850ms**) olur!
  * **Array Destructuring:** `Promise.all` sonuç olarak dönen diziyi tek satırda `[doktorlar, odalar, kampanyalar]` şeklinde bağımsız değişkenlere dağıtır.
  * **Fail-Fast Mantığı:** Eğer bu 3 istekten **herhangi biri reddedilirse (reject)**, `Promise.all` diğer isteklerin bitmesini beklemeden anında `catch` bloğuna düşer.
  * **`console.time()` / `console.timeEnd()`:** Kod bloğunun kaç milisaniyede çalıştığını hassas olarak ölçen performans ölçüm aracıdır.

* **Konsol Çıktısı (Yaklaşık 850ms Sonra):**
  ```text
  Doktorlar: ["Dr.Bengünur", "Dr.Ahmet"]
  Odalar: ["VIP ODA", "Lazer ODASI"]
  Kampanyalar: ["%15 Sonbahar kampanyaı", "2 masaj alana 1 hediye"]
  Paralel Yükleme Süresi: 852.41ms
  ```

---

 modern web geliştirmenin en kritik konularından biri olan **REST API'den Asenkron Veri Çekme (Data Fetching)**, **HTTP Hata Yönetimi**, **JSON Ayrıştırma (Parsing)** ve **Dizi Dönüştürme/Formatlama** işlemlerini kapsar.



---

### 1. BÖLÜM: Kodun Kavramsal Anlamı ve Mimarisi

1. **REST API ve `fetch()` API:**
   * `fetch()`, tarayıcıların sunduğu yerleşik (native) bir Web API'sidir. Belirtilen web adresine (endpoint) ağ üzerinden HTTP isteği gönderir ve yanıtı bir **Promise** olarak döndürür.
2. **HTTP Durum Kontrolü (`response.ok`):**
   * `fetch()` fonksiyonu, sunucudan `404 (Bulunamadı)` veya `500 (Sunucu Hatası)` dönse bile bunu bir ağ hatası saymaz ve `.catch()` bloğuna düşürmez. Bu yüzden **`response.ok`** kontrolü yapılarak yanıtın başarılı (`200-299`) olup olmadığı elle denetlenmelidir.
3. **JSON Veri Ayrıştırma (`response.json()`):**
   * Sunucudan gelen ham metni (JSON) kullanılabilir JavaScript nesnelerine/dizilerine dönüştürür. Bu işlem de asenkron olduğu için `await` ile beklenir.
4. **Veri Formatlama (`slice` & `map`) ve `console.table()`:**
   * Dışarıdan gelen devasa veri kümesinden sadece ihtiyaç duyulan alanlar (`title`, `price`, `stock`) ayıklanıp sade bir vitrin dizisi oluşturulur. `console.table()` ise bu veriyi konsolda şık bir HTML tablosu gibi görselleştirir.

---

### 2. BÖLÜM: Satır Satır Kod Analizi

```javascript
const kozmetikUrunleriniGetir = async () => {
    try {
        console.log("Harici Apiye Bağlanılıyor");
        const response = await fetch("https://dummyjson.com/products/category/beauty");
```
* **`async () => { ... }`:** Fonksiyonu asenkron ilan eder. Bu sayede fonksiyon içerisinde `await` anahtar kelimesi kullanılabilir.
* **`try { ... }`:** Ağ isteklerinde oluşabilecek hataları yakalamak için güvenli alan oluşturur.
* **`await fetch(...)`:** Belirtilen URL'ye HTTP GET isteği atar. İsteğin tamamlanıp sunucudan yanıt başlıkları (headers) gelene kadar kodun yürütülmesini bu satırda duraklatır.

---

```javascript
        if (!response.ok) {
            throw new Error(`Http Hatası: ${response.status}`);
        }
```
* **`!response.ok`:** Sunucudan dönen HTTP durum kodu 200-299 aralığında değilse (örneğin 404 veya 500 geldiyse) **`throw new Error(...)`** ile istisnai bir hata fırlatır ve anında `catch` bloğuna atlar.

---

```javascript
        const data = await response.json();
        console.log(`Toplam ${data.products.length} adet kozmetik ürün çekildi`);
```
* **`await response.json()`:** Gelen HTTP yanıt gövdesini (body) oku ve JSON formatından JavaScript nesnesine çevir.
* **`data.products.length`:** API'den dönen ana nesne içindeki `products` dizisinin eleman sayısını ekrana basar.

---

```javascript
        const vitrin = data.products.slice(0, 3).map(p => ({
            urun: p.title,
            fiyat: p.price,
            stok: p.stock
        }));
        console.table(vitrin);
    } catch (err) {
        console.warn("Api Hatası", err.message);
    }
}
```
* **`data.products.slice(0, 3)`:** Gelen ürünler dizisinden ilk 3 elemanı (`index 0, 1, 2`) kesip alır (Orijinal diziyi bozmaz).
* **`.map(p => ({ ... }))`:** Kesilen 3 ürünün her birini dolaşarak sadece `urun`, `fiyat` ve `stok` özelliklerinden oluşan yeni ve sadeleştirilmiş bir nesne dizisi döndürür. *(Not: Ok fonksiyonlarında doğrudan bir nesne döndürmek için `{}` parantezleri `()` içine alınmıştır).*
* **`console.table(vitrin)`:** Oluşturulan `vitrin` dizisini konsola standart bir metin olarak değil, indeksleri ve sütunları olan **görsel bir tablo** olarak yazdırır.
* **`catch (err)`:** İnternet bağlantısı koptuğunda veya `throw` ile hata fırlatıldığında çalışan hata yönetim bloğudur.

---

### 3. BÖLÜM: Konsol Çıktısı

Bu fonksiyon çalıştırıldığında konsolda sırasıyla şu çıktılar oluşur:

1. **`Harici Apiye Bağlanılıyor`**
2. *(Ağ isteği tamamlandıktan sonra)* **`Toplam 5 adet kozmetik ürün çekildi`**
3. **`console.table(vitrin)` çıktısı:**

| (index) | urun | fiyat | stok |
| :--- | :--- | :--- | :--- |
| **0** | "Essence Mascara Lash Princess" | 9.99 | 5 |
| **1** | "Eyeshadow Palette with Mirror" | 19.99 | 44 |
| **2** | "Powder Canister" | 14.99 | 24 |

---
