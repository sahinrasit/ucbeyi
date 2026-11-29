---
title: Gizlilik Politikası
permalink: /gizlilik/
---

# Gizlilik Politikası — Uç Beyi: Osmanlı Strateji

[English version](../privacy/) · [Kullanım Şartları](../sartlar/) · [Destek](../destek/)

**Yürürlük tarihi:** 24 Kasım 2026 (0.0.1 test sürümü)<br>
**0.1.0 sürümü için güncellendi:** 29 Kasım 2026 ("0.1.0 sürümüyle" diye işaretli bölümler bu sürümle yürürlüğe girer)<br>
**Yayıncı (veri sorumlusu):** App Store sürümü için Sema Şahin; Google Play sürümü için Raşit Şahin, Türkiye<br>
**İletişim:** <semasahin3527@gmail.com>

Bu politika, Uç Beyi: Osmanlı Strateji mobil oyununun (oyun içindeki adıyla Devlet-i Aliyye; "Oyun") hangi bilgileri nerede tuttuğunu ve
kimlerle paylaştığını anlatır. Kısaca: Oyun **reklam içermez** ve seni **izlemez** (reklam kimliği
kullanmaz). 0.1.0'dan önceki test sürümlerinde (0.0.1) Oyun **hesap açtırmazdı**, **kendi sunucusu yoktu** ve oyunun kaydı yalnızca senin cihazında dururdu. Cihazından çıkan bilgiler: uygulama içi satın almaların yürümesi için ödeme
altyapısına (RevenueCat, Apple, Google) giden satın alma bilgisi; oyunu iyileştirmek için **adsız oyun verisi** (Google Firebase Analytics;
oyunun içinden kapatılabilir); ve bildirim izni verdiysen duyuruların ulaşması için bir **bildirim kimliği** (Google Firebase Cloud Messaging).

**0.1.0 sürümüyle** çevrimiçi özellikler (liderlik tabloları, dostlar, yardımlaşma, bulut kaydı) gelir: Oyun ağa bağlıyken senden ad,
e-posta ya da şifre istemeden **adsız bir oyuncu hesabı** açar, beylik adını ve sıralama puanlarını öbür oyunculara gösterir ve bu
özelliklerin bilgilerini Google Firebase'te tutar; hesabını Apple, Game Center, Google ya da Google Play Games ile bağlarsan kaydının
bir kopyası da buluta gider. Hesabını ve buluttaki bilgilerini oyunun içinden silebilirsin. Ayrıntı § 4A'da.

## 1. Cihazında tutulan bilgiler

- **Oyun kaydı.** Beyliğin, saltanatların, ilerlemen, ayarların, verdiğin adlar (ör. beylik adı) ve satın almalarının oyundaki karşılığı
  (açılan paketler, kılıklar, satın alınmış akçenin hesabı) cihazının yerel depolamasında tutulur. Aşağıda yazılan çevrimiçi özellikler dışında bu bilgiler bize ya da başka birine gönderilmez; biz göremeyiz.
  **0.1.0 sürümüyle** beylik adın oyuncu profilinde ve liderlik tablolarında görünür; hesabını bağladıysan kaydının bir kopyası bulut
  kaydına da gider (§ 4A).
- **Cihaz yedeği.** iPhone'da kayıt, iCloud yedeğin açıksa cihaz yedeğine; Android'de Google'ın otomatik uygulama yedeği açıksa Google
  hesabındaki yedeğe katılabilir. Bu yedekler Apple ve Google'ın kendi hizmetleridir ve onların şartlarına tabidir; Oyun onlara ayrıca bir
  şey göndermez.
- **Kayıt yedeği kodu.** Bey'in Defteri'ndeki "Yedek" bölümü kaydını bir metin koduna çevirir. Kod yalnızca **sen** paylaşırsan (ör. kendine
  mesaj olarak) cihazdan çıkar; Oyun onu hiçbir yere kendiliğinden göndermez. Kod kaydının tamamını (verdiğin adlar dahil) içerir: onu
  güvendiğin yerde sakla.
- **Yerel satın alma sayaçları.** Hazine'nin kaç kez açıldığı gibi sayaçlar yalnızca cihazında durur, hiçbir yere gönderilmez.

Uygulamayı silersen cihazındaki kayıt da silinir (yedeğin, kodun ya da 0.1.0 sürümüyle bağlı hesabında bulut kaydın yoksa geri gelmez).

