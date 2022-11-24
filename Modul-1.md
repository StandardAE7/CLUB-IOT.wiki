# Introduction to ESP32CAM and Setting Up Modules

Dirancang oleh Espressif Systems, ESP32 adalah seri sistem pada chip (SoC) berbiaya dan berdaya rendah dengan Wi-Fi & kemampuan Bluetooth mode ganda. Keluarga ESP32 mencakup chip ESP32-D0WDQ6 (dan ESP32-D0WD), ESP32-D2WD, ESP32-S0WD, dan sistem dalam paket (SiP) ESP32-PICO-D4. Pada komponen intinya, terdapat mikroprosesor Tensilica Xtensa LX6 dual-core atau single-core dengan clock rate hingga 240 MHz. ESP32 sangat terintegrasi dengan saklar antena built-in, RF balun, power amplifier, amplifier penerima kebisingan rendah, filter, dan modul manajemen daya. Mikrokontroler ini direkayasa untuk perangkat seluler, elektronik yang dapat dikenakan, dan aplikasi IoT. ESP32 mencapai konsumsi daya yang sangat rendah melalui fitur hemat daya termasuk gating jam beresolusi halus, beberapa mode daya, dan penskalaan daya dinamis. ESP32CAM secara sederhana adalah ESP32 yang dilengkapi dengan kamera OV2640 untuk mendeteksi gambar/video.

<p align="center">
  <img width="460" height="500" src="https://user-images.githubusercontent.com/92637327/203842101-b1025a3a-4f0c-47e1-b754-215b4dba5b8e.png">
</p>

Agar kita bisa menggunakan ESP32CAM, terdapat beberapa langkah yang perlu kalian lakukan terlebih dahulu. Pertama-tama, mari kita install **Arduino IDE** terlebih dahulu! Download Arduino IDE melalui website [berikut](https://www.nesabamedia.com/download-arduino-ide/download). 

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203843962-98f5093c-392d-4e5e-b27b-29757019e8f1.png">
</p>

Kemudian lakukan instalasi. Klik "I Agree" dan tunggu hingga instalasi selesai.

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203844347-b87e81db-3351-4b86-a703-ad15c9da3c74.png">
</p>

Setelah itu, buka aplikasi Arduino IDE lewat **Start**.

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203844712-cddc150e-f4e3-4420-a7ee-f9ce63298bb8.png">
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203844982-86c0e894-2b62-4eec-ab32-b1973a7e50da.png">
</p>


**Kerja bagus!** Kalian telah mencapai titik checkpoint pertama. Langkah selanjutnya adalah siapkan ESP32CAM dan kabel Micro-USB, lalu hubungkan ESP32CAM dengan laptop kalian menggunakan kabel tersebut. Klik File->Preferences.., lalu isi bagian "Additional boards manager URLs" dengan

`https://dl.espressif.com/dl/package_esp32_index.json`

Alternatif jika link di atas tidak bekerja:

`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203848440-094c407b-5806-456f-b055-3ed4b42c2fcf.png">
</p>


Kemudian, klik Tools->Board->Board Manager..., lalu kalian akan menemukan sebuah panel di sebelah kiri layar. Cari modul 'esp32' lalu install modulnya.

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203848726-60b628cd-bc1e-48d9-8403-2816ef2a3c5c.png">
</p>

Pilih port USB kalian (Sesuai dari port mana yang kalian gunakan di USB laptop). Setelah itu, buka kembali Tools->Board, lalu pilih esp32. Pilih AI Thinker ESP32-CAM dari berbagai opsi yang ada.

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203849130-d7af67cb-6873-4861-8969-11b172d79ecf.png">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203849169-f44c50d8-4419-410a-9a6d-aa0b192c2cd3.png">
</p>

Lalu, klik File->Examples->ESP32->Camera->CameraWebServer untuk mengetes kamera kalian. Nanti akan ditampilkan beberapa source code. Yang kalian tinjau adalah file CameraWebServer.ino dan camera_pins.h. Pada bagian `const char* ssid` dan `const char* password`, isi dengan nama WiFi yang kalian gunakan beserta passwordnya. Pastikan namanya sama!

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203849415-74dde866-f4bd-43d3-b514-ffd80aa2a461.png">
</p>

Terakhir, klik tombol (->) pada bagian kiri atas untuk mengupload code kalian pada ESP32 untuk dikomputasikan. Setelah itu, klik tombol 'Serial Monitor' pada bagian kanan atas dan ubah kolom paling kanan menjadi 115200 baud (bersesuaian dengan angka di baris ke-28 pada file CameraWebServer.ino).

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203849973-3223008e-8b36-4482-9190-04185c3c108a.png">
</p>
<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203850091-bba552c3-702a-44ff-b897-01c33e5b7651.png">
</p>

Copy alamat host yang ditampilkan (Dalam gambar tersebut adalah http://10.15.42.188) pada browser kalian. Jika error, cobalah untuk mengganti baris ke-3 hingga ke-19 dari file `camera_pins.h` dengan code berikut.
```
#define PWDN_GPIO_NUM     32
#define RESET_GPIO_NUM    -1
#define XCLK_GPIO_NUM      0
#define SIOD_GPIO_NUM     26
#define SIOC_GPIO_NUM     27

#define Y9_GPIO_NUM       35
#define Y8_GPIO_NUM       34
#define Y7_GPIO_NUM       39
#define Y6_GPIO_NUM       36
#define Y5_GPIO_NUM       21
#define Y4_GPIO_NUM       19
#define Y3_GPIO_NUM       18
#define Y2_GPIO_NUM        5
#define VSYNC_GPIO_NUM    25
#define HREF_GPIO_NUM     23
#define PCLK_GPIO_NUM     22
```

Jika berhasil, kalian akan melihat tampilan dari camera ESP32CAM pada web server kalian. Selamat mencoba!!

<p align="center">
  <img src="https://user-images.githubusercontent.com/92637327/203850673-92ed2f90-b7fc-4dda-abe9-7f6b73b092c4.png">
</p>

Pada modul berikutnya, kita akan menambahkan fitur Image Recognition dan Computer Vision pada ESP32CAM kita dengan menggunakan API yang disediakan oleh [Clarifai](https://www.clarifai.com). So, stay tuned and keep your spirit up!