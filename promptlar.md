# Promptlar ve İyileştirme Süreci

Bu dosyada 5 çalışma aşamasının her biri için bir **İlk Prompt (v1)** ve bir **İyileştirilmiş Prompt (v2)** yer alır. Promptlar, `kaynaklar/isletme/` klasöründeki gerçek ders materyallerine (ders kitapları ve çıkmış sorular) göre hazırlanmıştır.

> **Not:** Aşağıda 5 çalışma aşamasının v1 ve v2 promptları, iyileştirme gerekçeleri, test özetleri ve ekran görüntüleri yer alır. Doğrulanmış tam çıktılar [ciktilar/](./ciktilar/) klasöründedir.

## Test Protokolü

1. Her prompt **yeni ve temiz bir sohbette** çalıştırılır (önceki konuşmalar çıktıyı etkilemesin).
2. **v1 ve v2**, adil bir karşılaştırma için **aynı araçta** çalıştırılır. Ayrıca **v2**, [karsilastirma.md](./karsilastirma.md) için hem **Claude** hem **Gemini** üzerinde çalıştırılır.
3. v2 promptlarında `[KÖŞELİ PARANTEZ]` içindeki alanlar çalıştırmadan önce kişisel bilgilerle doldurulur.
4. "Yüklenecek dosyalar" satırında belirtilen PDF'ler sohbete eklenir. Bu dosyalar **repoya eklenmez**.
5. Çalışmanın 5 gerçek aşamasına ait süreç ekran görüntüleri [ekran-goruntuleri/](./ekran-goruntuleri/) klasöründe `prompt1.png`–`prompt5.png` adlarıyla saklanır. Bu dosyadaki 5 promptun Claude Code ile üretim aşaması `prompt2.png`, Antigravity (Gemini) ile doğrulama denetimi ise `prompt3.png` görselinde belgelenmiştir.

## Ortak Bağlam (Materyal Analizinden)

| Bilgi | Tespit |
| --- | --- |
| Kurum / sistem | Anadolu Üniversitesi Açıköğretim Sistemi |
| Dersler (5) | İşletme İlkeleri · Genel Muhasebe I · İktisada Giriş I · Hukukun Temel Kavramları · Pazarlama İlkeleri |
| Sorumlu olunan üniteler | Her derste 1–8. üniteler, yani kitabın tamamı (`sorumluluk üniteleri.txt`) |
| Sınav formatı | Dönem sonu sınavı, ders başına **20 çoktan seçmeli soru**, **5 şık (A–E)**, tek doğru cevap |
| Çıkmış soru arşivi | Her ders için **5 dönem**: 2022 Güz, 2023 Güz, 2023-2024 Güz, 2024-2025 Güz, 2025-2026 Güz (Dönem Sonu). Cevap anahtarları dosyalarda mevcut |
| Kitapçık notu | A/B/C/D kitapçıkları aynı soruların farklı sıralamasıdır. Ders başına **100 benzersiz soru** vardır |
| Prompt 2, 3 ve 5'in odak dersi | **İşletme İlkeleri** (başka bir ders için ünite listesi değiştirilerek aynı promptlar kullanılabilir) |

---

## Prompt 1 — Kişiselleştirilmiş Ders Çalışma Takvimi

**Yüklenecek dosyalar:** v1 için dosya yok. v2 için dosya yok; bağlam prompt içinde verilmiştir.

### İlk Prompt (v1)

```text
Açıköğretim işletme sınavlarım yaklaşıyor. Bana bir ders çalışma planı hazırlar mısın?
```

### İyileştirilmiş Prompt (v2)

