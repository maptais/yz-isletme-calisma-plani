# Yapay Zekâ ile Kişiselleştirilmiş Ders Çalışma Planı

Bu repo, Anadolu Üniversitesi Açıköğretim Sistemi **İşletme** programının güz dönemi dersleri için yapay zekâ desteğiyle çalışma planı ve sınava hazırlık materyali oluşturma ödevidir. Ödevin amacı yalnızca içerik üretmek değildir; prompt tasarımının çıktıya etkisini göstermek ve yapay zekâ çıktılarını eleştirel biçimde denetlemektir.

## Ders Bilgisi

| Bilgi | Ayrıntı |
| --- | --- |
| Kurum | Anadolu Üniversitesi Açıköğretim Sistemi |
| Program / Dönem | İşletme · Güz dönemi |
| Dersler | İşletme İlkeleri · Genel Muhasebe I · İktisada Giriş I · Hukukun Temel Kavramları · Pazarlama İlkeleri |
| Sorumlu üniteler | Her derste 1–8. üniteler (toplam 40 ünite) |
| Sınav formatı | Dönem sonu sınavı · ders başına 20 çoktan seçmeli soru · 5 şık (A–E) |
| Çıkmış soru arşivi | Her ders için 5 dönem (2022 Güz – 2025-2026 Güz) ve cevap anahtarları |
| Pilot ders | İşletme İlkeleri |

## Problem Tanımı

Beş dersin 40 ünitesinden aynı dönemde sorumlu olan bir öğrencinin önünde üç sorun vardır:

1. **Zamanı derslere ve ünitelere nasıl dağıtacağını** bilmemesi
2. Hangi konuların sınavda daha sık sorulduğunu **veriye dayalı olarak** görememesi
3. Kitaba uygun, sınav formatında **özet ve deneme sorusu** bulmakta zorlanması

Yapay zekâ araçları bu konularda hızlı içerik üretebilir. Ancak bağlam verilmediğinde genel, kaynakla uyumsuz ya da uydurma (halüsinasyonlu) içerik üretme riski taşırlar.

## Amaç

- Gerçek ders materyallerine dayanan **5 prompt** tasarlamak ve bunları belirsiz ilk hâlinden (v1) yapılandırılmış hâline (v2) geliştirmek
- Üretim ve denetim rollerini **iki farklı yapay zekâ aracına** vermek, ayrıca aynı promptu iki araçta da çalıştırarak güçlü ve zayıf yönlerini karşılaştırmak
- Çıktıları kaynaklara ve tutarlılık kurallarına göre kontrol etmek, bulunan hataları açıkça kaydetmek
- Yapay zekânın avantajlarını ve sınırlılıklarını eleştirel bir bakışla değerlendirmek

## Kapsam

| Katman | Dersler | Ürün |
| --- | --- | --- |
| Genel plan | 5 dersin tamamı (40 ünite) | 36 günlük çalışma takvimi ve haftalık kontrol listesi |
| Pilot ders | İşletme İlkeleri (8 bölüm) | Çıkmış soru analizi, ünite özetleri, kavram tabloları ve 20 soruluk çözümlü deneme testi |

Diğer dört ders için ünite özeti veya deneme testi hazırlanmamıştır. Aynı promptlar, ders ve ünite bilgileri değiştirilerek bu derslere de uygulanabilir.

## Kullanılan Araçlar

| Araç | Projedeki rolü | Çalıştığı kaynak |
| --- | --- | --- |
| **Claude Code** (Anthropic, Claude Opus 5.5) | Birincil üretim: v1 ve v2 promptlarının çalıştırılması, çıktı dosyalarının oluşturulması ve kaynakla ilk karşılaştırma; birebir aynı prompt deneyi | Üretimde yerel ders kitabı ve çıkmış soru PDF'leri; deneyde PDF yok |
| **Gemini / Antigravity** (Google) | İkinci denetim: çıktılarda hesap, biçim ve tutarlılık kontrolü ile düzeltmeler; birebir aynı prompt deneyi | Denetimde yalnızca repodaki Markdown dosyaları; deneyde PDF yok |

## Çalışma Aşamaları (5 Prompt)

1. Kişiselleştirilmiş Ders Çalışma Takvimi (5 ders, 40 ünite)
2. Çıkmış Soru Analizi ve Konu Önceliklendirme (İşletme İlkeleri)
3. Sınav Odaklı Ünite Özeti ve Kavram Tablosu (İşletme İlkeleri)
4. Zor İşletme Kavramlarının Günlük Örneklerle Anlatımı (İşletme İlkeleri)
5. Çıkmış Soru Formatına Uygun Çözümlü Özgün Deneme Testi (İşletme İlkeleri)

