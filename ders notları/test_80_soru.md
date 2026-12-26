# 80 Soruluk Bilgi Testi

Kaynaklar: CSS, JavaScript, HTML5, Güvenli Yazılım Geliştirme ve Ders Notları.


## CSS

**1. CSS'te yorum satırı hangi biçimde yazılır?**

A) `<!-- yorum -->`  
B) `# yorum`  
C) `// yorum`  
D) `/* yorum */`  

**2. Kurumsal projelerde önerilen CSS bağlama yöntemi hangisidir?**

A) Satır içi (Inline) CSS  
B) Zincirli (Chain) CSS  
C) Harici (External) CSS  
D) Dahili (Internal) CSS  

**3. !important hariç, hangi seçicinin özgüllük puanı en yüksektir?**

A) div p span  
B) .kart.aktif  
C) a:hover  
D) `#anasayfa`  

**4. box-sizing: border-box ne sağlar?**

A) Padding ve border genişliğe dahildir  
B) Margin genişliğin içine dahil edilir  
C) Padding ve border genişliğe eklenir  
D) Kutunun kenarlığı tamamen silinir  

**5. margin: 5px 10px 15px 20px değerleri hangi sırayla uygulanır?**

A) Üst, Sağ, Alt, Sol  
B) Üst, Alt, Sağ, Sol  
C) Sağ, Sol, Üst, Alt  
D) Sol, Üst, Sağ, Alt  

**6. Taşan metnin sonuna üç nokta koyan özellik hangisidir?**

A) word-wrap: ellipsis  
B) text-decoration: ellipsis  
C) text-overflow: ellipsis  
D) white-space: ellipsis  

**7. Flexbox'ta çapraz eksen hizalaması hangi özellikle yapılır?**

A) place-order  
B) align-items  
C) flex-flow  
D) justify-items  

**8. CSS Grid'de fr birimi neyi ifade eder?**

A) Boş alanın pay oranını  
B) Sabit piksel uzunluğunu  
C) Yazı tipi boyutunu  
D) Ekran yüksekliğini  

**9. position: fixed olan eleman neye göre konumlanır?**

A) Sayfadaki ilk başlığa göre  
B) En yakın ebeveyne göre  
C) Tarayıcı penceresine göre  
D) Kendi normal yerine göre  

**10. z-index hangi elemanlarda çalışır?**

A) Yalnızca flex kapsayıcı içindekilerde  
B) position değeri static olmayanlarda  
C) Sadece inline stil verilenlerde  
D) Yalnızca display: block olanlarda  

**11. Animasyonda neden transform ve opacity tercih edilir?**

A) Layout'u her seferinde tetikler  
B) HTML dosyasını küçültmeyi sağlar  
C) Yalnızca eski tarayıcılarda çalışır  
D) Layout'u tetiklemez, GPU kullanır  

**12. Animasyonun sonsuz dönmesi için hangi özellik kullanılır?**

A) animation-iteration-count: infinite  
B) animation-delay: infinite  
C) animation-duration: infinite  
D) animation-fill-mode: infinite  

**13. Mobile-first yaklaşımda genellikle hangi medya sorgusu kullanılır?**

A) max-height  
B) max-width  
C) orientation  
D) min-width  

**14. dvh birimi neyi ifade eder?**

A) Elemanın kendi yüksekliğinin yarısı kadar  
B) Paragrafın satır aralığı yüksekliği  
C) Masaüstü ekranın sabit yüksekliği  
D) Adres çubuğuna göre değişen yükseklik  

**15. BEM'de element, bloğa hangi işaretle bağlanır?**

A) `Çift alt çizgi (__)`  
B) Artı işareti (+) ile  
C) Çift tire işareti (--)  
D) Tek nokta işareti (.)  

**16. :focus-visible sözde sınıfı ne yapar?**

A) Klavye gezinmesinde odak çerçevesi gösterir  
B) Fare tıklamasında mavi odak halkası çıkarır  
C) Yalnızca ziyaret edilmiş bağlantıları seçer  
D) Elemanı sayfadan tamamen gizleyip kaldırır  


