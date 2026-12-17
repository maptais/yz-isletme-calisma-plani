# Yapay Zekâ Araçları Karşılaştırması ve Doğruluk Kontrolü

Bu dosyada, projede fiilen kullanılan iki yapay zekâ aracının — **Claude (Claude Code)** ve **Gemini (Antigravity)** — [promptlar.md](./promptlar.md) ve [ciktilar/](./ciktilar/) üzerindeki performansı karşılaştırılmakta; ayrıca tüm nihai çıktı dosyaları üzerinde gerçekleştirilen doğruluk ve tutarlılık denetimi somut verilerle belgelenmektedir.

## 1. Test Koşulları

| Bilgi | Claude (Claude Code) | Gemini (Antigravity) |
| --- | --- | --- |
| Araç ve ortam | Claude Opus 5.5 · Claude Code (CLI/ajan ortamı) | Gemini · Antigravity (ajan çalışma ortamı) |
| Proje aşamasındaki rol | Birincil üretim: `kaynaklar/` PDF'leri üzerinden v1/v2 promptlarını çalıştırma ve nihai çıktıları oluşturma | İkinci araç denetimi: mevcut Markdown çıktılarında bağımsız doğruluk, matematiksel/mantıksal tutarlılık ve çapraz kontrol |
| İnceleme tarihi | 17.12.2026 | 17.12.2026 |
| Temiz oturum kullanımı | Evet (her aşama için temiz bağlam) | Evet (yeni oturum, yalnızca repo Markdown dosyaları) |
| Kaynak ve dosya kapsamı | Yerel ders kitapları ve 5 dönemlik çıkmış sınav PDF'leri (`kaynaklar/`) | Yalnızca repodaki Markdown dosyaları (`README.md`, `promptlar.md`, `karsilastirma.md`, `ciktilar/*.md`); PDF'ler tekrar açılmadı |
| Doğrulama yöntemi | PDF metinleri, içindekiler, cevap anahtarları ve kural betikleriyle ilk doğrulama | Paralel dosya okuma, deterministik Python doğrulama betiği (tarih, süre, şık, sayfa aralığı, kelime/satır kontrolü) ve satır bazlı editoryal denetim |

## 2. Genel Karşılaştırma Özeti (1–5 Ölçeği)

Puanlama, her iki aracın bu repodaki somut çıktılarına ve denetim bulgularına dayanarak 1 (çok zayıf) – 5 (çok güçlü) ölçeğinde yapılmıştır.

| Kriter | Claude (Claude Code) | Gemini (Antigravity) | Somut Gerekçe |
| --- | :---: | :---: | --- |
| Bağlam yönetimi | 5 | 4 | Claude, 5 dersin 40 ünitesini, 216 sayfalık İşletme İlkeleri kitabını ve 5 dönemlik 100 soruyu tek iş akışında işleyip 3 kapsamlı çıktı dosyası üretti. Gemini, 6 Markdown dosyasını paralel bağlamda eksiksiz çapraz kontrol etti; ancak bu aşamada kural gereği ham PDF bağlamını işlemediği için çoklu PDF bağlam yönetimi doğrudan test edilmedi. |
| Yapılandırılmış çıktı | 5 | 5 | Claude, 97 satırlık günlük takvimi, 8 bölümlük kavram tablolarını ve 20 soruluk AÖF formatlı deneme testini temiz Markdown yapısıyla oluşturdu. Gemini, denetim bulgularını, puanlama tablolarını ve dosya bazlı düzeltmeleri mevcut başlık/tablo şablonlarını bozmadan doğrudan dosyalara işledi. |
| Türkçe doğallık | 4 | 5 | Claude akademik işletme terminolojisini (yapılabilirlik, başabaş noktası, dinozorlaşma, konsern, yöneltme) anlaşılır biçimde kullandı; ancak tekil yazım ("tüketicicilik") ve ifade belirsizlikleri (15–22 Ocak tarih kaydırma notu) kaldı. Gemini, bu yazım ve anlatım aksaklıklarını tespit ederek net, akıcı ve tutarlı akademik Türkçe ile düzeltti. |
| Kaynak sadakati | 5 | 4 | Claude, PDF'lerdeki 40 ünite adını birebir korudu, 20 sorunun tamamını basılı sayfa numaralarına (`s.2–216`) bağladı ve kitaptaki s.79 nicel/nitel hatasını dahi telif sınırlarını aşmadan not düştü. Gemini uydurma bilgi üretmeden yalnızca doğrulanabilir Markdown verilerine sadık kaldı; ancak PDF'leri yeniden taramadığı için birincil kaynak doğrulaması Claude aşamasına bağlı kaldı. |
| Doğruluk / tutarlılık | 4 | 5 | Claude'un takvim matematiği (36 gün, 4600 dk = 76.7 saat) ve 20 soruluk cevap anahtarı–çözüm eşleşmesi %100 tutarlı çıktı; ancak tek geçişte 3. sorunun olumsuz kök vurgusu/tür sınıflandırması, Bölüm 8'de finans/finansman çifte listelenmesi ve `s.146–147` eksik sayfa aralığı gibi 8 küçük tutarsızlık gözden kaçtı. Gemini, deterministik Python betiği ve metin denetimiyle hem tüm sayısal tutarlılığı teyit etti hem de bu eksikliklerin tamamını yakalayıp düzeltti. |
| İş akışı hızı | 4 | 5 | Claude çoklu PDF işleyip sıfırdan uzun içerik üretirken manuel çalışmaya göre yüksek hız sağladı ancak uzun üretim sonrası ek kontrol gerektirdi. Gemini, 6 dosyayı paralel okuyup tek doğrulama betiği ve hedefli düzenlemelerle tüm denetim ve düzeltme sürecini kısa sürede tamamladı. |
| **Toplam (30)** | **27** | **28** | **İki araç birbirini tamamlayıcı performans göstermiştir: Claude birincil kaynak üretiminde, Gemini bağımsız denetim ve tutarlılık kontrolünde öne çıkmıştır.** |

