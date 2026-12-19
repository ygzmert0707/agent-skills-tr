# Alan kontrolleri

## Yazılım

### Plan ve salt inceleme

Yalnız izin verilen girdileri oku. Hedef sürüm belirlenemiyorsa bulguları koşullu bildir. Depo kurulumu, worktree, commit, düzeltme ve dosya üreten komutlar için bu aşamadan yetki çıkarma. Bu aşamada aşağıdaki uygulama adımlarını atla.

### Yalnız uygulama yetkisi varsa

#### Tek yürütme akışı seç

Kullanıcı veya geçerli proje talimatı `subagent-driven-development` istiyorsa beceriyi oku ve seri uygulama kuralını izle. Aynı işleri v2 ile ikinci kez dağıtma. Diğer durumlarda aşağıdaki v2 akışını kullan. Parallel ve Paulrberg becerilerinin kurulması gerekmez.

#### Başlangıç ve dosya sahipliği

1. Başlangıç sürümünü ve mevcut çalışmayı kaydet. Git kullanılıyorsa HEAD, indeks, çalışma ağacı ve izlenmeyen dosyaları ayırt et. Git yoksa ilgili dosyaların başlangıç durumunu karşılaştırmaya yetecek şekilde belirle. Kirli dosyalarda yalnız dosya adını bilmek yetmez. Önceden var olan değişiklikleri koru.
2. Her göreve kesin yazma alanı ver. Aynı dosyada ayrı fonksiyonlar, iç içe dizinler, takma yollar ve üretilen ortak çıktılar çakışabilir. Windows'ta harf büyüklüğü farkına güvenme. Paket kilitleri, şema, ortak tipler, Git indeksi, derleme klasörü, önbellek, test veritabanı ve portları da hesaba kat.
3. Ayrı yazma alanları ve kararlı girdiler varsa paralel uygulama yap. Bir iş diğerinin değiştirdiği girdiyi okuyorsa sabit sürüm kullan veya sıraya koy. Ortak sözleşmeyi önce kararlaştır. Örneğin API şeması kabul edilince istemci ve sunucu ayrı dosyalarda paralel geliştirilebilir. İkisinin kabulünden sonra entegrasyon başlar.
4. Güvenli ayrım kurulamıyorsa yalnız çakışan işleri seri yürüt. İzole çalışma kopyaları kullanılıyorsa ortak başlangıcı, bekleyen yerel değişiklikleri ve birleştirme sorumlusunu önceden belirle. Ajanlar ortak planı veya Git indeksini eşzamanlı değiştirmesin. Atama kendi başına commit, push, reset, stash veya temizlik yetkisi vermez.

#### Doğrulama ve birleştirme

- Her uygulayıcı kendi alanında öz inceleme ve hedefli kontrol yapar. Hata düzeltmesinde mümkünse önce beklenen nedenle başarısız olan testi, sonra aynı testin geçtiğini gösterir. Test uygun değilse gerekçeyi ve alternatif gözlemi verir. Paylaşılan durumu değiştiren testleri çakıştırma.
- Her grup bitince ajanların bildirdiği dosyaları başlangıçtan itibaren gerçek farkla ve atanan alanlarla karşılaştır. Yeni, silinen, taşınan, commit edilmiş ve edilmemiş dosyaları kapsa. Önceki kullanıcı çalışmalarını ayır. Eksik, sahipsiz, çakışan veya kapsam dışı farkta ilgili entegrasyonu durdur. Başkasının değişikliğini otomatik geri alma. Kaynağı belirle ve yalnız doğrulanan işi birleştir.
- Bağımsız inceleyiciye görev tanımını, gerçek farkı ve test kanıtını ver. Uygunluk ve kalite kararlarını al. Birleşim düzeltmesi gerekiyorsa tek sorumlu ata, değişen alanı yeniden incelet. İlgili farklar ve kontroller doğrulanmadan bağımlı uygulamayı açma.
- Tüm proje için tek bir genel test sorumlusu belirle. Birleşik sürümde gerekli derleme, test ve kullanıcı senaryolarını bir kez çalıştırsın. Aynı sürüm ve ortam için geçerli kanıtı tekrar kullan. Girdi veya ortam değişirse etkilenen kontrolleri yenile. Komutun hedefini kontrol et, üretim verisine izinsiz dokunma.
- Son inceleme bileşenler arası uyumu, geriye dönük davranışı ve gerçek toplam farkı kapsasın. Bir testin başarısızlığı önceden mevcutsa kanıtla. Neden belirsizse doğrulanamadı olarak bildir.

## Araştırma ve veri

Önemli iddiaları doğrudan kaynaklara bağla. Güncelliği, tarih aralığını, tanımları ve kaynaklar arası bağımlılığı kontrol et. Veride eksik kayıtları, tekrarları, birimleri ve paydaları incelet. Kritik hesabı bağımsız bir yöntemle doğrulat. Gözlem, çıkarım ve öneriyi ayır.

## Belge, tasarım ve arayüz

Hedef kitle, dil, ton ve teslim biçimini koru. Nihai dosyayı açtır. Sayfa taşması, okunabilirlik, eksik içerik ve bağlantıları kontrol ettir. Etkileşimli üründe ilgili ekran boyutlarını, ana kullanıcı akışını ve gerekli hata durumlarını denetlet. Görülmeyen ekranı doğrulanmış sayma.