## JavaScript

**17. Hangisi block scope'a sahip değildir?**

A) let  
B) var  
C) const  
D) class  

**18. typeof null ifadesinin sonucu nedir?**

A) null  
B) undefined  
C) object  
D) number  

**19. console.log(NaN === NaN) ne yazdırır?**

A) true  
B) false  
C) TypeError  
D) undefined  

**20. console.log("5" + 2) ne yazdırır?**

A) 3  
B) NaN  
C) 52  
D) 7  

**21. Tip dönüşümü yapmadan karşılaştıran operatör hangisidir?**

A) `===`  
B) `=`  
C) `!=`  
D) `==`  

**22. ?? operatörü hangi durumda sağdaki değeri alır?**

A) Sol taraf null veya undefined ise  
B) Sol taraf boş dizi ya da nesne ise  
C) Sol taraf false veya NaN ise  
D) Sol taraf 0 veya boş metin ise  

**23. Hangi dizi metodu orijinal diziyi değiştirir?**

A) `includes()`  
B) `splice()`  
C) `concat()`  
D) `slice()`  

**24. Düz metni güvenle yazmak için hangisi tercih edilir?**

A) innerHTML  
B) outerHTML  
C) insertAdjacentHTML  
D) textContent  

**25. Call Stack boşalınca Event Loop önce hangi kuyruğa bakar?**

A) Callback Queue  
B) Microtask Queue  
C) Render Queue  
D) Timer Queue  

**26. Promise.all() hangi durumda catch bloğuna düşer?**

A) Hepsi başarıyla tamamlanırsa  
B) Süre bir saniyeyi aşarsa  
C) Herhangi biri reddedilirse  
D) İlk istek başarıyla bitince  

**27. fetch ile HTTP 404 dönerse ne olur?**

A) Promise otomatik olarak reject edilir  
B) Program tamamen durur ve kapanır  
C) Sunucu isteği otomatik tekrar eder  
D) catch çalışmaz, response.ok false  

**28. Event delegation nedir?**

A) Olayı üst elemandan dinleme tekniği  
B) Her elemana ayrı olay ekleme tekniği  
C) Olayları tamamen devre dışı bırakma  
D) Olayları sunucuya gönderme tekniği  

**29. Closure (kapatma) nedir?**

A) Değişkenin otomatik olarak silinmesi  
B) Fonksiyonun hiç çağrılamaz hale gelmesi  
C) Dizinin tek elemana indirgenmesi  
D) İç fonksiyonun dış değişkenlere erişmesi  

**30. Debounce tekniği ne yapar?**

A) Sayfayı belirli aralıkla yeniler  
B) Her harfte isteği hemen tetikler  
C) Yazma bitince isteği tetikler  
D) Scroll olayını tamamen engeller  

**31. const [a, b, ...kalan] = dizi ifadesindeki ...kalan nedir?**

A) Nullish operatörü  
B) Rest operatörü  
C) Spread operatörü  
D) Ternary operatörü  

**32. await anahtar kelimesi ne yapar?**

A) Tarayıcının tamamını kilitleyip bekletir  
B) Fonksiyonu arka planda sonsuz çalıştırır  
C) Hata fırlatarak fonksiyonu durdurur  
D) Promise bitene kadar fonksiyonu bekletir  


## HTML5

**33. Sayfada en fazla bir kez kullanılması gereken etiket hangisidir?**

A) `<main>`  
B) `<article>`  
C) `<section>`  
D) `<aside>`  

**34. JavaScript gerektirmeden açılıp kapanan kutu hangi etiketle yapılır?**

A) `<aside>`  
B) `<details>`  
C) `<figure>`  
D) `<fieldset>`  

**35. Modal pencere oluşturmak için hangi etiket kullanılır?**

A) `<modal>`  
B) `<dialog>`  
C) `<popup>`  
D) `<window>`  

