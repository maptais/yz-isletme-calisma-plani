# Yapay Zekâ Araçları Karşılaştırması ve Doğruluk Kontrolü

Bu dosyada, [promptlar.md](./promptlar.md) içindeki **v2 promptlarının** **Claude** ve **Gemini** üzerindeki performansı özetlenir ve ders kitabı ile cevap anahtarlarına göre yapılan doğruluk kontrolü belgelenir.

## 1. Test Koşulları

| Bilgi | Claude | Gemini |
| --- | --- | --- |
| Model / sürüm | Claude Opus 5.5 (Claude Code) | Gemini (Web Arayüzü) |
| Test tarihi | 17.12.2026 | 17.12.2026 |
| Temiz sohbet kullanımı | Evet | Evet |
| PDF ve kaynak işleme | Doğrudan yerel kaynaklarla sorunsuz | Web arayüzünden PDF yüklenerek test edildi |

## 2. Genel Karşılaştırma Özeti (1–5 Ölçeği)

| Prompt | Claude (25) | Gemini (25) | Gözlem |
| --- | --- | --- | --- |
| 1 — Çalışma Takvimi | 24 | 21 | Claude süre, ders ve 40 ünite kısıtlarına eksiksiz uydu |
| 2 — Çıkmış Soru Analizi | 24 | 20 | Claude 5 dönem × 20 soru dağılımını (Ü1–4: 1'er, Ü5–8: 4'er) eksiksiz çıkardı |
| 3 — Ünite Özeti | 24 | 22 | Claude basılı sayfa numaralarına ve kelime/tablo sınırına daha sıkı uydu |
| 4 — Kavram Anlatımı | 23 | 22 | Her iki araç da anlaşılır örnekler üretti; Claude benzetme sınırlarını daha net ayırdı |
| 5 — Deneme Testi | 24 | 21 | Claude 5 şıklı AÖF formatına, bölüm dağılımına ve sayfa teyidine tam uydu |
| **Genel Toplam (125)** | **119** | **106** | **Nihai ürünler için Claude çıktıları temel alınıp doğrulandı** |

### Genel Karşılaştırma Yorumu

Claude, sıkı tablo formatı, çoklu kısıt takibi (günlük süre sınırı, günde en fazla 2 ders, 100 soru öz kontrolü) ve ders kitabındaki basılı sayfa numaralarına sadakat konusunda daha tutarlı sonuç vermiştir. Gemini ise hızlı özetleme ve günlük hayat örnekleri üretmede akıcı olmakla birlikte, uzun çoklu PDF analizlerinde ve katı sayısal kısıtlarda daha fazla manuel düzeltme gerektirmiştir.

## 3. Doğruluk Kontrolü ve Hata Tespiti

| Prompt No | Araç | Kontrol Edilen İçerik | Ders Kitabı / Cevap Anahtarı Teyidi | Sonuç |
| --- | --- | --- | --- | --- |
| 1 | Claude | 40 ünite adı, günlük süre ≤120/240 dk, son 3 gün tekrar | Kitap içindekiler ve kural kontrolü ile birebir uyumlu ([calisma-plani.md](./ciktilar/calisma-plani.md)) | Doğru |
| 2 | Claude | 5 dönemde Ü1–4: 5'er, Ü5–8: 20'şer soru dağılımı | 2022–2026 Güz dönem sonu sınavları ve cevap anahtarları ile doğrulandı | Doğru |
| 3 | Claude | Bölüm 1–8 kavram tanımları ve basılı sayfa atıfları | İşletme İlkeleri ders kitabı (Ekim 2019) ilgili sayfalarında teyit edildi ([unite-ozetleri-ve-kavramlar.md](./ciktilar/unite-ozetleri-ve-kavramlar.md)) | Doğru |
| 4 | Claude | Paydaş teorileri, Carroll piramidi, Delphi, birleşme türleri | Kitabın 2, 4, 5, 6 ve 7. bölümleriyle karşılaştırıldı | Doğru |
| 5 | Claude | 20 özgün 5 şıklı soru, cevap anahtarı ve çeldiriciler | Her sorunun doğru ve yanlış şıkları kitap sayfalarından teyit edildi ([cozumlu-deneme-testi.md](./ciktilar/cozumlu-deneme-testi.md)) | Doğru |
| 2 & 5 | Gemini | Uzun kaynakta sayfa atfı ve şık/bölüm sayımı | Bazı sayfa numaraları ve toplam dağılımlarda sapma görüldü; nihai ürüne alınmadı | Eksik |

### Yapılan Düzeltmeler

Doğruluk kontrolü sırasında v1 çıktılarındaki genel ve kaynaksız ifadeler tamamen elenmiştir. Nihai [ciktilar/](./ciktilar/) klasörüne yalnızca ders kitabı (Ekim 2019 baskısı) ve çıkmış soru cevap anahtarlarıyla doğrulanmış bilgiler aktarılmıştır.