### Genel Karşılaştırma Yorumu

Bu çalışma, iki farklı yapay zekâ aracının aynı akademik projede **üretici** ve **bağımsız denetçi** olarak konumlandırılmasının somut değerini ortaya koymaktadır. **Claude (Claude Code)**, yerel PDF arşivinden doğrudan bilgi çekme, uzun ve çok kısıtlı promptları (40 ünite adı, hafta içi/hafta sonu süre sınırı, günde en fazla 2 ders, 5 şıklı dengeli test dağılımı) eksiksiz uygulama ve ders kitabının basılı sayfa numaralarına sadık kalma konusunda yüksek başarı göstermiştir. Ürettiği [calisma-plani.md](./ciktilar/calisma-plani.md) takvimindeki 36 günün tamamında tarih–gün eşleşmeleri, 4600 dakikalık (76.7 saat) süre dağılımı ve okuma–alıştırma–tekrar sırası hatasızdır; [cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md) içindeki 20 sorunun tamamında da cevap anahtarı ile çözümler arasında hiçbir çelişki bulunmamıştır.

Buna karşın, tek bir modelin ürettiği kapsamlı çıktılarda dahi küçük biçimsel, kavramsal ve çapraz atıf aksaklıkları oluşabilmektedir. **Gemini (Antigravity)** ile yürütülen bağımsız denetimde, bu tür gözden kaçan ayrıntılar sistematik biçimde ortaya çıkarılmıştır: 3. soruda olumsuz kökün (**taşımaz**) kalınlaştırılmayıp dağılım tablosunda "Tanımdan kavrama" altında sınıflandırılması, Bölüm 8 özetinde finans/finansman kavramının açıklama yapılmadan hem temel hem yardımcı fonksiyonlarda yinelenmesi, Bölüm 4'teki "tüketicicilik" yazım hatası, Zor Kavramlar tablosunda Holding için `s.148` sayfasının eksik bırakılması ve `promptlar.md` yönlendirmelerindeki kapsam belirsizlikleri bu denetimle giderilmiştir.

Öte yandan, bu aşamada Gemini (Antigravity) protokol gereği `kaynaklar/` klasöründeki PDF'leri açmadan yalnızca üretilmiş Markdown dosyalarını incelediği için, ders kitabının ham metnine dayalı birincil olgu teyidi Claude aşamasına ve öğrenci doğrulamasına dayanmaya devam etmektedir. Sonuç olarak, ders çalışma materyali üretiminde **Claude (Claude Code)** ile kaynak temelli ilk üretim yapıp **Gemini (Antigravity)** ile betik destekli ikinci kontrol yürütmek, tek araçlı iş akışına kıyasla belirgin biçimde daha güvenilir ve tutarlı nihai ürünler ortaya çıkarmaktadır.

