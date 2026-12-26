Kapsamlı HTML5 Giriş ve İleri Düzey Teknolojiler Ders Notu

1. HTML5'e Genel Bakış ve Temel Yapı

1.1 HTML4 ve HTML5 Karşılaştırması

HTML5, 2014 yılında W3C (World Wide Web Consortium) ve WHATWG (Web Hypertext Application Technology Working Group) tarafından resmi bir standart olarak ilan edilmiştir. HTML4 standardına kıyasla modern web mimarisinde radikal bir dönüşüm sağlamış; harici eklentilere (Flash, Silverlight vb.) duyulan ihtiyacı ortadan kaldırarak eklentisiz (plugin-free) multimedya yürütme, anlamsal (semantik) sayfa yapılandırması ve istemci tarafında çalışan yüksek performanslı tarayıcı API'ları sunmuştur.




Aşağıdaki karşılaştırma tablosu, HTML4 ile HTML5 arasındaki temel mimari ve teknik farkları detaylandırmaktadır:

Konu / Alan	HTML4 Standardı	HTML5 Standardı
Multimedya	Flash, Silverlight gibi eklentiler (plugin) zorunlu	Yerleşik <video> ve <audio> etiketleri ile native oynatma
Semantik (Anlamsal)	Anlamsız genel bölümleyiciler (<div id="header">, <div class="footer">)	Özelleşmiş semantik etiketler (<header>, <nav>, <main>, <article>, <footer>)
Formlar	Sınırlı type nitelikleri (text, password, checkbox, radio)	15+ yeni type değeri (date, email, number, range, tel, search vb.)
Depolama	Yalnızca Cookie (Çerezler) - 4 KB sınırı ve her HTTP isteğinde sunucuya iletim	localStorage ve sessionStorage (5–10 MB istemci tarafı depolama)
Grafik ve Çizim	Harici eklenti veya sabit bitmap görsellere bağımlılık	Yerleşik Canvas API (2D/WebGL GPU hızlandırma) ve gömülü SVG desteği
Çevrimdışı (Offline)	Tarayıcı düzeyinde çevrimdışı çalışma desteği yok	App Cache (kaldırıldı) ve modern Service Worker / Cache API mimarisi
Geolocation	Yerleşik konum alma desteği bulunmuyor	navigator.geolocation API ile yerleşik GPS/ağ konum servisleri

1.2 Standart HTML5 Sayfa İskeleti ve Meta Etiketleri

HTML5, karmaşık DTD (Document Type Definition) bildirimlerini kaldırarak basitleştirilmiş bir belge türü bildirimi (<!DOCTYPE html>) ve mobil odaklı duyarlı (responsive) tasarım gereksinimlerini karşılayan meta etiketleri ile standart bir sayfa mimarisi sunar.

<!DOCTYPE html>
<html lang="tr">
<head>
    <!-- Karakter Kodlaması (Türkçe ve Özel Karakter Desteği) -->
    <meta charset="UTF-8">
    
    <!-- Mobil Görünüm Alanı Yönetimi (Responsive Design) -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- SEO ve Tarayıcı Başlığı -->
    <title>HTML5 Standart Sayfa Şablonu</title>
    
    <!-- Harici Stil Dosyası Bağlantısı -->
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <!-- HTML5 İçerik Katmanı -->
</body>
</html>


* <!DOCTYPE html>: Belgenin HTML5 standartlarında işleneceğini (quirks mode yerine standards mode) tarayıcı motoruna bildiren basitleştirilmiş bildirimdir.
* <html lang="tr">: Belgenin ana dilinin Türkçe olduğunu belirtir. Arama motoru tarayıcıları (web crawlers) ve ekran okuyucu yardımcı teknolojiler (Accessibility / Screen Readers) için kritik öneme sahiptir.
* <meta charset="UTF-8">: Sayfadaki karakter kodlamasını UTF-8 (8-bit Unicode Transformation Format) olarak tanımlar. Türkçe karakterlerin (ç, ğ, ı, ö, ş, ü) ve küresel alfabenin tüm cihazlarda karakter bozulması olmadan görüntülenmesini sağlar.
* <meta name="viewport" content="width=device-width, initial-scale=1.0">: Sayfa genişliğini cihazın fiziksel ekran genişliğine (width=device-width) eşitler ve başlangıç ölçekleme oranını (initial-scale=1.0) ayarlar. Mobil uyumlu ve esnek düzenlerin temel taşıdır.

1.3 Tarayıcı Desteği ve Geliştirici Ekosistemi

HTML5 standartları, modern tarayıcı motorları (Blink, Gecko, WebKit) tarafından native olarak desteklenmektedir:

* Google Chrome, Mozilla Firefox, Apple Safari, Microsoft Edge: HTML5 bileşenleri, multimedya yürütücüleri ve Web API'larının tamamına %100 uyumluluk sunarlar.
* Internet Explorer 11 (IE11): HTML5 özelliklerine yalnızca kısmi destek vermekte olup modern Web API'larının, Web Components yapılarının ve CSS3 esnek düzenlerinin birçoğunu desteklememektedir (Legacy status).

2. Semantik HTML5 Mimarisi ve Erişilebilirlik

2.1 Sayfa Düzeni Semantik Etiketleri ve A11y / DOM İçi Mimarisi

HTML5 öncesinde kullanılan ve kod okunabilirliğini düşüren "div çorbası" (div soup) yapısı yerini içeriğin amacını, rolünü ve bağlamını ifade eden semantik etiketlere bırakmıştır.

Yazılım Mimarisi Açısından Semantik Yapının Faydaları:

1. A11y (Accessibility) Tree Oluşturulması: Ekran okuyucu cihazlar (NVDA, JAWS, VoiceOver), DOM ağacını ayrıştırırken semantik etiketleri tarayarak kullanıcıya doğrudan "Gezinme Menüsü", "Ana İçerik", "Yan Panel" gibi yapısal nirengi noktaları (landmarks) sunar.
2. DOM Parsing ve İşleme Hızı: Tarayıcı ayrıştırıcıları (parsers) semantik bölümlendirme sayesinde belge hiyerarşisini daha hızlı çözümler.
3. Dinamik Veri Katmanı Entegrasyonu: Derste vurgulandığı üzere; profesyonel web mimarilerinde arayüzdeki her yüzey veritabanından dinamik olarak çekilir ("Hoca yaptığı websitesinde her şeyi veritabanından alıyormuş, her yüzeyi dinamik yapıyormuş"). Semantik yapı, veritabanından gelen içeriklerin (article, section, aside) modüler bileşenler halinde şablonlanmasını kolaylaştırır.

