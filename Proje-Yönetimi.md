# Proje Yönetimi

## CMake kullanımı

### CMake Nedir?

'CMake nedir?' i açıklamadan önce yazılım projesi nedir onu açıklamamız gerekir. Örneğin pi sayısını hesaplayan küçük bir c++ kodu derlendiğinde bize pi sayısını hesaplar ve gösterir. Bu küçük bir yazılım projesidir. Küçük yazılım projeleri bir dili öğrenmek için en iyi yöntemdir. Ama bizim gerçek dünya problemlerine çözüm bulmamız için genellikle orta veya büyük yazılım projeleri geliştirmemiz gerekir. Küçük bir proje ile Büyük bir proje arasında ciddi farklar vardır. Küçük projede gündeme gelmeyen bir çok kavram büyük projede vazgeçilmezdir.

Bunu bir örnek ile açıklayalım. Örneğin bir köpek kulübesi yapmak istediğimizi varsayalım. Eğer biraz marangozluk biliyorsak tek başımıza çok başımız ağrımadan bir kulübe yapabiliriz. Yaparken bir hata yaptık ve bunu sonda fark ettiysek. Kulübeyi baştan tekrar yapabiliriz. Yeniden başlamak çok büyük bir sıkıntı olmayacaktır.

Ama şimdi bir apartman yapmamız gerektiğini düşünelim. Köpek kulübesinin yapımında izlediğimiz stratejileri kullanabilir miyiz? Yoksa başka yöntemlere, başka kişilere, araçlara ihtiyacımız olacak mıdır? Örneğin beşinci kata geldiğinde kanalizasyon sisteminin unuttuğumuzu fark edersek ya da elektrik tesisatının yanlış hesaplandığını fark edersek ne yapabiliriz? Yeniden başlamak mümkün müdür ya da yeniden başlamanın maliyeti nedir?

Aynen bir apartman gibi büyük yazılım projeleri de küçük projelerde olmayan bazı ek kavramlara ihtiyacımız vardır.