### Birebir Aynı Prompt Deneyi (Prompt 4 v2 Uyarlaması: Claude vs Gemini)

Yukarıdaki puanlar iki aracın farklı rollerdeki (üretici ve denetçi) performansına dayanır. Bu deneyde ise iki araca **aynı görev** verildi: [promptlar.md](./promptlar.md) içindeki Prompt 4 (v2) metninin PDF'siz uyarlaması, 17.12.2026 tarihinde iki araçta da temiz bir sohbette birebir aynı metinle çalıştırıldı.

| Koşul | Claude | Gemini |
| --- | --- | --- |
| Ortam ve ekranda görünen model | Claude Code · Opus 5.5 (High) | Antigravity · Gemini 4 Neon (High) |
| Verilen kaynak | Yok (PDF eklenmedi) | Yok (PDF eklenmedi) |
| Deneme sayısı | 1 | 1 |

**Uyarlamada değişenler:** Tanımların kitaba ve sayfa numarasına dayandırılması şartı yerine "genel kabul görmüş işletme literatürüne dayandır, emin olmadığın detayda uydurma bilgi verme" kuralı kondu. "Kitaptaki tanım" alanı da "Akademik tanım" oldu. Altı kavram, 180 kelime sınırı, kurgusal işletme adı kuralı ve sondaki karşılaştırma tablosu korundu.

#### Bulgular

| Ölçüt | Claude | Gemini | Öne çıkan |
| --- | --- | --- | --- |
| **Kavramsal doğruluk** | Temel tanımlar ve hesaplar doğru (3.000 ÷ 30 = 100 tost; 6.000 ÷ 30 = 200). Başabaş formülünü açıkça yazdı. Carroll örneğinde ürün kusurunu söylemeyi "yasal zorunluluk olmasa da" diye sunması tartışmalı; ayıplı mal satıcıya hukuki sorumluluk doğurabilir. | Temel tanımlar ve hesap doğru (20.000 ÷ 50 = 400 tost). Katkı payını açıkladı ama formülü ayrıca yazmadı. Betimleyici teori örneği zayıf: kafe sahibinin memnuniyeti "gözlemlemesi", işletmenin paydaşlarına nasıl davrandığını anlatmıyor. | Claude (az farkla) |
| **Örnek kalitesi** | Sayısal örnekler güçlü: kargo aracında paket başına gider 20 TL'den 5 TL'ye iniyor, Delphi'de tahmin aralığı 200–600'den 350–420'ye daralıyor. Ancak tost standı ve fırın örneklerinde **kurgusal işletme adı yok**. | Altı kavramın hepsinde **kurgusal ad kullandı** (Güneş Kafe, Defne Market, Mola Kantin, Bilgi Kırtasiye, Çınar–Lale–Meşe, Fırın Efe). Simit örneği toptan alım ile sabit gideri birlikte gösteriyor ama birim maliyeti hesaplamıyor. Delphi'de uzman yerine öğrenci temsilcisi seçmesi yöntemi zayıflatıyor. | Dengeli: somutlukta Claude, kurala uyumda Gemini |
| **Benzetmenin sınırı** | Sınırı çoğunlukla kavramın kendisine bağladı: Carroll'un basamakları sırayla tamamlanmaz, Delphi'de uzlaşma doğruluk demek değildir, kargo örneği yalnızca mevcut aracın daha dolu kullanılmasını gösterir. | Çoğunlukla "küçük esnaf – büyük işletme" ölçek farkını yineledi. En güçlü sınırı başabaşta kurdu: çoklu ürün karması ve değişen maliyetler doğrusal varsayımı bozar. | Claude |
| **180 kelime sınırı** | Altı kavramda da uydu (132–156 kelime). | Altı kavramda da uydu (127–148 kelime). | Eşit |
| **Format uyumu** | Beş alan, 5 şık ve tablo eksiksiz. Şıklar ayrı satırlarda. Cevaplara istenmeden birer cümlelik gerekçe, sona da bir kaynak notu ekledi. | Beş alan, 5 şık ve tablo eksiksiz. Şablona daha sade uydu; ancak A şıkkı her soruda soru kökünün satırında kaldı. Cevaplar yalnızca harf. | Eşit |
| **Türkçe akıcılık** | Kısa cümleler ve doğrudan hitapla kolay okunuyor. "200 paket taşırsa 5 TL düşer" ifadesi ise belirsiz; "5 TL'ye düşer" gibi de "5 TL azalır" gibi de okunabilir. | Daha resmî ve yoğun; tanımlar uzun cümlelere sıkışıyor. "Kartel, … kısıtlamaktır" gibi tanımlar yapıyı değil eylemi anlatıyor. "İşbirliği" yazımı TDK'ye göre "iş birliği" olmalı. | Claude (az farkla) |