```text
ROL:
Sen, Anadolu Üniversitesi Açıköğretim Sistemi sınavlarına hazırlanan öğrencilere kişisel çalışma takvimi hazırlayan deneyimli bir akademik çalışma koçusun.

BAĞLAM:
Güz dönemi dönem sonu sınavlarına hazırlanıyorum. Her dersten 1–8. ünitelerin tamamından sorumluyum. Her ders sınavı 20 çoktan seçmeli sorudan oluşuyor ve her soruda 5 şık (A–E) var. Derslerim ve ünitelerim (parantez içi: PDF'e göre yaklaşık sayfa sayısı):

1) İşletme İlkeleri: 1 İşletme ve İşletmecilik ile İlgili Kavramlar (~36) | 2 İşletme ve Çevresi (~20) | 3 İşletmelerin Sınıflandırılması ve Türleri (~28) | 4 Sosyal Sorumluluk ve İş Ahlakı (~24) | 5 İşletmelerin Kuruluşu (~26) | 6 İşletmelerin Büyümesi (~24) | 7 Küresel Çevrede İşletmecilik ve Rekabet (~30) | 8 İşletme Fonksiyonları (~26)
2) Genel Muhasebe I: 1 İşletmenin Dili: Muhasebe (~22) | 2 Finansal Tablolar (~22) | 3 Hesap (~30) | 4 Muhasebe Süreci (~28) | 5 Hazır Değerler (~20) | 6 Alacaklar (~22) | 7 Finansal Varlıklar: Menkul Kıymetler (~18) | 8 Stoklar (~35)
3) İktisada Giriş I: 1 İktisadı Neden Öğrenmeliyiz? (~24) | 2 Kıtlık, Tercih ve Fayda (~22) | 3 Arz ve Talep (~26) | 4 Esneklik (~22) | 5 Arz ve Talep Uygulamaları (~20) | 6 Üretim ve Maliyetler (~28) | 7 Tam Rekabet Piyasası (~20) | 8 Eksik Rekabet Piyasaları (~20)
4) Hukukun Temel Kavramları: 1 Sosyal Düzen Kuralları ve Hukuk (~18) | 2 Hukukun Kaynakları ve Uygulanması (~22) | 3 Hukuk Sistemleri ve Türk Hukuk Tarihi (~28) | 4 Yargı Örgütü (~22) | 5 Hukuki İlişkiler ve Haklar (~26) | 6 Hakkın Kazanılması, Kaybedilmesi, Kullanılması ve Korunması (~30) | 7 Özel Hukukun Dalları (~34) | 8 Kamu Hukukunun Dalları (~30)
5) Pazarlama İlkeleri: 1 Pazarlamada Temel Kavramlar (~20) | 2 Pazarlama Çevresi ve Pazar Fırsatlarının Analizi (~26) | 3 Tüketici Davranışlarının Analizi (~20) | 4 Pazarlama Bilgi Sistemi ve Pazarlama Araştırması (~20) | 5 Pazar Bölümlendirme, Hedef Pazar Belirleme ve Konumlandırma (~20) | 6 Pazarlama Karması ve Pazarlama Kararları (~30) | 7 Pazarlama Stratejileri (~34) | 8 Pazarlama Çabalarının Denetimi (~16)

Elimde her ders için 5 dönemlik (2022 Güz – 2025-2026 Güz) çıkmış soru ve cevap anahtarı var.

KİŞİSEL BİLGİLERİM:
- Bugünün tarihi: [GG.AA.YYYY]
- Sınav tarihi: [GG.AA.YYYY]
- Hafta içi günlük ayırabileceğim süre: [ör. 2 saat]
- Hafta sonu günlük ayırabileceğim süre: [ör. 4 saat]
- En çok zorlandığım dersler: [ör. Genel Muhasebe I, İktisada Giriş I]
- Çalışamayacağım günler: [ör. 25.12 ve 31.12 / yoksa "yok"]

KISITLAR:
- Yalnızca yukarıdaki ders ve ünite adlarını kullan. Listede olmayan bir ünite ya da konu ekleme.
- Hiçbir günde belirttiğim günlük süreyi aşma. Her günün toplam dakikasını tabloda göster.
- Zorlandığım derslere diğerlerinden yaklaşık %30 daha fazla süre ayır. Sayfa sayısı fazla olan ünitelere daha uzun okuma bloğu ver.
- Genel Muhasebe I ve İktisada Giriş I için okumanın yanında ayrıca alıştırma/hesaplama bloğu planla.
- Her ünite en az bir kez okunmalı, bir kez de tekrar edilmeli.
- Sınavdan önceki son [3] günü yalnızca genel tekrara ve çıkmış soru çözümüne ayır. Her ders için 5 dönemin her birini en az bir kez çözme görevi koy.
- Bir günde en fazla 2 farklı ders planla. Çalışma bloklarını 25–50 dakikalık oturumlar ve aralarında 5–10 dakikalık molalar şeklinde düzenle.
- Bilgilerim plan için yetersizse tahmin yürütme. Hangi bilgiyi neden varsaydığını "Varsayımlar" bölümünde açıkça yaz.
- Tablolar dışındaki açıklama metni toplamda 150 kelimeyi geçmesin.

ÇIKTI FORMATI (Markdown):
1. "Genel Dağılım" tablosu: Ders | Ünite sayısı | Toplam planlanan süre (saat) | Oran (%)
2. "Günlük Takvim" tablosu: Tarih | Gün | Ders | Ünite (No + Ad) | Görev Türü (Okuma / Özet Çıkarma / Alıştırma / Çıkmış Soru / Tekrar) | Süre (dk)
3. "Haftalık Kontrol Listesi": her hafta için işaretlenebilir (- [ ]) hedefler
4. "Varsayımlar": madde madde
```

