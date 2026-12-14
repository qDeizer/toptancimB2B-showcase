# Toptancım · Toptancı ve perakendeci için yapay zekâ destekli B2B platform

**Toptancı ile perakendeci arasındaki sipariş, müşteriye özel fiyat, cari ve tahsilat akışını uçtan uca yöneten; yapay zekâ iş analizi, makine öğrenmesi önerileri ve ürün görseli stüdyosunu tek üründe birleştiren B2B platform.**

*An AI-powered B2B ordering, pricing and collections platform for wholesalers and retailers.*

> Bu depo ürünün **ön gösterimidir**. Kaynak kodu kapalıdır.

## Ne yapar?

### Yapay zekâ
- **İş analizi asistanı.** Toptancı, işletme verisini doğal dille sorgular (ör. "bu ay en çok hangi ürün sattı?").
- **Öneri ve tahmin modelleri.** Makine öğrenmesi modelleri benzer müşterilere ürün önerir ve satış trendini tahmin eder.
- **Ürün görseli stüdyosu.** Bir referans görselden katalog için ürün görseli üretir.

### Toptancı paneli
- Beklenen ciro, kâr, açık alacak ve ürün hareketleri grafiklerle izlenir.
- Canlı konumlu saha rota planı, raf / stok ve araç yükleme yönetimi.
- Ürün ve varyant yönetimi, müşteri etiketlerine göre fiyatlandırma.

### Sipariş ve finans akışı
- Müşteri tarafında vitrin, çoklu sepet ve sipariş onayı.
- Toptancı tarafında sipariş onayı, düzenleme ve teslim; teslimle birlikte ticari işlemin cariye işlenmesi.
- Finansal işlemlerin kanıt fotoğrafıyla kaydı ve iki tarafın karşılıklı onayı; değişiklikler iki tarafta da anlık görünür.

### Roller
- **Müşteri (perakendeci):** ürünleri gezer, varyant seçer, birden fazla sepet oluşturur, siparişi onaylar, finansal işlem oluşturur ya da iptal talebi açar.
- **Toptancı:** ürünleri, siparişleri, teslimatları ve tahsilatı yönetir; müşterileri etiketleyerek fiyat politikasını belirler.

---

## Güncel sürümden ekranlar

**Ürün kataloğu, medya galerisi ve yapay zekâ ürün görseli stüdyosu.** Toptancı depodaki ham ürün fotoğraflarından referans seçer, istemi yazar; stüdyo katalog için temiz bir ürün görseli üretir.

![Ürünlerim, Medyam ve AI Visual Generator](./media/01-urunler-ve-ai-gorsel.jpg)

**Sipariş, finans ve Analiz+.** Gelen siparişler duruma göre (yeni, hazırlanan, kargoda, teslim edilen) izlenir; finansal durum alacak, borç ve cariyi tek ekranda toplar; Analiz+ satış ve tahsilatı muhasebe bakışıyla özetler, yapay zekâ asistanı işletme verisine doğal dille cevap verir.

![Gelen siparişler, finansal durum ve Analiz+](./media/02-siparis-finans-analiz.jpg)

<table>
<tr>
<td width="62%"><img src="./media/03-mimari.jpg" alt="Sistem mimarisi"><br><sub>Üst görünüm sistem mimarisi</sub></td>
<td width="38%"><img src="./media/04-saha-is-akisi.jpg" alt="Günlük saha iş akışı"><br><sub>Günlük saha operasyonunun uçtan uca akışı</sub></td>
</tr>
</table>

---

## İlk sürümün ekran akışı

Aşağıdaki ekranlar ürünün ilk sürümünden; sipariş ve finans akışını baştan sona gösterir.


---

### 1) Sistem harita destekliyor (altyapı kanıtı)
Uygulama, harita tabanlı bir ekranı desteklediğini gösterir. Bu; ileride **adres/konum seçimi**, **rota**, **teslimat bölgesi** gibi modüllere zemin hazırlar.

![Harita desteği](./screenshots/_1_map.png)