**Kelime sayıları** (kavram başlığı hariç, kontrol sorusu dâhil; betikle sayıldı):

| Araç | Paydaş | Carroll | Başabaş | Delphi | Birleşmeler | Ölçek | Ortalama |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Claude | 133 | 132 | 150 | 148 | 135 | 156 | 142 |
| Gemini | 140 | 127 | 148 | 145 | 144 | 145 | 142 |

#### İki Araçta Ortak Eksik: Tröst Tanımı

İki araç da tröstü, işletmelerin hukuki ve ekonomik bağımsızlıklarını yitirip tek yapıda birleşmesi olarak anlattı. Kitaba dayalı [ünite özetinde](./ciktilar/unite-ozetleri-ve-kavramlar.md) ise ayırt edici özellik farklıdır: üye işletmelerin hisseleri tröst hisseleriyle değiştirilir ve yönetimi tröst ele geçirir (s.147). İki araç aynı şeyi söylese bile yanıt ders kitabıyla örtüşmeyebilir. Claude, yanıtını kitapla karşılaştırmadığını ve sınavda kitaptaki ifadenin esas alınması gerektiğini belirtti. Gemini böyle bir uyarı vermedi.

#### Değerlendirme

Aynı promptla iki araç yapı ve uzunluk bakımından birbirine çok yakın yanıtlar üretti; bu, ayrıntılı promptun çıktıyı araçtan bağımsız olarak biçimlendirdiğini düşündürüyor. Claude benzetme sınırlarında ve sayısal örneklerde, Gemini kurgusal ad kuralına uyumda ve şablona sadelikte öne çıktı. Konuyu ilk kez öğrenen biri için Claude'un, kısa tekrar için Gemini'nin yanıtı daha kullanışlı görünüyor. İki yanıt da sınavdan önce kitapla karşılaştırılmalıdır.

**Deneyin sınırları:**

- Her araç bir kez ve tek promptla denendi. Sonuç, araçların genel başarısına ilişkin bir sıralama değildir.
- Kaynak verilmediği için deney kaynak sadakatini ölçmez.
- Bu karşılaştırmayı Claude Code yazdı, yani taraflardan biri aynı zamanda değerlendiricidir. Nitel yargılar bu gözle okunmalıdır.

#### Ekran Görüntüleri

Görseller promptu ve yanıtların ilk bölümlerini gösterir; karşılaştırma yanıtların tam metni üzerinden yapılmıştır.

**Claude (Claude Code):**