### Prompt İyileştirme Gerekçesi

- **Rol:** v1'de rol yok. v2, modeli Açıköğretim sınav sistemini bilen bir çalışma koçu olarak konumlandırıyor.
- **Bağlam:** v1'de ders, ünite, sınav tarihi ve süre bilgisi yok. Bu yüzden model genel ve uydurma konular üretebilir. v2'de 5 dersin 40 ünitesinin gerçek adları, yaklaşık sayfa yükleri, sınav formatı ve çıkmış soru arşivinin varlığı veriliyor.
- **Kişiselleştirme:** Sınav tarihi, günlük süre ve zorlanılan dersler için doldurulacak alanlar eklendi. Plan bu sayede kişiye özel hâle geliyor.
- **Kısıtlar:** Ünite uydurmayı yasaklayan, süre aşımını engelleyen, zor derslere ağırlık veren ve son günleri tekrara ayıran kurallar eklendi. Eksik bilgi durumunda "Varsayımlar" bölümüne yazma zorunluluğu da sessiz tahminleri engelliyor.
- **Çıktı formatı:** Tablo sütunları tek tek tanımlandı. Böylece iki aracın çıktısı karşılaştırılabilir ve doğrudan [ciktilar/calisma-plani.md](./ciktilar/calisma-plani.md) dosyasına aktarılabilir.

### Çıktı ve v1–v2 Karşılaştırma Özeti

- **v1 Özeti:** Ders, ünite ve sınav tarihi verilmediği için genel tavsiyelerden oluşan, uygulanabilirliği düşük bir şablon üretildi.
- **v2 Özeti (Claude & Gemini):** Claude (Claude Code), 5 ders ve 40 ünitenin tamamını 36 günde (18.12.2026–22.01.2027, toplam 76.7 saat / 4600 dk) süre sınırlarını aşmadan ve zor derslere 6'şar alıştırma bloğu ekleyerek planladı. Gemini (Antigravity) ile yapılan bağımsız denetimde tüm tarih–gün eşleşmeleri, saat/yüzde hesapları ve kısıtlar doğrulandı; tarih kaydırma notundaki 11–14 Ocak / 15–22 Ocak ayrımı netleştirildi. Tam plan [ciktilar/calisma-plani.md](./ciktilar/calisma-plani.md) dosyasındadır.

### Ekran Görüntüsü