**36. <meter> etiketi neyi göstermek için kullanılır?**

A) Bilinen aralıkta ölçüm (stok gibi)  
B) Sayfanın yüklenme hızını gösterir  
C) Bir işin ilerleme durumunu gösterir  
D) Videonun oynatma süresini gösterir  

**37. width=device-width ne sağlar?**

A) Resimleri otomatik sıkıştırır  
B) Yazı tipini otomatik büyütür  
C) Genişliği cihaz ekranına eşitler  
D) Sayfayı masaüstü gibi çizip küçültür  

**38. Hangisi localStorage için doğrudur?**

A) Sekme kapanınca verileri siler  
B) Silinene kadar kalıcı saklar  
C) Her HTTP isteğiyle sunucuya gider  
D) Yalnızca 4 KB veri saklayabilir  

**39. Cookie yaklaşık kaç KB veri tutabilir?**

A) 4000 KB  
B) 400 KB  
C) 40 KB  
D) 4 KB  

**40. Form güvenliğinde honeypot alanı neye karşı kullanılır?**

A) Botlara karşı (görünmez alan)  
B) Ekran görüntüsü alınmasına karşı  
C) Tarayıcı önbelleğine karşı  
D) Şifre sızıntılarına karşı  

**41. autocomplete="one-time-code" ne işe yarar?**

A) SMS ile gelen kodu klavyede önerir  
B) Kredi kartı numarasını gizler  
C) Formu kullanıcı adına otomatik gönderir  
D) Kullanıcının şifresini kaydeder  

**42. inputmode="numeric" ne yapar?**

A) Yalnızca rakam girişini zorunlu kılar  
B) Alanı salt okunur hale getirir  
C) Girişi otomatik olarak sayıya çevirir  
D) Mobil klavyede sayısal tuşları açar  

**43. <video> etiketindeki playsinline ne sağlar?**

A) Video altyazısını otomatik açar  
B) Videoyu otomatik tam ekran yapar  
C) Videoyu sessize alıp sonsuz döngüye sokar  
D) iPhone'da videoyu sayfa içinde oynatır  

**44. Resimlerdeki alt özniteliği ne işe yarar?**

A) Ekran okuyucuya ve yedek metin sağlar  
B) Resmi sıkıştırıp sayfayı hızlandırır  
C) Resmin telif hakkını koruma altına alır  
D) Resmin boyutunu ekrana göre ayarlar  

**45. Yan panel ve reklam alanı için hangi etiket kullanılır?**

A) `<footer>`  
B) `<nav>`  
C) `<aside>`  
D) `<header>`  

**46. Hangisi HTML5 ile birlikte yerleşik olarak gelmiştir?**

A) `<frameset>`  
B) `<font>`  
C) `<center>`  
D) `<canvas>`  

**47. Web Workers ne işe yarar?**

A) Ağır JS işlerini arka planda yapar  
B) Öğeleri sürükleyip bırakmayı sağlar  
C) Kullanıcının konum bilgisini okur  
D) Sayfa stillerini dinamik değiştirir  

**48. Konum bilgisine erişmek için hangisi kullanılır?**

A) document.position  
B) window.geolocation.api  
C) navigator.geolocation  
D) navigator.location  


## Güvenli Yazılım

**49. En az yetki ilkesi neyi öngörür?**

A) Varsayılan olarak herkese erişim açılır  
B) Yetki kontrolü yalnızca girişte yapılır  
C) Yalnızca gereken en az yetki verilir  
D) Tüm kullanıcılara yönetici hakkı verilir  

**50. SQL Injection'a karşı en doğru önlem hangisidir?**

A) Girdiyi doğrudan sorguya eklemek  
B) Parametreli sorgu kullanmak  
C) Hata mesajlarını ayrıntılı göstermek  
D) Sorguyu metin birleştirerek yazmak  

**51. XSS'e karşı hangi kod daha güvenlidir?**

A) document.write(yorum);  
B) `div.outerHTML = yorum;`  
C) `div.innerHTML = yorum;`  
D) `div.innerText = yorum;`  