---

### 2) Giriş: sistemin kapısı
Kullanıcı, sistemin “iki rolü” (toptancı/müşteri) için de ortak olan giriş ekranından ilerler. Demo senaryosunda bu ekran, sisteme erişimin ilk adımıdır: doğru kullanıcıyla doğru panele giden kapı.

![Giriş ekranı](./screenshots/_2_login.png)

---

### 3) Profil: kim olduğun ve neye yetkin olduğun
Girişten sonra kullanıcı kendini görür:
- Profil özetini inceleyebilir,
- Gerekirse profil bilgilerini düzenleyebilir.
Bu ekran demo için kritik: “Kullanıcının hesabı var, tanımlı ve yönetilebilir” kanıtı.

![Profil özeti / düzenleme](./screenshots/_3_profile.png)

---

### 4) Menü: uygulamanın kontrol paneli
Menü ekranı, sistemde hangi modüllerin olduğunu netleştirir: bağlantılar, ürünler, sipariş/sepet, finans, etiketler, bildirimler…  

![Menü](./screenshots/_4_menu.png)

---

## Bağlantılar (Toptancının müşterileriyle ilişkisi)

### 5–6) Yeni bağlantı ekleme: ağı kurma
Toptancı açısından sistemin ilk işi “müşteri ağı”nı kurmaktır.
Bu ekranlar:
- yeni bir bağlantı eklemeyi,
- bunun hem **uygulama içi** hem de **harici** bağlantı olabileceğini
gösterir.

![Bağlantı ekleme](./screenshots/_5_add_connection.png)
![Harici bağlantı / kullanıcı](./screenshots/_6_external_user.png)

---

### 7) Bağlantılarım: kimler benim müşterim, kimler dışarıda?
Bağlantılar listesinde kullanıcı, müşteri/bağlantı ağını bir bakışta görür.
Özellikle **harici bağlantıların ayırt edilmesi**, saha gerçekliği için değerlidir: her müşteri uygulamayı kullanmak zorunda olmayabilir.

![Bağlantılarım](./screenshots/_7_connections.png)

---

## Ürün Yönetimi (Toptancı Paneli)

### 8–9) Ürün ekleme: varyantlarıyla birlikte

![Ürün ekleme](./screenshots/_8_add_product.png)
![Varyantlar](./screenshots/_9_product_variants.png)

---

### 10) Ürün düzenleme: kontrol her zaman sende
Toptancı, eklediği ürünü sonradan düzenleyebilir.  
B2B dünyasında bu zorunluluktur: fiyat, stok, açıklama, görsel veya varyant bilgileri sık değişir.

![Ürün düzenleme](./screenshots/_10_edit_product.png)

---

### 11) Ürünlerim: aktif/pasif ve yönetim görünümü
Bu ekran “katalog yönetimi”nin kalbidir:
- ürünler listelenir,
- ürünlerin **aktif/pasif** gibi durumları yönetilebilir,
- toptancı ürünlerini tek yerden kontrol eder.

![Ürünlerim](./screenshots/_11_my_products.png)

---

## Müşteri Alışverişi (Müşteri Paneli)

### 12) Alışveriş sekmesi: müşteri vitrini
Müşteri tarafı, ürünleri kategorik/akış halinde görür.
Bu ekran, müşterinin “siparişe giden yolculuğunu” başlatır.

![Müşteri alışveriş](./screenshots/_12_customer_shop.png)

---

### 13–14) Ürün satın alma: ürün detayı → varyant → sepete ekle
Müşteri, ürünü inceler; gerekiyorsa varyant seçer ve sepete ekler.
Bu iki ekran birlikte, demo hikâyenin “müşteri kararı” anını temsil eder.

![Ürün detayı](./screenshots/_13_product_detail.png)
![Sepete ekleme](./screenshots/_14_add_to_cart.png)

---

### 15) Çoklu sepet: aynı anda birden fazla sipariş taslağı
B2B’de müşteri çoğu zaman:
- farklı şubeler için,
- farklı teslim tarihleri için,
- farklı ürün grupları için
ayrı sepetler oluşturmak ister.

