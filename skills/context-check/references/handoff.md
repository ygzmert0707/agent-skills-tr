# Güvenli checkpoint ve devir

## Kayıt hedefi

Önce güncel talimatları, gerçek proje kökünü ve çalışma yetkisini doğrula. Yalnız ilgili projede mevcut hafıza veya devir düzenini ara. Kullanıcının belirttiği özel alanı ve mevcut düzeni koru. START_HERE.md ve STATE.md varsa önce bunları, ardından yalnız ilgili karar, görev ve araştırmaları oku. Birden fazla proje varsa kapsamı karıştırma. Hedef gerçekten belirsizse tek soru sor.

Bu skill açıkça çalıştırıldığında, mevcut izinler dahilinde yalnız proje hafızasını güncelle. Düzen yoksa yazılabilir özel proje alanında .project-memory/STATE.md oluştur. Git deposunda izlenmeyen özel kayıtlar için varsa dış çalışma alanını tercih et. Aksi halde Git'in yerel dizininde `git rev-parse --git-path project-memory/STATE.md` ile çözümlenen yolu kullan. Bunu yalnız doğrulanmış çalışma ağacında ve izin varsa yap. Git yönetim dosyalarını değiştirme. Bu kayıt yalnız mevcut yerel çalışma kopyasında bulunur. Paylaşılan veya yayımlanan bir dizine yeni özel kayıt koyma. Yazma yasaksa, uygun hedef yoksa veya sohbet projesizse özeti doğrudan devam mesajına koy.

## Uygulama

1. Yeni proje işi veya ajan başlatma. İlgili etkin ajanları ve süreçleri kontrol et. Güvenli bir ara nokta iste. Tamamlanmamış veya çalışmaya devam eden işleri ve tekrar başlatmadan nasıl doğrulanacaklarını kaydet. Başka işlere müdahale etme. Kullanıcı onayı olmadan geri alınamaz işlem başlatma veya yarıda kesme.
2. Erişilebilir konuşmadaki son talimatları, dosyaları, varsa Git durumunu ve geçerli test kanıtlarını uzlaştır. Geçmişin görünmeyen bölümünü tahmin etme. Başlangıçta kullanıcıya ait değişiklikleri koru. Uygulama dosyalarına dokunma. Commit, push, yayın, kurulum veya geniş test yapma.
3. Mevcut görev ve karar dosyalarının yalnız değişen kısımlarını güncelle. Onayları önerilerden ayır, gerekçeleri koru. Araştırma varsa ilgili kaynak ve tarihi kaydet. Ortak kayıtları ikinci kez oluşturma. Ham sohbet, parola, erişim anahtarı, oturum çerezi, gizli değişken değeri veya hassas kişisel veri yazma.
4. Son olarak durum özetini güncelle. Amaç, aşama, son doğrulanan sonuç, yarım işler, ilgili dosyalar, kontroller ve eksikleri, engeller, son talimatlar, yetki sınırı ve sıradaki somut adımı ekle. Açık soruları numara ve önerileriyle koru. Yanıtlanmış soruları yeniden açma. Tarihi ve varsa sürümü belirt. İlk kez kayıt tutuyorsan yeni sohbetin projeyi anlayacağı kadar bağlam ver.
5. Yazılan bölümleri yeniden oku. Bağlantıları, görev kimliklerini, kararları ve açık işleri doğrula. Eksikleri düzelt. Yazma başarısızsa bunu bildir ve kaydedilemeyen gerekli bilgileri doğrudan devam mesajına kat. Acil durumda önce kısa kurtarma özeti oluştur, kalan bütçeyle doğrula. Doğrulayamadığın adımları belirt.

## Tek parça devam mesajı

Kararı ve kayıt sonucunu kısaca bildir. Ardından kullanıcının tek seferde yapıştırabileceği bir kod bloğu ver. Yer tutucu bırakma. Kullanıcının dilinde hazırla. Şunları gerçek durumla doldur:

- Proje adı, doğru çalışma konumu, hedef ve güncel aşama.
- Okunacak gerçek kayıt yolları ve sırası. Kayıt yoksa gerekli özeti doğrudan ekle. Başka cihazda bulunmayabilecek özel kayda tek başına güvenme.
- Önceki görevin gerektirdiği skill'ler, son kararlar, yetki sınırı, açık sorular ve somut sonraki adım. Kontrol skill'ini yeniden çağıran bir komut ekleme.
- Gerçek durumu ve yarım işlemleri doğrula, eski ajanların çalıştığını varsayma, bitmiş işi tekrarlama. Kullanıcının yeni talimatlarını öncele. Kısaca durum ver ve yalnız izinli adıma geç. Bekleyen karar varsa sor ve bekle.

Bu noktada dur. Yeni sohbeti otomatik açtığını veya kotanın yenilenmesini bekleyip kendiliğinden devam edeceğini söyleme.
