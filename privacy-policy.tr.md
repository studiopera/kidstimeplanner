# Gizlilik Politikası

**Uygulama:** Kids Time Planner
**Veri Sorumlusu:** Erhan Serin
**İletişim:** studioperaturkey@gmail.com
**Yürürlük tarihi:** 31 Mayıs 2026
**Son güncelleme:** 26 Aralık 2026

> Bu politika, KVKK (6698 sayılı Kişisel Verilerin Korunması Kanunu), GDPR ve
> GDPR-K (16 yaş altı veriler), Google Play Families Policy ve COPPA prensipleri
> dikkate alınarak hazırlanmıştır.

---

## 1. Özet

Kids Time Planner, **ebeveynlerin çocuklarına ait günlük görev planını yönetmesi
için tasarlanmış** bir mobil uygulamadır. Hesapları ebeveynler açar; çocuklar
uygulamaya kendi adlarına kayıt olmaz. Ebeveyn isterse çocuğuna kendi
cihazında giriş imkânı verebilir (bkz. 2.3) ve ikinci bir ebeveyni aileye davet
edebilir (bkz. 2.4). Uygulama:

- Çocuk verilerini **yalnızca ebeveynin girdiği biçimde** saklar (ad, emoji,
  görev verisi).
- Çocuk verilerini **reklam amacıyla kullanmaz**, üçüncü taraflarla
  **satmaz veya paylaşmaz** (Google Firebase altyapı sağlayıcısı hariç).
- **Reklam göstermez**, analitik / takip SDK'ları içermez (Firebase Analytics
  şu anda etkin değildir).

## 2. Topladığımız veriler

### 2.1 Ebeveyne ait veriler

| Veri | Nereden | Amaç | Saklama |
|---|---|---|---|
| E-posta adresi | Üyelik formu / Google Sign-In / Apple ile Giriş | Hesap oluşturma, kimlik doğrulama, parolanın sıfırlanması, OTP doğrulama kodlarının iletilmesi | Hesap aktif olduğu sürece |
| Görünen ad | Üyelik / Google veya Apple profili | Ekran içi selamlama | Hesap aktif olduğu sürece |
| Parola | Üyelik formu | Kimlik doğrulama | Firebase tarafından şifrelenmiş biçimde; düz metin asla saklanmaz |
| Premium abonelik durumu | Google Play / Apple App Store | Premium özelliklere erişim | Hesap aktif olduğu sürece |
| FCM cihaz token'ı | Cihazınız (Firebase Messaging) | Görev tamamlanma ve ödül isteği bildirimlerini göndermek | Cihaz değiştirilene veya hesap silinene kadar |
| PIN doğrulayıcısı | Cihazınızdaki ayar | Ebeveyn paneline erişimi sınırlamak | Yalnızca cihazınızda (SharedPreferences); şifrelenmiş hash + tuz olarak |

### 2.2 Çocuğa ait veriler (ebeveyn tarafından girilir)

| Veri | Amaç | Saklama |
|---|---|---|
| Çocuğun adı veya takma adı | Profili tanıma | Profil silinene kadar |
| Emoji / avatar seçimi | Görsel tanım | Profil silinene kadar |
| Görevler, tamamlanma kayıtları, yıldızlar, ödüller, ödül istekleri (çocuğun yıldızlarıyla istediği ödül ve ebeveynin kararı), ek süre istekleri (görev sırasında istenen 5–15 dk ve ebeveynin kararı), rutinler | Uygulamanın temel işlevi | Hesap aktif olduğu sürece |
| Yapılacaklar listesi: ebeveynin yazdığı maddeler (en fazla 60 karakter), maddenin günü ve hangi gün hangi maddenin işaretlendiği | Çocuğun günlük kontrol listesi | Profil veya hesap silinene kadar; ebeveyn maddeleri istediği an silebilir. Geçmiş bir güne ait tek günlük maddeler, liste bir sonraki kez kaydedildiğinde silinir |

Çocuk verisi yalnızca ebeveynin (hesap yöneticisinin) Firebase UID'sine
bağlıdır. Hesap yöneticisinin davet ettiği ortak ebeveyn (bkz. 2.4) dışında
hiç kimse bu veriye erişemez (Firestore Security Rules ile sunucu tarafında
zorunludur).

### 2.3 Çocuğun kendi cihazından girişi (isteğe bağlı)

Ebeveyn, çocuğunun başka bir telefonda, tablette veya akıllı saatte **yalnızca
kendi çocuk profilini** açabilmesine izin verebilir. Ebeveyn bunu ebeveyn
panelinde bir çocuk profili için açmadıkça çocuk girişi oluşturulmaz.