Bu ekran, **çoklu sepet** oluşturulabildiğini ve mevcut sepetin **onaya gönderilme** mantığını gösterir.

![Çoklu sepet / onay](./screenshots/_15_multi_carts.png)

---

## Sipariş Onay Akışı (Müşteri → Toptancı)

> Bu bölümde kritik kural: **önce müşteri onaylar**, sonra **toptancı inceler/onaylar**.

### 16) Müşteri: onay bekleyen sepetler
Müşteri, oluşturduğu sepetleri görür ve “bu sepet siparişe dönüştü mü?” durumunu takip eder.
Bu ekran; müşterinin kendi tarafında bekleyen/onay sürecini görmesini sağlar.

![Müşteri onay bekleyen sepetler](./screenshots/_16_customer_pending.png)

---

### 17) Toptancı: müşteriden onaylanmış sepet geldi!
Artık top toptancıdadır:
Müşteri sepeti onayladıysa, toptancı panelinde bu sepet **işlenebilir bir sipariş** olarak görünür.

![Toptancı onaylanmış sepet ekranı](./screenshots/_17_wholesaler_approve.png)

---

### 18) Toptancı: siparişi onaylama
Toptancı siparişi inceler ve onaylar.
Buradaki amaç; siparişin toptancı tarafında “resmiyet kazanması”dır.
Onay, bir sonraki adım olan düzenleme/teslim süreçlerini açar.

![Sipariş onay](./screenshots/_18_approve_order.png)

---

### 19) Toptancı: sepet/sipariş düzenleme
Gerçek hayatta siparişler çoğu zaman birebir aynı kalmaz:
- müşterinin fiziksel gözle beğenmediği ürün çıkar,
- başka ürün alabilir,
- adet güncellenir.

Bu ekran, toptancının siparişi teslimata hazırlamadan önce düzenleyebildiğini gösterir.

![Sipariş düzenleme](./screenshots/_19_edit_cart.png)

---

### 20) Toptancı: sepeti teslim etme + “Ticari İşlemi Uygula”
> Sipariş teslim edilir, “**Ticari İşlemi Uygula**” ile teslimata bağlı **finansal kaydın** otomatik/bağlantılı şekilde işlenmesi temeli oluşturulur.

Bu strateji sayesinde sipariş ve finans kayıtları kopmaz:
> “Teslim olduysa, muhasebe/finans hareketi de iz bırakmalıdır.”

![Teslim + ticari işlem](./screenshots/_20_deliver_order.png)

---

### 21) Müşteri: onaylanmış/sonuçlanmış sepeti görme
Müşteri tarafında artık siparişin sonucu görünür:
- sipariş onaylandı mı,
- teslim edildi mi,
- süreç hangi aşamada?


![Müşteri onaylanmış sepet](./screenshots/_21_customer_delivered.png)

---

## Finansal İşlemler (Gerçek zamanlı & karşılıklı onay)

### 22) Anlık finans güncellemesi: iki taraf aynı anda görüyor
- Sol taraf müşteri,
- sağ taraf toptancı.
Finansal işlemlerin **gerçek zamanlı** olarak iki tarafta da eş zamanlı güncellenebildiğini gösterir.

![Anlık finans kanıtı](./screenshots/_22_realtime_finance.png)

---

### 23) Yeni finansal işlem: kayıt oluşturma
Müşteri (veya süreçteki rol), yeni bir finansal işlem başlatır.
Bu; “ödeyeceğim / ödedim / tahsilat / düzeltme” gibi hareketlerin kayıt altına alınmasının başlangıcıdır.

![Yeni finansal işlem](./screenshots/_23_add_financial.png)

---

### 24) Kanıt fotoğrafı: finansal işlemin delillendirilmesi
B2B’de “dekont/fiş/görsel kanıt” sıkça istenir.
Bu ekran, finansal işlem kaydına **kanıt fotoğrafı eklenebildiğini** gösterir.

