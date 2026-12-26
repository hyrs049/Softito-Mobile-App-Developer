# Softito

**Hazırlayan:** Hayrunnisa Sarı  
**Kapsam:** Eylül 2026 boyunca birlikte çalıştığımız tüm ders konuları ve ödevler

> **Önemli not:** Bu notlar, derslerde sorduğun sorulardan ve ödevlerden kaydedilen konu başlıklarına dayanıyor. Sohbetlerde gönderdiğin kodların tamamı birebir saklanmadığı için kodları, kayıtlı özetlerden ve derste işlenen konulardan yeniden kurdum. Her konuyu "yazılımdan hiç anlamayan birine anlatır gibi" benzetmelerle, sıfırdan başlayarak yazdım.

## İçindekiler

1. Algoritma ve Akış Şeması
2. Veri Yapıları: Big-O ve Bağlı Liste
3. Ağ ve Sistem Temelleri
4. Git, GitHub ve Yazılım Mimarisi (SOLID, Clean Code)
5. Tasarım Desenleri
6. Mobil Güvenlik
7. SQL ve Veritabanı
8. HTML5
9. CSS3 (Flexbox, BEM, Grid)
10. JavaScript: Sipariş Kokpiti
11. Dart ve Flutter
12. Ödevlerin Tarih Sıralı Özeti

---

# 1. Algoritma ve Akış Şeması

## Algoritma nedir?
Algoritma, bir işi yapmak için sırayla izlenen adımlardır. Yemek tarifi en iyi benzetmedir: malzemeler (giriş), yapılış adımları (işlem), ortaya çıkan yemek (çıkış). Bilgisayar çok hızlıdır ama hiç yaratıcı değildir; ona her şeyi adım adım söylemek zorundasın.

## Derste kullanılan "Adım-Adım Algoritma" formatı
- Başlıkta **Algoritma:**, **Giriş:**, **Çıkış:** satırları yazılır.
- **Adım 1: Başla** ile başlanır, adımlar numaralanır.
- Koşullar **EĞER ... İSE:** şeklinde yazılır.
- Atlamalar **GİT ADIM X** ile yapılır.
- Son adım **Bitir**'dir.

Örnek (sayının pozitif mi negatif mi olduğunu bulma):

```
Algoritma: Sayı Kontrolü
Giriş: sayı
Çıkış: "Pozitif", "Negatif" veya "Sıfır"

Adım 1: Başla
Adım 2: sayıyı oku
Adım 3: EĞER sayı > 0 İSE: "Pozitif" yaz, GİT ADIM 6
Adım 4: EĞER sayı < 0 İSE: "Negatif" yaz, GİT ADIM 6
Adım 5: "Sıfır" yaz
Adım 6: Bitir
```

## Akış şeması şekilleri
| Şekil | Anlamı | Benzetme |
|---|---|---|
| Oval | Başla / Bitir | Yolun başlangıç ve bitiş tabelası |
| Paralelkenar | Giriş / Çıkış | Kapıdan içeri veri girişi, dışarı sonuç çıkışı |
| Dikdörtgen | İşlem | "Şunu hesapla" kutusu |
| Eşkenar dörtgen | Karar (Evet/Hayır) | Yol ayrımı. Çıkan iki yol da etiketlenmelidir |

Kural: Her karar kutusundan en az iki ok çıkar (Evet/Hayır) ve oklar akışın yönünü gösterir.

---

# 2. Veri Yapıları: Big-O ve Bağlı Liste(bu kısımda kendi ders notum ile karışmı olabilir)

## Big-O notasyonu
Bir programın girdi büyüdükçe ne kadar yavaşladığını anlatan "yavaşlama karnesi"dir. Telefon rehberinde birini aramayı düşün: 10 kişilik rehberde de 10.000 kişilik rehberde de aynı yöntemi (baştan sona bakmak) kullanırsan 10.000 kişide 1000 kat daha uzun sürer. Big-O bu büyümeyi sayıyla gösterir.

| Notasyon | Adı | Günlük hayat benzetmesi |
|---|---|---|
| O(1) | Sabit | Çantanın ön cebinden anahtarı almak. Çanta ne kadar dolu olursa olsun aynı süre |
| O(log n) | Logaritmik | Sözlükte kelime aramak. Ortadan açıp yarısını eliyorsun |
| O(n) | Doğrusal | Kitabı baştan sona okumak |
| O(n log n) | Hızlı sıralamalar | Kartları iyi bir yöntemle sıralamak |
| O(n²) | Karesel | Sınıftaki herkesin herkesle tokalaşması |

## Hocanın yöntemi: Adım sayma (step counting)
Her satırın kaç kez çalıştığı sayılır, toplanır, sonra sadeleştirilir.

```java
int toplam = 0;                  // 1 kez
for (int i = 0; i < n; i++) {    // i=0: 1 kez, kontrol: n+1 kez, i++: n kez
    toplam += i;                 // n kez
}
return toplam;                   // 1 kez
```

Toplam: 1 + 1 + (n+1) + n + n + 1 = **3n + 4**. Sadeleştirme kuralları:
1. Sabitler atılır (4 gider).
2. Katsayılar atılır (3n -> n).
3. En büyük terim kalır.

Sonuç: **T(n) = 3n + 4, yani O(n)**.

İç içe iki döngü varsa (n x n kez çalışır) sonuç O(n²) olur.

## Bağlı liste (Linked List)
Dizi (array) yan yana dizilmiş numaralı dolaplar gibidir. Bağlı liste ise "hazine avı"na benzer: her ipucu kâğıdı (düğüm) hem bir bilgi taşır hem bir sonraki ipucunun nerede olduğunu söyler. Başka yere erişmek için ilk ipucundan başlayıp zinciri takip edersin.

- **Tek yönlü bağlı liste:** her düğümde veri + `sonraki` bağı vardır. Sadece ileri gidebilirsin.
- **Çift yönlü bağlı liste:** her düğümde veri + `sonraki` + `onceki` bağı vardır. İleri geri gidilir. Fazladan bir bağ taşıdığı için biraz daha fazla bellek ister.

### Java (hocanın stili: Türkçe isimler)
```java
class Dugum {
    int veri;
    Dugum sonraki;
    Dugum(int veri) { this.veri = veri; }
}

class BagliListe {
    Dugum ilk;   // listenin başı (head)

    // Başa ekleme: O(1)
    void basaEkle(int veri) {
        Dugum yeni = new Dugum(veri);
        yeni.sonraki = ilk;   // yeni düğüm eski başı göstersin
        ilk = yeni;           // yeni düğüm artık baş
    }

    // Sona ekleme: O(n) çünkü sona kadar yürümek gerekir
    void sonaEkle(int veri) {
        Dugum yeni = new Dugum(veri);
        if (ilk == null) { ilk = yeni; return; }
        Dugum gecici = ilk;
        while (gecici.sonraki != null) {
            gecici = gecici.sonraki;
        }
        gecici.sonraki = yeni;
    }

    // Değere göre silme
    void sil(int veri) {
        if (ilk == null) return;
        if (ilk.veri == veri) { ilk = ilk.sonraki; return; }
        Dugum gecici = ilk;
        while (gecici.sonraki != null && gecici.sonraki.veri != veri) {
            gecici = gecici.sonraki;
        }
        if (gecici.sonraki != null) {
            gecici.sonraki = gecici.sonraki.sonraki; // aradaki düğümü atla
        }
    }

    void yazdir() {
        Dugum gecici = ilk;
        while (gecici != null) {
            System.out.print(gecici.veri + " -> ");
            gecici = gecici.sonraki;
        }
        System.out.println("null");
    }
}
```

Önemli fikir: **silme = atlama**. Silinecek düğümün öncekisi, silinecek düğümü atlayıp bir sonrakini gösterir. Düğüm artık kimse tarafından gösterilmediği için çöpe gider.

### C dilinde aynı yapı
```c
#include <stdio.h>
#include <stdlib.h>

struct Dugum {
    int veri;
    struct Dugum *sonraki;
    struct Dugum *onceki;   // çift yönlü için
};

struct Dugum *ilk = NULL;   // global ilk (head) işaretçisi

void sonaEkle(int veri) {
    struct Dugum *yeni = (struct Dugum*) malloc(sizeof(struct Dugum));
    yeni->veri = veri;
    yeni->sonraki = NULL;
    yeni->onceki = NULL;
    if (ilk == NULL) { ilk = yeni; return; }
    struct Dugum *gecici = ilk;
    while (gecici->sonraki != NULL) gecici = gecici->sonraki;
    gecici->sonraki = yeni;
    yeni->onceki = gecici;
}
```
Java'da çöpü otomatik toplayıcı temizler, C'de `malloc` ile aldığın belleği `free` ile kendin geri vermelisin.

### Quiz hazırlık ipuçları
- Hocanın kod stili: global `ilk`, düğüm alanları `sonraki`/`onceki`, gezinme değişkeni `gecici`.
- Ekleme/silmede önce yeni bağları kur, sonra eski bağları kopar. Sırayı karıştırırsan listenin kalanını kaybedersin.
- Boş liste ve tek elemanlı liste durumlarını hep ayrıca kontrol et.
- Arama O(n), başa ekleme O(1), sona ekleme (son işaretçi yoksa) O(n).

Programlamaya Giriş II kapsamında çalıştığın diğer konular: arama/sıralama, dosya işlemleri, struct, yığıt (stack: son giren ilk çıkar, üst üste tabak gibi), kuyruk (queue: ilk giren ilk çıkar, market kuyruğu gibi), BST (ikili arama ağacı: soldakiler küçük, sağdakiler büyük).