![Birebir aynı prompt deneyi: Prompt 4 v2 uyarlamasına Claude'un yanıtı](ekran-goruntuleri/karsilastirma-claude.png)

**Gemini (Antigravity):**

![Birebir aynı prompt deneyi: Prompt 4 v2 uyarlamasına Gemini'nin yanıtı](ekran-goruntuleri/karsilastirma-gemini.png)

## 3. Doğruluk Kontrolü ve Hata Tespiti

Aşağıdaki tablo, Gemini (Antigravity) tarafından repodaki mevcut Markdown çıktıları üzerinde yürütülen somut denetim adımlarını ve sonuçlarını özetlemektedir.

| Dosya / Aşama | Denetlenen Kapsam | Yapılan Somut Kontroller | Tespit Edilen Durum | Sonuç |
| --- | --- | --- | --- | --- |
| [ciktilar/calisma-plani.md](./ciktilar/calisma-plani.md) (Prompt 1) | 5 ders, 40 ünite, 36 gün (18.12.2026 – 22.01.2027), 97 takvim satırı | Tüm tarih–gün eşleşmeleri (Python `datetime`), günlük toplamlar (hafta içi 100 dk, hafta sonu 200 dk), günde en fazla 2 ders, ders bazlı dakika/saat/yüzde hesapları (İşletme 800 dk / 13.3 s / %17.4; Muhasebe 1125 dk / 18.8 s / %24.5; İktisat 1050 dk / 17.5 s / %22.8; Hukuk 825 dk / 13.8 s / %17.9; Pazarlama 800 dk / 13.3 s / %17.4; toplam 4600 dk / 76.7 s), 40 ünite adının `promptlar.md` ile birebir uyumu, 30+ sayfa ünitelerde 75 dk / diğerlerinde 50 dk kuralı, okuma öncesi alıştırma/tekrar olmaması, 25 çıkmış sınav oturumu, son 3 gün kuralı (20–22 Ocak) ve 6 haftalık kontrol listesi eşleşmesi doğrulandı. | Hesap, ünite dağılımı ve kural ihlali **yok**. Yalnızca Bölüm 6'daki tarih kaydırma notunda çıkmış soru günleri "15–22 Ocak" olarak dar yazılmıştı (karma tekrar+çıkmış soru günleri 11–14 Ocak'ta başlamaktadır) ve üst bilgi notu "Gemini karşılaştırması henüz yapılmadı" ifadesini koruyordu. | 2 küçük not/ifade düzeltildi |
| [ciktilar/unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md) (Prompt 2, 3, 4) | Bölüm 1–8 özetleri, kavram tabloları, öncelik matrisi, Zor Kavramlar ve Karıştırılabilecek Kavramlar | 8 bölümün sayfa aralıklarının bitişikliği (`s.2–37`, `38–57`, `58–85`, `86–109`, `110–135`, `136–159`, `160–189`, `190–216`), sayfa uzunluklarının `promptlar.md` ile uyumu, öncelik etiketlerinin Prompt 2 eşiklerine uyumu (Bölüm 1–4: 5'er soru → Düşük; Bölüm 5–8: 20'şer soru → Yüksek; toplam 100) ve tüm bölüm içi sayfa atıflarının kendi bölüm sınırları içinde kalması (Bölüm 7 SWOT için bilinçli `s.52` çapraz atfı hariç) doğrulandı. | 5 somut aksaklık tespit edildi: (1) Bölüm 4 tablosunda "tüketicicilik" yazım hatası; (2) Bölüm 8'de finans/finansman kavramının açıklamasız biçimde hem temel hem yardımcı fonksiyonlarda listelenmesi; (3) Zor Kavramlar tablosunda Holding için sayfa aralığının `s.146–147` yazılması (Bölüm 6'da `s.147–148`); (4) Bölüm 6 ve Zor Kavramlar başlıklarında `promptlar.md` bağlantılarının "ayrıntılı özet/anlatım" şeklinde aşırı kapsam ima etmesi; (5) sonda "Gemini çıktıları henüz karşılaştırılmadı" notunun güncel olmaması. | 5 somut düzeltme yapıldı |
| [ciktilar/cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md) (Prompt 5) | 20 soru, 5 şık (A–E), Cevap Anahtarı, Çözümler ve Dağılım Kontrolü | 20 sorunun tamamında soru metni, 5 şık (A–E), Cevap Anahtarı harfi, Çözümler harfi ve etiket adı ile çeldirici harf atıfları tek tek karşılaştırıldı. Şık dağılımı (A:4, B:4, C:4, D:4, E:4), bölüm dağılımı (B1–4: 1'er, B5–8: 4'er; toplam 20 — gerçek sınav dağılımına uyarlanmış), cevap anahtarındaki tüm sayfa numaralarının ilgili bölüm aralığında olduğu ve madde işaretleri hariç çözüm uzunluklarının ≤60 kelime sınırında kaldığı teyit edildi. | Cevap anahtarı–çözüm–şık çelişkisi **yok**. Ancak 3. soruda ("...şirket niteliği taşımaz?") olumsuz ifade Prompt 5 kuralına rağmen kalınlaştırılmamıştı ve Dağılım Kontrolü tablosunda "Olumsuz" (6) yerine "Tanımdan kavrama" (9) satırına yazılmıştı. | 1 biçim ve sınıflandırma hatası düzeltildi |
| [promptlar.md](./promptlar.md) | 5 promptun `Çıktı ve v1–v2 Karşılaştırma Özeti` bölümleri | Tüm 5 özet bölümü boşluk, yer tutucu (`[...]`) ve gerçek denetim verileriyle tutarlılık açısından kontrol edildi; v1/v2 prompt metinlerine ve `### Ekran Görüntüsü` alanlarına dokunulmadı. | Boş veya `[...]` yer tutucu bulunmadı; ancak Prompt 1 özetinde gerçekte uygulanmayan web aracı kıyaslamasına atıf yapan genel bir cümle vardı ve diğer özetler somut denetim bulgularını yansıtmıyordu. | 5 özet somut verilerle hizalandı |