| Veri | Nereden | Amaç | Saklama |
|---|---|---|---|
| Ebeveynin belirlediği kullanıcı adı ve şifre | Ebeveyn paneli | Çocuğun girişi | Ebeveyn girişi kaldırana, profili veya hesabı silene kadar; şifre Firebase Auth tarafından hash'lenmiş olarak saklanır |
| Çocuğun kendi Apple, Google veya e-posta hesabı (yalnızca ebeveyn o adrese davet gönderirse) | Ebeveyn paneli, ardından çocuğun girişi | Çocuğun girişi | Yukarıdakiyle aynı; davetteki e-posta adresi yalnızca davet kabul edilene veya kaldırılana kadar tutulur |
| Çocuk cihazının FCM token'ı | Çocuğun cihazı | O cihazda görev hatırlatmaları | Giriş kaldırılana veya profil/hesap silinene kadar |
| Eşleştirme kodu (8 haneli) | Ebeveyn paneli | Çocuğun cihazını (telefon, tablet veya saat) kullanıcı adı ve şifre yazmadan profiline bağlamak | 10 dakika geçerlidir; kullanılınca, yenisi üretilince veya çocuk girişi kaldırılınca silinir. Kullanılmayan kod, süresi dolduktan sonra en geç yaklaşık 25 saat içinde otomatik silinir |
| Kodla bağlanan cihazın oturum kaydı (rastgele hesap kimliği, cihaz türü: telefon/tablet veya saat, bağlanma tarihi) | Çocuğun cihazı, sunucu | Cihazı yalnızca o çocuk profiline bağlamak; e-posta veya şifre istenmez | Ebeveyn girişi kaldırana, profili veya hesabı silene kadar |
| Hatalı kod denemesi sayaçları: cihaz oturumunun kimliği, IP adresinin ve ağ bloğunun özeti (hash) | Sunucu, yalnızca hatalı kod girildiğinde | Kodların tahmin edilmesini önlemek | Son hatalı denemeden sonra en geç yaklaşık 25 saat içinde otomatik silinir; IP adresi bu kayıtlarda açık hâliyle tutulmaz |

Çocuk hesabı yalnızca kendi profiline ait görevleri, ödülleri ve hedefleri
görebilir, kendi görevlerini tamamlandı olarak işaretleyebilir ve
yıldızlarıyla ebeveyninden ödül, görev sırasında da ek süre isteyebilir
(istekleri ebeveyn onaylar ya da reddeder). Ebeveyn panelini açamaz, satın alma yapamaz, ayarları
değiştiremez, diğer çocukları göremez. Çocuk, yapılacaklar listesini görür ve
maddeleri işaretleyebilir; listeyi yalnızca ebeveynler düzenler.

### 2.4 İkinci ebeveyn — aile hesabı (isteğe bağlı)

Hesap yöneticisi (hesabı açan ebeveyn), Premium üyeliği varsa ikinci bir
ebeveyni (ortak ebeveyn) aileye davet edebilir. Ortak ebeveyn kendi hesabıyla
giriş yapar ve hesap yöneticisinin ürettiği tek kullanımlık davet kodunu
girer. Hesap yöneticisi davet kodu üretmedikçe hiçbir şey oluşturulmaz.

| Veri | Nereden | Amaç | Saklama |
|---|---|---|---|
| Davet kodu (6 haneli) | Hesap yöneticisinin ebeveyn paneli | Ortak ebeveynin aileye katılması | En fazla 24 saat; kullanılınca, yenisi üretilince veya hesap silinince hemen silinir |
| Ortak ebeveynin e-posta adresi ve görünen adı | Ortak ebeveynin hesabı | Hesap yöneticisinin Aile ekranında kimin bağlı olduğunu görmesi | Ortak ebeveyn aileden çıkarılana, ayrılana veya hesaplardan biri silinene kadar |
| Katılma tarihi | Sunucu | Üyelik kaydı | Yukarıdakiyle aynı |
| Kod deneme sayacı | Sunucu | Kodların tahmin edilmesini önlemek (saatte en fazla 10 deneme) | Başarılı katılımda silinir; aksi halde bir saat sonra sıfırlanır |
| Ortak ebeveyn cihazının FCM token'ı | Ortak ebeveynin cihazı | Görev tamamlanma ve ödül isteği bildirimlerinin iki ebeveyne de gitmesi | Ortak ebeveyn aileden çıkarılana, ayrılana veya çıkış yapana kadar |

