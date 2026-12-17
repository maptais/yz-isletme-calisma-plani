# Kişiselleştirilmiş Ders Çalışma Planı

> **Kaynak çıktı:** Prompt 1 v2, Claude (Opus 5.5, Claude Code ortamı, 17.12.2026). İkinci araç (Gemini / Antigravity) ile doğruluk ve tutarlılık denetimi tamamlanmıştır (bkz. [karsilastirma.md](../karsilastirma.md)).
>
> **Doğrulama:** 40 ünite adı ders kitaplarının ünite başlıklarıyla birebir karşılaştırıldı. Günlük süre, "günde en fazla 2 ders", "son 3 gün yalnızca tekrar ve çıkmış soru" ve "her ünite bir kez okunur, bir kez tekrar edilir" kuralları betikle tek tek kontrol edildi; hata bulunmadı.

## 1. Kişisel Bilgiler ve Varsayımlar

Plan, aşağıdaki **varsayımlarla** hazırlanmıştır. Gerçek bilgiler farklıysa plan bunlara göre kaydırılmalıdır.

| Bilgi | Plandaki değer | Dayanak |
| --- | --- | --- |
| Başlangıç tarihi | 18.12.2026 (Cuma) | Planın hazırlandığı günün ertesi |
| Sınav tarihi | 23.01.2027 (Cumartesi) | **Varsayım.** Gerçek tarih Açıköğretim sınav takviminden kontrol edilmeli |
| Hafta içi süre | 120 dk/gün (100 dk çalışma + molalar) | Prompttaki örnek değer |
| Hafta sonu süre | 240 dk/gün (200 dk çalışma + molalar) | Prompttaki örnek değer |
| Zorlanılan dersler | Genel Muhasebe I, İktisada Giriş I | Prompttaki örnek değer |
| Çalışılamayacak gün | Yok (1 Ocak dâhil) | Varsayım |
| Oturum düzeni | 25 dakikalık bloklar, aralarda 5–10 dk mola | Prompt kısıtı |

**Planlama kuralları:**

- **Okuma süreleri:** 30 sayfa ve üzeri üniteler 75 dk, diğer üniteler 50 dk okuma alır.
- **Alıştırma:** Genel Muhasebe I ve İktisada Giriş I'e 6'şar alıştırma bloğu eklenmiştir. Bu iki ders diğer derslerden ortalama %30–39 daha fazla süre alır.
- **Tekrar:** Her ders için 4 tekrar oturumu (Ü1–2, Ü3–4, Ü5–6, Ü7–8) vardır.
- **Çıkmış sorular:** Her dersin 5 dönemlik çıkmış sınavı ayrı birer oturumda çözülür ve yanlışlar analiz edilir (toplam 25 sınav).
- **İşletme İlkeleri notu:** Çıkmış soru analizine göre (bkz. [promptlar.md](../promptlar.md), Prompt 2) bu derste son 5 dönemin her birinde 5–8. bölümlerden 4'er, 1–4. bölümlerden 1'er soru gelmiştir. Tekrar oturumlarında 5–8. bölümlere öncelik verilmelidir.

## 2. Genel Dağılım

| Ders | Ünite sayısı | Toplam planlanan süre (saat) | Oran (%) |
| --- | --- | --- | --- |
| İşletme İlkeleri | 8 | 13.3 | 17.4 |
| Genel Muhasebe I | 8 | 18.8 | 24.5 |
| İktisada Giriş I | 8 | 17.5 | 22.8 |
| Hukukun Temel Kavramları | 8 | 13.8 | 17.9 |
| Pazarlama İlkeleri | 8 | 13.3 | 17.4 |
| **Toplam** | **40** | **76.7** | **100** |

## 3. Günlük Takvim

Süreler yalnızca çalışma süresidir; oturumlar 25 dakikalık bloklardan oluşur ve aralarında 5–10 dakikalık mola vardır. Hafta içi 100 dk çalışma + molalar ≤ 120 dk; hafta sonu 200 dk çalışma + molalar ≤ 240 dk.