### Yapılan Düzeltmeler

Gemini (Antigravity) doğruluk ve tutarlılık denetimi sonucunda ilgili dosyalarda doğrudan uygulanan somut düzeltmeler şunlardır:

1. **[ciktilar/cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md):**
   - **3. soru** kökündeki olumsuz ifade `taşımaz` → `**taşımaz**` biçiminde kalınlaştırılarak diğer olumsuz sorularla (2, 6, 7, 14, 15, 18) ve Prompt 5 kuralıyla uyumlu hâle getirildi.
   - **Dağılım Kontrolü** tablosunda 3. soru `Tanımdan kavrama` satırından çıkarılıp `Olumsuz ("değildir / almaz / taşımaz")` satırına taşındı (Olumsuz: `6 → 7`, Tanımdan kavrama: `9 → 8`).
   - **Doğrulama ve Düzeltme Notları** bölümüne 20 soruluk ikinci araç denetim özeti eklendi.
2. **[ciktilar/unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md):**
   - **Bölüm 4** kavram tablosundaki `tüketicicilik` yazım hatası `tüketicilik` olarak düzeltildi.
   - **Bölüm 8** özetinde `finans` / `finansman` kavramının hem temel hem yardımcı fonksiyonlarda açıklamasız yinelenmesi giderildi; yardımcı (destek) fonksiyonlar satırında finansmanın temel fonksiyonlarla kesişen alan (`s.201–202`) olduğu açıkça belirtilip diğer destek fonksiyonlarının sayfa aralığı (`s.203–208`) ayrıştırıldı.
   - **Zor Kavramlar** tablosunda `Kartel / Tröst / Konsorsiyum / Holding` satırının sayfa aralığı, Bölüm 6 tablosuyla tutarlı olacak biçimde `s.146–147` yerine `s.146–148` olarak güncellendi.
   - **Bölüm 6** ve **Zor Kavramlar** bölümlerindeki `promptlar.md` yönlendirmeleri, o dosyada gerçekten bulunan içeriği yansıtacak biçimde ("prompt şablonu ve özet için bkz.") netleştirildi.
   - **Doğrulama ve Düzeltme Notları** bölümündeki güncel olmayan "Gemini çıktıları henüz karşılaştırılmadı" ifadesi, yapılan denetim ve düzeltmeleri özetleyecek şekilde güncellendi.
3. **[ciktilar/calisma-plani.md](./ciktilar/calisma-plani.md):**
   - Üst bilgi notundaki "Gemini karşılaştırması tamamlandıktan sonra gerekirse güncellenecektir" ifadesi, denetimin tamamlandığını gösterecek biçimde güncellendi.
   - **Bölüm 6** içindeki tarih kaydırma notunda, yalnızca çıkmış soruya ayrılan günler (`15–22 Ocak`) ile tekrar+çıkmış soru karma günleri (`11–14 Ocak`) açıkça ayırt edildi ve ikinci araç denetim özeti eklendi.
4. **[promptlar.md](./promptlar.md):**
   - v1/v2 prompt metinlerine ve `### Ekran Görüntüsü` alanlarına dokunulmadan, 5 promptun `Çıktı ve v1–v2 Karşılaştırma Özeti` bölümleri `ciktilar/` dosyalarındaki somut rakamlarla ve Claude (Claude Code) + Gemini (Antigravity) iş bölümüyle tutarlı hâle getirildi.

> **Kapsam Notu:** Bu denetim aşamasında `kaynaklar/` klasöründeki PDF'ler kesinlikle açılmamış veya yeniden taranmamıştır; yukarıdaki tüm bulgular ve düzeltmeler yalnızca repoda yer alan Markdown dosyalarının somut incelemesine dayanmaktadır.

### Süreç Kanıtı (Ekran Görüntüsü)

Claude Code üretim aşaması [prompt2.png](./ekran-goruntuleri/prompt2.png) görselinde, bu dosyada raporlanan Antigravity (Gemini) doğrulama ve karşılaştırma oturumu ise aşağıdaki görselde belgelenmiştir:

![Aşama 3: Çıktı Doğrulama Denetimi ve Araç Karşılaştırması (Antigravity / Gemini)](ekran-goruntuleri/prompt3.png)