Ortak ebeveyn, hesap yöneticisiyle **aynı çocuk verisini** (profiller,
görevler, onaylar, ödüller, rutinler, istatistikler) görür ve düzenleyebilir;
çocukların kendi cihazından girişini de yönetebilir. Aboneliği yönetemez ve
hesap yöneticisinin hesabını silemez. Hesap yöneticisi ortak ebeveyni istediği
an aileden çıkarabilir; ortak ebeveyn de istediği an ayrılabilir. Bu durumda
erişim hemen sona erer, çocuk verisi hesap yöneticisinde kalır.

Bu paylaşım, hesap yöneticisinin kendi isteğiyle ailesindeki başka bir
yetişkinle yaptığı bir paylaşımdır; üçüncü taraflarla veri paylaşımı değildir.

### 2.5 Otomatik olarak toplanan veriler

| Veri | Amaç | Saklama |
|---|---|---|
| Hata günlükleri ve oturum açıksa hesabın rastgele kullanıcı kimliği (Firebase UID). Çocuğun kendi cihazında bu, çocuk giriş hesabının kimliğidir. Bu kimlikle birlikte ad veya e-posta gönderilmez (Firebase Crashlytics) | Hatayı bulup gidermek, aynı hesapta yinelenen hataları ayırt etmek | Firebase varsayılan (~90 gün) |
| Cihaz işletim sistemi sürümü (Firebase tarafından) | Altyapı uyumluluğu | Firebase varsayılan süresi |

Uygulamada konum, kişi listesi, mikrofon, takvim, SMS, IMEI veya reklam
kimliği toplanmaz.

## 3. Verileri kimlerle paylaşıyoruz

Verileriniz **satılmaz, kiralanmaz, reklam ekosistemiyle paylaşılmaz**. Aşağıdaki
veri işleyenler yalnızca hizmetin sağlanması için kullanılır:

| Hizmet sağlayıcı | Hangi veri | Amaç | Sözleşmesi |
|---|---|---|---|
| Google Firebase (Auth, Firestore, Storage, Functions, Messaging, Crashlytics) | Tüm hesap & uygulama verisi, hata günlükleri | Hosting, veritabanı ve hata giderme | Google Veri İşleme Sözleşmesi (DPA) |
| Google Play Billing | Abonelik makbuzu | Premium doğrulama | Google Play geliştirici sözleşmesi |
| Apple App Store (Uygulama İçi Satın Alma) | Abonelik makbuzu | Premium doğrulama | Apple Developer Program lisans sözleşmesi |
| Apple ile Giriş | E-posta (gizli yönlendirme adresi olabilir) + ad | Giriş | Apple gizlilik politikası |
| Google Sign-In | E-posta + ad | Tek tıkla giriş | Google Hesabı politikası |

Hesap yöneticisi bir ortak ebeveyn davet ederse çocuk verisi o ebeveynle de
paylaşılır (bkz. 2.4); bu, kullanıcının kendi başlattığı aile içi bir
paylaşımdır.

Yasal yükümlülük (mahkeme kararı vb.) durumunda yetkili makamlara veri paylaşımı
yapılabilir.

## 4. Çocukların verisinin korunması (önemli)

- Uygulama Google Play Families Policy ve COPPA prensiplerine uygundur.
- Çocuklar kendi başlarına kayıt olamaz. Çocuk girişi yalnızca ebeveyn
  oluşturursa vardır, yalnızca o çocuğun kendi profiliyle sınırlıdır ve
  ebeveyn istediği an kaldırabilir.
- Çocuk verileri **reklam amacıyla işlenmez**, analitik için profillenmez.
- Uygulama içinde **çocuğa yönelik reklam yoktur**, üçüncü taraf reklam SDK'ları
  yüklü değildir.
- Premium abonelik satın alma akışı **yalnızca ebeveyn paneli üzerinden,
  PIN ile korunarak** erişilebilir; çocuk modunda satın alma başlatılamaz.
  Ortak ebeveyn de satın alma yapamaz; abonelik hesap yöneticisindedir.
- Çocuk verisine yalnızca yetişkinler (hesap yöneticisi ve davet ettiği ortak
  ebeveyn) erişebilir; çocuk hesabı ortak ebeveyn olamaz ve aile davet kodu
  üretemez.

## 5. Verilerinizin saklandığı yer

Firebase altyapısı tarafından, Google Cloud'un seçtiğimiz bölge sunucularında
şifreli olarak saklanır. Bu sunucular Türkiye dışında (Avrupa Birliği veya
Amerika Birleşik Devletleri) konumlandırılabilir. Bu durumda **uluslararası
veri aktarımı** söz konusudur. Google, GDPR Standart Sözleşme Maddeleri (SCC)
çerçevesinde aktarımı güvence altına alır.

## 6. Saklama süreleri

- Hesap aktif olduğu sürece veriler korunur.
- Ebeveyn bir çocuk girişini kaldırdığında veya çocuk profilini sildiğinde
  ilgili çocuk giriş hesabı hemen silinir.