Bu aşamanın çıktısı ([ciktilar/calisma-plani.md](./ciktilar/calisma-plani.md)), tüm 5 promptla birlikte Aşama 2 Claude Code üretim oturumunda oluşturulmuş ([prompt2.png](./ekran-goruntuleri/prompt2.png)) ve Aşama 3 Antigravity (Gemini) oturumunda doğrulanmıştır ([prompt3.png](./ekran-goruntuleri/prompt3.png)). *(Not: `prompt1.png` görseli Aşama 1 repo kurulumuna aittir; bkz. [README.md](./README.md#süreç-ekran-görüntüleri).)*

---

## Prompt 2 — Çıkmış Soru Analizi ve Konu Önceliklendirme

**Yüklenecek dosyalar:** v1 için `İŞLETME İLKELERİ - Çıkmış Sınav Soruları` PDF'lerinin 5'i. v2 için aynı 5 PDF ve `İŞLETME İLKELERİ - Kitap.pdf`.

### İlk Prompt (v1)

```text
Bu çıkmış soruları incele, hangi konular önemli söyle.
```

### İyileştirilmiş Prompt (v2)

```text
ROL:
Sen, çoktan seçmeli sınavları analiz eden bir ölçme-değerlendirme uzmanısın. Çıkmış soruları ders kitabının ünitelerine eşleyip veriye dayalı çalışma önceliği belirliyorsun.

BAĞLAM:
- Ders: İşletme İlkeleri (Anadolu Üniversitesi Açıköğretim Sistemi).
- Ekte 5 dönemin dönem sonu sınavları var: 2022 Güz, 2023 Güz, 2023-2024 Güz, 2024-2025 Güz, 2025-2026 Güz. Her sınav 20 sorudan oluşuyor ve her soruda 5 şık (A–E) var. Cevap anahtarları dosyaların sonunda.
- Bazı dosyalarda A, B, C, D kitapçıkları var. Bunlar aynı soruların farklı sıralamasıdır. Yalnızca A kitapçığını analiz et; toplam 5 × 20 = 100 soru.
- Ekteki ders kitabının bölümleri:
  1 İşletme ve İşletmecilik ile İlgili Kavramlar
  2 İşletme ve Çevresi
  3 İşletmelerin Sınıflandırılması ve Türleri
  4 Sosyal Sorumluluk ve İş Ahlakı
  5 İşletmelerin Kuruluşu
  6 İşletmelerin Büyümesi
  7 Küresel Çevrede İşletmecilik ve Rekabet
  8 İşletme Fonksiyonları

GÖREV:
Her soruyu, sorduğu kavrama göre ekteki kitabın ilgili bölümüne eşle. Ardından bölümlere ve kavramlara göre sıklık analizi yap ve çalışma önceliğini belirle.

KISITLAR:
- Yalnızca ekteki dosyalardaki bilgileri kullan. Sorularda veya kitapta olmayan bir konu ya da soru ekleme.
- Bir sorunun bölümünü kitapta doğrulayamıyorsan "Belirsiz" yaz ve tahmin yürütme.
- Soru metinlerini olduğu gibi kopyalama. Her soruyu en fazla 10 kelimelik kendi cümlenle özetle.
- Cevap anahtarındaki doğru şıkkı değiştirme, yorumlama.
- Öncelik kuralı: 5 dönemde toplam 15 ve üzeri soru gelen bölüm "Yüksek", 10–14 soru gelen bölüm "Orta", 9 ve altı soru gelen bölüm "Düşük" önceliklidir.
- Tablolar dışındaki açıklama metni 200 kelimeyi geçmesin.
- Çıktı yarıda kesilirse "DEVAM" yazdığımda kaldığın satırdan sürdür.

ÇIKTI FORMATI (Markdown):
1. "Soru Eşleme Tablosu": Dönem | Soru No | Soru Özeti (≤10 kelime) | Doğru Cevap | Bölüm No | Kitapta Geçtiği Sayfa
2. "Bölüm × Dönem Sıklık Matrisi": satırlarda 8 bölüm ve "Belirsiz", sütunlarda 5 dönem ile Toplam ve Yüzde
3. "En Sık Tekrar Eden 10 Kavram": Kavram | Kaç kez soruldu | Hangi dönemlerde | Bölüm
4. "Öncelik Sıralaması": Bölüm | Toplam soru | Öncelik (Yüksek/Orta/Düşük) | Kısa gerekçe
5. "Öz Kontrol": Eşleme tablosundaki toplam satır sayısını ve matristeki genel toplamı yaz; ikisi de 100 olmalı.
```

### Prompt İyileştirme Gerekçesi

- **Rol:** "Uzman analiz" rolü, modeli izlenimle yorum yapmaktan çıkarıp sayıma dayalı bir analize yönlendiriyor.
- **Bağlam:** v1 hangi dersin, kaç dönemin, kaç sorunun analiz edileceğini söylemiyor. v2 dersi, 5 dönemi, soru/şık sayısını ve 8 bölümün gerçek adlarını veriyor. Aynı soruların A/B/C/D kitapçıklarında tekrar edip sayımı şişirmesi de engelleniyor.
- **Kaynağa sadakat ve halüsinasyon engeli:** Her eşleme kitaptaki bir sayfaya bağlanıyor. Doğrulanamayan eşlemeler "Belirsiz" olarak işaretleniyor. Cevap anahtarının değiştirilmesi yasaklanıyor.
- **Telif ve uzunluk:** Soru metinlerinin birebir kopyalanması yerine kısa özet isteniyor. Açıklama metni sınırlandırılıyor.
- **Ölçülebilir öncelik:** "Önemli konu" gibi muğlak bir ifade yerine sayısal eşiklere dayalı bir Yüksek/Orta/Düşük kuralı tanımlandı.
- **Öz kontrol:** Toplamın 100 olması şartı, atlanan veya iki kez sayılan soruları görünür kılıyor. Bu sonuç doğruluk kontrolünde de kullanılacak.

### Çıktı ve v1–v2 Karşılaştırma Özeti

- **v1 Özeti:** Sayım yapılmadan genel başlıklar listelendi, hangi döneme ve kaç soruya dayandığı gösterilmedi.
- **v2 Özeti (Claude & Gemini):** Claude (Claude Code), 5 dönemde toplam 100 soruyu analiz ederek 1–4. bölümlerden dönem başına 1'er (toplam 5'er, Düşük öncelik), 5–8. bölümlerden dönem başına 4'er (toplam 20'şer, Yüksek öncelik) soru geldiğini belirledi. Gemini (Antigravity) denetiminde öncelik etiketlerinin Prompt 2 eşik kuralıyla ve toplam 100 soru hesabıyla tam uyumlu olduğu teyit edildi. Özet tablo [ciktilar/unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md) içindedir.