Aşağıdaki kod örneği, derste işlenen temel sayfa düzeni taslağını tam semantik standartlarda uygulamaktadır:

<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Semantik Web Sayfası Düzeni</title>
</head>
<body>
    <!-- Üst Bilgi ve Logo Alanı -->
    <header>
        <div class="logo">Softito Yazılım Akademisi</div>
        <nav>
            <ul>
                <li><a href="#">Ana Sayfa</a></li>
                <li><a href="#">Hakkımızda</a></li>
                <li><a href="#">İletişim</a></li>
            </ul>
        </nav>
    </header>

    <!-- Ana İçerik Alanı (Sayfada Yalnızca 1 Kez Kullanılır) -->
    <main>
        <!-- Bağımsız Makale / Gönderi Katmanı -->
        <article>
            <header>
                <h1>HTML5 Mimarisi ve Veritabanı Entegrasyonu</h1>
            </header>
            <section>
                <p>Veritabanından dinamik olarak çekilen ana metin içeriği burada yer alır.</p>
                <!-- Alt Niteliği (alt) Zorunlu Görsel Kullanımı -->
                <figure>
                    <img src="html5-yapisi.webp" alt="HTML5 Semantik Mimari Şeması">
                    <figcaption>Şekil 1.1: HTML5 Semantik Düzen Taslağı</figcaption>
                </figure>
            </section>
            <section class="comments">
                <h2>Yorumlar</h2>
                <p>Kullanıcı yorumları alanı...</p>
                <!-- Dış Bağlantılarda target="_blank" Kullanım İlkesi -->
                <p>Detaylı dokümantasyon için <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">MDN Web Docs</a> sayfasını ziyaret edebilirsiniz.</p>
            </section>
        </article>

        <!-- Yan Panel / Ek İçerik Katmanı -->
        <aside>
            <h3>Yan Panel / İlgili Başlıklar</h3>
            <p>Sistem duyuruları ve ek bağlantı listesi.</p>
        </aside>
    </main>

    <!-- Alt Bilgi Alanı -->
    <footer>
        <p>Telif Hakkı &copy; 2026 | Uyarılar | KVKK | İletişim | Sosyal Medya</p>
    </footer>
</body>
</html>


2.2 Metin, İçerik ve Diğer Semantik Etiketler

HTML5 metin, veri ve medya içeriklerinin anlamsal olarak gruplanması için özelleşmiş etiket dizilimi sunar:

* <figure>: Görsel, diyagram, illüstrasyon veya kod bloğu gibi bağımsız medya gruplarını sarmalar.
* <figcaption>: <figure> elemanı içerisindeki medyanın tanım, başlık veya açıklama metnini belirtir.
* <time>: Makine tarafından okunabilir tarih ve saat verilerini (datetime="YYYY-MM-DD" niteliği ile) temsil eder.
* <mark>: Metin içinde başka bir bağlama atıfta bulunmak veya arama sonuçlarında eşleşen alanları görsel olarak vurgulamak için kullanılır.
* <details>: Kullanıcının tıklayarak açıp kapatabileceği etkileşimli içerik ve akordiyon kutusu oluşturur.
* <summary>: <details> elemanının her zaman görünen başlığını tanımlar.
* <dialog>: Modal, onay veya diyalog pencereleri oluşturmak için native destek sağlar.
* <address>: Belge, şirket veya makale yazarına ait iletişim bilgilerini (e-posta, fiziksel adres, telefon) içerir.

Kritik Geliştirici Kuralları (Ders Notları Vurgusu):

1. Görsel Etiketi (alt Zorunluluğu): Sayfaya eklenen tüm <img> etiketlerinde alt (alternative text) niteliğinin bulunması zorunludur. Görselin yüklenemediği durumlarda metinsel karşılık sağlar ve ekran okuyuculara resmi anlatır.
2. Dış Bağlantı Kuralı (target="_blank"): Mevcut web sitesi dışındaki harici bir adrese yönlendirme yapan tüm bağlantılarda target="_blank" niteliği kullanılmalıdır. Güvenlik açığı (tabnabbing) oluşmaması için rel="noopener noreferrer" ifadesi de eklenmelidir.

2.3 ARIA Rolleri, Erişilebilirlik ve Mikro Veri (Schema.org)

Erişilebilirliği üst seviyeye çıkarmak ve arama motorlarına yapısal veri sağlamak için ARIA (Accessible Rich Internet Applications) ve Schema.org standartları kullanılır.

ARIA Rolleri ve Erişilebilirlik Kod Örneği

<!-- Düğme Durumu, Erişilebilir Etiket ve Kontrol Bağlantısı -->
<button aria-label="Navigasyon Menüsünü Kapat" aria-expanded="true" aria-controls="main-menu">
    ✕
</button>

<!-- Dinamik Canlı Duyuru Alanı (Ekran Okuyucuya Anlık Bildirim Yerleştirir) -->
<div role="alert" aria-live="polite">
    Form verileri veritabanına başarıyla kaydedildi!
</div>

<!-- Yalnızca Ekran Okuyucuların Okuduğu Görünmez Metin (CSS ile Gizlenir) -->
<span class="sr-only">Ekran okuyucu erişim bilgilendirme metni</span>


Schema.org Mikro Veri (Microdata) Örneği

Mikro veri etiketleri, arama motoru botlarının (Googlebot vb.) sayfa içeriğini kavramsal seviyede anlamlandırmasını sağlar. Bu sayede arama sonuçlarında Rich Snippets (zengin sonuçlar, yıldız değerlendirmeleri, ders/yazar bilgisi) görüntülenir.

<div itemscope itemtype="https://schema.org/Person">
    <span itemprop="name">Selahaddin Çiftçi</span>
    <span itemprop="jobTitle">Kıdemli Yazılım Mimarı</span>
    <a itemprop="url" href="https://github.com/hyrs049" target="_blank" rel="noopener">Eğitmen Profili</a>
</div>


3. Gelişmiş HTML5 Form Teknolojileri, Doğrulama ve Klavye Denetimi

3.1 Yeni Input Türleri ve Mobil Klavye Kontrolleri

HTML5, veri girişini standartlaştırmak ve mobil işletim sistemlerinde (iOS/Android) dokunmatik klavye mimarisini otomatik olarak optimize etmek amacıyla çok sayıda yeni input türü sunmuştur.

