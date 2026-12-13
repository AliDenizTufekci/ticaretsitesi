# Rapor

**Ad Soyad:Ali deniz Tüfekci**
**Numara:722**

## 1. UML Sınıf Diyagramı

![UML Sınıf Diyagramı](docs/uml-sinif-diyagrami.png)

## 2. Sınıflar, Özellikleri ve Metotları
<!-- Her sınıf için bir bölüm açın. Gerekirse sınıf ekleyin. -->

### Sınıf Adı:Kullanıcı

**Özellikler:**
-Bu class, kullanıcı bilgilerini ister,alır ve "private String" olarak kaydeder:ad,email,adres.

**Metotlar:**
-YOK.

### Sınıf Adı:Ürünler

**Özellikler:**
-Bu class, e-ticaret sitesindeki her bir ürünü ve özelliklerini(ürün adı,ürün açıklaması,ürün fiyatı,stok sayısı ve ürünün kategorisi) kategoriler halinde kayıtlı tutar.Bu sayede "sepet ve ürünler" class'ındaki filtre kullanılınca yalnızca istenilen kategorilerdeki ürünlerin gösterilmesi sağlanabilir.

**Metotlar:**
-1)"Get" metotları:İlerleyen class'larda ürünün ad,açıklama,fiyat,stok sayısı ve kategori özelliklerinin gerek kontrol ve uygunluk tespiti gerek kullanıcıya gösterme ve işlem yapma amaçlı bulunmasını sağlar.Böylece "private" olarak kaydedilmiş tüm bu özellikler bulundukları class'ın sınırlarından kurtulur ve diğer class'larda işlem görebilir.
 2)"this" anahtarı:Bu anahtar sayesinde class'ın içinde daha önceden tek tek ürünler için özelleştirilmeden, bir başka deyişle sadece "özellik şablonları" olarak bırakılmış bu 5 özelliğin tek tek her ürün için özelleştirilmesini ve en önemlisi, bu işlemin seri yapılmasını sağlar.
 3)"set" metotları:Her ürünün toplamda 2 tane özellikleri için kullanılacaktır:fiyat ve stok sayısı.Çünkü bu özellikler ilerleyen class'larda değişiklik göstermeye mahkumdurlar ve private oldukları için değiştirilmeleri "set" metodu gerektirmektedir. 

## 3. Sınıflar Arası İlişkiler
<!-- Hangi sınıf hangisiyle, nasıl bir ilişki içinde? Neden? -->


## 4. Akış Diyagramı (Ürün seçiminden sipariş oluşturmaya)

![Akış Diyagramı](docs/akis-diyagrami.png)

## 5. Soruların Cevapları

**1. Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?**


**2. Sepet neden doğrudan kullanıcı sınıfının içerisinde tutulmak zorunda değildir?**


**3. Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?**


**4. Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?**


**5. Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?**


**6. Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?**


## 6. Ek Görev (Opsiyonel): İndirim Kuponu
<!-- Hangi sınıfları değiştirirdiniz / eklerdiniz? Neden? -->