**52. JWT secret anahtarı nasıl saklanmalıdır?**

A) Kaynak kod içinde sabit olarak  
B) Ortam değişkeninde (env)  
C) Sayfa başlığında (title) gizli  
D) LocalStorage içinde açık metin  

**53. Kullanıcı şifreleri nasıl saklanmalıdır?**

A) Düz metin olarak saklayarak  
B) Gizli klasöre kopyalayarak  
C) bcrypt ile hashleyerek  
D) Base64 ile kodlayarak  

**54. CSRF saldırısına karşı temel koruma hangisidir?**

A) Şifreleri loglamak  
B) CSRF token doğrulaması  
C) Port taraması yaparak izlemek  
D) innerHTML kullanmak  

**55. Rate limit eksikliği hangi saldırıyı kolaylaştırır?**

A) Derleyici hatası üretme  
B) Fiziksel kablo kesme  
C) Ekran kilidi atlatma  
D) Brute-force saldırılarını  

**56. Statik analiz neyi ifade eder?**

A) Çalışan uygulamada trafik dinlemeyi  
B) Ağdaki cihazları taramayı  
C) Kodu çalıştırmadan analiz etmeyi  
D) Rastgele veriyle yazılımı zorlamayı  

**57. Wireshark hangi tür araçtır?**

A) Ağ tarayıcı  
B) Fuzz test aracı  
C) Kod karartıcı  
D) Ağ dinleyici  

**58. Rastgele (fuzz) test nedir?**

A) Yalnızca doğru veriyle test etmek  
B) Kodu çalıştırmadan satır satır okumak  
C) Beklenmedik veri girerek hata aramak  
D) Şifreleri otomatik olarak değiştirmek  

**59. Savunma derinliği ne demektir?**

A) Tek güçlü duvar kurulması  
B) Savunmanın katmanlı kurulması  
C) Tasarımın gizli tutulması  
D) Yetkilerin sürekli artırılması  

**60. Güvenlik risk analizinde risk formülü hangisidir?**

A) `Risk = Etki - Zayıflık`  
B) `Risk = Olasılık + Etki`  
C) `Risk = Olasılık * Etki`  
D) `Risk = Varlık / Tehdit`  

**61. OWASP SAMM modeli kaç seviyeden oluşur?**

A) 0'dan 3'e kadar 4 seviye  
B) 1'den 10'a kadar 10 seviye  
C) 0'dan 7'ye kadar 8 seviye  
D) 1'den 5'e kadar 5 seviye  

**62. Security through obscurity yaklaşımı için ne söylenir?**

A) En güçlü yöntemdir  
B) Geçerliliğini yitirmiştir  
C) Şifrelemenin diğer adıdır  
D) Sızma testinin ilk adımıdır  

**63. Kod içine gömülü (hardcoded) API key neden risklidir?**

A) Kod daha yavaş çalışmaya başlar  
B) Veritabanı boyutu gereksiz yere büyür  
C) Kod ele geçirilirse anahtar sızar  
D) Derleme süresi anormal uzar  

**64. Konteyner kullanımı güvenliğe nasıl katkı sağlar?**

A) Kodun okunmasını kolaylaştırır  
B) Uygulamayı yalıtıp yetkiyi sınırlar  
C) Şifreleme ihtiyacını tamamen kaldırır  
D) Uygulamayı tüm kaynaklara açar  


## Ders Notları

**65. Sözlükte ortadan açıp yarıyı eleyen arama hangi karmaşıklıktadır?**

A) O(n)  
B) O(log n)  
C) O(1)  
D) O(n log n)  

**66. Bağlı listede düğüm silmenin temel mantığı nedir?**

A) Öncekini sonrakine bağlayıp atlamak  
B) Listeyi baştan sona tersine çevirmek  
C) Düğümün verisini sıfıra eşitlemek  
D) Tüm listeyi baştan yeniden oluşturmak  

