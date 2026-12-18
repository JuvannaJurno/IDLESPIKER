# Idle Spiker — Görünüm ve davranış rehberi

### 19 Aralık 2026 — Yılbaşı uygulama ve menü logoları

Telefon ana ekranı için baykuş amblemli yılbaşı ikonları ayrı 192/512/iOS PNG dosyaları olarak üretilir ve manifest ile iOS bağlantıları bu dosyalara gider. Kulüp menüsü ve açılış logosunda volleyball amblemine aynı tarzda küçük bir yılbaşı şapkası eklenmiş ayrı bir wordmark kullanılır; normal logolar korunur. Görsel kontrol: assets/app/icon-192-christmas.png ve assets/brand/idlespiker-cutout-christmas.png.

### 11 Kasım 2026 — Servis katmanı ve kurtarış sınırı

Float hazırlığında sol kol ve kol forması gövdenin arkasındadır. Poz önbelleği servis hazırlığını ayrı tutar. Pancake yalnız 90–910 / 90–530 saha sınırları içindeki inişleri kurtarabilir ve servis/hücum hatasını geri çeviremez. Eksi Tempo hücum uçuşu 0,24 sn hedef süreyle, fiziksel yetişme alt sınırı korunarak gider. Yere iniş 0,55 sn olur. Legendary yavaş çekimi korunur.


### 4 Kasım 2026 — Eksi Tempo yavaş çekimi

Eksi Tempo seçilip pas hazırlanırken mevcut Legendary yavaş çekimi ve karartması başlar. Aynı odak smaç temasında çıkan topa bağlanır; diğer Legendary'lerle aynı yumuşak hız dönüşünü kullanır. Duraklatılmış bir hazırlık devam ettirildiğinde odak başlatılabilir; iptal edilen hazırlıkta odak ve rezerve CD temizlenir. Hem pasör hem hücumcu karartmanın üzerinde çizilir; yeteneğe sahip olanın sarı Legendary ışığı, diğerinin beyaz ışığı korunur.

Sorunun kaynağı 02767ea içindeki CD düzenlemesiydi: Eksi Tempo prepared durumuna taşınınca trigger'ın otomatik startFocus çağrısından çıkmış, hazırlık yoluna karşılık gelen çağrı eklenmemişti. Düzeltme öncesinde üç sahiplik durumunda da sıfır yavaş çekim karesi ölçüldü. tests/test-tempo-slow-motion.cjs artık gerçek TeamView/MatchIntro kadrosuyla iki takım, üç sahiplik ve üç maç hızında 18 senaryoyu; gerçek zaman yavaşlamasını, vuruşa aktarımı, iki oyuncunun görünmesini, CD rezervasyonunu ve normale dönüşü kontrol eder. Duraklatma/iptal ve yeteneksiz normal oyun da kapsanır. Mevcut ikili yetenek ve koşul testleri ile sekiz tamamlanan maç geçti. Kanıt: audits/tempo-slow-motion.json ve audits/tempo-slow-motion.png.

### 3 Kasım 2026 — Dosya yapısı

Görünüm ve oyun mekaniği değiştirilmeden kaynaklar düzenlendi. JavaScript dosyaları scripts/game/, stiller styles/game/, kontroller tests/, üretim araçları tools/build/ altındadır. Tasarım laboratuvarlarının HTML adresleri korunur. Karakterlerin kayıtlı PNG/... kimlikleri sabittir; fiziksel eski PNG kaynaklarının yeni yeri assets/sources/legacy-png/ olup üretim araçları source-files.cjs ile erişir. Arşivdeki ham paketler yeni bir görsel varyant veya üretim onayı değildir. Güncel komutlar README.md ve AGENTS.md içindedir. Detay ve doğrulama: docs/maintenance/ORGANIZATION-2026-11-03.md.

### 2 Kasım 2026 — Medya bloklarının açıldığı yer

Medya ve İletişim, diğer departmanlar gibi seçilen bloğu açma kutusunun yerine yerleştirir; Yeni alan aç kutusu her zaman satın alınmış blokların sağında kalır ve üç blok da açılınca kaldırılır. Medyanın ayrı seviye kaydı kullanması farklı bir yerleşim davranışı gerektirmez. Açılma sırası en fazla üç kimliklik mediaBlockOrder kaydıyla korunur; yeniden çizim veya sayfa yenileme kartları başa taşımaz. Sıra kaydı olmayan eski dosyada mevcut açık bloklar katalog sırasıyla alınır; geçersiz/tekrarlı kimlikler elenir. Ücret, seviye, paylaşım ve tüp etkileri aynıdır. Standart seçici anatomisi, ikon ölçüleri ve yapım geri bildirimi kullanılır.

Doğrulama: tests/test-media-block-placement.cjs düzeltme öncesinde ilk satın almada açma kutusunun kartın solunda kalmasını yeniden üretti; düzeltme sonrasında 3. ve 4. aşamada farklı satın alma sırası, yeniden çizim, yenileme, üç ekran genişliği ve son kutunun kaldırılması geçti. tests/test-block-description-browser.cjs seçici görünüm/ikon eşitliği, odak, fiyat kapısı ve satın almayı doğruladı. Eski tests/test-media-opening-price.cjs ve tests/test-media-flow-card.cjs profili hazırlamayan eski başlangıç senaryolarıyla takılıyor; bunlar yeni yerleşim testinin geçtiği şeklinde raporlanmaz.

### 2 Kasım 2026 — 1. Lig arayüz cilası

Sezon planında önce çalışma seçimi / devam eden çalışma / hazır kazanım, ardından yedek kulübesi görünür. Küçük ekranda ilk eylemler uzun bir kadro özetinin arkasında kalmaz. Akademinin kapasite, süre ve ana özellik katkısı üç eşit sütundur; aynı başlangıç mesajı tekrar edilmez. Çalışma sürerken yüzde ve kalan talimat, tamamlanınca sıcak altın yüzey ve Ödülü al düğmesi kullanılır. Boş geçmiş ve boş giriş ilerleme çizgisi görünmez. Kapatma düğmesi ortak selection-header içinde, kayan içerikten ayrı kalır.

Yedek yerleri tek sırayı korur: açık yerde portre veya seçim artısı, kapalı yerde kesikli kenar ve açılacağı maç. Koyu temada açık renk kart üstünde soluk yazı yerine ortak koyu yüzey ve okunur yazı kullanılır. Oyuncu Merkezi önerisinde gerçek alternatifin portresi, adı ve OVR’si görünür; seçim mevcut onay penceresine gider. Sadece bu aşamanın düğmelerinde kısa basılma tepkisi vardır, azaltılmış hareket tercihi korunur. Yedek kontrolü gereksiz tam oyuncu kopyası yerine yalnız yedek atamalarını okur.

Doğrulama: mevcut 280/320/390/1280, kısa/koyu ekran, akademi ve sıralı yedek kontrolleri; yüzde ilerlemesi, odak korunması, kaydırırken sabit kapatma ve ödülün tek kez alınması. Önceki aşamaların 9 ekonomi ve 441 rakip örneği ile 1. Lig’in mevcut fiyat/üretim/kayıt hesapları korunur. Görseller: audits/first-league-club-season.png, audits/first-league-club-dark.png, audits/first-league-polish-progress.png ve audits/first-league-polish-ready.png.

### 2 Kasım 2026 — 1. Lig kulüp kimliği (güncel)

Onaylanan docs/FIRST-LEAGUE-CLUB-DESIGN-PLAN.md uygulandı. Yalnız 4. aşamada departmanlar Altyapı Akademisi / Antrenör Ekibi / Kulüp Gelirleri / Sportif Direktörlük / Medya ve İletişim olarak sunulur. Yeni kartlar Altyapı Kontenjanı, Bireysel Program, Altyapı Antrenörü; İstasyon Antrenmanı, Teknik Geri Bildirim, Seans Planlaması adlarını kullanır. Teknik atölye/volan/paket adları ve tesisat çizimi kaldırılmıştır. Çizimler gençlerin salonu, koçun taktik tahtası ve kulüp mağazasıdır. Eski aşamaların isim, çizim, fiyat, etki ve kayıtları değiştirilmez; 1. Lig kayıtlı kart ID’leri ve matematiği de aynıdır.

Sezon planı bütçe üstünde kalır: Takım Antrenmanı / Sponsor Etkinliği / Bireysel Çalışma. Romen rütbe yerine takım simgesi ve tamamlanan çalışmalar görünür. Oyuncu Merkezi açık yedek yerinde önce mevcut alternatifini önerir; onay vermeden atama yapmaz. Alternatif yoksa mevcut katalog akışına gider, kapalı kartları atlamaz. İhtiyaç yönlendirmesi yalnız 1. Lig’de ve ilgili menü açıkken çalışır. Medya içerikleri mevcut akademi kaydı, mezun oyuncu veya atanmış yedekten gerçek olay üretir; ilave ödül veya yeni para birimi yoktur.

Kontrol: tests/test-first-league-club-theme.cjs (üç yatırım düzeyinde aynı kayıt/ekonomi/fiyat), tests/test-first-league-club-browser.cjs (beş departman/altı kart, gerçek yedek seçimi, faaliyetler, küçük/koyu ekran, 3. aşamaya dönüş), mevcut hat/akademi/yedek testleri ve önceki aşamaların 9 ekonomi + 441 rakip örneği. Aşağıdaki teknik atölye isimleri tarihsel kayıt olup bu güncel kararın yerine kullanılamaz.

### 2 Kasım 2026 — 1. Lig Akış Atölyesi (eski taslak)

Yalnız aşama 4’te Yönetim katının yeni yüzü **Akış Atölyesi**: Dağıtım Ünitesi (yeni standart hat, 1/5→5/5), Talimat Paketleme (otomatik AP +%10→50) ve Akış Volanı (üretim sıklığı +%5→25). Her blok tek etkili/beş seviyelidir. Önceki yönetim blokları çekmecede ve etkileri aktiftir. Yeni hat mevcut kurulma animasyonuyla uzar; medya mavi kalır, yeni standart hat doğal yeşil bağlantı taşır. Paketleme normal otomatik boncuklara bir/iki/üç ince açık bant ekler; manuel boncuk daima üst katmanda, medya görünümü korunur. Yeni başlıklar aynı boya sığar; yan yana taşan büyük halka yok.

Akademi bloklarına eklenen ayrı font, boyut ve kenar kuralları kaldırıldı. Yeni altı blok, eski bloklarla aynı kart şablonu, ana/ek etki etiketi, eylem ve SVG ikon sistemini kullanır. Bütün 1. Lig bloklarında 12px başlık, 10px açıklama, en az 260px yükseklik ve 13px köşe tek standarttan gelir; etkin/tamamlanmış durum renkleri korunur. Seçicideki emoji yerine aynı SVG ikon çıkar. Ayrıntı ve fiyatlar: [Akış Atölyesi](docs/FIRST-LEAGUE-FLOW.md). Testler: tests/test-first-league-flow-rules.cjs ve tests/test-first-league-flow-browser.cjs; 1–3. aşama ayrımı ayrıca kontrol edilir.

### 2 Kasım 2026 — 1. Lig kimliği ve sırayla açılan kulübe

1. Lig’in farkı akademide yetiştirmek ve sezon boyunca kadroyu derinleştirmektir. Yedek yerleri pasör / smaçör / pasör çaprazı / orta / libero sırasıyla lig girişinde ve 2 / 5 / 8 / 11 oynanan maçta açılır. Açılan yerler kalıcıdır; eski atanmış yedekler korunur. Yeni boş yer açılınca mevcut kadro karşılaştırma penceresi kimin seçileceğini sorar; maç, tutorial veya başka modal bölünmez. Sonra seçerim mümkündür, görülen soru yeniden otomatik açılmaz. İlk boş yedeğe as kadrodan oyuncu çekilerek as slot boş bırakılamaz.

Takımın Yedek görünümünde kapalı yerler gelecekte açılacak pozisyonu ve maçı gösterir. Sezon planındaki küçük kulübe gerçek atanmış oyuncuların portrelerini taşır ve aynı seçim ekranına gider. Soyut beş ikonlu proje yolu kaldırıldı; aynı ekranda birbirine benzeyen iki ayrı ilerleme yolu yok. Yer sayacı ve sonraki maç açıklaması aynı gerçek açılma koşulunu kullanır. Detaylı aşama karşılaştırması: [1. Lig kimliği](docs/FIRST-LEAGUE-IDENTITY.md). Yeni doğrulama: tests/test-first-league-sequential-bench.cjs.

### 2 Kasım 2026 — Yalnız 1. Lig: kampüs ve sezon planı taslağı

Aşama 4'te Performans Merkezi'nin yeni katı **Gelişim Kampüsü** adını kullanır. Üç yeni kart beşer seviyelidir: Altyapı Akademisi (2–6 yer), Antrenman Düzeni (yeni eğitimde %5–25 süre azaltımı), Yetiştirici Antrenör (yeni mezunun ana yönüne +2–10). Eski profesyonel kartlar aynı etkilerle Önceki aşama çekmecesindedir. Kartlar ortak sıcak krem/adaçayı malzemesini ve mevcut blok anatomisini korur; reddedilmiş kart yığma efekti yok.

Kulübün bütçe/AP kartlarının hemen üstünde **Sezon planı** kısa girişi vardır; yalnız 1. Lig'de görünür. Standart GameUI.selection içinde tek çalışma seçilir: AP, bütçe veya gerçek akademi öğrencisine sınırlı eğitim desteği. Sezon ritmi I–V gerçek tamamlanmış çalışmaları ve yeni ödül katsayısını gösterir; akademi kapasitesi gibi davranmaz. Akademinin girişi hâlâ yalnız Oyuncu Merkezi içindedir. Native salon açısı, karakterler, koçlar, driller ve portre sistemi korunur. Mezun dosyasında karttan önce gerçek OVR değişimi ve ana yön artışı görünür.

Yeni renk/karartma/tutorial ailesi veya alt navigasyon yok. 280/320/390/1280 genişlik, kısa ekran ve koyu tema kontrol edildi. Önceki üç aşamanın 9 ekonomi/kayıt ve 441 rakip örneği aynı kaldı. Taslak matematiği, bedeller, 192 hesap sezonu/12 native maç ölçümü ve kalan doğal ekonomi/telefon testleri: [1. Lig taslak notu](docs/FIRST-LEAGUE-DRAFT-2026-11-02.md). Önceki akademi bölümündeki üç seviyeli kapasite ve iki saatlik yeni eğitim tarifi bu aşama için bu notla güncellenmiştir; 2. Lig beta bitişi korunur.


### 1 Kasım 2026 — Maç hareketlerinin sürekliliği

Kusursuz Hücum Okuma'nın blok sonrası 0,3 saniyelik inişi, oyuncunun o sırada ilerleyen canlı konumuna yumuşakça bağlanır; oyuncu eski blok noktasında tutulup süre bitiminde geri sıçratılmaz. Temas noktası ve maç fiziği korunur. Legendary karartması mevcut yavaş çekimin 0,12 saniyelik girişine eşlik eder; Legendary ışığı geciktirilmez. Pancake karartma sınıfı her çizimde kapatılıp açılmaz. Kulübe/libero çizimine de oyuncu kimliği aktarılır; hakemin SVG parçaları maça başlamadan hazırlanır. Böylece kulübedeki görünüm/aksesuarlar korunur ve ilk çizimde eski sprite'a dönüş engellenir. Üretim görsel doğrulaması gerçek TeamView/MatchIntro kadrosu, güncel SVG çizicisi ve forma renkleriyle yapılır; bağımsız mac.html varsayılan kadrosu yalnız teknik teşhis içindir. Ayrıntılar: [Maç izlenebilirlik incelemesi](audits/watchability-2026-11-01.md).

### 1 Kasım 2026 — Legendary koşulları ve temas CD'si

Servis Legendary'leri servis sırası/CD ile seçilir; birden fazlası hazırsa son kullanılan dışındaki tercih edilir. Eksi Tempo'nun manşet sırasında ön hazırlığı hareket sarmalayıcıları arasında korunur; yetişilebilir hızlı pasta Kombine Hücum'dan önce gelir. Blok planındaki diğer uygun oyuncular da Kusursuz Hücum Okuma için değerlendirilir. Tek Elle Pas ulaşılabilir uzanma durumunda, Zor Toplara Pas mevcut uzun yol koşulunda çalışır; kolay pasa Legendary eklenmez. Hayalet Plase karşı blok planı gerektirir. Hazırlık skill'i rezerve eder; CD eylem/temasta başlar, iptal edilen hazırlık CD harcamaz. Eksi Tempo ikilisinin rezervasyonları birlikte yönetilir. Normal pas aldatması aynı pasta yalnız bir kez değerlendirilir. Takımın Kalbi'nin ortak iki ardışık kayıp CD'si ve mevcut görsel aileler korunur. Sayısal koşullar, önce/sonra kullanım ölçümleri ve test kapsamı: [Legendary koşulları incelemesi](audits/legendary-conditions-2026-11-01.md).

### 1 Kasım 2026 — Menü akışı regresyonları

Kapalı Oyuncu Merkezi, kart açma/karşılaştırma durumunda olsa da sayfa akışında görünmez. Medya blok seçimi standart blok seçicisinin ikon, metin sarma ve hizalama kurallarını kullanır. 2. Lig Gelir Merkezi'nin BAL'dan kalan gelir kartları kendi Önceki aşama çekmecesindedir; yalnız mahalle beslenme kartları Performans Merkezi'ne taşınır. Maç bildirimi hem adımlı tutorialı hem basit görünür ipucunu bekler; beklenmedik üst modal eski spotlight tarafından tıklanamaz hale getirilmez. Eksi Tempo yalnız yetişilebilir yakın hücumda devreye girer; uzak hücumcu için normal pas/CD korunur. Kamp dönüşünde yeni normal yetenek adı da yıldız ekranında Kazanıldı olarak görünür; normal yeteneğe zorunlu Legendary açılışı eklenmez. Detaylı yeniden oluşturma, test ve görsel kanıtlar: [1 Kasım hata taraması](audits/debug-2026-11-01.md).

Son inceleme ve tutarlılık düzeltmeleri: 24 Ekim 2026. Bu dosya, kullanıcının tekrar tekrar tarif etmek zorunda kalmaması için oluşturuldu.

Güncel yıldız/yetenek dengesi: [docs/SKILL-PROGRESSION-DRAFT.md](docs/SKILL-PROGRESSION-DRAFT.md). 26 Ekim taslağındaki akademi mezuniyeti ve altı yuva kuralları, geçmiş kayıtların eski doğrudan elit mezuniyeti tarifinin yerini alır.

## Bu dosyanın anlamı

- Kullanıcının açıkça istediği davranışlar aşağıdaki **korunacak kararlar** bölümündedir.
- **Kodda gözlenen** bilgi, tasarım onayı anlamına gelmez. Mevcut tutarsızlığı yeni ekranlara örnek alma.
- **Tutarsızlık kaydı** durum ve kanıt içerir. “Giderildi” kaydı yalnız uygulama ve kontrol tamamlandıysa kullanılır.
- Bir hatayı düzeltirken bileşenin düzenini, boyunu, animasyonunu veya temasını kendiliğinden yeniden tasarlama. Önce aynı bileşenin diğer kullanımını bul.
- Yeni bir varyant yalnız farklı anlam/durum taşıyorsa oluşturulur. Aynı işlevi gören iki özellik farklı birer tasarım sistemi kurmaz.
- Kullanıcının sonraki talimatı bu dosyadan üstündür. Değişen kararı bu dosyada güncelle; eskiyle çelişen bir madde ekleyerek bırakma.

## Korunacak kararlar

1. Oyun sakin, sıcak, okunabilir, mobil ölçülerinde bir idle voleybol oyunu. Gelişim görünmeli; ekranda kalabalık ve aşırı efekt oluşmamalı.
2. Mobilde onaylanan görünüm masaüstünde genişletilip başka bir tasarıma dönüştürülmemeli. Özellikle saha/müzik seçicileri birebir aynı ölçü ve düzende olmalı.
3. Kullanıcının yaptığı karakter portrelerini ve kırpma sistemini koru. Görsel sorunu düzeltmek için portreyi yeniden çizme veya farklı bir temsil koyma.
4. Normal oyuncu kartı artık onaylanan siyah grafit görünümünü kullanır: mat kömür başlık/OVR ve ince grafit kenar; iç yüzey sıcak kırık beyaz, isim alanı açık taş rengi ve yazısı koyu mavimsi yeşildir. Düğmeler açık taş/adaçayı tonlarında; geniş koyu isim alanı ve soğuk gri gövde kullanılmaz. Normal kartlarda gelişim seviyesinin eski sarı çift iç çerçevesi gösterilmez; grafit kenar korunur. Takım ve transfer kartları aynı renk ailesindedir; koyu temada iç yüzey koyu grafittir. Portre kırpması ve kart anatomisi korunur. Üç yıldız altı kamp adımıyla tamamlanır. Kamp toplamı 6/12/18 olduğunda kart siyah → gümüş → altın → mor kademesine geçer ve yerel yıldızlar sıfırlanır; yıldız rengi kartın kademesine uyar. Kamp toplamı ve stat kazanımları sıfırlanmaz. Son mor kademede altı adım tamamlanınca yıldızlar dolu kalır. Gerçek elit oyuncu mor başlar; renk kademesi tek başına elit yeteneği vermez. Elit kart aynı anatomiyi kullanır; mor çerçeve ve mora çalan iç renkler, portrede beyaza yakın zemin. Ayrı “Elit oyuncu” etiketi yok.
5. Tutorial görülünce tekrar otomatik gösterilmez. “Anladım”a basılmamış olması yeniden gösterme sebebi değildir. Kullanıcının bilerek açtığı tekrar inceleme ayrı durumdur.
6. Tutorialın rengi, kutusu, karartması, hedef vurgusu ve düğme düzeni yeni özellik başına değiştirilmez. Yerleşim hedefe göre değişebilir; görsel aile değişmez.
7. Küçük modal açıkken arka plan kararır ve arka sayfa kaymaz. Modal/tour kapandığında karartma ve kaydırma kilidi kalmaz. Normal menü gezinmesinde kalıcı karartma yok.
8. Maç anonsu tek yüzeydir. Portre/oyuncu ve yetenek/sayı sebebi aynı satırdadır. Yetenekleri ayrı aşağıdaki satıra taşıma.
9. Maç anonsunun içeriği değişince saha ve skor kartının ölçüleri oynamaz. Portre aynı kutuda kalır; takım hatasında oyuncu yerine takım arması kullanılabilir; boşsa harfli sahte portre gösterilmez.
10. Kendi ekseninde aşağı dönüş **SAYI! kutlamasından sayı sebebine geçişte** kullanılır. Normal yetenek kullanımına eklenmez. Sebep kaybolunca yeniden açılış oynatılmaz.
11. Saha ve müzik profilin içinde uzun listeler halinde durmaz. “Saha seç” / “Sayı müziği seç” düğmeleri aynı ailede ayrı seçici açar.
12. Saha iki yarıda oyunculara dönük arma kullanır. Armalı/armasız ayrıca seçilir. Ev sahibi saha kimliğini belirler. Rakip kulüplerin bir bölümünde de kalıcı arma kullanılır; yalnız İstanbul'a özel değildir.
13. Beyaz tahtada doodle olabilir; kara tahtada doodle yok. Doodlelar boşluklara dağıtılır, yazıya/portreye girmez. Rakip portresi sağ üstte bantla iliştirilmiş fotoğraf gibi; altında güçlü yönünü anlatan lakap olabilir.
14. Tüp/akış geliştirmeleri mevcut oyunun sıcak temasına oturur. Kullanıcının el talimatı fark edilir; medya dalgası sadece mavi medya tüpünden gider. Tüm departmanı düz maviye boyama.
15. Alternatif tasarımlar `player-card-design-lab-v3.html` içindedir. Alternatif üretmek, üretimde hepsini uygulamak veya seçilmiş saymak değildir.
16. 1. Lig akademisi mevcut native antrenman salonunu merkez alır. Yeni alt navigasyon yok; Takım ekranındaki Oyuncu Merkezi ortak giriştir. 1. Lig’den itibaren bu menünün girişinde Akademi düğmesi bulunur; Takım/Kulüp ekranında ayrı akademi kısayolu yoktur. Kurulum aynı Akademi düğmesinden yapılır. Portre şeridinden seçilen tek gencin durumu/kararı gösterilir. Deneme kontrolleri üretim menüsüne taşınmaz.
17. Genç transfer kararında iki eylem (“A takıma transfer et”, “Akademiye transfer et”) ortak seçicinin sabit alt alanında görünür. Bedel, süre, garanti gelişim ve elit ihtimali iç kaydırma alanının başındadır; gerçek oyuncu kartı aynı anatomiyi korur. Küçük ekranda eylemler kartın altında kaybolmaz.
18. Akademi mezunu aynı isim/portreyle gelir. Yeni taslakta siyah/gümüş/altın sonuçlar vardır; sırasıyla en az 0/6/12 kamp karşılığı taşır. Yeni mezun doğrudan mor elit olmaz. Kazanılmış eski elit kartlar korunur. Her mezun seçtiği normal yeteneği ve Legendary çalışma yolunu korur; altın mezunun ikinci Legendary hazırlığı hazırdır. Mor kademe kamplarla, signature ise 6. aşama için ayrı kayıt/kapıyla ele alınır. Renk kademesi tek başına elit kimliği vermez.
19. Akademide yön, normal yetenek ve Legendary yolu kararları gencin gerçek portresiyle küçük konuşma penceresinde sunulur. Genç birinci ağızdan “Hocam, hangi yönümü geliştireyim?” / “Hocam, bugün hangi yeteneği çalışayım?” diye sorar. Seçim kaydolunca kısa yanıt verir, yumuşakça kapanır. Aynı menü ziyaretinde en fazla bir otomatik konuşma; diğer gençler portrelerindeki konuşma işaretinden açılır. Kapatılan soru aynı genç/aşama için otomatik tekrarlanmaz; manuel tekrar mümkündür. Eğitim beklemez.
20. As / Yedek switch 1. Lig'de (aşama 4) açılır; öncesinde yalnız as slotları vardır. As görünümü mevcut ilk altı/libero slotlarını, Yedek görünümü her rol için bir yer gösterir; 1. Lig’de pasör girişte, diğerleri sırasıyla 2/5/8/11. maç tamamlanınca açılır. Eski atanmış yerler korunur ve açılmış yer tekrar kilitlenmez. Alternatif oyuncular iki görünümün altında aynı sayfada kaydırılarak görülür; iki kadroya atanmamış oyuncuları içerir. Aynı oyuncu iki yerde bulunamaz. Aynı rolde as/yedek ataması takas yapar; boşaltılan oyuncu alternatiflere döner. Kayıt mevcut team-v1 içinde reserves alanıyla korunur, eski kayıtlar boş yedekle açılır. Switch tek başına kadroyu değiştirmez. Otomatik maç rotasyonu bu kapsamda değildir.
21. Kart tasarım laboratuvarında üst sırada son istek doğrultusunda dört materyal alternatifi bulunur: siyah grafit → gümüş → altın → mor elit. Gümüş ve altın isim alanlarında hafif sabit metalik geçiş vardır; gümüş isim yazısı koyudur. Başlık, OVR, isim alanı ve transfer düğmesi tok renktir; gümüş dışındaki isim yazıları krem, iç yüzey aynı rengin açık tonudur. Çerçeve ve alt gölge kimliği tamamlar; neon ve sürekli parlama yoktur. Alt sıra potansiyelli gençler güncel sıcak normal karta uyarlanmıştır: ortak kırık beyaz gövde, açık taş isim alanı, açık düğmeler. Potansiyeller artık turuncu başlık/OVR, sıcak kırık beyaz gövde, açık taş isim alanı ve turuncu kenar taşır; eski yeşil/bakır/petrol/kiremit aileleri kullanılmaz. Renk ince kenarda, isim alanının sol çizgisinde ve açık zeminli Potansiyel ??? vurgusunda kullanılır. Geniş dolu renkli isim alanları ve düğmeler kaldırılmıştır. Soldaki normal referans ve üst sıranın siyah kartı güncel üretim görünümünü yansıtır. Mor elit görünümü kullanılmaz. Potansiyel adaylarında OVR, özellik değerleri, seviye/sınır, yıldızlar, yetenekler ve fiziksel bilgiler ?? olarak gösterilir. Kimlik/portre, rol, ülke ve gerçek transfer bedeli korunur. OVR artış/düşüş işareti yerine ikinci vector_blackIcons dosyasından çıkarılmış üç diamond ikonu vardır: 1 dolu Umut verici (%15), 2 dolu Yüksek potansiyel (%25), 3 dolu Olağanüstü potansiyel (%40). Boş elmaslar ince outline kullanır. Bu değer gerçek akademi elit ihtimalidir; garanti değildir. Karşılaştırma ekranı gizli değerleri açmaz. Sıralama yalnız tasarım önerisidir; yeni oyun ilerleme kuralları eklemez. Karakter .86 ölçekle 8px aşağı alınır; üretim portre kırpması değişmez.

### Potansiyelli genç kartı alternatifleri

Dosya player-card-design-lab-v3.html#elite-design-lab. Statik card-design-preview.html, scripts/game/card-lab-template.js ve özgün native portre SVG kullanılır; oyun motoru, ses, kayıt denetleyicisi yüklenmez. Alt seçenekler Filiz / Keşif / Ufuk / Kıvılcım; normal sarı referans seçilemez. Seçim yalnız laboratuvar satırına yansır. Gerçek potansiyel adayları da PlayerCardPresentation ile maskelenir; oyuncunun gerçek verileri ve hesaplamaları değiştirilmez. Genç kartının notu Potansiyelli genç · ?? der. Flow ve akademi laboratuvarlarında gömülü çalışan oyun kopyaları kaldırılmıştır; canlı denemeler yalnız ayrı açma bağlantısıyla başlatılır. Kontrol tests/test-elite-design-lab.cjs; görseller audits/card-progression-series.png, elite-card-alternatives.png ve potential-cards-mobile.png.

### As / Yedek görünüm geçişi — 25 Ekim

Kaynak scripts/game/team.js ve styles/ui/player-club-card.css. Başlık / switch / sayaç üç sütundadır; 320px'te üst üste binmez. Switch role=switch ve aria-checked kullanır, Space/Enter ile çalışır. Mevcut teal başlık içinde krem hareketli seçim yüzeyi vardır; karanlık tema ve reduced-motion desteklenir. As ve yedek slotları aynı anda gösterilmez; Alternatif oyuncular listesi her zaman seçili slotların altında görünür. Beş yedek rol slotu ilk açılışta boştur. Görünüm değişimi, yükseltme/render sonrasında korunur; ilk açılış As'tır. hidden kuralı mevcut !important grid kuralından güçlü olmalıdır.

Kontrol: tests/test-roster-switch.cjs (1. Lig kilidi, beş rol slotu, atama, as/yedek takası, maç öncesi takas, benzersizlik, kaydı yeniden yükleme, alternatiflere çıkarma, oyuncuya yönlendirme, 320/390/1440 ve karanlık tema). Görseller audits/roster-switch-starters.png, roster-switch-reserves.png ve roster-switch-dark.png.

### Akademide konuşarak yönlendirme — 25 Ekim

scripts/game/academy-career.js/css içindeki academyConversation mevcut GameUI.selection ailesinin küçük, içeriğine göre boylanan varyantıdır: en çok 348px, mobil/masaüstünde aynı genişlik; aynı kâğıt, kapatma, modal arka planı ve kaydırma kilidi. Yeni tutorial kabuğu değildir. Ortak rehberin veya oyuncu dosyasının üzerine otomatik konuşma bindirilmez.

Üstte gerçek portre, isim ve pozisyon; altında kısa soru ve iki seçenek. Elit potansiyeli ikincil açıklamadır. Ana akademi ekranında uzun seçim listesi yerine mevcut çalışma özeti ve konuşma düğmesi vardır. Diğer gençlerin portrelerinde “…” konuşma işareti bulunur. Normal seçilmiş seçenek aynı yeşil sınırı kullanır; yeni renk ailesi eklenmez.

Son portre revizyonu: Konuşmanın üst kısmında 118×140px gerçek, şeffaf portre ve yanında kimlik bulunur. Arkasında aynı native antrenman sahnesinden alınan tek kare 3px blur ile yer alır; kâğıt geçişi yazıyı okunabilir tutar. İkinci renderer/iframe açılmaz. Kare yalnız konuşma açılışında ve ilk native hazır bildiriminde istenir; sürekli görüntü aktarımı yoktur. Parent/iframe mesajlarında kaynak ve istek kimliği doğrulanır. Küçük/yatay ekranda içerik ortak modal içinde kayar.

Görüldü bilgisi idle-spiker-academy-conversations-v1 içinde genç kimliği/aşama olarak gösterim sırasında saklanır. Kapatma karar vermek değildir; yön/yetenek kaydı yalnız başarılı seçim işleminden gelir. Başarılı yanıtta “Tamam hocam, buna çalışacağım!” yaklaşık 1,1 saniye görünür, pencere kısa hareketle kapanır. Azaltılmış harekette geçiş hareketi kaldırılır. Aynı anda bekleyen diğer soru kendiliğinden zincirlenmez. Konuşma açıkken native salon durur; kapandığında görünürse devam eder.

Kontrol: tests/test-academy-conversation.cjs (görülme/yenileme, manuel açma, aynı anda iki genç, süre aşımı, eğitim saatinin korunması, 320/390/1440 ve yatay görünüm, karanlık tema ve modal temizliği). Görseller: audits/academy-conversation-direction.png, academy-conversation-skill.png, academy-conversation-reply.png, academy-conversation-dark.png.

### 25 Ekim — 1. Lig ve akademi ilk taslağı

Kaynaklar: scripts/game/first-league.js, scripts/game/academy-career-rules.js, scripts/game/academy-career.js/css. 1. Lig geçişi GameUI.stage ve CardMotion.handoff kullanır; yeni tanıtım/karartma ailesi yoktur. Akademi, transfer kararı ve mezuniyet GameUI.selection içindedir; modal arka planı ve kaydırma kilidi ortak sistemden gelir. İlk açılış rehberi GuidedTutorial / academy-unlock kimliğiyle bir kez gösterilir.

Canlı salon mac.html?academyTraining=1 üzerinden gerçek native karakterleri kullanır. İlk açılışta yüklenir; kapalıyken/arka sekmede çalışmaz. Üretimde lab bütçesi, hızlandırma düğmeleri veya ayrı test kadrosu yoktur. Eğitim gerçek zamanlı kayıttan hesaplanır; ekranda bekleme gerektirmez.

Kulüpteki kısa akademi girişi talimat hattının hemen üstünde normal ekran genişliğindedir. Yatay kaydırılan workflow içine tam genişlikte panel koyma: düğmeyi ekran dışına taşır ve tüplerin arasını keser. Performans Merkezi içindeki kurulum/yükseltme bloğu mevcut blok ailesini kullanır.

Mezuniyet kartı kısa belirme hareketi kullanır; reduced-motion halinde hareket kaldırılır. Salon içindeki kapsamlı mezuniyet kutlaması bu ilk taslakta henüz yoktur. Ekonomi, süreler ve elit ihtimali prototip değerleridir; görsel kararlarla kesin dengeyi birbirine karıştırma.

Görsel kanıtlar: audits/first-league-transfer-choice.png, first-league-academy-training.png, first-league-academy-direction.png, first-league-academy-skill.png, first-league-academy-elite.png. Kontrol: tests/test-first-league-academy.cjs ve tests/test-first-league-academy-browser.cjs.

## Tema kaynakları ve bileşen anatomisi

### TeamSong kataloğu — 25 Ekim ekleri

scripts/game/point-music-data.js içinde Kâtibim, Taiko ve Bizet · Carmen Uvertürü eklendi. Üçü ilk sayı müziği ödülüyle (1000 takipçi) açılır; mevcut Beethoven 5000 koşulunu korur. Profilde mevcut ayrı sayı müziği seçicisi ve en fazla iki seçim kullanılır. Dinlemede normal dosya, maçta aynı parçanın Reverbed dosyası çalar. OST/teamsong içindeki dosya adları birebir eşlenir; normal/reverb ayrı seçenek gibi listelenmez. Kontrol tests/test-new-teamsongs.cjs; görsel audits/teamsong-new-tracks.png.

Ortak bileşen tokenlarının kaynağı `styles/game/ui-components.css`, davranış/kabuk fabrikasının kaynağı `scripts/game/ui-components.js`tir. Tutorial, aşama bildirimi, seçici, modal arka planı ve açık/koyu varyantları buradan beslenir. Oyuncu kartı, medya bloğu ve maç gibi anlamlı aileler kendi dosyalarını korur. Son CSS sırasını ve gerçek hesaplanmış stili kontrol et; ilk gördüğün renk güncel referans olmayabilir.

| Alan | Gerçek kaynaklar | Korunacak aile |
| --- | --- | --- |
| Kulüp kabuğu, kaynaklar, kartlar | `styles/game/menu.css`, `styles/game/menu-game.css`, `styles/game/bal-stage.css`, `styles/game/theme.css` | Krem kâğıt yüzeyler, yumuşak yeşil/teal yazı, sıcak altın eylemler, yuvarlak köşe, kısa alt gölge |
| Ortak eylemler | `.team-action`, `.team-secondary`, `.close-dialog`; `styles/game/team.css`, `styles/game/theme.css` | Yeni düğme stili üretmeden mevcut eylem hiyerarşisini kullan |
| Oyuncu/transfer kartı | `styles/ui/player-club-card.css`, `styles/ui/transfer-center.css`, `styles/game/team.css` | Pozisyon/numara başlık, portre/OVR/yıldız, isim, gelişim, özellikler; elit aynı sıra |
| Rehber | `scripts/game/onboarding.js`, `styles/game/menu-game.css`, `styles/game/ui-components.css` | Hedefe bağlı tek ipucu kutusu + kesikli değil, hedefi açık bırakan spotlight |
| Profil ve seçiciler | `scripts/game/player-profile.js`, `styles/game/player-profile.css`, `scripts/game/court-picker.js`, `scripts/game/ui-components.js/css` | Profilde kısa giriş, ayrı modalda seçim; aynı başlık/kapat/iç kaydırma/alt eylem düzeni |
| Tahtalar | `scripts/game/blackboard.js`, `scripts/game/board-presentation.js/css`, `scripts/game/board-doodles.js/css` | Aynı öneri anatomisi; kara ve beyaz yüzey anlamlı varyant |
| Akış | `scripts/game/flow-lanes.js/css`, `styles/game/flow-effects.css`, `styles/game/flow-media-theme.css` | Atölye kablosu; altın normal, mavi medya; kaynak başlığı ve blok tepkisi uyumlu |
| Maç | `mac.html`, `styles/game/match-mobile.css`, `styles/game/match-announcement.css`, `scripts/game/match-presentation.js`, `scripts/game/match-server.js` | Maç teması kendine ait fakat aynı sıcak kâğıt dili; anons düzeltmesi saha ölçüsünü değiştirmez |
| Saha çizimi | `scripts/game/match-court-surface.js`, `scripts/game/social-journey-rules.js` | Oyun ve seçici aynı çizim işlevlerini kullanır |
| Aşama geçişi | `scripts/game/bal-stage.js/css`, `scripts/game/bal-visual.js`, `scripts/game/division-three.js/css`, `scripts/game/card-motion.js` | Mevcut kulübün yerinde dönüşmesi; ortak `GameUI.stage` üst paneli |

### Kodda gözlenen renkler

Bunlar yeni bir palet önerisi değil, mevcut referanslardır:

- Seçici kâğıdı `#f9f5e6`, yazı `#466b70`, sınır `#fff9e7`, önizleme yüzeyi `#e9eddd`.
- Ortak tutorial kutusu `#fff7dd`, yazı `#665437`, sınır `#e4cd96`; gölge `#516b7926`.
- Tutorial spotlight `rgb(17 29 38 / 68%)`.
- Normal modal arka planı `rgb(24 43 41 / 60%)`, 2px arka plan blur'u. Karanlık tema aynı bileşenin `--ui-backdrop` tokenını kullanır.
- Maç kâğıdı `#fff7e5`, ana yazı ailesi `#426b72` çevresinde.
- Karanlık tema ana aile `#192d31`, `#293d3b`, yazı `#e1e8d7`; ortak seçiciler ve tanıtımlar aynı `--ui-paper`, `--ui-ink`, `--ui-muted` ailesini kullanır. Medya/elit gibi anlamlı renk varyantları ayrı kalır.
- Mavi medya bloğu kendi okunabilir başlık/metin/kilitli panel/düğme/seviye noktası paletini `styles/game/flow-media-theme.css`ten alır. Yalnız arka planı maviye çevirmek eksiktir.

## Tutorial: tek davranış, bilinen istisnalar

### Mahalle başlangıç konuşması — 28 Ekim

İlk profil kaydedilince profil özeti yeniden açılmaz; pencere doğrudan kapanır ve tutorial tercihi sorulur. Yalnız yeni Mahalle başlangıcında “Evet, göster” seçilince `#clubIntroduction` açılır. Mevcut `GameUI.selection` altyapısının visual novel sahneleme varyantı kullanılır: büyük ve çerçevesiz karakter, altında isim etiketli diyalog kâğıdı, sağ üstte kapatma, altta adım sayısı ve Devam; son replikte Başlayalım. Üç kısa replik kulübe hoş geldin, dört maç geride olma ve ilk dörtte bitirmenin kariyer fırsatlarını anlatır. Bu diyalog lig takvimini/puanlarını değiştirmez.

Kulüp sorumlusu mevcut `TeamAppearance` renderer’ıyla sabit seed’den üretilir; oyuncunun avatarı veya yeni bir çizim değildir. Karakter konuşma kutusunun üzerinde solda yalnız üst vücut görünür: 210px görsel alanı, viewporta göre 120–190px yükseklik. Konuşmaya özel upperBody seçeneği 70 75 460 390 viewBox kullanır; kart portrelerinin kırpması değişmez. Alt kesim 12px öne gelen diyalog kâğıdının arkasında kalır; konuşma hareketinde kesik gövde kenarı açığa çıkmaz. Üst çerçevesi olmayan alt yarım çerçeveli gözlük ve sağ yanakta tek küçük ben vardır. Saç sıcak kahverengi, üst adaçayı, pantolon krem, ayakkabı koyu petrol tonudur. Portre kartı veya arkasında dolu dikdörtgen panel yoktur; yalnız replik/alt düğme yüzeyi tutorialın `--ui-tutorial`, yazı ve sınır tokenlarını kullanır. Konuşmacı etiketi bu kutunun üst kenarına oturur. Mobil ve masaüstünde pencere en çok 366px, `height:fit-content`; tam boy boş menüye dönüşmez. 450px altı yükseklikte üst vücut alanı 100px olur. Konuşma dikey ortalanmaz: alt menünün 16px üzerinde alta yaslanır; güvenli alt alan ve uygulama viewport farkı hesaba katılır. 450px altı yükseklikte sığması için güvenli alt kenardan 12px boşluk bırakır. Gerekirse yalnız içerik kayar, alt düğme ve kapatma görünür kalır. Koyu temanın genel `:is(dialog,#...)` kuralları şeffaf kabuğu tekrar doldurmamalıdır; bu ayrıca test edilir.

Konuşma açıkken normal tutorial gizlidir. Tamamlanınca, × veya Escape ile kapatılınca normal ilk talimat adımı devam eder. Göründüğü anda `club-introduction` onboarding kaydı tutulur; ilk replikte yenilemek bile yeniden konuşma çıkarmaz. “Doğrudan oyna”, mevcut ilerleyiş, sonraki ligler ve manuel özellik rehberleri bu konuşmayı açmaz. Yeni kayıt ve açık sıfırlama yeniden başlangıç sayılır. Test: `tests/test-club-introduction.cjs` gerçek profil oluşturma/evet/hayır, üç replik, normal tutoriala dönüş, yarıda yenileme, Escape ve 10 tema/viewport kombinasyonunu denetler. Görseller `audits/club-introduction-{light,dark,small}.png`; gerçek görsel incelemede içeriğe göre boylanma kontrol edilmiştir.

### Ortak sistemin bugünkü işleyişi

- Sahibi `scripts/game/onboarding.js`, API `GuidedTutorial`.
- Görünür yüzey `#learningHint`, karartma `#learningSpotlight`, hedef sınıfı `.learning-focus`.
- Kutunun başlangıç CSS'i 280px genişlik, en çok `100vw - 20px`, 11px/13px iç boşluk, 12px köşe, 12px metin / 1.5 satır oranı. Dosyada ek kurallar bulunduğundan son hesaplanan stili kontrol et.
- Hedefin görünen/kırpılan bölgesi hesaplanır; ipucu nav, ekran kenarı ve eylem düğmesinden kaçınır. Hedef kapalı/başka menüdeyse havada işaretçi bırakılmaz.
- Modal içindeki hedef için ipucu ve spotlight o modalın içine taşınır. Top-layer yerine sadece z-index artırmak çözüm değildir.
- Bilgilendirme adımı: “Devam” / son adım “Anladım”. Eylem adımı: hedefi kullanarak ilerler; erteleme eylemi farklı metin taşıyabilir. Bunlar yeni kutu tasarımı değil, aynı bileşenin durumlarıdır.
- Kalıcılık: `idle-spiker-onboarding-v1`, `idle-spiker-guides-v2`, `idle-spiker-tutorial-seen-v1`. Görülen adım/tur gösterim sırasında işaretlenir; geçiş veya menü değişimi bu bilgiyi sıfırlamamalı.
- Manuel tekrar: `scripts/game/tutorial-review.js`; otomatik ilk-görüş davranışıyla karıştırma.
- Kamp giriş yönlendirmesi de `GuidedTutorial` kullanıyor (`camp-intro`); eski `idle-spiker-camp-tour-v1` anahtarı ayrıca mevcut.

### Profil ödülleri de ortak rehberi kullanır

İlk saha ve sayı müziği ödülleri artık ayrı dialog açmaz. `GuidedTutorial`, profil düğmesini aynı ipucu/spotlight ile gösterir ve ilgili seçiciye nasıl ulaşılacağını anlatır. Tur kimlikleri `profile-reward-court` ve `profile-reward-music`tir. Profil düğmesine dokunmak veya Anladım ile kapatmak mümkündür.

Eski `idle-spiker-profile-reward-help-v1` görüldü kayıtları korunur. Daha önce ayrı tanıtımı gören oyuncuya yeni biçimde tekrar gösterilmez. Ayrı `#profileUnlockHelp` kaldırıldı; yeni özelliklerde kopyalanacak alternatif tutorial kabuğu yok.

## Aşama geçişleri: ortak görünüm

Her iki geçiş de `GameUI.stage` kullanır. Görsel kaynak `styles/game/ui-components.css` içindeki `.stage-transition-banner`dır. Başlık, açıklama ve “Animasyonu geç” aynı anatomidedir; konum fixed, üst 12px, ortalı, en çok 440px, köşe 17px. Eski `.bal-live-banner` / `.division-banner` sınıfları tanıma/test için durur; ayrı görsel kuralları yoktur.

1→2, `BalVisual.play` ile; 2→3, aynı `CardMotion` kart toplama/yenileme ailesiyle kendi departman adımlarını yürütür. İçerik ve departman sırası lige göre farklıdır, bildirim görünüşü değildir. İki geçişte de atlama, kayıt işlemini atlamaz. İkinci geçişte çalışan animasyonlar bitirilip kalan adımlar hızlandırılır.

Kulüp yerinde dönüşür; ilgili departmana kontrollü odaklanılır; kart kimliği kaybolmaz; keskin reload olmaz; kayıt geçişi güvenli yapılır; reduced-motion desteklenir; bitince geçici yüzeyler temizlenir. Üretim geçişini yalnız test düğmesinin görünüşüne bakarak doğrulama.

## Animasyonun hangi olaya ait olduğu

| Olay | Kullanılacak hareket / kısıt |
| --- | --- |
| Aşama dönüşümü | Mevcut kartlar departmana toplanır, yerinde içerik değişir; `CardMotion` ailesi |
| Kart içeriği değişmesi | `CardMotion.reveal`; eski yüz yukarı, yeni yüz aşağıdan, ölçü kontrollü |
| Yeni özellik vurgusu | Mevcut tutorial/odak ailesi; her seferinde yeni pencere/karartma uydurma |
| Maç tanıtımı | Gerçek kadro/saha tanıtım sırasında yüklenir, simülasyon bekler; tanıtım sonu hazır maç başlar |
| Sayı kazanılması | Mevcut skor sayfası dönüşü; tek kutlama, tekrar açılış yok |
| SAYI! → sayı sebebi | Anons yüzeyi merkez ekseninde aşağıya 180° döner; `turnPointExplanation`, `.notice-turn-leaf`, ön/arka yüz |
| Normal yetenek kullanımı | Aynı satırda bilgi değişir; sayı-sebebi dönüşü burada kullanılmaz |
| Sayı sebebi sona ermesi | Normal anonsa döner; ikinci bir açılış/dönüş tetiklenmez |
| Saha/müzik seçimi | Ayrı native dialog, otomatik kayıt, Tamam/×/Escape ile profile dönüş |

Ortak hareket kaynağı `scripts/game/card-motion.js`: ease `cubic-bezier(.22,1,.36,1)`, kart toplama ease `cubic-bezier(.45,0,.2,1)`. Her hareketi tek süreye zorlamak yerine olayın anlamını koru. Reduced-motion açıldığında işlem/kayıt/temizleme devam eder, uzun hareket kaldırılır.

## Maç anonsu sözleşmesi

- `#serveTeam` tek canlı anons; dönüşteki kopyalar aynı CSS'i kullanır ve ID taşımaz.
- Geometri tek sahibi `styles/game/match-announcement.css` ve `--announcement-height:62px`tir. Canlı şerit, portreler ve dönüş kopyaları aynı tanımı kullanır. Önceden anons henüz kurulmamışken eski 66px alt sınırı etkiliydi; bu başlangıç/kopya çakışması temizlendi. İçerik/sayı durumu saha konumunu değiştirmez.
- Normal portre 38×38px; dar yatay görünümde 28×32px. Oyuncu görseli cover, takım arması contain + 4px iç boşluk.
- Yetenek varken aynı satır: portre / oyuncu bilgisi / yetenek-sebep / forma numarası. Yoksa portre / oyuncu / numara. Boş alt satır yok.
- Uzun isim tek satır kısalabilir; tam metin DOM/erişilebilir açıklamada tutulur. Yetenek en fazla üç kısa satır, ayrı aşağı şeride dönüşmez.
- Portre önceden decode edilir; eski portre/forma/harf geçici olarak sızmaz. Kopya ve canlı kutu aynı ölçüdedir.
- Sayı sebebi dönüşünün sahibi `scripts/game/match-server.js`; CSS-only yeni döndürme ekleyerek farklı olaylara yayma.
- Animasyon cleanup: sonraki sayı, reset, süre sonu ve animasyon sonu geçici yaprakları temizler. `transform` ile hareket eden ölçüyü kalıcı kutu boyutu sanma.
- Yakın geçmişte reddedilen denemeler: yeteneği ikinci satıra taşımak; sonra boş alt satırı yalnız ortalamayla örtmek; normal yeteneğe dönüş eklemek. Bunları “eski iyi tasarım” diye geri getirme.

## Maç içi AP baloncukları — ilk deneme

Kaynaklar: `scripts/game/match-ap-bubbles.js/css`; galibiyet ödülü önizlemesi `scripts/game/match-gateway.js` içinden `matchInfo.victoryAP` ile gelir.

- Mevcut AP ekonomisini değiştirmez. AP yalnız mevcut maç sonuç/kayıt sistemiyle verilir; efekt storage'a yazmaz veya yeni ödül istemez.
- **Galibiyet AP** sayacı sürekli görünmez. Pozitif AP baloncuğu tetiklenince köşeye yukarıdan girer; otomatik toplama bittikten yaklaşık 3 aktif saniye sonra kaybolur. Yeni kazanım süreyi yeniler; duraklatma/arka sekmede süre bekler. Galibiyet koşulunu gizleyip, henüz kesinleşmemiş ödülü kesin kazanç gibi sunma.
- Bizim kazandığımız sayıda, maç ödülünün beşte biri kadar görsel baloncuk sahanın sağ kenarında belirir ve sayaca süzülür. Görsel toplam ödül tavanını aşmaz; uzatmada ek ödül üretmez.
- Başarılı sayının öncesinde bizim legendary kullanımımız varsa baloncuğun çevresinde takım renginde hafif vurgu olur. Her skill kullanımında ek AP veya yeni baloncuk yok.
- Normal AP baloncuğu 2,2 saniye sürer; önce belirgin kalır, sonra sayaca süzülür. Uçuşun tamamına hızlı ease-out uygulayıp görünür beklemeyi kısaltma.
- Aynı anda en çok iki baloncuk. Efekt tıklama istemez, işaretçi yakalamaz, saha/scoreboard ölçüsünü değiştirmez. Krem/altın yüzey, sakin teal yazı; anonsla yarışan büyük mesaj yok.
- Duraklatma/arka sekmede hareket bekler. Azaltılmış harekette uçuş yerine kısa belirme/sönme kullanılır. Maçı atla ve reset efektleri temizler.
- Maç sonunda gerçek ödül cevabı geçerlidir; yenilgide 0 AP olabilir. Sonuç ekranındaki mevcut AP hücresi “Maçtan kazanılan AP” der; ayrı mükerrer ödül kartı eklenmez.
- Görsel referans: `audits/match-ap-bubbles-mobile.png`. Kontrol: `tests/test-match-ap-bubbles.cjs` (otomatik toplama, pause/resume, legendary, kaynak değişmemesi, yenilgi tutarı ve saha sabitliği).

## Paylaşım → takipçi sayacı

Kaynaklar: `scripts/game/social-studio.js`, `scripts/game/social-follower-counter.js/css`.

- Başarılı ve kaydı tamamlanmış yayın, post kimliği/olay kimliği, kazanılan takipçi ve gerçek toplamla `spiker-social-published` olayı üretir.
- Gerçek takipçi ödülü mevcut paylaşım işlemiyle hemen kaydolur. Uçuş yalnız görseldir; takipçi/bütçe ödülünü yeniden vermez.
- Paylaşılan posttan, üst sayaçtaki **aynı takipçi simgesi** çıkar. Yeni bir ikon ailesi yok. Yanında küçük +takipçi miktarı olabilir.
- Üst takipçi sayacı, uçuşta olan yayın miktarını geçici olarak görsel toplamdan ayırır; simge ulaştığında artış animasyonu başlar. Düzenli render bu beklemeyi atlamaz.
- Sosyal medya başlığı kaydırırken üstte kalır; hedef sayaç görünürdür. Kaynak post ekran dışındaysa uçuş ekranın post yönündeki görünür kenarından başlar; oyuncunun scroll konumu zorla değiştirilmez.
- En çok üç simge aynı anda uçar; yayın olayı kimliği tekrar edilirse efekt/kazanç çoğalmaz. Kuyruk, hedefe göre işlem görür.
- Menüden ayrılma, pencere boyutu değişimi veya arka sekmeye geçişte geçici simgeler temizlenir, görünüm gerçek toplama eşitlenir. Geri dönünce eski yayın efektleri tekrar oynatılmaz.
- Çevrimdışı/maçta yayınlar normal devam eder; görünmeyen sosyal ekran için uçuş bekletilmez. Reduced-motion seçeneğinde uçuş yok, sayı doğrudan güncellenir.
- Açık/koyu görünüş mevcut sosyal medya değişkenlerinden gelir. Efekt işaretçi/tıklama yakalamaz ve post yerleşimini değiştirmez.
- Görsel: `audits/social-follower-flight-mobile.png`. Kontrol: `tests/test-social-follower-flight.cjs` ve `tests/test-social-match-offline.cjs`.

## Maç saati bildirimi

Kullanıcının 24 Ekim son kararıyla otomatik maç bildirimi geri açıldı. Sahibi `scripts/game/match-arrival.js`, görünüşü `styles/game/menu-game.css` içindeki `#matchArrival`dır; önceki krem/altın, saat simgeli kısa modal ailesi kullanılır.

- Kulüp ekranında maç gerçekten hazır olduğunda bir kez açılır. Başka modal/tutorial, aşama geçişi, açık maç veya arka sekme üstüne binmez.
- “Maça hazırlan” mevcut kadro onay ekranına götürür; “Önce kulübe bak” kapatır. Maçı kendiliğinden başlatmaz.
- Görülmüş maç kimliği `idle-spiker-match-arrival-seen-v1` ile korunur. Aynı maç için gezinme/yenileme sonrasında tekrar gösterilmez; yeni maçın kimliği geldiğinde tekrar açılabilir.
- Kontrol: `tests/test-match-arrival-restored.cjs`; görsel: `audits/match-arrival-restored.png`.

## Legendary sıklığı — oyun içi kullanımlar artırıldı

Kullanıcının 24 Ekim kararı: servis legendary'leri görünürken oyun içi legendary'ler çok seyrek kalıyordu. Eski ayarda servis ilk fırsatı kullanıyor ve ortak 14 saniyelik bekleme ile %10 ikinci legendary şansı, sonraki oyun içi kullanımları bastırıyordu.

Güncel kaynak `scripts/game/match-skills.js` içindeki `legendaryCadence`tır:

| Parametre | Önce | Güncel |
| --- | --- | --- |
| Servis legendary seçim çarpanı | 1,18 | 1,18 |
| Oyun içi legendary seçim çarpanı | 1,18 | 2 |
| Servis legendary beklemesi | 14 sn | 14 sn |
| Legendary servisten sonra oyun içi legendary beklemesi | 14 sn | 2,5 sn |
| Oyun içi legendary'den sonra diğer oyun içi legendary beklemesi | 14 sn | 8 sn |
| Bir rallide ikinci legendary şansı | %10 | %45 |
| Ralli başına üst sınır | 2 | 2 |

İki bekleme ayrı izlenir; oyun içi sıklık artışı servislerin ağırlığını yükseltmez. Genel skill deneme olasılığı, normal skill beklemesi, sahiplik/kamp koşulları, zor top/pozisyon uygunluğu ve tekrarlanan son skill kısıtı korunur. Açılmamış legendary'ler sıklık ayarıyla açılmaz. Animation lab'in özel gösterim oranı ve 2,2 sn beklemesi korunur.

Doğrulama: `tests/test-legendary-cadence.cjs`, gerçek maç motorunda aynı 12 seed'i eski ve yeni ayarla oynatır (24 maç). Legendary'leri açık örnek kadrolarda 107 sayı boyunca oyun içi kullanım **21 → 28** (+%33), servis kullanımı **19 → 19** oldu. Bu örneklem oyuncunun her maçına garanti oran değildir. Ralli başına en çok iki legendary ve kilitli oyuncularda sıfır legendary de kontrol edilir. Rapor: `audits/legendary-cadence-comparison.json`.

## Ev sahibi saha kimliği ve takım tanıtımı

- Rakip sahalarında arma kararı `MatchCourtSurface.teamCrest(name)` ile takım adına bağlı ve sabittir. İstanbul korunur; diğer kulüplerin yaklaşık üçte biri armalı, kalanlar armasızdır. Örneğin mevcut Türkçe adlarda Karadeniz Gücü ve Uludağ Akademi de armalıdır. Her maçta rastgele yeniden seçilmez.
- Her ligde en güçlü üç rakip, maç motorunun pozisyona göre gerçek oyuncu gücü ortalamasıyla belirlenir; lig tablosundaki anlık sıralama kullanılmaz. Bu üç kulübün ev sahibi sahasında takım renklerinden türetilen özel zemin/dış alan tonu ve hafif doku bulunur. Diğer rakipler lig varsayılanını kullanır. Sıralama lig/kimlik bazlıdır; maçtan maça rastgele renk seçilmez. Kaynak `ClubJourney.matchCourt`, çizim varyantları `MatchCourtSurface.featuredCourt`; kontrol `tests/test-featured-courts.cjs`. Gerçek maç aktarımı/profil önceliği ayrıca `tests/test-court-match-integration.cjs` ile denetlenir.
- Kullanıcının son kararı: lig varsayılanları klasik ve şık parke ailesidir; beyaz/mor gibi özel tam zemin renkleri ödül seçimi veya güçlü rakibin özel sahası içindir. Mahallede sade, birleşim çizgileri görünen tahta parke vardır; render edilen hakem ve hakem platformu yoktur. Diğer liglerde hakem korunur. Bu çizim kuralı lig kimliğine bağlıdır; profil sahası seçimi hakemi geri açmaz.
- Varsayılan zemin ve takım renkleri bütün sahalarda devam eder. Biz ev sahibiyken profilin Armalı/Armasız seçimi otomatik kulüp kararının önüne geçer; deplasmanda rakibin saha kimliği kullanılır.
- Takım tanıtımında takım adının altındaki mevcut açıklama satırına **EV SAHİBİ / DEPLASMAN** küçük rozeti eklenir. İki taraf değiştirildiğinde rozet de gerçek fikstüre göre değişir. Bizim takım her zaman ev sahibi varsayılmaz.
- Üst karşılaşma isimleri ev sahibi / deplasman sırasında yazılır. Yeni tanıtım penceresi, portre değişimi veya maçın sahasına etki eden geometri yok.
- Kaynaklar: `scripts/game/match-court-surface.js`, `scripts/game/match-gateway.js`, `scripts/game/match-intro.js`, `styles/game/menu-game.css`. Kontroller: `tests/test-match-venue.cjs`, `tests/test-match-preload.cjs`. Görsel: `audits/match-intro-venue.png`.

## Profil kimlik kartı

- Mevcut gerçek portre ve kırpma kaynağı korunur. Normal kutu 76×90px, dar mobilde 68×81px; çerçeve 1px, köşe 12px. Bronz/gümüş/altın ödül çerçevesi ince sınır rengiyle görünür, kalın bantla değil.
- Kart kremden açık adaçayına yumuşak yüzey, 1px sınır ve 16px köşe kullanır. İçerik tek sıra portre + sol hizalı isim/açıklama/ülke; fazladan simge veya bilgi yok.
- İsim 22px (dar mobil 20px), açıklama 10px; ülke ince sınırla küçük bir satır rozeti, bayrak 18×13px. Uzun isim sarılır, taşmaz.
- Açık/koyu tema birlikte tanımlıdır. Bu değişiklik profil kimliğine özeldir; oyuncu kartları ve maç portreleri aynı ölçülere çevrilmez.
- Kaynak `styles/game/player-profile.css`. Görseller `audits/profile-identity-light.png`, `audits/profile-identity-dark.png`; uzun isim ve 320/390/1440px görünümü kontrol edildi.

## Profil seçicileri sözleşmesi

- Profil yalnız kısa giriş düğmesi ve mevcut seçim özetini gösterir.
- Saha ve müzik modalları: genişlik `min(366px, 100vw - 24px)`, yükseklik `min(776px, 92dvh)`. Desktopta büyütme yok.
- Başlık/kapat üstte sabit; yalnız içerik kayar; Tamam ve otomatik kayıt bilgisi altta sabit. Kapatınca asıl profil açık kalır, odak açan düğmeye döner.
- Saha: büyük gerçek çizim önizlemesi, Armalı/Armasız, ikişerli paketler, takipçi kilidi, Lig sahası varsayılanı. Seçim ev sahibi maçlarında geçerli.
- Müzik: en fazla iki seçim, ayrı dinleme düğmesi, Müziksiz seçeneği. Kapanınca preview sesi durur. Sayaç/maç müziği davranışını seçim ekranını değiştirirken değiştirme.
- İki pencere `GameUI.selection` ile aynı kabuktan üretilir: başlık/kapat, içerik kaydırması, alt eylemler, Escape, odak geri dönüşü ortak. Eski 760px/366px üst üste kurallar ve profil içi saha listesi stilleri kaldırıldı.

### Saha paketleri ve lig varsayılanları

Kaynak: `scripts/game/social-journey-rules.js`. Kilit follower değerine değil **ödülün alınmasına** bağlıdır.

| Takipçi ödülü | Paket | İki zemin |
| --- | --- | --- |
| 2.500 | Doğal zeminler | Açık akçaağaç, Adaçayı |
| 5.000 | Serin arena | Gece mavisi, Buz beyazı |
| 10.000 | Sıcak tribünler | Kil ve kiremit, Bal rengi |
| 25.000 | Final ışıkları | Lavanta, Topluluk halkaları |

Kullanıcının 24 Ekim kararıyla orijinale çok benzeyen “Kulüp klasikleri” paketi kaldırıldı. Sade parke ve Klasik turuncu yalnız lig varsayılanı olarak korunur; özel seçici seçenekleri/500 takipçi ödülü değildir. Eski bu seçimler Lig sahası varsayılanına döner. İlk saha paketi artık 2.500 takipçide açılır; tanıtım da gerçekten bir saha paketi alındığında gösterilir.

Armalı/armasız ayrı ödül veya iki ayrı saha değildir; her zeminin kullanım ayarıdır. Standart arma boyutu 150 çizim birimi; özel lab dev arma denemesi ayrı varyanttır.

| Aşama | Lig | Varsayılan |
| --- | --- | --- |
| 1 | Mahalle Spor Kulübü – Yerel Altyapı | Basit tahta parke; hakem yok |
| 2 | Bölgesel Voleybol Ligi | Klasik parke · adaçayı çevre |
| 3 | Ulusal Voleybol 2. Ligi | Klasik parke · mat mavi çevre |
| 4 | Ulusal Voleybol 1. Ligi | Klasik açık parke · yeşil çevre |
| 5 | Voleybolun Sultanları Ligi | Klasik parke · mat mor çevre |
| 6 | Milletler Kupası karşılığı; son adı belirlenmedi | Klasik açık parke · gri mavi çevre |
| 7 | Dünya Şampiyonası | Klasik parke · koyu yeşil çevre |
| 8 | Olimpus Küresel Oyunları — Büyük Final | Klasik parke · koyu mavi çevre |

İlk üç aşama uygulanmış durumda. Sonraki beş aşama için burada görünüm eşlemesi bulunması, o liglerin oynanabilir olduğu anlamına gelmez.

## Topluluk Yolculuğu girişinde hazır ödül

- Normal giriş aynı sade karttır. Alınabilir ödül olduğunda mevcut ikon setinin `award` simgesi, küçük ödül sayısı rozeti ve **Ödülü al ›** eylemi görünür.
- Başlık Topluluk Yolculuğu olarak kalır; alt metin “N ödül açıldı” der. Krem/altın hazır durum, açık/koyu temada okunaklıdır. Sürekli yanıp sönme veya yeni büyük panel yok.
- Kartın tamamı aynı ödül yolculuğu ekranını açar; sağdaki eylem görünüşü ayrı iç içe düğme değildir. Ödül hazır değilken sayı rozeti ve altın eylem görünmez.
- Kaynak: `scripts/game/social-journey.js/css`, ikon eşlemesi `scripts/game/ui-icons.js`. 320/390px taşma, iki tema ve ödül ekranına giriş kontrol edildi. Görseller: `audits/journey-ready-reward-light.png`, `audits/journey-ready-reward-dark.png`.

## Transfer eylemleri

Kullanıcının 24 Ekim kararıyla **Sonraki kataloğa sakla** düğmesi transfer kartından kaldırıldı. Kartta karşılaştırma ve transfer eylemi kalır. Eski saklama kayıtlarını temizlemek veya katalog ekonomisini değiştirmek bu görsel değişikliğin kapsamı değildir. Kaynak `scripts/game/scouting.js`; gerçek katalogda düğmenin yokluğu `tests/test-transfer-pointer.cjs` ile kontrol edildi.

## Diğer anlamlı varyantlar

- Blok: kilitli / kurulabilir / yükseltilebilir / tamam / ek özellik kilitli / ek özellik açık. Bunlar aynı kart anatomisi.
- Medya ile güçlenen blok: ana/ek panel, yazılar, düğme, seviye noktaları uyumlu mavi aile. Departman sanatını düz boyama. Kaynak `styles/game/flow-media-theme.css`.
- Vardiya: çalışma / dinlenmeye kalan süre / maç mesaisi. Aynı kart ailesi ve hizalama. Mesai üretim hızını azaltmaz. Çevrimdışı rapor aynı alanda geçici görünür, ince countdown bitince normal haline döner.
- Kamp: gidebilecek oyuncu yoksa giriş görünmez. Yeni kamp hazır olduğunda ilgili bölüm kullanıcıya görünür hale gelir; her seferinde tutorial yeniden başlamaz.
- Oyuncu: normal / elit; ilk yedi / yedek / transfer karşılaştırma. Portre sistemi ve kart anatomisi korunur.
- Tahta: kara tahta ve beyaz sportif direktörlük. Fark yüzey/çizim dilinde; öneri ve yönlendirme mantığı ortaktır.
- Talimat: otomatik, oyuncunun manuel talimatı, sosyal medya dalgası. Kaynakları ayırt et; medyayı normal hatta gönderme. Boyut/renk ödül ödemesini etkilemez.

## Tutarsızlık kaydı — 24 Ekim düzeltme durumu

| Kimlik | Durum | Yapılan ve kanıt |
| --- | --- | --- |
| VIS-01 | Giderildi | İki aşama da `GameUI.stage` kullanıyor; aynı fixed panel/başlık/açıklama/atlama. Gerçek iki geçiş, normal/reduced hareket ve atlama test edildi. |
| VIS-02 | Giderildi | Profil ödülleri ortak `GuidedTutorial`a taşındı; eski seen kayıtları korunuyor. İki ödül ayrı birer kez, eski kayıtla hiç gösterilmiyor. |
| VIS-03 | Giderildi | `docs/BAL-DESIGN.md` güncel uygulama yol haritasıyla yeniden yazıldı; “BAL sonrası yok” ve kopya eski ekonomi iddiaları kaldırıldı. |
| VIS-04 | Giderildi — geometri | Canlı/kopya anons geometrisi `styles/game/match-announcement.css`e taşındı; eski container/çocuk ölçü çakışmaları çıkarıldı. Skor/sayı animasyonlarının anlamı korundu. Tarihsel renk/animasyon kurallarının tümünü yeniden tasarlama çalışması yapılmadı. |
| VIS-05 | Giderildi | Profil CSS'indeki inline saha listesi ve 760px/366px tekrarlı seçici kabukları kaldırıldı. Ortak CSS tek ölçü kaynağı. |
| VIS-06 | Giderildi | Yanıltıcı `no-screen-dimming.css` kaldırıldı. Ana UI ortak tokenları kullanıyor; bağımsız maç/lab sayfaları açık isimli `styles/game/modal-backdrop.css` kullanıyor. |
| VIS-07 | Giderildi — ortak aileler | Tutorial, aşama paneli, seçici ve modal açık/koyu tokenları ortaklaştırıldı. Seçici seçili/kilitli durumları ve medya bloğu kontrastları iki temada kontrol edildi. Her eski ekranın bütün tema/dil kombinasyonları tarandı iddiası yok. |
| VIS-08 | Giderildi | Saha/müzik pencereleri `GameUI.selection` ile aynı DOM/kapat/odak kabuğunu kullanıyor. Mobil/masaüstü ölçü ve tema paritesi test edildi. |
| VIS-09 | Giderildi | Anons testleri aynı satır, sabit saha, sabit portre ve yalnız sayı sebebinde dönüşü denetliyor. Profil ödül testi yeni ortak tutorialı denetleyecek şekilde güncellendi. |
| VIS-10 | Giderildi | Eski başlangıç 66px alt sınırı ile son 62px kuralı çakışması tek geometri tanımıyla kaldırıldı. Portreli gerçek anons ve bütün sayı evreleri farklı viewportlarda kontrol edildi. |

### Bu düzeltmelerin sınırı

Yeni bir görsel tema tasarlanmadı. Ortak bileşenler, tema varyantları ve kayıtlı davranışlar birleştirildi. Oyuncu portresi, elit kart anatomisi, tüp ekonomisi veya maç fiziği değiştirilmedi. Tarihsel CSS'in bütün dosyalarda tümden tokenlara taşınması ayrı teknik bakım konusudur; burada giderilmiş gibi gösterilmez.

## Görsel referanslar ve doğrulama

- `audits/consistency-court-light.png`, `audits/consistency-court-dark.png`: ayrı saha seçici ailesi; mobil örnek. Masaüstü aynı ölçüde olmalı.
- `audits/consistency-stage-one.png`, `audits/consistency-stage-two.png`: aynı panel ailesini kullanan iki gerçek aşama geçişi.
- `audits/consistency-tutorial-light.png`, `audits/consistency-tutorial-dark.png`: ortak tutorial ailesi.
- `audits/announcement-stable-row.png`: son test çalıştırıldığında güncellenen aynı-satır anons örneği. Bu dosya değişebilir; kalıcı onaylı tasarım arşivi değildir.
- `audits/media-blocks-light.png`, `audits/media-blocks-dark.png`: medya bloklarının iki tema örnekleri.
- `player-card-design-lab-v3.html#court-design-lab`, `#elite-design-lab`, `#flow-design-lab`: karşılaştırma laboratuvarları; üretim onayı değildir.

İlgili kontroller (gereken alanı seç, hepsini körlemesine koşturma):

- Ortak görünüm ve kayıt uyumu: `tests/test-visual-consistency.cjs` (iki seçici, iki tema, viewport paritesi, eski tutorial kayıtları, iki gerçek geçiş ve atlama).
- Tutorial: `tests/test-tutorial-seen-once-browser.cjs`, `tests/test-tutorial-visual-regressions.cjs`, `tests/test-tutorial-scroll.cjs`.
- Aşama: `tests/test-stage-transition-flow.cjs`, `tests/test-stage-seamless.cjs`, `tests/test-league-next-transition.cjs`; eski fixture varsayımlarını doğrula.
- Profil: `tests/test-court-picker.cjs`, `tests/test-music-picker.cjs`, `tests/test-court-packs.cjs`.
- Anons: `tests/test-announcement-layout.cjs`, `tests/test-announcement-portraits.cjs`, `tests/test-announcement-content-fit.cjs`. İlki sayı-sebebi dönüşünü ve normal yetenekte dönüş olmamasını da denetler.
- Maç hazırlığı: `tests/test-match-preload.cjs`, `tests/test-match-render-cache.cjs`.
- Medya: `tests/test-media-block-palette.cjs`, `tests/test-second-media-tube.cjs`.

### Her görsel değişiklikten önce

1. Bu dosyadaki bileşenin kararını ve ilgili tutarsızlık kaydını oku.
2. Aynı bileşenin diğer kullanımını ve gerçek üretim DOM'unu bul; sadece lab'a bakma.
3. Değişecek durum ile korunacak ölçü/animasyonu belirle. Hata düzeltmesini yeniden tasarıma çevirmeme sınırını açık tut.
4. Tek bir olayın hareketini başka olaya kopyalama. Özellikle sayı sebebi / yetenek / ilk açılışı ayır.
5. Değişiklikten sonra ilgili ekranı gerçek içerikle küçük mobil, referans mobil ve masaüstünde karşılaştır. Uzun metin, eksik görsel ve kilitli durumu atlama.
6. Yetkili kullanıcı kararı değiştiyse bu dosyayı da güncelle. Tek seferlik görsel düzenleme için yeni test yazmak zorunlu değil; ortak davranış veya geometri riski varsa mevcut anlamlı kontrolleri kullan.

Bu rehber, tutarlılığı korumak içindir; kendi başına izin/onarım onayı isteme kapısı değildir. Kullanıcının verdiği kapsam içinde ilerle.

## Altyapı Akademisi — ilk çalışan taslak

24 Ekim: 1. Lig için oynanabilir prototip, player-card-design-lab-v3.html#academy-design-lab bölümüne eklendi. Ayrı URL index.html?academyPreview=1. Üretim lig geçişi değildir; ilk üç aşamanın menüsüne giriş eklenmez.

- Akademi ana ekranının merkezi canlı antrenman salonudur. Yalnız kaydedilen gençler burada maçtaki vektör karakter çizimi ve onaylı pozlarla antrenman yapar; statik tesis illüstrasyonu kaldırıldı. Bütçe altta tek satır, deneme kontrolleri kapalı details içindedir.
- Aday ve oyuncu dosyaları mevcut GameUI.selection kabuğunu kullanır. Mobil/masaüstü aynı ölçü; mevcut karartma, tek içerik kaydırması, kapat/Tamam ailesi.
- Oyuncu portresi TeamAppearance, mezun kartı TeamView.transferCard üzerinden gelir. Kartın dikey anatomisi, üst yıldız yerleşimi ve orijinal görünüşü korunur. Akademi için ayrı kart veya portre çizimi yok.
- Eğitim raporu isteğe bağlı; karar gelmeyince süre durmaz. Program değişimi süre çubuğunu geriye götürmez ve kazanılan özellikleri silmez.
- Mezunlar ayrı deneme kadrosuna gelir. Gerçek oyunculara ekleme/ilk yedi değişikliği yapılmaz. Deneme storage alanı idle-spiker-academy-preview: ile ayrıdır; akademi dışı modallar yalnız bu URL içinde bastırılır.
- Yetiştirme ve ikinci alan değerleri deneme içindir; gerçek 1. Lig profili henüz yoktur. Tam taslak docs/FIRST-LEAGUE-ACADEMY-PLAN.md dosyasında, kaynaklar scripts/game/academy-rules.js / scripts/game/academy-preview.js / styles/game/academy.css / scripts/game/academy-design-lab.js.
- Kontrol tests/test-academy-browser.cjs; ekran görüntüleri audits/academy-home-mobile.png, academy-candidates-mobile.png, academy-report-mobile.png, academy-graduation-mobile.png, academy-dark-mobile.png.

### Akademi canlı salon düzeni — son kullanıcı kararı

- Kullanıcı küçük açıklama yazılarını azaltıp oyuncuyu eylemlerle yönlendirmeyi istedi. Üstte Altyapı Akademisi ve yuva sayısı; Antrenman/Mezunlar; geniş canlı salon; oyuncu seçim düğmeleri; yalnız seçili gencin ilerleme kartı. Boş yuvada açık Oyuncu ekle eylemi.
- Salondaki karakter maçın kendisiyle aynıdır: mac.html?academyTraining=1 içindeki gerçek drawPlayer ve mevcut tickScenario kullanılır; bunlar MatchVectorCharacters, EquipmentActionPoses ve authored walk kaynaklarını kendileri seçer. Portreyi oynatarak animasyon yapılmaz; animation lab bağımlılığı yok.
- scripts/game/academy-native-training.js yalnız bu query içinde çalışır. Maç simülasyonu durur; tek sahne kendi 30 FPS çizimini yürütür. Maç sonucu, puan, ödül veya oyuncu kaydı üretmez. Normal maç çizimi bu query dışında değişmez.
- Son kullanıcı düzeltmesi: yeni animasyon kurgulamak yasak. Smaç, pas ve blok için oyunun mevcut tickScenario fonksiyonu ve drawPlayer zinciri doğrudan çağrılır. Özel pose blend, kol/ten geçişi, değiştirilmiş açı, zıplama eğrisi ve özel top uçuşu kaldırıldı. Gençlerin görünüşü kaydedilmiş appearance üzerinden native renderer'a verilir.
- Tüm gençler salonda birlikte görünür. Oyuncuya dokunma veya sahne altındaki isim düğmesi seçim yapar; alt kart seçili oyuncuyu gösterir. Eğitim ve ekonomik kurallar değişmez.
- Tek iframe korunur; seçim/kayıt güncellemesi sahneyi yeniden yüklemez. Ekran dışında, Mezunlar sekmesinde ve arka sekmede çizim durur. Reduced-motion'da antrenman pozu sabittir; eğitim süresi devam eder.
- İlk sürümdeki uzun tanıtım, tesis açıklaması ve sürekli görünür deneme metinleri kaldırıldı. Yeni gereksiz açıklama katmanı ekleme.
- Test tests/test-academy-browser.cjs artık iki native karakter, değişen görüntü, seçim, sekme duraklaması ve reduced-motion kontrolünü de içerir. Referans audits/academy-live-gym-mobile.png.

### Akademi kamera/animasyon düzeltmesi

Kullanıcı ilk canlı salon animasyonunu reddetti: yalnız aynı parçaları kullanmak yeterli değil, açı ve hareketler de oyunla aynı olmalı. scripts/game/academy-native-training.js içindeki özel blend/handPoint/athlete zaman çizelgesi tamamen kaldırıldı. Mevcut tickScenario ve drawPlayer değiştirilmeden çağrılır. Kamera maç mobil görünüşündeki -90 derecedir; karakter açısı, ölçeği ve hareket parametreleri akademiye özel yeniden yorumlanmaz. Karakter çizimi için ana 1000×620 maç canvas'ı korunur, tamamlanmış görüntü kamera dönüşüyle akademi canvas'ına aktarılır. Sonraki salon revizyonunda maç sahasının zemini ve ekipmanı ayrı antrenman tesisiyle değiştirildi; karakter kamerası ve animasyonları korunur. Test kamera metadatasını ve file çizgisinin yatay görüntü piksellerini doğrular.

### Akademi yaşayan tesis ve ortak çalışmalar — 24 Ekim

Kullanıcı daha doğal, ekipman ve hocaları olan bir sandbox ve zaman zaman birlikte çalışan gençler istedi.

- scripts/game/academy-gym-scene.js, aynı -90 derece kamera için native dünya koordinatlarında çizilen ayrı bir tesis zemini sağlar. Tam maç sahası kopyası yerine kısa antrenman filesi, ahşap zemin, iki top arabası, taktik panosu, bank/su/havlu, minder/ağırlık/roller köşesi, koordinasyon merdiveni, koniler, iniş hedefleri ve ekipman rafı bulunur. Statik zemin bir kez rasterize edilip tekrar kullanılır.
- İki hoca mevcut TeamAppearance üretimi ve native drawPlayer ile çizilir. Hocalar öğrenci yuvası/kadro sayılmaz; nötr yeşil kıyafet kullanır. Bireysel çalışmada karşıdaki partner olur; boşta salonda mevcut native yürüyüşle dolaşırlar.
- Otomatik çalışma planı 6,8 saniyelik bölümlerde bireysel temel çalışma, diğer temel çalışma, ortak pas, ortak smaç, koordinasyon/ayak çalışması ve karşılıklı hücum-blok arasında değişir. Ortak çalışmalar yalnız iki genç varsa devreye girer; tek genç hocasıyla çalışır.
- Eşli çalışmada iki gencin aynı native senaryo bağlamını paylaşması gerekir; iki bağımsız top/animasyonu eşli gibi sunma. Pas çalışmasında pasör/hücumcu, ardından smaç çalışmasında aynı ikili; blok çalışmasında vurucu/blokçu rolleri görünür. Hoca diğer tarafta hedef/partner olur.
- Vuruş, pas ve blok hâlâ mevcut tickScenario/drawPlayer kullanır. Koordinasyon ve hocaların dolaşması mevcut moveCourtPlayer/updateFacing ve native yürüyüştür. Özel kol animasyonu, yeni pose blending veya kamera açısı yok.
- Çalışma çeşitliliği görseldir; seçilmiş gelişim programının özellik kazancını, eğitim süresini veya ekonomisini değiştirmez.
- Akademi testi artık iki hoca, ekipmanlar, ortak pas/smaç/blok, bireysel ayak çalışması, aynı native kamera ve ekran dışı duraklamayı da doğrular. Görseller: audits/academy-paired-passing-mobile.png, academy-paired-attack-mobile.png, academy-footwork-mobile.png.

### Akademi dinlenme, sohbet, gölgeler ve seçili saha — son karar

- Gençler banklarına mevcut native yürüyüşle gider; fileyi geçmeleri gerekiyorsa kenardan dolaşır. Bankta native dinlenme gövdesi oturma yüzeyine yerleşir, bankın ön çıtası üst katmanda çizilir. Konuşma başlamadan önce koçun da öğrencinin yanına varması gerekir.
- Konuşma balonları yeni çizim değildir: MatchReactionArt içindeki dot-dot ve lightbulb stripleri kullanılır. Konuşma için ek küçük açıklama yazısı yoktur.
- Koç pası → yaklaşma → smaç, gerçek maçın launch ve temel tick fonksiyonlarıyla aynı top üzerinden çalışır. Bu döngüde sadece görünür pasör koç, hücumcu ve karşılayan partner simüle edilir; görünmeyen oyuncu çarpışması yoktur. Sonuç/ekonomi üretmeden, karşıdaki partnerin temasından önce çalışma yeniden hazırlanır.
- Bağımsız çalışmalar ayrı koridorlarda tutulur; eşli çalışmada tek ortak top vardır. Yere yakın topun kendi çalışma grubunun dışındaki bir karaktere mesafesi deneme metriklerinde izlenir.
- Gölge, karakter ve top üç ayrı çizim katmanıdır. Bütün zemin gölgeleri önce çizilir, sonra derinliğe göre karakterler, en son uçan toplar. Native drawPlayer'ın kendi gölgesi yalnız akademideki bu çizim çağrısında bastırılır; gerçek maç görünüşü değiştirilmez.
- Sepetler ve yerdeki yedek toplar ball_volley1.png / ballSprites kaynağını kullanır. Elle çizilmiş benzer toplar kaldırıldı. Statik tesis zemini yine önbellektedir; top görselleri üstüne gerçek assetten çizilir.
- Çalışma planına dinlenme ve sohbet bölümleri eklendi. Koşu bölümü 22 sn, dinlenme 8 sn, sohbet 9 sn sürer; temel antrenman bölümleri 6,8 sn. Tüm süreler görseldir, akademi gelişim saati ve ekonomisi değişmez.
- Koşu ve saha çalışmasında gerçek oyunda profilden seçilmiş saha, Armalı/Armasız ayarı ve kulüp kimliği kullanılır. Akademi denemesi bu seçimleri salt okur; gerçek profil/kulüp/kaynak kaydına yazmaz. Saha ödülü kilidi mevcut SocialJourneyRules kontrolünden geçer. Seçim değişikliği ve sekmeye dönüş sahne verisini yeniler.
- Salon ve saha arasında 0,5 sn geçiş vardır. Kamera açısı yine maçtaki -90 derecedir. Saha sahnesinde tam saha ve dış koşu yolu görünsün diye bütün kamera eşit oranda uzaklaştırılır; karakterin native rig ölçeği veya pozları değiştirilmez.
- Koşu rotası çizgilerin ve file direklerinin dışındadır. Native moveCourtPlayer'a akademi için isteğe bağlı sınırlar tanımlanır; normal maçta bu alan yoktur ve eski sınırlar aynen geçerlidir.
- Test tests/test-academy-browser.cjs: bankta iki genç, dört konuşma stripi, native pasın gerçek smaç uçuşuna dönüşmesi, sepette gerçek top kaynağı, gölge katmanı, gerçek profilin seçili gece sahası ve saha dışı koşu rotası. Görseller audits/academy-bench-mobile.png, academy-coach-talk-mobile.png, academy-selected-court-running-mobile.png.

### Akademi pas tamamlama, koşu yönü ve kalabalık denemesi

- Pas gösterimi olarak kalan bütün toss çalışmaları gerçek native launch/tick zincirine bağlandı. İki genç varsa biri pasör, diğeri hücumcu olur; tek gençte koç diğer rolü üstlenir. Koç pası çalışması da aynı zinciri kullanır. Yeni çalışma bölümü başlayacak olsa bile uçuş/vuruş tamamlanmadan sahne kesilmez.
- Çizim için kimlik uygulaması native simülasyon oyuncusunu değiştirmemelidir. character artık kopyayı süsler; pasör/hücumcu rolü kareler arasında değişip hedef noktasını bozamaz.
- Koşucular ve yürüyen koçlar maçın fileye dönük kalma kısıtını kullanmaz. Mevcut native dönüş serbest dolaşım modunda çağrılır; ters yönde adımlamadan önce yön değişir. Kamera ve yürüme rig'i aynıdır.
- Koç hedefe sekiz birim yaklaşınca durur; gerçek yer değiştirme çok düşükse yürüyüş fazı ilerlemez. Hedefte/yol tıkalıyken yerinde koşma yoktur.
- Görünür 10 oyuncuyla dene düğmesi, gerçek eğitim girişlerine örnek karakterler ekleyip on genç + iki hoca gösterir. Gerçek kadro, yuva, bütçe ve kayıt değişmez. Aynı düğme Normal görünüme dön olur. Örnekler salonda ayrı köşelerde, saha sahnesinde eşit aralıklı koşu rotasında görünür. Ek top kalabalığı oluşturulmaz.
- Test: öğrenci pasının smaç uçuşuna dönüşmesi, koşu yönü/hız vektörü uyumu, sohbet eden koçların durması, on genç + iki hoca ve düğmenin kayıt değiştirmeden açılıp kapanması. Görseller audits/academy-crowd-gym-mobile.png ve academy-crowd-court-mobile.png.

### Akademide top görsellerini deneme

- Kullanıcının assets/balls/balls.png atlasındaki altı top, salonun altındaki Top satırında görsel düğmelerle seçilir. Mevcut maç topu da ilk seçenek olarak korunur. Renk adları aria-label/title içindedir; gereksiz ek açıklama yoktur.
- Seçim, uçan toplara, sepetlere ve yerdeki yedek toplara birlikte uygulanır. Aynı görüntü alanına normalize edilir; top fiziği, vuruş anı, sahne saati ve karakter animasyonu değişmez.
- Atlasın kendisi değiştirilmez. tools/build/sync-academy-balls.cjs kaynak dosyayı file:// canvas güvenliği için scripts/game/academy-ball-atlas-data.js içine gömer. tools/build/version-assets.cjs bunu yeniler. Atlas yalnız akademi önizlemesi açıldığında yüklenir.
- scripts/game/academy-ball-picker.js her hücrenin saydam sınırını kırpıp eşit 128px kutuda hazırlar; native sahne seçilen PNG'yi aynı top çapında çizer. Yeni top seçimi antrenmanı yeniden başlatmaz.
- Tercih, ayrı akademi deneme alanında ball-choice-v1 anahtarına kaydolur; gerçek oyun profili ve ekonomi değişmez. Hızlı seçimlerde eski resmin geç yüklenip son seçimi ezmesi engellenir.
- Kontrol tests/test-academy-balls.cjs: altı saydam kırpım, yedi seçenek, canlı değişim, hızlı seçim sırası, yeniden açılışta tercih, kayıt/ekonomi korunması ve 320/1440 taşmama. Görsel audits/academy-ball-picker-mobile.png.

### Sürekli antrenman istasyonları ve ortak top konturu — son karar

Kullanıcı, başa sardığı belli olan klipler yerine topun geri döndüğü, oyuncuların sırayla çalışıp arkasına geçtiği akış istedi.

- scripts/game/academy-training-stations.js kalıcı istasyon durumunu tutar. Salonun ilk dört bölümü aynı hücum istasyonunu sürdürür; saat/oyuncu/top her bölümde sıfırlanmaz. Sahne değişimi yalnız devam eden top teması ve vuruş tamamlandıktan sonra yapılır. İstasyonlar tekrar görünürken önceki durum ve sıra korunur.
- Hücum sırası: koç topu pasör koça geri atar, pasör sıradaki gence kaldırır, genç native yaklaşma/smaç hareketiyle vurur. Vuruş sonrası takip hareketi biter, oyuncu kenardan dolaşıp sıranın arkasına yürür; sıradaki genç yaklaşma yerine gelir. Koç tuttuğu topu geri döndürür; bütün turda aynı top kimliği korunur.
- Normal ve 10 oyunculu denemede bütün gençler gerçek sıraya dahildir. Bekleyenler art arda zıplayan sahte klipler oynatmaz; sırayı takip eder. Sadece aktif ve seçilmiş oyuncunun adı gösterilerek kalabalık isim çakışması azaltılır.
- Saha sahnesinde ayrı native servis sırası vardır. Oyuncu servis noktasına yürür, sahaya döner, native servis hazırlığı/vuruşunu yapar ve arka sıraya geçer. Her servis yeni bir top kullanır. Servis sahnesi 28 sn sürer; küçük top arabası servis noktasının yanındadır.
- Zemine gelen toplar native sekme hesabını kullanır ve durunca dönmeyi bırakır. Birden fazla top yerde kalır. Sekizden fazla top biriktiğinde koç, atış yapılmayan arada bir topu alıp güvenli yerine döner; koç geri dönmeden sonraki servis başlamaz.
- Vuruşlar native tick/launch/serve, hareketler native yürüyüş ve dönüş üzerinden çalışır. Yeni özel kol pozu veya sıfırlanan keyframe klibi yoktur. Bekleyenlerin konumları ve sıra dönüşü gerçek hareketle ilerler.
- Bütün yedi top seçeneği ortak koyu bir siluet konturu kullanır: saydam kenardan yaklaşık 3px dışarı, 1px içeri taşar (128px önizleme ölçeğinde). Bu ayrı daire/halo değildir; topun gerçek dış biçimini sarar. Kontur seçici, uçuş, sepet ve yerdeki toplarda aynıdır; orijinal assets/balls/balls.png değiştirilmez.
- Test tests/test-academy-stations.cjs: on oyuncuda iki sıra dönüşü, tek top kimliğiyle koç geri dönüşü, konum sıçramaması, sırada kayıp/tekrar olmaması, iki native servis ve birden fazla yerde top. tests/test-academy-browser.cjs ve tests/test-academy-balls.cjs de devam eder. Görseller audits/academy-attack-queue-mobile.png ve academy-serve-queue-mobile.png.


## 25 Ekim 2026 — Top seçimi ve akademi sahnesi

- Profilde “Maç topum → Top seç” mevcut ortak seçim ekranını kullanır. Altı yeni top şimdilik ücretsiz ve açık; seçim kaydedilir ve gerçek maça aktarılır. Topların ortak dış çizgisi korunur. Eski spiral top ve iki kopya dosyası kaldırıldı.
- Akademide dörtten fazla oyuncuyla deneme maçı yapılabilir. Beş kişide bir, yedi ve üzeri tek sayıda üç kişi kenarda izler; çift sayıda herkes oynar. Oyuncu sayısı deneme menüsünden seçilir. Maç gerçek oyun kamerasını ve animasyonlarını kullanır.
- Yükleme ekranında logonun altında native perspektifte iki oyunculu pepper kaydı oynar (320×260, sessiz MP4 + ilk kare PNG). Canlı mac.html iframe açılmaz; klip yüklemeyi bekletmez. Düşük hareket tercihinde poster gösterilir.
- Doğrulama: profil top seçimi ve gerçek maça aktarımı, 5/7/9/çift sayılı deneme maçı, native pepper; mobil ekran görüntüleri audits/profile-ball-picker-mobile.png ve audits/boot-pepper-loading-mobile.png.

- 25 Ekim: Kalabalık akademi denemesi maçtan başlamaz. Normal antrenmanlar arasında tek 20 saniyelik deneme maçı bölümü vardır; biten bölümde ralli en fazla 5 saniye beklenir ve akış sonraki antrenmana döner. tests/test-academy-curriculum.cjs gerçek zamanlı otomatik geçişi doğrular.


## 25 Ekim 2026 — Yükleme ve seçici düzeltmeleri

- Yükleme iframe’i ilk HTML ayrıştırmasından itibaren maç arayüzünü gizler. İki oyuncu hazır olunca görünür olur; normal maç döngüsü durdurulur, Legendary efektleri kapalıdır. Yalnız native perspektifte iki oyuncu ve top çizilir.
- Profilde top girişi saha/müzikle aynı düğme anatomisindedir: başlık, güncel seçim ve ok. Top seçimi saha kartlarının aynı seçili/koyu tema ailesini kullanır; altı top açık, kayıt kalıcıdır. Kısa seçici içerik kadar büyür, gereksiz boş panel bırakmaz.
- Medya blok seçimi ortak GameUI.selection kabuğundadır; tema tokenları, ikon/isim/fiyat satırı, ortak kapat ve Vazgeç eylemi kullanır. Seçim bütçeden bir kez düşer.
- 2. Lig medya kilidi renderBalFloor içinde ilk çizimde uygulanır; render sonunda bölüm yerleşimi eşzamanlı güncellenir. Bir kareliğine eski keşif/blok düzeni veya açık medya gösterilmez. Yükseltme önbelleği lig kimliğini de içerir.
- Kontrol: tests/test-menu-consistency-fixes.cjs; animasyonlu/azaltılmış iki lig geçişi tests/test-stage-transition-flow.cjs. Görseller audits/boot-two-players-loading.png, audits/ball-picker-consistent-mobile.png, audits/media-picker-consistent-mobile.png ve koyu varyantı.


## 25 Ekim 2026 — Transfer kataloğunun hazır durumu

- İlk katalogla sınırlı olmadan, henüz açılmamış her mevcut katalog kapatıldıktan veya sayfa yenilendikten sonra yeniden açılabilir. Hazır göstergesi, giriş eylemi ve katalog düğmesi aynı açılmamışlık durumunu kullanır.
- Katalog tamamlanınca hazır durumunu tutan render önbelleği anında yenilenir; açık sanılan fakat bekleme nedeniyle işlem yapmayan düğme kalmaz. Aday sayısı açılacak gerçek katalogdan okunur.
- Kart açma görünümünde ortak transfer kapat/geri rayı gizlenmez. Yenileme kaydedilemezse onay penceresi açık kalır ve durum yazısı görünür olur.
- Doğrulama: tests/test-transfer-unopened-catalog.cjs (8 kart, kapat/aç, yenileme, hazır göstergesinin kapanması ve başarısız kayıt sonrası tekrar deneme); tests/test-transfer-pointer.cjs; tests/test-scout-consistency.cjs. Eski tests/test-scouting.cjs ve tests/test-scout-cadence.cjs mevcut 10 günlük süre / %55 başlangıç şansı yerine eski 6 gün / %40 değerlerini bekliyor; bu değişiklik keşif dengesini değiştirmez.


## 25 Ekim 2026 — Maç düzeni (güncel)

- Kullanıcının son kararı: skor/anons kutusu ve saha kutusu önceki ayrı düzeninde kalır. Birleşik yüzey denemesi geri alındı; üretim referansı değildir.
- Anons 62px yüksekliğini, portre/yetenek satırını ve sayı-sebebi dönüşünü korur. Forma numarası mevcut 24×26px rozet içinde grid ile yatay/dikey ortalanır; rozet de oyuncu bilgisiyle aynı merkez hizasındadır.
- test-match-unified-sheet.cjs artık geçerli olmayan birleşik tasarımı doğruladığı için kaldırıldı. tests/test-fullscreen-layout.cjs ve mevcut anons testleri güncel düzeni doğrular.

## 25 Ekim 2026 — Tam ekran ve ana ekran desteği

- Ayarlar’da mevcut settings-group ailesinde Ekran ve uygulama bölümü: Tam ekran ve Ana ekrana ekle. Sayfa kendiliğinden tam ekrana geçmez; yalnız doğrudan kullanıcı tıklamasında belge kökü fullscreen olur. Çıkış ve tarayıcının fullscreenchange olayları düğmelerle eşlenir.
- Maç üst kontrolünde küçük çerçeve simgesi aynı eylemi kullanır; parent belgeyi tam ekran yapar, iframe’e ayrı izin gerekmez. Destek yoksa maç simgesi gizlenir ve ayarlarda ana ekran alternatifi açıklanır. Tarayıcıdaki fullscreen, kurulmuş uygulama sayılmaz.
- Manifest standalone açılış, göreli kapsam/start_url, 192/512px baykuş simgeleri ve Apple 180px simgesini içerir. Simge mevcut assets/mascot/5.png’den tools/build/build-app-icons.cjs ile üretilir. Apple web-app metaları eklenir. Kurulum için canlı HTTPS adresi kullanılmalı; dosya önizlemesi kurulum sunmaz.
- beforeinstallprompt desteklenirse kullanıcı tıklamasıyla tek seferlik tarayıcı kurulum akışı; desteklenmezse ortak GameUI.selection içinde kısa platforma uygun adımlar. iPhone/iPad Safari için Paylaş → Ana Ekrana Ekle ve Web Uygulaması Olarak Aç açıklaması. Kurulum otomatik zorlanmaz.
- Bu kapsamda offline cache veya service worker eklenmedi; güncel kod/asset yüklemesi değiştirilmez. Kaynaklar scripts/game/app-display.js/css ve manifest.webmanifest.
- Kontrol: tests/test-app-display.cjs gerçek Chromium tam ekran giriş/çıkışı, CDP manifest doğrulaması, simgelerin yüklenmesi; kurulum prompt durumları ve desteklenmeyen iPhone davranışı simüle edilmiştir. Fiziksel iPhone’da kurulum testi yapılmadı. tests/test-match-preload.cjs gerçek maçta tam ekran simgesini de doğrular. Görseller audits/app-display-settings.png, audits/app-install-help.png, audits/app-display-match-mobile.png.


## Tam ekran: görünür alan sınırları

- Tam ekran/kurulu uygulamada VisualViewport resize/scroll, pencere resize ve orientationchange olayları tek animation frame içinde ekran ölçülerini günceller. Pinch zoom büyütmesi düzeni küçültme amacıyla kullanılmaz.
- Alt menü ve talimat düğmesi 480px kulüp kabuğuyla ortalanır; görünür alan genişliği ve konumuyla sınırlandırılır. Ekran daralınca dialog ölçüleri ve merkez konumu da daralan alana uyar. Maç dialogu görünür yüksekliği kullanır; diğer menüler normal içerik kaydırmasını korur.
- Kontrol: tests/test-fullscreen-layout.cjs; 320×568, 390×844, 844×390, 1024×768 ve klavye benzeri daraltılmış/kaydırılmış VisualViewport simülasyonu. Native tam ekran girişi/çıkışı, gerçek maç hazırlanması, canlı/kopya portre ve anons geometrisi testleri de çalıştırıldı. Fiziksel mobil cihaz testi yapılmadı.


## 25 Ekim 2026 — Kamera, kavis ve düğme çakışmaları

- Tam ekran/kurulu uygulama ortak --app-safe-* değişkenleri ile safe-area-inset değerlerini kullanır. Bilgi verilmediğinde üstte 24px, diğer kenarlarda en az 8px pay bırakılır. 480px kulüp kabuğunun yanındaki boş alan, yatay cihaz çentiğini zaten dışarıda bırakıyorsa gereksiz ek yan dolgu düşülür.
- Alt gezinme düğmeleri sabit minimum genişlik yerine esnek eşit alan kullanır. Üst logo ve eylemler dar ekranda ayrı kalır. Talimat düğmesinin alt konumu sabit 68px yerine alt menünün gerçek ölçüsünden hesaplanır; basılı hareket ve gölge için 12px aralık korunur. Son kartların altında kaydırma payı gerçek sabit kontrol yüksekliklerine göre ayrılır.
- Modal sınırları görünür alanın güvenli kısmıyla kısıtlanır. Maç dialogunun dış zemini ekranı doldurur; iframe ve üst kontroller kamera/kavis alanından içeri alınır. Maç iframe’i güvenli alanı kendisi alamayabileceği için kenar payını parent uygular.
- Parent, maçın üst düğmelerinin ölçülmüş toplam genişliğini spiker-host-layout mesajıyla yalnız oyun iframe’ine bildirir. scripts/game/match-mobile.js yalnız parent kaynağından ve sınırlı sayısal aralıktan kabul eder. Başlık sağında gerçek kontrol alanı ayrılır; skor/anons/saha anatomisi değişmez.
- Geçici üst bildirimler kamera ve üst kontrollerin altından başlar; alt bildirimler sabit menü ve talimat düğmesinin üstünde kalır.
- tests/test-device-safe-area.cjs 320/390px dikey ve 844px yatay görünüm, 54px kamera/34px alt alan simülasyonu, gezinme öğelerinin birbirine girmemesi, alt kontrol aralığı ve gerçek maç başlığı/düğme çakışmasını doğrular. tests/test-fullscreen-layout.cjs, tests/test-app-display.cjs ve iki anons testi de geçti. Fiziksel mobil cihaz testi yapılmadı. Görseller audits/safe-area-club.png ve audits/safe-area-match.png.


## 25 Ekim 2026 — Maç güvenli alanında kesintisiz zemin

- Tam ekran maçın kamera/kenar dolgusu ayrı düz mavi bant olarak çizilmez. gameMatchDialog, maçın mevcut krem-yeşil geçişli arka planını tek seferde bütün alana çizer.
- Parent’ın doğrulanmış spiker-host-layout mesajını alan oyun iframe’i match-hosted sınıfıyla html/body arka planını saydam yapar. Böylece iframe sınırında renk kesilmesi ve yeniden başlayan gradient olmaz. Bağımsız maç/lab zemini aynı kalır.
- Kamera/çentik payları, kontrol konumları, ayrı skor ve saha kartlarının ölçüleri korunur. tests/test-device-safe-area.cjs gerçek iframe’de ortak parent zemini ve saydam çocuk yüzeyini doğrular; anons geometrisi testi de geçti. Görsel audits/safe-area-match.png.

### Kadro adlandırması
As ve atanmış yedek kadro dışında kalan oyuncuların bölüm başlığı Alternatif oyuncular olarak belirlenmiştir. 1. Lig’de atanabilir beş rol yedeği vardır; atanmayanlar iki görünümün altındaki bu koleksiyonda kalır.


### Kamp yıldızları ve bilinmeyen potansiyel — 25 Ekim
CampRules.cardProgress toplam kamp verisinden görsel kademe ve yerel yıldız adımını türetir; eski kayıtlar otomatik uyarlanır. İlk altı adım 0–5, altıncı adım yeni renkte sıfır yıldızdır. Mor, mevcut elit kart ailesini kullanır. TeamView.decorateCamp takım/transfer/kamp görünüşlerini aynı kuralla süsler. Potansiyel gizleme üretim transfer kartı, açılış kartı, akademi seçim kartı, karşılaştırma ve statik alternatiflerde ortaktır. Simge kaynağı scripts/game/ui-icons-data.js içindeki diamond (assets/sources/artwork/vector_blackIcons 2.svg). Kontroller tests/test-card-tiers-and-prospects.cjs, tests/test-elite-design-lab.cjs ve tests/test-roster-switch.cjs.

### Üç elmaslı potansiyel göstergesi
ProspectPotentialRules tek kaynak olarak 1/2/3 elmas etiketlerini ve .15/.25/.40 ihtimallerini verir. Yeni adayda academyPotential alanı bir kere üretilir ve oyuncu kaydında korunur. Alanı olmayan eski aday/akademi kaydı 2 elmas ve önceki %25 ihtimalini korur; yenilemede rastgele puan üretilmez. AcademyCareerRules.enroll ve normalize aynı değeri kullanır; sonuç saklı roll ile bu chance değerini karşılaştırır. Kart üzerinde etiket dokunma gerektirmeden görünür, tooltip ihtimali ve garanti olmadığını açıklar. Akademi transfer özetinin yüzdesi de aynı kaynaktan gelir. Görsel alternatiflerde 1/2/3 elmas örnekleri yan yana gösterilir. Kontrol tests/test-prospect-potential.cjs, tests/test-first-league-academy.cjs, tests/test-card-tiers-and-prospects.cjs ve tests/test-elite-design-lab.cjs.

### Turuncu potansiyeller ve 2. Lig teaser — 26 Ekim
Potansiyel adaylarının üretim ve laboratuvar rengi sıcak turuncudur. Ulusal Voleybol 2. Ligi son üç maç haftasında yeni kataloglarda genç adaylar çıkmaya başlar; haftalık sezonda 98. oyun günü, eski takvimde son üç maçın ilk tarihi esas alınır. ScoutRules.prospectWindow bu sınırı belirler; 1. Lig aday üretimi devam eder. Akademi kayıt/tesis kilidi aşama 4 olarak korunur. İlk görünür potansiyel kartta academy-prospect-teaser adlı tek sayfalık mevcut GuidedTutorial açılır: elmaslar, gizli özellikler ve 1. Lig akademisi haber verilir. Görüldüğünde standart seen kaydı tutulur, onay vermeden kapatıp yenilemek tekrarlatmaz. Normal transfer tutorialı bilinmeyen kartı OVR artışı diye tanıtmaz ve olmayan yetenek açma düğmesine yöneltmez. scoutView haftalık gün hesabı için divisionCalendar taşır. Kontrol tests/test-prospect-teaser.cjs; görseller audits/prospect-teaser-mobile.png ve prospect-orange-mobile.png.

### Sevinç, Skyball ve kayıtlı tanıtımlar — 26 Ekim
Sayıdaki sideout mantıksal rotasyonu günceller fakat rotationMotion kutlamanın önüne geçmez: mevcut konum → sevinç/toplanma → yeni yerler. Libero değişimi kutlama sırasında başlamaz. match-template.html, deneme-modu.html ve mac.html birlikte günceldir. MatchCourtGuests hakem/yedekleri oyunculardan sonra, toptan önce çizer. Skyball simpleServeParts manşetin parça sırasını korur ve receive katman yolunu kullanır; kol başın üstüne sonradan eklenmez.
Gümüş kart sıcak ilk karttan belirgin çelik mavi kenar/başlık ve açık metalik isim alanıyla ayrılır; koyu temada okunur.
LegendaryUnlockPreview artık iframe veya legendary-showcase sahnesi açmaz. assets/preview-media içindeki 11 sessiz H.264 MP4 ve poster kullanılır. Gösterim açıldığı anda poster vardır; video normal biterken kapanır, kapatmada kaynak durdurulur, düşük harekette 2.6 saniye sabit poster vardır. Oyuncunun gerçek portresi/ismi başlıkta kalır; video, yeteneğin sabit temsilî oyun gösterimidir. Kamera native mobil -90 derece, 720×900 ve 30 FPS; 2× native çizimden 4 Mbps H.264 kaydedilir. Her yeteneğin ilgili hamlesi ayrı yakın kadrajla gösterilir; servislerde kamera çıkan topu takip eder. Top ve karakter aynı native ölçekte çizilmiştir. Loading pepper kaydı 640×520 boyutundadır. Klipler kişiye özel yeniden çizilmez; maç veya seçili kozmetikler için yeni sahne başlatılmaz.
Üretim: node tools/build/version-assets.cjs ile native paylaşılan pozları eşitle, ardından node tools/build/build-native-preview-media.cjs ile kaydet, sonra node tools/build/version-assets.cjs ile referansları sürümle. Kayıt kaynağı lab srcdoc içindeki oyunla eşitlenmiş native poz/draw fonksiyonlarıdır; laboratuvar yalnız derleme sırasında kullanılır. sourceHash manifestte tutulur; her klibin ayrıca video içeriğinden revision anahtarı vardır, yeniden kodlama tarayıcı önbelleğini yeniler. Manifest süresi gerçek kodlanmış video süresidir. Üretimde lab/maç motoru çalışmaz; görüntü MediaRecorder ile bir kere üretilir. bootPepper=1&captureMedia=1 yalnız kayıt aracıdır.
Kontrol: tests/test-celebration-sky-layers.cjs, tests/test-standing-and-sky-serve.cjs, tests/test-legendary-unlock-preview.cjs ve tests/test-card-tiers-and-prospects.cjs. Eski tests/test-point-celebrations.cjs mevcut hop:0 davranışına rağmen kazananın zıplamasını ve üç farklı poz bekler; bu görevde kutlama çeşitleri değiştirilmemiştir.

### Tasarım dosyasında legendary açılışı
player-card-design-lab-v3.html#legendary-unlock-design-lab içinde 11 yetenekli seçici ve Legendary açılışını göster düğmesi vardır. Üretimdeki LegendaryUnlockPreview, PlayerSkills ve PreviewMedia aynen kullanılır; oyun motoru/maç iframe'i ve kayıt mutasyonu yoktur. Pencere stilleri styles/game/bal-stage.css içinden styles/game/legendary-unlock-preview.css dosyasına taşınıp iki sayfada ortak yüklenir. Oyuncu lab için bellek içi örnektir. Kontrol tests/test-legendary-design-lab.cjs; görsel audits/legendary-design-lab-mobile.png.

### Kamp dönüşünde kademe geçişi — 26 Ekim
Kamp dönüş kartı da yerel yıldızları ve kademe renklerini kullanır. Üçüncü yıldız tamamlanınca siyah → gümüş → altın → mor görünümüne geçer, yeni kademenin yıldızları boş başlar. Toplam kamp ve kazanılan özellikler korunur. Kısa parlama kartı taşımadan geçişi belirtir; azaltılmış harekette doğrudan sonuç görünür. Mor üst sınır ve gerçek elit başlangıcı mevcut kuralları korur. Kontrol: tests/test-camp-tier-return.cjs (6/12/18 kamp ve azaltılmış hareket); görsel audits/camp-silver-tier-return.png. Yakın kayıtların üretim ve lab doğrulaması: tests/test-legendary-unlock-preview.cjs, tests/test-legendary-design-lab.cjs.

### Kadraj, yükleme ve sayı müziği — 26 Ekim
Legendary kayıtları hamlenin sonucunu da içerir: file, oyuncu ve topun ulaştığı alan aynı native koordinatlarla görünür. Servis kamerası topu karşı sahaya takip eder; her klip bütün sahayı göstermek zorunda değildir. Kayıt sırasında labın 1000×620 saha önbelleği kullanılmaz; native saha 2× çizilir, böylece file/çizgiler karakterlerden farklı ölçeğe kaymaz. 720×900, 30 FPS korunur.
29 Ekim kararıyla loading ekranı yalnız IDLESPIKER ve yükleme yazısını gösterir; pepper alanı ve erken video scripti üretim girişinden çıkarılmıştır. Aşağıdaki video üretim bilgileri arşiv kaydıdır. Oyuncular önceki 1.4 yerine 1.12 kamera ölçeğinde küçüktür. İki 12 saniyelik kayıt birkaç pas içerir; her açılışta başlayan taraf değişir. Güncel kayıtta top yerine assets/mascot/5.png oyun baykuşu, ekrana dik olarak 22 native piksel boyunda kullanılır. İki oyuncu, mevcut mobil kamera ve pepper animasyonları korunur. Yükleme süresi videoyu bitirsin diye uzatılmaz.
Kamp dönüşünde üçüncü yıldız dolumu ardından 650 ms küçük parlama/ölçek vurgusu ve yeni kademenin boş yıldızlarının gelişi vardır. Her yeni kartta normal yetenekler için açma düğmesi zorlanmaz. Legendary ilk kez görülüyorsa bir kez açılır; seen kaydı oyuncuya değil yetenek kimliğine bağlıdır ve gösterim başlarken saklanır. Laboratuvarın bilinçli tekrar düğmesi bu kaydı engellemez.
Sayı müziği kazanan takımın kendi listesinden gelir. Tek şarkı o takımın iki sayısında bir, iki veya daha fazla şarkı her sayısında sırayla çalar. Profilde iki şarkı sınırı yoktur. İlk iki rakibe Carmen Uvertürü ve Taiko atanır. Müzikli sayı arasında servis öncesi bekleme 5.2 yerine 6.1 saniyedir; sevinç animasyonunun başlangıcı kendi celebrationDuration değerini kullanır. Sonraki rallide müzik mevcut fade ile kapanır.
Topluluk Yolculuğu ödül metinleri gerçek kazanımları söyler: bütçe durakları ayrı başarım/sponsor sistemi vaat etmez. Mevcut indirimler, medya hattı, profil çerçeveleri, gönderi ışık zemini, saha paketleri ve arena teması korunur. Boş video sırası artıları ince dolu kenar, sıcak yüzey, alt gölge ve basma tepkisiyle düğme görünür; karanlık tema eşleniği vardır.
Doğrulama: tests/test-preview-followup.cjs, tests/test-point-music-rules.cjs, tests/test-match-point-music.cjs, tests/test-team-point-audio.cjs, tests/test-camp-tier-return.cjs, tests/test-legendary-unlock-preview.cjs, tests/test-legendary-design-lab.cjs, tests/test-music-picker.cjs, tests/test-social-video-queue.cjs ve tests/test-social-journey-rules.cjs. İniş kareleri audits/skill-landing-*.png ve yükleme audits/boot-pepper-loading-mobile.png ile incelendi. Eski tests/test-audio-browser.cjs sesleri dizi indeksleriyle BGM sanır; mevcut ilk notifySound nesnesinde zaman ilerlemesini bekleyerek takılır. Bu görevde aynı varsayımı taşımayan gerçek Taiko/Carmen oynatım testi kullanılır.

### Kombine hücum kaydı: tek smaç yolu — 26 Ekim
Kombine hücumun lab/kayıt pozlaması native vectorAttackAge yolunu kullanır. authored-spike-arena ikinci kez gövde döndürüp poz basmaz; diğer yeteneklerin eşleştirmeleri korunur. Ana oyuncunun .43–.73 aralığındaki tek sıçraması .58 temasında tepeye ulaşır. Pasın hedefi her kare eski strikeContact ile hareket ettirilmez; üretimdeki MatchVectorCharacters.attackContact ile tepe anındaki el noktasına sabitlenir. Vuruştan sonra top aynı noktadan karşı sahaya devam eder. tools/build/build-native-preview-media.cjs --skill=sync-attack yalnız bu kaydı yeniler, diğer MP4 ve pepper kayıtlarına dokunmaz.
Kontrol: tests/test-sync-attack-recording.cjs tek tepe, tepedeki temas, sıfır temas farkı, ikinci pozlama olmaması ve gerçek MP4 seek karelerini doğrular. HTTP video test sunucusu Range isteklerini destekler; seek zamanı da doğrulanır. Görseller audits/sync-fixed-*.png. Eski genel tests/test-skill-lab.cjs daha önce 34 yetenek bekler; mevcut katalog 37 olduğundan kendi ilk katalog kontrolünde durur.

### Akademi: sandbox üzerinde menü — 26 Ekim
Akademi ana penceresinde salon küçük bir üst kart değildir: tüm pencerenin arka yüzeyini mevcut native iframe oluşturur. Üstte ortak sıcak kâğıt başlık/kapatma ve yatay genç seçimi, altta tek seçili gencin kompakt durum/ilerleme/konuşma-inceleme paneli yüzer. Uzun açıklamalar sahneyi kapatmaz; yön-yetenek konuşmaları ve kart incelemesi aynı mevcut küçük pencerelerde kalır. Ana pencerenin ikinci Tamam footerı gizlidir; üst kapatma ve Escape korunur. En dar/yatay ekranlarda paneller kendi içinde kayar, salon için ikinci renderer açılmaz.
Sahne oranını korumak için native çıktı canvasında object-fit:contain vardır: oyuncu, top, file ve ekipman esnetilmez/kesilmez. Kadrajın kalan yüzeyi salonun turkuaz arka planını sürdürür. Antrenman açıları, hareketler ve eğitim verileri değişmez. Konuşma salonun ilk yüklenmesinden önce açılırsa paused durumunda da ilk sabit kare hazırlanır; sohbet arka planı bu kareyi mevcut rendererden alır.
index.html?academyPreview=1 de aynı arka sahne/üst menü/alt bilgi düzenini dener. Kalabalık ve zaman ilerletme kontrolleri yalnız deneme ekranındaki Deneme çekmecesindedir; üretime taşınmaz. Mezunlar sekmesi mevcut listeyi ayrı panelde açar.
Kontrol: tests/test-academy-sandbox-overlay.cjs (320/390/1440 ve yatay, karanlık tema, inceleme/kapatma), tests/test-academy-overlay-preview.cjs (10 oyunculu gerçek salon ve deneme çekmecesi), tests/test-academy-conversation.cjs (görüşme fotoğrafı, seçim ve kayıt davranışları). Görseller audits/academy-sandbox-overlay-*.png ve academy-sandbox-preview.png.
Sahneye dokunma koordinatları object-fit alanının ölçek ve boşlukları çıkarılarak native 620×760 uzayına çevrilir; kenar boşluklarına dokunmak yanlış oyuncu/yeni genç açmaz. Genel tests/test-first-league-academy-browser.cjs akademi adımlarından sonra Ayarlar düğmesine tıklarken açık profileDialog engeline takıldı; bu görevde profil başlangıcı değiştirilmedi. Akademi özel yerleşim ve konuşma kontrolleri geçti.

### Yıldız–yetenek ilerlemesi: çalışan taslak — 26 Ekim
PlayerSkills.progression merkezi ayardır. Normal oyuncunun matchSkillsVersion=3 kaydı 6 yuva taşır: eski 0/Common, 1/Uncommon, 2/ilk Legendary, 3/Rare konumları korunur; 4/dördüncü normal ve 5/ikinci Legendary eklenir. Kamp durakları sıralı olarak normal 0/1/2/8, Legendary 3/14; son iki yuvanın en erken aşamaları 3/4 tür. Eski kayıtların ilk dört ID’si, kampları, statları ve kazanılmış elit görünümü korunur. İlk roster geçişinden önce idle-spiker-pre-skill-progression-v3 anahtarına bir defalık eski kadro kopyası alınır. Gerçek olmayan/atanmamış signature yeteneği normal havuza sokulmaz.
İkinci Legendary, seçilmiş yolda üç kamp ve toplam 14 kamp (Altın 1 yıldız) ister. Kamp çalışması Gümüş 1 yıldızdan itibaren 1. Lig’de oyuncu yetenek ayrıntısından seçilir; bitmeden yol değişirse üç kamp yeniden başlar. Öğrenilmiş ikinci yetenek bu düğmeden yeniden zar atılarak değiştirilmez. Kaydetme hatası oyuncunun önceki planını geri getirir. Akademide yön %25, normal skill %60, Legendary yolu %82 ilerlemede mevcut portreli konuşma ailesiyle sorulur; görülmüş soru otomatik tekrarlanmaz. Eğitimin süre/çevrimdışı işleyişi korunur.
Yeni akademi sonucu: elmasların %15/%25/%40 değeri artık altın mezuniyet ihtimalidir. Kalan ihtimalin %55’i gümüş, %45’i siyah sonuçtur. Rol gelişimi ve normal yetenek garanti; seçilen Legendary yolu her sonuçta korunur. Altın mezun 12 kamp ve hazır ikinci-yetenek çalışmasıyla gelir, yine 14 kamp gerekir. Gümüş/siyah mezun kamp çalışmasıyla ilerler. Potansiyel maskesi mezuniyette kalkar; eski potential profilinin +10 kapasitesi academyCapBonus olarak korunur ve kazanılan özelliklere yeterli kamp kapasitesi sağlanır.
Kamp hazırlığına yumuşak bir yol eklendi: 27 Ekim düzeltmesiyle her kamp sayısında kart seviyesi 8 + 3 × mevcut kamp sayısı hazırlık sayılır. Aşama hedefi bu yolu kapatmaz; stat/seviye sınırına yakınlık yolu da devam eder; renk için sert lig kilidi yoktur. 6 yuva, kamp başına yarım yıldız/+30 kapasite, 3 oyun günü ve mevcut organizasyon indirimi korunur. Akademi/transfer tüm kurallarda aynı kümülatif kamp sayısını kullanır.
Yetenek kartı mevcut etiket/ayrıntı ailesini kullanır; yalnız açık yetenekler ve sıradaki önemli durak gösterilir. Transfer özeti mevcut üç nadir etiket sınırını korur. Nadir Legendary ağırlıkları yalnız yeni adayın yatkınlığını etkiler; maç gücü/aktivasyon olasılığına ekstra üstünlük eklemez. Default ikinci yetenek mümkünse servis/ralli tamamlayıcısıdır. Libero ilk Pancake, ikinci Zor Toplara Pas yolunu kullanabilir: pasör ilk teması yaptığında bu yeteneği açık libero acil ikinci teması devralır. Legendary yalnız mevcut zor-top koşulunda tetiklenir; manşet pas pozu kullanılır.
İki Legendary aynı oyuncunun aynı top-temas fırsatında üst üste tetiklenmez. Mevcut global cooldown/ralli sınırı korunur; fırsat kimliği maç olaylarında izlenir. Maç sahiplik kontrolü altı yuva için hızlı yol kullanır, her kontrol için UI metni/locale hesabı yapılmaz.
İsimli yeni elit transferler 6. aşamadan itibaren havuza girer. Daha önce alınmış/eldeki teklifler silinmez. Elit Oyuncu Bağlantıları ek yükseltmesi de 6. aşamaya bağlanır; önceden alınmış seviyeler kayıtta tutulur ve açıklaması hangi aşamada etkinleşeceğini belirtir. Signature için ayrı signatureProgress ve signatureState vardır; yeni hareket/effect henüz tanımlanmadığı için sahte signature gösterilmez. Gerçek oyun ligleri şu an 1–4; 5–8 için hedef ayarlar hazırlanmıştır, yeni fikstür/terfi eklenmemiştir.
Hesap tools/audits/audit-skill-progression-draft.cjs ile tekrar üretilebilir; yedi oyuncu, gerçek kart yükseltme ve kamp fiyat/süre API’leriyle kaynak maliyeti ve altı kamp yuvası simüle edilir. Denge raporu docs/SKILL-PROGRESSION-DRAFT.md ve audits/skill-progression-draft.json; üç hazırlık katsayısı denenip +3 seçilmiştir. Oyuncunun vardiya/maç/diğer harcamaları nedeniyle hesap alt sınırdır. Mevcut ara organizasyon indirimleri gün sınırında yuvarlanır; model maksimum indirimi iki gün olarak kullanır.
Kontrol: tests/test-draft-skill-progression.cjs (400 kayıt, altı yuva, aşamalar, üç kamp, mezun renkleri, eski elit ve 6. aşama), tests/test-camp-skill-rules.cjs (3750 durum ve gerçek kamp/transfer), tests/test-draft-skill-browser.cjs (gerçek çalışma seçimi, hata geri alma, üçüncü soru, altın mezuniyet ve yenileme), tests/test-two-legendary-draft-match.cjs (aynı temasta çifte tetik yok, libero acil pası, altı biten maçta ikinci yetenek kullanımı), tests/test-first-league-academy.cjs ve tarayıcı karşılığı, tests/test-transfer-camp-balance.cjs, tests/test-camp-rebalance.cjs, tests/test-card-tiers-and-prospects.cjs. Eski tests/test-scout-catalog-balance.cjs mevcut config’in .55/.75/.78/.78 değerleri yerine .25/.45/.50/.55 beklediği için ilk konfigürasyon kontrolünde durur; bu görevde katkılı katalog oranları değiştirilmedi.

## Animation lab: kalkan ve duman denemesi — 26 Ekim 2026

Yalnız skill-animation-lab.html içinde blok temasında 0,38 saniyelik kalkan denenir. assets/effects/shield.svg atlasının orta sütun ikinci satırı assets/effects/lab-block-shield.svg olarak ayrılmıştır; pembe zemin kaldırılmış, iç boşluklar şeffaftır. Saha dönüşü telafi edilir; simge ekranda dik kalır. Deney aura mevcut karartmayı korur, assets/effects/Smoke30Frames.png dosyasının 6×5 karelerini takım accent renginde kullanır. Duman atlası renk başına önbelleğe alınır. Sandbox izinleri genişletilmez; yerel dosyada çalışması için atlas scripts/game/lab-smoke-data.js içinde gömülüdür. Üretim maçı ve Legendary kayıtları bu denemeden etkilenmez. Görsel kontroller: audits/lab-block-shield.png ve audits/lab-smoke-aura.png.

## Ortam assetleri denemesi — 26 Ekim 2026

Kullanıcının assets/sources/artwork/vector_tiles.svg atlasında işaretlediği parke, ahşap kutular ve koyu koltuk oyunda kullanılır. assets/environment altındaki kırpımların kaynağı ve koordinatları tools/build/extract-environment-tiles.cjs içindedir. 27 Ekim kararıyla atlas parkeleri yalnız akademi salonunda kullanılır. Mahalle ve diğer maç sahaları eski sade zemin/ince parke çizgilerine döner; mahallede hakem hâlâ yoktur; özel panelli/köşeli sahalar korunur. Takım renkli saha kenarları ve çizgileri dokunun üstünde kalır. Akademide kutular oyun çizgileri dışında depolama köşesindedir. Bölgesel ve sonrasında yeni koltuk mevcut hakemin altında, mevcut hareketleri korunarak çizilir; saha yanındaki isim koltukla çakışmaz. Yerel dosya ve canvas dışa aktarma için küçük kırpımlar scripts/game/environment-tile-data.js içinde gömülür; atlas kare başına yeniden işlenmez, parke deseni önbelleklidir. İlgili görsel doğrulamalar: audits/environment-mahalle-parquet.png, audits/environment-chair-court.png, audits/environment-academy-storage.png; tests/test-environment-tiles.cjs.

## Oyuncu Merkezi ve akademi zemini — 26 Ekim 2026

Transfer Merkezi artık Oyuncu Merkezi olarak adlandırılır. 1. Lig’den itibaren Akademi, bu menünün ana seçenekleri içindedir; ayrı Takım/Kulüp akademi kısayolu yoktur. Kurulum aynı düğmeden yapılır; modal kapanınca mevcut merkeze dönülür. Akademi salonunun parke tabakasına oyuncuları ayırmak için hafif koyu nötr ton uygulanır; ekipman, oyuncu ve toplar karartılmaz.

## Kaydırma sınırı fiziği ve doğal aura seçenekleri — 27 Ekim 2026

Dikey menülerin dokunmatik sınır esnemesi scripts/game/scroll-spring.js ile ortaklaşır. İç bölgede tarayıcının scrollTop ve momentumu korunur; dışa sürüklemede 0,55 katsayılı rubber-band eğrisi uygulanır. Bırakınca mevcut görsel hız korunarak analitik sönümlü yayla geri dönülür. Fare tekeri, yatay talimat hattı ve maç canvası değiştirilmez. iOS/iPadOS kendi esnemesini kullanır; aynı anda ikinci efekt eklenmez. Reduced-motion açıkken özel esneme yoktur. Modal kapanması, sekme değişimi, blur ve resize geçici translate değerlerini temizler; sabit gezinme öğeleri hareket ettirilmez. Test: tests/test-scroll-spring.cjs.

Animation lab’de Deney aura için İnce duman / Hareket izi / Işıklı aura seçicisi bulunur. Parçalar oyuncunun geçmiş dünya konumlarından çıkar, doğdukları yerde ilerler ve kendi ömründe söner; oyuncuya yapışık dönen bulut kullanılmaz. En fazla 56 parçacık, renk başına önbellek, duraklatmada sabit görüntü ve seek/loopta temizleme vardır. assets/effects/window_h_noise.png saydam maskesi üçüncü seçenekte yumuşak takım ışığıdır; keskin kenarı feather edilir. Karakter ve top tekrar ön planda çizilir. Üretim aura/maçları değişmez. Test: tests/test-lab-aura-emission.cjs; audits/aura-natural-{soft,trail,light}.png.
Doğrulama notu: tests/test-social-unified-scroll.cjs mevcut başlık/tekerlek konumu assertionında başarısız; yeni scripts/game/scroll-spring.js tamamen engellenerek yapılan aynı testte de aynı hata tekrarlandı. Yeni dokunmatik sınır fiziğinin ayrı testi geçer; bu eski sosyal test sonucu tamamlanmış sayılmaz.

## Kalkan alternatifleri, kamp ve yükseltme, rakip dosyası — 27 Ekim 2026

- Animation lab’de Blok kalkanı seçicisi: assets/effects/shield.svg atlasının 12 şekli (pembe zemin yok) ve assets/effects/shieldWhite_Edit.png için takım rengi/buz mavisi/sıcak altın. Üretim maçına uygulanmaz. Kanıt: audits/shield-alternatives-contact-sheet.png.
- Atlas parkeleri yalnız akademidedir. Normal maç zemini eski çizimindedir; koltuk/kutu denemeleri korunur.
- Kamp hazırlığı artık lig hedefinde kesilmez. Her kamp +30 özellik sınırı ve yarım yıldız; 6/12/18 adımda renk değişir ve yerel yıldızlar sıfırlanır. Toplam seviye ve cap sıfırlanmaz. Kamp/özellik/level sınırında ödeme yapılmaz. AP için BAL maliyetine 1 + 0,003 × (level−1) katsayısı eklendi; aynı OVR’de küçük fiyat ilerlemesi vardır. Aynı seviye/özellik/indirim aynı fiyatı verir; farklı OVR veya kısmi kazanç farklı fiyat verebilir. Tüm cap ve hazırlık tablosu docs/CAMP-CAP-AUDIT.md, 875 durum/160780 seviye kontrolü audits/camp-cap-matrix.json. docs/SKILL-PROGRESSION-DRAFT.md hesapları yeniden üretildi.
- Hızlı yükseltme düğmesi ve portresi DOM içinde korunur; yalnız değişen stat/skill/cap güncellenir. Portre önündeki sarı geri bildirim 1,8 saniyelik seri boyunca tek kalır ve toplam seviyeyi/OVR/özellik kazancını biriktirir. Her tıklamada kart yeniden parlatılmaz.
- İki Legendary yolu olan kart ilk gümüş geçişinde ikinci gizli yetenek potansiyelini küçük mor işaretle gösterir. Yetenek doğrudan verilmez; Altın 1 yıldız ve çalışma koşulu korunur. Kamp dönüşündeki işaret renk geçişinden sonra yumuşakça belirir; görünmüş Legendary videosu tekrar açılmaz.
- Melis Arıgöl gibi specialCharacter rakipler maç öncesinde gerçek portre, isim, rol ve mevcut Legendary açıklamasıyla kısa Rakip Dosyası yüzeyi alır. Etraf kararır; konfeti/abartılı slogan yoktur. 4,5 saniye sonra veya Devam ile kapanır; mevcut takım tanıtım sayacı bu sırada durur. İptal/atla overlay timerını temizler. Kanıt: audits/rival-dossier-mobile.png.
Kontroller: tests/test-upgrade-and-rival-dossier.cjs, tests/test-lab-shield-alternatives.cjs, tests/test-camp-tier-return.cjs (ikinci potansiyelin kilitli kaldığı da doğrulanır), tests/test-card-upgrades.cjs, tests/test-camp-rebalance.cjs, tests/test-draft-skill-progression.cjs, tests/test-transfer-camp-balance.cjs, tests/test-camp-skill-rules.cjs ve tests/test-environment-tiles.cjs geçti. Eski tests/test-match-intro.cjs dil seçimini hazırlamadığı için languageChoice penceresinde durur; yeni rakip dosyası gerçek kadro ve geçerli profille ayrı tarayıcı testinde doğrulandı.

## Kalkanın oyuncuya bağlanması — 27 Ekim 2026

Lab blok kalkanları artık sabit top temas koordinatına çizilmez. Blokçunun gerçek konumuna, sıçrama yüksekliğine ve baktığı açıya bağlanır; normal kalkan oyuncunun 29 dünya birimi önündedir. İkili/üçlü blokta her blokçunun önü ayrı izlenir. assets/effects/shieldWhite_Edit.png üç renkli Çevre kalkanı seçeneğidir: oyuncu merkezinde 76–84 birimlik saydam koruma kabuğu olarak büyür; portreyi kapatmaz, aynı kullanıcı görseli karakterin gerisinde ve ince ön saydamlıkta kullanılır. Top en önde korunur. Ayrı bir daire çizilmez. Kanıt: audits/shield-edited-around-player.png ve güncel alternatif tablosu; tests/test-lab-shield-alternatives.cjs merkez/ön hizasını da doğrular.

## Aura ve çevre kalkanı baş merkezi — 27 Ekim 2026

Lab’de üç aura ve shieldWhite_Edit çevre kalkanı, gövde/oyuncu konumu yerine native head parçasının merkezine bağlanır. Merkez, başın poz boyutu/pivot/dönüşü ve çizim anındaki gerçek canvas matrisiyle dünya koordinatına çevrilir; oyuncu açısı, beden hareketi ve sıçrama dönüşümü dahildir. Sadece elin yeniden çizildiği katman merkezi değiştirmez. Duman baş merkezinden çıkar ve eski parçalar dünya içinde dağılmayı sürdürür. Normal ön blok kalkanlarının konumu korunur.

## Lab top gölgesi — 27 Ekim 2026

Animation lab’de topun eski dolu elips gölgesi yerine assets/effects/circle_rings_a.png denenir. Görsel koyu saha gölgesine renklendirilir ve zemine yatık çizilir; top yükseldikçe biraz genişler/silikleşir. Merkez topun zemin x/y koordinatıdır, z yüksekliği gölgeyi havaya kaldırmaz. Yalnız lab srcdoc katmanına uygulanır, gerçek maçın gölgesi değişmez.

## Blok kalkanı durduruldu; yeni görüş maskesi — 27 Ekim 2026

Kullanıcı blok kalkanı fikrini şimdilik bıraktı: lab seçicisi ve blok efektleri kapalı, eski alternatifler yalnız arşivde. Lab’de Kort Görüşü aydınlık alanı assets/effects/circle_rings_b_streaks.png saydamlığıyla açılır; çevresi karanlık ve gerçek saha/oyuncu içeriği korunur. assets/effects/circle_rings_a.png top gölgesi artık yatık elips değil eşit en-boylu tam dairedir; zemin merkezi değişmez. Üretim maçına aktarılmadı.

## Lab ışık ve gölge malzemeleri — 27 Ekim 2026

Takımın Kalbi ana dalgası ve takım arkadaşlarının ışığı, aura ile aynı assets/effects/window_h_noise.png maskesini kullanır. Dalga zamanlaması/karartma ve karşıt takım rengi mantığı korunur; ışık baş merkezinden çıkar. assets/effects/circle_rings_a.png top gölgesi test için kırmızıdır (#d9333e), tam daire ve zemine bağlıdır. Oyuncuların eski elips gölgesi assets/effects/window_g_blur.png ile değiştirilir; koyu renge dönüştürülüp oyuncu sıçramasından önce zemine çizilir. Hepsi yalnız animation lab’de; üretim sahası etkilenmez.

Kort Görüşü için son kullanıcı seçimi assets/effects/window_h_blur.png: circle_rings_b_streaks yerine yumuşak yatay pencere maskesi kullanılır. Önceki streaks görünümü güncel değildir.

Lab top gölgesinin son asset seçimi assets/effects/window_h.png (27 Ekim). Önceki circle_rings_a yerine kullanılır; kırmızı deneme rengi, eşit en-boy ve zemin konumu korunur.

Animation lab’de Oyuncu tanıtımı düğmesi, aynı arena içinde oyunun gerçek MatchIntro/Rakip Dosyası bileşenini açar. Tanıtımı tekrar oynat ve Yetenek sahasına dön vardır. Önizleme index.html?rivalIntroPreview=1 ile gerçek görünümü kullanır; localStorage/sessionStorage bellekte izole edildiğinden kullanıcının oyun kaydı değişmez. Masaüstünde de 390 px mobil genişlik korunur. Doğrulama: tests/test-rival-intro-lab.cjs ve audits/rival-intro-animation-lab.png.

## Sahada küçük rakip tanıtımı, gölge hilesi ve Pancake — 27 Ekim 2026

Önceki büyük Rakip Dosyası penceresi otomatik açılmaz. Özel oyuncu gerçek maç başlayınca sahadaki karakterinin yanında 172 px küçük etiketle tanıtılır; isim ve gerçek Legendary adı vardır, portreli modal yoktur. Saha hafif kararır ve o oyuncu önde kalır; 3,4 saniye boyunca ralli bekler, sonra normal devam eder. İptal tuşu vardır. Lab oyuncu tanıtımı da aynı gerçek maç katmanını kullanır.

Hileler içinde Top gölgesi Siyah/Kırmızı anahtarı vardır. Tercih kaydolur, açık maç iframeine de iletilir; gerçek maçtaki top gölgesinin rengi değişir. Oyuncu gölgelerini etkilemez.

Pancake vektör ve yedek çiziminde yalnız seçilen elin kol/forması manşet pozundadır, diğer kol dinlenme pozunda kalır. Kurtarış eline göre temas hizası seçilir; sol/sağ el ayrı doğrulanır. Gerçek maç ve animation lab aynı vektör poz yardımcısını kullanır. Kontroller: tests/test-shadow-toggle-pancake.cjs ve tests/test-rival-intro-lab.cjs.

## Tanıtım önizlemesi doğrudan yetenek sahasında — 27 Ekim 2026

Lab Oyuncu tanıtımı düğmesi artık mevcut matchPreview srcdoc sahasını kullanır. index/mac URL’sine gitmez, ek iframe açmaz. Oyundaki küçük etiket ortak scripts/game/rival-callout-ui.js bileşenidir; başlık/renk/tipografi aynı kalır. Dar sahada etiket oyuncunun boş olan yanına, daralabilen genişlikle yerleşir; karakterin üstünü kapatmaz. Tekrar oynat / Tanıtımı kapat aynı bölümde kalır. Oyun kaydı değişmez. Eski ayrı oyun açan lab önizlemesi kaldırıldı. tests/test-rival-intro-lab.cjs yeni navigasyon ve iframe olmadığını da doğrular.

## Tanıtım yalnız lab; isteğe bağlı maç isimleri — 27 Ekim 2026 (aşağıdaki yeni kararla güncellendi)

Kullanıcı oyuncu tanıtımını henüz üretime istemiyor: mac.html scripts/game/match-rival-callout.js dosyasını yüklemez. Küçük etiket/karartma/duraklama yalnız animation lab düğmesinde kalır. Gerçek maçta otomatik tanıtım yoktur.

Hilelerde Oyuncu isimleri ve Kırmızı top gölgesi iki ayrı anahtardır. Yeni kayıtta ikisi de kapalıdır: isim yerine mevcut forma numarası, gölgede standart siyah görünür. Oyuncu isimleri açılırsa gerçek kadro adı + soyad baş harfi, sahanın mobil dönüşüne uygun yatay küçük açık renkli etiketle karakterin altında gösterilir; uzun isimler kısaltılır. İki takım da kapsanır, hakem/yedek için boş etiket üretilmez. Seçimler ayrı kaydolur ve açık maç iframeine de iletilir.
Lab top gölgesi de açılışta kayıtlı Siyah/Kırmızı tercihini okur; tercih yoksa siyah başlar. Kontroller: tests/test-optional-match-names.cjs (yeni kayıtta iki anahtar kapalı, gerçek kadro adları, kalıcılık, üretim tanıtımı yok), tests/test-rival-intro-lab.cjs ve tests/test-lab-vision-shadow.cjs geçti.

## Güncel tanıtım ve Ortak Tempo — 27 Ekim 2026

Son kullanıcı kararı önceki yalnız-lab kararının yerini alır: Oyuncu tanıtımları Hileler içinde ayrı anahtardır ve varsayılan kapalıdır. Açılırsa özel rakip gerçek maçta karakterinin yanında, gerçek portresi ve Legendary adıyla görünür. Ortak etiket bileşeni lab'de de kullanılır. Giriş 390 ms, çıkış 230 ms; reduced-motion tercihinde anlıktır. Saha hafif kararır, oyuncu önde kalır; 3,4 saniye sonra ralli devam eder. İsim ve kırmızı gölge tercihleri ayrı kalır. Kanıt: audits/portrait-intro-mobile.png, audits/portrait-intro-court.png ve audits/rival-intro-animation-lab.png.

Ortak Tempo artık periyodik lazer/AP çarpanı değildir. Standart hatların her birini mevcut kapasitesiyle çoğaltır; toplam standart kapasite iki kat olur. Medya hattı çoğalmaz. İlk ek özellikte (koordinatör seviye 6) açılır; yeni satın alma sınırı 6, eski 7–10 seviyeli kayıtlar korunur. Çoklu hat başlığı kompakt toplam sayıyı gösterir, kapasiteler açıklamada kalır. Kanıt: audits/tempo-doubled-lanes.png.

Saf oda etkileri bağımlılık anahtarıyla, lig fikstürleri sezon anahtarıyla önbelleklenir; dışarıya verilen diziler kopyadır. Hat eşleme 120 ms ile sınırlıdır; gerçek oda değişimi zorunlu eşleme yapar. Hareket yolları geometri değişene kadar tekrar kullanılır. AP teslimi ve çevrimdışı hesap azaltılmaz. Kontrollü yerel yoğun testte JavaScript süresi 1806 ms'den 608 ms'ye indi; cihaz FPS garantisi değildir. Yöntem ve sınırlar docs/RUNTIME-PERFORMANCE-AUDIT.md içindedir. tests/test-tempo-cache-rules.cjs, tests/test-portrait-intro-tempo.cjs, tests/test-flow-rules-debug.cjs, tests/test-flow-settlement.cjs, tests/test-flow-capacity.cjs, tests/test-flow-amplifiers.cjs, tests/test-optional-match-names.cjs, tests/test-shadow-toggle-pancake.cjs ve tests/test-rival-intro-lab.cjs geçti.

## Video sırası, kaydırma ve ayarlar; son maç maskeleri — 27 Ekim 2026

- Son sıradaki video bittiğinde yeni manuel taslak geçmiş bitiş saatinden değil şimdiden hazırlanır. Hazır manuel taslağa + eklemek paylaşım yapmaz; yalnız sırayı doldurur. Hazırlanırken sıraya alınan videolar, maç/çevrimdışı dahil, otomatik tamamlanır. Hazır manuel taslağı bekletme işareti kayıtla korunur. tests/test-social-video-queue.cjs ve tests/test-social-match-offline.cjs bunu doğrular.
- Kök sayfanın üst sınırında aşağı çekme tarayıcıya bırakılır; kulüp kartları spring ile aşağı taşınmaz. İç pencerelerin esnemesi korunur. Kulüp yatay sürükleme alanı dokunmatik dikey kaydırmaya ve tarayıcının desteklediği yenileme hareketine izin verir. Tam ekran/PWA tarayıcı desteği ayrıca değişebilir; zorla reload eklenmez.
- Ayarlar sabit başlık ve ayrı kaydırılan içerik kullanır. Kapatma tuşu başlık içindedir; Ekran ve uygulama grubu içerikte kalır. Ses/titreşim anahtarlarının inset değerleri sıfırlanır. 320 ve 390 px ekranlarda çakışma ve kapatma doğrulandı. Kanıt: audits/settings-fixed-header-mobile.png; tests/test-refresh-settings.cjs ve tests/test-scroll-spring.cjs.
- Başkent Akademi sahası sıcak ahşap (#c6ae8b/#c1a783) ve mat mavi-gri çevre (#526c78) kullanır. Arma/kadro yapısı değişmez. Kanıt: audits/baskent-court-palette.png.
- Kazandık/kaybettik sonuç karartması geniş box-shadow yerine gerçek iframe viewport katmanıdır. Ana pencere iframe dışında kalan safe-area boşluklarını da karartır; sonuçta tam ekran düğmesi gizlenir. Açılış/kapanışta sonuç sınıfı temizlenir. Kanıt: audits/fullscreen-result-backdrop.png.
- Son seçilen maskeler artık gerçek maçta da etkindir: top assets/effects/window_h.png, oyuncu assets/effects/window_g_blur.png, Kort Görüşü assets/effects/window_h_blur.png, aura ve Takımın Kalbi assets/effects/window_h_noise.png. Topun siyah/kırmızı seçimi sadece rengi değiştirir; iki renkte de eşit genişlik/yükseklik, zemine bağlı maskedir. Işıklar native baş merkeziyle hizalanır. Renk maskeleri önbelleklenir; kaynaklar file:// canvas güvenliği için gömülür ve tools/build/version-assets.cjs ile yeniden üretilir. Kalkanlar kapalı kalır. Lab kendi son efekt varyantlarını korur.
- Ortak Tempo üretimde standart hatları ikiye katlar; blok açıklaması bunu söyler ve eski yanıltıcı 1/5 etiketi yerine Açık gösterir. tests/test-final-masks-result.cjs gerçek blok metnini de doğrular. tests/test-shadow-toggle-pancake.cjs, tests/test-lab-vision-shadow.cjs, tests/test-portrait-intro-tempo.cjs ve tests/test-fullscreen-layout.cjs geçti.
- Eski tests/test-club-pan.cjs görsel/touch bölümüne gelmeden, yeni yükseltmede bekleme süresi bekleyen eski kural assertionında durur (satır 12). Bu değişiklik RoomRules/BalRules bekleme kurallarını değiştirmez; testin bütünü geçmiş sayılmadı.
Ek doğrulama: tests/test-app-display.cjs geçti. Eski tests/test-social-publishing.cjs / tests/test-social-studio.cjs dil seçimini hazırlamadığından bootScreen beklemesinde zaman aşımına uğradı; bu test geçmiş sayılmaz. Video sırası ve maç/çevrimdışı yayın akışları güncel dil hazırlığı kullanan iki ayrı testte geçti.

## Kulüp kartı hareketi, kademeli Ortak Tempo ve hile başlangıcı — 27 Ekim 2026

- Yenileme için aşağı çekme lig kartındaki arma üzerinden de başlamalıdır. Kulüp/lig/maç önizlemesi kapları overflow:clip kullanır; dekoratif kırpma gizli scroll alanı yaratmaz. Arma görselleri draggable=false, lig kartında metin seçimi/görsel sürükleme kapalı ve touch-action:pan-y pinch-zoom. Kartın normal dokunma işlevi korunur. tests/test-refresh-settings.cjs artık hareketi doğrudan nextMatchHomeBadge üzerinden başlatır, kapların overflow türünü de denetler.
- Son kullanıcı kararı önceki tam kapasitede çoğaltma kararını değiştirir: Ortak Tempo 6–10 seviyelerinde ek standart hatları 1/5, 2/5, 3/5, 4/5, 5/5 kapasiteye çıkarır. Her yeni hattın kapasitesi bağımsızdır; ana hatların kapasitesini azaltmaz. Medya hatları değişmez. Blok normal ek özellik seviye sayacını gösterir. tests/test-tempo-cache-rules.cjs beş kademeyi, farklı mevcut hat kombinasyonlarında üretim oranlarını ve yeniden yüklemeyi doğrular.
- + işlemi mevcut taslağın queued durumunu değiştirmez. Manuel hazırlanmış taslak Paylaş ile gönderilir; sıradan başlamış işler otomatik paylaşılır. Böylece + tıklaması hazır taslağı yayına çevirmez. queueVersion:2 kaydı manuel/sıra kökenini korur; eski kayıtta sıra boşsa hazır kalan video manuel kabul edilir, kayıtlı gerçek sıranın çevrimdışı ilerlemesi korunur. tests/test-social-video-queue.cjs eski kayıt, yeniden giriş ve tekrar + senaryosunu kapsar; tests/test-social-match-offline.cjs gerçek sıra işlemlerini kapsar. Önceki manualReadyHold yaklaşımının yerini alır.
- Oyuna her yeni ana sayfa girişinde hile anahtarları kapalı başlar: isimler, kırmızı gölge ve özel rakip tanıtımları. Hızlı test zaten sayfa başında pasiftir. Normal ses/tema/ilerleme tercihleri etkilenmez. Alt iframe açılması ana oyunun açık hile seçimini sıfırlamaz.
- İsim etiketi açıldığında rakip takım üstte, bizim takım altta görünür. Native sahanın -90 derece dönüşünde rakibe x+35, bize x-35 uygulanır; yazı yatay kalır. tests/test-optional-match-names.cjs eski açık tercihlerle açılışın kapalı olduğunu ve iki etiket tarafını doğrular.

## Sabit başarım başlığı ve otomatik video sırası — 27 Ekim 2026

Başarımlar ayarlar menüsündeki sabit başlık/ayrı kaydırılan içerik düzenini kullanır. Çarpı, başlık ve üst etiket sabit; özet/filtre/listesi achievements-scroll içinde kayar. Bildirimden belirli başarıma yönlendirme de bu iç alanı kaydırır. Mevcut renk ve kart ölçüleri korunur. tests/test-achievements-fixed-close.cjs 320/390 px normal ve tam ekran düzenlerinde tuşun koordinatlarının değişmediğini ve kapanabildiğini doğrular; tests/test-regional-achievements-browser.cjs filtreler ve hedef kart akışını doğrular. Kanıt: audits/achievements-fixed-close-mobile.png.

Otomatik sıra için önceki aşırı kısıtlı karar düzeltilmiştir: + hazırlanmakta olan ilk gönderiyi de otomatik sıraya dahil eder. Zaten hazır ve manuel bekleyen gönderinin queued durumu değiştirilmez; sırada başlayan queued işler kendi süreleri dolunca otomatik paylaşılır. Böylece hazırlık sırasında video eklenen sıra manuel Paylaş gerektirmeden ilerler, ancak hazır gönderide + anlık ödül vermez. queueVersion:2 eski boş-sıra kayıt düzeltmesi korunur. tests/test-social-video-queue.cjs dört işin otomatik bitişini, sıranın durmasını ve eski kayıtla yeniden girişte + kullanmayı birlikte doğrular; tests/test-social-match-offline.cjs maç ve çevrimdışı ilerleme için geçti.

## Yoğun talimat akışında sabit çizim bütçesi — 27 Ekim 2026 (reddedildi; güncel değil)

Talimat sayısı ile hareketli HTML sayısı ayrıdır. scripts/game/menu.js gerçek kazanç makbuzlarını eski rota/zamanlama ile işlemeyi sürdürür; ekranda en fazla 36 paket animasyonu vardır (18 otomatik, 6 medya, 12 manuel). Hat başına otomatik/medya 3, manuel 2 görsel sınırı vardır. Böylece otomatik yoğunluk manuel veya medya için ayrılmış görselleri tüketmez. Kapasiteye sığmayan kazançlı paketlerin DOM öğesi yoktur ama varış/AP/bütçe işlemleri aynen sürer; görsel-only taşma ek mali yük oluşturmaz. Tüp sayısı/çerçeve/renk ailesi değişmez.

Biten span/animasyonlar temizlenir ve en fazla 36 öğelik havuzda tekrar kullanılır. Yeniden kullanımda eski otomatik/manuel/medya sınıfları ve stiller temizlenir. Kritik varışın aynı departmana üst üste gereksiz timer/animasyon açması önlenir; yalnız görünür departman efekt alır. MenuUI.flowMetrics() çizilen/mantıksal/havuz/sınır sayaçlarını kontrol için sunar.

Altı standart hatlı yerel karşılaştırmada 7537d73 scripts/game/menu.js ile 114 hareketli öğe / 2926 workflow DOM değişikliği, yeni sürümde 30 öğe / 1049 değişiklik ölçüldü. Toplam task süresi 3276→2990 ms, JS 1006→963 ms. Bu tek yerel örnektir; telefon FPS garantisi değildir. docs/RUNTIME-PERFORMANCE-AUDIT.md, tools/audits/audit-flow-density.cjs ve audits/flow-density-*.json yöntemi kaydeder.

Doğrulama: tests/test-flow-density-budget.cjs yoğun altı hat + manuel + medya senaryosunda 33 görsel/100 çizilmeyen mantıksal paket gördü; en fazla 36 düğüm oluşturuldu, varış sonrası AP/bütçe tam eşleşti, iki kez durdurma tekrar ödeme yapmadı ve havuz sınıfları temiz kullandı. tests/test-flow-settlement.cjs, tests/test-flow-capacity.cjs ve tests/test-flow-amplifiers.cjs geçti. Görsel kanıt: audits/flow-density-bounded-mobile.png.

## Gerçek otomatik video kuyruğu — 27 Ekim 2026

Önceki manuel taslağı sıranın önünde bekletme davranışı kaldırıldı. Video sırası açıkken (extraQueue > 0) boş sırada jobs boş kalır; prepareNext yalnız gerçek bir queue girdisini tüketerek iş başlatır. + boşken ilk videoyu tam süreyle hemen hazırlamaya başlar; doluyken yalnız sıraya ekler. Ana düğme boşken Video ekle, çalışırken Sırayı doldur der ve boş slotların tamamını doldurur. Tamamlanan video otomatik yayımlanır; sonraki iş öncekinin bitiş anından başlar. Son video bittiğinde ek manuel taslak üretilmez, tüm slotlar tıklanabilir + olur. Boş sıra baykuş işareti ancak jobs ve queue ikisi de boşken açılır.

queueVersion:3 eski hazır ve manuel kalmış hayalet taslağı kuyruk açıkken temizler; gerçek queued işler, benzersiz job kimlikleri ve tamamlanan paylaşımlar korunur. Yeni sürümde + anında takipçi/ödül vermez; kazanç yalnız hazırlık süresinin sonunda oluşur. Sıra kilidi açılmadan önceki manuel gönderi döngüsü korunur. Bu karar önceki manuel Paylaş bekleten sıra kararlarını değiştirir.

Doğrulama: tests/test-social-video-queue.cjs seviyeler 0–5 kapasitesi, boş sıradan +, ana düğmeyle tam doldurma, üç videonun Paylaş kullanılmadan sırayla otomatik bitişi, erken ödül olmaması, son videoda tam durma, çevrimdışı yakalama, eski hayalet taslak geçişi ve sıra kilidi öncesi manuel yayını kapsar. tests/test-social-match-offline.cjs maç sırasında otomatik yayını/çevrimdışı sırayı, tests/test-flow-amplifiers.cjs yayın dalgasının tek ödendiğini doğrular. Hepsi geçti. Kanıt: audits/social-queue-sequential.png.

## Kesintisiz talimat akışı — Canvas katmanı (güncel) — 27 Ekim 2026

Kullanıcı 36 görsel sınırını ve hat başına üçlü kotayı reddetti: üç paket gönderip boşluk bırakma hissi yaratıyordu. Bu kota, paket eleme ve DOM havuzu tamamen kaldırıldı; tekrar uygulanmayacak. Yeni scripts/game/flow-packet-canvas.js bütün mantıksal paketleri tek dar canvas şeridinde çizer. Ekran dışındaki kısım doğal olarak çizilmez; hatta/üretim sayısına bağlı görsel kota yoktur. Eski yalnız 85 ms içindeki aynı kaynak/hat paketlerini birleştirme korunur; toplam paket sayısına göre ek birleştirme yapılmaz. Üretim çarpanları, AP/bütçe kuralları ve rota travel/transition/rest değerleri değiştirilmez. Görsel pozisyon doğrudan teslimat simülasyonunun o karedeki pozisyonudur.

Mevcut altın normal/otomatik, büyük ve açık iç çizgili manuel, mor manuel bonus ve mavi medya ayrımları küçük önbellekli sprite'larla korunur. Kaynak bitmap sayısı en fazla 32, çizim DPR'si en fazla 1,5. Hiçbir paket için ayrı DOM/WAAPI katmanı açılmaz. Medya solda olduğundan canvas genişliği son hattın değil tüm hatların en büyük x konumundan hesaplanır; sağ standart hatlar kırpılmaz. Hat başlıkları her gönderimde querySelectorAll ile aranmaz, FlowLanes.sync sırasında referansları yenilenir.

Canvas ekran konumu her karede ölçülmez; scroll/resize/rota değişiminde geçersizleşen konum önbelleği vardır. Salt okunur teşhis MenuUI.flowMetrics / flowSnapshot; gerçekten çizilen paket kaydı yalnız FlowPacketCanvas.debugCapture(true) ile açılır (varsayılan kapalı). Normal oyunda kare başına teşhis dizisi üretilmez.

Doğrulama: tests/test-flow-density-budget.cjs aynı hatta en az 15 farklı yeni paketin durmaksızın gerçekten çizildiğini, arada 250 ms'den büyük kota boşluğu oluşmadığını, tek canvas kullanıldığını ve bütün AP/bütçenin tam/tek kez geldiğini doğrular. tests/test-manual-flow.cjs gerçek düğmenin büyük paketi hareket ettirdiğini ve AP verdiğini; tests/test-flow-amplifiers.cjs kritik/medya ve sağ hatların kırpılmadığını; tests/test-second-media-tube.cjs iki sol medya hattını; tests/test-media-flow-card.cjs otomatik sosyal yayının dalgasını; tests/test-overtime-visual-rate.cjs mesai çiziminin tekrar ödeme yapmadığını doğrular. tests/test-flow-capacity.cjs ve tests/test-flow-settlement.cjs de geçti. Kanıt: audits/flow-canvas-continuous-mobile.png.

Yeni ölçüm: aynı görünür altı hatlı 4 sn yerel testte eski sınırsız DOM sürümü 202 kare / p95 50 ms, Canvas 236 kare / p95 16,8 ms. 4× CPU testinde 104→151 kare, p95 66,7→50 ms. Bu ölçümler gerçek telefon garantisi veya bütün takılmaların bittiği iddiası değildir; özellikle 4× testte CPU hâlâ doygundur. docs/RUNTIME-PERFORMANCE-AUDIT.md ve tools/audits/audit-flow-canvas.cjs yöntemi kaydeder.

## Menü durumları, Mahalle kamp kilidi ve bildirim katmanı — 27 Ekim 2026

- Sosyal medyada iş sürerken ana metin Paylaşım hazırlanıyor olur; Sırayı doldur yazısı gösterilmez. Sıra boşken Video ekle kalır. Otomatik sıralı yayın ve ana düğmenin boş slotları doldurma işlemi korunur. tests/test-social-video-queue.cjs hazırlık metnini de kontrol eder.
- Yeni alan aç / Blok seç kutuları, gerçek seçim menüsüyle aynı pickerRooms filtresinden hesaplanır. Görünmeyen eski offline_time ve Mahalle'deki sugar_boost gibi seçenekler hayalet alan yaratmaz. Kaydedilmiş null yuvalar da hiç alınabilir blok yoksa çizilmez. Tüm ilgili bloklar alındığında normal/medya/birleştirilmiş departman kutuları kaldırılır. Son blok alımının ardından da temizlenir. Kontrol, mevcut layoutKey değiştiğinde çalışır; her talimatta katalog taraması eklenmez.
- Başarım bildirimi sadece yüksek z-index ile görünür kabul edilmez: yeni açılan modalın dışındaki popover inert kalabildiğinden bildirim aktif modalın içine taşınır ve native top layer'a yeniden alınır. Açık modal sırası izlenir; kapanış/tam ekran geçişinde katman yenilenir. Boot bitmeden süre tüketilmez. Tam ekranda safe-area +12 px konumundadır. tests/test-achievement-notice-layer.cjs gerçek elementFromPoint ile bildirimin ekranın üstünde, yeni menünün önünde ve tıklanabilir olduğunu; gerçek fullscreen ve menü kapanışını doğrular. Kanıt: audits/achievement-notice-above-modal-fullscreen.png.
- Standart/otomatik talimatın varsayılan ribbon çizimi artık 8×15 kapsüldür; eski 8×10 nokta hissi kaldırıldı. Manuel 10×20 ve kritik 9×16 ayrımı korunur. Sadece açıkça seçilen beads lab alternatifi küçük daire kalır. Üretim, rota süresi ve kesintisiz Canvas akışı değişmez. tests/test-flow-density-budget.cjs gerçekten çizilen otomatik paket yüksekliğini en az 15 px olarak doğrular.
- Antrenman kampı yalnız Bölgesel ve sonraki aşamalarda kullanılabilir. CampRules.available ortak kuralı UI, uygunluk, ilerleme ve kayıt işlemlerini korur; Mahalle'de open(true) önizlemesi ve oyuncu üzerinden açma çağrısı da engellenir. Kamp dönüş penceresi Mahalle'de açılmaz. CampSystem.advance artık yalnız gün numarasını değil aşama/gün bağlamını izler; aynı gün ileri aşamadan Mahalle'ye dönüldüğünde eski kart/pencere temizlenir. Tutorial incelemesi de kapalı aşamada kamp açamaz. İleri aşamadaki kayıtlı kamp ilerlemesi silinmez. tests/test-exhausted-blocks-camp-stage.cjs dört aşamada tüm bloklar alınmış durumları null yuvalı/yuvasız, son blok alımı, ileri aşamada geçerli kamp ve aynı gün Mahalle'ye dönüş/açılış kilitlerini kapsar. Kanıt: audits/neighbourhood-camp-locked.png.
- Maç öncesi rakip adı artık formation-court'un ilk başlığıdır; kartın dışında stage kardeşi değildir. Rakip adı üstte, kendi takım adı altta kart içinde aynı tipografiyle kalır. tests/test-prematch-fit.cjs üç aşama × beş mobil boyutta iki başlığın da kart sınırları içinde olduğunu, libero düzenini ve taşma olmadığını doğrular. Kanıt: audits/prematch-team-names-inside.png.

Kontroller ayrıca tests/test-achievements-fixed-close.cjs, tests/test-regional-achievements-browser.cjs, tests/test-camp-skill-rules.cjs ve tests/test-camp-tier-return.cjs ile geçti. Tasarım aileleri ve üretim/kazanç katsayıları değişmedi.

### 27 Ekim — Görünen ekran ve sabit alt düğmeler

Kulüp ekranında kamp yokken takvim + lig kartı, görünen ekran yüksekliğine göre sabit Talimat ver / Maça geç düğmesinin üstüne oturur. Kısa ekranlarda takvim hücreleri ve arma boşlukları daralır; yazılar ve düğmeler üst üste bindirilmez. Kamp görünürken bu tek ekran yerleşimi devreden çıkar, kamp doğal yüksekliğiyle sayfaya eklenir. Kulüp sekmesinin mevcut vardiya/bütçe ve kamp gelişine yönlendirmesi korunur.

Alt içerik payı sabit 166/185 piksel yerine gerçekten görünen düğme ve navigasyon ölçüsünden hesaplanır. Tarayıcı çubuğu, tam ekran, pencere boyutu ve görünür viewport değişimleri aynı ölçümden güncellenir. ResizeObserver yalnız ana yerleşim kutularını izler; talimat başına veya her karede ölçüm eklenmez.

Başarım bildirimi görünen ekranın üstüne, gerçek cihaz güvenli alanından 6px aşağıya hizalanır. Tam ekran başlığının yapay 24px boşluğunu veya başlık yüksekliğini kullanmaz. Yukarıdan giriş ve sağa/sola kaydırarak kapatma korunur; açık modalın önünde tıklanabilir kalır.

Doğrulama: tests/test-club-responsive-dock.cjs (320×568, 360×640, 390×740/844, 412×915, 1280×900; normal ve gerçek tam ekran; lig/CTA/navigasyon hizası, en altta içerik açıklığı, yatay taşma ve takım bilgilerinin sığması), tests/test-achievement-notice-layer.cjs, tests/test-fullscreen-layout.cjs, tests/test-app-display.cjs ve tests/test-achievements-fixed-close.cjs. Görseller audits/responsive-club-overview.png, responsive-club-short.png, responsive-club-bottom.png ve achievement-notice-above-modal-fullscreen.png.

### 27 Ekim — Tahta yönlendirmesi, boş blok alanı ve hızlı yükselt

Tahtanın rapor açma eylemi genel “Analiz bloğuna git” yerine hedef departmanın ekranda kullanılan adını söyler (Mahallede Kara Tahta, sonraki aşamalarda Teknik Ekip / birleşmiş Sportif Direktörlük). Varışta departman kartı, oyuncuya yönlendirmedeki aynı 3px turuncu outline animasyonuyla 1,8 saniye vurgulanır.

Yeni blok alanının varlığı ve maliyeti gerçek seçici seçeneklerinden hesaplanır. Aşama/lig/önkoşul kapalı veya fiyatı sonlu olmayan bloklar alan açma sebebi değildir. Uygun, henüz alınmamış blok kalmadığında eski kayıt/önceki çizimden kalan kutu da kaynak yenilemesinde kaldırılır. Kaynak yetersizliği ise geçerli bir blok için alanı gizlemez.

Takım kartında Hızlı Yükselt aktifken koyu renkli dolu yüzey ve krem yazı kullanır: siyah kartta petrol, gümüşte arduvaz, altında koyu altın, morda mor. Pasif yüzey açık nötr, kesik kenarlı ve opak okunabilir yazılıdır; AP eksikliği miktarı doğrudan düğmede belirtilir. Kamp kilidi mevcut açıklamasını korur. Koyu temanın pasif yüzeyi ayrı koyu nötrdür. Normal kartın ve portrenin anatomisi korunur.

Gün tamamlandı anonsu desktop ve tam ekranda da en fazla 440px genişlikte, görünen ekranın merkezinde ve alt düğmenin üstünde durur; kutu ölçüsüne padding/border dahildir. Doğrulama: tests/test-menu-feedback-fixes.cjs (eski boş alan temizliği, departman adı/varış vurgusu, dört renk × iki tema × yeterli/yetersiz AP, gerçek hızlı yükselt tıklaması, 390/1902px anons sınırları), tests/test-exhausted-blocks-camp-stage.cjs, tests/test-board-presentation.cjs, tests/test-club-responsive-dock.cjs, tests/test-fullscreen-layout.cjs. Görseller audits/quick-upgrade-ready.png, quick-upgrade-disabled.png, day-toast-desktop-fit.png.

### 27 Ekim — Ana ekrana eklenmiş uygulamada logo üstü boşluk

Ana ekran kısayolundan açılan standalone uygulama, yerleşim açısından app-expanded olarak kalır; ancak açıkça tam ekrana geçilmedikçe başlığa yapay 24px üst pay eklenmez. Başlık yalnız gerçek env(safe-area-inset-top) değerini kullanır; çentik/kamera güvenliği korunur. app-fullscreen sınıfı gerçek fullscreen/display-mode fullscreen durumunu ayrıca takip eder; çıkışta standalone başlık ölçüsü geri gelir. Modal ve maç güvenli alanları değiştirilmez.

Doğrulama: tests/test-installed-header.cjs (Android display-mode standalone ve iOS navigator.standalone emülasyonu, 67px başlık, tam ekran giriş/çıkış), tests/test-fullscreen-layout.cjs. Görsel audits/installed-header-no-gap.png.

### 27 Ekim — Takımın Kalbi ilk hamleye kadar parlama

Takımın Kalbi kullanan oyuncu standart Legendary sarı ışığıyla, etkilenen takım arkadaşları aynı boyut/yoğunluktaki beyaz ışıkla parlar. Takım arkadaşlarının 1,6 saniyelik görsel süresi kaldırılmıştır: ışık kendi ilk top temasına kadar kalır. Kullanan oyuncunun ışığı ayrı takip edilir ve kendi ilk hamlesinde söner; arkadaşlarının bekleyen beyaz ışıkları bundan etkilenmez. Servis/pas/hücum, gelen top teması ve blok teması aynı tüketim yoluna bağlanır. Sayı değişiminde henüz kullanılmamış durum korunur; maç resetinde temizlenir. Mevcut %12 arkadaş güçlendirmesi, süre/aktivasyon kuralları ve kalıcı statlar değişmez. Renk başına mevcut Legendary ışık önbelleği kullanılır.

Doğrulama: tests/test-team-heart-persistent-glows.cjs (2,4 saniye sonrasında ışıkların sürmesi, sarı/beyaz ayrımı, bağımsız ilk temas, diğer takımın korunması, gerçek güçlendirme hesabı ve reset), tests/test-team-heart.cjs ve tests/test-skill-rarity-glow.cjs. Görsel audits/team-heart-persistent-glows.png. Eski tests/test-match-skills.cjs mevcut katalog için 31 yetenek bekliyor; bu değişiklik öncesinde de katalog 37 yetenek içeriyor, dolayısıyla bu genel testin sabit sayı beklentisi güncel değil.

### 27 Ekim — Kusursuz Hücum Okuma el teması

Kusursuz Hücum Okuma başarılı blok / blok teması verdiğinde topun temas ve sekme başlangıcı gerçek blok kolunun yerleşim, ölçek, pivot, dönüş ve sıçrama konumundan hesaplanır. Top, gelen uçuşun son 0,25 saniyesinde bu el noktasına yumuşakça yaklaşır; file ortasında boşlukta yön değiştirmez. Topun gölge/zemin koordinatı korunurken yüksekliği elin ekrandaki yüksekliğine uyar. Temasta 0,10 saniyelik mevcut impactHold kullanılır; yeni modal/animasyon ailesi yoktur.

Bu yetenekte yavaş çekim gelen top el temasına kadar kalır ve block-contact sebebiyle kapanır; sektikten sonra uçuşun yarısını beklemez. Diğer Legendarylerin mevcut yarı uçuş kuralı korunur. Native maç sonucu, RNG ve blok başarı ihtimali değiştirilmez.

Doğrulama: tests/test-absolute-read-contact.cjs (iki saha yönü, başarılı blokta el ve top merkezinin 10px içinde olması, temas öncesi yavaş çekim, temasla bitiş ve görünen etki), tests/test-team-heart-persistent-glows.cjs, tests/test-skill-rarity-glow.cjs. Görseller audits/absolute-read-hand-contact-0.png ve absolute-read-hand-contact-1.png.

### 27 Ekim — Blokların katkılarını ayırma

Güncel karar: 5 seviyeli kart tek işlev, 10 seviyeli kart iki farklı işlev sunar. Parametre/olasılık kademeleri aynı işlev olabilir; ek özellik ana etkinin yalnız daha büyük sayısı olarak sunulmaz. Bu kayıt önceki medya dağılımının ve aşağıdaki beş eski ek özellik tarifinin yerini alır. Beta tasarımı bu çalışmanın kapsamında değildir.

Medya kartları:
- Çekim Ekibi artık 10 seviyedir. 1–5 yalnız hazırlama hızını +%14…70 artırır. 6–10 Medya Dağıtım Hattını açar: paylaşım başına 10/15/20/25/30 talimat. Hazırlama hızı bu bölümde sabittir. Tüp yalnız bu kartın ek özelliğidir.
- Sosyal Medya Editörü takipçi kazancını artırır; 6–10'da gerçek Video Sırası kapasitesi +1…5 bekleyen video olur. İşleme giren video ayrıca bir yuva kullanır. Kullanılmayan hazır paylaşım arşivi açıklaması kaldırılmıştır. Mevcut takipçi kazanımları korunur; 6–10'da da mevcut takipçi oranı büyümeye devam eder, yeni ayrı katkı sıra kapasitesidir.
- Sponsor İlişkileri 5 seviyeli tek sponsor paylaşımı geliri katkısını korur. Medya kartları aynı ANA ÖZELLİK / EK ÖZELLİK · n/5 ailesini kullanır; yeni kart kabuğu yoktur.

2. Lig'de aynı ana etkiyi tekrar büyüten ek özellikler ayrı çıktılara çevrildi. Seviye, fiyat ve kayıt ID'leri korunur; ek katkıların işlevleri değişir:
- Gelişim Takibi: beş ücretli yükseltmede AP iadesi + Eğitim Bursu (aynı beşli tamamlanınca 1–5 bin bütçe). Ücretsiz yükseltme sayılmaz.
- Uyum Antrenmanı: yeni transferin ilk üç yükseltmesinde AP indirimi + yeni katalog transfer bedellerine %1…5 indirim.
- Lig Sponsorluğu: üç maçlık bütçe + galibiyet başına 2–10 bin AP. Aynı maç ikinci kez ödüllendirilmez.
- Lisanslı Ürünler: takipçiye bağlı günlük bütçe + sponsor paylaşımlarının bütçesine %10…50 destek. Günlük gelire tekrar çarpan değildir.
- Antrenman Sponsorluğu: ücretli yükseltmeden bütçe + gün sonunda 200…1000 AP. Haftalık ekonomide gün sonu tutarı mevcut ×5 ölçeğine uyar; kart açıklaması aynı ölçeği gösterir.

Yerel Bağlantılar'da ana özellik yalnız aday sayısıdır; katalog kalitesi ayrı ek özellik olur. Ek katkı +8,5…12,5 yüzde puan katkılı katalog ve +0,4…2 puan büyük fırsattır. İkisi aynı katalog kalite işlevinin iki sonuç aralığıdır. Gözlemci'nin ek açıklamasından uygulanmayan transfer önerisi cümlesi çıkarılmıştır; gerçek galibiyet AP katkısı korunur.

Kayıt taşıma: sosyal mediaBlockVersion=3. Eski Çekim Ekibi'nin açık tüpü ve dalga seviyesi, Editör'e taşınan en az eski sıra kapasitesi, mevcut takipçiler/gönderiler/işler korunur; devam eden işlerin start/end/reward kayıtları değiştirilmez. Eski açık medya özellikleri yeniden kilitlenmesin diye gerekli seviyeler ücretsiz taşınır. Düşük eski Çekim Ekibi seviyeleri bu taşıma sırasında hazırlama hızında artış alabilir. Oda blockContributionVersion=1, eski Yerel Bağlantılar 1–5 kayıtlarını 6'ya taşıyarak kazanılmış kalite etkisini korur; 6–10 seviyeler korunur. Taşıma ikinci yüklemede tekrarlanmaz. Yeni kayıtlar doğal 1→10 yolunu izler.

Doğrulama: tests/test-block-contributions.cjs (beş ayrı yeni çıktı, gerçek transfer fiyatı, ücretsiz yükseltme/duble ödül koruması, haftalık ölçek, 66 medya kayıt kombinasyonu ve idempotent oda kaydı); tests/test-block-contributions-browser.cjs (gerçek 5→6 açılışları, tüp/sıra ayrımı, yeni metinler ve 320/390/480px); tests/test-social-video-queue.cjs; tests/test-social-match-offline.cjs; tests/test-media-flow-card.cjs; tests/test-second-media-tube.cjs; tests/test-flow-density-budget.cjs; tests/test-exhausted-blocks-camp-stage.cjs. Görseller audits/block-crew-two-features.png, block-editor-two-features.png, block-distinct-bonus.png.

28 Ekim son kontrolü: Video sırası sonradan açıldığında tamamlanmış, sıraya alınmamış eski manuel yer tutucu otomatik ödül üretmez. Gerçek sıradaki işler ve devam eden hazırlıklar korunur. Kuyruk ve maç/çevrimdışı testleri son kod üzerinde tekrar geçti.

### 28 Ekim — Medya blok seçicisi ve somut etki açıklamaları

Medya ve İletişim blok seçimi standart Yeni Blok dialogunun aynı yapısını, room-choice satırlarını, SVG ikonlarını, başlık ve kapatma düğmesini kullanır. Ayrı medya seçim kabuğu ve özel renk/ölçü kuralları kaldırılmıştır. Satırlar etkiyi ve bütçe bedelini gösterir; yetersiz kaynak pasifliği ve yalnız seçilen kartın satın alınması korunur. Kapanınca odak Yeni alan aç düğmesine döner. Açık/koyu tema aynı bileşen ailesidir.

Olasılık açıklamalarında belirsiz +puan yerine toplam önce → sonra yüzdeleri kullanılır. Önce, ana katkıda bu kart yokken; ek katkıda aynı kartın 5. seviyesindeyken hesaplanır. Diğer kurulu bloklar, olasılık tavanları ve gerçek çevrimdışı AP çarpanları hesaba katılır. Katalogdaki güçlü aday ve çok güçlü/iki güçlü aday sonuçları açıkça ayrılır. İhtiyaç Analizi oranı rol önceliği çekilişidir; nihai rol seçilme ihtimali olarak sunulmaz. Katalog özetindeki temel şans, ilk katalog ve iki başarısız katalog sonrası garantiden ayrılır.

Yardımcı Antrenör, Antrenman Koordinatörü ve devralınmış asistanın talimat hızları gerçek effects hesabından hesaplanır. Yetenek Tarama verisi gerçek katalog formülündeki seviye başına %2,5 ile eşleştirilmiştir; mevcut üretim hızı, katalog RNG ve fiyat dengesi değiştirilmemiştir. Kulüp Mağazası tüm departman geliri yerine yalnız temel gelir ve Yerel Sponsor ödemelerini artırdığını belirtir. Kurulu kart, yükseltme açıklaması ve seçici aynı bağlamsal hesapları kullanır.

Doğrulama: tests/test-block-descriptions.cjs (2/3/6/7. aşamalarda tüm kart seviyeleri, tavanlar, gerçek oranlar ve kayıt değişmezliği), tests/test-block-description-browser.cjs (320/390/1280px seçici eşliği, koyu tema, SVGler, odak, fiyat/purchase; 320/390/480px açıklama sığması), tests/test-block-contributions.cjs, tests/test-block-contributions-browser.cjs, tests/test-social-video-queue.cjs, tests/test-social-match-offline.cjs ve tests/test-media-flow-card.cjs. Görseller audits/media-picker-standard.png, block-exact-chances.png ve block-description-rates.png incelendi.

### 28 Ekim — Elle talimat, Mahalle avatarı, kalıcı seviye sınırı ve antrenman rehberi

Elle gönderilen talimat boncukları aynı canvasın son çizim geçişinde boyanır; otomatik ve medya talimatları bunların üstünü örtemez. Yeni canvas/DOM katmanı, paket kotası veya yavaşlatma eklenmez. 29 Ekim kararıyla Mahalle departmanlarında karakter gösterilmez; eski avatar/zıplama öğeleri üretim HTML’inden kaldırılmıştır.

Oyuncunun seviye sınırı lig yükselince otomatik büyümez. Yeni oyuncunun temel sınırı 10, tamamlanan her kampın katkısı +10 seviyedir; devam eden kamp artış vermez. Transferin tamamlanmış kampları sayılır. Eski kayıtlar kazanılmış kart seviyesini kaybetmez: trainingLimitBase bir kere mevcut seviye ve tamamlanmış kamp sayısından türetilip kaydedilir. Sonraki lig/reload bu tabanı değiştirmez. Stat sınırı, yıldız ve yetenek açılışları ayrı mevcut kurallarını korur. Mahallede limit durumu Sınırda / Seviye sınırında olarak gösterilir; kampı olmayan aşamada Kamp gerekli / kampı aç yönlendirmesi çıkmaz.

İlk antrenman rehberi mevcut GuidedTutorial ailesinde üç gerçek eylemden oluşur: Takım menüsü → belirlenen oyuncunun adı → Kartı yükselt. AP yetmeden veya oyuncu yükseltilemezken başlamaz. Rehber fiyatı açıkça söyler, yükseltme düğmesi ve AP bakiyesini aydınlatır; gerçek seviye artışı son adımı tamamlar. Uzun stat tablosunu zorla açan ara adım kaldırılmıştır. Daha sonra ile kapatılabilir; görüntülenen rehber yenilemede tekrar zorlanmaz. Modal kapatılırsa hedefi kaybolmuş son adım sürmez.

Doğrulama: tests/test-training-flow-limits-browser.cjs (gerçek üç tıklama ve seviye artışı, 320/390px erişilebilir düğme, profil avatarı, Mahalle/Bölgesel metni, aynı konumda manuelin en son çizilmesi); tests/test-camp-promotion-limits.cjs (2–8. aşama, kamp artışı, kayıt taşıma ve reload); tests/test-card-upgrades.cjs; tests/test-camp-rebalance.cjs; tests/test-country-pools-and-card-cap.cjs; tests/test-transfer-camp-balance.cjs; tests/test-manual-flow.cjs; tests/test-tutorial-seen-once-browser.cjs. Yoğun akış testi profil oluşturma diyaloğunun testi bölmesini engelleyen kayıtlı profil fikstürüyle geçti: tek canvas, 34 ayrı otomatik gönderim, AP/bütçe tutarlılığı. Görsel audits/training-tutorial-action.png incelendi.

### 28 Ekim — Lig sonu seçimleri ve uygulamada maçın üst kenarı

Mahalle sonrası seçim ekranı artık tam yükseklikte köşesiz bir sayfa değildir. Yalnız journeyChoices görünümü, en çok 420px genişliğinde içeriğine oturan, 24px yuvarlatılmış krem modal ve ortak karartma kullanır. Gerçek kulüp arması, kısa lig başlığı, sarı Bölgesel Lig’e geç eylemi ve ikincil Mahallede yeniden oyna eylemi vardır. Alt bölümde uzun boş alan yoktur. Koyu temada aynı düzen, koyu krem karşılığı ve altın ana düğme korunur. Kulüp oluşturucunun mevcut tam yükseklikli editörü ve kayıt/geri/başlangıç mekanikleri korunur; başlık bulunduğu adıma göre değişir.

Maçın üst kenarı sabit mavi tarayıcı rengi ile açık krem maç zemininin birleşiminde keskin görünüyordu. Host maç yüzeyi artık üstte tek düz #bedcd8 renginden başlar, ilk 140px içinde mevcut krem aydınlığa yumuşar. Şeffaf iframe aynı host zeminini gösterir. theme-color maç açıkken bu üst renge, koyu temada gerçek #20393c yüzeyine bağlanır; sonuç karartmasında açık tema üst rengi #7598a1 olur. Maç kapanınca normal menü tema rengi geri gelir. İzleme yalnız dialogun open/class değişimlerini takip eder; her karede ölçüm yoktur. Skor kartı, saha, anons ve güvenli alan ölçüleri değiştirilmez.

Doğrulama: tests/test-journey-match-chrome.cjs (320/390/1280px, modalın içeriğe oturması, kulüp adı kaydı ve geri gezinme, koyu tema, gerçek fullscreen, iframe şeffaflığı/üst zemin ve theme-color açılış/sonuç/kapanış); tests/test-fullscreen-layout.cjs; tests/test-app-display.cjs. Gerçek telefonun işletim sistemi çubuğu otomatik tarayıcı ekran görüntüsüne girmez; bu kısmın renk girdisi meta üzerinden kontrol edilmiştir. İncelenen görseller: audits/journey-completion-compact.png, journey-completion-dark.png ve match-continuous-top.png.

Eski tests/test-club-journey.cjs HTTP fikstüründe bootScreen kapanmasını beklerken zaman aşımına uğradı. Bu test PASS sayılmadı; değişen seçim/kulüp kaydı/geri gezinme akışı tests/test-journey-match-chrome.cjs içinde kayıtlı profil ile ayrıca geçti.

### 28 Ekim — Departman avatarı geri alımı, seviye barı ve kamp rehberinin sırası

Yeni kullanıcı kararı önceki profil avatarı kararının yerini alır: Mahalle departmanlarında bizim profil karakterimiz görünmez; varsayılan departman çizimleri korunur. Profilin kendi portresi değiştirilmez.

Oyuncu kartında Seviye n / sınır satırının hemen altındaki bar artık kart seviyesini kendi seviye sınırına böler. Özelliklerin en büyüğünü stat sınırına bölmez. Böylece Mahallede 10/10 ve Bölgeselde Kamp gerekli durumunda 10/10 tam doludur. Özellik sınırı alttaki ayrı metin olarak kalır. ARIA adı ve min/max/now değerleri aynı seviye hesabını kullanır.

Kamp rehberi oyuncu seçimi → kamp dönüşü/yıldız açıklaması olarak iki adımdır; aradaki maliyet ve gönderme açıklamaları kaldırılmıştır. Metin yarım yıldız, +10 seviye sınırı ve +30 özellik sınırını somut olarak belirtir. Manuel rehber incelemesi de aynı kısa sırayı kullanır. Gelir Merkezi rehberi Bölgeselde bekliyorsa kampın tanıtımı ertelenir. Gelir Merkezi aktif rehberken kamp paneli üstüne açılmaz; bitince normal açılır. Tamamlandı kontrolünün ilk görülmeyi de sayması nedeniyle aktifId ayrıca kontrol edilir.

Doğrulama: tests/test-training-flow-limits-browser.cjs (profil avatarı departmana yazılmaz; iki aşamada 10/10 = %100 ve doğru ARIA), tests/test-camp-tutorial-short.cjs (seçimden doğrudan yıldız metnine geçiş ve gerçek kayıt), tests/test-camp-income-order.cjs (gerçek Gelir Merkezi tıklamaları sırasında kampın beklemesi, gelir rehberi sonrası açılış). Görseller audits/card-level-ten-full.png, card-camp-limit-full.png ve camp-tutorial-direct-stars.png incelendi. Eski tests/test-tutorial-action-completion.cjs ilk kamp adımını beklerken zaman aşımına uğradı; yeni davranış ayrı kayıtlı profil fikstürlerinde doğrulandı.

### 28 Ekim — Son sadeleştirme: tek tutorial hakkı, doğrudan lig geçişi ve kamp gönderme

Hızlı Yükselt rehberinde işaretlenen tek oyuncu, AP yetersizse yalnız bir kere normal yükseltme yapabilir. Aynı profil/kayıtta hak kullanımı idle-spiker-quick-tutorial-credit-v1 ile saklanır; sayfa yenilemek geri vermez. Hak yalnız görünür, aktif, doğal Hızlı Yükselt rehberinin hedefinde geçerlidir; kamp/seviye kilidini açmaz, diğer düğmelere yayılmaz ve manuel rehber incelemesi hak üretmez. Yeterli AP varsa normal ücret alınır. AP yetmeyen tek kullanım AP eklemez, mevcut AP’yi eksiltmez, ücretli yükseltme sayaçlarına ödül üretmez ve ücretsiz kazanım yazısı/efekti çıkarmaz. Düğme normal aktif görünür; kayıt alanına kullanım yazılamazsa yükseltme yapılmaz.

Mahalledeki sınır düğmesinde Yeni ligde gelişime devam et gibi ek yönlendirme yazısı yoktur; Seviye sınırında etiketi kalır. Önceki Kulübün hazır / BAL’e başla onay ekranı DOM ve akıştan kaldırılmıştır. Kulüp kimliği kaydedilince doğrudan mevcut Bölgesel geçiş animasyonu başlar; kayıtlı kulüpte lig seçimi aynı geçişe gider. Bölgesel Amatör Lig adı seçim düğmesinin alt satırında ve oluşturucu başlığında küçük görünür. Arma editörü ve gerçek geçiş/kayıt mekanikleri korunur.

Kampa hazır oyuncuların var tanıtımı ve yıldız/renk artışını açıklayan kamp adımı, kullanıcının son kararıyla tamamen kaldırılmıştır. Seçim rehberi kaldıysa ilk oyuncu seçildiğinde biter; araya yıldız açıklaması girmez. Manuel tutorial incelemesi de kaldırılmış metinleri geri getirmez. Yıldız mekanikleri değişmez.

Kamp gönderme düğmesi kaynak barıdır: min(AP / toplam AP, bütçe / toplam bütçe), seçili oyuncu yokken %0. Eksik miktarlar düğmenin kendi ikinci satırındadır; toplam ücret ve dönüş günü üstte ayrı kalır. Pasif düğme soluklaştırılmaz, dolan bölüm sarı/altın ve yazılar okunabilirdir. Koyu tema aynı doluluk mantığını kullanır. AP veya bütçe değiştikçe mevcut refreshResources yolu günceller; yeni kare döngüsü yoktur.

Doğrulama: tests/test-quick-tutorial-credit.cjs (0 AP, kısmi AP ve yeterli AP; tek hedef, sessiz seviye artışı, gerçek ödeme ve reload koruması), tests/test-journey-match-chrome.cjs (kimlik kaydı/doğrudan çağrı ve gerçek Bölgesel geçişi; kaldırılmış onay DOM’u), tests/test-camp-tutorial-short.cjs (rehberin seçimle bitmesi, %20/%65/%100 bütçe ve %25 AP, eksik tutarın düğmede olması, gerçek gönderme, 320/390px ve iki tema), tests/test-camp-income-order.cjs, tests/test-training-flow-limits-browser.cjs, tests/test-camp-promotion-limits.cjs, tests/test-card-upgrades.cjs. Görseller audits/quick-tutorial-no-ap.png ve camp-funding-button.png / camp-funding-button-dark.png incelendi.

### 28 Ekim — Kamp dönüşü antrenman aralığı, sade dönüş ve aday yıldızları

Yetenek paneline otomatik açılan Common/Uncommon/Rare/gizli yetenek açıklaması şimdilik kaldırılmıştır; manuel rehber listesinde de yer almaz. Yetenek panelinin kendisi ve açılma mekanikleri korunur. Kamp dönüşündeki role göre yazılmış Filede yeni bir sayfa açılıyor benzeri alt cümleler kaldırılmıştır. Başlık ve 1 / N sayacı kalır; gizlenen boş alt cümle yer ayırmaz.

Kamp hazırlık hesabı +10 seviyelik kamp sınırıyla eşleştirilmiştir. Normal kartta ilk kamp eşiği 8; sonraki eşikler 18/28/38/... olur. Seviye 10’da giden oyuncu dönüşte seviye 18’e kadar antrenman yapmadan tekrar gidemez. Eski kayıtta taban 28 korunmuşsa aynı eşik 26/36/46/... olur; lig değiştirmek koşulu düşürmez. İlk kamp için mevcut özellik sınırına yakınlık yolu korunur; sonraki kamplarda yüksek statla seviye koşulunu atlamak mümkün değildir. Kamp dönüşü statları veya kart seviyesini otomatik doldurmaz. Devam eden kamplar ve kazanılmış yıldız/boostlar korunur. Hazırlık etiketleri aynı CampRules.preparationLevel hesabını kullanır.

Kamp adaylarında isim altında üç küçük yıldız, kadrodaki aynı dolu/yarım/boş yıldız dosyalarıyla gösterilir. Seviye ve sınır metni bunun altındadır. Yıldız doluluğu gerçek kamp geçmişinden gelir; altı adımlı renk döngüsü, gümüş/altın/mor yıldız filtreleri korunur. İki sütun, mevcut portre ve seçme/sürükleme eylemi korunur.

Doğrulama: tests/test-camp-training-gap.cjs (96 gerçek kamp dönüşü; dört lig, normal ve eski taban, hemen yeniden gönderim engeli, stat atlaması engeli, gerçek yükseltmeyle açılma ve reload); tests/test-camp-gap-stars-browser.cjs (yetenek rehberi yok, dönüşte seviye 18 gereği, tam/yarım yıldızlar, iki renk kademesi, 320/390px ve yalnız sayaçlı dönüş); tests/test-camp-tutorial-short.cjs; tests/test-camp-promotion-limits.cjs; tests/test-camp-rebalance.cjs. tools/audits/audit-camp-cap-matrix.cjs, 875 durum ve 113750 seviye fiyatını kontrol etti; rapor güncel eşikleri içerir. Eski +3 hazırlık AP/süre taslağı güncel denge hesabı olarak kullanılmaması için işaretlendi. Görseller audits/camp-candidate-stars.png ve camp-return-counter-only.png incelendi.

### 28 Ekim — Sıfır kayıt ilk kamp ekonomisi denetimi (değişiklik öncesi)

Kamp hazırlık koşulunun düzelmesi ekonomik tekrar döngüsünün çözülmesi anlamına gelmez. tools/audits/audit-first-camp-return.cjs gerçek başlangıç kaynaklarıyla sekiz rota denedi; hepsinde ilk dönen oyuncular birikmiş AP ile tekrar seviye sınırına ulaştı. tools/audits/audit-first-camp-return-browser.cjs aynı kazanılmış kaydı izole tarayıcıda gerçek düğmelerle tekrar etti: 757448,91 AP ile dönen beş oyuncu 58 tıklamada seviye 20 oldu, 437090,91 AP kaldı; bütçe dört oyuncuyu tekrar göndermeye yetti. Bu sonuç bilinen açık denge sorunudur, çözülmüş sayılmaz.

İlk dört aşamada sabit ×10/30/60 kamp sonrası maliyet deneyleri sonraki yıldız ilerlemesini de geriletti. Bu katsayılar üretime uygulanmadı. Transfer/akademi kullanılmayan model ile tüm oyunun gelecekteki hedefleri ayrı raporlandı; 5–8. aşamalar henüz oynanabilir ekonomi olarak test edilmiş değildir. Ayrıntı ve yöntem docs/CAMP-PACING-REVIEW.md içindedir.

İzole dönüş kaydında tespit edilen açılış hatası giderildi: Takım kartı, RoomSystem kurulmadan önce sınırda/kampta görünürse kaynak düğmesini çizerken tanımsız RoomSystem erişimi yapmaz. Görünüş değiştirilmez. Gerçek tarayıcı denetiminde JS hatası kalmadı; tests/test-training-flow-limits-browser.cjs ve tests/test-camp-gap-stars-browser.cjs geçti.


### 28 Ekim — İlk üç aşama kamp ekonomisi revizyonu

Güncel denge kaynağı docs/CAMP-ECONOMY-BALANCE.md; önceki docs/CAMP-PACING-REVIEW.md tarihsel sorun kaydıdır. Eğitimde 10. seviyeden itibaren 120.000 × (seviye / 10)^1,3 tabanı, eski OVR bedeliyle karşılaştırılarak yüksek olan alınır; gerçek kazanım/indirim/transfer uyumu sonra uygulanır. Mahalle fiyatları, kazanılmış limitler, kamp bedeli/süresi ve üretim blokları korunur. Mahalle hedefi 0 kamp olarak düzeltilir. Bankaya göre fiyat veya yeni bekleme kilidi yoktur. Kart, kamp, tutorial ve dönüş bileşenlerinin tasarımı değişmez.

20 sıfır kayıt dönüşünde ücretli anlık yükseltmeyle tekrar gönderim yok. Gerçek arayüzde 757.448,91 AP ile beş oyuncu 12/11/11/11/11 oldu; 14 tıklama ve 37.571,91 AP kaldı. Camp adayları doğru kapalı. audits/first-camp-return-balanced.png incelendi; mevcut portre, yıldızlar, seviye barı, pasif Hızlı Yükselt/eksik AP metni korunur. Uzun süre biriktiren kayıt ve rastgele ücretsiz yükseltme avantajı korunur.

Doğrulama: tools/audits/audit-camp-economy-pacing.cjs 36 rota/108 sezon; aktif/beş dakikalık/çevrimdışı, ücretli/ücretsiz, tek kişiye yoğunlaşma, sosyal medyasız ve rotasyonlu maç hesabı. İlk üç aşamanın süreleri karşılaştırmada uzamadı. Çevrimdışı Bölgesel ücretli rotada ikinci kampın sezon bitiminde sürmesi ayrıca raporlandı. tests/test-camp-economy-curve.cjs, tools/audits/audit-camp-cap-matrix.cjs (875 durum/113750 teklif), tests/test-camp-training-gap.cjs, tests/test-camp-promotion-limits.cjs, tests/test-draft-skill-progression.cjs ve gerçek eğitim tutorialı testi geçti. Sonraki aşamaların geliri uygulanmadan tam oyun dengesi iddia edilmez.


### 28 Ekim — İlk kamp yönlendirmesi ve düzenli hat kapasitesi

Kamp ilk görünür olduğunda ortak GuidedTutorial içinde tek adımlık camp-entry yönlendirmesi vardır: kamp kartını vurgular ve açmaya yöneltir. Gelir Merkezi rehberini bekler; kamp seçiminde mevcut kısa seçim adımı sürer. Kaldırılmış yıldız/yetenek açıklamaları dönmez. Görülen giriş tekrar açılmaz. tests/test-camp-income-order.cjs, gelir rehberinin tamamlanması → giriş → gerçek kamp açma → tekrar etmeme sırasını kontrol eder. audits/camp-first-entry.png incelendi; mevcut karartma/krem ipucu/vurgu kullanılır.

Vardiya Planı Bölgesel aşamanın mevcut bal_shift kartıdır (eski adı Vardiya Koordinasyonu). Ayrı ikinci vardiya kartı eklenmez. Eski offline_time tanımı yalnız kayıt uyumluluğu için korunur, aşama 2 olarak işaretlidir ve Mahallede görünmez. Süre, fiyat ve ek özellikler aynı.

Hızlı İnternet ve diğer standart ek hatlar ihtimal atmaz; ana talimat başına kapasite birikir. 1/5 düzeyinde her beş ana talimatta bir, 5/5 düzeyinde her ana talimatta bir ek talimat. laneCarry kesirleri kayıtta saklanır. Manuel ve otomatik akış aynı hesabı kullanır; çevrimdışı/mesai toplam üretim oranı korunur. Açıklamalar şans değil düzenli kapasite der. tests/test-instruction-capacity.cjs ve tests/test-instruction-capacity-browser.cjs beş seviyede tam sayıları, kayıt devamını, ikinci raydaki gerçek paketleri ve vardiya kartının aşamasını kontrol eder.


### 28 Ekim — Genel kadro yönlendirmesi ve arma hazır renkleri

Kadroyu incele / Başlangıç kadrosuna bak / sezon sonu Oyuncularına bak genel eylemleri TeamView.showRoster ile As kadrosunun başına gider; bir oyuncuyu odaklayıp turuncu vurgulamaz. Rapor zamanı gelmiş belirli oyuncu yükseltme önerisi TeamView.reveal ile gerçek hedefe gider. Karşılaştırma ve eksik slot akışı korunur.

Arma oluşturucunun 16 ana ve 12 vurgu rengi daha doygun orman yeşili, mavi, bordo, mor, lacivert, altın, turuncu ve canlı vurgu tonlarıyla güncellendi. Başlangıç orman yeşili/altın sarısıdır. Renk seçici, HEX alanı ve kayıtlı özel renkler korunur. Rakip takım paleti ayrı eski listede korunur; sadece editör önerilerini değiştirmek rakip forma/saha renklerini değiştirmez.

Doğrulama: tests/test-roster-advice-crest-colors.cjs, genel eylemde oyuncuya yönlenmeme, hazır öneride doğru hedef, gerçek SVG/picker değişimi; tests/test-board-presentation.cjs ve tests/test-crest-png.cjs geçti. audits/crest-vivid-preview.png ve crest-vivid-palette.png incelendi.


### 28 Ekim — Bütçe açıklaması kullanıcı onayı ve aynı gün kamp hazır oluşu

Gelir Merkezi rehberinin income-conversion açıklaması bütçe ödemesi gelince otomatik geçmez; Anladım kullanıcı eylemini bekler. Şimdilik ifadesi çıkarılmıştır. Kamp ilk giriş rehberi bu aktif rehberi bölmez; kapandıktan sonra ortak contextualGuide sırasına girer. CampSystem.advance önbelleği gün/aşamaya ek olarak oyuncu kimliği/seviyesi, transfer kampı ve kamp duyuru durumunu içerir; aynı gün hazırlık değişince yenileme gerekmez. Yeni sürekli çizim veya ek polling yoktur.

Test: tests/test-camp-income-order.cjs kamp yokken başlar; gerçek yükseltmeyle oyuncuyu bütçe tutorialı sırasında hazır eder, bütçe ödeme olayı gönderir, açıklamanın 1,2 saniye sonra hâlâ açık kaldığını doğrular. Anladım sonrasında kamp girişi ve seçme rehberi aynı oturumda görünür; giriş tekrar etmez. tests/test-camp-tutorial-short.cjs ve görülmüş tutorialı tekrar göstermeme testi de kontrol edilir.


### 28 Ekim — Tutorial hedeflerinin görünür alanı, pasif yetenek tanıtımı ve Toparlanma birleşimi

Tutorialın yeni hedefi dikey ve yatay ortalanır; modal kapatma alanı, alt navigasyon ve sabit Talimat ver düğmesi dışında kalan alana yerleştirilir. Ekran boyu değişince yeniden konumlanır. Uzun kamp aday listesinin tamamı yerine ilk seçilebilir aday vurgulanır. Aynı maske/krem ipucu kullanılır.

İlk transfer rehberinde yetenek özetine dokunma adımı kaldırılmıştır. Yetenek bölümü kendiliğinden açılır; gizli yetenek ve açılma koşulunu anlatan tek onaylanabilir açıklama vardır. Kazıma veya ek etkileşim yoktur. tests/test-transfer-skill-passive.cjs gerçek ilk katalog/ilk kart açılışını, dokunmadan açılan bölümü, 320/390px modal sınırlarını ve sabit düğmenin üstündeki vurguyu kontrol eder. audits/tutorial-skills-auto-open.png ve tutorial-plan-recovery.png incelendi.

Toparlanma Ünitesi ayrı kartı katalogdan kaldırıldı. Çalışma Planı 1–5te her 10 otomatik talimat AP’sini, 6–10da Toparlanma ek özelliğini (%8/%16/%25/%35/%50 çevrimdışı AP artışı) geliştirir; Bölgeselde on seviye açıktır. Eski Toparlanma yatırımı Çalışma Planı ek seviyelerine aktarılır. Önceden satın alınmış Birebir Çalışma manuel AP ve Gün Sonu Toparlanma günlük AP faydaları yalnız eski kayıtta sabit legacyBlockBenefits olarak korunur; yeni kartlara ikinci/üçüncü özellik diye eklenmez. recoveryMergeVersion=1 sayesinde aktarım tek seferdir. 363 eski portföyde AP/bütçe korunumu, seviye dönüşümü ve tekrar normalizasyon test edildi.

Ekonomi yeniden doğrulandı: 20 ilk dönüş testinde hemen yeniden kamp yok; gerçek beş kişilik dönüşte 12/11/11/11/11 seviyeler ve sıfır yeniden gönderim korunur. 108 sezon denemesinde aktif/beş dakikalık ortanca Bölgesel 2 ve 2. Lig 8 kamp; çevrimdışı ücretli 2. Lig ortancası seedlere göre 7–9. tests/test-block-descriptions.cjs ve tests/test-block-contributions.cjs geçti.


### 28 Ekim — Normal/kurulu görünümde gereksiz güvenlik payı ve Toparlanma kararının geri alınması

--app-safe-top normal tarayıcı ve standalone modda yalnız gerçek env(safe-area-inset-top) değeridir. Fazladan en az 24px pay sadece html.app-fullscreen için geçerlidir. Host maç modalı insets uygular; html.match-hosted içindeki main üst/alt 8px kullanır ve iframe cihaz insetini ikinci kez eklemez. Kurulu modda maç üstünde iki kez boşluk oluşmaz. Geçiş bildiriminin +68px görünmeyen başlık payı kaldırıldı; gerçek üst güvenli alan +8px olur. Kamera/kavis güvenliği gerçek fullscreen modunda korunur.

Kullanıcının son kararıyla Toparlanma birleşimi geri alınmıştır: ayrı Toparlanma Ünitesi ve Çalışma Planı → Birebir Çalışma yeniden eski kurallardadır. Önceki birleşim paragrafı tarihsel karardır. Birleşmiş kayıt normalize edilirken planın toparlanma ek seviyeleri ayrı karta çevrilir; legacy manuel/günlük kazançlar ilgili özgün kart seviyelerine geri döner. recoveryRestoreVersion=1 ve birleşim işaretinin normalize edilmiş kayıttan kalkması yeniden aktarımı önler. AP/bütçe korunur; birleşmemiş kayda dokunulmaz. Tutorial konumlandırması ve dokunmasız yetenek gösterimi korunur.

Doğrulama: tests/test-compact-mode-gaps.cjs 320×568, 390×740 ve 480×900 standalone görünümü, sıradan tarayıcı ve fullscreen payını; tests/test-device-safe-area.cjs gerçek fullscreen/iframe sınırlarını; tests/test-fullscreen-layout.cjs dar/görsel viewport düzenini geçti. Yeni görseller audits/compact-installed-match.png ve compact-installed-transition.png incelendi. tests/test-plan-recovery-restore.cjs 1188 kayıt portföyü ve tekrar yüklemeyi; tests/test-block-descriptions.cjs özgün katkı metinlerini, tests/test-transfer-skill-passive.cjs korunmuş tutorial konumunu kontrol eder. 20 ilk dönüş ve 108 sezon ekonomi denetimi geri alınmış ayrı kart düzeniyle yeniden geçti.


### Tempo / kamp / transfer tutarlılığı — 28 Ekim, ikinci denge geçişi

Güncel ekonomi [docs/TEMPO-AND-TRANSFER-AUDIT.md](docs/TEMPO-AND-TRANSFER-AUDIT.md) içinde. Görsel kart anatomisi, renk/yıldız kapıları, talimat hızı ve bildirim ailesi korunur. Seviye 10 sonrası AP tabanı 45.000 × (seviye/10)^1,8; ilk kamp 200 bütçe, diğerleri mevcut çarpanla sürer. Yeni transfer seviyesi gerçek özellik kazanımlarıyla, kamp geçmişi bu seviyeyi taşıyan sınırla birlikte hesaplanır; OVR için şişirilmiş başlangıç özellikleri üretilmez. Alınmış eski kartların özelliği/OVR’si düşürülmez. Bekleyen eski teklifler bir defalık onarılır; bedel/kimlik korunur. Her girişte yeniden zar atılmaz. Gerçek arayüz ilk kamp dönüşü doğrulamasında 24 ücretli yükseltme ve sıfır otomatik tekrar kamp gözlendi; altı oyuncu 12–13 seviyesine geldi. Boş beklemeyi satın alma sayısıyla gizleme: ayrı oyuncu yükseltme aralığı ölçülür. Bu deney insan oyuncuda tutunma kanıtı değildir.


### İlk departmanın üç bloğu — 28 Ekim

Gönüllü Kulüp Asistanı seçim menüsünde Hızlı İnternet, Otomatik Asistan ve Düzenli Çalışma ilk açılıştan itibaren görünür. Önkoşulu olan Düzenli Çalışma gizlenmez; “Önce Otomatik Asistan kur” açıklamasıyla pasiftir, asistan alınınca açılır. `pickerRooms` seçim listesi için kilitli seçenekleri içerebilir; boş/yeni alan gösterme hesabı hâlâ gerçekten alınabilecek seçeneklere bakar. Var olmayan blok veya tamamlanmış departman için sahte yeni alan eklenmez. Test `tests/test-first-department-blocks.cjs`: ilk üç seçenek, interneti önce alma, kilidin korunması, asistan sonrası açılma ve üçüncü alımdan sonra boş alanın kalkması. `tests/test-exhausted-blocks-camp-stage.cjs` aşama 1–4 eski null alanlar ve son alım temizliğini ayrıca doğrular. Görsel `audits/first-department-three-blocks.png`.


### Kariyer/tutarlılık revizyonu — 28 Ekim, 15 maddelik istek

Güncel davranış ve ölçümler [docs/CAREER-POLISH-AUDIT.md](docs/CAREER-POLISH-AUDIT.md) içindedir. Bu kayıt önceki mental ve geçiş açıklamalarının üzerindedir.

- Lig sonunda önce mevcut sonuç penceresinde sıra/galibiyet/puan gösterilir; ardından tek ana Devam eylemi geçişe götürür. Sezonu incele ikincil kalır. BAL daveti aynı aşağıya yaslı kulüp sorumlusu sahnesinin iki repliklik çeşididir; yeni pencere ailesi yoktur.
- Ortak tutorialın karanlık bölgesi oyun düğmelerini/navigasyonu tetiklemez. Hedef ve Devam/Anladım kullanılabilir. Video sırası tek cümlelik ortak rehberdir; başka modalın arkasında açılmaz, ilk görülmede kaydolur.
- Sosyal marka ve alt menü son kullanıcı kararıyla önceki yuvarlak baykuş assets/mascot/5.png dosyasını kullanır. Boş sıra/hazır paylaşım Double Note Strip döngüsü 3 sn; hareket azaltma korunur. Girişteki Ödülü al, yolculuk ekranına gitmeden atomik ödül alır.
- Transfer açılışı yatay kaydırmayı da kabul eder; dikey scroll ve düğmeler kart çekmez. Karşılaştırmada yetenek bölümü iki oyuncunun yalnız Legendary’lerini gösterir; ikinci gizli potansiyel 6 kamp kapısından önce görünmez. OVR altındaki küçük ayrı etiket gerçek Siyah/Gümüş/Altın/Mor materyalidir, gizli potansiyel açılmaz.
- Yeni normal/medya tüpü açılışında tutorial/modal/geçiş beklenir, Kulüp hat başına kamera kayar ve yeni tüp 1,8 sn vurgulanır. Kapasite artışı yeni hat değildir; yeniden yükleme mevcut tüpleri kutlamaz.
- BAL kataloğu fırsat tabanı %22, bloklarla en çok %46; üç kuru katalogdan sonra koruma, ilk transfer avantajı korunur. 2. Lig fırsat tabanı önceki %55 kalır. BAL güçlü üç rakip Legendary bütçemizi takip eder. 2. Lig’de dört güçlü rakip + bizim takım üst beşliyi oluşturur, son üç rakip BAL çıkışındaki açık sayıda kalır. Stat/OVR otomatik oyuncuyla ölçeklenmez.
- Aktif özellikler altıdır: smaç/blok/servis/manşet/pas/dayanıklılık. Mental görünür/eğitilebilir özellik veya maç baskı çarpanı değildir. Eski rol ağırlıklı mental katkı bir kez dayanıklılığa katılır; seviye/kamp/sınır korunur, yuvarlama en çok 1 OVR. Başlangıç ve eğitim kaydı birlikte taşınır, eski kadro mümkünse pre-mental-removal yedeğinde tutulur. Tam yükseltme hâlâ 3+2+1 puandır. Eski metinlerdeki mental indirim/akademi yönü yerine dayanıklılık kullanılır.

Kontrol: tests/test-career-polish-rules.cjs, tests/test-career-polish-browser.cjs, tests/test-club-introduction.cjs, tests/test-inplay-legendary-frequency.cjs; 138 ekonomi sezonu, 24 karşılaştırmalı native maç, 56 gerçek rakip kadrosu ve mevcut kamp/transfer/akademi testleri. Fiziksel telefon/çentik doğrulamasının yerine geçmez. Görseller audits/career-polish-*.png ve raporda listelenmiştir.

Ralli Legendary son düzeltmesi: normal yeteneğin 1,7 sn beklemesi ayrı tutulur; kendi Legendary beklemesi dolmuşsa bu bekleme yüzünden fırsat atılmaz. Eksi Tempo oyuncusu manşette kısa hücum için hazırlanır, set anında en çok 70px koşu aralığıyla seçilir; yalnız geniş aralık verip topa yetişemeyen animasyon üretilmez. 24 kontrollü native maçta ralli Legendary/100 sayı 11,88 → 19,00, Eksi Tempo 0 → 2, ikisi de gerçek hücum, sıfır konum-temas hatası. Ralli başına iki sınırı korunur.

### Transfer eylemleri, isim etiketi ve 3. aşama — 28 Ekim
Transfer katalog kartında tek belirgin eylem transfer düğmesidir. İncele ve karşılaştır aynı kartın altında 44px dokunma alanlı, çerçevesiz ikincil bağlantıdır. Portrede artış/düşüş işareti varsa aynı OVR farkı alt satırda tekrarlanmaz. Potansiyel ve eşit/yeni pozisyon açıklamaları korunur. Kart anatomisi ve transfer/karşılaştırma davranışı değişmez. Kontrol: tests/test-transfer-actions.cjs; audits/transfer-actions-320.png, -390.png, -480.png.
İsim etiketleri aynı konum ve renkleri korur; metin ölçümü/kırpması 96 kayıtla sınırlı önbellekte, 2x raster görüntüde hazırlanır. İsim/soyisim/takım değişince yenilenir. Sıcak çizim yolunda ölçüm ve fillText yoktur. tests/test-name-label-cache.cjs izole CPU testi; gerçek telefon FPS iddiası değildir. tests/test-optional-match-names.cjs gerçek maç görünümü ve kapalı varsayılanı doğrular.
3. aşamada Teknik Ekip ve Oyuncu Keşfi birleşerek Sportif Direktörlük olur. Medya ve İletişim bundan sonra yeni kart olarak girer; Oyuncu Keşfi kartından dönüşmez. Eski bloklar Sportif Direktörlükte korunur, medya 500 bütçeyle açılana kadar kilitli kalır. tests/test-stage-transition-flow.cjs normal/azaltılmış hareketi ve yeni kart kimliğini doğrular.

### Konuşma notaları ve vardiya kartı — 28 Ekim
Kulüp sorumlusunun başlangıç/BAL konuşması female_voice içindeki dört female_light OGG notasını sırayla kullanır. Sesler effects ses ayarına ve genel sessize uyar; tek seferde tek nota çalar. Ara OGG notaları yeni heceyle kesilebilir. Repliğin son harf/rakamını içeren nota final=true ile işaretlenir; bu nota doğal ended olayına kadar tamamlanır, bu sıradaki yeni istekler atlanır. Noktalama sessizdir; kuyruk birikmez. Replik süresince portre 4px yukarı/aşağı hareket eder; reduced-motion hareketi kaldırır. Replik değişince veya kapanınca yalnız yeni nota zamanlayıcısı ve hareket durur; çalan nota sonuna kadar duyulur. Genel sessize alma ve sekmeyi gizleme ses ayarlarının gereği sesi durdurabilir. Mevcut metin, Devam akışı ve konuşma kabuğu korunur.
Dinlenme Programı (sugar_boost), Mahalle’de hiç sunulmamışken BAL’da sıfır seviyeli önceki aşama kartı olarak oluşturulmaz. Yeni satın alma yolu kaldırılmıştır; vardiya verimi Kulüp Yönetimi’nde Vardiya Planı’nın 6–10. seviyelerindeki ek özelliğidir. Önceden satın alınmış Dinlenme Programı katkısı sayısal olarak korunur, yalnız Önceki aşama arşivinde bulunur; sahipsiz kart doğmaz, tamamlayıp kaybetme akışı oluşmaz. BAL yönetiminde Yardımcı Antrenör / Vardiya Planı / Çalışma Planı üçlüsü korunur. Önceki aşama arşivi yeni aşamanın üç blokluk kataloğuna ek bir yeni blok değildir.
Kontrol: tests/test-stage-block-layout-audit.cjs (24 aşama/kurulum/viewport durumu, en çok üç yeni blok türü, hayalet kart yok, eski yatırım korunur); tests/test-club-introduction.cjs (OGG metadata yükleme, nota çağrıları/temizlik, 10 tema/ölçü); tests/test-club-responsive-dock.cjs ve tests/test-fullscreen-layout.cjs. Gerçek ekran görüntüleri audits/stage-*-blocks.png ve club-introduction-*.png.

28 Ekim düzeltmesi: tests/test-guide-note-completion.cjs gerçek OGG oynatımında ended olayını, ara notanın kesilebilmesini, final notanın 30 hızlı isteğe rağmen tamamlanmasını ve sonraki dosyaya geçişi doğrular. tests/test-club-introduction.cjs on tema/viewport düzeninde üst vücut/yarım çerçeve/ben görüntüsünü ve kartlara özel eski kırpmanın korunmasını denetler. Görseller club-introduction-{light,dark,small}.png yeniden incelendi.

### Görünümü koruyan akış optimizasyonu — 28 Ekim
Boncuk sayısı, gönderim sıklığı, mevcut 85ms birleştirme, hız/travel-transition-rest değerleri, boyut/renk/parlama/katmanlar değişmez. Mevcut tek Canvas ve sprite önbelleği korunur. Yeni kota, yoğunlukta paket atlama veya hız düşürme yoktur.
scripts/game/menu.js aynı geometri ve zamanlama için rota parçalarının başlangıç/bitiş/sürelerini ortak önbellekte hazırlar. Geometri değişince veya yeni zamanlama geldiğinde yeni plan seçilir; yoldaki talimat eski zamanlamasını korur. En çok 32 plan/geometri saklamak aktif boncukları sınırlamaz. Biten paket nesneleri ve crossed Setleri en çok 256 boş nesneli havuzda tekrar kullanılır; aktif paket sayısı sınırsızdır. Manuel son çizim geçişi tamamlanmadan nesne geri dönüştürülmez; kaynak/bonus/ödeme/sprite/rota verileri temizlenir.
RoomRules.effects daha önce de sonuç önbelleği kullanıyordu. Şimdi her çağrıda bütün blok listesini metne çevirmek yerine önbelleğin sakladığı seviye/departman/blok girdileri karşılaştırılır; aynı uzunluktaki blok değişimi de yakalanır. AP, bütçe ve laneCarry hesapları değiştirilmez; dönen kopyanın bağımsızlığı korunur.
scripts/game/app-display.js bütün viewport/menü ölçümlerini CSS değişikliklerinden önce toplar. Aynı çağrıda CSS yazıp tekrar ölçerek zorunlu yerleşim hesaplatma azaltılır; ölçüler/CSS kuralları değişmez. Yerleşim modu değişince ikinci ölçüm planlanır.
Kontrol: tests/test-flow-precompute-equivalence.cjs (803b671 ile 11.574 rota örneği, süreler ve 120 ekonomi portföyü); tests/test-flow-pixel-parity.cjs (aynı 120 paketin Canvas PNGsi tam eşit, nesne tekrar kullanımında durum temizliği); tests/test-flow-density-budget.cjs (kesintisiz altı hat, gerçek çizimler, AP/bütçe tam ve tek kez); tests/test-flow-settlement.cjs; tests/test-manual-flow.cjs; tests/test-instruction-capacity.cjs ve browser; tests/test-club-responsive-dock.cjs; tests/test-fullscreen-layout.cjs. Yoğun akış ve normal/tam ekran ekran görüntüleri incelendi.

28 Ekim son revizyon: Ara konuşma notaları kesilebilir; yalnız repliğin son ses örneği korunur. Konuşmacı üst vücut, alt yarım çerçeveli gözlük ve tek ben kullanır. Son ses testi ve on tema/viewport kontrolü geçti. Ardından sosyal üst marka/alt menü önceki assets/mascot/5.png baykuşa geri alındı; 3 saniyelik nota döngüsü korunur.

### Baykuş pepper / erken video ve tutorial hedefleri — 28 Ekim
Loading pepper kayıtları gerçek zamanlı MediaRecorder yerine tools/build/build-boot-pepper-media.cjs ile 360 ayrı native kareden sabit 30 FPS üretilir. H264 baseline / yuv420p / faststart / 30 kare GOP; 520×424 çıktı, 260×212 gösterim. Kaynak simülasyon 2x native rasterdır; oyunda ikinci maç motoru veya canlı iframe açılmaz. İki MP4 yaklaşık 140KB. FFmpeg yalnız geliştirme sırasında gerekir (FFMPEG_PATH veya --ffmpeg=); oyunda ek runtime yok. Normal skill kayıt üreticisi pepper dosyalarını korur, değişken kare aralıklı eski yöntemle tekrar yazmaz.
Arşivdeki scripts/game/boot-pepper-player.js video öğesinin hemen arkasında çalışacak şekilde hazırlanmıştı; 29 Ekim itibarıyla üretimde yüklenmez. scripts/game/boot.js kaynak/oynatma seçimini tekrar yapmaz, yalnız mevcut hazır olma/minimum süre ve temizliği yürütür. Minimum açılış süresi uzatılmadı. Azaltılmış harekette yalnız poster yüklenir.
Kulüp sorumlusunun ilk cümlesi güncel profil adıyla “Mahalle kulübümüzün başına geçtiğin için teşekkür ederim, Deniz.” biçimindedir; isim textContent yoluyla gösterilir. Tutorial tıklama engeli yalnız tek hedef DOM düğümüne değil, gerçekten çizilen bütün aydınlık maskelerine göre çalışır. Böylece instruction-path/arrival adımlarında ayrıca aydınlatılan Talimat ver düğmesi tıklanabilir. Karanlık alanların pointer/klavye aktivasyonu engellenir; engellenmiş olay rehber adımı ilerletmez.
Doğrulama: tests/test-boot-owl-playback.cjs (320/390, tek src, ters başlangıç, 4x CPU altında gerçek decode, 500ms ana iş yükünden sonra medya saati ilerlemesi, reduced-motion ve normal kapanış), audits/boot-owl-cfr.json (iki dosyanın 360 karesinin 30 FPS zaman damgası), tests/test-tutorial-highlight-input.cjs (gerçek yeni profil, isim, ilk dokunma, ek aydınlık hedefte tıklama/klavye, karanlık navigasyon), tests/test-club-introduction.cjs, tests/test-legendary-unlock-preview.cjs. Ekran görüntüleri audits/boot-owl-{320,390}.png ve tutorial-highlight-input-{320,390}.png incelendi. Fiziksel cihazlarda sıfır dropped-frame garantisi değildir; sentetik 4x CPU örneğinde başlangıçta 320px 7, 390px 3 dropped frame ölçüldü, 500ms iş yükü sırasında ek düşüş ölçülmedi.

### 29 Ekim — Sade loading, mavi isim ve yerel oyun testi
Loading pepper geçici olarak kaldırıldı: index.html ve beta girişinde video/erken oynatıcı yok; MP4 isteği atılmaz. Eski video ve üretici dosyaları geri dönüş için korunur. Mahalle departmanlarında room-player öğesi yoktur. Kulüp sorumlusunun repliğinde yalnız seçilen isim club-guide-player-name spanı ile mavi (#226b9e; koyu temada #8acdf3) gösterilir; metin textContent ile eklenir.
Oyun testi Ayarlar → Hileler → Oyun testi içinde iki eylemdir: Test kodunu al ve Kodu incele. 3. aşamanın bütün kendi maçları kaydedildiğinde arka planda kod oluşur; yeni popup ile maç/lig akışı bölünmez. Kod dialogu ortak GameUI.selection ailesindedir, 366px genişlik ve içeriğe göre yükseklik, dar/yatay ekranda içerik kaydırması kullanır. Kod kopyalama ve .txt indirme vardır. Yeni oyun başlasa da eski test kaydı açılır listeden seçilebilir.
playtest-report.html bağımsız yerel inceleyicidir; oyun motoru/maç/önyükleme yüklemez. Kod yapıştırılır veya .txt seçilir; görünür/etkileşimli süreler, oturum tablosu, son kadro (renk, yıldız, seviye, OVR, yetenek), filtrelenebilir aranabilir zaman çizgisi gösterilir. Ham olay ayrıntıları açılır satırlardadır. Kullanıcı verisi HTML olarak işlenmez.
Kayıt kendi IndexedDB veritabanındadır; oyun localStorage kayıtları/RNG/metotları değiştirilmez. Kontrol aralığı 5 saniye, anlamlı UI tıklamasından sonra anlık okuma ve 250ms birleştirilmiş asenkron yazmadır; otomatik talimat başına yeni dinleyici/DOM işi yoktur. Gerçek başarılı lig sonucu yalnız spiker-league-result bildirimi yayınlar. Kod sıkıştırma ve sürümlü kendi-kendine-yeterli veri içerir; sunucuya yükleme veya harici takip isteği yoktur. Kayıt kurulduğu andan başlar, eski hamleler uydurulmaz. Ayrıntılar docs/PLAYTEST-RECORDING.md içindedir.
Kontrol: tests/test-playtest-recorder.cjs (blok/transfer/yükseltme/kamp/maç, 3. aşama sonu otomatik kod, reload ve yeni oyunda eski kod, kaynak/RNG değişmezliği, 320/390/yatay dialog, 320–1440 inceleyici, filtre/bozuk kod/XSS); tests/test-playtest-failure-safety.cjs (IDB yokken oyun/AP sürer, ham kod fallback); tests/test-boot-owl-playback.cjs artık sade loading ve sıfır video isteğini denetler; tests/test-club-introduction.cjs mavi isim ve karakter yokluğunu denetler. Native yoğun akış testi aynı AP/bütçeyle geçti. Görseller audits/playtest-*.png, club-introduction-*.png ve boot-minimal-mobile.png incelendi.

### 29 Ekim — Ayarlar, test kaydı ve alt menü hizası
Oyun testi artık Ayarlar → Hileler içinde bir alt gruptur. Pasif kayıt ile ilerlemeyi değiştiren araçların farkı açıklanır. Ayarlar sabit başlık/kapatma ve tek iç kaydırma kullanır; açıklamalar etiketlerin altında, eylemler sağda hizalanır. Açık/koyu tema aynı düzeni korur. Alt navigasyonun paddingi 480px genişliğin içine alınır; kulüp çerçevesinden taşmaz. Loadingde yalnız eski seken voleybol topu geri geldi; pepper video hâlâ kapalıdır. Azaltılmış hareket tercihi sekmeyi durdurur.
Doğrulama: tests/test-settings-revised.cjs (320/390/844/1440, gerçek dock sınırları, test bölümünün Hileler içinde olması), tests/test-fullscreen-layout.cjs, tests/test-playtest-recorder.cjs ve tests/test-boot-owl-playback.cjs geçti. settings-revised ve settings-cheats ekran görüntüleri incelendi.

### 29 Ekim — Karakter parçalarının vektöre geçişi
Yeni assets/sources/characters/Vector tabakaları ve Spritesheet XML isim/ölçüleri kullanılarak 420 parça assets/sources/characters/parts altında path-only SVGye çıkarıldı. Sprite XML koordinatları vektör koordinatı değildir; şekiller eşleştirilip doğal genişlik/yükseklik korunmuştur. İlk palet karşılaştırmasında eski PNGdeki bazı kıyafet renkleri kaynak tabakadan farklı bulundu; vektör dolgu renkleri mevcut oyundaki palete eşlendi. Onaylı yerleşimler, ölçek/pivot/rotation, kart kırpması ve animasyonlar değişmez. SVG rasterizasyonunda ince yüz çizgilerinin antialias sınırları PNG exportuyla piksel piksel aynı değildir; gövde/saç siluetleri %98 üzeri örtüşür, ayakkabılar %97 üzeri; küçük yüz parçaları ayrı doğrulanır. Gerçek önce/sonra portreleri audits/vector-swap/portraits-before-after.png içindedir.
Karakter yaratma/düzenlemede mevcut görünümü koruyan Saç modeli seçicisi vardır: altı kadın, yedi erkek modeli. Erkek modeller yalnız appearance.profileHair yoluyla profil portresine uygulanır; transfer/akademi/rakip/oyuncu üretim havuzu kadın saçlarıyla kalır. Man8 tek başına saç değil favori parçasıdır, tek model olarak sunulmaz. Kaydedilmiş eski kadın portreleri ve oyuncu özellikleri yeniden üretilmez.
Kök PNG klasörü artık bu parçalar için çalışma zamanı veya canonical build kaynağı değildir. Eski PNG/... adları yalnız kayıtlardaki sabit parça kimlikleridir; içerik data:image/svg+xml olarak gömülür. Yeni parça istekleri/animasyon döngüsü eklenmez. team-asset-data yaklaşık 348 KB; dosya protokolünde Canvasın güvenli kaynak davranışı korunur. Oyun içi mevcut vektör gövde rigine/pozlara dokunulmaz. Kaynaklar ve üretim adımları assets/sources/characters/README.md içindedir.
Kontrol: tests/test-character-vectors.cjs, tests/test-character-vector-integration.cjs ve tests/test-appearance.cjs. PNG istekleri engelliyken profil oluşturma/kayıt/yeniden yükleme, 13 model, 320/390/1440 ölçüleri, 2.000 oyuncuda erkek saçının hiç üretilmemesi ve native maç yükleme geçti. tests/test-vector-game-integration.cjs aşama 1 ve 3 gerçek maç akışı ve SVG zaman ilerlemesini geçti. tests/test-match-intro.cjs eski fikstürde dil seçim penceresinin tıklamayı engellemesi nedeniyle tamamlanmadı; başarılı sayılmadı. Görsel kanıtlar audits/vector-swap altında.
Ek doğrulama: tests/test-character-vector-build.cjs kök PNG klasöründeki bütün okumalara hata verdirir; canonical bundle, editör/maç/lab gömmeleri ve 36 yedek portre yeniden üretildiğinde dosya hashleri birebir aynı kalır. tests/test-skill-lab-vector.cjs 37 yetenek/üç zaman noktasında ve 16 hücum olayında native SVG çizim/aktör/zamanlamayı geçti. tests/test-club-introduction.cjs yeni profil → tutorial zincirini on tema/viewport durumunda geçti. Bu geçiş animasyon geometrisini yeniden tasarlamaz.

### 29 Ekim — Profilde dönüşümlü saç, gerçek gövde seçenekleri ve korunmuş aksesuarlar
Başka bir görünüm profil için erkek/kadın saçlarını sırayla getirir; kayıttaki son seçime göre devam eder. Profilde altı kadın ve yedi erkek saç modeli vardır. Erkek saçları yalnız profileHair ile profil portresine uygulanır; transfer, rakip, akademi ve kadro üretimine eklenmez.
Son kullanıcı kararı: karakter yaratma/düzenlemede sekiz gövdenin tamamı ve renkleri bulunur. Profilde manuel seçim serbesttir; rastgele erkek görünümünde kadın kesimli 4/8 seçilmez, kadın görünümünde bütün gövdeler seçilebilir. Rastgele görünüm önceki gövdeden farklı model getirir. Ayrı bir profileBody alanı kullanılır; oyunculara kopyalanmaz.
Oyun oyuncularında görselde dışlanan cepli/fermuarlı 2, 3, 6, 7 modelleri ve bütün renkleri kullanılmaz. Yeni normal oyuncu üretiminde yalnız sade 1 gövdesi mevcut görünüm verisinden deterministik seçilir; fazladan RNG çağrısı yapılmaz. Göz, yüz, saç, aksesuar ve palet üretiminin sırası değişmez. Mevcut kaydedilmiş yüzler, aksesuarlar ve özellikler yeniden üretilmez. Rezerve özel karakterlerin gövdesi korunur. Üretim kaynağı character-layout.json içindeki playerBodyModels listesidir. Profil kataloğu playerAllowed filtresine tabi değildir.
Omuz/bel orta ekseni, gövde üst kenarı ve diğer parçaların konumları korunur. Yeni gövdelerin yaka/cep/fermuar detaylarını kaybetmemesi için kaynak gölge oranları seçilen ana renge uygulanır. Önbellek en çok 64 model/renk girdisidir. Canlı maçın onaylı vektör hareket rigine ve pozlarına dokunulmaz; değişim portre/karakter oluşturucu tarafındadır. Kaynak gövdeler assets/sources/characters/parts/Profile/profile-body-*.svg içinde; eski PNG klasöründen okunmaz.
Göz boyutu/konumu, ağız ve burun değişkenliği, göz kırpma/yarım göz, gözlük/yarım çerçeve, ben, burun bandı, yıldız/kalp, iki altın küpe modeli, saç tokası ve ombre korunur. Profil tokasının alttaki eski saçın koordinatlarını kullanması düzeltildi; toka ve görünen saç aynı etkin parçaya bağlanır.
Doğrulama: tests/test-vector-accessory-preservation.cjs 300 seedde gövde parçası dışındaki bütün eski verinin aynı kaldığını, 143 farklı göz ölçeğini, aynı aksesuar geometrisini, ombreyi ve toka hizasını geçti. tests/test-profile-body-models.cjs sekiz farklı SVGyi, yaka gölgelerini, sabit omuz/bel merkezini ve çizim sırasında veri değişmediğini geçti. tests/test-character-vector-integration.cjs kadın/erkek sırasını, değişen gövdeyi, 13 saç/sekiz gövdeyi, kayıt/yenilemeyi ve 2.000 kadın oyuncuda yalnız 1/4/5/8 çıkmasını PNG istekleri engelliyken geçti. tests/test-character-vector-build.cjs PNGsiz tekrar üretimi doğrular. audits/vector-swap/preserved-accessories.png ve profile-body-catalog.png incelendi.
Eski tests/test-editor-details.cjs ve tests/test-editor-earrings.cjs 12 kontrol/25 parça bekliyor; mevcut editörde vektör geçişinden önce de 8 kontrol/30 parça vardır (4fcbaef ile asset URLleri dışındaki editör kaynakları aynı). Bu testler başarılı sayılmadı. tests/test-gradient-hair.cjs portre bölümünü tamamladı; eski court sprite src literalini bekleyen son asserti mevcut sprite biçimiyle uyuşmadı. Native portre ombresi yeni testte SVG ve gerçek render ile ayrıca doğrulandı.

### 29 Ekim — Göğüs çizgileri çevresindeki beyaz dikişin giderilmesi
4/8 gövdelerindeki ana dolgu, gölge çizgilerini içeren tamamlayıcı kesiklerle çiziliyordu. Tarayıcı iki ayrı parçayı antialias ile birleştirince iç kenarda alfa düşüyor ve açık arka plan beyaz hat olarak sızıyordu. Profil kaynaklarında ana dolgu kesintisiz dış siluete dönüştürüldü; gölge çizgileri bunun üstünde kalır. Yeni renk, stroke, kalınlaştırma, kontur değiştirme veya aksesuar değişimi yoktur. Ortak canonical kaynak hem profil hem oyuncu portrelerine gider.
Doğrulama: tests/test-chest-vector-seams.cjs önceki c4ea242 kaynaklarıyla karşılaştırır. İç şeffaf piksel sayısı model 4te 261den 0a, model 8de 322den 0a indi. Dış siluet örtüşmesi sırasıyla %99,95 ve %100. tests/test-profile-body-models.cjs sekiz gövde/omuz-bel bağlantısını geçti. Gerçek önce/sonra büyütme audits/vector-swap/chest-seam-before-after.png incelendi.

### Forma kimliği — 29 Ekim son revizyon

Portrede numara göğsün alt bölümünde ortada (gövde yüksekliğinin %58’i), gövde dönüşümüyle birlikte durur. İkincil renk yaka şeridi portrede 16 kaynak piksel genişliğindedir. İkisi de Mahalle sonrasında görünür. Maç karakterlerinde hiçbir forma numarası veya havada numara etiketi yoktur; maç yaka şeridi korunur. Forma numarası kadro sırası değildir: 1–99 arasında kimliğe bağlı atanır, kaydedilir; çakışmada ilk oyuncu korunur, sonraki oyuncu boş numara alır. Transfer sonrası kayıt sırasında da bu kontrol yapılır. Portre arkasında harf derecesi gösterilmez. Yükleme ekranı topu assets/balls/atlas-1.png (sarı–lacivert ilk top). Kontrol: tests/test-player-jersey-front.cjs, tests/test-native-jersey-trim.cjs.

### 29 Ekim — Eksik isteklerin tamamlanması
Oyuncu gövdelerinde cepli/yakalı modellerin yanında göğüs çizgili 4/8 de kaldırıldı; playerBodyModels yalnız [1]. Eski kayıtlar görünüm kopyasında uyarlanır, yüzler ve aksesuarlar korunur. Profil editöründeki sekiz gövde serbest kalır. Transfer tutorialı yetenek menüsünü açmaz; zorunlu skill detayı adımı kaldırıldı. Lig seçim/kimlik, 2. Lig ve 1. Lig geçiş pencereleri ile geçiş animasyonlarında ortak productionPaused kapısı otomatik/manüel talimatı durdurur. Medya işleri de bu sürede duraklar; kuyruk korunur ve iş bitiş zamanı duraklama süresi kadar ötelenir. Kulüp dokunma sürüklemesi dikey başladıktan sonra yatay da hareket edebilir; sayfa en üstteyken aşağı çekiş tarayıcı yenilemesine bırakılır.
Kontrol: tests/test-request-followups.cjs gerçek Chromium touch hareketi, üç geçiş penceresinde biriken otomatik talimatın harcanmaması ve kapanınca devamını test eder. Portre/maç numara testleri, aksesuar koruma, sekiz profil gövdesi, kart kademeleri ve PNGsiz canonical build geçti. Eski tests/test-transfer-shared-card.cjs üç skill beklerken mevcut sistem altı döndürüyor; başarılı sayılmadı. tests/test-social-video-queue.cjs eski kurulumda gizli kuyruk hücresine tıklamayı bekleyerek tamamlanmadı; başarılı sayılmadı.

Ek doğrulama: tests/test-request-followups.cjs gerçek sosyal medya işiyle geçişte transitionPausedAt kaydını, kapanışta iş süresinin ötelenmesini de geçti. tests/test-social-publishing.cjs eski clock kurulumunda boot ekranının kapanmasını bekleyerek tamamlanmadı; başarılı sayılmadı.

29 Ekim arma revizyonu: Mahalle sonrası oyuncu portresinde formanın seyirciye göre sol üst göğsünde gerçek takım arması yer alır. Arma ve numara gövde dönüşümünü paylaşır. Maçta ikisi de gösterilmez. Arma kaynağı mevcut ClubJourney.matchBadge; profil/lig kimliğiyle önbelleğe alınır, her renderda yeniden üretilmez.

29 Ekim portre kol revizyonu: Oyuncu portrelerinde iki kol ve eski uzun kol katmanı yüzle aynı ten renginde çizilir. Forma gövdesi, numara, arma ve yaka korunur. Yalnız playerPortrait bareArms ayarı kullanır; profil editörü ve maç çizimi değişmez.

29 Ekim kol aksesuarları: Oyuncu portrelerinin yaklaşık yarısı çıplak kollu kalır; kalanlarda tek/çift kısa kol bandı veya uzun koyu grafit kolluk vardır. Seçim oyuncu kimliğinden deterministiktir; render/yenileme rastgeleleştirmez. Aksesuar mevcut kol siluetine kırpılır ve kolun flip/rotation/scale dönüşümünü paylaşır. Forma numarası/arma/yaka ve maç rendererı korunur.

29 Ekim forma arması ölçüsü: portrede 28×30 yerine 36×38 kaynak piksel; sol göğüsteki yatay merkez ve üst hizası korunur.

29 Ekim oyuncu portresi kadraj düzeltmesi: Eski 150 65 300 355 kadrajı bileklerden keserek ten rengi kolları düz blok gibi gösteriyordu. Son kullanıcı kararıyla yalnız playerPortrait için 125 65 350 375 üst gövde kadrajı kullanılır: baş, omuzlar ve forma görünür; şort/bacak katmanları çizilmez, kart kutusu/OVR/yıldız/ülke hizaları değişmez. Profil editörü eski kadrajını korur; fullBody ve upperBody açık istekleri önceliklidir. Kontrol: jersey-roster-mobile.png ve jersey-front-colors.png elle incelendi; tests/test-player-jersey-front.cjs ve tests/test-portrait-arm-gear.cjs geçti.

29 Ekim portre kontrastı: Oyuncu kartlarının krem/ten rengiyle karışan portre zemini soğuk, mat salon mavisi-gri geçişle değiştirildi. Tüm kart kademeleri aynı zemin ailesini kullanır; gerçek elitlerde hafif lavanta, karanlık temada daha derin tonlar vardır. Yüz/gövde renkleri ve kartın başlık/isim/çerçeve materyalleri değişmez. Halo dolgusuz ve ince açık çizgidir.

29 Ekim portre arka plan taslakları: player-card-design-lab-v3.html#portrait-background-lab içinde üç set vardır: A Salon duvarı, B Maç ışığı, C Kulüp afişi. Her sette siyah/gümüş/altın/mor/potansiyel için ayrı palet, aynı gerçek portre ve kart anatomisi kullanılır. Ten ve tema karşılaştırması ile taslak seçimi vardır. Üretim zemini değiştirilmez; önizleme oyun motoru veya kayıt yüklemez.

29 Ekim arka plan taslağı tutarlılığı: Mor kartın eski elit stilinden gelen dolu transfer düğmesi ve kutulu karşılaştırma alanı yalnız arka plan laboratuvarında ortak kart görünümüyle eşitlendi. Renk kimliği korunur; diğer kartlarla aynı eylem hiyerarşisi ve disabled görünümü vardır. Set C doğrudan portrait-background-preview.html#background-set-C ile açılır.

29 Ekim üretim onayı: C — Kulüp afişi tüm üretim oyuncu kartlarında aktif. Siyah adaçayı-grafit, gümüş çelik mavi, altın mat altın, mor lavanta, potansiyel sıcak bakır paletindedir. Zemin üstünde hafif diyagonal alan/çizgiler vardır; statik CSS, yeni resim veya animasyon yoktur. Açık/koyu temada portre paleti sabit kalır, kart gövdesi mevcut tema kurallarını izler. Halo ve eski taban gölgesi kaldırılır. Arka plan katmanı z-index 0, portre 1, OVR/yıldızlar 3; pointer-events none. Transferde morun kapalı düğmesi ve karşılaştırma düğmesi ortak stille eşitlenir; aktif satın alma/yükseltme durumları korunur.

Üretim doğrulaması: tests/test-production-card-backdrops.cjs gerçek TeamView.transferCard ile beş farklı zemin, her kartta diyagonal/noninteractive katman, açık/koyu tema ve 320/390px içerik taşması kontrolünü geçti. tests/test-card-tiers-and-prospects.cjs kademe/yıldız ve transfer karşılaştırmasında gizli bilgiyi; tests/test-player-jersey-front.cjs gerçek BAL kadrosunu geçti. card-backdrops-production-light/dark.png ve jersey-roster-mobile.png incelendi.

Koyu tema ek uyumluluk: Potansiyel kartların bakır isim/ikincil yazıları koyu gövde üzerinde açık krem tonlarına çevrilir; maskeli yetenek alanı aynı koyu kâğıdı kullanır. Ten/portre paleti değişmez.

29 Ekim portre konturu denemesi: Yalnız player-card .card-art > img üzerinde dört yönde .65px sıcak kırık beyaz alfa konturu uygulanır. Bayrak/OVR/yıldızlar ve canlı maç karakterleri etkilenmez. Yeni animasyon, canvas döngüsü veya kart ölçüsü değişikliği yoktur.

29 Ekim kontur alternatifleri: player-card-design-lab-v3.html#portrait-outline-lab içinde Asahi Azumane / smaçör / #7 / 220 OVR kartı üzerinde dört taslak vardır: A ince grafit, B yumuşak gölge, C kenar ışığı, D silik kontur. Aynı ten, saç, kadraj, zemin ve kart anatomisi; yalnız CSS portre filtresi değişir. Yeni seçenekler üretime uygulanmaz.

29 Ekim portre paneli çerçeve taslakları: portrait-frame-lab bölümünde aynı Asahi kartıyla A ince iç çizgi, B çift çizgi, C dört köşe, D mat kenarlık bulunur. Yalnız fotoğraf alanını çevreler; kart dış çerçevesi/kadraj değişmez. Örneklerin tamamında aynı yumuşak portre gölgesi vardır. Çerçeve overlayi pointer-events none; üretime uygulanmaz.

29 Ekim A+D taslağı: portrait-combo-lab bölümünde A ince grafit karakter konturu (.45px koyu kenar) ve D mat portre paneli çerçevesi (5px açık mat kenarlık) birlikte gösterilir. Asahi örneği aynıdır. Bu kombinasyon henüz üretim onayı değildir.

29 Ekim canlı kart editörü: card-editor.html, tasarım laboratuvarında card-editor-lab. Gerçek kart şablonu ve native portre kullanır; oyun motoru/kayıt yüklemez. SVG alfa genişletme ile kontur, gölge veya ikisi; kalınlık/blur/offset/renk/alfa; dört panel çerçevesi, üç zemin, kart kademesi/ten/saç ve portre konum/ölçek ayarlanır. inputlar rAF ile birleştirilir, filtre ayarında portre yeniden üretilmez. Ayrı idle-spiker-card-editor-v1 anahtarına manuel kaydet/yükle, doğrulanan JSON içe/dışa aktarımı vardır. Üretime uygulama düğmesi yoktur; tasarım denemesidir.

Editör doğrulaması: tests/test-card-editor.cjs gerçek render görüntüsünün kontur ayarıyla değiştiğini, filtre değişiminde portre kaynağının aynı kaldığını, gölge/offset/blur ayarlarını, kademe/potansiyel maskesini, manuel kaydet-yükle-yenilemeyi, oyun kayıt anahtarına dokunulmamasını, bozuk kodun reddini ve JSON indir/yükle turunu test eder. 320/390px taşma kontrolü geçti; desktop ve mobil ekran görüntüleri incelendi.

29 Ekim editör ayarı üretimde: Kontur yerine shadow, 5px alfa genişletme, blur/offset 0, #263e4a ve %24 opaklık; 4px #e6e9d5 mat çerçeve, inset/radius 0, %100 opaklık. Tek paylaşılan SVG filtre belgenin başında bir kez kurulur; maç rendererı etkilenmez. JSON ten/saç/tier bilgileri örnek karakter içindir, oyuncular yeniden renklendirilmez. Kart türlerine özel onaylı C paletleri, desen ve kadraj korunur. Önceki beyaz drop-shadow kaldırıldı.

29 Ekim malzemeye göre mat çerçeve: Ortak 4px kalınlık korunur. Siyah #c2cbbd adaçayı-grafit; gümüş #c9dbe5 çelik mavisi; altın #e8d49f şampanya; mor #d6c7e5 açık lavanta; potansiyel #e4c4aa sıcak bakır. Kademe/prospect veri özniteliğiyle otomatik izler, açık/koyu temada portre zeminleriyle aynı kimliği korur.

29 Ekim forma ülke arması: Mahalle sonrası portrelerde takım armasının karşısında (seyirciye göre sağ göğüs) seçilen kariyer ülkesi bayrağı vardır. Oyuncunun nationality değeri dıştaki kişisel ülke rozetinde kalır; forma bayrağı CountryRules.current değeridir. 28×28 kaynak piksel, ince krem kenar; forma/numara ile aynı gövde dönüşümü. Ülke SVGleri CountryRules.flagSource içinde gömülüdür; data SVG portresinde dış dosya isteği veya canvas taint oluşturmaz. Cache anahtarları ülkeyi içerir. Maçta forma işareti eklenmez.

29 Ekim son opaklık kararı: Üretim portre kenar/gölge etkisinin opaklığı %24ten %15e indirildi; genişlik 5px, blur/offset 0 ve malzemeye göre 4px çerçeve korunur.

29 Ekim bant/kolluk temas gölgesi: Kumaşın iki bitiş kenarına 6 kaynak piksel genişliğinde, %22 koyu sıcak gölge; 1.25px blur uygulanır. Kumaşın altında kalan yarı örtülür; dışta yaklaşık 3px yumuşak temas kalır. Gölge kolun alfa maskesine kırpılır, dış siluete taşmaz ve aynı kol flip/dönüşümünü izler. Çıplak kolda üretilmez; genel portre gölgesi %15 olarak korunur.

29 Ekim kolluk boyu: Uzun kolluk portrede kolun %30–62 aralığını kaplar (önceden %43–96). Alt bitiş, üst gövde kadrajının içinde kalır ve altında ten payı görünür. Kısa bantlar ile kadraj/kart ölçüleri değişmez; temas gölgesi yeni kumaş bitişini izler.

29 Ekim maçta kol uyarlaması: scripts/game/player-arm-gear.js portre ve native maç için ortak deterministik aksesuar/uzunluk kaynağıdır. Maçın mevcut sleeve parçaları oyuncularda ten rengine boyanır; aynı oyuncunun tek/çift bandı ve kısa tutulan uzun kolluğu ilgili kol parçalarının SVGsine kırpılarak eklenir. Native poz/pivot/katman/salınım geometrisi değişmez. Hakem mevcut kıyafetini korur. Parça görselleri palet+aksesuar anahtarıyla bir kez rasterize edilir; kare başına SVG veya yeni canvas üretilmez. Forma numarası/arma/bayrak canlı maça eklenmez.

Doğrulama: tests/test-native-arm-gear.cjs altı aksesuarı altı pozda, çıplak tenli sleeve kaynağını ve 100 karede sıfır yeni görsel üretimini geçti; native-arm-gear-poses.png incelendi. tests/test-match-vector-characters.cjs 21 poz/stil, tests/test-skill-lab-vector.cjs 37 skill/16 hücum olayı, tests/test-vector-game-integration.cjs gerçek aşama 1 ve 3 maçlarını geçti. Portre aksesuar ve forma kontrolleri de geçti.

29 Ekim yeni oyuncu saç istisnası: Gönderilen düz açık alın modeli Man7, dokulu kısa model Man3 oyuncu üretim havuzuna alındı. Her modelin ağırlığı normal kadın modelinin yarısıdır (ombre/rezerve özel karakter havuzu değişmez). Diğer erkek modeller profil oluşturucuya özel kalır. Bu iki kısa modelin yaklaşık üçte birinde deterministik yan renk vardır; yalnız portrede alfa maskesine boyanır. Profil editöründe bu modellerde yan renk aç/kapat ve renk seçici vardır. Maçta her ikisi standart kısa saç olur; yan renk maç rendererına taşınmaz. Yeni kayıt alanı hairSides isteğe bağlıdır, eski karakterler yeniden üretilmez.

Saç doğrulaması: tests/test-short-player-hair.cjs 3.000 seedde Man3 ve Man7 için ayrı ayrı 189, normal modellerde 405–479 örnek gördü; diğer erkek stilleri üretilmedi. Rezerve havuzu kadın kaldı. İki modelde yan renk maskesi, profil seçicisi ve yan renk kontrolü; maçta short stili ve yan renk değişiminde sıfır yeni match asset kontrolü geçti. short-player-hair.png incelendi.

29 Ekim son düzeltmeler: Potansiyelli genç kartında yalnız Akademiye transfer et eylemi vardır; A takım yolu ScoutRules.hire düzeyinde de reddedilir. Akademi öncesi aşamalarda bu adayların düğmesi 1. Lig kapısını belirtir. Normal transfer ve mezun alma korunur. Kol aksesuarları %50 yerine yaklaşık %35 oyuncuda görünür (10.000 kimlikte 3483). Native bant aralığı %32–48, kolluk %22–50 ile omza yaklaştırıldı; portre aralıkları korunur. Ten rengi CharacterColors.skin ortak kaynağına bağlandı: özel head.tint, sonra gerçek ten SVG paleti, sonra eski palette.head yedeği. Eski üretim palette.head değerleri gerçek kaynak renkleriyle uyuşmadığından maç-portre farkı giderildi; eski kayıt yeniden renklendirilmez.

Kontrol: tests/test-prospect-and-match-colors.cjs normal transfer/akademi kaydını, potansiyelin doğrudan alımında sıfır kayıt/bütçe değişimini, gizli A takım düğmesinin programatik engelini, %34.83 aksesuar dağılımını ve sekiz gerçek portre/maç ten rengini geçti. prospect-academy-only.png, native-arm-gear-poses.png ve portrait-match-skin-colors.png incelendi. Akademi kuralları, kısa saç, native kol/forma ve 37 skill regresyonları da geçti.

29 Ekim Mahalle kıyafeti ve atlama kararı: Mahalle’de portre ve native maçta eski renkli forma kolları vardır; çıplak kol/bant/kolluk yalnız BAL ve sonrasında açılır. Önceden kapalı forma numarası/arma/bayrak/yaka kapıları korunur. Kısa Man3/Man7 saç ağırlığı .50den .35e düşürüldü; toplam hedef yaklaşık %10dur (3.000 seedde 265). Bu değişiklikler gözlük/küpe/toka/yüz aksesuar oranlarını değiştirmez; %35 yalnız kol bandı/kolluk oranıdır.
Geçişte Animasyonu geç tüm kalan sahneleri iptal eder: BAL doğrudan commit; 2. Lig ortak final commitine tek atlama, görüntü hazırlama bekleyişinden de çıkış; kamera, kart toplama/çevirme ve handoff animasyonları durur. Yeni Medya departmanı erken atlamada da aynı kimlikle kurulur. 1. Lig handoff animasyonu da atlanabilir. tests/test-transition-skip-and-mahalle-clothes.cjs iki geçişte başlangıç ve 1sn ortadan atlamayı, sonrasında sıfır ek sahne animasyonunu ve artık yüz/banner kalmamasını geçti. tests/test-vector-accessory-preservation.cjs 300 seedde yüz/diğer aksesuar üretiminin korunmasını geçti.

29 Ekim transfer karşılaştırma başlığı: Büyük Oyuncu karşılaştır başlığı/yüzeyi görselden kaldırıldı; erişilebilir başlık korunur. Geri düğmesi diğer menülerdeki dialog-nav-control ailesindedir; şeffaf sıfır yükseklikli sticky rayda içerikle kaymaz. Kademe yazısı yerine siyah/gümüş/altın/mor renk kimliklerini taşıyan 30×40 mini oyuncu kartı SVGsi vardır; title/aria-label kart türünü söyler. Transfer/kadro kıyas mantığı ve maskeli potansiyel görünümü değişmez.

Doğrulama: tests/test-transfer-comparison-ui.cjs 320/390 genişlikte açık/koyu tema, kaydırmada sabit geri düğmesi, yatay taşma olmaması, SVG kademe simgeleri ve kataloğa dönüşü geçti. Açık tema gerçek ekran görüntüsü incelendi. tests/test-card-tiers-and-prospects.cjs kademe ve gizli potansiyel regresyonu geçti.

29 Ekim karşılaştırma sadeleştirmesi: Kullanıcı kararıyla mini kademe kartları kaldırıldı. Üstteki 58px boşluk kaldırıldı; seçim alanı geri düğmesinin yanında konumlanır. Kartlar ve tablo daha erken görünür, portre ölçüleri korunur. 320/390 açık-koyu tema, sabit geri tuşu ve kataloğa dönüş testi geçti; ekran görüntüsü incelendi.

30 Ekim kadro değişimi: Çıkan ve giren oyuncu aynı modalda iki küçük gerçek portre kartı olarak, arada mevcut cycle ikonu ile gösterilir. Seçim öncesinde mevcut oyuncu görünür; sağda seçim yuvası, seçim sonrasında gelen kart ve özellik farkları vardır. İsim/OVR ve siyah-gümüş-altın-mor başlıklar korunur. tests/test-lineup-pair-ui.cjs ve tests/test-career-followups.cjs geçti; lineup-swap-pair.png incelendi.

30 Ekim sezon akışı: Sonuç ekranında sıralama, galibiyet / mağlubiyet ve puan bulunur. Devam sonrası ortak kulüp sorumlusu diyalogu açılır; son cevap Bölgesel Lig'e geçiş/kimlik oluşturmayı başlatır. Ek Mahalle tekrarı menüsü gösterilmez. Sonuç, diyalog, arma oluşturma ve terfi aralarında üretim durur; sezon tamamlanması da aralığı duraklatır. tests/test-season-dialogue-flow.cjs geçti.

30 Ekim arayüz ayrıntıları: Arma deseninde Yumuşak desen ve Tam kontrast seçenekleri vardır (opacity .22 / 1); forma temsili kaldırıldı. Transfer kartı sürüklenirken parmağı izler; kısa sürükleme geri oturur, geniş sürükleme veya hızlı hareket kartı değiştirir. OVR tutorialındaki 1800ms bekleme kaldırıldı; ilk kart açıklanırken sonraki kart ve kataloğu atlama eylemleri engellenir. Tahta eylemi hafif kabartma/kontrastla belirginleşir; Mahalle'de olmayan Keşif departmanını önermez. Sayı açıklamasından normal anonsa dönüş aynı kağıt dönme animasyonunu kullanır. Kadro portresi ve maç aynı takım renk kaynağını, libero zıt renkleri kullanır.

30 Ekim kayıt / isimler / performans: Ayarlarda Hata ve öneri bildir alanı bulunur. Serbest metin tarih, oyun günü ve aşamayla yerel test koduna eklenir; otomatik tamamlanmış kod da yeni raporla güncellenir. Maç izleme kaydı başlangıç/atlama/bitiş, görünür süre, görülen sayı ve son toplamı içerir. İsim modları Kapalı / Aktif oyuncular / Herkes; aktif mod yalnız topun hedefi, atan ve bloğa çıkan kişileri gösterir. İsim raster önbelleği korunur. Kayıt fotoğrafı maç sırasında periyodik alınmaz; eylemler 750ms birleştirilir. Saha sabit katmanı anahtar + asset revision ile önbelleğe alınır; sayı arayüzünün duraklama DOM işlemleri sadece değer değişince yapılır, blok geçmişi kopyalanmaz. Snapshot örneği ~1ms; masaüstü Edge rAF medyanı 16.7ms, p95 ~50–67ms. Fiziksel telefon FPS sorununun tamamen bittiği doğrulanmış değildir. tests/test-active-name-performance.cjs, tests/test-announcement-portraits.cjs, tests/test-playtest-recorder.cjs ve depolama-hatası güvenlik testi geçti.

30 Ekim ayarlar sırası: Hata ve öneri bildir bölümü kaydırılabilir ayarlar içeriğinin ilk bölümüdür; ses ayarlarının üstünde görünür. Bölümün tasarımı ve kayıt davranışı korunur.

30 Ekim tahta öneri metni: Aynı öneriyi yineleyen başlık + açıklama yerine tek açıklayıcı cümle h3 olarak gösterilir (view.copy; yoksa view.title). Oyuncu, özellik artışı, maliyet ve eylem alanları korunur.

30 Ekim portre lineart denemesi: Portre SVG'sinde baş/saç/boyun/gövde/kol ana parçalarına değişken ağırlıklı koyu çizgi eklenir. Üst-sol ince (.9), alt-sağ daha kalın (1.8 + .65/.85 kaydırma); renk #34403c, opaklık .65. Göz, kaş, ağız ve küçük aksesuar detayları ayrıca konturlanmaz. Önceden onaylanan genel silüet gölgesi .15 olarak korunur. Saçın gerçek alfa şekli 1.2px sağ / 5.5px aşağı taşınıp yumuşatılarak baş alfa maskesi ve üst %52 alın klibi içinde gölge verir; arka plana taşmaz. Efekt fullBody çıktısına uygulanmaz; maç rendererı değişmez. lineArt:false portre karşılaştırması için ham görünümü korur. Sekiz gerçek SVG görünümü portrait-variable-lineart.png üzerinden incelendi; gövde kırpımı, saç modeli, göz ölçeği ve aksesuarlar korunur.

Lineart doğrulaması: Kısa saç / yan renk testi ve 300 seedli aksesuar koruma testi geçti. Eskiyle tam SVG eşitliği karşılaştırmasında yalnız yeni stil lineArt:false ile devre dışı bırakılır; gerçek tarayıcı aksesuar örnekleri yeni stille render edilir. 143 farklı göz ölçeği, gözlük, küpe, toka ve yüz detayları korundu.

30 Ekim takım tanıtım çerçeveleri: MatchIntro kartları ve libero şeridi, ortak CampRules.cardProgress sonucundaki data-card-tier ile siyah/gümüş/altın/mor çerçeve kullanır. Çerçeve ve alt kenar gölgesi kademe rengindedir; portre alanı/ölçüleri korunur. Koyu temanın genel yeşil çerçevesi bu ekranda kademe rengini ezmez. Lig tablosu altındaki puan/eşitlik kuralları ve Yeni sezon · tur / maç tamamlandı paragrafları DOM'dan kaldırıldı; hesaplama kuralları değişmedi. Dört kademe açık/koyu temada doğrulandı, lig tekrar renderında hata olmadı; intro-tier-frames-light.png incelendi.

30 Ekim son portre kararı (önceki lineart denemesinin yerine): Saçın alına düşen gölgesi tamamen kaldırıldı; ilgili maskeler ve filtreler üretilmez. Lineart tek birleşik karakter silüetinin dışına uygulanır, parçalar ayrı ayrı konturlanmaz. Yalnız gövde/formanın sınırında içe doğru ince ek çizgi vardır; dış konturla kalınlık ikiye katlanmaz. Yüz, saçın alın sınırı, boyun ve kol iç birleşimleri çizgisizdir. Sekiz portre portrait-silhouette-lineart.png üzerinde incelendi. Gölge olmaması ve yalnız silhouette/torso grupları doğrulandı; 300 seedli aksesuar/göz geometrisi testi geçti.

30 Ekim çizgi rengi: Silüet ve gövde lineartı sabit koyu mürekkep yerine bağlı olduğu gerçek görüntü renginin koyusu olur. SourceGraphic RGB .55 çarpanı ile koyulaştırılır; saç gradyanı, ten ve forma tonları yerel olarak takip edilir. Dış silüet / gövde kapsamı, değişken kalınlık ve gölgesiz alın korunur. Sekiz görünüm portrait-local-color-lineart.png üzerinde incelendi; SVGler hatasız yüklendi.

30 Ekim eşit lineart kalınlığı: Yönlü ince/kalın katmanlar ve bütün offsetler kaldırıldı. Dış silüet ve gövde çizgisi her yönde 1.5 SVG birimi kalınlık / .65 opaklık kullanır; bağlı parçanın .55 ile koyulaştırılmış rengi korunur. Saç gölgesi yoktur, iç yüz/saç/kol birleşimlerine çizgi eklenmez. 300 seedli aksesuar testi geçti; güncel portre galerisi görsel olarak incelendi.

30 Ekim ortak kadro karşılaştırma ailesi: Kadro değiştir (#lineupDialog), transfer sonrası as kadroya al (#transferLineupPrompt) ve kadro doluyken alternatifle değiştir (#transferReplaceScreen) aynı iki kart, döngü ikonu, özellik farkı satırları ve eylem tepsisini kullanır. Tek kaynak TeamView.renderLineupComparison / lineupOptionMarkup; yeni benzer karar pencereleri bu bileşeni veya eylem varyantını kullanmalı, ayrı kart/karşılaştırma anatomisi üretmemelidir. Yer seçimi takım ekranındaki seçilebilir oyuncu satırlarıyla yapılır; transferin eski açılır seçicisi yalnız durum uyumluluğu için gizlidir. Kalıcı ayrılma varyantı seçim listesi ve açık ayrılık uyarısını korur. Normal takım değişimi tek onay; transfer onay + alternatifte tut; kadro doluluğu onay + vazgeç eylemleridir. Başlık/kapat düğmesi, kademe portreleri, aralıklar, sabit tam genişlikli alt eylemler ve koyu tema fark satırları ortaktır.

Ortak karşılaştırma doğrulaması: tests/test-shared-roster-comparison.cjs 320/390 açık-koyu tema, iki gerçek portre, pozisyon seçiminin çıkan kartı değiştirmesi, iptalde sıfır bütçe/kadro değişimi, onaylı transfer+as kadro ataması, 30 oyunculu alternatif değiştirme ve alternatifte bırakmayı geçti. tests/test-lineup-pair-ui.cjs ve tests/test-transfer-comparison-ui.cjs geçti. shared-transfer-lineup-light/dark.png ile shared-transfer-replacement.png incelendi. Eski tests/test-transfer-lineup.cjs ve tests/test-transfer-replace-browser.cjs izole edilmemiş başlangıç akışında karşılaştırma ekranına ulaşma zaman aşımına düştü; başarılı olarak raporlanmaz. Yeni test gerçek satın alma ve kadro işlemlerini doğrular.

30 Ekim arayüz tamamlamaları: Portre siluetinin köşe yayılması yumuşatıldı, yaka uçları yuvarlatıldı; saç gölgesi eklenmez. Tahtalar güncel playerPortrait kaynağını kullanır; kariyer ülkesi/forma ve numara değişimi render imzasındadır. Maç tanıtım kartında kademe kimliği başlık, OVR, portre zemini ve isim alanında ortaktır; gerçek portre anatomisi korunur. Transfer ve kadro değişim düğmeleri malzeme renginde yükseltilmiş yüzey/press durumuyla görünür; yetersiz kaynak durumunun ayrı görünümü korunur.
Yeni hat açılışı doğrudan tüp başlangıcına kayar; yatay pan sıfırlanır, yeni hat yukarıdan aşağı 1.8sn kurulur. Kapasite güncellemeleri mevcut tüp düğümlerini yeniden yaratmaz. Reduced-motion durumunda uzama atlanır.
Kadro değişimi/transfer onayı/yer açma ailesi ortak iki sütun Legendary karşılaştırması kullanır; açık/kilitli ve gizli yetenek durumları korunur. Alternatif oyunculara geçecek açıklaması kaldırıldı. Takım sayfasının Kadro koleksiyonu/Bizim takım/sayaç başlığı; takvimde gün açıklaması; profilde Senin hikâyen; medya odası paylaşım rozeti kaldırıldı. Profilden küçük önceki/seç/sonraki arka plan müziği kontrolü gerçek GameAudio kanalını değiştirir; gerçek dosya adları kullanılır, ikinci müzik kanalı açılmaz.
Doğrulama: tests/test-flow-lane-install.cjs görünür başlangıç, sıfır yatay pan ve tek kurulum olayını; tests/test-flow-capacity.cjs 1/5–5/5 üretimi; tests/test-shared-roster-comparison.cjs 320/390 açık/koyu karşılaştırma ve satın alma/iptali; tests/test-vector-accessory-preservation.cjs 300 görünümde aksesuar korumasını; tests/test-ui-refresh.cjs sekiz arka plan dosyası/seçim ve tanıtım renderını geçti. Profil, tanıtım, hat ve karşılaştırma ekran görüntüleri incelendi.

30 Ekim yaka birleşimi düzeltmesi: Yalnız yaka ucunu yuvarlatmak yeterli değildi; Shirt1 omuz çıkıntısı ile tenli kolun üst kenarı ayrı basamak yapıyordu. Standart tenli kollu portrede boyun/gövde/kol parçaları, torso konumundan hesaplanan tek simetrik omuz konturuna kırpılır; ortak siluet lineartı bunun ardından uygulanır. Maç geometrisi, Mahalle kıyafeti ve profilin özel gövde modelleri korunur. Sağ ve sol yakın planlar kaydedildi; sağ yakada eski çift basamak kalktı. Portre aksesuar koruması (300 seed) ve native kol aksesuarı/100 kare cache regresyonları geçti.

30 Ekim eylem önceliği: Hızlı yükselt, kaynak yeterliyken kartın malzeme renginde dolu ve yükseltilmiş ana düğmedir. Oyuncu değiştir şeffaf, ince çerçeveli, gölgesiz ikincil düğmedir. Ortak kadro değişim/transfer onayı/yer açma panellerinde giren oyuncu solda, çıkan sağdadır; özellik değerleri ve Legendary sütunları aynı sırayı izler. Özellik oku sağdaki eskiden soldaki yeniye bakar; fark hâlâ yeni−eskidir. 320/390 açık-koyu ortak karşılaştırma regresyonu ve satın alma/iptal akışları geçti; ekran görüntüsünde sıra kontrol edildi.

30 Ekim düz kontur kararı: Blur, alfa yumuşatması ve yarı saydam lineart kaldırıldı. Dış kontur, portrenin RGB değerleri %55e koyultulmuş opak kopyalarının 1.2 kaynak piksel çevreye ötelenmesiyle, asıl portrenin arkasında çizilir. Gövde sınırı da aynı düz koyu renktir; genişlik boyunca gölge geçişi yoktur. Kart görselindeki ikinci %15 siluet efekti devre dışı; çift kenar birikmez. Omuz kırpması kesintisiz eğimle sürer; önceki kırpmanın bittiği yerdeki basamak kaldırıldı. Yakın plan görüntü ve 300 seed aksesuar regresyonu kontrol edildi.

30 Ekim profil radyosu: Basit select satırı yerine küçük krem gövdeli, adaçayı LCD ekranlı müzik çalar. Gerçek dosya adı, süre ve ilerleme çizgisi ekrandadır; ekrana dokunmak yerel şarkı seçicisini açar. Uzun ad ekran sınırları arasında ileri geri kayar; kısa ad sabit kalır. Önceki/duraklat/sonraki fiziksel tuşları ve küçük ritim çubukları kullanılır. Duraklatma yalnız menü müziğini etkiler, şarkı değişince korunur; mevcut tek GameAudio kanalını kullanır. Kapalı profilde arayüz yenilenmez, reduced-motion animasyonları kapatır. 320/390 taşma, uzun ad kayması, duraklat/şarkı değiştir/devam ve sekiz dosyanın seçimi tests/test-ui-refresh.cjs ile doğrulandı; profil ekran görüntüsü incelendi.

30 Ekim son kontur yöntemi: Sekiz ötelenmiş kopya ve gövdeye ayrı iç kontur reddedildi. Bütün portre tek SVG grubu olarak tanımlanır; arkada RGB %55 koyultulmuş tek use kopyası %0.9 büyütülür, önde asıl use kopyası çizilir. Blur/renk geçişi/erode yoktur. Ayrı onaylı 5px %15 #263e4a kart portre gölgesi geri etkinleştirildi. playerPortrait mevcut görünüm önbelleğini kullanır; kare başına portre üretimi veya yeni canvas eklenmez. Tek koyu kopya/iki use, iç kontur ve blur yokluğu, görünüm cache kontrolü ve 300 seed aksesuar regresyonları geçti. Yakın plan incelendi.

30 Ekim 1. Lig deseni: Aşama 4 sezon ve sıradaki maç kartları çelik petrol mavisi zemin üzerinde ince çift şev dokusu taşır. Krem kenar/yazı ve sıcak altın sayılarla mevcut lig kartı ailesi korunur; koyu tema aynı deseni daha koyu zeminde kullanır. Statik gömülü SVG desenidir; animasyon ve yeni asset isteği yoktur. Gerçek 1. Lig sezon kartı mobil ekran görüntüsünde kontrol edildi (audits/first-league-pattern.png).

30 Ekim portre kontur editörü: portrait-outline-editor.html bağımsız, gerçek TeamAppearance geometrisini kullanır. Koyu kopyada ayrı XY ölçek/konum/merkez, RGB koyuluğu ve alfa; portre gölgesi anahtarı; tam portre/sağ-sol yaka yakın planı; sürükleme ve zoom vardır. JSON kopyala/yapıştır/indir ve tarayıcıya kaydet/yükle içerir. Üretim ayarlarını değiştirmez. tests/test-portrait-outline-editor.cjs canlı konum, JSON, yeniden açılış kaydı, yaka görünümü ve 390px taşma testlerini geçti; ekran görüntüsü incelendi.

30 Ekim lig/kadro boşluk düzeltmesi: Lig paneli açıkken main üst boşluğu 4px, başlık üst marjı 3px; diğer menü ve safe-area alanları korunur. Kadro değişimi ailesinin iki portresinde sağ alt OVR fark rozetleri vardır: giren yeni−eski, çıkan eski−yeni; artış yeşil, düşüş sıcak kahve, eşit nötr. Aynı veri kaynağı gerçek TeamRules.overall değeridir. 320/390 açık/koyu ortak kadro/transfer regresyonu geçti, gerçek rozeti ekran görüntüsünde kontrol edildi.

30 Ekim editör hizalama kararı: Varsayılan koyu kopya ölçeği artık tam 1×1, XY konum 0; başlangıçta birebir asıl portrenin arkasındadır. Genel büyüklük kontrolü iki eksene birlikte çarpan uygular; ayrı XY kontrolleri korunur. Tam arkasına hizala düğmesi tüm geometrik çarpan ve konumları birebir eşleşmeye döndürür. Eski v1 editör kaydı bu yeni başlangıca taşınmaz; v2 alanına kaydedilir. Üretim portresini değiştirmez. Testte 1.02 genel çarpanın iki eksende uygulanması ve hizala ile 1×1e dönüş doğrulandı.

30 Ekim Legendary sahipliği: Ortak kadro değişimi ailesinde her Legendary sütununun üzerinde Giren/Çıkan etiketi ve oyuncunun tam adı yer alır. Portreler yukarıda kalınca da sütun sahipliği okunur; solda giren/sağda çıkan sırası ve yetenek gizliliği korunur. 320/390 açık-koyu transfer/kadro regresyonu geçti; legendary-comparison-owners.png incelendi.

30 Ekim geçici siyah kontur: Kullanıcı koyu kopya yöntemini şimdilik bıraktı. Üretim portresinde birleşik siluetin SourceAlpha alanı 1.2 kaynak piksel genişletilip düz opak #000000 ile doldurulur, asıl portre üzerine çizilir. Kopya ölçekleme, yerel renkli kenar, iç gövde çizgisi ve blur yoktur. Ayrı %15 portre gölgesi korunur; bağımsız kontur editörü değiştirilmez. Sağ yaka yakın planı incelendi; siyah filtre, koyu kopyanın yokluğu ve 300 seed aksesuar regresyonları geçti.

30 Ekim kulak dikişi: Kaynak head SVG yüz/kulak şekilleri tam bitişik olduğundan antialias çizgisinden alttaki siyah kontur sızıyordu. Yalnız portre baş kaynağında her dolgu kendi renginde .22 SVG birimi stroke ile hafif üst üste bindirilir; iç çizgi eklenmez. Düzeltilmiş kaynak parça yoluna göre bir kez cachelenir. Native maç kaynağı değiştirilmez. tests/test-portrait-head-seam.cjs gerçek browser kaynak ve yakın plan renderını doğruladı; portrait-ear-seam.png üzerinde noktalı dikiş kalktı. 300 seed aksesuar regresyonu geçti.

30 Ekim kontur inceliği: Siyah dış kontur yarıçapı 1.2den 0.9 kaynak piksele indirildi (%25 inceldi). Portre gölgesi ve kulak dikişi düzeltmesi korundu; yakın plan kontrol edildi.

30 Ekim takım üst boşluğu: Gizlenen takım başlığının ardından kalan main padding ve Oyuncu Merkezi üst marjı yalnız Takım paneli açıkken 5er piksele indirildi. Güvenli alan ve diğer menü ölçüleri korunur. Mobil gerçek görünüm ve hesaplanan değerler kontrol edildi (team-top-spacing.png).

30 Ekim loading topu: Mevcut atlas-1 topu korunur. 1.1sn döngüde çıkış yavaşlayarak, iniş hızlanarak ilerler; tepede 30px yükselir. Temasta kısa ve hafif ezilme, ayrılırken toparlanma ve küçük dönüş vardır. Zemindeki elips gölge yükselişte küçülüp solar. Yalnız CSS transform/opacity kullanır; yeni yükleme işi veya JS döngüsü eklenmez. index ve index-beta eşleşir. Reduced-motion kapalıdır. tests/test-loading-ball-bounce.cjs temas/tepe/iniş karelerini, 320px taşma ve reduced-motion durumunu geçti; gerçek kareler incelendi.

30 Ekim toplu düzeltmeler:
- Offline vardiya mevcut kurallarıyla çalışıyor: yalnız üretken saniyeler düşülür; tükenince 1 saat dinlenme, kayıt/yenileme ve uzun çevrimdışı aralıkta parçalı hesap eşdeğerliği doğrulandı. Ekonomi değiştirilmedi.
- Kamp giriş, aday, slot ve dönüş portreleri ortak playerPortrait kaynağına geçti. Maç öncesi yükseltme paneli portresi de aynı kaynakta. Oyuncuları seç; toplam ücret aşağıda cümlesi kaldırıldı; gerçek ücret ve eksik kaynak bilgisi korunur.
- Takım tanıtımı artık sabit grid ile kaydırmadan sığar; kart fotoğrafı alt kenara kadar cover doldurur, kesik gövde altında boşluk bırakmaz. Üç boyutta 320×568/390×700/390×844 test edildi. Küçük ekranda başlık/altlık ölçüleri uyarlanır.
- Tahta rakibe karşı açık yoksa kadrodaki belirgin OVR geriliğini gösterir. En zayıfın dışındaki as kadronun ortalamasından en az 5 OVR ve en az %20 geri kalması gerekir. Yükseltilebiliyorsa kartına yönlendirir; sınırdaysa kartı inceletir. Eksik pozisyon ve gerçek rakip açığı önceliği korunur.
- Alternatifler varsayılan yüksekten düşük OVR sıralanır. Sırala seçicisinde ters OVR, yeni transfer ve isim vardır. Seçim oyuncu/kadro verisini değiştirmez.
- Maça hazırlık forma numaraları ikon merkezinin x%50 y%58 noktasına merkezlenir; tek/çift haneler ve libero aynı kuralla hizalanır.
- Yedi sayı becerisi videosu yeniden kaydedildi: üç Legendary servis, Kombine, Eksi Tempo, Kusursuz Hücum Okuma, Hayalet Plase. Kayıt katmanı boş bir saha noktası seçer; servis kurtarış varyantları kapalıdır, top yere değer ve küçük sekmeyle durur. Hedef, çizgi dışından uzak ve skillin doğru saha bölgesindedir. Hayalet Plase hedef işareti de aynı yere bağlandı. Canlı maç/lab mekanikleri değiştirilmez. 720×900/30fps korunur.
- Vardiya ilk öğreticisinde maç gününde durduğu, maç sonrası devam ettiği ve 1 saat dinlendiği açıkça yazılır.
- Talimat düğmesinin üstündeki sarı parlak çizgi kaldırıldı; gün dolum alanı korunur.
Doğrulama: test-daily-shift, test-shift-rest-browser, test-board-ovr-outlier, test-camp-training-gap (96 dönüş), test-camp-economy-curve, test-camp-income-order, test-shared-roster-comparison, test-requested-ui-polish ve test-scoring-preview-landings geçti. Görseller audits altında incelendi. Eski test-blackboard/test-camps eski Mahalle vardiya ve kamp sınırlarını beklediği; test-camp-runtime VMinde IntersectionObserver bulunmadığı; test-whiteboard-advice eski başlangıç akışında beklediği için bu eski testler toplu yeşil kabul edilmedi. Güncel kurallar yukarıdaki gerçek tarayıcı ve ekonomi testleriyle doğrulandı.

30 Ekim Legendary CD ve 23 maddelik düzeltme:
- Legendary fırsatında rastgele kullanım kapısı yerine oyuncu/yetenek bazlı hazır olma kontrolü vardır. Kullanıldığı ralliyi takımı kazanırsa yeniden hazırdır; kaybederse sonraki üç tamamlanan sayı boyunca bekler. Bir oyuncunun beklemesi diğerini kilitlemez. Takımın Kalbi de aynı deftere dahildir. Pancake ayrı 12 saniyelik oyun süresi kullanır; sayı sonuçları bu süreyi yenilemez. Normal kurtarılamayan hücum ve başarısız ikinci dokunuşta da, önceki dokunan oyuncu dışında erişebilen kurtarıcı için çalışır.
- Eksi Tempo hazırlığındaki eski ortak zaman/yetenek tekrar engelleri kaldırıldı; uygun ön hat hücumcusunun hazırlık mesafesi genişletildi. Legendary seçim havuzunda özel nadirlik ağırlığı yok; mevcut oyuncunun kazanılmış yetenekleri değişmez. Açıklamalar kamera/çizim tekniği yerine oyuncunun sahadaki hareketini anlatır.
- Sky Ball yalnız ilk hazırlıkta başın arkasında çizilir; uçuşta normal ön katmana döner. Hazırlık kolu da o aralıkta başın altındadır. Uçuş sırasında ikinci duran servis topu çizilmez. Native lab ve Sky Ball önizleme videosu güncellendi.
- Tutorial açıklaması Devam bekliyorsa tamamlanmış bir koşul yüzünden kendiliğinden ilerlemez. Hedef aynı kalsa bile görünür alan dışına kayarsa yeniden konumlanır. Video sırası öğreticisi + tuşuna basmayı istemez. Mesai açıklamasındaki Bu sayaç ve sonrası kaldırıldı.
- Transfer katalogları bilinen OVR azalan sırada; gizli potansiyelin değeri açığa çıkarılmaz. Rakibin görsel kart kademesi OVR ve bulunduğu aşama üst sınırına göre hesaplanır; gerçek kamp/skill verisi değiştirilmez.
- Blok seçicide ikon 30px sabit yuva, iç SVG 24px; uzun vardiya/mesai açıklaması ikonu sıkıştıramaz. Eksik saat simgesi eklendi. Tribün Günlüğü avatarı geçerli top atlasını kullanır.
- Tahta önerisinin gerçek içeriği değişince kısa arayüz sesi gelir; aynı önerinin zaman/maliyet repainti ses çıkarmaz. Hızlı yükselt sesi .75 yerine .9 ölçeğinde; kart kademesi değişiminde ayarlara bağlı kutlama sesi vardır. Elle paylaşım/sıraya ekleme düğmesinde kısa basma animasyonu ve tuş sesi vardır; otomatik paylaşım sessizdir.
- Yeni hat kurulumunda o hattaki boncuklar ve varış geri bildirimi kurulum tamamlanana kadar bekler; diğer hatlar çalışır. Kazanım kaybı yoktur.
- Kamp günleri tek ondalıkla ve Türkçe yerel biçimde gösterilir. Yıldız tamamlanınca yeni kademe boyanır, dolma katmanı temizlenir ve yeni yıldızların her iki görüntüsü de son durumuna getirilir. Reduced-motion aynı nihai durumdadır.
- Gizli yetenek açma alanı krem/lavanta panel ve yükseltilmiş mor düğmedir; ayrı koyu neon/radyal tema yok. Gizli Legendary taşıyan oyuncunun üçüncü yıldızının ortasında küçük dik çizgi vardır; ortak takım/transfer kart dekorasyonu kullanılır.
Doğrulama: test-legendary-point-cooldown; dört gerçek seed maçında tamamlanma ve Eksi Tempo, normal/ikinci dokunuş Pancake test-legendary-cooldown-matches; test-sky-ball-layer-cleanup; test-flow-lane-install; test-camp-tier-return; test-hidden-skill-theme; test-polish-audio-guides; test-skill-lab-vector. audits altında Sky Ball tek top ve gizli yetenek ekranları görsel olarak incelendi. Ekonomi ve kamp ücretleri değiştirilmedi. Eski tüm testlerin geçtiği iddia edilmez; önceki notta kayıtlı eski fikstür uyumsuzlukları bu işin kapsamı dışındadır.

30 Ekim kadro modalı kapatma sabitlemesi: #lineupDialog, #transferLineupPrompt ve #transferReplaceScreen ortak comparison-dialog-shell yapısını kullanır. Başlık/kapatma ayrı sabit grid satırıdır; yalnız comparison-dialog-scroll kaydırılır, eylemler ayrı alt satırdır. Bu üç ekranda çarpıya scroll başına translate hesaplaması uygulanmaz. Yeni aynı aile ekranları bu kabuğu kullanmalı; kapatma kontrolünü kaydırılan içeriğe koyma. test-comparison-fixed-close gerçek transfer/iptal/onay akışını, üç varyantı, 320/390 genişliği ve açık/koyu temayı doğrular; farklı scroll konumlarında çarpının X/Ysi .5px içinde sabit ve dialog.scrollTop=0 kalır. Görsel transfer-lineup-fixed-close.png incelendi. Diğer menülerin ölçüleri değiştirilmedi.

30 Ekim maç FPS düzeltmesi: Native dominant renk çözümü görsel kaynağı + boyut + src anahtarıyla WeakMapte saklanır; misafir/hakem/bacak fallbackleri aynı pikselleri her kare tekrar okumaz. Yerinde boyanan canvas için dominant(image,true) açık yenilemesi vardır; kaynak/boyut değişimi otomatik geçersiz kılar, yüklenmemiş resim saklanmaz. strikeSide açık handedness/hand tercihini önce uygular; çıkarsanan yön oyuncu kimliği/görünüm referansı ve isim/numara/boy değişiminde hesaplanır. Aynı görünümü yeniden JSON.stringify/hash yapmaz. Yerinde görünüm değişiminde strikeSide(player,true) kullanılabilir. Görünüş, RNG, tick hızı, isimler, gölgeler ve Legendary efektleri değiştirilmedi. Labın ortak dominant/strikeSide fonksiyonları native ile senkron.
Doğrulama: test-match-fps-fixed-frame gerçek BAL kadrosunda aynı donmuş kareyi eski/yeni/yeni/eski sırasıyla 75er kez çizdi. Pixel hash dört koşuda aynı; eski kod75karede225piksel okuması, yeni kod0. CPU4x yavaşlatılmış testte ortalama16.44ms→9.15ms (%44.35azalma); fiziksel telefon FPS garantisi değildir. Renk yenileme/boyut değişimi, açık kol tercihi, görünüm değişimi test edildi. test-match-render-cache mevcut forma renk değişimi geçersizleştirmesini geçti; test-active-name-performance tüm/aktif isim modları, test-skill-lab-vector37skill/3an ve16temas, dört seed maç+Pancake/EksiTempo ve SkyBall katman testleri geçti. match-fps-fix-identical.png görsel olarak incelendi. İlgisiz yeni Font klasörüne dokunulmadı.

30 Ekim ek maç akıcılığı:
- Sabit native poz tabanlarında hazırlanan parça listesi poz+palet+katman/görünürlük bayraklarıyla cachelenir. Dinamik serve/projected-arm/vectorParts kaynakları eski hesap yolunu kullanır. Pivotlar koordinat/boyut/ölçek/pivot değerleri aynıysa tekrar kullanılır; değişim kontrolü vardır. Her palette poz varyantı en çok32 kayıttır, dış sahipler WeakMaptir.
- Yalnız bitişik ve aynı global gövde dönüşünü paylaşan sabit baş/gövde/ana saç parçaları 4x offscreen resimde birleştirilir. Kol, bacak, saç eki ve hareketli parçalar ayrı kalır; katman sırası korunur. Saydamlık, filtre, gölge efekti, özel katman veya dinamik poz varsa birleştirme atlanır. Canvas batch bütçesi8MiB ile sınırlı; toplam tarayıcı/GPU belleği bu sayı değildir.
- Gerçek kadro, oyuncu aksesuarı/paletiyle poz görselleri ve ayak/el varyantlarını takım tanıtımı altında hazırlar. İki oyunculuk işler arasında event-loopa bırakır. Takım renkli maskeler/oyuncu-top gölgeleri/kalp ışığı da önceden hazırlanır. squad-ready hazırlıktan sonra gönderilir; maç o sırada paused kalır, erken geçiş hazır olmasını bekler. İsteğe bağlı warmup hata verirse eski canlı çizim yoluna devam eder.
- MatchVectorCharacters.setOptimization yalnız ölçüm için hazırlık/batchleri ayrı kapatabilir; üretimde ikisi açıktır. Yeni arayüz/hile ayarı eklenmedi.
Doğrulama: test-match-smooth-optimization aynı karede optimizasyon kapalı/açık/açık/kapalı ölçer;11poz/görünürlük/saç senaryosu karşılaştırıldı. Hazırlık cachei100tekrarda0yeniden kurulum; warmup sonrası denenen pozlar0yeni görüntü. Dinamik smaç ve saydam efekt birebir; birleştirilenlerde küçük antialias kenarı farkı var (ortalama kanal farkı .16/255altı), geometri/hareket değişmedi. Görsel match-smooth-pose-comparison.png incelendi. Çizim çağrısı son örnekte183→153; süre sahne/cihazla değişir, fiziksel telefon FPS sözü verilmez. test-match-smooth-preload gerçek gateway/intro/skip,180canlıkare ve8MiBbellek sınırını geçti; headless örneği audits/match-smooth-live.json. test-skill-lab-vector37skill/3an ve16temas; test-match-render-cache renk değişimi; dört gerçek seed maç/Pancake/EksiTempo ve SkyBall katman regresyonları geçti. Eski test-match-preload yeni tutorialChoice fikstüründe talimat düğmesine ulaşamadı; yeni gerçek gateway testi bu kapsamı mevcut akışla doğruladı.

30 Ekim ek geri bildirim paketi:
- Ortak Tempo, etkin standart hatları çoğaltır; sıfır kapasiteli kapalı ara yuvaları çizime/çoğaltmaya taşımaz. Kısmi hatların gerçek1/5→5/5 kapasitesi korunur. test-silver-legendary-threshold tüm Tempo seviyeleri × boş/dolu üçüncü hat × kısmi/tam ikinci hat kombinasyonlarında sıfır boş hat olmadığını doğrular.
- Pancake karartmasındaki eski main>* seçicisi yeni match-arena sarmalını gizliyordu. Artık yalnız court-space/viewport ve native canvas siyah; skor/duyuru/kontroller ve ana uygulama normal kalır. Kurtarıcı renkli görünür. Kullanılmayan kol gövdenin altına kısa dinlenme pozunda alınır; tek aktif kol uzanır. Filtre/alpha/composite izole kurtarış çizimine sızmaz. test-pancake-visible-isolation sağ/sol kol, renkli pikseller, arena/canvas görünürlüğünü ve gerçek hold anını doğrular; screenshot incelendi.
- Kamp dönüşünün yıldız arkasında dört kademe için açıkça opak materyal yüzeyi ve ayrı çerçeve vardır; gümüş koyu gri-mavi, altın sıcak kahve, mor açık lavanta, siyah kırık beyaz. test-camp-tier-return6/12/18 ve reduced-motion, dolu arka yüzeyi doğrular.
- İkinci Legendary eşiği14kamptan9kampa, yani Gümüş1,5yıldıza çekildi; minimum3.aşama. Seçim zorunlu değildir: 9da mevcut ikinci potansiyel açılır. Gümüş başlangıcından(6kamp,3.aşama) itibaren yeteneğin yönü isteğe bağlı seçilebilir. Eski kazanılmış yetenekler/tercihler korunur. İlgili metinlerde eski Altın1yıldız/ek3kamp zorunluluğu kaldırıldı. Çizgi yerine, henüz açılmamış Legendarynin o kademedeki gerçek yıldız noktasında küçük altın elmas pin vardır. İlkLegendary siyah1,5; ikinci gümüş1,5. test-names-milestone-profile ve test-second-legendary-camp-return gerçek9.kamp dönüşündeki açma eylemini doğrular. Önceki14kamp/1.Lig şartı notları bu kullanıcı kararıyla geçersizdir.
- Aktif oyuncu isimleri normal varsayılandır. Eski zorunluoff kayıtları bir kez activeye taşınır; sonradan seçilen off/all korunur. Diğer hileler eskisi gibi kapalı başlar. Ayarlardan değiştirilebilir.
- Loading topu yalnız Y ekseninde seker; dönüş kaldırıldı, squash ve gölge korunur. Native topun örneklemesi yüksek kaliteli yumuşatmaya geçti. Fizik/temas/RNG değişmedi;60/120Hz ve slow-motion ara kare testleri geçti. Fiziksel telefon testi yapılmadı. Eski test-match-motion-browser dil seçimi fikstüründe takıldı; mevcut motion birim testi ve gerçek gateway180kare testi doğrulama olarak kullanıldı.
- Başlangıç sorumlusu NPC yalnız kendi portresinde lower-half-angry göz, yakalı profile-body-5 ve iki önceden üretilmiş ağız karesi kullanır. Konuşurken ağız değişir, bitince kapanır; son ses davranışı korunur. Üç replik içinde teste teşekkür eklendi, seçilen isim mavidir. Diyalog kağıdı/konuşmacı vurgusu küçük ölçüde geliştirildi;10tema/viewport ve açılış→tutorial akış testi geçti.
- Profil yaratmada/editlemede manuel saç ve gövde dropdownları şimdilik gizli; kayıtlı görünüş, rastgele görünüm ve renk kontrolleri korunur. Oyuncu üretimi etkilenmez.
- Playtest kodu sistemi: test-playtest-recorder gerçek blok/yükseltme/transfer/kamp/maç adımları, yenileme,3.aşama otomatik kod, rapor okuyucu/filtre/bütünlük/XSS ve320/1440boyutlarını geçti. test-playtest-failure-safety depolama reddinde oyunun/APnin çalışmasını doğruladı. Sistemin üretim mantığı bu işte değiştirilmedi.
Diğer kontroller:37skill/3an+16temas lab, dört seed gerçek maç/Pancake/EksiTempo, yükleme-intro/skip, isim performansı, loading bounce ve flow install geçti. Görseller audits altında güncellendi. YeniFont klasörüne dokunulmadı.

30 Ekim kulüp sorumlusu yeniden tasarımı (önceki NPC görünüşünü geçersiz kılar): Kullanıcı yalnız yarım çerçeveli lower-rim gözlüğün aynı kalmasını istedi. Rehber v2 sabitseed ile yeniden kuruldu; gümüş kadın4 saç modeli, açık ve daha belirgin gözler, koyu kaşlar, petrol antrenör ceketi(profile-body-6), altın küçük küpe. Eski ben/yarım sinirli göz/yeşil yakalı gövde kaldırıldı. Değişiklik yalnız rehbere aittir; oyuncu üretimi/kayıtlı profil değişmez. Konuşmanın iki önceden hazırlanmış ağız karesi ve son ses davranışı korunur; hafif2px konuşma bobu vardır.
Diyalog tek tutorial-kağıt paneli ve birleşik alt eylemdir; konuşmacı etiketi, küçük3parça ilerleme göstergesi,1/3sayacı ve altın Devam/Başlayalım düğmesi kullanır. Metin değişimi160ms hafif kayarak/solar; reduced-motionda kapalıdır. Oyuncu ismi mavidir; replikler/tekseferlik gösterim/lig geçişi mantığı korunur. Eski üst üste eklenmiş NPC stil kuralları styles/game/ui-components.css içinde tek aileye toplandı, styles/game/menu-game.css içindeki çakışan override kaldırıldı. Şeffaf dış VN kabuğu, alt navigasyon/güvenli alan üzerindeki konum ve küçük ekran sınırları korunur.
Doğrulama: test-club-introduction10açık/koyu viewport,320×568ve844×320dahil; ağız aç/kapa,gözlük,Devam/Escape/reload/evet-hayır ve normal tutoriala dönüşü geçti. test-season-dialogue-flow sonuç/mağlubiyet,üretim duruşu,lig arası diyalog ve cevaptan kulüp oluşturucuya geçişi geçti. club-introduction-light/dark/small görselleri incelendi. YeniFont klasörüne dokunulmadı.

### 1 Kasım — Sabit alt menü ve arma yüklemesi
Hızlı kaydırma/araç çubuğu animasyonundaki negatif visualViewport offsetleri kırpılır. Alt menünün alt boşluğu yalnız metin girişi odağında klavye görünür alanı için hesaplanır; normal kaydırmada sıfırdır. Mevcut safe-area ve mobil ölçüler korunur. Önceki yaylanma sürerken yeni düğme basışı eski yayı durdurur; ilk kasıtlı tıklama yutulmaz. Arma PNGleri gömülü CrestSymbolData üzerinden yüklenir; ağ kopukluğu geçici sembolü kalıcı yapmaz. Görseller hazır olunca arma önbelleği, sıradaki maç ve takım görünümü bir kez yenilenir. Kontrol: tests/test-dock-crest-reliability.cjs, tests/test-scroll-spring.cjs, tests/test-reset-progress-browser.cjs. Gerçek telefon üzerinde kinetik kaydırma testi yapılmadı.

Sıfırlama ek kontrolü: Ayarlar/onay penceresi açılır açılmaz eski tutorial hedef delikleri temizlenir; 400ms güncelleme aralığını beklerken İlerlemeyi sıfırla ilk basışı engellenmez. Diğer tutorial hedefleri dışındaki tıklama engeli korunur. tests/test-reset-progress-browser.cjs eski tutorial aynı anda görünürken ilk basışı, Vazgeç ve onay/reload akışını doğrular.

### 1 Kasım — Açılış tutorial temposu
İlk talimatın sahaya/APye ulaşmasını gösteren mevcut akış korunur. AP açıklaması görünürken Talimat ver düğmesine beş kez basılması adımı otomatik tamamlar; eski 8,5 saniyelik otomatik kapanma kaldırılmıştır. Açıklama elle kapatılırsa da aynı geçiş uygulanır. AP adımı tamamlandıktan tam bir saniye sonra ilk Yeni alan aç/blok açıklaması mevcut tutorial ailesiyle açılır; eski 2,5/6 saniyelik beklemeler bu geçişe uygulanmaz. Görülmüş açıklamalar yenilemede tekrarlanmaz. Kontrol: tests/test-opening-tutorial-cadence.cjs (dokunmadan9s bekleme, ilk dört basışta kalma, beşincide geçiş,1s gecikme, gerçek talimat sayısı ve reload).

### 1 Kasım — Ulusal 2. Lig beta kapanışı
Aşama3 sezon sonucu ilk gösterilir; Devam yanıtı veya sonuç ekranını kapatma ardından mevcut kulüp sorumlusu aynı diyalog ailesiyle gelir. Üç replik: betanın burada bittiği; 1. Lig henüz hazır olmadığı ve teste teşekkür; test kodunu paylaşma daveti. Son yanıt Test kodumu al olup mevcut Oyun testi kod ekranını açar. Sıralamadan bağımsız bütün sezon sonları kapsanır. Son repliğe kadar kapatma/ESC yoktur; bitirilen konuşma aynı sezon kaydında otomatik tekrarlanmaz, Beta testini tamamla düğmesinden yeniden erişilebilir. Normal akış 1. Lig taslağına geçmez; hiledeki start(true) taslak erişimi korunur. Üretim lig arası boyunca durur. Recorderın kayıt/kod biçimi değişmez, kod APIyle aynı mevcut pencereye açılır; pano izni reddinde seçili tam metin üzerinden kopyalama yedeği vardır. Kontrol: tests/test-beta-ending.cjs (üst/alt sıra, otomatik/Devam yolları, gerçek pano→decode, izin reddi yedeği, yenilemede aynı kod, küçük/yatay ekran ve açık/koyu tema), tests/test-playtest-recorder.cjs. Eski tests/test-first-league-academy-browser.cjs kaldırılmış academyFacilityAction düğmesini arıyor; taslağa test geçişinin kendisi çalıştı, eski akademi giriş beklentisi güncel değildir.

### 1 Kasım — Sezonun son üç maçı
Sıradaki karşılaşma kartının mevcut üst satırında, kalan kendi maç sayısı3/2/1 olduğunda sırasıyla Son 3 maç / Son 2 maç / Sezonun son maçı etiketi vardır. Aynı satırdaki üç kısa işaret, son üçlüde tamamlanan0/1/2 maç için soldan dolar. Dördüncü maç ve öncesinde ya da sezon bitince gösterge gizlenir. Son maçta birleşik lig/karşılaşma yüzeyinin mevcut kenarı hafif altın vurgulanır; kartın boyutu, yüksekliği, hedef bilgisi ve tıklama davranışı değişmez. Hedef/sıralama mesajı eklenmez. Hesap LeagueSeason gerçek oynanan/kalan maçlarına dayanır; sonuç/aşama değişiminde önbellek yenilenir, her talimat karesinde sıralama tekrar hesaplanmaz. Kontrol: tests/test-season-final-matches.cjs, dört aşamada gerçek sonuçlarla4/3/2/1/0 kalan maç, yeni aşamada sıfırlama,320/390/1440 açık/koyu temada satır taşmaması.

Son üç maç göstergesi Maç saati geldi penceresinde de aynı kalan-maç hesabını kullanır: normal MAÇ GÜNÜ üst etiketi yerine küçük sıcak altın etiket + aynı üç işaret gelir. Son maçta modalın kenarı da hafif altındır. Dördüncü maç/öncesinde normal üst etiket geri gelir; boş işaret bırakılmaz. Yeni açıklama/hedef metni yoktur. Mevcut maç başına bir kez gösterim, Önce kulübe bak ve Maça hazırlan akışları korunur. Kontrol: tests/test-arrival-final-matches.cjs (3/2/1/4, kartla eşleşme,320/390/yatay açık-koyu tema, tekrarlamama ve kadroya hazırlık), tests/test-season-final-matches.cjs.

Son maç göstergesi eklenirken lig üst başlığı, sıra/puan özeti ve oynanan/toplam maç bilgisi korunur. Sıra metni aynı satırda biraz daha kalındır; yeni satır/rozet eklenmez. Önceki örnekte sıra satırı geçici başarım bildirimi altında kalmıştı; temiz örnek için test ekran görüntüsünde yalnız o bildirim gizlendi, üretimde başarımlar değiştirilmedi. tests/test-season-final-matches.cjs dört aşamada sıra/puan/lig adının korunmasını da doğrular.

### 1 Kasım — Takımın Kalbi takım beklemesi ve Eksi Tempo eşliği
Takımın Kalbi maç başında hazırdır. Kullanımdan sonraki üst üste iki kayıp sayıda yeniden hazır olur; araya giren kazanılan sayı kayıp sayacını sıfırlar, skillin kendisini açmaz. Yeterli kayıp serisiyle açılan hazırlık sonraki kazanılan sayılarda kaybolmaz; tekrar kullanılıncaya kadar korunur. Takımdaki bütün sahipler aynı beklemeyi paylaşır, rakip ayrı takip edilir. Reset yeni maçta temizler. Genel Legendary kazanılan sayıda sıfırlama/başarısızlıkta3 sayı ve Pancake12s kuralları değişmez; önceki Takımın Kalbi aynı defterde ifadesinin bekleme anlamını bu kural değiştirir. Sayı arası mevcut huddle koşulu, %12 destek gücü ve ilk temaslara kadar sarı/beyaz ışıklar korunur.

Eksi Tempo pasörün Legendary havuzuna da eklenmiştir; mevcut kayıtlı yetenek seçimleri yeniden çekilmez. Pasör veya hücumcudan birinde hazır yetenek bulunması hareketi başlatabilir; görsel hücum aktörü her zaman vuran oyuncudur, cooldown ise gerçek yetenek sahibine yazılır. İkisinde de açık ve hazır olduğunda tek ortak hareket, hücum hesabında geçici %12 smaç gücü kazanır; bu sabit12 yüzde puanlık sayı alma olasılığı değildir. Her iki katılımcının da beklemesi kullanılır, iki ayrı efekt/atlayış üretilmez. Bonus yalnız o Eksi Tempo topunun çözümüne uygulanır; kalıcı stats/diğer saldırılar değişmez. Sahiplikte yeteneğin açık olması esas alınır: sahibi Legendary sarı, diğer katılımcı beyaz; ikisinde de açıksa ikisi sarı. İki ışık hazırlığın başlangıcından gelir.

Kontrol: tests/test-team-heart-cooldown.cjs (iki takım, ortak sahiplik,256 galibiyet/kayıp dizisi), tests/test-team-heart-cooldown-native.cjs (gerçek awardPoint/huddle ve değişen pasör), tests/test-tempo-duo.cjs (üç sahiplik rengi gerçek çizimden, yalnız pasör/yalnız hücumcu tetikleme, kilitli yetenek, kayıtlı setter Legendaryleri,4000 eşleştirilmiş RNG tohumu, kalıcı stats değişmemesi, iki CD kaydı), tests/test-legendary-point-cooldown.cjs, tests/test-team-heart-persistent-glows.cjs, tests/test-legendary-cooldown-matches.cjs ve37 yeteneğin native lab görselleri.

### Top dönüş akıcılığı — 1 Kasım 2026

Topun uçuşuyla birlikte dönüşünde kullanılan native elapsed saati de yalnız çizim sırasında önceki ve mevcut fizik adımı arasında yumuşatılır. Çizimden sonra saat geri yüklenir; pas/smaç süreleri, yavaş çekim, temaslar, RNG ve maç sonuçları değişmez. Önceki sabit-adımlı dönüş özellikle yavaş çekimde kesik görünüyordu. Kontrol: tests/test-match-motion.cjs (60/120 Hz, aynı simülasyon, ara kare dönüşleri, çizim hatasında saatin geri yüklenmesi), tests/test-legendary-cooldown-matches.cjs (dört tam maç). Görsel: audits/ball-motion-smooth.png.

### Kamp gönderiminden sonra boş yuvalar — 1 Kasım 2026

Kamptaki oyuncunun kalan gününü oluşturan hatalı campDayscampDays çağrısı renderı yarıda kesiyordu; campDays olarak düzeltildi. Gönderilen oyuncular dolu yuvalarda görünür, yalnız kendi yuvaları kilitlidir; boş yuvalara yeni oyuncular seçilip ayrı gruplar halinde gönderilebilir. Kayıt/ücret/kamp süresi kuralları değişmedi. Kalan günler yuvalarda da aynı yuvarlama ile yazılır. Kontrol: tests/test-camp-draft-preview.cjs; iki oyuncu gönderme, ardından üçüncü gönderim, yeniden yükleme ve dördüncü oyuncuyu seçme; 320/390 genişlik ve kaynak yetersizliği. Görsel: audits/camp-running-add-more.png. Eski tests/test-camps.cjs eski duyuru gününü (17) bekliyor; tests/test-camp-runtime.cjs tarayıcı IntersectionObserver taklidi eksik olduğu için bağımsız olarak çalışmıyor. Bu iki eski test kamp gönderimini doğrulamak için kullanılmadı.


1 Kasım talimat düğmesi onayı: Talimat ver A · Derin kenar, Maça geç F · Çerçeveli yüzeyi kullanır (talimat-button-lab.html). Aynı onaylı SVGler dokuz parçalı border-image olarak köşeleri bozulmadan ölçeklenir; açık/koyu palet korunur. Basış 4px aşağı oturur, alt derinlik 14pxden 10pxe daralır; 110ms geri bildirim ve basılı tutma vardır. Eski ölçek animasyonu yoktur; ses scripts/game/instruction-sound.js üzerinden aynıdır. Reduced-motion hareketi kapatır. Yatay ekranda oyun döndürülmez: ortalanmış dikey kolon en çok480px ve ekran yüksekliğinin yaklaşık%72si; minimum280px, alt menü/eylem/maç aynı kolona uyar. Üretim tasarımı ayrı enerji-button.css içinde. 56 boyut/tema/durum, metin sınırları, asimetrik güvenli alanlar ve orijinal ses eşdeğerliği test edildi; gerçek320px ekranlar incelendi. Push yapılmadı.

1 Kasım kullanıcı geri alımı: Talimat ver için A yüzeyi kaldırıldı; eski yuvarlak sarı düğme, koyu tema karşılığı ve responsive yerleşim geri geldi. Maça geç F · Çerçeveli ve yatay ekranda dikey kolon kararı korunur.

1 Kasım paylaşım denemesi: sosyalPublish B · İnce çizgi SVG yüzeyine geçti; aynı hazırlık/dolum/sıra davranışı ve ses korunur. Pasif durum soluktur, aktif basış kenarı kısalır. Talimat ver eski yuvarlak görünümünde, 7px taban gölgesi basışta 3pxe iner ve yüzey4px aşağı oturur; ölçek büyütme yoktur.

1 Kasım paylaşım dolumu: B yüzeyinin ilerleme dolgusu büyütüldü; içerik kutusundan her yönde3px genişleyerek iç çerçeveye yaklaşır. Dış kenar ve derinlik korunur; ilerleme hesabı değişmez.

1 Kasım geri alımı: Maça geç için F yüzeyi de kaldırıldı. Talimat ver ve Maça geç eski yuvarlak eylem ailesini kullanır. Sosyal paylaşımın B yüzeyi ve dikey kolon korunur.

1 Kasım paylaşım hazırlanıyor durumu: data-state=working boyunca yüzey basılı görünür (3px aşağı, alt kenar11px); hazır olunca normal yüzeye döner. Sıra ekleme yetkisi/disabled ve hazırlık süresi değişmez.

1 Kasım seri talimat basışı: 110ms sınıf zamanlayıcısı kaldırıldı; seri tıklamada sürekli basılı kalıyordu. Her manuel talimat mevcut yüzey konumundan145mslik kısa basış/geri dönüş başlatır, önceki animasyonu iptal eder. 3px derinlik ve çok küçük0,4px geri yaylanma; ok yuvası135mslik hafif sıkışır, tüm düğme ölçeklenmez. Animasyonlar birikmez, otomatik talimat bunu oynatmaz, reduced-motion hareket etmez. Ses/üretim değişmez.

1 Kasım derin paylaşım basışı: hazırlanırken B SVGsinin alttaki çıkıntılı derinlik yolu çıkarılmış60px yüksek varyantı kullanılır; yalnız ince dış çerçeve kalır. Yüzey4px aşağı oturur, hazır olduğunda orijinal64px yüzeye döner; dolum/kutu ölçüsü ve işleyiş korunur.

1 Kasım vektör emote geçişi: yeni assets/sources/artwork/emotes_vector.svg atlasının yalnız üst üç vektör satırı kullanılır, alttaki piksel varyantlar kullanılmaz. assets/emotes altına kırpılmış SVGler çıkarıldı; PNG strip rendererı MatchReactionArt içinde kaldırıldı. Mevcut sinir/şaşırma/damla/düşünme/ampul olayları korunur. Noktalar1→2→3, damla tek→çift, ünlem tek→çift fazları vardır; tek görsellerde yalnız kısa giriş/çıkış ve hafif salınım. Aynı1,5s süre, canvas dönüş/alpha izolasyonu ve reduced-motion sabit görsel desteği vardır. Üç sayıda bir kazanan takımın yalnız bir uygun oyuncusunda gülümseme (Legendary sayıda yıldız) gösterilir; maç RNGsi değiştirilmez. Baykuş nota stripi vektör notaya geçti;3s aralık korunur. Mevcut PNG strip dosyaları silinmedi. test-vector-emotes ve dört seedli test-legendary-cooldown-matches geçti; vektör örnekleri audits/vector-emotes-preview.png incelendi.

1 Kasım baloncuk düzeltmesi: Kullanıcının atlasındaki gerçek vektör konuşma ve düşünce baloncukları da MatchReactionArt çizimine eklendi; yeniden çizilmiş/geçici şekil kullanılmaz. Düşünme/ampul/soru düşünce balonunda, diğer tepkiler konuşma balonunda. Aynı merkez/rotasyon/giriş-çıkışla birlikte çizilir; görünüm sınırı40/32 oranında baş üstüne uzar. Piksel baloncuklar kullanılmaz.

1 Kasım emote katmanı: maç baloncukları oyuncu çiziminden çıkarılıp tüm oyuncular/kulübe/hakem, Legendary fokus ve top efektlerinden sonra tek son geçişte çizilir. Böylece sonraki oyuncu balonu kapatmaz; aynı icon iki kez çizilmez. Giriş0,30s içinde .55→1.14→.96→1 kısa bubbly ölçek kullanır, reduced-motion sabittir. Baykuşun notası da aynı gerçek konuşma balonunda32×40 SVGdir;3s aralık korunur.

1 Kasım baykuş geri alımı: yalnız sosyal baykuşun konuşma balonu kaldırıldı; önceki32×32 baloncuksuz vektör nota ve3s hareketi geri geldi. Maç/akademi baloncukları, üst katman ve bubbly giriş korunur.


### 2 Kasım 2026 — Comfortaa, PNG logo ve yeni tasarım atölyeleri
- Ana arayüz varsayılanı Trebuchet MS / Segoe UI olarak korunur. Yerel Comfortaa300–700 yalnız Ayarlar > Hileler > Comfortaa fontu anahtarıyla denenir; yeni ana oyun açılışında kapalıdır. Font assets/fonts/Comfortaa-Variable.ttf, OFL lisansı yanındadır. styles/game/brand-typography.css ve scripts/game/font-preview-settings.js ortak yüklenir; aynı oturumdaki iframe görünümleri canlı güncellenir.
- Sol üstteki wordmark, orijinal assets/brand/new_logo.png piksellerinden yalnız dış zemini temizlenen assets/brand/idlespiker-cutout.png görselini kullanır. Harflerin iç rengi ve orijinal1038×266boyut korunur. Yeniden üretilmiş PNG denemeleri kullanılmaz. Bağlantı/erişilebilir ad ve başlık aksiyonlarına boşluk korunur.
- calendar-design-lab.html bağımsız24alternatif: yeni Vector paketinin orijinal dikdörtgen/kare derinlik/çizgi/çerçeve yüzeyleri, slider rayları ve simgeleri gömülüSVG olarak kullanır. Sıcak krem/adaçayı/altın paletine renk uyarlaması vardır; çizim geometrisi korunur. Alttan/yatay/merkez/köşe/dalga/şerit/kademe/kenar/mühür gibi24dolum yorumu, tekrar oynat/duraklat/sürükle,280–480px genişlik ve1–9999gün kontrolü vardır. Ekran dışı alternatifler animasyon için güncellenmez. Reduced-motion otomatik oynatmayı kapatır. Yeni takvimler henüz üretime uygulanmadı.
- forma-design-lab.html bağımsız10forma: gerçek TeamAppearance portresinin gövde maskesine desenler yerleştirilir; ten/kollar/saç, mevcut yaka/arma/bayrak/forma numarası anatomisi korunur. Üç oyuncu, referans/kulüp renkleri, as/libero ters renk ve tek tasarım işaretleme bulunur; oyun kaydını değiştirmez. Fenerium, VakıfBank/Eczacıbaşı kulüp kaynakları, Erreà/FIPAV ve Volleyball World referansları her kartın altında bağlantılıdır. Gerçek sponsor/arma kopyalanmadı. Oyundaki formalar değiştirilmedi.
- Doğrulama: test-brand-calendar-kits;24takvim ×5genişlik ×3gün aralığında metin sınırları;10forma ×3oyuncu ×2görünüm; Türkçe Comfortaa/font yüklemesi, PNGlogo/aksiyon ayrımı, seçim ve reduced-motion. test-energy-button-responsive56durum geçti. Desktop/mobil ekran görüntüleri audits/calendar-design-lab-*, forma-design-lab-* ve comfortaa-logo-mobile.png içinde görsel olarak incelendi.

2 Kasım kullanıcı font geri alımı: Eski Trebuchet MS / Segoe UI ana fontu geri geldi. Comfortaa yalnız Ayarlar > Hileler > Comfortaa fontu anahtarıyla açılır; varsayılan ve yeni ana oyun açılışı kapalıdır. Aynı oturumdaki maç iframeine canlı aktarılır. Yeni font üretim varsayılanı değildir.
2 Kasım logo: kullanıcının assets/brand/new_logo.png dosyası yerinde korundu; beyaz/gri arka planı temizlenen saydam PNG assets/brand/idlespiker-transparent.png olarak headerda kullanılır. Built-in image_gen arka plan çıkarma düzenlemesi; not/prompt audits/logo-background-extraction.txt.

2 Kasım takvim dolumu geri bildirimi: yandan, üstten, merkezden ve köşeden yayılan dolumlar kaldırıldı.24alternatifin hepsi alttan yükselir. Aktif günün boş zemini krem, dolumu daha koyu ve opak altın; üst seviye sınırı ayrıca görünür.21 artık Belirgin yükseliş; eski neredeyse aynı tonlu yüzey yok. Yatay alt dolum rayı gizlendi; sayaçlar kaldı. Logo ikinci saydam düzenlemede iç krem boşlukları korur; yalnız dış kahverengi siluetin dışı saydamdır: assets/brand/idlespiker-transparent-v2.png.

2 Kasım kesin logo düzeltmesi: üretilmiş PNGler üretimde kullanılmaz. Kullanıcının yalnız kahverengi dış çizginin dışını temizleme talimatıyla assets/brand/new_logo.png orijinal1038×266piksellerinden kenara bağlı dış zemin ayrıldı. İç renkler/harfler korunur, yalnız dış AA sınırı alfası zeminden arındırılır. Güncel dosya assets/brand/idlespiker-cutout.png; audits/logo-exact-cutout.json içinde interiorChanged=0 kontrolü vardır.

2 Kasım takvim maç eşiği ve kenarlar:24alternatifin pazar gününe %75 (1875/2500) konumunda mercan kesikli Maç zamanı belirteci eklendi. Üretim takviminin aynı eşik çizgisi dili kullanılır. Aktif günün beyaz iç kenarları altına göre altına çevrildi; vektör çerçevenin dolu sürümü de seviye boyunca alttan yükselir, dolumda açık yan şerit bırakmaz.

2 Kasım yükleme ekranı: yeni saydam logo ve oyunun assets/mascot/round_owl_no_outline.png baykuşu kullanılır. Gövdeye uyumlu iki SVG kanat arkada menteşeden hareket eder; baykuş hafif süzülür ve alttaki gölge ona eşlik eder. Yeni bitmap/video/GIF üretilmedi. Eski seken top bu kullanıcı kararıyla kaldırıldı. CSS transform/opacity dışında kare başına JS yoktur; reduced-motion sabittir. Var olan1,5s minimum ve10s emniyet süresi korunur; hazır olunca160ms sönerek kalkar. loading-screen-preview.html aynı gerçek bileşenin bağımsız önizlemesidir.

2 Kasım takvim atölyesi alt ray karşılaştırması: araçlara Alt çubuğu ekle / Alt çubuğu kaldır tuşu eklendi. Varsayılan kapalı; açılınca24kartın mevcut vektör alt rayı gün dolumuyla eşzamanlı görünür. Tercih yalnız tasarım sayfasındadır, oyun kaydına yazılmaz.

2 Kasım baykuş kanat geri alımı: yükleme ekranındaki ek SVG kanatlar ve kanat animasyonları kaldırıldı. Orijinal assets/mascot/round_owl_no_outline.png görünümü, hafif süzülme/gölge ve yeni saydam logo korunur.

2 Kasım üretim takvimi seçimi: kullanıcı01 Net seviye varyantını onayladı. styles/game/calendar-net-level.css gerçek takvimde aynı orijinal vektör panel/gün/hafta yüzeylerini uygular. Üretim gün ve maç eşiği değerleri aynen kalır; dolum --day-fill üzerinden mevcut talimat sayısıyla doğrudan güncellenir. Dolan gün çerçevesi de altınlaşır; dört basamaklı günler ve koyu tema desteklenir. Alt ayrı ray varsayılan kapalı olduğu için üretime eklenmedi.

2 Kasım takvim çerçevesi seçimi: üretim takviminde dolum01 Net seviye, yalnız dış panel çerçevesi06 Parlak sınır ailesindeki Grey/button_rectangle_flat.svg olarak birleşir. Gün/hafta hücreleri ve gerçek maç eşiği korunur.

2 Kasım son yükleme ekranı seçimi: baykuş tamamen kaldırıldı. Ekranda yalnız saydam IdleSpiker logosu ve altında dairesel dönen8küçük boncuk var; ek açıklama yazısı yok. CSS transform ile1,15s döngü, reduced-motion sabit. Önceki baykuş/süzülme notları bu kararla geçersizdir.

2 Kasım sosyal nota geri alımı: yalnız sosyal navigasyon baykuşunun notası eski assets/effects/Double Note Strip.png sprite animasyonuna döndü (32px kare,128×256atlas,3s döngü). Vektör nota/baloncuk overrideı kaldırıldı; maç/akademi vektör emote sistemi korunur.

2 Kasım paylaşım doğal basışı: gerçek düğmenin tıklama alanı/alt sınırı sabit; orijinal vektör alt taban ::before, düz üst yüzey ::after olarak ayrıldı. Hazırlıkta üst yüzey4px içeri oturur, alt derinlik kapanır; yazı/ikon/dolum yüzeyle birlikte150ms yumuşak hareket eder. Düğme tümüyle aşağı taşınmaz; sıra/işleyiş/ses değişmez. Reduced-motion geçişsiz aynı basılı durumu gösterir.

2 Kasım son paket doğrulaması: test-calendar-net-level gerçek talimat tıklaması/sayaç/maç eşiği ile01+06üretim birleşimini; test-club-responsive-dock6boyut ve gerçek tam ekranı; test-share-button-depth3genişlik/2tema sabit taban/doğal yüzey ve eski nota stripini; test-social-video-queue sıralı otomatik paylaşımı; test-loading-flight-calendar-markers yalnız logo/8boncuk, reduced-motion ve gerçek açılışı doğruladı. Görseller audits/calendar-net-level-card.png, share-natural-*.png ve loading-flying-owl.png içinde güncel hâliyle incelendi.

2 Kasım takvim/klüp tabanı uyumu: kulüp bölümünün yeşil zemini takvimin açık taş-krem (#eae7cf) tabanına eşlendi; koyu temada #344e43. Kulüp üst köşeleri ve lig önizleme kartı4px hafif köşe kullanır. Liglere özel renk/desenler ve son maç altın vurgusu korunur; bölüm ölçüleri ve akış mantığı değişmez.

2 Kasım basış/dokunma son düzeltmeleri: paylaşım yüzeyinin arkasındaki taban yalnız alt7pxde görünür; üstte ikinci çerçeve oluşmaz. Paylaşımın tüm düğmeyi ölçekleyen JS animasyonu kaldırıldı; yalnız ikon kısa opacity geri bildirimi verir. Talimat basışı6px/1px taban derinliğiyle belirginleşti; animasyon her manuel tıkta yenilenir, kuyruk oluşturmaz. Elle talimat verildiğinde gerçek takvim dolum ucunda250ms ince ışık ve iki küçük nokta görünür; otomatik üretim bu efekti çıkarmaz. Hücrenin tamamı ölçeklenmez. Alt menü4px üst köşe/krem tabanla takvime uyar, sosyal nota taşması için kırpılmaz. Reduced-motion hareketleri kapatır.


2 Kasım yerel üst menü denemesi (henüz pushlanmadı): logo ve araçlar tek krem kulüp tabelası yüzeyinde, 18px köşe ve 3px alt gölgeyle birleştirildi. Logo dosyası ve kontrol boyutları korunur; pseudo yüzey sadece relative üst bar içinde kalır. Yeni yuvarlak takvim fontu geri alındı. Eski takvim varsayılandır; 01 dolum/06 çerçeve sürümü Hileler → Çerçeveli takvim anahtarından açılır ve her yeni açılışta kapalıdır. Opsiyon yalnız görünümü değiştirir; sayacı, maç eşiğini ve kaydı değiştirmez. Alt menü/kulüp tabanı önceki onaylı tasarımda kalır.

2 Kasım paylaşım sesi: yalnız başarılı kayıt sonrası spiker-social-published olayında kısa iki katmanlı pop/çınlama çalar. Sıra doldurma/plus tıklaması ayrı klavye sesidir. Ses kapalıysa, efekt seviyesi sıfırsa, sekme gizliyse veya maç içindeyse paylaşım çınlamaz; çevrimdışı toplu tamamlanmalarda 350ms aralığı ses yığılmasını engeller. Dinamik kullanılan VFX/click 2–5.mp3 dosyaları asıl yollarına geri kondu. Testler: test-header-calendar-publish, opsiyon açık test-calendar-net-level, test-club-responsive-dock ve test-social-video-queue.


2 Kasım son kullanıcı düzeltmesi: takvim için yapılmış kulüp taş/krem zemini, 4px kulüp/lig köşeleri ve alt navigasyon köşesi/tabanı varsayılan görünümden kaldırıldı. Eski takvimle özgün yeşil kulüp zemini ve yuvarlak kulüp/lig kartları geri döndü. Butonların son basış tasarımları korunur. Önceki dok/takvim uyumu notu artık yalnız isteğe bağlı çerçeveli takvim denemesini tarif eder. Üstteki ortak logo tabelası ayrı yeni denemedir. Eski takvimde uzun gün rakamları hücre içinde boyutlanır; normal font korunur.


2 Kasım üst menü geri alımı: kullanıcı ortak krem tabela denemesini reddetti. Üst menü özgün mavi zemin, serbest logo ve sağdaki krem kontrol kapsülüne döndü; tabela pseudo yüzeyi, logo iç boşluğu ve yeni logo filtresi kaldırıldı. Eski takvim varsayılanı, isteğe bağlı çerçeveli takvim ve paylaşım sesi korunur.


2 Kasım PC alt navigasyon hizası: klasik kaydırma çubuğu alanı visualViewport ölçüsünde çıkarılmışken sabit navigasyonun merkez hesabında tekrar çıkarılabiliyordu; 15px çubukta 7,5px sola kayma yeniden üretildi. PC genişliğinde alt navigasyon .shell gerçek sol/sağ sınırlarını ölçerek izler. Tasarım, renk, köşe, düğme ve mobil güvenli alan sistemi değişmez; masaüstü beta kendi yerleşimini korur. Ölçüm mevcut tek requestAnimationFrame döngüsüne eklenir, sürekli yeni döngü yoktur. test-desktop-nav-alignment klasik/overlay kaydırma çubuğu, 3/4 sekme, pencere boyutu, sayfa başı/sonu ve gerçek tam ekranı kapsar.


2 Kasım blok katı geri alımı: kullanıcı kart stack denemesini reddetti. Kalıcı üst katlar, kat geliş animasyonu ve ek şerit boşluğu kaldırıldı. Blokların önceki tek kart görünümü, kırpma düzeni ve eski yükseltme geri bildirimi geri getirildi.


2 Kasım eski takvim renk/manuel geri bildirim düzeltmesi: gelecekteki maç gününe yanlış atanmış nötr yeşil kaldırıldı; açık temada maç hücresi #f5b39c, bugünün maç hücresi #f7cfaf ve mevcut sıcak altın dolum. Koyu temanın maç ayrımı korunur. Eski takvim manuel talimatı artık dolum dışında yükselen çizgi/nokta üretmez; sadece mevcut dolum 180ms kısa parlaklık tepkisi verir. Hücre/sayı konumu değişmez, otomatik talimat ve reduced-motion hareket üretmez. Hilelerden açılan vektör takvim kendi eski uç efektini korur. Test: test-legacy-calendar-feedback (2 tema/2 genişlik), test-manual-calendar-feedback (opsiyon açık), test-club-responsive-dock.

### 11 Kasım 2026 — Blok açıklamalarının okuma sırası

Blok kartında önce kısa ve basit işlev açıklaması, hemen altında küçük boyutta güncel sayısal etki gösterilir. Açıklama kartın eski metin ölçüsünde 9px, normal kalınlık ve 13px satır aralığı kullanır. Sayısal etki 9px olur. Ana ve ek özellik aynı anatomiyi paylaşır. Ek özellik kilitliyken açılma seviyesi görünür. Medya kartları da aynı düzeni kullanır. Değerler mevcut açıklama hesaplarından alınır. Mobil kartlar metni kesmeden içerik kadar uzar. Onaylanan deneme block-description-lab.html içindeki son yazı düzenidir.

### 11 Kasım 2026 — Lig başlığı ve blok katları

Lig Merkezi başlığı ve üzerindeki küçük aşama yazısı gizlenir. İstatistik düğmesi sezon kartının alt satırında, sıradaki maç bilgisinin yanında bulunur. İstatistik diyaloğu aynı düğmeyle açılır ve kapanınca odak düğmeye döner. Önceki döndürülmüş kart katları kullanıcı tarafından reddedildi. Yeni görünümde 3. ve 6. seviyede en fazla iki ince sabit kenar belirir. Seviye katları için ek DOM elemanı, dönüş veya animasyon oluşturulmaz. Medya kartları da bu sade görünümü kullanır.

### 11 Kasım 2026 — Takvimden reklamla maça geçiş

Takvim açıklama satırının altında Sıradaki maça geç düğmesi ve küçük Reklam işareti görünür. Şimdilik 5 saniyelik, açıkça Deneme Reklamı yazan yerel pencere açılır. Süre tamamlanınca Ödülü al etkinleşir ve maç hazırlığına geçer. Erken kapatma geçiş sağlamaz. Sekme gizliyken geri sayım ilerlemez. Takvim düğmesi sağ altta küçük ikincil eylemdir. Atlanan talimatlar normal otomatik üretim hesabıyla hesaplanır. Günlük bütçe, talimat sayaçları ve takvim birlikte ilerler. Mevcut geçiş günlüğü iki kaydı birlikte korur. Bekleyen maç varsa gün atlanmaz, o maçın hazırlığı açılır. Sezon bitince düğme gizlenir.

### 11 Kasım 2026 — Blok anlatımı ve İngilizce kapsamı

Bloklarda onaylanan 9px normal yazı korunur: önce kısa ve somut oyuncu kazanımı, altında gerçek kurallardan üretilen sayısal etki. Hızlı İnternet ikinci hattı açıp hızlandırdığını; Çalışma Planı her on otomatik talimatı; Altyapı Antrenörü mezuniyette seçilen özelliği; otomatik AP katkısı yalnız otomatik talimatları etkilediğini söyler. Elit keşfinin Milletler Kupası koşulu açıklamada görünür. Fiyatlar, üretim, AP, şanslar ve gelişim sınırları değiştirilmez.

İngilizcede uzun cümle şablonu önce tam metin olarak eşleşir; kısa bir parça uzun açıklamanın başını tüketemez. Sayısal parametrelerin kaynak sırası korunur. Blokların ondalık ve binlik gösterimi NumberUI üzerinden dile uyar. Ek özellik paneli uzun İngilizce metni sıkıştırmaz; font veya kart ailesi değiştirilmez.

İpucu cümlesi düğme adları kalınlaştırılmadan önce çevrilir. Dil değişince aynı ipucu Türkçeye de dönebilir. Oyuncu/takım isimleri cümle içinde korunur. Yeni eklenen input ve textarea öğelerinin placeholder, title, aria-label, aria-valuetext ve alt metinleri çevrilir; yazılmış kullanıcı değerleri değişmez. Lig değişiminde çeviri önbelleği yenilenir. Başlangıç konuşması, normal/Legendary yetenek açıklamaları, transfer, kamp, sosyal medya ödülleri, profil, ayarlar ve test raporu metinleri aynı sözlüğü kullanır.

Doğrulama: tests/test-language.cjs ilk dil seçimi, kaydedilen tercih, ayarlardan üç kez TR/EN değişimi, yeni inputların çevirisi, isim ve sayı bütünlüğü, 556 farklı katalog/yetenek metni, dört aşamada toplam 22 canlı ekran taraması, gerçek kamp/transfer/karşılaştırma pencereleri, işaretli tutorial cümlesi ve maç belgesinin dili için kontrol içerir. İngilizce bloklar 320/390/480/1280px genişliklerde taşma kontrolünden geçer. tests/test-block-description-browser.cjs Türkçe seçici/ikon/fiyat kapısı ve ana/ek özellik sığmasını doğrular. audits/english-screen-coverage.json canlı ekran sonuçlarını, tools/audits/audit-english-coverage.cjs ham kaynak adaylarını verir; kaynak adayları oyuncu isimlerini ve tek başına gösterilmeyen cümle parçalarını da içerir, görünür hata sayısı olarak kullanılmaz. Gerçek telefon donanımı bu çalışmada test edilmedi.

### 12 Kasım 2026 — Tanıtım yerleşimi ve kulüp kimliği

Takım tanıtımı kaydırmasızdır ve eski üç sütun / iki sıra altılı düzenini bütün ekranlarda korur. Uzun telefonlarda iki sütuna geçme denemesi kullanıcı tarafından reddedildi ve kaldırıldı. Kartın tier çerçevesi, portreleri, rol/OVR/numara yerleri korunur. Başlık ile kartlar arasında gereksiz boşluk bırakılmaz. Bizim takımda tanıtımı geç ana eylemin altında tam genişlikte ikincil düğmedir; rakipte aynı işi yapan geç düğmesi tekrarlanmaz. Libero ve alt eylemler görünen alana sığar.

Kulüp oluşturmadaki ad ve kısaltma çeviri dışı kullanıcı içeriğidir. Spor/Akademi/Birlik kelimeleri cümle içinde otomatik çevrilmez. Oyun tarafından konan Bizim Kulüp yer tutucusu, özel bir kulüp kaydı yokken Our Club olur; oyuncunun koyduğu ad korunur. Profil, tanıtım, transfer karşılaştırması ve yetenek sahibinin adı gibi diğer isim alanları da korunur. Kulüp kurma ekranındaki eksik başlık/eylem çevirileri eklenmiştir.

Armada kısa adı göster varsayılan olarak açıktır. Kapatıldığında sembol ortalanır, SVGden yazı çıkarılır ve seçim kulüp kaydında showShort:false ile korunur. Eski kayıtta alan yoksa mevcut yazı gösterilir. Ad/kısaltma silinmez ve takım renkleri değiştirilmez. Güçlü desen, sembolle aynı opak rengi üst üste bindirmez. Sembol ve kısa yazı, zemin/desen üzerinde en az 2.5:1 ayrımı sağlayan vurgu/koyu/krem rengini kullanır; birbirine çok yakın iki renkte dış kenar da görünür kalır. Rastgele ilhamda birbirinden ayrılan ana/vurgu renkleri seçilir. Önizlemedeki kulüp adı her renkte ortak koyu tema yazısını kullanır.

Kontrol: tests/test-club-intro-polish.cjs altı ekran ölçüsünde kaydırmasız altılı, kısa/uzun ekranda libero, tekrar etmeyen geç eylemleri, Mavi Spor adının TR/ENde aynen korunması, kulüp kurma metinleri, on renk/desen çifti, yazısız arma kaydı/yenilemesi ve eski kayıt uyumluluğunu doğrular. İngilizce genel testi ve önceki aşama ekonomi/rakip kontrolleri ayrıca çalıştırılır. Fiziksel telefon testi yapılmadı.

### 12 Kasım 2026 — Canlı maç dil kontrolü

Kısa geri bildirimler de tam mesaj olarak çevrilir: GÜZEL TEMPO! ve talimat sayısı, gün tamamlama, düzenli/tekrar antrenmanı. Maçın servis, blok, smaç, karşılama, pas ve destek etiketleri tam karşılık kullanır; Serve atıyor gibi kelime bazında karışık dil oluşmaz. 38 oyuncu yeteneğinin tamamına tutarlı tam İngilizce ad verilmiştir. Sayı nedeni, hata, servis sırası ve sonuç cümleleri birleşik şablonlarla çevrilir; oyuncu/takım adları yerlerinde kalır. Sunucu portresi yanındaki ad, yetenek aktörü ve sonuçta sayı alan oyuncuların adları çeviri dışı içeriktir. MatchInfo takım isimleri de dil sisteminin isim korumasına dahildir.

Önceki tests/test-language.cjs yalnız maç belgesinin dil tercihini kontrol ediyordu; bu, canlı anons kapsamı sayılmaz. Yeni tests/test-live-match-language.cjs gerçek talimat tıklamalarıyla ritim yazısını, gerçek kadro/vektör portreleriyle yedi maç hareketini, yedi yetenek hareketini, 38 tam yetenek adını ve bütün aktif yetenek anonslarını, beş sayı nedenini, TR/EN geri dönüşünü ve isimli yorum cümlelerini doğrular. Ayrı temiz maç simülasyonu doğal olarak sonuca kadar ilerler; sonuç penceresi de İngilizce görüntülenir. Deneme verileri kullanıcı kaydını kullanmayan ayrı tarayıcı bağlamındadır. Oyun fiziği, zamanlama, CD ve ekonomi değiştirilmez. Görseller audits/live-match-english.png ve audits/live-match-english-result.png; metin örnekleri audits/live-match-language.json içindedir. Fiziksel telefon testi yapılmadı.

### 12 Kasım 2026 — Seviyeyle değişen otomatik talimat açıklaması

Otomatik Asistan, Yardımcı Antrenör ve Antrenman Koordinatörü kartlarının ana açıklaması ilk beş seviyede değişir: Sen tıklamadan da talimat üretir → hızlı → çok hızlı → bayağı hızlı → fena hızlı. Değişen ifade kalındır; mevcut 9px yazı, renk, kart yapısı ve altındaki gerçek sayısal üretim değeri korunur. İlk seviyede tıklamadan sözcüğü vurgulanır. 6–10. seviyeler ek özelliğe aittir; ana üretim değişmediği için ana açıklama beşinci seviyede kalır. Tam cümleler İngilizceye çevrilir; kalın vurgu dil değişiminde aynı anlamı izler. Oyun dengesi ve kayıt biçimi değişmez. tests/test-block-level-wording.cjs üç kartın 15 gerçek seviyesini, yükseltme tıklamalarını, TR/EN dönüşünü, 320/390px sığmasını ve ek özellik seviyesini doğrular. Görsel: audits/block-level-wording.png.

### 12 Kasım 2026 — Reklam ödülüyle görünen hızlandırılmış talimat akışı

Takvimdeki küçük reklam düğmesi artık Sıradaki maça hızlan yazar. Beş saniyelik deneme reklamını tamamlayıp ödülü alınca beş dakika bekleme süresi başlar; erken kapatma süre başlatmaz. Ödül anlık gün/sayı atlamaz: 100× testindeki gibi her 50ms beş normal otomatik talimat gönderimi yapar. Açık hatların gerçek kapasitesi, AP/bütçe, günlük ilerleme ve mevcut boncuklar aynı normal yoldan çalışır. İlk bekleyen maç eşiğinde bütün hatlar tam durur; maç hazırlığı zorla açılmaz, normal maç bildirimi kullanılır. Bu özel akışta gün başındaki eski maç bilgi penceresi araya girmez. Sekme gizliyken, tutorial/menü penceresi açıkken, lig geçişinde veya maçta ilerlemez; geri dönünce kaçırılmış süreyi topluca işlemez. Aktif ödül ve bekleme bitişi ayrı idle-spiker-calendar-reward-v1 alanına kaydolur; yenileme sıfırlamaz.

Maç eşiği her aşamada günlük talimat hedefinin tam yarısıdır: Mahalle 50/100, BAL ve eski kısa takvimler 250/500, güncel ulusal ligler 1250/2500. Takvim çizgisi, maç bildirimi, fikstür ve offline kapısı aynı LeagueRules değerini kullanır; fikstür günleri/kimlikleri, sonuçlar, fiyatlar ve üretim oranları değişmez. Önceki aşama referanslarının yalnız maç eşiği alanları bu onaylı değişikliğe göre güncellendi.

Doğrulama: tests/test-reward-instruction-flow.cjs gerçek reklam açma/iptal/ödül, görünür kademeli üretim, pencere ve gizli sekme duruşu, yenilemeden sürme, beş dakikalık kalıcı bekleme/sona erme, 280/320/390px TR/EN görünümü, üç hatla eşikte taşmadan durma ve altı sezon biçimini kontrol eder. check-project --rules kontrolleri geçer. Eski test-weekly-division ve test-division-three-rules dosyaları bu değişiklikten önceki HEAD üzerinde de sırasıyla maksimum otomasyonda 15 dakika ve kart normalizasyonu varsayımlarında başarısızdır; bu görev o ayrı denge/migrasyon koşullarını değiştirmez. Görsel: audits/reward-instruction-flow.png.

### 12 Kasım 2026 — Tüm bloklarda yalnız sıfatla ilerleyen açıklama

Kullanıcı, benzetmelerle cümlelerin değiştiği kepçe/kürek/termos vb. denemeyi reddetti. Kartın işlev cümlesi sabit kalır; yalnız kalın sıfat/yoğunluk ifadesi değişir. Hız için hızlı → daha hızlı → çok hızlı → bayağı hızlı → fena hızlı; kazanç için ek → daha fazla → çok daha fazla → bayağı fazla → fena fazla kullanılır. Otomatik talimat kartları kullanıcının tam örneğini korur: Sen tıklamadan da talimat üretir; ardından hızlı/çok hızlı/bayağı hızlı/fena hızlı eklenir. Süre, indirim, şans ve hat kapasitesinde aynı yöntem anlama uygun sözcüklerle uygulanır. Hatlarda son seviye tam hızda der; fazladan hat sayısı vaat etmez. Şanslar kesin kazanım diye anlatılmaz.

77 ana/ek özellik kimliğinde 390 seviyeli varyant vardır. Beş seviyelik ana katkı 6–10’da değişmez; ek katkı kendi 1–5 ifadesini kullanır. On seviyede de takipçi artıran Medya Editörü on ayrı yoğunluk ifadesi kullanır. Gerçek sayısal etki altta, aynı ölçü ve renkte kalır. Eski vardiyanın 30dk sınırı geçerliyken açıklama da süreyi daha uzun göstermemek için sınırlanır. Eğitim Bursu her beş ücretli yükseltmede bütçe; Günlük Antrenman Desteği gün sonunda AP olarak doğru özetlenir.

Türkçe/İngilizce tam cümle ve vurgu birlikte yenilenir. tests/test-all-block-level-copy.cjs 77 kimlik/390 varyantta sıfat çıkarılınca cümlenin aynı kaldığını, TR/EN değişimini, sayısal değerlerin korunmasını, ek özellik ve medya seviye bağlantısını, 280/320/390px sığmasını kontrol eder. tests/test-block-level-wording.cjs kullanıcının otomatik talimat örneğini gerçek yükseltmelerle doğrular. Görsel: audits/all-block-level-copy.png.

### 12 Kasım 2026 — Eski tanıtım düzeni ve atlanan İngilizce pencereler

Kullanıcı takım tanıtımında eski tasarım üzerinde küçük düzeltme istediğini tekrar belirtti. Telefonda iki sütun/üç sıra yapan son kural kaldırıldı; altılı tüm ölçülerde eski üç sütun/iki sırada kalır. Kartın anatomisi, tier renkleri, portre, forma, numara ve OVR düzeni yeniden tasarlanmaz. Kaydırmasız görünüm, boşluğu azaltan ölçüler ve mevcut küçük geç eylemi korunur. tests/test-club-intro-polish.cjs artık altı ölçünün tamamında özellikle üç sütun arar; libero/eylem sığmasını da doğrular. Görsel: audits/intro-original-grid-english.png.

Yeni gerçek pencere taramasında daha önce açılmamış durumlar bulundu: transferde ÇIKAN OYUNCU etiketi kelime kelime çevrilip ÇIKAN PLAYER oluyordu; vardiyanın ayrı 30 dakika / 1 saat 30 dakika değerleri; İlk kadroya al, İlk adaylar, İlk fark, İlk Legendary ve İlk izimiz başlıkları; top/saha seçicilerinin KULÜBÜNÜN TOPU / SAHASI üst başlıkları. Bunlara tam etiket/cümle ve sayısal süre şablonları eklendi. Sosyal medyaya dön erişilebilir etiketi de tam çevrilir. Ülke seçicisinin 16 ülkesinde İngilizce adlar doğrulanır; Türkiye mevcut resmî İngilizce adıyla Türkiye kalır. Kullanıcının kulüp/kişi adları ve gerçek oyuncu adları korunur.

Doğrulama: tests/test-english-overlays.cjs dört aşamada başarımlar ve tanıtımın iki tarafını; sosyal akış/topluluk yolculuğu; transfer giriş/kart/katalog/kadroya alma; profil, müzik, top, saha ve karakter düzenleme pencerelerini tarar. Yeni profilde ülke seçimi ayrıca açılır. audits/english-overlay-coverage.json gerçek metin sonuçlarını verir. Önceki genel İngilizce testi ve gerçek maç dili testi ayrıca çalıştırılır. Bu tarama önceden kapsanmayan pencereleri ekler; yalnız kaynak metin taramasını bütün oyun doğrulaması saymaz.

Bu çalışmadaki genel dil kontrolü (556 katalog/yetenek metni, 22 ekran), genişletilmiş pencere taraması ve yeni profilde 16 ülke seçimi geçti. Gerçek maç dil testinin ilk koşusunda bir defa Cannot read properties of undefined (reading roster) olayı yakalandı; sonraki aynı test geçti. Bu aralıklı maç/test olayı çözülmüş sayılmaz; test artık hata yığınını da yazar. Maç fiziği veya skill mekanikleri bu görünüm/dil işi için değiştirilmedi.

### 12 Kasım 2026 — Vardiya bağlacı ve alt alta tanıtım eylemleri

Vardiya kartındaki süre ifadesi Vardiya, sen yokken **daha uzun** çalışır şeklindedir; kalın ifadeden önce de bağlacı kullanılmaz. Takım tanıtımında Rakibi tanı / Sahaya çık ve Tanıtımı geç eylemleri tek sütunda alt alta yerleşir. Üç sütunlu altılı, kaydırmasız yapı ve mevcut düğme stilleri korunur.