Mobil Klavye Dönüşüm Mekanizmaları (Ders Notları Detayı)

* type="email": Dokunmatik klavyede tek tuşla erişilebilen @ ve .com hızlı erişim karakter tuşlarını ekrana enjekte eder.
* type="tel": Harfli klavye yerine doğrudan sayısal numara çevirici (numeric dialpad) düzenini açar.
* type="search": Mobil klavyedeki standart "Git/Enter" tuşunu özel "Arama" (Search) büyüteç ikonu ve eylemi ile değiştirir.
* type="datetime-local": Cihazın native tam ekran takvim ve saat seçici modal arayüzünü tetikler.

Erişilebilir ve Etiket Bağlantılı Form Kod Şablonu

Tüm form elemanları, erişilebilirlik standartları gereği açık <label for="..."> - <input id="..."> eşleşmesi ile hazırlanmalıdır:

<form action="/kayit" method="POST">
    <!-- Tarih & Zaman Inputları -->
    <div class="form-group">
        <label for="tarih">Tarih Seçiniz:</label>
        <input type="date" id="tarih" name="tarih">
    </div>

    <div class="form-group">
        <label for="saat">Saat Seçiniz:</label>
        <input type="time" id="saat" name="saat">
    </div>

    <div class="form-group">
        <label for="dt-yerel">Tarih ve Yerel Saat (Native Takvim Modalı):</label>
        <input type="datetime-local" id="dt-yerel" name="dt-yerel">
    </div>

    <!-- Sayı ve Sınırlandırılmış Kaydırma Çubuğu -->
    <div class="form-group">
        <label for="yas">Yaş (Sayısal):</label>
        <input type="number" id="yas" name="yas" min="18" max="99">
    </div>

    <div class="form-group">
        <label for="seviye">Miktar Aralığı (Slider):</label>
        <input type="range" id="seviye" name="seviye" min="0" max="100" step="5">
    </div>

    <!-- İletişim Formatsal Inputlar -->
    <div class="form-group">
        <label for="eposta">E-posta Adresi (@ ve .com Klavyesi):</label>
        <input type="email" id="eposta" name="eposta" multiple placeholder="ornek@domain.com">
    </div>

    <div class="form-group">
        <label for="telefon">Telefon Numarası (Nümerik Tuş Takımı):</label>
        <input type="tel" id="telefon" name="telefon" placeholder="05XXXXXXXXX">
    </div>

    <div class="form-group">
        <label for="web">Web Sitesi URL:</label>
        <input type="url" id="web" name="web" placeholder="https://example.com">
    </div>

    <!-- İşlevsel Renk ve Arama Inputları -->
    <div class="form-group">
        <label for="renk">Renk Seçici:</label>
        <input type="color" id="renk" name="renk" value="#29abe2">
    </div>

    <div class="form-group">
        <label for="arama">Site İçi Arama (Arama Tuşu Modu):</label>
        <input type="search" id="arama" name="arama" placeholder="İçerik ara...">
    </div>

    <!-- Öneri Listesi (Datalist Entegrasyonu) -->
    <div class="form-group">
        <label for="sehir-input">Şehir Seçiniz veya Yazınız:</label>
        <input list="sehirler" id="sehir-input" name="sehir">
        <datalist id="sehirler">
            <option value="İstanbul">
            <option value="Ankara">
            <option value="İzmir">
            <option value="Bursa">
        </datalist>
    </div>
</form>


Gelişmiş Mobil Klavye ve Etkileşim Nitelikleri

* inputmode="decimal": Para transferi veya POS ödeme alanlarında virgüllü/noktalı nümerik klavyeyi tetikler.
* inputmode="numeric": Sadece 0-9 rakamlarından oluşan sadeleştirilmiş klavyeyi açar.
* enterkeyhint: Mobil klavyedeki eylem tuşunun etiketini değiştirir:
  * enterkeyhint="next": Bir sonraki input alanına odaklanır.
  * enterkeyhint="done": Klavye oturumunu kapatır.
  * enterkeyhint="send": Form verilerini doğrudan sunucuya gönderir.
* autocomplete="one-time-code": Banka SMS OTP (Tek Kullanımlık Şifre) mesajlarının klavye üzerinde otomatik doldurma önerisi olarak görünmesini sağlar.
* autocapitalize="none" & autocorrect="off": Şifre, kullanıcı adı ve kod giriş alanlarında ilk harfin otomatik büyük yazılmasını ve otomatik sözlük düzeltmesini engeller.

3.2 Yerleşik Doğrulama (Constraint Validation API) ve Nitelikler

HTML5, JavaScript kullanmaksızın doğrudan tarayıcı çekirdeğinde istemci tarafı form doğrulaması gerçekleştirir.

Form Doğrulama Nitelikleri Tablosu

Nitelik	Açıklama
required	Alanın boş bırakılamayacağını belirtir. Boş gönderimde tarayıcı özel uyarı balonu çıkarır.
pattern	Verinin uyması gereken düzenli ifadeyi (Regex) tanımlar. Eşleşmeyen veri formu engeller.
min / max	Sayısal, tarihsel veya aralık verilerinde kabul edilen alt ve üst sınır değerlerini belirler.
minlength / maxlength	Metin alanına girilebilecek minimum ve maksimum karakter sayısını sınırlar.
step	Sayısal artış adımlarını belirler (Örn: step="0.01" küsüratlı girdi kabul eder).
placeholder	Veri girilmeden önce alanın içerisinde görünen ipucu metni.
autofocus	Sayfa DOM ağacı yüklendiğinde imlecin otomatik olarak bu alana odaklanmasını sağlar.
autocomplete	Tarayıcı geçmişindeki verilerin otomatik doldurulmasını sağlar (off ile kapatılır).
novalidate	<form novalidate> şeklinde kullanıldığında yerleşik tarayıcı doğrulamasını devre dışı bırakır.

Constraint Validation API ve JavaScript Kod Örneği

Constraint Validation API; checkValidity(), reportValidity(), setCustomValidity() metotları ve validityState nesnesi (validity.valueMissing, validity.patternMismatch, validity.typeMismatch) ile tam denetim sunar:

<form id="ogrenciForm" novalidate>
    <div class="form-group">
        <label for="ogrenciEmail">Kurumsal E-posta:</label>
        <input type="email" id="ogrenciEmail" required>
        <span class="error-msg" id="emailHata"></span>
    </div>
    <button type="submit">Formu Kaydet</button>
</form>

