# Rapor

**Ad Soyad:Ali deniz Tüfekci**
**Numara:722**

## 1. UML Sınıf Diyagramı

![UML Sınıf Diyagramı](docs/uml-sinif-diyagrami.png)

## 2. Sınıflar, Özellikleri ve Metotları
<!-- Her sınıf için bir bölüm açın. Gerekirse sınıf ekleyin. -->

### Sınıf Adı:Kullanıcı

**Özellikler:**
-Bu class, kullanıcı bilgilerini ister,alır ve "private String" olarak kaydeder:ad,email,adres(not:adres bir "get" metdouna kaydedilir ki böylece her sipariş sonlandığında çekilebilsin.).Ayrıca Herhangi bir sipariş işlemi sonlandığında sonra hatırlayabilmek amaçlı olarak sipariş no' nun saklandığı "Sipariş numaraları" değişkeni de oluşturulur ve bu değişken , sipariş no.ları almak için "get" metodundan yararlanır.
**Metotlar:**
-Sipariş numaraları değişkenini gerektiğinde

### Sınıf Adı:Ürünler

**Özellikler:**
-Bu class, e-ticaret sitesindeki her bir ürünü ve özelliklerini(ürün adı,ürün açıklaması,ürün fiyatı,stok sayısı ve "ürünün kategori")  kayıtlı tutar.Bu sayede "sepet ve ürünler" class'ındaki filtre kullanılınca yalnızca istenilen kategorilerdeki ürünlerin gösterilmesi sağlanabilir.

**Metotlar:**
-1)"Get" metotları:İlerleyen class'larda ürünün ad,açıklama,fiyat,stok sayısı ve kategori özelliklerinin gerek kontrol ve uygunluk tespiti gerek kullanıcıya gösterme ve işlem yapma amaçlı bulunmasını sağlar.Böylece "private" olarak kaydedilmiş tüm bu özellikler bulundukları class'ın sınırlarından kurtulur ve diğer class'larda işlem görebilir.
 2)"this" anahtarı:Bu anahtar sayesinde class'ın içinde daha önceden tek tek ürünler için özelleştirilmeden, bir başka deyişle sadece "özellik şablonları" olarak bırakılmış bu 5 özelliğin tek tek her ürün için özelleştirilmesini ve en önemlisi, bu işlemin seri yapılmasını sağlar.
 3)"set" metotları:Her ürünün toplamda 2 tane özellikleri için kullanılacaktır:fiyat ve stok sayısı.Çünkü bu özelliklerin ilerleyen class'larda değişiklik gösterme ihtimalleri mevcuttur ve private oldukları için değiştirilmeleri "set" metodu gerektirmektedir. 

 ### Sınıf Adı:Sepet

**Özellikler:**
-Bu class,öncelikle malum kategorilerden oluşan bir filtre gösterir .Kullanıcı istediği kategorileri seçince "getKategori" metodu kullanılarak tüm ürünlerin kategorileri alınır,kontrol edilir ve sadece uyan ürünlerin diğer 4 özellikleri(ad,fiyat,açıklama,stok sayısı) "System.out.println(get metotları)" ile gösterilir.Ayrıca her ürünün altında "ekle" butonu mevcuttur ve bu butona basılması halinde "kaç tane" sorusu ekranda belirir ve girilen sayı kadar o ürün tipi sepete eklenir.Daha doğru bir ifade ile,"sepetteki ürünler" değişkenine ürünün adı eklenir;"sepet toplam maliyeti" adlı değişken girilen sayı x ürünmaliyeti kadar,"sepetegiren(ürünadı)" adlı değişken girilen sayı kadar ve "(ürünadı)sepetmaliyeti" adlı değişken de girilen sayı x ürün fiyatı kadar artar.Bu işlemler de yine değişkenlerin private olması sebebiyle "set" metodu kullanılarak yapılır.Ancak eğer "kaç tane" sorusuna karşılık girilen sayı o ürünün stok sayısından büyükse uyarı verir ve "System.out.println(get metodu)"komutu ile stok sayısı gösterilerek durumun müşteri açısından netlik kazanması sağlanır.Bu class'taki bir başka özellik de ekle butonunun zıttı olan çıkar butonudur ve bu butona tıklayınca aynı ekleme süreci tersine işleyerek ürünün adının ve maliyetinin "set" metotlarıyla silinmesi sağlanır.Ayrıca burada bahsedilen tüm değişkenler,"sipariş ve ödeme" adlı class'ta kullanılabilmek üzere "get" metotları ile kaydedilir. 