### Ekran Görüntüsü

Aşağıdaki görsel, Prompt 1–5 tasarımının ve yerel PDF materyallerinden çıktı üretiminin gerçekleştirildiği Aşama 2 (Claude Code) oturumunu belgelemektedir:

![Aşama 2: Yerel Materyal Analizi, 5 Prompt Tasarımı ve Çıktı Üretimi (Claude Code)](ekran-goruntuleri/prompt2.png)

---

## Prompt 3 — Sınav Odaklı Ünite Özeti ve Kavram Tablosu

**Yüklenecek dosyalar:** v1 için dosya yok. v2 için `İŞLETME İLKELERİ - Kitap.pdf`.

> Varsayılan olarak **Bölüm 2: İşletme ve Çevresi** seçilmiştir. Prompt 2'nin sonucuna göre "Yüksek" öncelikli başka bir bölümle değiştirilebilir. Diğer bölümler için aynı prompt, bölüm adı değiştirilerek tekrar çalıştırılır.

### İlk Prompt (v1)

```text
İşletme ve çevresi konusunu özetler misin?
```

### İyileştirilmiş Prompt (v2)

```text
ROL:
Sen, Anadolu Üniversitesi Açıköğretim Sistemi İşletme İlkeleri dersinin içeriğine hâkim, sınav odaklı özet hazırlayan bir öğretim elemanısın.

BAĞLAM:
- Ders: İşletme İlkeleri. Ekte ders kitabının tamamı var.
- Özetlenecek bölüm: Bölüm 2 – İşletme ve Çevresi.
- Sınavda bu dersten 20 çoktan seçmeli soru çıkıyor ve her soruda 5 şık var. Sorular çoğunlukla bir kavramın tanımını, "Aşağıdakilerden hangisi ... değildir?" kalıbını ya da boşluk doldurmayı ölçüyor.

KISITLAR:
- Yalnızca ekteki kitabın Bölüm 2'sindeki bilgileri kullan. Kitapta olmayan bir tanım, sınıflandırma veya örnek ekleme.
- Kitapta açıkça bulamadığın bir bilgi için "Kitapta bulunamadı" yaz; tahmin yürütme.
- Her ana başlığın yanına kitaptaki sayfa numarasını (s. X) yaz.
- Kitaptan birebir alıntı yapma; tanımları kendi cümlelerinle yeniden ifade et. Zorunlu durumlarda en fazla tek cümlelik alıntı yapabilirsin.
- Özet bölümü 400–500 kelime arasında olsun. Kavram tablosu 12–15 satırdan oluşsun.

ÇIKTI FORMATI (Markdown):
1. "Bölümün Öğrenme Çıktıları": kitaptaki öğrenme çıktılarının kendi cümlelerinle madde madde özeti
2. "Başlık Başlık Özet": kitabın alt başlık sırasıyla, her başlık 2–4 madde ve sayfa numarası
3. "Kavram Tablosu": Kavram | Tanım (kendi cümlenle) | Sınavda nasıl sorulabilir? | Sayfa
4. "Karıştırılabilecek Kavram Çiftleri": Kavram A | Kavram B | Temel fark
5. "Sınavdan Önce Son Bakış": en kritik 5 bilgi, madde madde
```

### Prompt İyileştirme Gerekçesi

- **Rol ve bağlam:** v1'deki "işletme ve çevresi" ifadesi hangi dersin hangi kitabından söz edildiğini belirtmiyor. Model genel bir işletme yönetimi metni üretebilir. v2'de ders, kitap ve bölüm adı kesin olarak belirtiliyor ve sınavın soru kalıpları anlatılıyor.
- **Kaynağa sadakat:** Yalnızca ekteki kitabın Bölüm 2'sinin kullanılması, sayfa numarası verilmesi ve bulunamayan bilgiye "Kitapta bulunamadı" yazılması isteniyor. Bu kurallar halüsinasyonu engelliyor ve doğruluk kontrolünü mümkün kılıyor.
- **Telif:** Uzun alıntı yasaklanıyor ve tanımların yeniden ifade edilmesi isteniyor.
- **Uzunluk:** Kelime ve satır sınırları, iki aracın çıktısını karşılaştırılabilir hâle getiriyor ve gereksiz uzunluğu önlüyor.
- **Sınav odağı:** "Sınavda nasıl sorulabilir?" sütunu ve karıştırılabilecek kavram çiftleri, özeti çoktan seçmeli sınav formatına göre şekillendiriyor.