<script>
    const form = document.getElementById('ogrenciForm');
    const emailInput = document.getElementById('ogrenciEmail');
    const hataAlani = document.getElementById('emailHata');

    // Özel Doğrulama Mantığı
    emailInput.addEventListener('input', () => {
        // Özel hata durumunu sıfırla (setCustomValidity("") metodu alanı tekrar geçerli kılar)
        emailInput.setCustomValidity("");

        if (emailInput.validity.valueMissing) {
            emailInput.setCustomValidity("E-posta alanı boş bırakılamaz!");
        } else if (emailInput.validity.typeMismatch) {
            emailInput.setCustomValidity("Lütfen geçerli bir e-posta adresi yazınız (örneğin: ad@kurum.com).");
        }
    });

    form.addEventListener('submit', (event) => {
        // Formun genel doğruluk durumunu kontrol et
        if (!form.checkValidity()) {
            event.preventDefault(); // Hatalı ise gönderimi engelle
            
            // Yerel tarayıcı hata balonunu göster
            emailInput.reportValidity();
            
            // Hata mesajını ekrana yazdır
            hataAlani.textContent = emailInput.validationMessage;
        } else {
            alert('Form verileri başarıyla doğrulandı ve veritabanına iletildi.');
        }
    });
</script>


3.3 Regex (Kural Bazlı) Form Doğrulama Örnekleri

Saha uygulamalarında en çok ihtiyaç duyulan 4 kritik doğrulama senaryosu için Regex kalıpları:

1. T.C. Kimlik Numarası Doğrulaması:
  * Kural: Tam olarak 11 haneli sayı dizisi olmalı ve ilk hanesi '0' olamaz.
  * Pattern: pattern="^[1-9][0-9]{10}$"
2. Türkiye Cep Telefonu Doğrulaması:
  * Kural: 05 ile başlayan, ardından 9 rakam gelen toplam 11 haneli numara yapısı.
  * Pattern: pattern="^05[0-9]{9}$"
3. Güçlü Şifre Doğrulaması:
  * Kural: En az 8 karakter uzunluğunda; en az bir büyük harf, bir küçük harf ve bir rakam içermelidir.
  * Pattern: pattern="(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}"
4. CVV Kodu Doğrulaması:
  * Kural: Kredi kartının arkasındaki 3 haneli sayısal güvenlik kodu.
  * Pattern: pattern="[0-9]{3}"

4. HTML5 Multimedya Sistemleri: Audio ve Video

4.1 <video> ve <audio> Etiketleri, Özellikleri ve Mimari Şema

HTML5, video ve ses içeriklerini üçüncü taraf eklentilere gerek duymadan oynatır. MediaSource Extensions (MSE) entegrasyonu ile canlı yayın (HLS/DASH) akışlarını da destekler.

Mobil Video Entegrasyon Mimari Şeması (Ders Notları İçeriği)

[SOURCE_IMAGE_2] ders notlarında belirtilen mobil video oynatıcı mimarisi iki temel alt bileşene ayrılır:

                  ┌─────────────────────────────────────────┐
                  │    Mobil Video Entegrasyon Mimarisi    │
                  └────────────────────┬────────────────────┘
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
┌───────────────────────────────┐                     ┌───────────────────────────────┐
│     Dokunmatik Kontrol API    │                     │     Ekran Olay Dinleyicileri  │
│  (Touch Control Interface)    │                     │      (Media Event Listeners)  │
├───────────────────────────────┤                     ├───────────────────────────────┤
│ • Play / Pause Toggle         │                     │ • timeupdate                  │
│ • Progress Bar (İlerleme)     │                     │ • progress                    │
│ • Speed (1x, 1.5x, 2x)        │                     │ • ended                       │
│ • Full Screen (Tam Ekran)     │                     │ • volumechange / waiting      │
└───────────────────────────────┘                     └───────────────────────────────┘


Kapsamlı <video> Kullanım Kod Bloğu

<video width="854" height="480" controls autoplay muted loop 
       poster="kapak.webp" preload="metadata" crossorigin="anonymous" playsinline>
    <!-- Çoklu Format Desteği (Fallback Mekanizması) -->
    <source src="film.mp4" type="video/mp4">
    <source src="film.webm" type="video/webm">
    <source src="film.ogg" type="video/ogg">
    
    <!-- WebVTT Türkçe Altyazı Desteği -->
    <track kind="subtitles" src="altyazi_tr.vtt" srclang="tr" label="Türkçe" default>
    
    Tarayıcınız HTML5 video etiketini desteklememektedir.
</video>


Nitelik Tanımları

* controls: Oynat, durdur, ses çubuğu ve tam ekran denetimlerini ekrana getirir.
* autoplay: Medya yüklendiğinde otomatik başlatır (Modern tarayıcı ilkeleri gereği muted ile birlikte yazılmalıdır).
* muted: Medyanın sesini varsayılan olarak sessize alır.
* loop: Medya akışı tamamlandığında otomatik olarak başa dönüp tekrar oynatır.
* poster: Video yüklenirken veya oynatılmadan önce gösterilecek kapak görseli.
* preload: Medya ön yükleme stratejisi (none, metadata, auto).
* playsinline: Mobil cihazlarda videonun tam ekrana zorunlu geçmeden sayfa akışında oynamasını sağlar.

Medya Formatları Uyumluluk Tablosu

Format	Kodlama (Codec)	Tarayıcı Uyumluluğu
MP4	H.264 / AAC	Chrome, Firefox, Safari, Edge (Tam Desteği)
WebM	VP9 / Vorbis	Chrome, Firefox, Edge
OGG	Theora / Vorbis	Firefox, Chrome

4.2 WebVTT ile Altyazı Entegrasyonu ve Oynatıcı Stil Yönetimi

WebVTT (Web Video Text Tracks) formatındaki .vtt dosyaları <track> etiketi üzerinden videolara alt yazı veya zaman ayarlı metin izi olarak eklenir.

Mobil Video Arayüzü ve Kart Tasarımı İçin CSS Stilleri (Ders Notları Kod Bloğu)

[SOURCE_IMAGE_3] ve [SOURCE_IMAGE_4] ders kaynaklarında yer alan özel mobil video oynatıcı arayüzü ve kart kapsayıcı CSS stilleri:

/* Video Elemanı Esnek Genişlik Ayarı */
video {
    width: 100%;
    display: block;
}

