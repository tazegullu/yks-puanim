# YKS Asistan Gizlilik Politikası

Son güncelleme: 23 Temmuz 2026

Yayın adresi: https://tazegullu.com/yks-puanim/

Bu Gizlilik Politikası, **YKS Asistan** mobil uygulamasında verilerin nasıl işlendiğini açıklar. Uygulama mağaza, alan adı veya eski dokümanlarda “YKS Puanım” adıyla da anılabilir.

YKS Asistan; TYT, AYT ve YDT netlerine göre tahmini puan/sıralama hesaplamak, OBP ve kırık OBP etkisini göstermek, geçmiş yıl program verileriyle tercih listesi hazırlamak, üniversite programlarını karşılaştırmak ve resmî kaynaklara hızlı erişim sağlamak için geliştirilmiştir.

**YKS Asistan; ÖSYM, YÖK veya başka bir kamu kurumunun resmî uygulaması değildir.** Uygulamada gösterilen puan, sıralama, risk etiketi, program karşılaştırması ve tercih hazırlığı bilgileri tahmin ve bilgilendirme amaçlıdır. Nihai sınav ve tercih işlemlerinde güncel ÖSYM kılavuzları, ÖSYM Sonuç Sistemi, ÖSYM Aday İşlemleri Sistemi ve YÖK Atlas gibi resmî kaynaklar esas alınmalıdır.

## 1. Hesap, üyelik ve kimlik bilgisi

YKS Asistan’da kullanıcı hesabı, üyelik, giriş sistemi veya şifreli oturum yoktur. Uygulama sizden ad, soyad, T.C. kimlik numarası, e-posta adresi, telefon numarası, okul bilgisi, konum, fotoğraf, rehber, kamera, mikrofon veya ÖSYM/AİS şifresi istemez.

Uygulama hiçbir ekranda ÖSYM hesabınıza giriş yapmanızı istemez. Resmî sonuçlarınızı kullanmak isterseniz puan ve başarı sıranızı manuel olarak siz girersiniz.

## 2. Cihazda saklanan bilgiler

Uygulamanın normal kullanımı sırasında aşağıdaki bilgiler cihazınızdaki uygulama depolama alanında saklanabilir:

- TYT, AYT ve YDT doğru/yanlış/net girişleri,
- diploma notu ve kırık OBP seçimi,
- uygulamanın hesapladığı tahmini puan ve sıralama sonuçlarına ait durum,
- manuel girdiğiniz ÖSYM puanı ve başarı sırası bilgileri,
- program arama sonucu kaynağı seçimi,
- tercih listesine eklediğiniz programlar,
- seçili sonuç yılı,
- anonim katkı gönderimi için kullanılan rastgele oluşturulmuş anonim kullanıcı kimliği,
- anonim katkı gönderim durumu/parmak izi bilgileri,
- geri bildirim penceresinin ne zaman gösterildiğine dair durum bilgisi.

Bu bilgiler uygulamayı tekrar açtığınızda kaldığınız yerden devam edebilmeniz için cihazda tutulur. Cihazınızın işletim sistemi, uygulama verilerini kendi yedekleme hizmetlerine dahil edebilir. Bu tür yedeklemeler Apple veya Google hesabınızın ve cihaz ayarlarınızın kapsamındadır.

## 3. Gönüllü anonim ÖSYM sonucu katkısı

Uygulama, puan hesaplama algoritmasını ileride daha iyi analiz edebilmek için isteğe bağlı bir anonim katkı mekanizması içerir.

Bu gönderim otomatik değildir. Yalnızca uygulamadaki açıklamayı okuyup onay kutusunu işaretler ve **“Anonim katkıyı gönder”** butonuna basarsanız yapılır.

Bu durumda Google Firebase Firestore’a şu bilgiler gönderilebilir:

- girdiğiniz netler,
- diploma notu ve kırık OBP durumu,
- uygulamanın hesapladığı puan ve sıralama,
- manuel girdiğiniz ÖSYM puanı ve başarı sırası,
- ilgili puan türü,
- hesaplama model yılı ve kaynak kalite bilgisi,
- uygulama tarafından üretilen anonim kullanıcı kimliği,
- aynı verinin tekrar gönderilmesini azaltmak için teknik parmak izi,
- istemci tarafında hesaplanan veri kalite işaretleri,
- gönderim zamanı.

Bu katkı; ad, soyad, e-posta, telefon, T.C. kimlik numarası, okul bilgisi, konum veya ÖSYM giriş bilgisi içermez. Yine de sınav puanı ve başarı sırası kişisel durumunuzu yansıtabileceği için bu paylaşım tamamen isteğe bağlıdır.

Bir cihazdan aynı anonim kullanıcı kimliğiyle yeni puan türleri gönderildiğinde mevcut anonim kayıt güncellenebilir. Bu yapı, aynı cihazdan tekrar tekrar ayrı kayıt oluşturulmasını azaltmak için kullanılır.

## 4. Geri bildirim mekanizması

Uygulama, tercih listesi hazırlama gibi bazı noktalarda sizden kısa geri bildirim isteyebilir.

