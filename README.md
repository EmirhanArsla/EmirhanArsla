# Emirhan Arslan

Gömülü yazılım geliştiriyorum: bellek koruması, gerçek zamanlı sistemler ve bunları test eden araçlar.

## Odak alanlarım

- Cortex-M33 MPU ile bellek izolasyonu
- FreeRTOS üzerinde bölütlenmiş (ARINC 653 prensipli) gerçek zamanlı sistemler
- C ile çekirdek ve sistem seviyesi kod
- Python ile doğrulama araçları, pytest ile test
- Uç durumlara ve bozuk girdiye karşı test yazmak

## Gömülü ve gerçek zamanlı sistemler

[Arinc653-APEX-Pico](https://github.com/Mali03/Arinc653-APEX-Pico): Raspberry Pi Pico 2 (RP2350, Cortex-M33) üzerinde FreeRTOS ile çalışan, ARINC 653 prensipleriyle bölütlenmiş gerçek zamanlı sistem. Beş kişilik ekipte bellek izolasyonunu yazdım:

- Partition'lara ayrılmış bellek için MPU yapılandırması (`kernel/mpu.c`, `mpu.h`) ve linker bölüm dosyaları
- Sistem yapılandırmasını doğrulayan Python aracı ve testleri

## Yazılım kalitesi

[IzKod](https://github.com/ahmetcolak16/IzKod): CSV sıkıştırma uygulaması, üç kişilik ekip. Flask tarafında yüklenen dosya için altı sıkıştırma düzeyini karşılaştıran `/compare` ucunu yazdım. 19 uç durumlu test CSV'si (BOM, tırnak içinde satır sonu, Windows-1254, bozuk veri) ve pytest ile gidiş-dönüş, bozulma ve Flask testlerini hazırladım.

## Diğer projeler

- [obsApp](https://github.com/EmirhanArsla/obsApp): JavaFX ve MongoDB ile ders ve not yönetimi uygulaması, katmanlı yapı (controller, dao, manager, model)
- [proje](https://github.com/EmirhanArsla/proje): C ile kelime benzerliği programı
- [Machine-Learning-Mushroom-Study](https://github.com/EmirhanArsla/Machine-Learning-Mushroom-Study): Mantar veri setinde altı sınıflandırma algoritmasının karşılaştırması

## English

Embedded software developer. I work on memory protection, real-time systems and the tools that test them. On a five-person team I wrote the MPU-based memory isolation for an ARINC 653-style partitioned RTOS on the Raspberry Pi Pico 2 (Cortex-M33, FreeRTOS), plus a Python configuration validator. On IzKod, a CSV compression app, I built the Flask comparison endpoint and its test suite. I write in C, Python and Java, and I'm open to embedded software roles and internships.
