# Menginstal Library ESP32CAM
Di sini kita tidak akan menggunakan contoh Camera Web Server, melainkan proses streaming lainnya. Oleh karena itu kita perlu menambahkan beberapa library ESP32 yang lain. Library esp32cam menyediakan API berorientasi objek untuk menggunakan kamera OV2640 pada mikrokontroler ESP32. Ini adalah wrapper dari library kamera esp32.

![image](https://user-images.githubusercontent.com/92637327/205453308-ef4318d1-057a-4170-ad63-e7e0960b75f6.png)

Buka Tautan Github [berikut](https://github.com/yoursunny/esp32cam) dan download library (zip) seperti pada gambar di atas.

Setelah diunduh, tambahkan zip library ini ke Folder Arduino library. Untuk melakukannya ikuti langkah-langkah berikut:

`Open Arduino -> Sketch -> Include Library -> Add .ZIP Library… -> Navigate to downloaded zip file -> add`

# Source Code/Program Untuk Modul ESP32CAM

Berikut adalah source code untuk Object Detection & Identification dengan ESP32CAM & OpenCV. Salin kode ini dan paste di Arduino IDE kalian.

``` #include <WebServer.h>
#include <WiFi.h>
#include <esp32cam.h>
 
const char* WIFI_SSID = "ssid";
const char* WIFI_PASS = "password";
 
WebServer server(80);
 
 
static auto loRes = esp32cam::Resolution::find(320, 240);
static auto midRes = esp32cam::Resolution::find(350, 530);
static auto hiRes = esp32cam::Resolution::find(800, 600);
void serveJpg()
{
  auto frame = esp32cam::capture();
  if (frame == nullptr) {
    Serial.println("CAPTURE FAIL");
    server.send(503, "", "");
    return;
  }
  Serial.printf("CAPTURE OK %dx%d %db\n", frame->getWidth(), frame->getHeight(),
                static_cast<int>(frame->size()));
 
  server.setContentLength(frame->size());
  server.send(200, "image/jpeg");
  WiFiClient client = server.client();
  frame->writeTo(client);
}
 
void handleJpgLo()
{
  if (!esp32cam::Camera.changeResolution(loRes)) {
    Serial.println("SET-LO-RES FAIL");
  }
  serveJpg();
}
 
void handleJpgHi()
{
  if (!esp32cam::Camera.changeResolution(hiRes)) {
    Serial.println("SET-HI-RES FAIL");
  }
  serveJpg();
}
 
void handleJpgMid()
{
  if (!esp32cam::Camera.changeResolution(midRes)) {
    Serial.println("SET-MID-RES FAIL");
  }
  serveJpg();
}
 
 
void  setup(){
  Serial.begin(115200);
  Serial.println();
  {
    using namespace esp32cam;
    Config cfg;
    cfg.setPins(pins::AiThinker);
    cfg.setResolution(hiRes);
    cfg.setBufferCount(2);
    cfg.setJpeg(80);
 
    bool ok = Camera.begin(cfg);
    Serial.println(ok ? "CAMERA OK" : "CAMERA FAIL");
  }
  WiFi.persistent(false);
  WiFi.mode(WIFI_STA);
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }
  Serial.print("http://");
  Serial.println(WiFi.localIP());
  Serial.println("  /cam-lo.jpg");
  Serial.println("  /cam-hi.jpg");
  Serial.println("  /cam-mid.jpg");
 
  server.on("/cam-lo.jpg", handleJpgLo);
  server.on("/cam-hi.jpg", handleJpgHi);
  server.on("/cam-mid.jpg", handleJpgMid);
 
  server.begin();
}
 
void loop()
{
  server.handleClient();
}
```

Sebelum upload code, kalian harus membuat sedikit perubahan pada code kalian. Ubah variabel SSID dan kata sandi dan sesuai dengan jaringan WiFi yang kalian pakai.

Sekarang compile dan upload ke Board ESP32CAM. Tetapi selama mengunggah, Anda harus mengikuti beberapa langkah setiap saat.

* Pastikan pin IO0 disingkat dengan ground ketika sudah menekan tombol upload.
* Jika Anda melihat titik dan garis saat mengunggah segera tekan tombol reset
* Setelah kode terupload, lepas pin shorting I01 dengan Ground dan tekan tombol reset sekali lagi.
* Jika output Serial monitor masih belum ada maka tekan kembali tombol reset.

Jika berhasil akan muncul gambar seperti ini.

![image](https://user-images.githubusercontent.com/92637327/205453673-bf8b1305-e0b6-4d8e-bf04-dc9b6c37c0f2.png)

# Instalasi Python Library

Agar streaming langsung video dapat dilihat di komputer kita, kita perlu menulis beberapa script Python yang memungkinkan kita mengambil frame dari video. Langkah pertama adalah menginstall Python. Buka python.org dan unduh Python versi 3.x.x (Lebih baik jika di atas 3.6).

Setelah mengunduh, install Python.
Kemudian Buka command prompt dan install NumPy, OpenCV dan cvlib library.

* ketik: `pip install numpy` dan tekan enter setelah instalasi selesai.
* ketik: `pip install opencv-python` dan tekan enter.
* ketik: `pip install cvlib` dan tekan enter, tutup command prompt.

Dalam kode python di sini, kita telah menggunakan urllib.request untuk mengambil frame dari URL dan library untuk pemrosesan gambar adalah OpenCV. Untuk deteksi Objek, kita menggunakan pustaka Cvlib yang menggunakan model AI untuk mendeteksi objek. Karena seluruh proses membutuhkan daya pemrosesan yang besar, maka kita menggunakan multiprocessing yang menggunakan banyak core dari CPU.

# Program Python Untuk ESP32CAM Object Detection/Identification

Buka `Idle code editor` atau segala editor code untuk bahasa python. Copy line dibawah dan ganti bagian-bagian seperti yang diinstruksikan sebelumnya.

```
import cv2
import matplotlib.pyplot as plt
import cvlib as cv
import urllib.request
import numpy as np
from cvlib.object_detection import draw_bbox
import concurrent.futures
 
url='http://192.168.10.162/cam-hi.jpg'
im=None
 
def run1():
    cv2.namedWindow("live transmission", cv2.WINDOW_AUTOSIZE)
    while True:
        img_resp=urllib.request.urlopen(url)
        imgnp=np.array(bytearray(img_resp.read()),dtype=np.uint8)
        im = cv2.imdecode(imgnp,-1)
 
        cv2.imshow('live transmission',im)
        key=cv2.waitKey(5)
        if key==ord('q'):
            break
            
    cv2.destroyAllWindows()
        
def run2():
    cv2.namedWindow("detection", cv2.WINDOW_AUTOSIZE)
    while True:
        img_resp=urllib.request.urlopen(url)
        imgnp=np.array(bytearray(img_resp.read()),dtype=np.uint8)
        im = cv2.imdecode(imgnp,-1)
 
        bbox, label, conf = cv.detect_common_objects(im)
        im = draw_bbox(im, bbox, label, conf)
 
        cv2.imshow('detection',im)
        key=cv2.waitKey(5)
        if key==ord('q'):
            break
            
    cv2.destroyAllWindows()
 
 
 
if __name__ == '__main__':
    print("started")
    with concurrent.futures.ProcessPoolExecutor() as executer:
            f1= executer.submit(run1)
            f2= executer.submit(run2)
```

Disini kita harus mengganti IP address dengan IP pada Arduino Serial Monitor. Untuk pertama kalinya mungkin ia akan menginstal beberapa file jika tidak ada. Setelah itu, kita dapat melihat dua jendela bernama transmisi langsung dan terdeteksi terlihat. Pada jendela yang terdeteksi, seseorang dapat melihat kelas objek yang terdeteksi berbeda karena di sekitarnya terlihat kotak berwarna berbeda.

![image](https://user-images.githubusercontent.com/92637327/205454092-32948a1d-2031-4c3c-9994-d99a9da65ed1.png)

Referensi: https://how2electronics.com/esp32-cam-based-object-detection-identification-with-opencv/