**Metotlar:**
-Bu class'ta birçok metot kullanılmışıtır ve bu metotlar sürecin neredeyse tamamını her işlemde etkilediği için ayrı bir "metotlar" bölümünden ziyade süreçle entegre bir şekilde "Özellikler" kısmında gösterilmiştir. Ayrıca her ne kadar "özellikler" kısmındaki açıklamayı çok uzatıp karmaşıklaştırmamak adına "this" anahtar sözcüğünün kullanıldığı durumlar belirtilmemiş olsa da "get" ve "set" metotlarıyla "spesifik olarak " ürünlerdeki özelliklerin çağrıldığı veya değiştirildiği durumlarda , hangi ürünün özelliklerine işlem uygulanacağının belirlenmesi için tabii ki de "this" kullanılmıştır.

### Sınıf Adı:Sipariş ve ödeme

**Özellikler:**
-Bu class, "get" metotlarını kullanarak "sepetteki ürünler","sepet toplam maliyeti" gösterilir. Ayrıca "Her bir üründen kaç tane olduğunu ve her bir ürünün toplam maliyetinin ne olduğunu bilmek ister misiniz?" şeklinde bir soru belirir ve eğer ekrandaki "Evet" butonu tıklanırsa  her bir ürün için "sepetegiren(ürünadı)" ve "(ürünadı)sepetmaliyeti" değişkenleri de yine "get" metoduyla bu class'a taşınır ve gösterilir.Sonrasında "sepetteki ürünleri içeren siparişinizi onaylıyor musunuz?" yazısı belirir ve eğer Evet butonu tıklanırsa kişinin banka hesap numarası istenip banka ile para akışını gerçekleştirerek alışveriş işlemi sonlanır. Sonrasında temel gereksinimler yerine getirilir:Siparişe rastgele bir sipariş no verilir ve bu sayede siparişin kişinin geçmişine işlenmesi sağlanır (get metoduyla),bu numara verilirken java "random" sınıfı kullanılır.Ayrıca teslimatta bir başka temel gereksinimdir ki bu da "get" metodu ile kullanıcı adres bilgisinin çağrılması ile çözüme kavuşturulur.

**Metotlar:**
-Bu class'ta birçok metot kullanılmışıtır ve bu metotlar sürecin neredeyse tamamını her işlemde etkilediği için ayrı bir "metotlar" bölümünden ziyade süreçle entegre bir şekilde "Özellikler" kısmında gösterilmiştir. Ayrıca her ne kadar "özellikler" kısmındaki açıklamayı çok uzatıp karmaşıklaştırmamak adına "this" anahtar sözcüğünün kullanıldığı durumlar belirtilmemiş olsa da "get" metotlarıyla "spesifik olarak " ürünlerdeki özelliklerin çağrıldığı  durumlarda , hangi ürünün özelliklerine işlem uygulanacağının belirlenmesi için tabii ki de "this" kullanılmıştır.