## 2. Bildirimler

Oyun, izin verirsen **yerel bildirim** gösterir (ör. bir yapının bittiğini haber vermek); bunlar cihazında kurulur. İzin verdiysen Oyun ayrıca
**duyuru bildirimi** (uzak bildirim; ör. yeni bölüm, bayram etkinliği) alabilir. Bunun için **Google Firebase Cloud Messaging** (Google LLC /
Google Ireland Ltd.) cihazına rastgele bir **bildirim kimliği** (token) verir ve Oyun şu konulara abone olur: herkese duyuru (`hepsi`) ve
beyliğinin çağı (ör. `cag_koy`). Duyurular bu konulara gönderilir; sana özel ileti, adın ya da oyun kaydın gönderilmez ve kullanılmaz.
İzni istediğin an cihazının Ayarlar'ından ya da Künye → Bildirimler'deki "Bütün bildirimler" anahtarından kapatabilirsin; anahtar kapanınca Oyun bütün konulardan çıkar.

**0.1.0 sürümüyle:** dost istekleri ve yardımlar sana uzak bildirimle gönderilmez; Oyun açıldığında bulutta seni bekleyenlere bakar ve
gerekirse cihazında yerel bildirim kurar.

## 3. Uygulama içi satın almalar ve RevenueCat

Ödemeyi her zaman **Apple (App Store)** ya da **Google (Google Play)** alır; kart ve banka bilgilerin bize ya da RevenueCat'e gelmez.
Satın almaların doğrulanması ve geri yüklenmesi için Oyun **RevenueCat, Inc.** (ABD) hizmetini kullanır:

- Oyun RevenueCat'e **anonim bir kullanıcı kimliği** ile bağlanır (RevenueCat'in cihazda ürettiği rastgele kimlik). Adın, e-postan,
  telefonun ya da oyun içi adların RevenueCat'e **gönderilmez**; Oyun kullanıcı özniteliği, reklam ya da ilişkilendirme kimliği vermez.
- RevenueCat'e giden ve orada tutulan bilgiler: satın alma ve abonelik geçmişi (ürün, tarih, fiyat ve para birimi, işlem kimlikleri, abonelik
  durumu), mağazanın satın alma belgesi, mağaza ülkesi ve uygulama, işletim sistemi ve cihaz türü gibi teknik bilgiler; bağlantı gereği IP
  adresi. Bu bilgiler yalnızca satın aldığının sana teslim edilmesi, geri yüklenmesi, aboneliğin geçerliliğinin bilinmesi ve dolandırıcılığın
  önlenmesi içindir.
- Hazine ekranının altındaki "Destek kimliği", bu anonim kimliğin son sekiz hanesidir. Bize yazarken bunu verirsen satın alma kaydını birlikte
  bulabiliriz; vermezsen seni tanıyamayız.
- RevenueCat'in kendi uygulamaları için: [RevenueCat gizlilik politikası](https://www.revenuecat.com/privacy). Apple ve Google ödemeyi kendi
  gizlilik politikalarına göre işler.

## 4. Oyun verisi (Google Firebase Analytics)

Oyunu iyileştirmek (hangi bölümün zor geldiğini, hangi ekranın kullanılmadığını görmek) için Oyun **Google Firebase Analytics** (Google LLC /
Google Ireland Ltd.; veri işleyen) hizmetini kullanır. Gönderilenler **adsızdır**:

- **Oyun içi etkileşim:** açılan ekranlar; beyliğin kurulması, çağ atlama, yapı seviyesi, şehir fethi, kuşatma, cenk ve yan oyun sonuçları
  (kip, yer, puan, kazandı/kaybetti), bölüm başlangıcı, verilen kararın kimliği ve bölüm sonu, kazanılan nişan; Hazine'nin açılması, ürüne
  dokunma ve alımın sonucu (ürün kimliği; fiyat Oyun tarafından gönderilmez); bildirim izni cevabı ve bildirime dokunma.
- **Özet özellikler:** çağ, saray seviyesi, en ileri bölüm, sahip olunan paket sayısı, kurulumdan beri geçen gün aralığı, bildirim izni durumu.
- **Firebase'in kendiliğinden topladıkları:** uygulamanın rastgele kurulum kimliği (app instance ID), oturum başlangıcı ve süresi, ilk açılış,
  uygulama sürümü, işletim sistemi, cihaz modeli, dil ve IP adresinden çıkarılan kaba konum (ülke/şehir; IP adresinin kendisi Google Analytics'te
  saklanmaz), mağaza alımlarının özeti (`in_app_purchase`).