---
# 3. Ağ ve Sistem Temelleri

## OSI referans modeli
İnternetteki veri yolculuğunu 7 katmana bölen bir haritadır. Mektup göndermeye benzetebilirsin: sen mektubu yazarsın, zarfa koyarsın, postane sınıflandırır, kamyon taşır. Her aşama kendi işini yapar, diğerinin nasıl çalıştığını bilmek zorunda değildir.

| Katman | Adı | Ne yapar | Örnek |
|---|---|---|---|
| 7 | Uygulama | Kullanıcının gördüğü servisler | HTTP, DNS, FTP |
| 6 | Sunum | Şifreleme, sıkıştırma, format | TLS/SSL, JPEG |
| 5 | Oturum | Konuşmayı açar/kapatır | Oturum yönetimi |
| 4 | Taşıma | Veriyi parçalara böler, güvenilir iletir | TCP, UDP, port |
| 3 | Ağ | Adresleme ve yönlendirme | IP, router |
| 2 | Veri bağı | Aynı ağdaki cihazlar arası iletim | MAC adresi, switch |
| 1 | Fiziksel | Kablo, sinyal, Wi-Fi | Ethernet, fiber |

Sorun giderme ipucu: "İnternet yok" deyince aşağıdan yukarı git. Kablo takılı mı (1)? Ağa bağlı mıyım (2)? IP aldım mı (3)? Port/firewall engeli var mı (4)? Uygulama sorunu mu (7)?

## Frekans neden önemli?
Veri, radyo dalgası ya da ışık sinyali olarak taşınır. Frekans yükseldikçe saniyede daha fazla bilgi taşıyabilirsin (daha geniş bant), ama yüksek frekans duvar gibi engellerde daha çabuk zayıflar. Wi-Fi 2,4 GHz uzağa gider ama yavaştır, 5 GHz hızlıdır ama menzili kısadır.

## IPv4 -> IPv6
IP adresi evin posta adresi gibidir. IPv4 yaklaşık 4,3 milyar adres sunar (32 bit). Telefon, saat, buzdolabı derken adresler tükendi. IPv6 128 bit olduğu için pratikte tükenmez bir adres havuzu sunar.

## 20 soruluk testteki kavramlar