## 3. Sınıflar Arası İlişkiler
<!-- Hangi sınıf hangisiyle, nasıl bir ilişki içinde? Neden? -->
Yukarıda görüldüğü üzere toplamda 4 class mevcuttur.Bu 4 class'tan kullanıcı class'ı diğerleriyle en az etkileşime geçen class'tır çünkü herhangi bir alışveriş işleminde kullanıcının ad, email veya adres bilgisi en az ihtiyaç duyulan şeylerdendir.Bu "kullanıcı" class'ı sadece "sipariş ve ödeme" class'ı ile "adres bilgisi transferi " için etkileşime geçmiştir ve bu sayede eve teslim gerçekleştirilmiştir.Sonrasında gelen "ürünler" ve "sepet" class'ları ise tam aksine diğer class'larla en çok etkileşime geçen class'lardır çünkü ürün ve sipariş bilgilerini hem birbirlerine hem diğer class'lara süreç gereği çok kez aktaran ve işleyen class'lardır. Son olarak 4.class olan "sipariş ve ödeme" class'ı da özellikle sepet gösterimi gibi birçok veriyi topluca alan işlemler içermektedir ve bu veri alımlarını da 2 ve 3. class'lardan sağlamıştır.

## 4. Akış Diyagramı (Ürün seçiminden sipariş oluşturmaya)

![Akış Diyagramı](docs/akis-diyagrami.png)

## 5. Soruların Cevapları

**1. Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?**
Bir ürün , sepete belli sayılarda eklenip istendiğinde çıkarılabilmeli ve bu işlemler sonucunda sepetteki "ürün adları", "o üründen kaç tane olduğu ve o ürünün toplam maliyeti" , "toplam maliyet" gibi değişkenleri etkileyebilmelidir.

**2. Sepet neden doğrudan kullanıcı sınıfının içerisinde tutulmak zorunda değildir?**
Çünkü Kullanıcı sınıfının başlıca amacı , sepeti oluşturmak veya kullanıcı bilgilerini aynı class içinde sepete iletmekten ziyade Kullanıcının temel bilgilerini muhafaza etmek ve sipariş numaralarını kaydetmektir. Yani aslında sepet ve kullanıcı bilgileri arasında çok derin ve etkileşimli bir bağlantı yoktur.  

**3. Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?**
1)Sipariş dahilindeki ürünler , her bir üründen kaç tane olduğu, her bir ürün çeşidinin toplam maliyeti ve toplam sepet maliyeti.
2)Sipariş numarası.

**4. Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?**
Stok kontrolü direkt olarak 2 bileşenin sorumluluğundadır: stok sayısı ve o ürün çeşidinin sepete atılma sayısı

**5. Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?**
Aslında bence sipariş ve ödemeyi tek bir class olarak hazırlamak, aralarındaki derin bağ ve ortak noktalar düşünüldüğünde daha mantıklı olabilir. Çünkü bir kişinin neyi ne miktarda sipariş ettiğini görmesi (sipariş) ve bunu noktalandırması (ödeme) süreçleri birbirlerini çok düzgün bütünlerler.

**6. Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?**
Eğer kişinin yaptığı sipariş ve ödeme işlemi tamamen bitmiş , teslimat yola çıkmış ve sipariş numarası belirlenmiş ise tabii ki de fiyat sabit kalmalıdır. Ancak kişi daha ödemeyi bitirmemiş ve sipariş no belirlenmemişse fiyat değişmelidir.

## 6. Ek Görev (Opsiyonel): İndirim Kuponu
<!-- Hangi sınıfları değiştirirdiniz / eklerdiniz? Neden? -->
Eğer bir indirim kuponu senaryosunu düşünecek olursak, bence herhangi bir sınıf eklemeye gerek yok. Tek yapmak gereken, siparişi bitirme sorusu sorulmadan önce kişinin bir kuponunun bulunup bulunmadığını sorgulamak ve eğer varsa zaten "get" metotları ile class'a getirilmiş olan ürün maliyetlerini , kuponlara uygun olacak oranda değiştirmektir, bunu yaparken de "set" metodu kullanılabilir; Eğer yoksa işleme siparişi bitirme sorusu ve ödeme ile devam etmektir.