/* Özel Mobil Kontrol Katmanı Konumlandırması */
.custom-controls {
    position: absolute;
    bottom: 0;
    left: 0;
    right: 0;
    background: linear-gradient(transparent, rgba(0, 0, 0, 0.7));
    padding: 10px;
    display: flex;
    flex-direction: column;
}

/* Ders Notlarında İşlenen Genel Gövde ve Kart Container Stilleri */
body {
    font-family: Arial, Helvetica, sans-serif;
    background: #f4f4f9;
    box-shadow: 0 0;
    color: #fe293b;
    padding: 20px;
    margin: auto;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
    border: 1px solid #e2e8f0;
}

.form-group {
    margin-bottom: 15px;
}


4.3 JavaScript HTMLMediaElement API ile Medya Kontrolü

JavaScript kullanarak <video> ve <audio> elemanları üzerinde tam kontrol sağlayan HTMLMediaElement API kullanımı ve tüm medya olay dinleyicileri:

const v = document.querySelector('video');

// 1. Oynatma ve Yönlendirme Metotları
v.play();               // Oynatmayı başlat
v.pause();              // Oynatmayı duraklat
v.currentTime = 30;     // Medyayı 30. saniyeye sar
v.volume = 0.5;         // Ses seviyesini %50 yap (0.0 ile 1.0 arası)
v.playbackRate = 1.5;   // Oynatma hızını 1.5x seviyesine getir

// 2. Ders Notlarında Belirtilen Tüm Ekran Dinleyicileri (Event Listeners)
// Zaman Akışı Güncellendiğinde Tetiklenir
v.addEventListener('timeupdate', () => {
    console.log('Mevcut Oynatma Zamanı:', v.currentTime);
});

// Medya Verisi İndirildikçe Tetiklenir
v.addEventListener('progress', () => {
    console.log('Medya veri arabelleğe aktarılıyor...');
});

// Medya Oynatımı Bittiğinde Tetiklenir
v.addEventListener('ended', () => {
    console.log('Video oynatımı tamamlandı.');
});

// Ses Seviyesi Değiştiğinde Tetiklenir
v.addEventListener('volumechange', () => {
    console.log('Yeni ses seviyesi:', v.volume);
});

// Ağ Yavaşlığı Nedeniyle Ara Belleğe Alma Beklenirken Tetiklenir
v.addEventListener('waiting', () => {
    console.log('Video yükleniyor, lütfen bekleyiniz (buffering)...');
});


5. Çizim ve Grafik Teknolojileri: Canvas API ve SVG

5.1 Canvas API ile 2D Piksel Düzeyinde Çizim

<canvas> elemanı, JavaScript aracılığıyla piksel tabanlı (bitmap) 2D grafikler, dinamik veritabanı grafik göstergeleri ve oyunlar oluşturulmasını sağlar.

<canvas id="myCanvas" width="600" height="400">
    Tarayıcınız Canvas API desteklememektedir.
</canvas>

<script>
    const canvas = document.getElementById('myCanvas');
    const ctx = canvas.getContext('2d');

    // 1. Dikdörtgen Çizimi
    ctx.fillStyle = '#29ABE2';
    ctx.fillRect(50, 50, 200, 100);
    ctx.strokeStyle = '#1A1A5E';
    ctx.lineWidth = 3;
    ctx.strokeRect(50, 50, 200, 100);

    // 2. Çember (Daire) Çizimi
    ctx.beginPath();
    ctx.arc(300, 150, 60, 0, Math.PI * 2);
    ctx.fillStyle = '#E65100';
    ctx.fill();

    // 3. Metin Çizimi (Ders Kaynaklarına Tam Uygun Calibri Font)
    ctx.font = 'bold 24px Calibri';
    ctx.fillStyle = '#FFFFFF';
    ctx.fillText('Merhaba Canvas!', 100, 180);

    // 4. Çizgi Çizimi
    ctx.beginPath();
    ctx.moveTo(0, 0);
    ctx.lineTo(600, 400);
    ctx.stroke();

    // 5. Görsel Çizimi
    const img = new Image();
    img.onload = () => {
        ctx.drawImage(img, 0, 0);
    };
    img.src = 'resim.png';
</script>


Gruplandırılmış Canvas 2D Metotları

* Şekil Metotları: fillRect(x,y,w,h), strokeRect(x,y,w,h), clearRect(x,y,w,h), arc(x,y,r,startAngle,endAngle)
* Yol (Path) Metotları: beginPath(), moveTo(x,y), lineTo(x,y), closePath(), fill(), stroke()
* Metin Metotları: fillText(text,x,y), strokeText(text,x,y), font, textAlign
* Dönüşüm Metotları: translate(x,y), rotate(angle_rad), scale(x,y), save(), restore()
* Görüntü İşleme Metotları: drawImage(img,x,y), createImageData(), getImageData(), putImageData()

5.2 WebGL ve 3D Grafik Dünyası

Canvas elemanı üzerinden canvas.getContext('webgl') çağrısı yapılarak ekran kartının (GPU) doğrudan gücü kullanılır. WebGL mimarisi karmaşık 3D nesneleri, kaplamaları ve ışıklandırmaları işler. Bu süreci basitleştirmek için endüstri standardı olan Three.js kütüphanesi kullanılır.

5.3 Native SVG Kullanımı ve Canvas vs SVG Karşılaştırması

SVG (Scalable Vector Graphics), HTML içerisine doğrudan gömülebilen, ölçeklendiğinde kalite kaybına uğramayan vektörel grafik formatıdır.

<svg width="200" height="200" viewBox="0 0 200 200">
    <!-- Daire -->
    <circle cx="100" cy="80" r="60" fill="#29ABE2" stroke="#1A1A5E" stroke-width="4"/>
    <!-- Çizgi -->
    <line x1="10" y1="150" x2="190" y2="150" stroke="#E65100" stroke-width="2"/>
    <!-- Metin -->
    <text x="100" y="190" text-anchor="middle" font-size="16">Vektör Logo</text>
    <!-- Animasyon -->
    <circle cx="50" cy="50" r="10" fill="red">
        <animate attributeName="cx" from="50" to="150" dur="2s" repeatCount="indefinite"/>
    </circle>
</svg>


Canvas ve SVG Karşılaştırma Matrisi ve Karar Kuralları