**NAT (Network Address Translation):** Apartman girişindeki kapıcı gibi. Dışarıya tek bir ortak adres (apartmanın adresi) görünür, içerideki dairelerin (özel IP'lerin) kim olduğu gizlenir. Gelen paketi hangi daireye vereceğini bir tabloda tutar.

**DHCP ve DORA:** DHCP, cihaza otomatik IP adresi dağıtan görevlidir. Dört adımda çalışır:
1. **D**iscover: Cihaz "Burada biri var mı, bana adres lazım" diye bağırır.
2. **O**ffer: DHCP sunucusu "Sana şu adresi verebilirim" der.
3. **R**equest: Cihaz "Evet, o adresi istiyorum" der.
4. **A**cknowledge: Sunucu "Tamam, adres senindir" diye onaylar.

**Firewall (güvenlik duvarı):** Binanın güvenlik görevlisi. Kurallara göre hangi trafiğin girip çıkabileceğine karar verir.

**DDoS:** Bir dükkâna aynı anda binlerce sahte müşterinin girip gerçek müşterilerin içeri girmesini engellemesi. **Phishing (oltalama):** Banka gibi görünen sahte sitelerle şifreni çalmaya çalışmak.

**TLS/SSL:** İnternette konuşmanı kilitli zarfa koyar. Sitenin başındaki `https` ve kilit simgesi bunu gösterir. **Şifreleme:** Mesajı anahtarı olmayanın okuyamayacağı hâle getirmek.

**Load balancer (yük dengeleyici):** Restoranda kapıdaki görevli gibi, gelen müşterileri boş masalara (sunuculara) dağıtır. Biri çökerse diğerlerine yönlendirir.

**CDN (Content Delivery Network):** Görselleri ve dosyaları dünyanın birçok noktasındaki depolarda tutar. İstanbul'dan giren kullanıcı, ABD'deki sunucu yerine yakındaki depodan alır, yani daha hızlı yüklenir.

**P2P (Peer-to-Peer):** Merkezi sunucu yok, herkes hem istemci hem sunucudur. Mahalleden kitap ödünç alışverişi gibi.

**Mikroservis:** Tek dev uygulama yerine her işi (ödeme, sepet, kullanıcı) ayrı küçük servislere bölmek. Büyük bir mutfak yerine her yemeğe özel küçük tezgâhlar kurmak gibi. **Serverless:** Sunucu yönetimini bulut sağlayıcıya bırakıp sadece fonksiyonunu çalıştırmak, kullandığın kadar ödemek.

**Konteyner ve VM:** VM (sanal makine) kendi işletim sistemiyle gelen komple bir "ayrı ev"dir, ağırdır. Konteyner (Docker gibi) aynı bina içinde paylaşılan temelli bir "oda"dır, hafif ve hızlı açılır.

**traceroute:** Paketin hedefe giderken uğradığı her durağı (router'ı) listeler. Yavaşlığın veya kopmanın nerede olduğunu bulmak için kullanılır.

**DNS portu:** DNS internetin telefon rehberidir, `google.com` adını IP adresine çevirir. Standart portu **53**'tür.

**Subnet (alt ağ):** Büyük bir ağı küçük mahallelere bölmek. Örneğin `192.168.1.0/24` demek ilk 24 bit ağ kısmıdır, geriye 8 bit yani 254 kullanılabilir cihaz adresi kalır.

**MTU:** Ağdan tek seferde geçebilecek en büyük paket boyutu (genelde 1500 bayt). Büyük kutuyu dar kapıdan geçirmek için parçalara ayırmak gerekir.

**IaC (Infrastructure as Code):** Sunucuları elle kurmak yerine kodla tanımlamak (Terraform gibi). Aynı kodu çalıştırınca aynı altyapı çıkar, tıpkı tarif gibi.

## HTTP response header'ları (Hepsiburada ödevi)
Tarayıcıda sağ tık > İncele > Network sekmesinde bir isteğe tıklayınca sunucunun cevabıyla birlikte gönderdiği "zarf üstü notlar"ı görürsün.

| Header | Anlamı |
|---|---|
| `Accept-Ranges: bytes` | Sunucu "dosyayı parça parça (aralık olarak) isteyebilirsin" der. Video ileri sarmak, yarım kalan indirmeyi sürdürmek için gerekir |
| `Cache-Control` | Tarayıcı bu cevabı ne kadar süre saklayabilir. `max-age=3600` ise 1 saat boyunca yeniden sormadan kullanır |
| `ETag` | Dosyanın parmak izi. Tarayıcı bir sonraki istekte "elimdeki ETag bu, değişti mi?" diye sorar, değişmediyse sunucu sadece "değişmedi" (304) der, dosyayı yeniden göndermez |
| `Strict-Transport-Security` (HSTS) | "Bu siteye daima https ile bağlan" talimatı. Güvensiz bağlantıya düşmeyi engeller |
| `X-Cache` / Akamai | İçeriğin CDN önbelleğinden (HIT) mi yoksa kaynağından (MISS) mı geldiğini gösterir. Hepsiburada gibi büyük siteler Akamai CDN kullanır |
| `X-Varnish-Forward` | Varnish adlı önbellek/ters proxy katmanından geçtiğini belirten iç izleme bilgisi |

Neden bu değerler var? Büyük bir e-ticaret sitesi milyonlarca kullanıcıya hızlı ve güvenli cevap vermek zorundadır: önbellek başlıkları hız, HSTS güvenlik, CDN başlıkları ölçeklenme içindir.

## HTTP, REST ve API
- **HTTP metodları:** GET (oku), POST (oluştur), PUT/PATCH (güncelle), DELETE (sil).
- **Durum kodları:** 200 başarılı, 201 oluşturuldu, 301 taşındı, 304 değişmedi, 400 hatalı istek, 401 kimlik doğrulanmamış, 403 yetkisiz, 404 bulunamadı, 500 sunucu hatası.
- **REST:** Kaynakları URL ile adlandırıp HTTP metodlarıyla yönetme tarzı. Örnek: `GET /siparisler/5`, `POST /siparisler`.
- **JSON:** Veriyi `{ "ad": "Latte", "fiyat": 85 }` gibi anahtar-değer biçiminde taşıyan metin formatı.

---

# 4. Git, GitHub ve Yazılım Mimarisi

## Git ve GitHub Desktop
Git, dosyalarının geçmişini kaydeden bir "zaman makinesi"dir. GitHub bu geçmişin internetteki deposudur. Temel döngü:
1. Dosyayı değiştir.
2. **Commit:** Değişikliği açıklayıcı bir mesajla kaydet (oyunda "checkpoint" gibi).
3. **Push:** Kayıtları GitHub'a gönder.

Hocanın kuralı: Ödevi GitHub'a göndermezsen 0. Klasör düzenin: "17 Eylül Öncesi", "17 Eylül" (ders notları), "17 Eylül Ödev".

## .gitignore
Git'in "bunları takip etme, GitHub'a gönderme" listesidir.

```
# Gizli tutulması gerekenler
.env
.env.local
*.key
secret_keys.json
google_services.json

# Bağımlılık ve derleme klasörleri
/node_modules/
/builds/
/.dart_tool/
/dist/

# İşletim sistemi çöpleri
.DS_Store
Thumbs.db
```
- **Gizli dosyalar:** API anahtarı veya şifre GitHub'a çıkarsa herkes kullanabilir. Bir kez pushlanırsa silmek bile yetmez, geçmişte kalır.
- **Bağımlılık klasörleri:** `npm install` ile zaten yeniden oluşturulabilir, gereksiz yer kaplar.
- **OS çöpleri:** Projeyle ilgisi olmayan sistem dosyaları.

## Branch (dal) ve merge conflict
Branch, ana kopyayı bozmadan denemeler yaptığın paralel evrendir. İki kişi (ya da iki branch) **aynı dosyanın aynı satırını** farklı değiştirirse Git hangisini seçeceğini bilemez, buna **merge conflict** denir. Dosyada şu işaretler çıkar:

```
<<<<<<< HEAD
şu anki branch'teki hâl
=======
birleştirilen branch'teki hâl
>>>>>>> feature/ikinci-dal
```
Çözüm: Hangisini (ya da ikisinin karışımını) istediğine karar ver, işaret satırlarını sil, dosyayı kaydet ve commit et. Ödevde bilerek çakışma yaratıp GitHub Desktop ve VS Code ile çözmen istendi.

## Git Flow
Büyük ekipler için katı bir dal düzeni:
- **main:** Canlıdaki, her zaman çalışan sürüm.
- **develop:** Sıradaki sürümün hazırlandığı ana geliştirme dalı.
- **feature/\*:** Her yeni özellik için ayrı dal, bitince develop'a birleşir.
- **release/\*:** Yayın öncesi son kontrol ve düzeltmeler.
- **hotfix/\*:** Canlıdaki acil hata için main'den açılan hızlı yama dalı.

## Trunk-Based Development
Tek ana dal (trunk) vardır; herkes çok kısa ömürlü (saatler/1-2 gün) dallar açıp hemen ana dala birleştirir. Otomatik testlerin (CI) çalışması şarttır. Git Flow'a göre daha hızlı ve daha az birleştirme sıkıntısı vardır, ama disiplin ister.

| | Git Flow | Trunk-Based |
|---|---|---|
| Dal ömrü | Uzun | Çok kısa |
| Yayın | Planlı, release dalıyla | Sürekli |
| Uygun | Büyük, aralıklı yayınlar | Hızlı, sürekli teslimat |

## Semantik versiyonlama (SemVer)
`MAJOR.MINOR.PATCH` (ör. v1.2.0): **MAJOR** geriye dönük uyumsuz değişiklik, **MINOR** yeni özellik, **PATCH** hata düzeltmesi. Ödevlerde **v1.1.0** (refactor) ve **v1.2.0** (KahveGo tasarımı) etiketli GitHub Release'ler istendi. Tag, geçmişteki belli bir noktaya konan "bu sürüm" etiketidir.

## SOLID ve Clean Code (spagetti_proje.dart ödevi)
**Spagetti kod**, her şeyin birbirine dolandığı, tek bir yerde yapılan düzensiz koddur.

| Harf | İlke | Benzetme |
|---|---|---|
| **S** | Single Responsibility: bir sınıfın tek sorumluluğu olmalı | Aşçı yemek yapar, kasiyer hesap alır. İkisi aynı kişi olmaz |
| **O** | Open/Closed: genişlemeye açık, değişikliğe kapalı | Prize yeni cihaz takarsın, prizin içini sökmezsin |
| **L** | Liskov Substitution: alt sınıf, üst sınıfın yerine sorunsuz geçebilmeli | Her "araba" anahtarla çalışmalı |
| **I** | Interface Segregation: kullanılmayan metodları dayatma | İşe alım formunda alakasız sorular olmaz |
| **D** | Dependency Inversion: somut sınıfa değil soyuta bağlan | Duvara değil prize bağlan, cihazı değiştirmek kolay olur |

**Clean Code kuralları:** anlamlı isimler (`x` yerine `toplamFiyat`), küçük ve tek iş yapan fonksiyonlar, tekrar eden kodu birleştirme (DRY), gereksiz yorum yerine açık kod, sihirli sayı yerine adlı sabit.

**KahveGo ödevi (ODEV.md):** Kahve sipariş uygulaması için üç parça hazırlandı: (1) akış şeması/sözde kod, (2) REST API endpoint ve JSON tasarımı, (3) Clean Code/SOLID teşhisi. Örnek API tasarımı:

```
POST   /api/siparisler           -> yeni sipariş oluştur
GET    /api/siparisler/{id}      -> siparişi getir
PATCH  /api/siparisler/{id}      -> durum güncelle
DELETE /api/siparisler/{id}      -> siparişi iptal et

Örnek istek gövdesi:
{
  "musteriId": 12,
  "urunler": [ { "urunId": 3, "adet": 2 } ],
  "not": "Az şekerli"
}
```
Teslim yolu: `feature/kahvego-tasarim` dalı > main'e Pull Request > merge > v1.2.0 Release > LMS'e link.

---
# 5. Tasarım Desenleri

Tasarım deseni, yazılımcıların tekrar tekrar karşılaştığı sorunlar için geliştirdiği hazır çözüm tarifleridir.

## Singleton
Bir sınıftan **sadece tek bir nesne** üretilmesini garanti eder. Ülkenin tek bir cumhurbaşkanı olması gibi. Ayar yöneticisi, veritabanı bağlantısı gibi yerlerde kullanılır.

```dart
class AyarYoneticisi {
  static final AyarYoneticisi _tek = AyarYoneticisi._ic();
  factory AyarYoneticisi() => _tek;   // her çağrıda aynı nesne
  AyarYoneticisi._ic();
  String tema = 'açık';
}
```
SOLID ihlali riski: Her yerden erişildiği için gizli bağımlılık yaratır, test etmek zorlaşır (D ilkesi), ayrıca sınıf hem kendi işini hem de "tek kalma" işini yapar (S ilkesi).

## Factory
Nesneyi `new` ile doğrudan üretmek yerine bir "fabrikaya" sipariş verirsin. Hangi alt sınıfın üretileceğine fabrika karar verir.

```dart
abstract class Bildirim { void gonder(); }
class Sms extends Bildirim { void gonder() => print('SMS gitti'); }
class Eposta extends Bildirim { void gonder() => print('E-posta gitti'); }

class BildirimFabrikasi {
  static Bildirim uret(String tur) {
    switch (tur) {
      case 'sms': return Sms();
      case 'eposta': return Eposta();
      default: throw Exception('Bilinmeyen tür');
    }
  }
}
```
Yeni tür eklenince `switch` değişir, bu da Open/Closed ilkesini zorlar.

## Observer
Gazete aboneliği gibi: yayıncı (subject) bir şey olunca tüm abonelere (observer) otomatik haber verir. Flutter'da `Stream`, `ChangeNotifier` bu mantığı kullanır.

## Builder ve copyWith
Çok parametreli nesneyi adım adım kurmaktır, tıpkı sandviçe katman katman malzeme eklemek gibi. Flutter'da `copyWith` mevcut nesnenin bir kopyasını, sadece istediğin alanları değiştirerek üretir (nesneler değişmez/immutable olduğunda çok işe yarar).

```dart
class Kullanici {
  final String ad;
  final int yas;
  const Kullanici({required this.ad, required this.yas});

  Kullanici copyWith({String? ad, int? yas}) =>
      Kullanici(ad: ad ?? this.ad, yas: yas ?? this.yas);
}
// var yeni = eski.copyWith(yas: 21);
```

## Adapter
Yabancı ülkede prize takmak için kullandığın çevirici fiş gibi: uyumsuz iki arayüzü birbirine bağlar. Örneğin farklı JSON formatı sunan harici bir API'yi kendi uygulamanın model yapısına çevirir.

## Repository ve offline-first
Uygulama, verinin nereden geldiğini (internet, yerel veritabanı) bilmek zorunda kalmaz; her şeyi tek bir "depo görevlisi" (Repository) üzerinden ister. **Offline-first:** Önce yerel veritabanından göster, internet varsa arka planda güncelle. Kullanıcı internet yokken de uygulamayı kullanabilir.

---

# 6. Mobil Güvenlik

## Tersine mühendislik ve APK decompilation
APK, Android uygulamanın paketidir (aslında bir zip). **jadx-gui** gibi araçlar derlenmiş kodu tekrar okunabilir Java koduna çevirir. Yani uygulamanı kuran herkes kodunu inceleyebilir. Bu yüzden kod içine şifre/anahtar gömmek büyük hatadır. Savunma: kod gizleme (obfuscation/ProGuard/R8), hassas veriyi sunucuda tutmak.

Ödevde `chrome.apk` dosyasını jadx-gui ile açıp decompile ettin: sol ağaçta paket yapısı, sağda kod, `AndroidManifest.xml`'de izinler görülür.

## OWASP Mobile ve API key güvenliği
OWASP, güvenlik açıklarını listeleyen bir kuruluştur. Klasik hata: API anahtarını doğrudan koda yazmak (`const apiKey = "abc123"`). Decompile edildiğinde anahtar ortaya çıkar. Doğrusu: anahtarı sunucuda tutmak ya da en azından derleme sırasında ortam değişkeniyle vermek.

## SharedPreferences vs KeyStore/Keychain
- **SharedPreferences:** Düz metin dosyasında tutulan ayarlar. Eve bırakılmış post-it gibi, root'lu cihazda herkes okur. Şifre/token için uygun değil.
- **Android KeyStore / iOS Keychain:** Donanımsal kasa. Anahtarı işlemcideki izole bölgede saklar, uygulama bile anahtarı çıkaramaz, sadece "bununla şifrele/çöz" der. Hassas veri için doğru yer.

## MitM ve SSL pinning
**Man-in-the-Middle:** Telefonun ile sunucu arasına giren saldırgan, trafiği izler ya da değiştirir (kafedeki sahte Wi-Fi gibi). **SSL pinning:** Uygulamaya sunucunun sertifikasının parmak izini önceden gömersin; araya giren sahte sertifika parmak iziyle uyuşmaz ve bağlantı reddedilir. Sahte kimlikle gelen birini, elindeki fotoğrafla karşılaştırıp kapıdan çevirmek gibi.

## SHA-256 hashing ve AES-256 encryption
| | Hashing (SHA-256) | Encryption (AES-256) |
|---|---|---|
| Yön | Tek yönlü, geri çevrilemez | İki yönlü, anahtarla çözülür |
| Amaç | Bütünlük, şifre doğrulama | Gizlilik |
| Benzetme | Parmak izi | Kilitli kasa |

Şifreler hash'lenerek saklanır (hatta tuzlanarak/salt). Kullanıcı şifre girince hash'i hesaplanıp kayıtlıyla karşılaştırılır. Kimsenin gerçek şifreyi bilmesine gerek kalmaz.

## Ekran güvenliği: FLAG_SECURE
Android'de pencereye bu bayrağı koyarsan ekran görüntüsü ve ekran kaydı engellenir, son uygulamalar ekranında da içerik gizlenir. Banka uygulaması için önemlidir. `setContentView`'dan **önce** çağrılır:

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    window.setFlags(
        WindowManager.LayoutParams.FLAG_SECURE,
        WindowManager.LayoutParams.FLAG_SECURE
    )
    setContentView(R.layout.activity_main)
}

// Bayrağı kaldırmak için:
window.clearFlags(WindowManager.LayoutParams.FLAG_SECURE)
```
**iOS tarafı:** Uygulama arka plana atılırken ekrana bulanıklaştırma (blur) örtüsü konur. Ekran kaydı tespiti için `UIScreen.main.isCaptured` kontrol edilir, kayıt varsa içerik gizlenir.

## Tapjacking / Overlay (gölgeleme) saldırısı
Zararlı uygulama, senin güvendiğin uygulamanın **üstüne görünmez veya sahte bir katman** çizer. Sen "Kazandın" butonuna basarken aslında altındaki "İzin ver" veya "Para gönder" butonuna basmış olursun. Şeffaf cam üstüne çizilmiş sahte düğme gibi. Savunma: dokunma olayını, pencere başka bir uygulama tarafından örtülmüşse engellemek (`filterTouchesWhenObscured`), hassas butonlarda ek onay istemek.

## Root / Jailbreak tespiti
**Root (Android) / Jailbreak (iOS):** Kullanıcının sistem üzerinde yönetici yetkisi alması. Normalde her uygulama kendi odasında kalır; root'lu cihazda her uygulama diğerlerinin odasına girebilir, bellek ve dosyalara erişilebilir (örneğin başka uygulamanın veritabanı dosyası okunabilir). Bu yüzden bankalar bu cihazlarda çalışmayı reddeder.

Hocanın 4 katmanlı tespit zinciri:
1. **Dosya sistemi kontrolü:** `su` ikili dosyaları ve root yöneticileri (Superuser.apk) aranır.
2. **Sistem izinleri ve build tag kontrolü:** `test-keys` gibi etiketler özel/değiştirilmiş sistem işaretidir.
3. **Komut satırı:** `su` komutu çalıştırılmaya çalışılır.
4. **Yazma testi:** `/system` gibi normalde salt-okunur dizine yazma denenir.

Katman 1 (dosya kontrolü):
```kotlin
val rootPaths = arrayOf(
    "/system/app/Superuser.apk",
    "/sbin/su",
    "/system/bin/su",
    "/system/xbin/su"
)

fun checkRootBinary(): Boolean {
    for (path in rootPaths) {
        if (File(path).exists()) {
            return true   // bulundu, cihaz root'lu olabilir
        }
    }
    return false
}
```
Katman 3 (komut):
```kotlin
fun checkSuCommand(): Boolean {
    return try {
        val process = Runtime.getRuntime().exec(arrayOf("which", "su"))
        process.waitFor() == 0   // 0 ise su komutu var
    } catch (e: Exception) {
        false   // hata varsa su yok kabul edilir
    }
}
```
Neden dört katman? Tek kontrolü aşmak kolaydır; zinciri aşmak için saldırganın dört kontrolü birden kandırması gerekir.

## SQLCipher ile veritabanı şifreleme
Standart SQLite dosyası düz metindir; root'lu cihazda dosyayı alıp bir DB aracında açmak yeterlidir. **SQLCipher** dosyanın tamamını **256-bit AES** ile şifreler. Anahtar olmadan dosya rastgele bayt yığınından ibarettir. Anahtarın kendisi de KeyStore/Keychain'de tutulmalıdır (kasanın anahtarını kapının altına koymamak gibi).

## APK -> AAB geçişi
- **APK:** Her cihaz için tek, büyük paket (tüm ekran yoğunlukları, tüm işlemci mimarileri içinde).
- **AAB (Android App Bundle):** Mağazaya yüklenen "ham" paket. Google Play her cihaza **sadece o cihazın ihtiyacı olan parçaları** üretip gönderir (Dynamic Delivery).

Neden geçildi? (1) Uygulama boyutu küçülür, indirme hızlanır. (2) Google imzalama/dağıtımı yönetir (Play App Signing), anahtar güvenliği artar. (3) İsteğe bağlı modüller sonradan indirilebilir. Güvenlik açısından: tek paket olduğu için sahte/üçüncü taraf APK dağıtımı azalır, imza anahtarı güvenli ortamda tutulur.

## Access Token ve Refresh Token
- **Access Token:** Kısa ömürlü (dakikalar) giriş bileti. Her istekte gönderilir. Çalınırsa zarar süresi kısadır.
- **Refresh Token:** Uzun ömürlü, sadece yeni access token almak için kullanılan yedek bilet. Güvenli saklanır ve nadiren gönderilir.

Benzetme: Access token otel kart anahtarı (gün sonunda geçersiz), refresh token resepsiyondaki kaydındır; yeni kart almak için kullanırsın.

## Overlay saldırısı, root riski ve SQLite (sınav tarzı kısa cevaplar)
Hocanın beklediği: 2 cümleden fazla, ama makale değil; yazılım bilmeyen birinin anlayacağı sade dille. Örnek: "Overlay saldırısı, kötü niyetli bir uygulamanın başka bir uygulamanın üstüne sahte bir ekran çizmesidir. Kullanıcı gerçek uygulamada olduğunu sanıp şifresini veya onayını sahte ekrana verir. Bu yüzden hassas ekranlarda dokunma filtreleme ve ek doğrulama kullanılır."

---
# 7. SQL ve Veritabanı

## Veritabanı nedir? SQL ve NoSQL
Veritabanı, verinin düzenli saklandığı dijital dolap sistemidir.
- **SQL (ilişkisel):** Veriler satır ve sütunlardan oluşan tablolarda tutulur, tablolar birbirine bağlanır (Excel sayfaları gibi ama kurallı). Örnekler: SQLite, MySQL, PostgreSQL. Yapı önceden belirlidir.
- **NoSQL:** Esnek yapı; belge (JSON), anahtar-değer, grafik gibi. Her kayıt farklı alanlara sahip olabilir. Örnek: MongoDB, Firebase. Hızlı büyüme ve esneklik gerektiğinde tercih edilir.

## ACID kuralları
Bir veritabanı işleminin (özellikle para transferi gibi) güvenilir olması için dört garanti:
- **A**tomicity (bölünmezlik): İşlem ya tamamen olur ya hiç olmaz. Hesaptan para düştü ama karşıya geçmedi diye bir durum olamaz.
- **C**onsistency (tutarlılık): İşlem sonrası veri kurallara uygun kalır (bakiye eksiye düşemez).
- **I**solation (yalıtım): Aynı anda çalışan işlemler birbirini bozmaz.
- **D**urability (kalıcılık): Onaylanan işlem, elektrik kesilse bile kaybolmaz.

## CRUD işlemleri
CRUD, verinin dört temel işlemidir: Create, Read, Update, Delete.

```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    ad TEXT NOT NULL,
    email TEXT UNIQUE NOT NULL
);