**67. TCP protokolü hangi OSI katmanındadır?**

A) Oturum (5)  
B) Taşıma (4)  
C) Ağ (3)  
D) Uygulama (7)  

**68. DHCP'nin DORA sürecinde ilk adım hangisidir?**

A) Acknowledge  
B) Request  
C) Offer  
D) Discover  

**69. DNS'in standart portu hangisidir?**

A) 80  
B) 53  
C) 21  
D) 443  

**70. Strict-Transport-Security (HSTS) başlığı ne yapar?**

A) Dosyayı parça parça indirmeyi sağlar  
B) Önbellek süresini belirler  
C) Dosyanın parmak izini taşır  
D) Daima https ile bağlanmayı zorlar  

**71. SOLID'deki S harfi neyi ifade eder?**

A) Güvenli erişim ilkesi  
B) Tek sorumluluk ilkesi  
C) Basit sözdizimi ilkesi  
D) Statik tip ilkesi  

**72. Git'te merge conflict ne zaman oluşur?**

A) Commit mesajı boş bırakılırsa  
B) Dosya adı büyük harfle yazılırsa  
C) İki dal aynı satırı değiştirirse  
D) Repo özel olarak ayarlanırsa  

**73. SemVer'de PATCH neyi gösterir?**

A) Uyumsuz değişikliği  
B) Dal adını  
C) Yeni özelliği  
D) Hata düzeltmesini  

**74. Mobilde hassas veri için doğru saklama yeri hangisidir?**

A) Düz metin dosyası  
B) SharedPreferences  
C) Android KeyStore  
D) Uygulama logları  

**75. SHA-256 hash hangi özelliğe sahiptir?**

A) İki yönlüdür, anahtarla çözülür  
B) Veriyi sıkıştırıp küçültür  
C) Tek yönlüdür, geri çevrilemez  
D) Veriyi anahtarla gizli tutar  

**76. Yöneticisi olmayan CEO'nun listede kalması için hangi JOIN gerekir?**

A) LEFT JOIN  
B) INNER JOIN  
C) CROSS JOIN  
D) NATURAL JOIN  

**77. ACID'deki Atomicity (bölünmezlik) neyi garanti eder?**

A) Aynı anda işlemler birbirini bozmaz  
B) Veri her zaman kurallara uyar  
C) Onaylanan işlem asla kaybolmaz  
D) İşlem ya tamamen olur ya hiç olmaz  

**78. Dart'ta dynamic ile tanımlanan değişken nasıldır?**

A) Yalnızca sayı tutabilir  
B) Hiçbir değer atanamaz  
C) Tipi sonradan değişebilir  
D) Tipi ilk atamada kilitlenir  

**79. Dart'ta fold() metodu ne yapar?**

A) Listeyi tek değere indirger  
B) Listeyi ters çevirir  
C) Listeden belirli eleman siler  
D) Listeyi alfabetik sıralar  

**80. SQL'de WHERE yazmadan çalıştırılan DELETE ne yapar?**

A) Tüm satırları siler  
B) Hiçbir satırı silmez  
C) Hata verip tabloyu kilitler  
D) Sadece ilk satırı siler  


## Cevap Anahtarı

1-D 2-C 3-D 4-A 5-A 6-C 7-B 8-A 9-C 10-B  
11-D 12-A 13-D 14-D 15-A 16-A 17-B 18-C 19-B 20-C  
21-A 22-A 23-B 24-D 25-B 26-C 27-D 28-A 29-D 30-C  
31-B 32-D 33-A 34-B 35-B 36-A 37-C 38-B 39-D 40-A  
41-A 42-D 43-D 44-A 45-C 46-D 47-A 48-C 49-C 50-B  
51-D 52-B 53-C 54-B 55-D 56-C 57-D 58-C 59-B 60-C  
61-A 62-B 63-C 64-B 65-B 66-A 67-B 68-D 69-B 70-D  
71-B 72-C 73-D 74-C 75-C 76-A 77-D 78-C 79-A 80-A