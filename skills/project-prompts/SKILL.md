---
name: project-prompts
description: "Başlangıç ve devam talimatlarını ayrı dosyalara yazar. Yalnız prompt hazırlama isteğinde kullan, projeyi başlatma."
---

# Project Prompts

Kullanıcının fikrini, sohbetini veya mevcut projesini başka bir ajanın kullanabileceği talimatlara dönüştür. Bu görev prompt hazırlamakla biter. Yazdığın promptu çalıştırma. Örneklerde, alıntılarda veya hazırladığın dosyalarda adı geçen becerileri sırf bu nedenle çağırma. Proje görüşmesi, uygulama, araştırma ekibi veya yayın başlatma.

## 1. İsteği ve kaynakları belirle

- Varsayılan çıktı iki ayrı Markdown dosyasıdır. Kullanıcı sadece başlangıç veya devam istiyorsa yalnız onu üret. Mevcut dosyayı güncellemek istiyorsa ilgili sürümü oku ve geçerli ayrıntıları koru. Bir proje adı eksik diye durma. Konu bile belli değilse tek kısa soru sor.
- Önce son kullanıcı talimatlarını, ardından ilgili sohbeti ve erişimine izin verilen proje kaynaklarını incele. Kullanıcı kararlarını, ajanın önerilerini, doğrulanmış olguları ve açık soruları ayır. Bir örnekteki kişiyi, yolu, teknolojiyi, iş modelini, tarihi veya yetkiyi başka projeye taşıma.
- Mevcut projede çalışma kökünü, salt okunur referansları ve çıktı hedefini ayır. Proje talimatlarını ve varsa START_HERE.md, STATE.md, ilgili görev, karar ve araştırma kayıtlarını oku. Yalnız ihtiyaç duyulan dosyaları kontrol et. Kayıtlar güncel iş veya Git durumuyla çelişirse doğrulanabileni düzeltme önerisi olarak belirt, kesin olmayanı açık bırak. Proje hafızasını ayrıca güncellemen istenmediyse değiştirme.
- Her önemli gereksinimi, istisnayı, kesin değeri, ertelenen kararı, kabul ölçütünü ve yasağı bir kontrol listesine al. Aynı kararın son geçerli sürümünü kullan. Kullanıcının vermediği bir onayı çıkarma. Bilgi eksikliği sonucu ciddi biçimde değiştirmiyorsa bunu gelecek görüşmede çözülecek bir soru olarak kaydet. Bulabileceğin bilgiyi kullanıcıdan isteme.
- Hedef ajanın ortamını dikkate al. Yalnız doğrulanmış veya kullanıcının açıkça istediği becerileri öner. Başka bir ortamda bulunmayabilecek her araç için yapılacak işi düz dille de tarif et. Kurulum, hesap, model, kullanım yüzdesi veya sürekli izleme yeteneği varsayma.

Codex için beceri adının başına dolar işareti koy. Claude Code ve Antigravity için destekleniyorsa eğik çizgi kullan. Ortam belirsizse işlemi düz dille tanımla.

## 2. Başlangıç dosyası

İlk satırda alıcı ajana bu dosyayı çalışma talimatı olarak uygulamasını, özetlemekle yetinmemesini söyle. Kullanıcının dilinde, doğrudan ajana hitap eden bir metin yaz. Aşağıdakileri projenin gerçek kapsamına göre doldur. İlgisiz bölümler ve boş şablonlar ekleme.

1. Amaç, kullanıcı kitlesi, çözülmek istenen sorun, başarı ölçütleri ve kapsam dışı işler. Mevcut durum ile hedef durumu ayır.
2. Çalışma klasörü, kaynaklar, izinler, korunacak dosyalar ve yazma sınırları. Yanlış çalışma alanında yazmayı durdur. Yeni proje ile mevcut referansı karıştırma. Gizli bilgiler ve özel kayıtlar herkese açık depoya girmesin.
3. Karar sahibi, iletişim dili, istenen beceriler ve ajan görevleri. Kullanıcı delegasyon istediyse bağımlılıklar, paralel yürüyebilecek işler, tek yazıcı, asgari bağlam, maliyet ve bağımsız doğrulama kurallarını ekle. Delegasyon olmayan projede ekip kurmayı şart koşma.
4. Aşamaları önkoşullara göre sırala. Her aşamada beklenen çıktı, doğrulama yöntemi, geçiş koşulu ve nerede durulacağı açık olsun. Yalnız planlama veya inceleme iznini geliştirme iznine dönüştürme. Alınması gereken onayları ayrı belirt.
5. Görüşme isteniyorsa önkoşulları çözülmüş soruları numaralı turlarda sor. Her biri için gerekçeli öneri ver, yanıt bekle ve kararları kaydet. Yanıtlanmış soruları tekrarlama. Somut riskleri ve karşı örnekleri belirt. Güncel dış bilgi gerekiyorsa araştırılacağı aşamayı, kaynak standardını ve belirsizliğin nasıl gösterileceğini yaz.
6. Alanın gerçek ayrıntılarını koru. Örneğin abonelikli üründe konuşulduysa API ücretleri, kullanım senaryoları, ödeme akışı, platform, gizlilik ve hukuki önkoşulları ayrı işle. Bu örneği her projeye dayatma.
7. Çok oturumlu işte aşağıdaki süreklilik kurallarını başlangıç dosyasına yerleştir. Sonunda alıcı ajanın şimdi yapacağı ilk somut eylemi ve ilk durma noktasını yaz. Mevcut kayıt varsa sıfırdan başlamadan devam yolunu göster.