Kriter	Canvas API	SVG (Inline)
Yapı / Format	Piksel / Bitmap tabanlı	Vektör tabanlı (DOM Elemanı)
Çözünürlük Bağımsızlığı	Yok (Ölçeklenince pikselleşme yapabilir)	Tam ölçeklenebilir (Hiçbir kalite kaybı olmaz)
Performans	Yüksek nesne sayılarında (>1.000 parçacık) çok hızlı	Yüksek DOM nesne sayısında yavaşlar
Etkileşim / Olaylar	Eleman bazlı DOM olay desteği yok (Manuel matematiksel hesaplama gerekir)	Her vektör elemanına ayrı CSS ve JS event'i atanabilir
Doğru Kullanım Alanı	2D/3D oyunlar, piksel tabanlı fotoğraf filtreleri, veri simülasyonları	Logolar, ikonlar, arayüz grafikleri, yüksek kaliteli şemalar

Yazılım Mimarı Seçim Kuralları:

* Rule 1: Kare başına 1.000'den fazla hareketli grafik nesnesi işlenecekse veya piksel düzeyinde veri manipülasyonu yapılacaksa Canvas API tercih edilmelidir.
* Rule 2: Ekran boyutuna göre ölçeklenmesi gereken, CSS ile stillendirilecek veya tıklama/dokunma gibi DOM olayları dinlenecek grafiklerde SVG tercih edilmelidir.

6. İstemci Tarafı Depolama ve Çevrimdışı (Offline) Teknolojiler

6.1 Web Storage (localStorage & sessionStorage)

HTML5 Web Storage API, istemci tarafında key-value (anahtar-değer) formatında string verilerin saklanmasını sağlar.

// --- localStorage (Kalıcı Depolama) ---
localStorage.setItem('kullanici', 'Ali');
localStorage.setItem('ayar', JSON.stringify({ tema: 'dark', dil: 'tr' }));

const kullanici = localStorage.getItem('kullanici');
const ayar = JSON.parse(localStorage.getItem('ayar'));

localStorage.removeItem('kullanici'); // Belirtilen anahtarı siler
localStorage.clear();                 // Tüm depolama alanını temizler

// Depolamadaki tüm anahtarları tarama
for (let i = 0; i < localStorage.length; i++) {
    console.log(localStorage.key(i));
}

// --- sessionStorage (Geçici Depolama - Sekme Kapanınca Silinir) ---
sessionStorage.setItem('geciciToken', 'xyz123');

// --- Storage Olay Dinleyicisi (Farklı Sekmelerdeki Değişiklikleri Yakalar) ---
window.addEventListener('storage', (e) => {
    console.log(`Değişen Anahtar: ${e.key}, Eski Değer: ${e.oldValue}, Yeni Değer: ${e.newValue}`);
});


6.2 Çerezler (Cookies), IndexedDB ve Cache API

* Cookies (Çerezler): Sunucu ile istemci arasında her HTTP isteğinde otomatik taşınan 4 KB ile sınırlı depolama birimidir.
* IndexedDB: İstemcide büyük miktarda yapısal veriyi, dosyaları/blob'ları saklamak için kullanılan tranzaksiyonel (NoSQL benzeri) nesne deposu (createObjectStore) mimarisidir.
* Cache API: Service Worker teknolojisi ile birlikte çalışarak ağ isteklerini ve statik kaynakları önbelleğe alıp tam çevrimdışı (offline) çalışmayı sağlar.

6.3 İstemci Tarafı Depolama Yöntemleri Karşılaştırma Matrisi

[SOURCE_IMAGE_4] ders notundaki veri tablosuna tam bağlı kalacak şekilde hazırlanan karşılaştırma matrisi:

Özellik / Kriter	Cookies (Çerezler)	sessionStorage	localStorage	IndexedDB
Kapasite Limiti	~4 KB	~5 MB	~5–10 MB	250 MB+ / Disk kapasitesinin %50'sine kadar
Ömür / Kalıcılık	Manuel Expires / Max-Age tarihine kadar	Sekme kapatılana kadar	Kod ile silinene kadar kalıcı	Kod ile silinene kadar kalıcı
Erişim Türü / Thread	Senkron (HTTP isteklerine otomatik eklenir)	Senkron Thread (Main thread'i bloklayabilir)	Senkron Thread (Main thread'i bloklayabilir)	Tam Asenkron (Main thread asla kilitlenmez)
Veri Tipi	Sadece String (Key=Value)	Sadece String (Key=Value)	Sadece String (Key=Value)	JS Nesneleri, Blob, File, Array vb.
Sorgulama	Yok	Key-Value mekanizması	Key-Value mekanizması	İndeksler, Cursor ve Range sorguları
Güvenlik (XSS)	XSS ile çalınabilir (HttpOnly ile korunabilir)	XSS saldırılarına karşı duyarlı	XSS saldırılarına karşı duyarlı	XSS saldırılarına karşı duyarlı
Doğru Kullanım Senaryosu	JWT Session Token, kimlik doğrulama	Çok adımlı form verileri, geçici durumlar	Kullanıcı teması, sepet verileri	Çevrimdışı veritabanı, resim/medya depolama

7. Modern HTML5 Web API'ları ve Arka Plan İşlemleri

7.1 Geolocation API (Konum Servisleri)

Geolocation API, kullanıcının izni dahilinde coğrafi konum bilgilerine erişim sağlar. Güvenlik standartları nedeniyle yalnızca HTTPS protokolü üzerinden veya localhost ortamında çalışır.

// Tek Seferlik Konum Bilgisi Alma
navigator.geolocation.getCurrentPosition(
    (pos) => {
        const { latitude, longitude, accuracy } = pos.coords;
        console.log(`Enlem: ${latitude}, Boylam: ${longitude}, Hassasiyet: ${accuracy}m`);
    },
    (err) => console.error(`Konum Hatası: ${err.message}`)
);

// Sürekli Konum Takibi
const watchId = navigator.geolocation.watchPosition((pos) => {
    console.log('Güncel Konum:', pos.coords.latitude, pos.coords.longitude);
});

// Takibi Durdurma
navigator.geolocation.clearWatch(watchId);


7.2 Drag & Drop API (Sürükle - Bırak)

HTML elemanlarının sürüklenip belirli alanlara bırakılmasını sağlayan yerleşik API'dır. Sürüklenecek elemana draggable="true" niteliği tanımlanmalıdır.

<div id="dragItem" draggable="true" ondragstart="drag(event)">Sürüklenen Eleman</div>
<div id="dropZone" ondragover="event.preventDefault()" ondrop="drop(event)">Bırakma Alanı</div>

