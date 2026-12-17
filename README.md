# Yapay Zekâ ile Kişiselleştirilmiş Ders Çalışma Planı

Bu çalışma, Anadolu Üniversitesi Açıköğretim Sistemi **İşletme** programındaki güz dönemi dersleri için yapay zekâ destekli, kişiselleştirilmiş ve doğrulanmış bir çalışma planı hazırlama ödevidir.

## Ders Bilgisi

| Bilgi | Ayrıntı |
| --- | --- |
| Kurum | Anadolu Üniversitesi Açıköğretim Sistemi |
| Program / Dönem | İşletme · Güz dönemi |
| Dersler | İşletme İlkeleri · Genel Muhasebe I · İktisada Giriş I · Hukukun Temel Kavramları · Pazarlama İlkeleri |
| Sorumlu üniteler | Her derste 1–8. üniteler (toplam 40 ünite) |
| Sınav formatı | Dönem sonu sınavı · ders başına 20 çoktan seçmeli soru · 5 şık (A–E) |
| Çıkmış soru arşivi | Her ders için 5 dönem (2022 Güz – 2025-2026 Güz) ve cevap anahtarları; ders başına 100 benzersiz soru |
| Ayrıntılı çalışma dersi | İşletme İlkeleri (Prompt 2, 3, 4 ve 5) |

## Problem Tanımı

Beş dersin 40 ünitesinden aynı dönemde sorumlu olan bir öğrencinin önünde üç sorun vardır:

1. **Zamanı derslere ve ünitelere nasıl dağıtacağını** bilmemesi
2. Hangi konuların sınavda daha sık sorulduğunu **veriye dayalı olarak** görememesi
3. Kitaba uygun, sınav formatında **özet ve deneme sorusu** bulmakta zorlanması

Yapay zekâ araçları bu konularda hızlı içerik üretebilir. Ancak bağlam verilmediğinde genel, kaynakla uyumsuz ya da uydurma (halüsinasyonlu) içerik üretme riskleri vardır.

## Çözüm Amacı

- Gerçek ders materyallerine dayanan ve kademeli olarak iyileştirilmiş (v1 → v2) **5 prompt** tasarlamak
- Bu promptları **iki farklı yapay zekâ aracında** aynı koşullarda çalıştırıp çıktıları karşılaştırmak
- Çıktıları **ders kitabı ve cevap anahtarlarıyla doğrulamak**; yalnızca doğrulanmış içerikten nihai çalışma ürünleri oluşturmak
- Yapay zekânın avantajlarını ve sınırlılıklarını eleştirel bir bakışla değerlendirmek

## Kullanılan Araçlar

| Araç | Kullanım amacı | Model / sürüm |
| --- | --- | --- |
| **Claude** (Anthropic) | v1 ve v2 promptlarının çalıştırılması, nihai doğrulanmış çıktılar | Claude Opus 5.5 (Claude Code) |
| **Gemini** (Google) | v2 promptlarının çalıştırılması, karşılaştırma | Gemini (Web Arayüzü) |

## Çalışma Aşamaları (5 Prompt)

1. Kişiselleştirilmiş Ders Çalışma Takvimi (5 ders, 40 ünite)
2. Çıkmış Soru Analizi ve Konu Önceliklendirme
3. Sınav Odaklı Ünite Özeti ve Kavram Tablosu
4. Zor İşletme Kavramlarının Günlük Örneklerle Anlatımı
5. Çıkmış Soru Formatına Uygun Çözümlü Özgün Deneme Testi

## Klasör ve Dosya Rehberi

| Dosya / Klasör | Açıklama |
| --- | --- |
| [promptlar.md](./promptlar.md) | 5 aşamanın v1 ve v2 promptları, iyileştirme gerekçeleri, çıktılar ve ekran görüntüleri |
| [karsilastirma.md](./karsilastirma.md) | Claude ve Gemini karşılaştırma tabloları, doğruluk kontrolü ve hata tespiti |
| [sonuc.md](./sonuc.md) | Karşılaşılan sorunlar, avantajlar, sınırlılıklar ve etik değerlendirme |
| [ekran-goruntuleri/](./ekran-goruntuleri/) | Test ekran görüntüleri (`promptN-v1-arac.png`, `promptN-v2-claude.png`, `promptN-v2-gemini.png`) |
| [ciktilar/](./ciktilar/) | Doğrulanmış nihai ürünler |
| ↳ [calisma-plani.md](./ciktilar/calisma-plani.md) | Kişiselleştirilmiş çalışma takvimi |
| ↳ [unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md) | İşletme İlkeleri bölüm özetleri ve kavram tabloları |
| ↳ [cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md) | 20 soruluk çözümlü özgün deneme testi |

> `kaynaklar/` klasörü (ders kitapları ve çıkmış sorular) yalnızca yerel bilgisayarda tutulur ve `.gitignore` ile repodan hariç tutulmuştur.

## Gizlilik ve Etik Notu

- **Telif hakkı:** Ders kitapları ve çıkmış sınav soruları Anadolu Üniversitesi'ne aittir. Bu materyaller repoya eklenmez ve bu repoda kitaplardan uzun alıntı yer almaz. Promptlarda ve çıktılarda tanımların kendi cümlelerle ifade edilmesi ve sayfa numarasıyla kaynak gösterilmesi istenmiştir.
- **Kişisel veri:** Promptlara yalnızca çalışma planı için gerekli bilgiler (sınav tarihi, günlük çalışma süresi gibi) girilir. Ad, öğrenci numarası ve iletişim bilgisi gibi kişisel veriler yapay zekâ araçlarıyla paylaşılmaz. API anahtarları ve `.env` dosyaları repoya eklenmez.
- **Dürüstlük:** Bu repodaki tüm yapay zekâ çıktıları, temiz sohbetlerde gerçekten çalıştırılan testlerden alınmıştır ve ekran görüntüleriyle belgelenmiştir. Hiçbir çıktı uydurulmamış ya da elle "iyileştirilmemiştir". Düzeltmeler ayrıca belirtilmiştir.
- **Doğrulama:** Yapay zekâ çıktıları tek başına güvenilir kabul edilmez. Nihai ürünlere yalnızca ders kitabı ve cevap anahtarıyla doğrulanan bilgiler alınır.
- **Akademik kullanım:** Yapay zekâ bir çalışma yardımcısı olarak kullanılmıştır. Ders kitabını okumanın ve kişisel öğrenme çabasının yerine geçmez.