Geri bildirim verdiğinizde Google Firebase Firestore’a şu bilgiler gönderilebilir:

- olumlu veya olumsuz geri bildirim seçiminiz,
- olumsuz geri bildirimde yazdığınız mesaj,
- geri bildirimin uygulamanın hangi noktasında istendiğini gösteren teknik tetikleyici,
- tercih listenizdeki program sayısı,
- uygulama tarafından üretilen anonim kullanıcı kimliği,
- gönderim zamanı.

Geri bildirim mesajı yazarken ad, soyad, telefon, e-posta, T.C. kimlik numarası veya başka bir kişisel bilgi paylaşmamanızı öneririz. Mesaja kendi isteğinizle kişisel bilgi yazarsanız bu bilgi bize ulaşabilir ve yalnızca geri bildirimi değerlendirmek için kullanılır.

Olumlu geri bildirim verdiğinizde uygulama App Store veya Google Play değerlendirme ekranını açabilir. Mağaza değerlendirme sürecinde işlenen veriler Apple veya Google’ın kendi gizlilik politikalarına tabidir.

## 5. Reklam, analiz ve takip

YKS Asistan reklam göstermez. Uygulamada davranışsal reklam, kullanıcı profilleme, üçüncü taraf reklam takibi veya Firebase Analytics gibi genel kullanım analitiği amaçlı takip mekanizması kullanılmaz.

Firebase yalnızca yukarıda açıklanan gönüllü anonim katkı ve geri bildirim kayıtları için kullanılır.

## 6. Program verileri ve resmî kaynaklar

Uygulamadaki program, kontenjan, taban puan, kapanış sırası ve benzeri bilgiler geçmiş yıl kaynaklarına dayalı tercih hazırlığı amacıyla sunulur. Bu bilgiler kesin yerleşme sonucu veya tercih önerisi değildir.

Uygulama, ÖSYM, ÖSYM AİS, ÖSYM Sonuç Sistemi, YÖK Atlas ve üniversite web siteleri gibi dış bağlantılar içerebilir. Bu bağlantıları açtığınızda ilgili web sitesine geçersiniz. Bu sitelerin içerikleri, çerezleri ve veri işleme süreçleri kendi gizlilik politikalarına tabidir.

## 7. Üçüncü taraf hizmetler

Uygulamada kullanılan başlıca üçüncü taraf hizmetler şunlardır:

- **Google Firebase / Firestore:** Gönüllü anonim katkı ve geri bildirim kayıtlarını saklamak için.
- **Apple App Store ve Google Play:** Uygulama dağıtımı, mağaza değerlendirmesi ve platform hizmetleri için.
- **Resmî ve harici web siteleri:** Kullanıcı tarafından açılan dış bağlantılar için.

YKS Asistan kişisel verilerinizi satmaz, kiralamaz veya reklam amacıyla paylaşmaz.

## 8. İzinler

YKS Asistan konum, kamera, mikrofon, rehber, SMS, fotoğraf veya dosya erişimi gibi hassas cihaz izinlerini talep etmez.

## 9. Çocuklar ve genç kullanıcılar

Uygulama YKS adaylarına yardımcı olmak için hazırlanmıştır. Kullanıcı hesabı oluşturulmadığı ve doğrudan kimlik bilgisi istenmediği için çocuklardan veya genç kullanıcılardan bilerek kimlik bilgisi toplanmaz.

## 10. Verilerin silinmesi

Cihazda saklanan sınav girişleri, manuel ÖSYM sonuçları ve tercih listesi gibi bilgiler uygulama içindeki temizleme/silme seçenekleriyle veya uygulama cihazdan kaldırılarak temizlenebilir.

Firebase’e gönderilen anonim katkı ve geri bildirim kayıtları hesapla ilişkilendirilmediği için bireysel bir kullanıcı hesabı üzerinden otomatik silme mekanizması bulunmaz. Silme veya gizlilik talebiniz olursa aşağıdaki iletişim adresinden bize ulaşabilirsiniz. Talebinizi değerlendirebilmemiz için mümkün olduğunca hangi veri türünü, yaklaşık gönderim zamanını ve varsa geri bildirim içeriğini belirtmeniz gerekebilir.

## 11. Güvenlik

Uygulama, veri toplamayı minimumda tutacak şekilde tasarlanmıştır. Gönüllü gönderimler Google Firebase altyapısı üzerinden iletilir ve saklanır. Buna rağmen hiçbir dijital iletim veya depolama yöntemi için mutlak güvenlik garantisi verilemez.

## 12. Politika değişiklikleri

Uygulamanın veri kullanımı değişirse bu Gizlilik Politikası güncellenir ve “Son güncelleme” tarihi yenilenir. Güncel metin bu sayfada yayımlanır.

## 13. İletişim

Gizlilik Politikası ile ilgili soru, talep veya geri bildirimleriniz için geliştiriciyle aşağıdaki e-posta adresinden iletişime geçebilirsiniz:

ariftazegullu.developer@gmail.com
