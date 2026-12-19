---
name: usage-check
description: "Kalan kullanım kotasına göre ara verme kararı önerir. Kullanıcı kota durumunu sorunca çalıştır."
---

# Kullanım kotası kontrolü

Yalnız mevcut iş için geçerli hesap ve model limitlerini değerlendir. Yeni sohbet açmak kullanım kotasını yenilemez. Kullanıcı ara vermek veya hemen kayıt almak istiyorsa oran beklemeden kayıt al.

Güvenilir güncel göstergeyi veya kullanıcının verdiği bilgiyi kullan. Varsa kısa dönem ve haftalık limitleri ayrı değerlendir. Kalan oran = 100 − kullanılan oran. Uygulanabilir limitleri toplama veya ortalama. Bir limitin yenilenmesi diğerini sıfırlamayabilir. Yalnız doğrulanmış yenilenme saatini saat dilimiyle aktar. Context doluluğundan, token sayısından veya sohbet uzunluğundan kota tahmini yapma.

Gereken bilgi görünmüyorsa tek seferde sor ve bekle:

“Görünen limitlerde ne kadar usage kaldı? Varsa kısa dönem ve haftalık yüzdeleri, kullanılan mı kalan mı olduğunu ve yenilenme zamanını yaz. Görünmüyorsa bunu söylemen yeterli.”

Mevcut değerlerle karar verilebiliyorsa eksik ikinci gösterge veya saat için bekleme. Kullanıcı göremiyorsa tekrar sorma. Kritik uyarı varsa önce kayıt al.

## Karar

Aşağıdaki değerler kalan kotaya dayalı ihtiyatlı varsayılanlardır. Kullanıcı kendi eşiklerini belirleyebilir. Hiçbir yüzde işin tamamlanacağını garanti etmez. İlgili en kısıtlayıcı limit üzerinden karar ver.

- %5 veya daha az, açık tükenme uyarısı ya da kesinti riski varsa hemen kısa kurtarma kaydı al. Yeni iş başlatma. Kalan kapasiteyle doğrula ve ara ver.
- %5 üzerinde ve %15 dahil kalan kotada checkpoint al, büyük iş başlatmadan ara ver.
- %15 üzerinde ve %30 dahil kalan kotada sonraki iş büyük veya bölünemezse checkpoint alıp ara ver. Kısa, bağımsız iş varsa yalnız o noktaya kadar devam etmeyi öner.
- %30 üzerinde normalde devam öner. Yaklaşan katı sınır, açık kullanıcı talimatı veya güçlü kesinti belirtisi önceliklidir.
- Yüzde bilinmiyorsa ve kullanıcı kotanın azaldığını belirttiyse veya sıradaki iş büyükse checkpoint al. Aksi halde küçük bir sonraki kontrol noktası öner. Sayı uydurma.

Devam öneriyorsan kısa gerekçeyi ve sonraki kontrol noktasını söyle. İşe kendiliğinden başlama. Ara verilecekse [checkpoint prosedürünü](references/handoff.md) uygula. “Checkpoint sonrası ara ver. Kota yenilenince aynı sohbette devam edebilirsin.” önerisini kayıt sonucuna göre uyarla. Aynı sohbette veya gerekirse yeni sohbette kullanılabilen tek bir devam mesajı ver. Yalnız bağlam sorunu da varsa yeni sohbet öner. Yenilenmeyi otomatik izleme veya kendiliğinden devam sözü verme.