- Cihaz eşleştirme kodları ve hatalı deneme sayaçları (IP özetleri dahil)
  2.3'te belirtilen sürelerde otomatik silinir.
- Ortak ebeveyn aileden çıkarıldığında veya ayrıldığında üyelik kaydı ve
  ortak ebeveynin aileye kayıtlı cihaz token'ları hemen silinir.
- Hesap yöneticisinin hesabı silindiğinde **30 gün içinde** tüm kullanıcı
  verisi (kullanıcı belgesi, çocuk profilleri, ödül ve ek süre istekleri, çocuk giriş
  hesapları, aile üyelikleri ve davet kodları, görev geçmişi, FCM token'ları,
  OTP geçmişi) kalıcı olarak silinir; ortak ebeveynin aileyle bağlantısı da
  kaldırılır.
- Ortak ebeveyn kendi hesabını sildiğinde yalnızca kendi hesabı ve aile
  üyeliği silinir; çocuk verisi hesap yöneticisinde kalır.
- Yasal saklama yükümlülüğü olan kayıtlar (örn. satın alma makbuzu) ilgili
  yasal süre dolana kadar arşivlenmiş biçimde saklanır.

## 7. Haklarınız

KVKK m. 11 ve GDPR m. 15-22 kapsamında aşağıdaki haklara sahipsiniz:

- Verilerinize **erişme** ve **kopya talep etme**
- Yanlış / eksik verilerinizin **düzeltilmesini** isteme
- Verilerinizin **silinmesini** isteme ("unutulma hakkı")
- İşlemenin **kısıtlanmasını** isteme
- Otomatik karar verme / profilleme yapılmamasını isteme
- Şikayet hakkınızı kullanma (KVK Kurumu / yerel veri koruma otoritesi)

Bu hakları kullanmak için: **studioperaturkey@gmail.com** adresine yazabilir
veya uygulama içinden **Ayarlar → Hesabımı sil** seçeneğini kullanabilirsiniz.
Taleplere en geç **30 gün içinde** yanıt verilir.

## 8. Güvenlik

- Tüm trafik TLS (HTTPS) ile şifrelenir.
- Firestore Security Rules, kullanıcıların yalnızca kendi verilerine erişmesini
  zorlar; başka bir hesabın verisine erişim sunucu tarafında reddedilir.
  Ortak ebeveynin erişimi yalnızca aile üyelik kaydı varken geçerlidir;
  aileden çıkarılan kişinin erişimi hemen kesilir ve oturumları sonlandırılır.
- Aile davet kodları sunucuda rastgele üretilir, 24 saat geçerli ve tek
  kullanımlıktır; tahmin denemeleri hesap başına saatte 10 ile sınırlıdır.
- Cihaz eşleştirme kodları sunucuda rastgele üretilir, 10 dakika geçerli ve
  tek kullanımlıktır; hatalı denemeler oturum, IP adresi ve ağ başına
  sınırlıdır (bkz. 2.3).
- Parolalar Firebase Auth tarafından bcrypt ile saklanır; düz metin parola
  asla görülmez.
- Ebeveyn PIN'i cihazda SHA-256 + salt + 10.000 PBKDF2 iterasyonu ile hash'lenir.
- OTP kodları yalnızca **hash** olarak bellekte tutulur, düz kod gönderildikten
  sonra cihazda saklanmaz.
- Satın alma doğrulaması **sunucu tarafında** (Cloud Function) Play Developer
  API ile yapılır; istemci `isPremium` alanını yazamaz.

## 9. Çerezler ve izleme

Uygulama mobil platformda çalışır; web çerezi kullanmaz. Reklam veya analiz
amaçlı izleme SDK'sı içermez. Cihazda yalnızca aşağıdaki yerel depolama
mekanizmaları kullanılır:

- **SharedPreferences** (yerel ayarlar, PIN hash, tema seçimi, streak)
- **Firebase yerel önbelleği** (çevrimdışı çalışabilmek için)

## 10. Politikadaki değişiklikler

Bu politikayı zaman zaman güncelleyebiliriz. Önemli değişiklikler önceden
uygulama içi bildirim veya e-posta ile duyurulur. "Son güncelleme" tarihi
yukarıda gösterilir.

## 11. İletişim

Sorularınız, talepleriniz veya şikayetleriniz için:

**Erhan Serin**
E-posta: studioperaturkey@gmail.com

---

*Bu doküman bilgi amaçlıdır ve yasal danışmanlık niteliği taşımaz. Tereddüt
ettiğiniz durumlarda KVK Kurumu veya bir avukata danışmanız önerilir.*
