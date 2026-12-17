# Sonuç ve Değerlendirme

## 1. Çalışma Sürecinde Karşılaşılan Sorunlar

- Uzun ders kitabı ve 5 dönemlik çıkmış soru PDF'lerinin birlikte işlenmesinde bağlam ve çıktı uzunluğu sınırları dikkat gerektirmiştir.
- İlk (v1) promptlar bağlam ve kısıt içermediği için genel, ders kitabıyla örtüşmeyen ve doğrudan uygulanması zor yanıtlar üretmiştir.
- Çıkmış sorularda A/B/C/D kitapçıklarının aynı soruları içermesi nedeniyle tekrar sayım riski oluşmuş, bu durum v2 promptuna eklenen kural ile engellenmiştir.

## 2. Yapay Zekânın Sağladığı Avantajlar

- 5 ders ve 40 ünitenin ağırlıklarına göre dengeli bir günlük çalışma takvimine dönüştürülmesi kısa sürede tamamlanmıştır ([calisma-plani.md](./ciktilar/calisma-plani.md)).
- İşletme İlkeleri dersinde 5 dönemlik (100 soru) çıkmış sınav analiziyle 5–8. bölümlerin her sınavda 4'er soru ile yüksek öncelikli olduğu net biçimde ortaya konmuştur.
- v2 promptlarında rol, bağlam, kısıt ve çıktı formatının açıkça tanımlanması çıktıları tablo düzeninde, ölçülebilir ve sınava doğrudan uygun hâle getirmiştir.

## 3. Yapay Zekânın Sınırlılıkları

- Kaynak PDF verilmediğinde veya sayfa atfı zorunlu tutulmadığında modeller genel işletme bilgilerini kitap içeriği gibi sunabilmektedir.
- Çok sayıda sorunun tek seferde sayılması, şık dağılımı ve basılı sayfa numarası eşlemesi gibi kesinlik gerektiren işlemlerde mutlaka insan kontrolü gerekmektedir.
- Farklı yapay zekâ araçları aynı prompta farklı ayrıntı ve format uyumu düzeyinde yanıt verebilmektedir.

## 4. Bilinçli, Eleştirel ve Etik Kullanım Değerlendirmesi

- Nihai ürünlere ([ciktilar/](./ciktilar/)) yalnızca ders kitabı sayfaları ve cevap anahtarlarıyla doğrulanan içerikler alınmış; çalışma takvimi kuralları ayrıca kontrol edilmiştir.
- Anadolu Üniversitesi'ne ait telifli ders kitapları ve çıkmış sınav PDF'leri `.gitignore` üzerinden repodan hariç tutulmuş (`kaynaklar/`), özetlerde uzun alıntı yapılmamıştır.
- Promptlara ad, öğrenci numarası veya iletişim bilgisi gibi kişisel veriler girilmemiş; yapay zekâ öğrenmenin yerine değil, sistemli çalışmayı destekleyen bir yardımcı olarak konumlandırılmıştır.