## Klasör ve Dosya Rehberi

| Dosya / Klasör | Açıklama |
| --- | --- |
| [promptlar.md](./promptlar.md) | 5 aşamanın v1 ve v2 promptları, iyileştirme gerekçeleri ve çıktı özetleri |
| [karsilastirma.md](./karsilastirma.md) | Claude Code ve Gemini / Antigravity karşılaştırması, birebir aynı prompt deneyi (Prompt 4 v2 uyarlaması), denetim bulguları ve yapılan düzeltmeler |
| [sonuc.md](./sonuc.md) | Karşılaşılan sorunlar, avantajlar, sınırlılıklar ve etik değerlendirme |
| [ciktilar/calisma-plani.md](./ciktilar/calisma-plani.md) | 5 ders için çalışma takvimi |
| [ciktilar/unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md) | İşletme İlkeleri konu öncelikleri, bölüm özetleri ve kavram tabloları |
| [ciktilar/cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md) | İşletme İlkeleri için 20 soruluk çözümlü özgün deneme testi |
| [ekran-goruntuleri/](./ekran-goruntuleri/) | Projenin 5 çalışma aşamasına ait süreç ekran görüntüleri ve birebir prompt deneyinin iki görseli |

## Süreç Ekran Görüntüleri

Aşağıdaki 5 ekran görüntüsü, bu ödevin uçtan uca kurulum, üretim, doğrulama, değerlendirme ve son denetim aşamalarını belgelemektedir:

1. **Aşama 1 — Repo Yapılandırması ve `.gitignore` Kurulumu (Antigravity / Gemini)**
   ![Aşama 1: Repo Yapılandırması ve .gitignore Kurulumu (Antigravity / Gemini)](ekran-goruntuleri/prompt1.png)

2. **Aşama 2 — Yerel Materyal Analizi, 5 Prompt Tasarımı ve Çıktı Üretimi (Claude Code)**
   ![Aşama 2: Yerel Materyal Analizi, 5 Prompt Tasarımı ve Çıktı Üretimi (Claude Code)](ekran-goruntuleri/prompt2.png)

3. **Aşama 3 — Çıktı Doğrulama Denetimi ve Araç Karşılaştırması (Antigravity / Gemini)**
   ![Aşama 3: Çıktı Doğrulama Denetimi ve Araç Karşılaştırması (Antigravity / Gemini)](ekran-goruntuleri/prompt3.png)

4. **Aşama 4 — Sonuç Değerlendirmesi ve README Finalizasyonu (Claude Code)**
   ![Aşama 4: Sonuç Değerlendirmesi ve README Finalizasyonu (Claude Code)](ekran-goruntuleri/prompt4.png)

5. **Aşama 5 — Ekran Görüntülerinin Bağlanması ve Yayın Öncesi Son Denetim (Antigravity / Gemini)**
   ![Aşama 5: Ekran Görüntülerinin Bağlanması ve Yayın Öncesi Son Denetim (Antigravity / Gemini)](ekran-goruntuleri/prompt5.png)

## Gizlilik ve Etik Notu

- **Telif hakkı:** Ders kitapları ve çıkmış sınav soruları Anadolu Üniversitesi'ne aittir. Bu materyallerin bulunduğu `kaynaklar/` klasörü (yaklaşık 66 MB) **`.gitignore` ile bilinçli olarak repo dışında tutulmuştur** ve yalnızca yerel bilgisayarda yer alır. Repoda kitaplardan uzun alıntı yoktur; tanımlar yeniden ifade edilmiş ve sayfa numarasıyla kaynak gösterilmiştir.
- **Kişisel veri:** Promptlarda ad, öğrenci numarası ve iletişim bilgisi gibi kişisel veriler kullanılmamıştır. API anahtarları ve `.env` dosyaları da `.gitignore` kapsamındadır.
- **Şeffaflık:** İçeriğin hangi araçla üretildiği çıktı dosyalarında belirtilmiştir. İkinci denetimde bulunan hatalar ve düzeltmeler [karsilastirma.md](./karsilastirma.md) dosyasında listelenmiştir.
- **Doğrulama:** Yapay zekâ çıktıları tek başına güvenilir kabul edilmez. Kitapla karşılaştırma Claude Code aşamasında yapılmış, Gemini / Antigravity denetiminde PDF'ler yeniden açılmamıştır. Materyaller kullanılırken son başvuru kaynağı ders kitabıdır.
- **Akademik kullanım:** Yapay zekâ bir çalışma yardımcısı olarak kullanılmıştır. Ders kitabını okumanın ve kişisel öğrenme çabasının yerine geçmez.
