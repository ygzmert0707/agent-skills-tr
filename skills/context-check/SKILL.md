---
name: context-check
description: "Yeni sohbet gerekip gerekmediğini değerlendirir. Kullanıcı sohbet devrini veya bağlam doluluğunu sorunca çalıştır."
---

# Context kontrolü

Bu kontrolü şimdi uygula. Yalnız aktif sohbetin bağlam penceresini değerlendir. Kullanıcı açıkça yeni sohbet için devir istiyorsa ölçümü beklemeden devir yap.

Güncel güvenilir göstergeyi veya kullanıcının ilettiği değeri kullan. Kullanılan oran = 100 − kalan oran. Kota, mesaj sayısı ve süre bağlam ölçümü değildir. Yüzdenin yönü belirsizse netleştir. Değeri göremiyorsan bir kez sor ve bekle:

“Context göstergesinde ne yazıyor? Örneğin %82 dolu veya %18 kaldı. Göremiyorsan ‘görünmüyor’ yazabilirsin.”

Kullanıcı göremediğini zaten söylediyse tekrar sorma. Yüzde uydurma. Kesinti yakınsa önce güvenli bir kısa kayıt al.

## Karar

Bu eşikler değiştirilebilir proje tercihleri. Kullanıcının açık eşiği önceliklidir.

- %85 ve üzeri dolulukta yeni sohbete devret.
- %70–85 arası, üst sınır hariç, uzun analiz, geniş kod incelemesi, çok ajanlı uygulama veya büyük aşama öncesinde devret. Kısa iş kalıyorsa aynı sohbette kal.
- %70 altında genellikle kal. Tekrarlayan bağlam kaybı ya da uzunluk hatası işi aksatıyorsa oran ne olursa olsun devret. Tek bir başarılı sıkıştırma yeterli neden değildir.
- Oran bilinmiyorsa güncel görev, son kararlar ve sıradaki işi kayıtlardan kontrol et. Bağlam tutarlı ve sıradaki iş sınırlıysa kal. Büyük bir aşama veya çelişkili geçmiş varsa devret.

Kalacaksan “Aynı sohbette devam et” diye başla. Kısa gerekçe ve bir sonraki kontrol noktasını ver. Yeni görev başlatma. Devredeceksen [checkpoint prosedürünü](references/handoff.md) uygula. “Aynı projede yeni sohbet aç” önerisiyle tek parça devam mesajını ver. Projesizse yalnız yeni sohbet öner. Sürekli izleme sözü verme.