<script>
    function drag(event) {
        event.dataTransfer.setData("text", event.target.id);
    }

    function drop(event) {
        event.preventDefault();
        const data = event.dataTransfer.getData("text");
        event.target.appendChild(document.getElementById(data));
    }
</script>


Sürükle - Bırak Olayları (Events)

* Sürüklenen Eleman Olayları: dragstart, drag, dragend
* Hedef Bırakma Alanı Olayları: dragenter, dragover, dragleave, drop

7.3 Web Workers (Arka Plan İş Parçacıkları)

Web Workers, ana kullanıcı arayüzü (UI) iş parçacığını (main thread) kilitlediğimiz ağır matematiksel hesaplamaları arka planda çalıştırmamızı sağlar.

// --- main.js (Ana İş Parçacığı) ---
const worker = new Worker('worker.js');

// Worker'a Veri Gönder
worker.postMessage({ sayi: 1000000 });

// Worker'dan Gelen Sonucu Dinle
worker.onmessage = (e) => {
    console.log('Arka Plan Hesaplama Sonucu:', e.data);
};

// --- worker.js (Arka Plan İş Parçacığı) ---
self.onmessage = (e) => {
    const veri = e.data.sayi;
    let sonuc = 0;
    for (let i = 0; i < veri; i++) {
        sonuc += i;
    }
    // Sonucu Ana İş Parçacığına Bildir
    self.postMessage(sonuc);
};


7.4 Diğer Kritik HTML5 API'ları

* History API: Sayfa yenilenmeden URL adresini günceller (pushState, replaceState). Single Page Application (SPA) mimarilerinin temelidir.
* WebSocket API: Sunucu ile istemci arasında çift yönlü (full-duplex) ve kesintisiz gerçek zamanlı veri iletişimi kurar.
* Notification API: Kullanıcıya işletim sistemi düzeyinde anlık masaüstü bildirimleri gönderir (HTTPS gerektirir).
* Clipboard API: Sistem panosuna güvenli bir şekilde metin kopyalama ve yapıştırma işlemlerini yürütür.
* File API: FileReader ve Blob nesneleri ile kullanıcı cihazındaki dosyaları yerel olarak okur.
* Observers API:
  * IntersectionObserver: Elemanların ekrana girip girmediğini tespit eder (Lazy loading için kritik).
  * MutationObserver: DOM ağacındaki değişiklikleri dinler.
  * ResizeObserver: Eleman boyutlarındaki değişimleri takip eder.
* Page Visibility API: Sekmenin kullanıcı tarafından aktif görünür olup olmadığını tespit eder.
* WebRTC: Tarayıcılar arasında doğrudan (Peer-to-Peer) sesli ve görüntülü iletişim sağlar.
* WebAssembly (WASM): C/C++/Rust kodlarının tarayıcıda native hızda çalıştırılmasını sağlar.

8. Etkileşimli Bileşenler, Şablonlar ve Web Components

8.1 Akordiyon, Modal ve Duyarlı Görseller (<details>, <dialog>, <picture>)

JavaScript Gerektirmeyen Akordiyon (<details> ve <summary>)

<details>
    <summary>Daha Fazla Bilgi Göster</summary>
    <p>Gizli akordiyon içeriği buradadır. Başlığa tıklandığında dinamik olarak açılır.</p>
</details>

<details open>
    <summary>Varsayılan Olarak Açık Başlık</summary>
    <p>Bu içerik sayfa ilk yüklendiğinde açık olarak görüntülenir.</p>
</details>


Native Modal Pencereler (<dialog>)

<dialog id="myModal">
    <h2>Sistem Uyarısı</h2>
    <p>Veritabanı kaydını silmek istediğinizden emin misiniz?</p>
    <button onclick="document.getElementById('myModal').close()">Kapat</button>
</dialog>

<script>
    const modal = document.getElementById('myModal');
    modal.showModal(); // Modal pencere olarak açar (Arka planı karartır / backdrop)
    // modal.show();    // Normal pencere olarak açar
</script>


Duyarlı Görsel Sunumu (<picture>)

<picture>
    <!-- WebP Format Önceliği -->
    <source type="image/webp" srcset="gorsel.webp">
    <!-- Mobil Ekran İçin Küçük Görsel -->
    <source media="(max-width: 600px)" srcset="kucuk.jpg">
    <!-- Standart Geri Dönüş Görseli -->
    <img src="normal.jpg" alt="Ürün Görseli">
</picture>


8.2 <template> ve Web Components (customElements)

<template> Elemanı

Sayfa yüklendiğinde DOM ağacında render edilmeyen, JavaScript ile klonlanıp kullanılan HTML şablonudur.

<template id="card-template">
    <div class="card">
        <h2 class="title"></h2>
        <p class="content"></p>
    </div>
</template>

<script>
    const temp = document.getElementById('card-template');
    const clone = temp.content.cloneNode(true);
    clone.querySelector('.title').textContent = 'Dinamik Başlık';
    document.body.appendChild(clone);
</script>


Özel HTML Bileşeni (Custom Elements)

<my-button>Özel Buton Metni</my-button>

<script>
    class MyButton extends HTMLElement {
        connectedCallback() {
            this.innerHTML = `<button class="custom-btn">${this.textContent}</button>`;
        }
    }
    customElements.define('my-button', MyButton);
</script>


9. Performans Optimizasyonu, SEO ve Core Web Vitals

9.1 Script Yükleme Stratejileri (defer, async, module) ve Browser Rendering Pipeline

Tarayıcının sayfa oluşturma adımları: Parsing -> DOM Tree + CSSOM Tree -> Render Tree -> Layout (Reflow) -> Paint (Repaint)

JavaScript yükleme stratejilerinin bu boru hattına (pipeline) etkisi:

Normal Script:  [HTML Parsing] ------> [JS Download & Execute] ------> [HTML Parsing]
Script Defer:   [HTML Parsing ----------------------------------->] -> [JS Execute]
Script Async:   [HTML Parsing ---->] -> [JS Execute] -> [HTML Parsing]


* Normal <script src="app.js">: HTML parsing işlemini kilitler (Render Blocking). Dosya indirilir, yürütülür ve ardından parsing devam eder.
* <script defer src="app.js">: HTML parsing kesintiye uğramadan dosya arka planda indirilir. DOM ağacı tamamen hazırlandıktan sonra (DOMContentLoaded öncesinde) sırasıyla yürütülür.
* <script async src="analytics.js">: Dosya arka planda indirilir. İndirme bittiği anda HTML parsing durdurulur ve JS yürütülür. Bağımsız analitik kodları için uygundur.
* <script type="module" src="app.js">: Otomatik olarak defer davranış sergiler ve ES6 modül kapsülini çalıştırır.