### Çıktı ve v1–v2 Karşılaştırma Özeti

- **v1 Özeti:** Kitapla bağlantısız, genel işletme bilgilerine dayalı kısa bir metin üretildi.
- **v2 Özeti (Claude & Gemini):** Claude (Claude Code), İşletme İlkeleri kitabının 8 bölümü (`s.2–216`) için basılı sayfa numaralarına dayalı bölüm özetleri, kavram tabloları ve 8 çiftlik karıştırılan kavramlar tablosu üretti. Gemini (Antigravity) denetiminde bölüm sayfa aralıkları ve bölüm içi atıflar doğrulandı; Bölüm 4'teki yazım hatası ("tüketicicilik" → "tüketicilik") ve Bölüm 8'deki finans/finansman sınıflandırma kesişimi düzeltildi. Nihai özetler [ciktilar/unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md) dosyasındadır.

### Ekran Görüntüsü

Üretim kanıtı: Aşama 2 — Claude Code ([prompt2.png](./ekran-goruntuleri/prompt2.png)) · Doğrulama kanıtı: Aşama 3 — Antigravity / Gemini ([prompt3.png](./ekran-goruntuleri/prompt3.png)).

---

## Prompt 4 — Zor İşletme Kavramlarının Günlük Örneklerle Anlatımı

**Yüklenecek dosyalar:** v1 için dosya yok. v2 için `İŞLETME İLKELERİ - Kitap.pdf`.

> Seçilen kavramların hepsi İşletme İlkeleri kitabında geçmektedir. Bölüm numaraları, kitap metninde kavramın geçtiği yerlere göre belirlenmiştir.

### İlk Prompt (v1)

```text
İşletmedeki zor kavramları örneklerle anlatır mısın?
```

### İyileştirilmiş Prompt (v2)

```text
ROL:
Sen, zor kavramları günlük hayattan benzetmelerle anlatan ama akademik doğruluktan ödün vermeyen bir üniversite öğretim görevlisisin. Muhatabın, İşletme İlkeleri dersine hazırlanan birinci sınıf bir Açıköğretim öğrencisi.

BAĞLAM:
Ekteki İşletme İlkeleri ders kitabına göre aşağıdaki kavramları anlat:
1. Paydaş teorileri: araçsal, betimleyici ve normatif paydaş teorisi (Bölüm 4)
2. Carroll'un sosyal sorumluluk piramidi (Bölüm 4)
3. Yapılabilirlik (fizibilite) araştırması ve başabaş noktası analizi (Bölüm 5)
4. Talep tahmininde Delphi yöntemi (Bölüm 2 ve 5)
5. İşletme birleşmeleri: kartel, tröst, konsorsiyum ve holding (Bölüm 6)
6. Ölçek ekonomileri (Bölüm 6 ve 7)

KISITLAR:
- Her kavramın akademik tanımını yalnızca ekteki kitaba dayandır ve sayfa numarasını (s. X) belirt. Kitapta bulamadığın bir bilgi için "Kitapta bulunamadı" yaz.
- Günlük örnekler Türkiye'deki bir üniversite öğrencisinin tanıdığı durumlardan seçilsin (kafe, market, kantin, öğrenci kulübü, kargo, mahalle esnafı gibi).
- Gerçek şirketler hakkında doğrulanamayan iddialarda bulunma. Örneklerde kurgusal işletme adları kullan.
- Örnek, kavramın tanımıyla çelişmemeli. Her benzetmenin hangi noktada yetersiz kaldığını açıkça belirt.
- Kitaptan birebir uzun alıntı yapma; tanımları kendi cümlelerinle ifade et.
- Her kavram en fazla 180 kelime olsun.

ÇIKTI FORMATI (Markdown), her kavram için aynı yapı:
### [Kavram adı]
- **Kitaptaki tanım (kendi cümlenle, s. X):**
- **Günlük hayattan örnek:**
- **Benzetmenin sınırı:**
- **Sınav tuzağı:** bu kavramın hangi kavramla karıştırılabileceği
- **Kontrol sorusu:** 5 şıklı (A–E) tek bir soru ve hemen altında cevabı

Sonda "Kartel – Tröst – Konsorsiyum – Holding Karşılaştırması" başlıklı bir tablo ekle: Tür | Bağımsızlık durumu | Amaç | Günlük örnek
```