Gönderilmeyenler: **reklam kimliği** (iOS'ta IDFA, Android'de reklam kimliği; uygulama bu kimlikleri okumaz, App Tracking Transparency izni
istemez), beylik adı, Bey'in adı ya da senin yazdığın herhangi bir metin, kayıt yedeği kodu, e-posta, telefon. Veri **reklam ya da izleme**
için kullanılmaz, reklam ortaklarıyla paylaşılmaz; Firebase konsolundaki veri paylaşımı seçenekleri kapalıdır.

**Kapatma:** Künye → Bildirimler kâğıdındaki **"Oyun verisi paylaş"** anahtarını kapatırsan Oyun hiçbir olay göndermez ve Firebase'in
toplaması cihazında kapanır (ayar uygulamayı kapatıp açınca da kalır). Anahtar varsayılan olarak açıktır.

Google'ın uygulamaları için: [Firebase gizlilik ve güvenlik](https://firebase.google.com/support/privacy).

## 4A. Çevrimiçi özellikler, oyuncu hesabı ve bulut kaydı (0.1.0 sürümüyle)

Bu bölüm **0.1.0 sürümüyle** yürürlüğe girer. 0.1.0'dan önceki test sürümlerinde (0.0.1) çevrimiçi özellik yoktu ve bu bölümdeki bilgilerin hiçbiri toplanmadı.

0.1.0 sürümü liderlik tabloları, dostlar, dostlar arası yardımlaşma ve bulut kaydı getirir. Bunlar için Oyun **Google Firebase
Authentication** ve **Cloud Firestore** (Google LLC / Google Ireland Ltd.; veri işleyen) hizmetlerini kullanır. Bu bilgiler yalnızca
çevrimiçi özelliklerin çalışması, hilenin ve kötüye kullanımın önlenmesi için işlenir; reklam ya da izleme için kullanılmaz.

**Oyuncu hesabı.** Oyun ağa bağlı ilk açılışında, senden ad, e-posta ya da şifre istemeden Firebase Authentication'da **adsız bir hesap**
açar; bu hesabı yalnızca rastgele bir **kullanıcı kimliği** tanır. E-posta ve şifreyle ya da telefon numarasıyla giriş yoktur.

**"Beyliğini koru" (isteğe bağlı).** Hesabını iPhone'da **Apple ile Giriş** ya da **Game Center**'a, Android'de **Google ile Giriş** ya da
**Google Play Games**'e bağlayabilirsin. Bağlarsan Firebase Authentication'da o hizmetin ilettiği hesap bilgileri tutulur: o hizmetteki
kullanıcı tanımlayıcın ve hizmet iletirse **e-posta adresin** (Apple'da e-postanı gizlemeyi seçtiysen Apple'ın ürettiği aktarma adresi);
bazı hizmetler o hesaptaki görünen adı ve profil resmi adresini de iletebilir. Bunlar yalnızca hesabına yeniden girebilmen için tutulur
ve öbür oyunculara gösterilmez; oyunda her zaman beylik adınla görünürsün. Giriş hizmetleri bu bilgileri kendi gizlilik politikalarına
göre işler.

**Bulutta tutulanlar (Cloud Firestore):**

- **Oyuncu profili (bütün oyunculara açık):** görünen ad (beylik adın; uygunsuz sözcük süzgecinden geçer), ülke kodu (cihazının dil ve
  bölge ayarından alınır; oyunun içinden gizleyebilirsin), beyliğinin çağı, fetih sayın ve dost kodun.
- **Liderlik tabloları (bütün oyunculara açık):** haftalık ve tüm zamanlar sıralamaları: fetih sayısı, Akdeniz İmtihanı haftalık etkinlik
  puanı, yan oyun rekorlarının toplamı ve Mübareze derecesi; her satırda görünen adın, ülke kodun ve çağın görünür.
- **Dostlar:** dost listen, sana gelen dost istekleri ve engellediğin oyuncular (yalnızca sen görürsün). Dostlar 8 harfli dost koduyla ya
  da davet bağlantısıyla eklenir; Oyun rehberine (kişilerine) erişmez.