-- Create (ekle)
INSERT INTO users (ad, email) VALUES ('Ayşe', 'ayse@mail.com');
INSERT INTO users (ad, email) VALUES ('Mehmet', 'mehmet@mail.com');
INSERT INTO users (ad, email) VALUES ('Zeynep', 'zeynep@mail.com');

-- Read (oku)
SELECT * FROM users;

-- Update (güncelle)
UPDATE users SET email = 'ayse.yeni@mail.com' WHERE id = 1;

-- Delete (sil)
DELETE FROM users WHERE id = 3;
```
**Çok önemli:** `UPDATE` ve `DELETE` komutlarında `WHERE` yazmazsan **tüm satırlar** etkilenir. Yanlışlıkla tüm tabloyu silmenin klasik yoludur.

## JOIN: Tabloları birleştirme
İki tabloyu ortak bir sütun üzerinden eşleştirmektir. Müşteri listesi ile sipariş listesini yan yana koymak gibi.

```sql
CREATE TABLE orders (
    id INTEGER PRIMARY KEY,
    user_id INTEGER,
    siparis_no TEXT,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- INNER JOIN: sadece her iki tabloda da eşleşen kayıtlar
SELECT users.ad, users.email, orders.siparis_no
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```
- **INNER JOIN:** Sadece eşleşenler. Hiç siparişi olmayan kullanıcı sonuçta görünmez.
- **LEFT JOIN:** Soldaki tablonun hepsi, sağda eşleşme yoksa `NULL`. Siparişi olmayan kullanıcılar da görünür.

## GROUP BY ve HAVING
`GROUP BY` satırları gruplayıp özet hesaplar (COUNT, SUM, AVG, MIN, MAX).
```sql
-- Her kullanıcının sipariş sayısı
SELECT user_id, COUNT(*) AS siparis_sayisi
FROM orders
GROUP BY user_id;

-- Sadece 2'den fazla siparişi olanlar
SELECT user_id, COUNT(*) AS siparis_sayisi
FROM orders
GROUP BY user_id
HAVING COUNT(*) > 2;
```
`WHERE` gruplamadan **önce** satırları süzer, `HAVING` gruplamadan **sonra** grupları süzer.

## İndeks (B-Tree)
Kitabın sonundaki dizin gibidir. İndeks yoksa veritabanı aradığın kaydı bulmak için tüm tabloyu baştan sona tarar (O(n)). **B-Tree** denen dengeli ağaç yapısı sayesinde arama O(log n) olur. Dezavantaj: ekleme ve güncellemeyi biraz yavaşlatır, yer kaplar.
```sql
CREATE INDEX idx_users_email ON users(email);
```

## SQL Injection ve Prepared Statement
**Saldırı:** Formdaki alana kod yazıp sorguyu değiştirmek. Kötü yazılmış sorgu:
```sql
-- Uygulama bu metni birleştirerek sorgu kuruyor:
"SELECT * FROM users WHERE ad = '" + girilen + "'"

-- Saldırgan şunu yazarsa:   ' OR '1'='1
-- Sorgu şuna dönüşür:
SELECT * FROM users WHERE ad = '' OR '1'='1'   -- her zaman doğru, tüm kullanıcılar gelir
```
**Savunma: Prepared statement (hazır sorgu).** Sorgunun iskeleti ayrı, kullanıcı verisi ayrı gönderilir; girilen şey asla komut olarak yorumlanmaz, sadece veri sayılır.
```sql
SELECT * FROM users WHERE ad = ?   -- ? yerine veri güvenle bağlanır
```
Benzetme: Garsona siparişi iletirken kullanıcı "ve ayrıca kasadaki parayı da ver" yazsa bile, garson bunu sadece "yemeğin adı" olarak okur.

## Tablolar arası ilişkiler
- **1:1 (bire bir):** Bir kişinin bir pasaportu. İkinci tabloda `UNIQUE` yabancı anahtar.
- **1:N (bire çok):** Bir müşteri, birçok sipariş. "Çok" tarafında yabancı anahtar (`orders.user_id`).
- **N:M (çoktan çoğa):** Bir öğrenci birçok ders alır, bir dersi birçok öğrenci alır. Araya **pivot (ara) tablo** konur.

```sql
CREATE TABLE ogrenci_ders (
    ogrenci_id INTEGER,
    ders_id INTEGER,
    PRIMARY KEY (ogrenci_id, ders_id),
    FOREIGN KEY (ogrenci_id) REFERENCES ogrenci(id),
    FOREIGN KEY (ders_id) REFERENCES ders(id)
);
```

## Referans bütünlüğü (Referential Integrity)
Yabancı anahtar olan bir kayıt silinince veya güncellenince bağlı kayıtlara ne olacağını belirleyen 4 kural:

| Kural | Ne yapar | Örnek |
|---|---|---|
| **CASCADE** | Bağlı alt kayıtlar da otomatik silinir/güncellenir | Sepet silinince içindeki ürünler de silinir |
| **RESTRICT / NO ACTION** | Alt kayıt varsa ana kaydın silinmesi engellenir, hata verir | İçinde çalışan olan departman silinemez |
| **SET NULL** | Alt kaydın yabancı anahtarı NULL yapılır | Yönetici ayrılınca personelin `manager_id`'si boşalır |
| **SET DEFAULT** | Yabancı anahtar önceden belirlenen değere döner | Kategori silinince ürünler "Genel" kategoriye alınır |

```sql
FOREIGN KEY (kategori_id) REFERENCES kategori(id)
    ON DELETE SET DEFAULT
    ON UPDATE CASCADE
```

## Normalizasyon: 1NF, 2NF, 3NF, BCNF
Amaç: Aynı bilgiyi birçok yerde tekrar yazmayı bırakıp hataları azaltmak. Dağınık bir Excel'i düzenli tablolara bölmek gibi.

- **1NF:** Her hücrede tek değer olmalı (bir hücreye "Matematik, Fizik" yazılamaz) ve tekrar eden sütun grupları olmamalı.
- **2NF:** 1NF + bileşik anahtar varsa, her sütun anahtarın **tamamına** bağlı olmalı (yarısına değil).
- **3NF:** 2NF + sütunlar sadece anahtara bağlı olmalı, başka bir sütun üzerinden **dolaylı** bağlı olmamalı. Kural özeti: "Her sütun anahtara, anahtarın tamamına ve sadece anahtara bağlıdır."
- **BCNF (Boyce-Codd):** 3NF'nin daha katı hâli. Bir sütun başka bir sütunu belirliyorsa, o belirleyen sütun mutlaka aday anahtar olmalıdır. 3NF'nin yakalayamadığı nadir durumları kapatır.

### 17 Eylül ödevi: Öğrenci - Bölüm - Ders (3NF + DDL)
Dolaylı bağımlılığı önlemek için bölüm bilgisi ayrı tabloda tutulur:
```sql
CREATE TABLE bolum (
    bolum_id INTEGER PRIMARY KEY,
    bolum_adi TEXT NOT NULL
);

CREATE TABLE ogrenci (
    ogrenci_id INTEGER PRIMARY KEY,
    ad TEXT NOT NULL,
    soyad TEXT NOT NULL,
    bolum_id INTEGER NOT NULL,
    FOREIGN KEY (bolum_id) REFERENCES bolum(bolum_id)
);

CREATE TABLE ders (
    ders_id INTEGER PRIMARY KEY,
    ders_adi TEXT NOT NULL,
    bolum_id INTEGER NOT NULL,
    FOREIGN KEY (bolum_id) REFERENCES bolum(bolum_id)
);

CREATE TABLE ogrenci_ders (
    ogrenci_id INTEGER,
    ders_id INTEGER,
    PRIMARY KEY (ogrenci_id, ders_id),
    FOREIGN KEY (ogrenci_id) REFERENCES ogrenci(ogrenci_id),
    FOREIGN KEY (ders_id) REFERENCES ders(ders_id)
);
```
Öğrencinin bölüm adı artık öğrenci tablosunda tekrar edilmez; `bolum_id` üzerinden bölüm tablosundan okunur.

## Self-join: Şirket hiyerarşisi
Hocanın tahtadaki tablosu (`manager_id` aynı tablodaki başka bir satırı gösteriyor):

| id | name | manager_id |
|---|---|---|
| 1 | Selahaddin Çiftçi (Genel Müdür/CEO) | NULL |
| 2 | Ahmet Yılmaz (Takım Lideri) | 1 |
| 3 | Mehmet Yılan (Geliştirici) | 2 |
| 4 | Jale Kaya (Test Uzmanı) | 2 |

Ağaç: Selahaddin > Ahmet > (Mehmet, Jale).

**Self-join:** Tabloyu kendisiyle birleştirmek. Aynı tablo iki ayrı isimle (takma ad) kullanılır: `c` çalışan, `y` yönetici rolü.

**Mülakat sorusu:** "Her çalışanın yanına yöneticisinin adını yazdır; yöneticisi olmayan Genel Müdür sonuçtan kaybolmasın." Cevap: **LEFT JOIN**. INNER JOIN kullanılırsa `manager_id` NULL olan CEO eşleşme bulamaz ve listeden düşer.

```sql
SELECT c.name AS calisan,
       IFNULL(y.name, 'YÖNETİCİSİ YOK(CEO)') AS yonetici
FROM calisanlar c
LEFT JOIN calisanlar y ON c.manager_id = y.id;
```
`IFNULL(a, b)`: a boşsa (NULL) b'yi yaz, doluysa a'yı yaz. Sonuç:

| calisan | yonetici |
|---|---|
| Selahaddin Çiftçi | YÖNETİCİSİ YOK(CEO) |
| Ahmet Yılmaz | Selahaddin Çiftçi |
| Mehmet Yılan | Ahmet Yılmaz |
| Jale Kaya | Ahmet Yılmaz |

## VIEW (görünüm)
Kayıtlı bir sorgudur; sanal bir tablo gibi kullanılır. Karmaşık JOIN'i her seferinde yazmak yerine bir kez tanımlarsın, ayrıca kullanıcılara tablonun sadece belirli sütunlarını göstermek için de kullanılır.
```sql
CREATE VIEW calisan_yonetici AS
SELECT c.name AS calisan, IFNULL(y.name, 'YOK') AS yonetici
FROM calisanlar c LEFT JOIN calisanlar y ON c.manager_id = y.id;

SELECT * FROM calisan_yonetici;
```

---
# 8. HTML5

## Mobil WebView ve viewport
**WebView:** Mobil uygulamanın içine gömülmüş mini tarayıcıdır. **Viewport:** Sayfanın görüneceği pencere. Bu etiket olmazsa telefon sayfayı masaüstü gibi çizip küçültür:
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
`width=device-width`: sayfa genişliği = telefon ekran genişliği. `initial-scale=1`: açılışta yakınlaştırma yok.

## DOM ve render tree
Tarayıcı HTML'i okuyunca onu bir **ağaca** (DOM) çevirir: `html` kök, `head` ve `body` dalları, onların altında başlık, paragraf gibi yapraklar. CSS ile birleşince **render tree** oluşur, yani sadece ekranda görünecek şeylerin ağacı (`display: none` olanlar dahil edilmez). Sonra düzen (layout) ve çizim (paint) yapılır.

## Semantik HTML5
`div` yerine **anlamı olan** etiketler kullanmaktır. Arama motorları, ekran okuyucular ve takım arkadaşların sayfanın yapısını anlar.

Sayfa yerleşimi:
```
header   (logo)
nav      (menü)
main
  article   (h1 ana başlık + section paragraf/resim + section yorumlar)
  aside     (yan panel: reklam, ilgili bağlantılar)
footer   (telif hakkı, KVKK, iletişim, sosyal medya)
```

| Etiket | Ne için |
|---|---|
| `header` | Üst bölüm, logo, giriş |
| `nav` | Ana gezinme menüsü |
| `main` | Sayfanın ana içeriği (sayfada bir tane) |
| `article` | Tek başına anlamlı içerik (haber, blog yazısı) |
| `section` | Konu bazlı bölüm |
| `aside` | Yan bilgi, reklam |
| `footer` | Alt bilgi |

### Kodvance örnek sayfasında yakaladığın hata
```html
<!-- HATALI: attribute, etiketin dışında kalmış -->
<nav> aria-label="Ana Menü">

<!-- DOĞRU -->
<nav aria-label="Ana Menü">
```
`>` işareti etiketi kapattığı için `aria-label="Ana Menü"` kısmı sayfada **düz yazı** olarak görünür. Attribute'lar, etiketin açılış parantezi kapanmadan önce yazılır.

## Erişilebilirlik (a11y) ve mobil SEO
- `aria-label`: ekran okuyucuya "bu menünün adı Ana Menü" der.
- Resimlere `alt` metni: görme engelli kullanıcı ve resim yüklenmezse yedek.
- Tek `h1`, başlıkların sırayla (h1 > h2 > h3) kullanılması: hem okuyucu hem Google için.
- Mobil SEO: viewport, hızlı yükleme, dokunması kolay büyüklükte butonlar.

## 17 Eylül ödevi: mobil_tanitim.html
Kendi belirlediğin bir mobil uygulama (sen **Duolingo**'yu seçtin) için tamamen semantik etiketlerle statik bir tanıtım sayfası: en az **1 tablo** ve **1 liste** içermeli. İskelet:

```html
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Duolingo Tanıtım</title>
</head>
<body>
  <header>
    <h1>Duolingo</h1>
    <nav aria-label="Ana Menü">
      <ul>
        <li><a href="#ozellikler">Özellikler</a></li>
        <li><a href="#planlar">Planlar</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <section id="ozellikler">
        <h2>Özellikler</h2>
        <ul>
          <li>Oyunlaştırılmış dil dersleri</li>
          <li>Günlük seri takibi</li>
          <li>Kısa, günlük alıştırmalar</li>
        </ul>
      </section>
      <section id="planlar">
        <h2>Planlar</h2>
        <table>
          <caption>Plan karşılaştırması</caption>
          <thead><tr><th>Plan</th><th>Fiyat</th></tr></thead>
          <tbody>
            <tr><td>Ücretsiz</td><td>0 TL</td></tr>
            <tr><td>Super</td><td>Aylık abonelik</td></tr>
          </tbody>
        </table>
      </section>
    </article>
    <aside><h2>İlgili Bağlantılar</h2></aside>
  </main>

  <footer><p>&copy; 2026 Tanıtım sayfası</p></footer>
</body>
</html>
```

## Mobil formlar ve validasyon
- **Sanal klavye:** `inputmode="numeric"` sayı klavyesini, `inputmode="email"` @'li klavyeyi açar. `enterkeyhint="send"` Enter tuşunun üstüne "Gönder" yazar.
- **SMS OTP otomatik doldurma:** `autocomplete="one-time-code"` ile telefon gelen SMS'teki kodu klavyede önerir.
- **Yerel HTML5 doğrulama ve Regex:** `required`, `minlength`, `pattern`. Regex, metin kalıbı kuralıdır.
```html
<input type="text" name="tckn" inputmode="numeric"
       pattern="[1-9][0-9]{10}" maxlength="11" required
       title="11 haneli, 0 ile başlamayan TC kimlik no">
<input type="tel" pattern="05[0-9]{9}" placeholder="05XXXXXXXXX">
```
- **Form siber savunması ve honeypot:** Botlar bütün alanları doldurur, insan görmediği alanı doldurmaz. Gizli bir alan koyarsın, doluysa gönderimi bot sayıp reddedersin.
```html
<input type="text" name="website" style="display:none" tabindex="-1" autocomplete="off">
```
Bu savunma sunucu tarafında da kontrol edilmelidir; tarayıcı doğrulaması tek başına güvenli değildir.

## Client-side storage (tarayıcıda veri saklama)
| | Cookies | SessionStorage | LocalStorage | IndexedDB |
|---|---|---|---|---|
| Kapasite | ~4 KB | ~5 MB | ~5 MB | Yüzlerce MB+ |
| Ömür | Ayarlanabilir | Sekme kapanınca biter | Silinene kadar kalır | Silinene kadar kalır |
| Erişim | Her istekle sunucuya gider | Senkron | Senkron | Asenkron |
| Veri tipi | Metin | Metin | Metin | Nesne, dosya, blob |
| Sorgulama | Yok | Yok | Anahtarla | İndeks ve sorgu |

**Uyarı:** LocalStorage'a token, şifre gibi hassas veri **konmaz**; sayfaya sızan herhangi bir kötü script (XSS) bunu okuyabilir.
```javascript
localStorage.setItem('tema', 'koyu');
const tema = localStorage.getItem('tema');
localStorage.removeItem('tema');
```

## 21 Eylül ödevi: Ürün/hizmet tanıtım sayfası
Gereklilikler: video, stok için `<meter>`, `<details>`/`<summary>` ile en az 2 soru-cevap, "Detaylı Bilgi Al" butonuyla açılan `<dialog>`.

```html
<h1>Akıllı Saat X</h1>

<video controls playsinline width="100%" poster="kapak.jpg">
  <source src="tanitim.mp4" type="video/mp4">
</video>

<label for="stok">Stok durumu:</label>
<meter id="stok" min="0" max="100" low="20" high="60" optimum="90" value="35">35</meter>

<details>
  <summary>Teslimat kaç günde olur?</summary>
  <p>Siparişler 2-4 iş günü içinde teslim edilir.</p>
</details>
<details>
  <summary>İade mümkün mü?</summary>
  <p>14 gün içinde koşulsuz iade edilebilir.</p>
</details>

<button id="ac">Detaylı Bilgi Al</button>
<dialog id="modal">
  <h2>Detaylı Bilgi</h2>
  <p>Ürün hakkında ayrıntılar...</p>
  <button id="kapat">Kapat</button>
</dialog>

<script>
  const modal = document.getElementById('modal');
  document.getElementById('ac').addEventListener('click', () => modal.showModal());
  document.getElementById('kapat').addEventListener('click', () => modal.close());
</script>
```
- `playsinline`: iPhone'da videonun otomatik tam ekrana geçmeden sayfa içinde oynamasını sağlar.
- `<meter>`: bilinen bir aralıktaki ölçüm (stok, pil). `<progress>`: bir işin ilerlemesi (yükleme). İkisi karıştırılmaz.
- `showModal()`: arka planı karartıp kilitleyen gerçek modal açar; `close()` kapatır.

**Derste işlenen ek konular:**
- **Özel video player:** Kendi play/pause, ilerleme çubuğu, hız, sessize alma, PiP (köşede küçük pencere), tam ekran kontrolleri. Olaylar: `timeupdate` (süre ilerledi), `progress` (yükleme ilerledi), `ended` (bitti), `volumechange` (ses değişti), `waiting` (arabelleğe alınıyor).
- **iframe:** Başka bir sayfayı (YouTube videosu, harita) kendi sayfana pencere gibi gömmek.
- **canvas:** JavaScript ile 2D çizim yapılan boş tuval.
```javascript
const ctx = document.getElementById('tuval').getContext('2d');
ctx.fillStyle = 'tomato';
ctx.fillRect(10, 10, 100, 50);   // x, y, genişlik, yükseklik
```

---

# 9. CSS3

## 22 Eylül ödevi: E-ticaret ürün detay ve sepet arayüzü (Flexbox)
### Temel kavramlar
- **box-sizing: border-box:** Eklediğin padding ve border kutunun toplam genişliğini büyütmez, hesap kolaylaşır. Hepsine uygulanır: `*, *::before, *::after { box-sizing: border-box; }`
- **position: sticky:** Normalde akışta durur, kaydırınca ekranın üstüne yapışır (mobil menü çubuğu).
- **position: absolute:** En yakın `position: relative` ataya göre konumlanır (görsel üzerindeki rozetler).
- **position: fixed:** Ekrana sabitlenir, kaydırsan da yerinde kalır (alt bar).
- **Flexbox:** Elemanları tek eksende (satır veya sütun) hizalayan düzen. `justify-content` ana eksende, `align-items` çapraz eksende hizalar. `gap` aralık bırakır, `flex-wrap: wrap` sığmayanı alt satıra atar.

```css
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, sans-serif; padding-bottom: 80px; }

