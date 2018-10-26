1. Üst menüden New Project seçeneği seçilir.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_1.png)

2. Gelen ekranda proje adı ve kodların yer alacağı proje dosya yolu seçilir. 

3. STMicroelectronics altından STM32F407 ve onun altından STMM32F407VG seçilir. Bu ayarlar Discovery kartı için geçerlidir. Eğer burada STMicroelectronics bölümü yoksa packlarden eklemek gerekir. 
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_2.png)

4. Gelen ekranda proje için gerekli modüller seçilir. Her proje için aşağıdaki modüllerin sçeilmesi gereklidir. 
    * CMSIS altından DSP ve CORE 
    * Device altından Startup
    * StdPerphDrivers altından Framework

![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_3.png)

5. Bu işlemler yapıldıktan sonra proje dosyası oluşturulmuş olur. Oluşturulan projeye main c dosyasını eklemek için sol taraftaki klasörler bölümünden Source Group 1 Klasörüne sağ tıklanarak Add New Item... seçeneği seçilir. Gelen ekranda C Files seçeneği seçilerek alt taraftan isim girilir.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_4.png)
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_5.png)

6. C dosyası oluşturulduktan sonra kod yazma bölümüne sağ tıklanarak stm32f4xxx.h dosyası include edilir ve boş bir main fonksiyonu oluşturulur. Fonksiyonun ardından boş bir satır bırakmak önemlidir yoksa warning mesajı dönecektir. 
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_6.png)

7. Proje dosyaları oluşturma işlemleri bittikten sonra program ayarları ve dabug ayarları için üst taraftaki options butonuna tıklanılır.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_7.png)

8. Gelen ekranda Target altında Xtal 8.0 yazılır.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_8.png)

9. C/C++ menüsü altında Define girişine aşağıdaki kodlar girilir ve Include Path altındna proje yolu seçilir.
> USE_STDPERIPH_DRIVER, STM32F4XX, HSE_VALUE=8000000

![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_9.png)

10. Utilities menüsü altından Use Debug Driver onayı kaldırılır, sol tarafta aktifleşen menüden ST-Link Debugger seçilir ve Settings butonuna tıklanılır.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_10.png)

11. Açılan pencereden Reset and Run seçilir. Eğer ilk kez proje açılıyorsa Discovery kartın görünürlüğünü test etmek için bu pencere içerisinde Setting menüsüne girilir. Debug cihazı olarka SW seçiliyse sağ tarafta Discovery cihazın tanındığı görülmelidir. Eğer orada cihaz görülmüyorsa driver kurulumunda sorun olmuş olabilir.

12. Onayı kaldırılılan Use Debug Driver tekrar onaylanır ve üst taraftan Debug menüsüne girilir. Burada sağ üstte ST-Link Debugger seçilir ve ardından OK butonuna tıklanarak ayar işlemleri bitirilir.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_11.png)

14. Eğer Hex dosyası oluşturulmak isteniyorsa Output menüsünden Create Hex File seçeneği aktif hale geitirilir.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/hex_file.png)


13. İşlemler bittikten sonra yapılan ayarları kontrol etmek için sol üstteki Build butonuna tıklanılır. Eğer her şey doğru yapıldıysa 0 Warning ve 0 Error mesajı dönmesi gerekir.
![](https://github.com/Bisbiliroglu/stm32f4_standard_peripheral_examples/blob/master/proje_olusturma_images/keil_12.png)