- **Yardımlaşma:** yardım istediğin iş (hangi yapı ya da talim), bitiş zamanı ve hangi dostlarının yardım ettiği (sen ve dostların görür).
- **Günlük sayaçlar:** o gün kaç yardım isteyip verdiğin (kötüye kullanımı sınırlamak için; yalnızca sen görürsün).
- **Şikâyetler:** bir oyuncunun adını bildirirsen bildirenin ve bildirilenin kullanıcı kimliği, gerekçe ve bildirilen adın o anki hâli.
  Yalnızca denetim için tutulur; oyunculara gösterilmez.
- **Bulut kaydı (yalnızca bağlı hesaplarda):** oyun kaydının sıkıştırılmış bir kopyası (bütün ilerlemen ve yazdığın adlar dahil), kısa
  özeti (beylik adı, çağ, akçe, şehir sayısı), kaydın zamanı ve onu yazan kurulumun rastgele kimliği; en çok 3 beylik yuvası, son 30 günün
  günlük görüntüleri ("Zaman Defteri") ve en çok 5 adlandırılmış yedek ("Mühür"). Bulut kaydı, yeni bir cihazda kaldığın yerden sürmen
  içindir. Satın almalar bulut kaydından değil, yine RevenueCat ve mağaza üzerinden geri yüklenir (§ 3).

Profil ve liderlik satırları dışındakileri (dost listesi, istekler, engeller, sayaçlar, bulut kaydı) yalnızca sen görürsün; bulutta, bizim
Firebase projemizde durdukları için proje yöneticisi olarak biz de erişebiliriz ve onları yalnızca bu politikada yazılan amaçlarla kullanırız.

**Görünen adın herkese açıktır.** Beylik adın liderlik tablolarında ve oyuncu profilinde bütün oyunculara görünür. Beylik adı olarak gerçek
adını ya da seni tanıtacak bir bilgiyi kullanma.

**Sohbet yok.** Oyunda sohbet ve oyuncular arası ileti yoktur; beylik adı ve mühür adları dışında serbest yazı yoktur (mühür adlarını
yalnızca sen görürsün). Uygunsuz bir adı bildirebilir, oyuncuyu engelleyebilirsin.

**Hesabı ve bulut verisini silme.** Künye → Uç Beyleri Meclisi → Hesap → **Hesabı sil**, Firestore'daki bilgilerini (profil ve liderlik satırları,
dostluklar, istekler, engeller, yardım, sayaçlar, bulut kaydı, günlük görüntüler, mühürler ve verdiğin şikâyetler) ve Firebase
Authentication'daki hesabını hemen siler; hesabını Apple ile bağladıysan Apple ile Giriş yetkisi de geri alınır. Ardından Oyun yeni bir
adsız hesapla sürer; cihazındaki kayıt yerinde kalır (§ 1). Google'ın yedeklerinde kalabilen kopyalar Google'ın saklama süreleri içinde
silinir. Uygulamayı kaldırmak buluttaki hesabı silmez: önce "Hesabı sil"i kullan ya da <semasahin3527@gmail.com> adresine yaz (§ 8).

## 5. Toplamadıklarımız

Oyun senden ad-soyad istemez; **toplamaz ve kullanmaz**: telefon, kesin konum, kişiler (rehber), fotoğraf, mikrofon, kamera, reklam
kimliği; reklam araçları; kilitlenme raporlama hizmetleri; izleme (Apple'ın tanımıyla "tracking") yoktur. Oyunda sohbet yoktur.
0.1.0'dan önceki test sürümlerinde (0.0.1) Oyun ayrıca hesap ya da giriş bilgisi ve e-posta toplamazdı, oyunda kullanıcı içeriği paylaşımı da yoktu; **0.1.0 sürümüyle**
bunun istisnaları § 4A'da yazılıdır (adsız oyuncu hesabı, isteğe bağlı giriş ve giriş hizmetinin ilettiği e-posta, öbür oyunculara
görünen beylik adı).

## 6. Bilgilerin yurt dışına aktarılması

Satın alma bilgisi RevenueCat'in ABD'deki sistemlerinde, oyun verisi ve bildirim kimliği Google'ın (ABD ve AB) sistemlerinde işlenir.
Bu bilgiler yalnızca yukarıda yazılan amaçlarla, adı geçen ve bir kısmı Türkiye dışında bulunan hizmet sağlayıcılar (RevenueCat, Google; 0.1.0 sürümüyle girişte Apple) tarafından işlenir.