![Kanıt fotoğrafı](./screenshots/_24_financial_proof.png)

---

### 25) Finansal işlemin gerçekleştiğine dair kanıt
İşlem oluşturulduktan sonra sistemde kayıtlı hale gelir.

![Finansal işlem sonucu](./screenshots/_25_financial_result.png)

---

### 26) Toptancı: finansal işlemi onayla / reddet
En kritik güven mekanizması:
Finansal işlem tek taraflı “bitti” sayılmaz.
Toptancı tarafından **onay** veya **ret** ile mutabakata bağlanır.

![Finansal onay/reddet](./screenshots/_26_financial_approve.png)

---

### 27) Müşteri: finansal işlem iptal talebi oluşturma
Müşteri, bir işlem için iptal talebi açabilir.
Bu; hatalı girişler veya sonradan değişen anlaşmalar için “düzenli bir geri alma” mekanizmasıdır.

![İptal talebi](./screenshots/_27_cancel_request.png)

---

## Bildirimler & Etiket Bazlı Fiyatlandırma

### 28) Bildirimler: sistemin nabzı
Sipariş onayı, finansal onay, iptal talepleri…  
Bildirim ekranı, toptancının “kaçırmaması gereken” olayları tek yerde toplar.

![Bildirimler](./screenshots/_28_notifications.png)

---

### 29) Etiket oluşturma: müşteri segmentasyonu
Toptancı, müşteri grupları için etiketler oluşturur:
- “VIP”
- “Yeni müşteri”
- “Bayi”
gibi.

Bu, fiyat politikasının ve kampanyaların temelidir.

![Etiket oluşturma](./screenshots/_29_add_tag.png)

---

### 30) Müşteri ayarları: etikete ekleme ve özellikleri görme
Toptancı, müşteri detayını görür ve etikete ekleyebilir.
Bu ekran; müşteri yönetiminin “hızlı aksiyon” tarafını güçlendirir.

![Müşteri ayarları / etiket](./screenshots/_30_customer_settings.png)

---

### 31) Müşteri: etiket sonucunda değişen fiyatlar
Etiketin ürünlere yansıdığı an burasıdır:
Müşteri, etiket politikasına göre ürünleri **farklı fiyat** ile görebilir.
Müşteri ürünleri başka kişiden görmediği sürece kendisinde bir etiket olmadığını bilemez.

![Etikete göre fiyat](./screenshots/_31_tag_pricing.png)

---

### 32) Toptancı: müşteri profili ve hızlı ayarlar
Müşteri profili üzerinden hızlı ayarlar ve pratik aksiyonlar.
Toptancı, müşteri ilişkisini tek ekrandan yönetebilir.

![Müşteri profili hızlı ayar](./screenshots/_32_customer_overview.png)

---

## Yol haritası

### Sipariş & Lojistik
- Kargo/teslimat takip entegrasyonu (durum akışı + takip no)
- İrsaliye / fatura PDF çıktısı
- Kısmi teslimat / kısmi onay akışı

### Finans & Mutabakat
- Ödeme entegrasyonları (sanal POS / havale otomasyonu)
- Otomatik mutabakat raporları (ay sonu, cari hesap ekstresi)
- Finansal işlem türleri için gelişmiş kurallar (vade, iskonto, gecikme)

### Barkod/QR ile
- ürün bilgisi alma
- sepete ürün ekleme ve çıkartma

### Güvenlik, Kalite ve Operasyon
- Rol bazlı yetki matrisi (RBAC) detaylandırma
- Unit/Widget/Integration test kapsamı
- Docker-compose ile tek komut kurulum
- CI/CD pipeline (lint/test/build/release)
- Loglama/izleme (Sentry, Prometheus/Grafana vb.)
- Offline mod (kritik ekranlar için)

---

Geliştiren: **Taha Arvas** · [LinkedIn](https://www.linkedin.com/in/taha-arvas/) · [GitHub](https://github.com/qDeizer)
