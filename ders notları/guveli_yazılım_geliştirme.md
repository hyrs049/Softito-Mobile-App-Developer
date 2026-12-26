---
marp: true
theme: default
class: invert
paginate: true
backgroundColor: #0f172a
color: #cbd5e1
style: |
  h1, h2, h3 {
    color: #38bdf8;
  }
  a {
    color: #00ff88;
  }
---

# 🛡️ GÜVENLİ YAZILIM GELİŞTİRME
### SoftITo Yazılım Akademisi - Ders 1
**Eğitmen:** Selahaddin Çiftçi
**Not:** Yüz Yüze Eğitime Geçiş Sınavı Hazırlık Özeti

---

## 💡 Güvenlik Felsefesi ve Yaklaşımı

* Güvenlik sonradan eklenen bir özellik değildir.
* Baştan doğru tasarlanmayan sistemler kaçınılmaz olarak sömürülür[cite: 3].
* Güvenlik bilmeyen geliştirici yalnızca çalışan kod yazar.
* Güvenlik bilen geliştirici ise saldırılara dayanıklı sistem kurar.
* Gerçek dünyada şirketleri batıran şey syntax hataları değil, güvenlik açıklarıdır.
* SQL Injection, XSS, JWT zafiyetleri, yanlış yetkilendirme, hardcoded secret kullanımı ve insecure API mimarileri gerçek dünyada şirketleri çökertir[cite: 3].
* Güvenlik özellik değil, mimaridir[cite: 3].

---

## 🎯 Yazılıma Karşı Yapılan Saldırıların Amaçları

Yazılım güvenliği, saldırı veya tehdit altındayken işlevlerin doğru bir şekilde yerine getirilmesi için esastır. Temel saldırı amaçları şunlardır:

* Yazılımın çalışmasını tamamen durdurmak ya da doğru bir şekilde çalışmasını engellemek.
* İçine zararlı kod dahil ederek veya yazılımın kodunu değiştirmek yoluyla, yazılımın çalışma akışını değiştirerek istenmeyen bir amaca hizmet etmesini sağlamak.
* Yazılımın çalışmasındaki işlemlerle ilgili bilgi edinerek zayıf noktaları tespit etmek, çalışma ortamına sızmak ve aracı olarak kullanmak.

---

## 🏗️ Yazılım Güvenliği İlkeleri (1/3)

* **Gerek Duyulan En Az Yetkiyi Ver:** Her bir yazılım işlevi, o işlevin bitirilebilmesi için gerekli en az hak kümesiyle çalıştırılmalıdır. Sistem kararlılığını ve kurulum kolaylığını artırır. Yönetici haklarıyla çalıştırılmamalıdır.
* **Tüm Erişimleri Denetle:** Her bir öğeye yapılan her bir erişimde yetki kontrolü yapılmalıdır. Normal durumların dışında bakım safhalarında da erişim denetlenmeli, bir istek alınırken yapılan kontrol, yanıt verilirken de yapılmalıdır.
* **Varsayılan Değerleri Güvenli Hale Getir:** Kullanılan tüm varsayılan değerlerin güvenliği artıracak şekilde seçilmesi gerekmektedir. Herkes tarafından okunabilen dizinler, IP sahtekarlığına izin veren ayarlar açıklık yaratır.

---

## 🏗️ Yazılım Güvenliği İlkeleri (2/3)

* **Ortak Erişilen Kaynaklara Farklı Kanallardan Eriş:** Kaynaklara erişen mekanizmalar ortak kullanılmamalıdır (paylaşılan dosyalar, ortak port vb.). Ortak kullanım yan kanal saldırılarına neden olur.
* **En Zayıf Halkayı Tespit Et ve Güçlendir:** Yazılımın güvenliği en zayıf halkanın güvenliği kadardır. Bu halka tespit edilip riski karşılayacak şekilde yeniden tasarlanmalıdır.
* **Saldırı Yüzey Alanını Azalt:** Saldırı yüzey alanı, saldırganın veri girebileceği veya yetkisiz işlem yapabileceği noktaların tümüdür. Gereksiz özellikler eklenmemeli, iletişim noktaları sınırlanmalıdır.

---

## 🏗️ Yazılım Güvenliği İlkeleri (3/3)

* **Savunma Derinliği Oluştur:** Savunma mekanizmalarının katmanlı olarak uygulanmasından oluşur. Bir mekanizma aşıldığında sistem tamamen savunmasız kalmaz.
* **Basit Güvenlik Mekanizması Tasarla:** Güvenlik mekanizmaları mümkün olduğunca basit olmalıdır. Bu sayede hata olasılığı azalır ve hataların düzeltilmesi kolaylaşır[cite: 1].
* **Anlaşılabilir ve Kolay Kullanılabilir Mekanizma:** Kullanıcı işini en kolay şekilde ancak en az yetkiyle yapabilmelidir[cite: 1]. Aksi halde kullanıcı güvenliği aşmanın yollarını arayabilir[cite: 1].

---

## 💻 Kod Örnekleri: SQL Injection