| Tarih | Gün | Ders | Ünite (No + Ad) | Görev Türü | Süre (dk) | Gün Toplamı (dk) |
| --- | --- | --- | --- | --- | --- | --- |
| 18.12.2026 | Cuma | Genel Muhasebe I | 1 – İşletmenin Dili: Muhasebe | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | İktisada Giriş I | 1 – İktisadı Neden Öğrenmeliyiz? | Okuma + Özet Çıkarma | 50 |  |
| 19.12.2026 | Cumartesi | İktisada Giriş I | 2 – Kıtlık, Tercih ve Fayda | Okuma + Özet Çıkarma | 50 | 200 |
|  |  | İktisada Giriş I | 3 – Arz ve Talep | Okuma + Özet Çıkarma | 50 |  |
|  |  | Pazarlama İlkeleri | 1 – Pazarlamada Temel Kavramlar | Okuma + Özet Çıkarma | 50 |  |
|  |  | Pazarlama İlkeleri | 2 – Pazarlama Çevresi ve Pazar Fırsatlarının Analizi | Okuma + Özet Çıkarma | 50 |  |
| 20.12.2026 | Pazar | İktisada Giriş I | 3 – Arz ve Talep | Alıştırma | 50 | 200 |
|  |  | İktisada Giriş I | 4 – Esneklik | Okuma + Özet Çıkarma | 50 |  |
|  |  | Hukukun Temel Kavramları | 1 – Sosyal Düzen Kuralları ve Hukuk | Okuma + Özet Çıkarma | 50 |  |
|  |  | Hukukun Temel Kavramları | 2 – Hukukun Kaynakları ve Uygulanması | Okuma + Özet Çıkarma | 50 |  |
| 21.12.2026 | Pazartesi | İktisada Giriş I | 4 – Esneklik | Alıştırma | 50 | 100 |
|  |  | İktisada Giriş I | 5 – Arz ve Talep Uygulamaları | Okuma + Özet Çıkarma | 50 |  |
| 22.12.2026 | Salı | Pazarlama İlkeleri | 3 – Tüketici Davranışlarının Analizi | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | Pazarlama İlkeleri | 4 – Pazarlama Bilgi Sistemi ve Pazarlama Araştırması | Okuma + Özet Çıkarma | 50 |  |
| 23.12.2026 | Çarşamba | Genel Muhasebe I | 2 – Finansal Tablolar | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | Hukukun Temel Kavramları | 3 – Hukuk Sistemleri ve Türk Hukuk Tarihi | Okuma + Özet Çıkarma | 50 |  |
| 24.12.2026 | Perşembe | İktisada Giriş I | 5 – Arz ve Talep Uygulamaları | Alıştırma | 50 | 100 |
|  |  | İktisada Giriş I | 6 – Üretim ve Maliyetler | Okuma + Özet Çıkarma | 50 |  |
| 25.12.2026 | Cuma | Hukukun Temel Kavramları | 4 – Yargı Örgütü | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | Hukukun Temel Kavramları | 5 – Hukuki İlişkiler ve Haklar | Okuma + Özet Çıkarma | 50 |  |
| 26.12.2026 | Cumartesi | Genel Muhasebe I | 3 – Hesap | Okuma + Özet Çıkarma | 75 | 200 |
|  |  | İşletme İlkeleri | 1 – İşletme ve İşletmecilik ile İlgili Kavramlar | Okuma + Özet Çıkarma | 75 |  |
|  |  | İşletme İlkeleri | 2 – İşletme ve Çevresi | Okuma + Özet Çıkarma | 50 |  |
| 27.12.2026 | Pazar | İşletme İlkeleri | 3 – İşletmelerin Sınıflandırılması ve Türleri | Okuma + Özet Çıkarma | 50 | 200 |
|  |  | İşletme İlkeleri | 4 – Sosyal Sorumluluk ve İş Ahlakı | Okuma + Özet Çıkarma | 50 |  |
|  |  | İktisada Giriş I | 6 – Üretim ve Maliyetler | Alıştırma | 50 |  |
|  |  | İktisada Giriş I | 7 – Tam Rekabet Piyasası | Okuma + Özet Çıkarma | 50 |  |
| 28.12.2026 | Pazartesi | İşletme İlkeleri | 5 – İşletmelerin Kuruluşu | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | İşletme İlkeleri | 6 – İşletmelerin Büyümesi | Okuma + Özet Çıkarma | 50 |  |
| 29.12.2026 | Salı | İktisada Giriş I | 7 – Tam Rekabet Piyasası | Alıştırma | 50 | 100 |
|  |  | İktisada Giriş I | 8 – Eksik Rekabet Piyasaları | Okuma + Özet Çıkarma | 50 |  |
| 30.12.2026 | Çarşamba | İktisada Giriş I | 8 – Eksik Rekabet Piyasaları | Alıştırma | 50 | 100 |
|  |  | İktisada Giriş I | 1–2 | Tekrar | 25 |  |
|  |  | İktisada Giriş I | 3–4 | Tekrar | 25 |  |
| 31.12.2026 | Perşembe | Genel Muhasebe I | 3 – Hesap | Alıştırma | 75 | 100 |
|  |  | İktisada Giriş I | 5–6 | Tekrar | 25 |  |
| 01.01.2027 | Cuma | Genel Muhasebe I | 4 – Muhasebe Süreci | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | Genel Muhasebe I | 4 – Muhasebe Süreci | Alıştırma | 50 |  |
| 02.01.2027 | Cumartesi | Pazarlama İlkeleri | 5 – Pazar Bölümlendirme, Hedef Pazar Belirleme ve Konumlandırma | Okuma + Özet Çıkarma | 50 | 200 |
|  |  | Pazarlama İlkeleri | 6 – Pazarlama Karması ve Pazarlama Kararları | Okuma + Özet Çıkarma | 75 |  |
|  |  | Hukukun Temel Kavramları | 6 – Hakkın Kazanılması, Kaybedilmesi, Kullanılması ve Korunması | Okuma + Özet Çıkarma | 75 |  |
| 03.01.2027 | Pazar | Hukukun Temel Kavramları | 7 – Özel Hukukun Dalları | Okuma + Özet Çıkarma | 75 | 200 |
|  |  | Pazarlama İlkeleri | 7 – Pazarlama Stratejileri | Okuma + Özet Çıkarma | 75 |  |
|  |  | Pazarlama İlkeleri | 8 – Pazarlama Çabalarının Denetimi | Okuma + Özet Çıkarma | 50 |  |
| 04.01.2027 | Pazartesi | Genel Muhasebe I | 5 – Hazır Değerler | Okuma + Özet Çıkarma | 50 | 100 |
|  |  | Pazarlama İlkeleri | 1–2 | Tekrar | 25 |  |
|  |  | Pazarlama İlkeleri | 3–4 | Tekrar | 25 |  |
| 05.01.2027 | Salı | Genel Muhasebe I | 5 – Hazır Değerler | Alıştırma | 50 | 100 |
|  |  | Genel Muhasebe I | 6 – Alacaklar | Okuma + Özet Çıkarma | 50 |  |
| 06.01.2027 | Çarşamba | Genel Muhasebe I | 6 – Alacaklar | Alıştırma | 50 | 100 |
|  |  | Genel Muhasebe I | 7 – Finansal Varlıklar: Menkul Kıymetler | Okuma + Özet Çıkarma | 50 |  |
| 07.01.2027 | Perşembe | Hukukun Temel Kavramları | 8 – Kamu Hukukunun Dalları | Okuma + Özet Çıkarma | 75 | 100 |
|  |  | Hukukun Temel Kavramları | 1–2 | Tekrar | 25 |  |
| 08.01.2027 | Cuma | Genel Muhasebe I | 7 – Finansal Varlıklar: Menkul Kıymetler | Alıştırma | 50 | 100 |
|  |  | Hukukun Temel Kavramları | 3–4 | Tekrar | 25 |  |
|  |  | Hukukun Temel Kavramları | 5–6 | Tekrar | 25 |  |
| 09.01.2027 | Cumartesi | İşletme İlkeleri | 7 – Küresel Çevrede İşletmecilik ve Rekabet | Okuma + Özet Çıkarma | 75 | 200 |
|  |  | İşletme İlkeleri | 8 – İşletme Fonksiyonları | Okuma + Özet Çıkarma | 50 |  |
|  |  | Genel Muhasebe I | 8 – Stoklar | Okuma + Özet Çıkarma | 75 |  |
| 10.01.2027 | Pazar | Genel Muhasebe I | 8 – Stoklar | Alıştırma | 50 | 200 |
|  |  | Genel Muhasebe I | 1–2 | Tekrar | 25 |  |
|  |  | Genel Muhasebe I | 3–4 | Tekrar | 25 |  |
|  |  | İşletme İlkeleri | 1–2 | Tekrar | 25 |  |
|  |  | İşletme İlkeleri | 3–4 | Tekrar | 25 |  |
|  |  | İşletme İlkeleri | 5–6 | Tekrar | 25 |  |
|  |  | İşletme İlkeleri | 7–8 | Tekrar | 25 |  |
| 11.01.2027 | Pazartesi | Genel Muhasebe I | 5–6 | Tekrar | 25 | 100 |
|  |  | Genel Muhasebe I | 7–8 | Tekrar | 25 |  |
|  |  | Genel Muhasebe I | 1–8 (2022 Güz sınavı) | Çıkmış Soru | 50 |  |
| 12.01.2027 | Salı | İşletme İlkeleri | 1–8 (2022 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | İşletme İlkeleri | 1–8 (2023 Güz sınavı) | Çıkmış Soru | 50 |  |
| 13.01.2027 | Çarşamba | Pazarlama İlkeleri | 5–6 | Tekrar | 25 | 100 |
|  |  | Hukukun Temel Kavramları | 7–8 | Tekrar | 25 |  |
|  |  | Hukukun Temel Kavramları | 1–8 (2022 Güz sınavı) | Çıkmış Soru | 50 |  |
| 14.01.2027 | Perşembe | İktisada Giriş I | 7–8 | Tekrar | 25 | 100 |
|  |  | Pazarlama İlkeleri | 7–8 | Tekrar | 25 |  |
|  |  | Pazarlama İlkeleri | 1–8 (2022 Güz sınavı) | Çıkmış Soru | 50 |  |
| 15.01.2027 | Cuma | İktisada Giriş I | 1–8 (2022 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | İktisada Giriş I | 1–8 (2023 Güz sınavı) | Çıkmış Soru | 50 |  |
| 16.01.2027 | Cumartesi | Genel Muhasebe I | 1–8 (2023 Güz sınavı) | Çıkmış Soru | 50 | 200 |
|  |  | Genel Muhasebe I | 1–8 (2023-2024 Güz sınavı) | Çıkmış Soru | 50 |  |
|  |  | İşletme İlkeleri | 1–8 (2023-2024 Güz sınavı) | Çıkmış Soru | 50 |  |
|  |  | İşletme İlkeleri | 1–8 (2024-2025 Güz sınavı) | Çıkmış Soru | 50 |  |
| 17.01.2027 | Pazar | Hukukun Temel Kavramları | 1–8 (2023 Güz sınavı) | Çıkmış Soru | 50 | 200 |
|  |  | Hukukun Temel Kavramları | 1–8 (2023-2024 Güz sınavı) | Çıkmış Soru | 50 |  |
|  |  | Pazarlama İlkeleri | 1–8 (2023 Güz sınavı) | Çıkmış Soru | 50 |  |
|  |  | Pazarlama İlkeleri | 1–8 (2023-2024 Güz sınavı) | Çıkmış Soru | 50 |  |
| 18.01.2027 | Pazartesi | Pazarlama İlkeleri | 1–8 (2024-2025 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | Pazarlama İlkeleri | 1–8 (2025-2026 Güz sınavı) | Çıkmış Soru | 50 |  |
| 19.01.2027 | Salı | İktisada Giriş I | 1–8 (2023-2024 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | Hukukun Temel Kavramları | 1–8 (2024-2025 Güz sınavı) | Çıkmış Soru | 50 |  |
| 20.01.2027 | Çarşamba | Genel Muhasebe I | 1–8 (2024-2025 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | Genel Muhasebe I | 1–8 (2025-2026 Güz sınavı) | Çıkmış Soru | 50 |  |
| 21.01.2027 | Perşembe | İktisada Giriş I | 1–8 (2024-2025 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | Hukukun Temel Kavramları | 1–8 (2025-2026 Güz sınavı) | Çıkmış Soru | 50 |  |
| 22.01.2027 | Cuma | İşletme İlkeleri | 1–8 (2025-2026 Güz sınavı) | Çıkmış Soru | 50 | 100 |
|  |  | İktisada Giriş I | 1–8 (2025-2026 Güz sınavı) | Çıkmış Soru | 50 |  |

## 4. Haftalık Kontrol Listesi

**1. Hafta (18–20 Aralık)**

- [ ] Genel Muhasebe I: ünite okuma + özet (Ünite 1)
- [ ] İktisada Giriş I: ünite okuma + özet (Ünite 1, 2, 3, 4)
- [ ] Pazarlama İlkeleri: ünite okuma + özet (Ünite 1, 2)
- [ ] İktisada Giriş I: alıştırma (Ünite 3)
- [ ] Hukukun Temel Kavramları: ünite okuma + özet (Ünite 1, 2)

**2. Hafta (21–27 Aralık)**

- [ ] İktisada Giriş I: alıştırma (Ünite 4, 5, 6)
- [ ] İktisada Giriş I: ünite okuma + özet (Ünite 5, 6, 7)
- [ ] Pazarlama İlkeleri: ünite okuma + özet (Ünite 3, 4)
- [ ] Genel Muhasebe I: ünite okuma + özet (Ünite 2, 3)
- [ ] Hukukun Temel Kavramları: ünite okuma + özet (Ünite 3, 4, 5)
- [ ] İşletme İlkeleri: ünite okuma + özet (Ünite 1, 2, 3, 4)

**3. Hafta (28 Aralık – 3 Ocak)**

- [ ] İşletme İlkeleri: ünite okuma + özet (Ünite 5, 6)
- [ ] İktisada Giriş I: alıştırma (Ünite 7, 8)
- [ ] İktisada Giriş I: ünite okuma + özet (Ünite 8)
- [ ] İktisada Giriş I: tekrar (Ünite 1–2, 3–4, 5–6)
- [ ] Genel Muhasebe I: alıştırma (Ünite 3, 4)
- [ ] Genel Muhasebe I: ünite okuma + özet (Ünite 4)
- [ ] Pazarlama İlkeleri: ünite okuma + özet (Ünite 5, 6, 7, 8)
- [ ] Hukukun Temel Kavramları: ünite okuma + özet (Ünite 6, 7)

**4. Hafta (4–10 Ocak)**

- [ ] Genel Muhasebe I: ünite okuma + özet (Ünite 5, 6, 7, 8)
- [ ] Pazarlama İlkeleri: tekrar (Ünite 1–2, 3–4)
- [ ] Genel Muhasebe I: alıştırma (Ünite 5, 6, 7, 8)
- [ ] Hukukun Temel Kavramları: ünite okuma + özet (Ünite 8)
- [ ] Hukukun Temel Kavramları: tekrar (Ünite 1–2, 3–4, 5–6)
- [ ] İşletme İlkeleri: ünite okuma + özet (Ünite 7, 8)
- [ ] Genel Muhasebe I: tekrar (Ünite 1–2, 3–4)
- [ ] İşletme İlkeleri: tekrar (Ünite 1–2, 3–4, 5–6, 7–8)

**5. Hafta (11–17 Ocak)**

- [ ] Genel Muhasebe I: tekrar (Ünite 5–6, 7–8)
- [ ] Genel Muhasebe I: çıkmış soru (2022 Güz, 2023 Güz, 2023-2024 Güz)
- [ ] İşletme İlkeleri: çıkmış soru (2022 Güz, 2023 Güz, 2023-2024 Güz, 2024-2025 Güz)
- [ ] Pazarlama İlkeleri: tekrar (Ünite 5–6, 7–8)
- [ ] Hukukun Temel Kavramları: tekrar (Ünite 7–8)
- [ ] Hukukun Temel Kavramları: çıkmış soru (2022 Güz, 2023 Güz, 2023-2024 Güz)
- [ ] İktisada Giriş I: tekrar (Ünite 7–8)
- [ ] Pazarlama İlkeleri: çıkmış soru (2022 Güz, 2023 Güz, 2023-2024 Güz)
- [ ] İktisada Giriş I: çıkmış soru (2022 Güz, 2023 Güz)

**6. Hafta (18–22 Ocak)**

- [ ] Pazarlama İlkeleri: çıkmış soru (2024-2025 Güz, 2025-2026 Güz)
- [ ] İktisada Giriş I: çıkmış soru (2023-2024 Güz, 2024-2025 Güz, 2025-2026 Güz)
- [ ] Hukukun Temel Kavramları: çıkmış soru (2024-2025 Güz, 2025-2026 Güz)
- [ ] Genel Muhasebe I: çıkmış soru (2024-2025 Güz, 2025-2026 Güz)
- [ ] İşletme İlkeleri: çıkmış soru (2025-2026 Güz)

## 5. Son Günler: Genel Tekrar ve Çıkmış Soru Çözümü

20, 21 ve 22 Ocak yalnızca çıkmış soru çözümüne ayrılmıştır. Bu günlerde yeni ünite okunmaz. Her çıkmış soru oturumu şöyle yürütülür:

1. 20 soruyu 25 dakikada süre tutarak çözün.
2. Cevap anahtarıyla kontrol edin.
3. Yanlış yapılan her sorunun kavramını kitaptaki ilgili sayfadan okuyun (İşletme İlkeleri için sayfa numaraları [unite-ozetleri-ve-kavramlar.md](./unite-ozetleri-ve-kavramlar.md) dosyasında).

## 6. Doğrulama ve Düzeltme Notları

- Genel Muhasebe I'e ayrılan ek süre (%39) prompttaki "yaklaşık %30" hedefinin üzerindedir. Bunun nedeni 30 sayfayı aşan iki ünitesi (Hesap, Stoklar) ve kayıt ağırlıklı alıştırma ihtiyacıdır. Süre fazla gelirse bir alıştırma bloğu (Ünite 7) tekrar bloğuna çevrilebilir.
- Sınav tarihi bir varsayımdır. Tarih değişirse yalnızca çıkmış soruya ayrılan günler (15–22 Ocak) sınavdan önceki son 8 güne, tekrar ve çıkmış sorunun birlikte yer aldığı karma günler (11–14 Ocak) ise bunun hemen öncesine kaydırılmalıdır.
- **İkinci araç (Gemini / Antigravity) denetimi:** 36 günün tarih–gün eşleşmeleri, günlük süre sınırları (hafta içi 100 dk, hafta sonu 200 dk; toplam 4600 dk = 76.7 saat), 5 dersin saat/yüzde hesapları, 40 ünite adı ve 30+ sayfa okuma kuralı (75/50 dk), okuma–alıştırma–tekrar sırası ile 6 haftalık kontrol listesi denetlendi; hesap ve kural hatası bulunmadı. Yukarıdaki tarih kaydırma notundaki 11–14 Ocak / 15–22 Ocak ayrımı netleştirildi.
