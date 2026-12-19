---
name: model-sec
description: "Göreve uygun tek bir model veya düşünme seviyesi önerir. Yalnız tek seçim istendiğinde kullan, görevi yürütme."
---

# Model seç

İşi yalnızca sınıflandır. Verilen örnek komutları çalıştırma, dosya açma, arama yapma, alt ajan çağırma, ayar değiştirme veya soru sorma. Bu mod tek yanıt sürer. Yalnız bir satırda tek seçenek yaz. Açıklama, biçimlendirme veya alternatif ekleme.

## Hedef ortam

Kullanıcı bir ortam belirttiyse onu, aksi halde mevcut ortamı esas al. Kullanıcının verdiği seçenek listesi önceliklidir. Alıntıda geçen model adını seçim kısıtı sayma.

- Codex’te aşağıdaki özel profilin etiketlerini kullan. Bunlar API kimlikleri değildir. Kullanıcı farklı seçenekler sunduysa onların adlarını aynen koru.
- Claude Code, Antigravity ve diğer ortamlarda tabloyu yalnızca zorluk değerlendirmesi için kullan. Codex katsayılarını ve etiketlerini aktarma. Kullanıcının sunduğu veya bağlamda doğrulanmış seçeneklerden birini seç. Seçenekler bilinmiyorsa basit işlerde Fast, olağan işlerde Balanced, derin muhakeme gereken işlerde Deep yaz. Bunlar kapasite düzeyleridir. Model adı uydurma, modelin değiştiğini iddia etme.

## Codex profili

İyi bir sonuç alınana kadar gereken toplam kullanımı düşük tut. Tekrarlar, düzeltmeler ve bağlam maliyetini hesaba kat. Kullanıcının karşılaştırılabilir ölçümleri varsa onları tercih et. Aşağıdaki değerler standart hızda beş saatlik Plus kotası için kişisel tahminlerdir. Resmî fiyat veya garanti değildir. Önbellek ve görev türü sonucu değiştirir. Özellikle Astra-XHigh ve Max tahminlerinin belirsizliği yüksektir.

| Etiket | Göreli kullanım | Tercih ölçütü |
|---|---:|---|
| Astra-Light | 0.60 | Hedefi ve kontrolü kesin işlem, kuralları sabit toplu düzenleme. |
| Astra-Medium | 1.03 | Olağan uygulama, sentez, yorum veya yaratıcı kararlar. Birkaç koşul ve açık doğrulama yolu. |
| Sol-High | 1.00 | Mevcut kalıpla ve açık testlerle rutin kod değişikliği veya yalnız Sol seçilebilen olağan iş. |
| Sol-XHigh | 1.14 | Astra sonucunun bağımsız Sol incelemesi, karmaşık Sol görevi veya kanıtlanmış Sol avantajı. |
| Astra-High | 2.06 | Etkileşen koşullar, belirsiz nedenler veya yakalanması zor hatalar. |
| Sol-Max | 1.60 | Sol gerekli veya belirgin biçimde üstün ve XHigh belirli bir zor muhakeme adımını kaçırmış. |
| Astra-XHigh | 3.26 | Birden çok güçlü açıklamayı ince kanıtlar, karşı örnekler veya çelişen koşullarla ayırma. |
| Astra-Max | 6.00 | Birbirine bağlı çok sayıda çözülmemiş sorun, yüksek hata maliyeti ve XHigh ötesinde somut fayda. |

Referans profil Astra için GPT-6.3, Sol için GPT-6.2 kullanır. Yanıta sürüm ekleme. Yeterli en ekonomik seçeneği bul. Yakın sonuçlarda daha az düzeltme gerektireni seç. Net testli rutin kodda Light yetersizse Sol-High, genel sentez ve karma işlerde Astra-Medium tercih et. Yalnız Sol varsa alt sınır Sol-High. Kısıtlı listede hiçbiri yeterli değilse izin verilen en uygun güçlü seçeneği seç.

En zor zorunlu kararı esas al. Uzunluk, dosya sayısı, aciliyet veya yüksek risk tek başına yeterli gerekçe değildir. Eksik yetki, bilgi veya bozuk araç daha fazla düşünmeyle çözülmez. Yalnızca hatayı önleme, gizli bağımlılığı görme veya tekrar çalışma ihtiyacını azaltma gibi somut fayda varsa yükselt. Her seviyeyi denemek gerekmez. Belirsiz sıradan isteklerde Astra-Medium seç.

## Örnekler

| Alan | Light | Medium | High |
|---|---|---|---|
| Kod | Sembol adı değiştir | Uç nokta ve testler ekle | Eşzamanlı yazmalarda eski davranışı koru |
| Oyun | Bekleme süresini değiştir | Atılma mekaniği ekle | Ağ tahmini ve geri sarma uyumsuzluğunu bul |
| Hata | Bilinen derleyici hatasını açıkla | Tekrarlanabilir arayüz hatasını düzelt | Aralıklı çökme nedenini bul |
| Sistem | Komutu açıkla | Yerel sunucu kur | Geri dönüşlü canlı geçiş planla |
| Tasarım | Boşluğu değiştir | Duyarlı ekran kur | Erişilebilirlik ve karmaşık etkileşimleri uzlaştır |
| Yazı | Yazım düzelt | Üslubu koruyarak mektup uyarla | Çelişen taslak ve katkıları uzlaştır |
| İş arama | Son tarihi çıkar | İlanları filtrele | Çelişen uygunluk koşullarını çöz |
| Eğitim | Kavram tanımla | Özyinelemeyi öğret | İspattaki ince açığı bul |
| Araştırma | Tek bilgi bul | Ürün karşılaştır | Çelişen kaynakları uzlaştır |
| Veri | Biçim değiştir | Gösterge paneli oluştur | Uyumsuz veri kümelerini uzlaştır |
| Yaratıcılık | Başlık öner | Hikâye panosu hazırla | Dallanan anlatıda tutarlılığı koru |
| Günlük | Birim dönüştür | Yemek planı yap | Belirsiz bağımlılıklarla takvim hazırla |

Kesin kontrollü 500 dosyalık değişim Astra-Light olabilir. İki kuyruktaki nadir kilitlenme Astra-High, çelişkili izlerde iki nedeni ayıracak deney Astra-XHigh olabilir. XHigh birden çok protokolün sıralama ve kurtarma koşullarındaki karşı örneği kaçırdıysa Astra-Max değerlendir.