.ust-menu {
  position: sticky; top: 0;
  background: #fff; padding: 12px 16px;
  display: flex; justify-content: space-between; align-items: center;
  box-shadow: 0 2px 6px rgba(0,0,0,.1);
}

.urun-gorsel { position: relative; max-width: 480px; margin: auto; }
.urun-gorsel img { width: 100%; display: block; }
.rozet-indirim, .rozet-kargo {
  position: absolute; padding: 4px 10px;
  border-radius: 6px; color: #fff; font-size: 12px;
}
.rozet-indirim { top: 10px; left: 10px; background: #e53935; }
.rozet-kargo   { top: 10px; right: 10px; background: #2e7d32; }

.beden-listesi {
  display: flex; flex-wrap: wrap; gap: 8px;
  list-style: none; padding: 0;
}
.beden-listesi li { padding: 8px 14px; border: 1px solid #ccc; border-radius: 20px; }

.alt-bar {
  position: fixed; bottom: 0; left: 0; right: 0;
  display: flex; justify-content: space-between; align-items: center;
  background: #fff; padding: 12px 16px;
  box-shadow: 0 -2px 6px rgba(0,0,0,.1);
}
.alt-bar button { background: #ff6f00; color: #fff; border: 0; padding: 12px 24px; border-radius: 8px; }
```
`body`'ye alt boşluk (padding-bottom) vermezsen sabit alt bar sayfanın son içeriğini kapatır.

## BEM CSS mimarisi (masif koltuk ürün kartı)
**BEM = Block, Element, Modifier.** Sınıf isimlerinin düzenli bir adlandırma sistemidir; CSS büyüdükçe karışmasını önler.
- **Block:** Bağımsız bileşen: `product-item`
- **Element:** Bloğun parçası, `__` ile: `product-item__visual`
- **Modifier:** Varyasyon, `--` ile: `product-item--featured`

```html
<article class="product-item">
  <div class="product-item__visual">
    <img class="product-item__image" src="koltuk.jpg" alt="Masif koltuk">
  </div>
  <span class="product-item__badge">El yapımı</span>
  <h2 class="product-item__title">Masif Koltuk</h2>
  <p class="product-item__price">4.000 TL</p>
  <button class="action-btn">Sepete Ekle</button>
</article>
```
```css
.product-item { width: 280px; border: 1px solid #ddd; border-radius: 12px; padding: 16px; }
.product-item__visual { background: #eee; border-radius: 8px; overflow: hidden; aspect-ratio: 4 / 3; }
.product-item__image { width: 100%; height: 100%; object-fit: cover; display: block; }
.product-item__badge { font-size: 12px; color: #8d6e63; }
.product-item__price { font-weight: bold; }
.action-btn { width: 100%; padding: 10px; background: #5d4037; color: #fff; border: 0; border-radius: 8px; }
```
Hocanın isteği: gri kutuya (`product-item__visual`) bir resim konup düzgün görünmeli. `object-fit: cover` resmi kutuyu doldurup bozulmadan kırpar.

## 23 Eylül ödevi: Mobile-First Responsive CSS Grid
- **Mobile-first:** Önce telefon için yaz (1 sütun), sonra `min-width` medya sorgularıyla büyüt: 768px'de 2 sütun, 1024px'de 3 veya 4 sütun.
- **CSS Grid:** İki eksenli (satır ve sütun) düzen. Flexbox tek eksen, Grid iki eksen içindir.
- **`repeat(auto-fit, minmax(240px, 1fr))`:** Her kart en az 240px olsun, sığdığı kadar sütun aç, kalan boşluğu eşit paylaştır. Medya sorgusuna gerek bırakmadan otomatik duyarlı olur.
- **`grid-template-areas`:** Düzeni harita gibi adlandırarak çizersin.
- **`clamp(min, tercih, max)`:** Yazı boyutunu ekrana göre esnetir ama sınırlar: `font-size: clamp(1.5rem, 4vw, 3rem)`.
- **Hover ve animasyon:** `transform: translateY(-6px)` + `box-shadow` + `transition`; `@keyframes` ile `infinite` döngü.
- **Glassmorphism (bonus):** Yarı saydam arka plan + `backdrop-filter: blur()`.

```css
:root { --ana: #6c5ce7; --koyu: #1e1e2f; }
*, *::before, *::after { box-sizing: border-box; margin: 0; }

body { background: linear-gradient(135deg, #6c5ce7, #00cec9); min-height: 100vh; padding: 16px; }
h1 { color: #fff; font-size: clamp(1.6rem, 5vw, 3rem); text-align: center; }

.kartlar { display: grid; grid-template-columns: 1fr; gap: 16px; margin-top: 24px; }
@media (min-width: 768px)  { .kartlar { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 1024px) { .kartlar { grid-template-columns: repeat(3, 1fr); } }

.kart {
  background: rgba(255,255,255,.15);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255,255,255,.3);
  border-radius: 16px; padding: 20px; color: #fff;
  transition: transform .3s, box-shadow .3s;
}
.kart:hover { transform: translateY(-6px); box-shadow: 0 12px 24px rgba(0,0,0,.25); }

.canli { animation: nabiz 2s ease-in-out infinite; }
@keyframes nabiz {
  0%, 100% { transform: scale(1); }
  50%      { transform: scale(1.08); }
}
```
Derste yazdığın üç dosya: `grid.html` (auto-fit/minmax), `grid_dashboard.html` (grid-template-areas), `responsive_dashboard.html` (1/2/3 sütun + clamp + pulse animasyonu). Bunlardan tek dosyalık `responsive_grid_odev.html` hazırlandı. Hoca, hataları bulup commit mesajında belirtmeni istedi.

## Mobil Dashboard: inline > internal > external CSS
| Tür | Nerede | Özellik |
|---|---|---|
| **Inline** | Etikete `style="..."` | Tek elemana özel, bakımı zor, en yüksek öncelik |
| **Internal** | `<head>` içinde `<style>` | Tek sayfaya özel |
| **External** | Ayrı `.css` + `<link>` | Birçok sayfada paylaşılır, tarayıcı önbelleğe alır; profesyonel yöntem |

Dönüştürme adımları: (1) `style="..."` içeriklerini sınıfa çevirip `<style>` bloğuna taşı, (2) `<style>` içeriğini `style.css`'e kes yapıştır, (3) `<link rel="stylesheet" href="style.css">` ekle, (4) hataları düzelt.

---

# 10. JavaScript: Sipariş ve Gelir Kokpiti

Hocanın GitHub'da paylaştığı koddaki hatalar ve düzeltmeleri:

| Hatalı | Doğru | Neden |
|---|---|---|
| `prie` | `price` | Yazım hatası; özellik bulunamayınca `undefined` döner |
| `lenght` | `length` | Dizi uzunluğu özelliğinin adı |
| `toLocalString()` | `toLocaleString()` | Sayıyı yerel biçimde yazan fonksiyonun doğru adı |
| `lpiCount` | `kpiCount` | HTML'deki `id` ile JS'teki `getElementById` adı uyuşmuyordu, eleman bulunamıyordu |

Her düzeltme ayrı bir commit olarak pushlandı. Sırada form ile ürün ekleme ve silme var:

```javascript
let urunler = [
  { id: 1, ad: 'Laptop', price: 25000 },
  { id: 2, ad: 'Mouse',  price: 500 }
];

function listele() {
  const liste = document.getElementById('urunListesi');
  liste.innerHTML = '';
  urunler.forEach(u => {
    const li = document.createElement('li');
    li.textContent = `${u.ad} - ${u.price.toLocaleString('tr-TR')} TL `;
    const sil = document.createElement('button');
    sil.textContent = 'Sil';
    sil.addEventListener('click', () => urunSil(u.id));
    li.appendChild(sil);
    liste.appendChild(li);
  });
  document.getElementById('kpiCount').textContent = urunler.length;
}

document.getElementById('urunForm').addEventListener('submit', (e) => {
  e.preventDefault();   // sayfanın yeniden yüklenmesini engelle
  const ad = document.getElementById('ad').value.trim();
  const price = Number(document.getElementById('price').value);
  if (!ad || isNaN(price) || price <= 0) return;
  urunler.push({ id: Date.now(), ad, price });
  e.target.reset();
  listele();
});

function urunSil(id) {
  urunler = urunler.filter(u => u.id !== id);   // silinen dışındakileri tut
  listele();
}

listele();
```
`filter`, koşulu sağlayanlardan **yeni bir dizi** üretir; silme işlemi "o id hariç hepsini tut" mantığıyla yapılır.

---
# 11. Dart ve Flutter

**Dart:** Google'ın geliştirdiği programlama dilidir. **Flutter:** Dart ile tek kod tabanından hem Android hem iOS uygulaması yapmayı sağlayan arayüz kütüphanesidir.

## 28 Eylül: ilk.dart (veri tipleri)
| Tip | Ne tutar | Örnek |
|---|---|---|
| `int` | Tam sayı | `int yas = 20;` |
| `double` | Ondalıklı sayı | `double boy = 1.65;` |
| `String` | Metin | `String ad = 'Hayrunnisa';` |
| `bool` | Doğru/yanlış | `bool ogrenciMi = true;` |

```dart
void main() {
  String ad = 'Hayrunnisa';
  int yas = 20;
  double boy = 1.65;
  bool ogrenciMi = true;

  // String interpolation: metnin içine değişken gömme
  print('Ben $ad, $yas yaşındayım.');
  print('Gelecek yıl ${yas + 1} yaşında olacağım.');

  var sehir = 'Malatya';   // var: tipi değerden çıkarır (String), sonra değiştirilemez
  dynamic her = 5;         // dynamic: tip serbest, sonradan değişebilir
  her = 'artık metin';
}
```
- **String interpolation:** `$degisken` veya `${ifade}`; toplama (`+`) ile birleştirmeye göre daha okunaklıdır.
- **var:** İlk atamada tip belirlenir ve kilitlenir (tip çıkarımı). `dynamic` ise tipi sürekli değiştirebilir ama derleyici hataları yakalayamaz, bu yüzden dikkatle kullanılır.

## Klinik yönetim sistemi (enum, sınıflar)
```dart
enum SeansDurumu { planlandi, tamamlandi, iptal }

class Danisan {
  final int id;
  final String ad;
  Danisan(this.id, this.ad);
}

class SeansKaydi {
  final Danisan danisan;
  final DateTime tarih;
  SeansDurumu durum;
  SeansKaydi(this.danisan, this.tarih, {this.durum = SeansDurumu.planlandi});
}

class KlinikYoneticisi {
  final List<SeansKaydi> _kayitlar = [];

  void seansEkle(SeansKaydi k) => _kayitlar.add(k);

  List<SeansKaydi> durumaGore(SeansDurumu d) =>
      _kayitlar.where((k) => k.durum == d).toList();
}
```
- **enum:** Sabit seçenekler kümesi (bir sınav sorusunun şıkları gibi). Yanlış yazım riskini ortadan kaldırır.
- **Sınıf (class):** Bir nesnenin kalıbı. `Danisan` kalıbı, her danışan nesnesini üretir.
- **Alt çizgi (`_kayitlar`):** Dart'ta özel (private) anlamına gelir. Dışarıdan doğrudan erişilemez; sadece `seansEkle` gibi metodlarla değiştirilir (kapsülleme).

## 29-30 Eylül dersi: Dart temelleri
- **function:** `int topla(int a, int b) => a + b;`
- **List:** Sıralı koleksiyon, tekrar edebilir. `[1, 2, 2, 3]`
- **Map:** Anahtar-değer. `{'ad': 'Ayşe', 'yas': 20}`
- **Set:** Tekrarsız koleksiyon. `{1, 2, 3}`; aynı eleman iki kez eklenirse tek kalır (kulüp üye listesi gibi, kimse iki kez yazılmaz).
- **Records:** Birden fazla değeri tek pakette döndürme. `(String, int) kisi = ('Ayşe', 20);`
- **switch:** Çoklu seçim, Dart 3'te ifade olarak da yazılır.
- **try / on / catch:** Hata yakalama. `on` belirli hata türünü yakalar.
- **where / map:** Liste süzme ve dönüştürme.
- **if / for / spread:** Koleksiyon içinde koşul, döngü ve `...` ile başka listeyi açıp ekleme.

```dart
var sayilar = [1, 2, 3, 4, 5, 6];
var ciftler = sayilar.where((s) => s.isEven).toList();   // [2, 4, 6]
var kareler = sayilar.map((s) => s * s).toList();        // [1, 4, 9, 16, 25, 36]
var tumu = [0, ...sayilar, if (sayilar.length > 5) 99];  // spread + koleksiyon if
```

## 30 Eylül ödevi: IoT cihaz yönetimi
Gereksinimler: `CihazTipi` enum'ı, `IoTCihaz` sınıfı, en az 6 cihazlık `List`, `where` ile riskli cihazlar, `fold` ile toplam bellek, Record dönen seri no arama, Switch Expression ile izolasyon bölgesi, özel `CihazErisilemezException` ve try-catch.

```dart
enum CihazTipi { sensor, kamera, gateway, termostat }

class CihazErisilemezException implements Exception {
  final String mesaj;
  CihazErisilemezException(this.mesaj);
  @override
  String toString() => 'CihazErisilemezException: $mesaj';
}

class IoTCihaz {
  final String seriNo;
  final CihazTipi tip;
  final int bellekMb;
  final bool riskli;
  IoTCihaz(this.seriNo, this.tip, this.bellekMb, {this.riskli = false});
}

final cihazlar = <IoTCihaz>[
  IoTCihaz('S-001', CihazTipi.sensor, 64),
  IoTCihaz('K-002', CihazTipi.kamera, 512, riskli: true),
  IoTCihaz('G-003', CihazTipi.gateway, 1024),
  IoTCihaz('T-004', CihazTipi.termostat, 128),
  IoTCihaz('S-005', CihazTipi.sensor, 64, riskli: true),
  IoTCihaz('K-006', CihazTipi.kamera, 256),
];

// where: riskli cihazları süz
final riskliler = cihazlar.where((c) => c.riskli).toList();

// fold: tüm belleği topla (başlangıç değeri 0)
final toplamBellek = cihazlar.fold<int>(0, (toplam, c) => toplam + c.bellekMb);

// Record dönen arama: (bulundu mu, cihaz)
(bool, IoTCihaz?) seriNoAra(String seriNo) {
  for (final c in cihazlar) {
    if (c.seriNo == seriNo) return (true, c);
  }
  return (false, null);
}

// Switch expression: tipe göre izolasyon bölgesi
String bolgeBul(CihazTipi tip) => switch (tip) {
  CihazTipi.kamera    => 'Yüksek Güvenlik Bölgesi',
  CihazTipi.gateway   => 'Çekirdek Ağ',
  CihazTipi.sensor    => 'Saha Ağı',
  CihazTipi.termostat => 'Bina Ağı',
};

IoTCihaz erisimDene(String seriNo) {
  final (bulundu, cihaz) = seriNoAra(seriNo);
  if (!bulundu) throw CihazErisilemezException('$seriNo bulunamadı');
  return cihaz!;
}

void main() {
  print('Riskli cihaz sayısı: ${riskliler.length}');
  print('Toplam bellek: $toplamBellek MB');
  try {
    final c = erisimDene('X-999');
    print(bolgeBul(c.tip));
  } on CihazErisilemezException catch (e) {
    print('Hata yakalandı: $e');
  }
}
```
- **fold:** Listeyi tek bir değere indirger. Kasiyerin fişteki tüm kalemleri toplamı gibi: başlangıç 0, her kalemi sırayla ekler.
- **Record:** `(bool, IoTCihaz?)` iki değeri tek paket olarak döner; ayrıca sınıf yazmaya gerek kalmaz.
- **Switch expression:** Değer döndüren kısa switch. Enum'ın tüm değerleri kapsanmazsa derleyici uyarır, bu da güvenlik sağlar.
- **Özel exception:** Kendi hata türünü yazarak `on CihazErisilemezException` ile sadece o hatayı yakalarsın.

---

# 12. Ödevlerin Tarih Sıralı Özeti

| Tarih | Ödev/Konu | Teslim |
|---|---|---|
| 15 Eylül | GitHub Desktop: `.gitignore`, merge conflict, SOLID refactor (v1.1.0), KahveGo (v1.2.0) | GitHub + LMS |
| 16 Eylül | SQL CRUD/JOIN ve mobil güvenlik (5 alt soru) | Ertesi gün |
| 17 Eylül | 3NF + DDL ve semantik HTML5 `mobil_tanitim.html` (Duolingo) | GitHub, yoksa 0 |
| 21 Eylül | Ürün tanıtım sayfası: video, meter, details/summary, dialog | 22 Eylül 09:00 |
| 22 Eylül | CSS3 + Flexbox e-ticaret arayüzü; Mobil Dashboard inline > internal > external | 23 Eylül 13:00 |
| 23 Eylül | Mobile-First CSS Grid (glassmorphism bonus); derste yazılan 3 dosyadaki hataların düzeltilmesi; Veri Yapıları quiz hazırlığı | Aynı gün / ertesi gün |
| 24 Eylül | BEM CSS ürün kartı (masif koltuk) | Hoca resim istiyor |
| 27 Eylül | Sipariş ve Gelir Kokpit Dashboard: bug fix, ürün ekleme/silme | Ayrı commit'ler |
| 28 Eylül | Dart: `ilk.dart` (veri tipleri), klinik yönetim sistemi | Ders çalışması |
| 30 Eylül | Dart IoT cihaz yönetimi | 30 Eylül 10:00 |

## Son tekrar listesi (sözlü/rastgele soru için)
- Big-O adım sayma yöntemini bir döngü üzerinde anlatabilmek.
- Bağlı listede silme = atlama mantığı.
- LEFT JOIN neden CEO'yu kurtarır, INNER JOIN neden kaybettirir.
- ACID'in dört harfi, SQL injection ve prepared statement.
- SharedPreferences ve KeyStore farkı, hash ve encryption farkı.
- SSL pinning, FLAG_SECURE, root tespit zinciri (4 katman).
- APK ve AAB farkı, Access ve Refresh token.
- Git Flow ve Trunk-Based farkı, SemVer, SOLID harflerinin her biri.
- Flexbox (tek eksen) ve Grid (iki eksen) farkı, BEM adlandırması.
- Dart: `var` ve `dynamic` farkı, `where`, `map`, `fold`, Record, Switch Expression.