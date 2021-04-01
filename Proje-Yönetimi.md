# Proje Yönetimi
'CMake nedir?' i açıklamadan önce yazılım projesi nedir onu açıklamamız gerekir. Örneğin pi sayısını hesaplayan küçük bir c++ kodu derlendiğinde bize pi sayısını hesaplar ve gösterir. Bu küçük bir yazılım projesidir. Küçük yazılım projeleri bir dili öğrenmek için en iyi yöntemdir. Ama bizim gerçek dünya problemlerine çözüm bulmamız için genellikle orta veya büyük yazılım projeleri geliştirmemiz gerekir. Küçük bir proje ile Büyük bir proje arasında ciddi farklar vardır. Küçük projede gündeme gelmeyen bir çok kavram büyük projede vazgeçilmezdir.

Bunu bir örnek ile açıklayalım. Örneğin bir köpek kulübesi yapmak istediğimizi varsayalım. Eğer biraz marangozluk biliyorsak tek başımıza çok başımız ağrımadan bir kulübe yapabiliriz. Yaparken bir hata yaptık ve bunu sonda fark ettiysek. Kulübeyi baştan tekrar yapabiliriz. Yeniden başlamak çok büyük bir sıkıntı olmayacaktır.

Ama şimdi bir apartman yapmamız gerektiğini düşünelim. Köpek kulübesinin yapımında izlediğimiz stratejileri kullanabilir miyiz? Yoksa başka yöntemlere, başka kişilere, araçlara ihtiyacımız olacak mıdır? Örneğin beşinci kata geldiğinde kanalizasyon sisteminin unuttuğumuzu fark edersek ya da elektrik tesisatının yanlış hesaplandığını fark edersek ne yapabiliriz? Yeniden başlamak mümkün müdür ya da yeniden başlamanın maliyeti nedir?

Aynen bir apartman gibi büyük yazılım projeleri de küçük projelerde olmayan bazı ek kavramlara ihtiyacımız vardır.

Bazı Kavramlar: Birden fazla kaynak dosyasından oluşan yazılım proje dosyaları. Proje türleri, statik kütüphaneler, dinamik kütüphaneler, Çoklu proje derleme, farklı donanımlar için proje derleme, test yönetimi, proje dağıtımı (Project Deployment)

Daha ileri düzeyde kavramlar: Otomatik Build, Continious Integration
## CMake Nedir?
Bir çok kaynak dosyasını içeren bir yazılım projesinde nasıl bu dosyaları birlikte derlenmesi, derleme ayarlarının tutulması için proje dosyaları varsa CMake birden fazla yazılım projesi içeren büyük projelerin projesi diyebiliriz. Hatta CMake yukarıda yazılı bir çok kavramı otomatikleştiren, tek yerden yönetimini sağlayan, hatta son yıllarda eklenen yeni özellikleri ile proje derleme öncesi otomatik dosya indirme yapabilen, testleri gerçekleştirebilen bir geliştirme aracıdır. 
## CMake kullanımı
### Gerekli Araçlar (C++ Windows 10 x64 için)
CMake kullanmak için CMake kurulumu ve bir text editör ve Compiler yeterli olsa da geliştirmeyi daha kolay hale getirmek için

- CMake (https://github.com/Kitware/CMake/releases/download/v3.20.0/cmake-3.20.0-windows-x86_64.msi)

- MinGW-w64 [(download)](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/8.1.0/threads-posix/seh/x86_64-8.1.0-release-posix-seh-rt_v6-rev0.7z/download)

- Visual Studio Code ve eklentileri (https://code.visualstudio.com/)

- C/C++ Extension

- CMake Extension

- CMake Tools Extension

## Başlangıç
CMake ile başlamak için bir text dosyası yeterlidir.
Boş bir dizin yarattıktan sonra dosya gezgininde sağ klik ile 'VSCode ile aç'ı seçiyoruz.

**CMakeLists.txt** dosyasını yaratıyoruz.

> Dikkat ! CMakeLists.txt dosyasının ismindeki karakterlerin büyük ve küçüklüğüne dikkat edin!

Ardından bu dosyaya şu temel üç satırı ekliyoruz.

```
cmake_minimum_required(VERSION 3.0)

project(Test1)

add_executable(Test1 main.cpp)
```

cmake_minimum_required(VERSION 3.0) adı üstünde bu dosyanın derlenmesi için gerekli minimum cmake  sürümünü belirtir.

project(Test1) derlenecek sonuç projemizin adını belirler.

add_executable(Test1 main.cpp) projemizin bir uygulama olduğunu ve kaynak dosyalarını belirtir.

Kaynak dosyası olarak main.cpp adında bir dosyayı CMakeLists.txt ile aynı yere yaratırız ve içine aşağıdaki örnek kodu koyarız.

```
#include <iostream>
int main()
{     
    std::cout << "Hello World!\n";
}
```