**0.1.0 sürümüyle** çevrimiçi özelliklerin bilgileri de Google'ın Firebase sistemlerinde işlenir: Cloud Firestore verisi Avrupa Birliği'nde (Frankfurt, Almanya)
tutulur; Firebase Authentication hesap bilgileri Google'ın ABD'deki sistemlerinde de işlenebilir. Apple ya da Google ile giriş
yaparsan giriş o şirketlerin sistemlerinden geçer.

## 7. Saklama süresi

Cihazındaki kayıt sen silene ya da uygulamayı kaldırana dek durur. RevenueCat'teki satın alma kayıtları, RevenueCat'in ve mağazaların yasal
ve muhasebe yükümlülükleri süresince tutulur. Google Analytics'teki olay verisi 2 ay sonra silinir. Bildirim kimliği uygulama kaldırılınca
geçersiz olur.

**0.1.0 sürümüyle:** buluttaki bilgiler hesabın durdukça tutulur ve "Hesabı sil" ile hemen silinir. Hiç bağlanmamış ve 12 ay boyunca
kullanılmamış adsız hesaplar bilgileriyle birlikte silinebilir. Zaman Defteri son 30 günün günlük görüntülerini tutar; Oyun daha
eskilerini siler. Şikâyetler ele alındıktan sonra en çok 90 gün tutulur. Google'ın yedeklerinde kalabilen kopyalar Google'ın saklama
süreleri içinde silinir.

## 8. Hakların

6698 sayılı Kişisel Verilerin Korunması Kanunu (md. 11) ve bulunduğun ülkenin mevzuatı (ör. AB'de GDPR) sana bilgilerine erişme, düzeltilmesini
ya da silinmesini isteme, işlemeye itiraz etme gibi haklar tanır. Cihazındaki kayıt zaten yalnızca sendedir: oyunun içinden ya da uygulamayı
kaldırarak silebilirsin. RevenueCat'teki satın alma kaydı için <semasahin3527@gmail.com> adresine "Destek kimliğin" ile yazarsan isteğini
RevenueCat'e iletiriz. Oyun verisi adsız olduğundan seni bu veride biz bulamayız; toplamayı "Oyun verisi paylaş" anahtarıyla durdurabilir,
uygulamayı kaldırarak kurulum kimliğini geçersiz kılabilirsin. Satın alma geçmişinin mağazadaki kaydı Apple ya da Google hesabındadır.
Türkiye'de Kişisel Verileri Koruma Kurulu'na şikâyet hakkın saklıdır.

**0.1.0 sürümüyle:** hesabını ve buluttaki bütün bilgilerini oyunun içinden, Künye → Uç Beyleri Meclisi → Hesap → "Hesabı sil" ile silebilirsin (§ 4A).
Uygulamaya erişemiyorsan <semasahin3527@gmail.com> adresine dost kodunla yaz; hesabını ve bilgilerini sileriz.

## 9. Çocuklar

Oyun 13 yaş ve üstü için tasarlanmıştır ve çocuklara yönelik bir kategoride sunulmaz. Uygulama içi satın almalar mağazanın ebeveyn denetimine
(Apple "Satın Almadan Önce Sor", Google Play ebeveyn onayı) tabidir. 13 yaşından küçük bir çocuğun bize bilgi verdiğini düşünüyorsan
<semasahin3527@gmail.com> adresine yaz.

**0.1.0 sürümüyle** beylik adın liderlik tablolarında bütün oyunculara görünür: beylik adı olarak gerçek adını ya da seni tanıtacak bir
bilgiyi kullanma. Oyunda sohbet yoktur.

## 10. Değişiklikler

Bu politika değişirse yeni hâli aynı adreste yayımlanır ve yürürlük tarihi güncellenir. Toplanan bilginin türü değişirse (ör. yeni bir hizmet
eklenirse) bunu o güncellemenin mağaza sürüm notunda da yazarız. 0.1.0 sürümüyle gelen değişiklikler bu metinde "0.1.0 sürümüyle" diye işaretlidir.

## 11. İletişim

Yayıncı (veri sorumlusu): App Store sürümü için Sema Şahin; Google Play sürümü için Raşit Şahin, Türkiye · <semasahin3527@gmail.com>