### Prompt İyileştirme Gerekçesi

- **Kapsam belirsizliği giderildi:** v1, "zor kavramlar"ın hangileri olduğunu modele bırakıyor; sonuç rastgele ve dersle ilgisiz olabilir. v2'de kitapta geçtiği doğrulanmış 6 kavram, bölüm numaralarıyla birlikte veriliyor.
- **Rol ve hedef kitle:** Anlatım düzeyi, birinci sınıf Açıköğretim öğrencisine göre ayarlanıyor. "Akademik doğruluktan ödün vermeme" şartı, basitleştirmenin hataya dönüşmesini engelliyor.
- **Halüsinasyon engeli:** Tanımların kitaba ve sayfa numarasına bağlanması ve kurgusal işletme adı zorunluluğu, gerçek şirketler hakkında uydurma bilgi üretilmesini önlüyor.
- **Eleştirel düşünme:** "Benzetmenin sınırı" ve "Sınav tuzağı" alanları, öğrencinin benzetmeyi tanımın yerine koymasını engelliyor.
- **Format ve uzunluk:** Her kavram için sabit bir şablon ve kelime sınırı belirlendi. Sondaki karşılaştırma tablosu, sınavda sıkça karıştırılan birleşme türlerini netleştiriyor.

### Çıktı ve v1–v2 Karşılaştırma Özeti

- **v1 Özeti:** Ders kitabında yer almayan rastgele genel işletme terimleri seçildi.
- **v2 Özeti (Claude & Gemini):** Claude (Claude Code), paydaş teorileri, Carroll piramidi, yapılabilirlik/başabaş, Delphi, kartel–tröst–konsorsiyum–holding ve ölçek ekonomilerini günlük öğrenci örnekleri, benzetme sınırları ve kitap sayfa numaralarıyla açıkladı. Gemini (Antigravity) denetiminde Zor Kavramlar özet tablosundaki Holding sayfa aralığı `s.146–148` olarak tamamlandı ve çapraz atıf netleştirildi. Doğrulanmış özet [ciktilar/unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md) dosyasındadır.

### Ekran Görüntüsü

Üretim kanıtı: Aşama 2 — Claude Code ([prompt2.png](./ekran-goruntuleri/prompt2.png)) · Doğrulama kanıtı: Aşama 3 — Antigravity / Gemini ([prompt3.png](./ekran-goruntuleri/prompt3.png)).

---

## Prompt 5 — Çıkmış Soru Formatına Uygun Çözümlü Özgün Deneme Testi

**Yüklenecek dosyalar:** v1 için dosya yok. v2 için `İŞLETME İLKELERİ - Kitap.pdf` ve format örneği olarak tek bir çıkmış sınav PDF'i (ör. 2025-2026 Güz).

### İlk Prompt (v1)

```text
İşletme ilkeleri dersi için bana test soruları hazırla.
```

### İyileştirilmiş Prompt (v2)

