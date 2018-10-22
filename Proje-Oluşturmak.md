Keil programı kullanarak proje oluşturmak için program açıldıktan sonra aşağıdaki adımlar izlenmelidir. 
1. Üst menüden new project sekmesi seçilir.
![](https://ibb.co/iv0gFq)

2. Yazılan kodların kaydolacağı ve gerekli kütüphanelerin oluşturulacağı proje dosya yolu seçilir ve adı girilir.
3. STM Microelectronics altından STM32F407 ve altından stm32f407vg seçilir. Bu ayarlar Discovery kartı için geçerlidir.
Eğer burada STM Microelectronics bölümü yoksa packlerden eklemek gerekir. 
![](https://ibb.co/mP6z1V)

4. Gelen ekrandan proje için gerekli modüller seçilir. Ancak her proje için aşağıdaki modüller mutlaka seçilecektir.
   * CMSIS altından DSP ve CORE
   * Device altından Startup
   * StdPeriphDrivers altından Framework
![](https://ibb.co/hJ26gV)

5. Seçimler yapıldıktan sonra proje dosyası oluşacaktır. C kodlarını yazmak için sol taraftan Source Group 1 kalsörüne sağ tıklanarak Add New Item... seçeneği ile dosya ekleme ekranı açılır.
![](https://ibb.co/jEYq8A) 
Gelen ekranda C File seçeneği seçilir. 
![](https://ibb.co/eWbovq)

6. C dosyası içerisinde sağ tıklayarak stm32f4xx.h dosyası  include edilir ve boş bir main fonksiyonu yazılır. Yazılan kodun son satırının boş olması önemlidir. Yoksa warning mesajı döner
![](https://ibb.co/e0VFaq)

7. Debug ve Program yükleme ayarları yapmak için üst menü butonlarından options butonuna tıklanılır. 
![](https://ibb.co/itXiTA)

8. Gelen ekranda Target menüsü altında Xtal değeri 8.0
![](https://ibb.co/iAVFaq)

9. C/C++ Menüsü altında Define içeriğine 
> USE_STDPERIPH_DRIVER, STM32F4XX, HSE_VALUE=8000000
yazılır ve Include Path altındna proje yolu seçilir.
![](https://ibb.co/kjs6gV)

10. Utilities menüsü altından Use Debug Driver onayı kaldırılır, sol tarafında STLink Debugger seçilir ve Settings butonuna basılır.
![](https://ibb.co/dfL3TA)

11. Gelen ekranda Reset and Run onaylanır ve pencere kapatılır.Daha önce onayı kaldırılan Use Debug Driver  tekrar onaylanır ve Debug menüsüne gidilir.

12. Debug menüsü altında sağ üstte Debugger olarak ST-Link Debugger seçilir ve OK tıklanarak options penceresi kapatılır.
![](https://ibb.co/bXfgFq)

13.Tüm ayarlar yapıldıktan sonra kod sol üstte build butonuna tıklanarak kontrol edilir ve altta hata ve uyarı olmadığı gözlenir.
![](https://ibb.co/hDie1V)





