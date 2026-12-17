# Sonuç ve Değerlendirme

Bu bölümde, beş derslik çalışma planı ile pilot ders İşletme İlkeleri için hazırlanan materyallerin üretim süreci değerlendirilmektedir. Promptlar [promptlar.md](./promptlar.md), araç karşılaştırması ve denetim bulguları [karsilastirma.md](./karsilastirma.md) dosyasındadır.

## 1. Çalışma Sürecinde Karşılaşılan Sorunlar

- **Kaynakların boyutu ve telifi:** Ders kitapları ve çıkmış sorulardan oluşan yerel PDF arşivi yaklaşık 66 MB'tır ve telifli içerik barındırır. Bu nedenle `kaynaklar/` klasörü `.gitignore` ile repo dışında tutuldu. Bunun bir bedeli var: repoyu inceleyen biri sayfa atıflarını yalnızca kitabın kendi nüshasından kontrol edebilir.
- **Kapsamı belirlemek:** Beş dersin 40 ünitesini aynı derinlikte işlemek yerine iki katmanlı bir yol izlendi. Beş dersin tamamı için genel bir çalışma takvimi hazırlandı; özet, kavram tablosu ve deneme testi ise pilot ders olarak seçilen İşletme İlkeleri'nde derinleştirildi. Bu tercih, doğrulanması gereken içeriği de sınırlı tuttu.
- **Belirsiz ilk promptlar:** v1 promptları ders, ünite, sınav formatı ve kaynak bilgisi içermiyordu. Örneğin "Bana bir ders çalışma planı hazırlar mısın?" isteği, uygulanması zor genel tavsiyelerle sonuçlandı.
- **Çift sayım riski:** Çıkmış sınavlardaki A/B/C/D kitapçıkları aynı soruların farklı sıralamasıdır. Bu durum sayımı şişirebileceği için v2 promptuna yalnızca A kitapçığının analiz edilmesi kuralı eklendi.

## 2. Yapay Zekânın Sağladığı Avantajlar

- **Dağınık bilgiyi plana dönüştürme:** 5 ders ve 40 ünite; 36 güne yayılan, toplam 4600 dakikalık (76.7 saat) ve günlük süre sınırlarına uyan bir takvime dönüştürüldü ([calisma-plani.md](./ciktilar/calisma-plani.md)).
- **Veriye dayalı önceliklendirme:** İşletme İlkeleri'nin 5 dönemlik 100 sorusu bölümlere eşlendi. 5–8. bölümlerden her dönem 4'er, 1–4. bölümlerden 1'er soru geldiği görüldü. Böylece "Hangi konu önemli?" sorusu tahminle değil, sayıyla yanıtlandı.
- **Yapılandırılmış promptun etkisi:** Çalışmanın en belirgin farkı v1 ile v2 arasında ortaya çıktı. Rol, bağlam, kısıt ve çıktı formatı açıkça yazıldığında yanıtlar tablo düzeninde, sayfa atıflı ve kontrol edilebilir hâle geldi. Çıktının niteliği, kullanılan araç kadar sorunun nasıl sorulduğuna da bağlıdır.
- **İki aracın birbirini tamamlaması:** Claude Code kaynaklara dayalı ilk üretimi yaptı, Antigravity (Gemini) ise çıktıları ikinci kez denetledi. Bu denetim 3. sorunun yanlış sınıflandırılması, "tüketicicilik" yazım hatası ve eksik bir sayfa aralığı gibi ilk kontrolden kaçan hataları ortaya çıkardı.

## 3. Yapay Zekânın Sınırlılıkları

- **Akıcılık doğruluk demek değildir:** Kaynak verilmediğinde veya sayfa atfı istenmediğinde model, genel işletme bilgisini ders içeriği gibi sunabiliyor. Düzgün ve kendinden emin bir anlatım, bilginin kitapta yer aldığını göstermez.
- **Talimatlara uyum tam değildir:** Prompt 5, olumsuz ifadelerin kalın yazılmasını istediği hâlde 3. soruda bu kurala uyulmadı. Deneme testinin bölüm dağılımı da prompttaki dağılımdan ayrılarak gerçek sınavlardaki dağılıma (1–4. bölümlerden 1'er, 5–8. bölümlerden 4'er soru) uyarlandı. Genel Muhasebe I'e ayrılan ek süre ise yaklaşık %30 hedefini aşarak %39 oldu.
- **İkinci denetimin sınırı vardır:** Antigravity (Gemini) denetimi yalnızca repodaki Markdown dosyaları üzerinde yapıldı, PDF'ler yeniden açılmadı. Bu denetim hesap, biçim ve iç tutarlılık hatalarını yakalar; ancak kitaptaki bilgiyi bağımsız olarak doğrulamaz. Kitapla karşılaştırma Claude Code aşamasına dayanmaktadır.
- **Karşılaştırmanın sınırı vardır:** [karsilastirma.md](./karsilastirma.md) dosyasındaki 1–5 puanları, iki aracın farklı rollerine (üretici ve denetçi) dayanır; aynı koşullarda yapılmış bir yarışın sonucu değildir. Bu eksiği azaltmak için Prompt 4 (v2) metninin PDF'siz uyarlaması iki araçta da temiz sohbetlerde birebir aynı metinle çalıştırıldı. İki araç da 180 kelime sınırına uydu. Claude benzetme sınırlarında ve sayısal örneklerde, Gemini ise kurgusal işletme adı kuralına uyumda öne çıktı. Yine de bu, tek prompt ve tek denemeye dayanan bir gözlemdir; kaynak verilmediği için kitaba sadakati ölçmez.
- **Plan varsayımlara dayanır:** Takvimdeki sınav tarihi bir varsayımdır. Gerçek tarih farklıysa planın kaydırılması gerekir.

## 4. Bilinçli, Eleştirel ve Etik Kullanım Değerlendirmesi

- **Körü körüne güvenmemek:** Bu çalışmadan çıkan temel ders, kaynağa dayandırılmamış bir yapay zekâ çıktısının bilgi değil, kontrol edilmesi gereken bir taslak olduğudur. İki araçtan geçmiş olması bile bir içeriği kesin doğru yapmaz. Son başvuru kaynağı ders kitabı ve cevap anahtarıdır.
- **Hataları gizlememek:** Denetimde bulunan hatalar sessizce düzeltilmedi; ne olduğu ve nasıl giderildiği [karsilastirma.md](./karsilastirma.md) dosyasında kayda geçirildi. İçeriğin hangi araçla üretildiği de çıktı dosyalarında belirtildi.
- **Telife saygı:** Anadolu Üniversitesi'ne ait kitaplar ve sınav soruları paylaşılmadı. Özetlerde uzun alıntı yapılmadı, deneme testi için özgün sorular hazırlandı.
- **Kişisel veriyi korumak:** Promptlarda ad, öğrenci numarası veya iletişim bilgisi kullanılmadı.
- **Öğrenmenin yerine koymamak:** Yapay zekâ planlama, özetleme ve alıştırma üretiminde güçlü bir yardımcıdır. Yine de kitabı okumanın, soru çözmenin ve yanlışlardan öğrenmenin yerini tutmaz. Hazırlanan materyaller, öğrenci onları sorgulayarak kullandığında değer kazanır.