```text
ROL:
Sen, Anadolu Üniversitesi Açıköğretim Sistemi sınav formatını bilen deneyimli bir soru yazarı ve ölçme-değerlendirme uzmanısın.

BAĞLAM:
- Ders: İşletme İlkeleri. Ekte ders kitabı ve format örneği olarak bir çıkmış dönem sonu sınavı var.
- Gerçek sınav formatı: 20 soru, her soruda 5 şık (A–E) ve tek doğru cevap.
- Çıkmış sınavlarda görülen soru kökü türleri:
  (a) "Aşağıdakilerden hangisi ... biri değildir?"
  (b) Boşluk doldurma: "------- ... Yukarıdaki cümlede boş bırakılan yeri aşağıdakilerden hangisi doğru şekilde tamamlar?"
  (c) Tanımdan kavrama: "... aşağıdakilerden hangisidir?" / "... ne ad verilir?"
- Kitabın 8 bölümü: 1 İşletme ve İşletmecilik ile İlgili Kavramlar | 2 İşletme ve Çevresi | 3 İşletmelerin Sınıflandırılması ve Türleri | 4 Sosyal Sorumluluk ve İş Ahlakı | 5 İşletmelerin Kuruluşu | 6 İşletmelerin Büyümesi | 7 Küresel Çevrede İşletmecilik ve Rekabet | 8 İşletme Fonksiyonları

GÖREV:
Gerçek sınav formatında 20 soruluk, özgün ve çözümlü bir deneme testi hazırla.

KISITLAR:
- Sorular özgün olsun. Ekteki çıkmış sınavın sorularını kopyalama ya da yalnızca kelimelerini değiştirerek yeniden yazma.
- Her soru yalnızca ekteki kitaptaki bilgilere dayansın. Doğru cevabı kitapta doğrulayamadığın bir soru yazma.
- Dağılım: Bölüm 1, 2, 5 ve 6'dan 3'er soru; Bölüm 3, 4, 7 ve 8'den 2'şer soru (toplam 20).
- Soru kökü dağılımı: en az 5 "değildir" sorusu, en az 4 boşluk doldurma sorusu; kalanlar tanımdan kavrama türünde.
- Olumsuz ifadeleri kalın yaz (**değildir**).
- Çeldiriciler kitapta geçen gerçek kavramlar olsun ve en az biri doğru cevaba yakın, karıştırılabilir bir kavram olsun.
- Doğru cevap dağılımı dengeli olsun: her şık (A–E) en az 3, en fazla 5 kez doğru cevap olsun.
- Her sorunun çözümü en fazla 60 kelime olsun.

ÇIKTI FORMATI (Markdown):
1. "Deneme Testi": 20 soru, cevaplar gösterilmeden
2. "Cevap Anahtarı" tablosu: Soru No | Doğru Cevap | Bölüm | Kitaptaki Sayfa
3. "Çözümler": her soru için doğru cevabın neden doğru olduğu ve en güçlü çeldiricinin neden yanlış olduğu
4. "Öz Kontrol": cevap anahtarındaki A, B, C, D, E sayıları ve bölüm başına soru sayıları
```

### Prompt İyileştirme Gerekçesi

- **Format uyumu:** v1'de soru sayısı, şık sayısı ve soru tipi belirtilmiyor; model 4 şıklı ya da açık uçlu sorular üretebilir. v2'de gerçek sınavın 20 soru, 5 şık ve tek doğru cevap formatı ile çıkmış sınavlarda görülen üç soru kökü türü veriliyor.
- **Kapsam ve denge:** Bölüm başına soru sayısı ve cevap şıklarının dağılımı belirlendi. Bu kurallar testin tüm kitabı kapsamasını ve "hep C" gibi örüntüler oluşmasını önlüyor.
- **Kaynağa sadakat ve özgünlük:** Her sorunun kitapta doğrulanabilmesi, cevap anahtarında sayfa numarası verilmesi ve çıkmış soruların kopyalanmaması isteniyor. Bu şartlar hem halüsinasyonu hem telif sorununu engelliyor.
- **Öğretici çözüm:** Yalnızca doğru şıkkın değil, en güçlü çeldiricinin de neden yanlış olduğunun açıklanması isteniyor.
- **Öz kontrol:** Şık ve bölüm sayımı, modelin kendi koyduğu kurallara uyup uymadığını hızlıca görmeyi sağlıyor.

### Çıktı ve v1–v2 Karşılaştırma Özeti

- **v1 Özeti:** Şık sayısı, ünite dağılımı ve çözümler standart AÖF sınav formatına uymadı.
- **v2 Özeti (Claude & Gemini):** Claude (Claude Code), gerçek sınav formatına ve 5 dönemlik bölüm dağılımına (B1–4: 1'er, B5–8: 4'er) uygun 20 soruluk, 5 şıklı (A–E, her şık 4 kez doğru), cevap anahtarlı ve sayfa teyitli özgün deneme testi üretti. Gemini (Antigravity) denetiminde 20 sorunun tamamında cevap anahtarı–çözüm–şık uyumu doğrulandı; 3. sorudaki olumsuz kök (`**taşımaz**`) vurgusu ve Dağılım Kontrolü sınıflandırması (7 olumsuz, 5 boşluk doldurma, 8 tanımdan kavrama) düzeltildi. Tam test [ciktilar/cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md) dosyasındadır.

### Ekran Görüntüsü

Üretim kanıtı: Aşama 2 — Claude Code ([prompt2.png](./ekran-goruntuleri/prompt2.png)). Aşağıdaki görsel ise tüm çıktıların (deneme testi dâhil) bağımsız olarak denetlendiği Aşama 3 (Antigravity / Gemini) doğrulama oturumunu belgelemektedir:

![Aşama 3: Çıktı Doğrulama Denetimi ve Araç Karşılaştırması (Antigravity / Gemini)](ekran-goruntuleri/prompt3.png)