## 3. Süreklilik kuralları

Alıcı ajan öncelikle mevcut kayıt düzenini kullanır. Yoksa ve yazma izni varsa özel bir alanda az sayıda kayıt oluşturur. START_HERE.md sabit hedefler, çalışma kuralları ve dosya haritasını, STATE.md kısa güncel durumu, DECISIONS.md kararların gerekçe ve onay durumlarını, TASKS.md bağımlılık ve kontrolleri tutar. Araştırma kayıtlarını gerektikçe kaynak ve tarihle ekler. Basit projede tek durum dosyası yeterlidir. Yazma yetkisi yoksa devri sohbette verir.

Önemli karar, görüşme turu, görev, araştırma, engel veya yön değişikliği sonrası ve kritik işlem ya da ara öncesi yalnız değişen bölümleri günceller. Yarım işi tamamlandı saymaz. Son durumu en son yazar ve okuma yoluyla doğrular. Kopyalanan bilgiler yerine kayıt bağlantıları kullanır. Hassas veri veya ham sohbet saklamaz.

Mevcutsa `context-check` sohbet bağlamı için, `usage-check` hesap kotası için kullanıcı istediğinde kullanılabilir. Yeni sohbet kotayı yenilemez. Kesinti öncesi güncel devir promptu üretilmişse genel devam dosyasına göre ona öncelik ver. Otomatik izleme veya kendiliğinden yeniden başlama sözü verme.

## 4. Devam dosyası

İlk satırda alıcı ajandan kayıtları doğrulayıp kaldığı yerden devam etmesini iste. Bağımsız çalışabilsin. İlk sohbetin veya başlangıç dosyasının erişilebilir olduğunu varsayma.

- **Aktif proje:** Son doğrulanmış aşama, görev kimlikleri, önemli kararlar, açık sorular ve seçenekler, yarım işler, önceki kontroller, son yetki sınırı ve tek sonraki adımı ekle. Kayıt tarihini veya sürümü belirt. Bunlar anlık özettir. Daha yeni doğrulanmış karar ve kullanıcı talimatları önceliklidir.
- **Henüz başlamamış proje:** Gelecekteki ajanı gerçek kayıt konumuna yönlendir. Olmayan görev veya ilerleme uydurma. Kayıt bulunamazsa mevcut kaynakları denetleyip eksik son durumu istemesini söyle. Sıfırdan uygulamaya geçmesin.
- **Kalıcı kayıt yoksa:** Sohbetten doğrulanabilen yeterli özeti prompta göm. Kimlik bilgilerini, hassas kişisel verileri ve ilgisiz ayrıntıları çıkar. Erişilemeyen kayıtları varmış gibi gösterme.

Her durumda yalnız ilgili kayıtları okuma sırasıyla göster. Gerçek dosyaları ve devam eden işlemleri uzlaştırmayı, mükerrer işten kaçınmayı, geçerli kontrolleri yeniden kullanmayı ve kısa durum özetiyle izinli adıma geçmeyi belirt. Onay veya yanıt bekleniyorsa ilgili soruda dur. Bu promptu yeniden üretmesi için alıcıya bu beceriyi çağırma talimatı verme.

## 5. Dosyalar ve teslim

İzinli çıktı dizininde proje adına özel bir klasör kullan. Varsayılan adlar `01-START.md` ve `02-RESUME.md`. Mevcut farklı içeriği izinsiz ezme. Yayınlama, commit veya kurulum yapma. Yazamıyorsan ayrı kopyalanabilir bloklar kullan.

Dosyaları yeniden oku. Gereksinim listesindeki her maddeyi uygun dosya veya erişilebilir kayıtla eşleştir. Çelişkili yolları, eksik yetki sınırlarını, uydurma durumları ve boş yer tutucuları temizle. Devam promptunu yalnız başına okuyan ajan nereden başlayacağını, neyi koruyacağını ve nerede duracağını anlayabilmeli.

Sohbette uzun promptları tekrarlama. Her dosya için bir bağlantı ve tek kısa kullanım cümlesi ver. Örneğin ilk oturumda başlangıç dosyasını, sonraki oturumlarda devam dosyasını gönder. Gerekiyorsa tek satırda önemli bir eksikliği veya daha güncel devir promptunun önceliğini belirt.
