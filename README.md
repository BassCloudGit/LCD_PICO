# LCD PICO (ESP32-S3, hw2.2) firmware dosyalari

Cihazlar WiFi guncellemesinde `bin/` altindaki, kendi surumlerinin adini tasiyan dosyayi indirir
(ornek: v2.0 cihaz `bin/LCD_PICO_sw2.0_hw2.2.ino.bin`). Yeni surum yayinlanirken binary, sahadaki
eski surumlerin dosya adlarinin hepsine konur; boylece her eski cihaz tek guncellemede en yeni surume gecer.

Su an (Aralik 2026) `bin/` altindaki butun dosyalar ve kokteki iki kopya ayni v2.1 derlemesidir.
Ayni icerikli dosyalar git'te tek kopya olarak saklanir, depo buyumez.
Adres kodda bilinmeyen eski surumler icin olasi adlarla (sw1.0-1.5, sw2.0; hw2.0-2.2) yedeklendi.

`merged/`: sifirdan yukleme icin tam flash imajlari.