9.2 Kaynak İpuçları (Resource Hints)

<!-- Öncelikli yükleme yapılması gereken kritik kaynak -->
<link rel="preload" href="hero.webp" as="image">

<!-- Erken sunucu bağlantısı kurma (TLS/Handshake hızlandırır) -->
<link rel="preconnect" href="https://fonts.gstatic.com">

<!-- Bir sonraki muhtemel sayfadaki kaynağı önceden indirme -->
<link rel="prefetch" href="detay.html">

<!-- DNS çözümlemesini önceden yapma -->
<link rel="dns-prefetch" href="//cdn.example.com">


9.3 Görsel ve Düzen Optimizasyonları (CLS ve Native Lazy Load)

1. Yerel Tembel Yükleme (Native Lazy Loading): <img src="foto.jpg" loading="lazy" alt="..."> ifadesi ile görsel ekran alanına (viewport) yaklaşana kadar indirilmez. LCP (Largest Contentful Paint) değerini yükseltir.
2. Düzen Kaymasını Önleme (CLS Optimizasyonu): Görsellere kesin width ve height verilmeli (width="800" height="600"), böylece tarayıcı görsel yüklenmeden alanını ayırır. Cumulative Layout Shift (CLS) değeri 0 olur.
3. Critical CSS: İlk ekranda görünen CSS kodlarını <style> etiketiyle inline sunarak FOUC (Unstyled Content) etkisini engelleme.
4. JSON-LD Yapısal Veri (Structured Data):

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Course",
  "name": "HTML5 Eğitimi",
  "description": "Kapsamlı HTML5 Ders Notları"
}
</script>


10. Softito Eğitimi GitHub Kod Kaynakları ve Hızlı Başvuru Dizin

10.1 GitHub Deposu Kod Dosyaları Endeksi (Softito-Mobile-App-Developer)

Eğitim süresince geliştirilen ve GitHub deposunda (hyrs049/Softito-Mobile-App-Developer) yer alan tüm klasör ve kod dosyalarının dizini:

* 📁 17 Eylül
  * 📄 index.html (Temel HTML5 yapısı ve etiket denemeleri)
  * 📄 index1.html (Sayfa içi eleman dizilim alıştırması)
* 📁 17 Eylül Ödev
  * 📄 3NF.sql (Veritabanı normalizasyon dosyası)
  * 📄 mobil_tanitim.html (Mobil uygulama tanıtım landing page çalışması)
* 📁 17 eylül öncesi (Eğitim öncesi hazırlık kaynakları)
* 📁 18 Eylül (CSS ve Form giriş ders örnekleri)
* 📁 21 Eylül
  * 📄 canvas.html (Canvas API 2D çizim, dikdörtgen ve daire uygulamaları)
  * 📄 gostergeler.html (HTML5 <progress> ve <meter> elemanları)
  * 📄 iframe.html (Çerçeve ve dış içerik entegrasyonu)
  * 📄 index.html (Haftalık genel uygulama şablonu)
  * 📄 interaktif_bileşenler.html (<details>, <summary> ve <dialog> uygulamaları)
  * 📄 taslak_depo.html (Web Storage depolama yapıları)
* 📁 21 Eylül Ödev
  * 📄 urun_tanitimi.html (Semantik etiketler ve formlar içeren ürün tanıtım sayfası)
* 📁 22 Eylül & 📁 22 Eylül Ödev (İleri düzey CSS ve düzen tasarımları)
* 📁 23 Eylül & 📁 23 Eylül Ödev
  * 📄 css_sorular.md (CSS değerlendirme ve soru-cevap dokümanı)
* 📁 24 Eylül & 📁 24 Eylül Ödev
  * 📄 js_ilk.html (JavaScript DOM ve HTML5 etkileşimli giriş)
  * 📄 js_ilk_odev.html (JavaScript form doğrulama uygulamaları)
* 📁 25 Eylül
  * 📄 new.html (Web API entegrasyon örnekleri)
* 📁 28 Eylül & 📁 28 Eylül Ödev
  * 📄 klinik_yonetim_odev.dart (Dart dili geçiş örnekleri)
* 📁 29 Eylül & 📁 29 Eylül Ödev
  * 📄 iot_cihaz_yonetim.dart (IoT cihaz yönetim kodları)
* 📁 30 Eylül (Güncel ders ve proje kodları)

10.2 HTML5 Hızlı Başvuru Tablosu (Cheat Sheet)

Semantik Yapı

* <header>: Sayfa veya bölüm başlığı
* <nav>: Gezinme menüsü bağlantıları
* <main>: Birincil sayfa içeriği (Sayfada 1x)
* <article>: Bağımsız metin / makale
* <section>: Tematik içerik grubu
* <aside>: Yan panel / ek içerik
* <footer>: Sayfa veya bölüm alt bilgisi
* <figure> / <figcaption>: Medya ve açıklama grubu

Medya ve Grafik

* <video controls>: Video oynatıcı
* <audio controls>: Ses oynatıcı
* <canvas>: JS tabanlı 2D/3D çizim alanı
* <svg>: Vektörel grafik alanı
* <picture>: Duyarlı (responsive) görsel kapsayıcısı
* <track>: WebVTT altyazı dosyası izi

Form ve Input

* type="date": Tarih seçici
* type="email": E-posta doğrulama alanı
* type="tel": Nümerik telefon klavyesi
* type="number": Sayısal sınırlandırılabilir alan
* type="range": Kaydırma çubuğu (slider)
* type="color": Renk paleti seçici
* <datalist>: Giriş alanı öneri listesi
* required: Zorunlu alan niteliği
* pattern: Regex kural tanımlayıcı

Etkileşimli Bileşenler

* <details> / <summary>: Açılır/kapanır akordiyon kutusu
* <dialog>: Native modal veya diyalog kutusu
* draggable="true": Sürüklenebilir eleman niteliği
* contenteditable: İçeriği düzenlenebilir eleman niteliği
* <template>: Render edilmeyen JS şablon elemanı

Web API'ları

* localStorage: Kalıcı istemci depolama
* sessionStorage: Sekme bazlı geçici depolama
* IndexedDB: İstemci NoSQL veritabanı
* navigator.geolocation: Konum servisi
* Worker: Arka plan iş parçacığı
* History API: SPA yönlendirme yönetimi