Kullanıcı inputunu direkt query içine koyarsan saldırgan veritabanını manipüle eder. String birleştirerek sorgu yazmak amatör hatasıdır, parametreli sorgular kullanılmalıdır[cite: 3].

**❌ Güvensiz Kod:**
```javascript
const query = "SELECT * FROM users WHERE email='" + email + "' AND password='" + password + "'"; 
db.query(query);
** ✔ Güvenli Kod:**
const query = "SELECT * FROM users WHERE email=? AND password=?"; 
db.execute(query, [email,password]);
**💻 Kod Örnekleri: XSS (Cross-Site Scripting)**
Kullanıcı inputunu filtrelemezsen saldırgan JavaScript çalıştırabilir.   
**❌ Güvensiz Kod:**
div.innerHTML = userComment;

**✔ Güvenli Kod:**
div.innerText = userComment;

**💻 Kod Örnekleri: JWT ve CSRF**
JWT Güvenliği: Hardcoded secret kullanırsan veya secret sızarsa token sistemi çöker. Expiration ve refresh token mekanizması gerekir[cite: 3].

  - ❌ const secret = "123456";
  -   ✔ const secret = process.env.JWT_SECRET;   
CSRF Koruması: Token kontrolü yoksa saldırgan kullanıcı adına işlem yapabilir.
-❌ app.post("/transfer", (req,res)=>{ /* işlem */ });
-✔ app.use(csrf()); app.post("/transfer", (req,res)=>{ /* kontrol */ });



**💻 Kod Örnekleri: Şifre Güvenliği**
Şifreyi düz text saklamak profesyonel olmayan kritik hatadır[cite: 2]. SHA256 tek başına yetmez, modern standart olan bcrypt veya Argon2 ile hashlemek gerekir

**❌ Güvensiz Kod:**
db.save(password);

**✔ Güvenli Kod:**
const hashed = await bcrypt.hash(password, 10); 
db.save(hashed);


**🔎 Güvenlik Analiz Yöntemleri**
-Statik Analiz (Static Analysis): Yazılımı çalıştırmadan analiz etmeyi amaçlar[cite: 1]. Hızlıdır ancak bazı gizli hataları bulamayabilir[cite: 1]. Kaynak kodu, mimari ve gereksinimler üzerinde yapılabilir
- Sembolik Koşturma (Symbolic Execution): Kodu soyutlayarak tüm olası çalıştırmaları modeller ve bir koşturma ağacı oluşturur[cite: 1]. Statik analizin bulamadığı derinlerdeki hataları bulabilir
- Biçimsel (Formal) Yöntemler: Matematik ve mantık temelli analizlerdir (Örn: havacılık, otomotiv sektörlerinde kullanılır)[cite: 1]. Teorem doğrulama ve mantık yöntemleriyle sıfır hata hedeflenir

**🔎 Güvenlik Analiz Yöntemleri**
  -Dinamik Analiz: Çalışan yazılım üzerinde ve gerçek çalışma ortamında yapılan analizlerdir
     * Ağ Tarayıcıları / Dinleyicileri: nmap, wireshark gibi araçlar kullanılır
     * Zayıflık Tarayıcıları: OpenVAS, OWASP ZAP, sqlmap gibi araçlarla zafiyetler aranır
  -Rastgele (Fuzz) Testi: Yazılıma geçersiz, beklenmeyen veya rastgele veri girdisinde bulunarak hataların ve sömürülebilir açıkların gözlemlenmesidir
  - Negatif Test: En az 8 karakter istenen bir yere 7 karakter girip yazılımın kuralları ihlal edip etmediğinin test edilmesidir

**⚙️ Güvenli Çalışma Ortamı & Mimari**
   - Uygulama Konteyneri: Programı en düşük yetki prensibine göre yalıtarak zayıflıkları ciddi şekilde azaltır
   -Mikro Servis Mimarisi: Küçük, bağımsız servislerin konteynerler aracılığıyla iletişim kurmasıdır. Saldırı yüzeyini parçalayarak yalıtı
   -Sıkılaştırma (Hardening): Gereksiz yazılımları kaldırmayı ve en güvenli yapılandırmayı (OpenSCAP, Puppet, Chef vb. araçlarla) seçmeyi içerir
   - Değişen Hedef Savunması: Bellek taşımı saldırılarını engellemek için yığın belleğini rastgele hale getiren (ASLR) tekniklerdir


**🔄 Güvenli Yazılım Geliştirme Yaşam Döngüsü (SDLC)**
   -Risk ve Varlık Analizi: İş kuralları, veritabanları, şifreleme anahtarları gibi varlıklar belirlenir ve maddi değer/iş sürecine etki bakımından (Düşük-Orta-Yüksek) sınıflandırılır
   - Tehdit Modelleme: STRIDE veya ENISA yöntemleriyle insan kaynaklı veya doğal tehditler kategorize edilir
   - Geliştirici Eğitimi: Eğitim, saldırılara proaktif önlem alınmasını sağladığından toplam güvenlik maliyetini düşürür
   -Çerçeveler: Microsoft SDL (Yazılım geliştirme yaşam döngüsü), OWASP SAMM (Olgunluk modeli) ve BSIMM gibi çerçeveler benimsenmelidir.