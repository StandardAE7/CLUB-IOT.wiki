# Instalasi Anaconda & Python Library
**Pastikan kamera Anda sedang berjalan. Ikuti modul 1 untuk mengaktifkan kamera ESP32 lewat server.**


Agar streaming langsung video dapat dilihat di komputer kita, kita perlu menulis beberapa script Python yang memungkinkan kita mengambil frame dari video. Langkah pertama adalah menginstall Python. Buka python.org dan unduh Python versi 3.x.x (Lebih baik jika di atas 3.6). Kita download anaconda terlebih dahulu melalui link [berikut](https://repo.anaconda.com/archive/Anaconda3-2022.10-Windows-x86_64.exe). Ikuti langkah berikut.
1. Buka Installer lalu klik 'Next' dan di halaman berikutnya klik 'I Agree' jika Anda merasa setuju dengan persetujuan Anaconda

![image](https://user-images.githubusercontent.com/92637327/206000791-a46d2328-cbbb-4b89-b020-89e789de04aa.png)

![image](https://user-images.githubusercontent.com/92637327/206000937-b2b70714-dc11-4129-b026-2cf532d565a6.png)

2. Lalu pada halaman berikutnya, pilih install untuk semua user dengan mengklik "All Users".
![image](https://user-images.githubusercontent.com/92637327/206001117-87399f3b-977f-48ae-a774-9ee392d5317b.png)

3. Klik Next dan ikuti langkah sisanya lalu tunggu Anaconda terinstall.

4. Buka Anaconda Navigator dengan menuliskan keyword tersebut pada 'Start'
![image](https://user-images.githubusercontent.com/92637327/206001389-65d3f7cf-1647-4afa-812e-6cb7b86a5e75.png)

5. Buat environment baru dengan mengklik tombol 'Environments' pada bagian kolom kiri dan klik 'Create'.
<img width="1280" alt="image" src="https://user-images.githubusercontent.com/92637327/206001951-b790ca3a-331d-4cbf-94b5-a901ed96436f.png">

6. Silakan beri nama sesuka kalian (misal torch-env) dan set Python dengan versi 3.8.15 dan klik Create
![image](https://user-images.githubusercontent.com/92637327/206007057-c8fd9d45-2eb7-4ba6-b229-65b3b9bf80c9.png)

7. Pastikan Anda menggunakan environment Anda dengan mengecek apakah environment Anda sudah dipilih oleh Anaconda Navigator. Jika belum, maka klik environment yang barusan Anda buat (Sebagai contoh, disini saya menamai environment saya sebagai 'torch-env' dan sudah saya klik).
![image](https://user-images.githubusercontent.com/92637327/206002667-bde9974d-822e-4ce1-9442-e98ce7fa84ca.png)

8. Jalankan Jupyter Notebook dan buat file baru di folder yang kalian inginkan. Sebagai contoh, di documents.
<img width="1280" alt="image" src="https://user-images.githubusercontent.com/92637327/206007691-9c8cdc37-21b3-4062-a1f1-d09172b7bcb4.png">


9. Buat file Python3 yang baru. Ini akan memunculkan halaman di tab baru untuk Notebook Anda.
<img width="1280" alt="image" src="https://user-images.githubusercontent.com/92637327/206003401-ea609985-8b74-433d-81b2-4656a78e00b4.png">

10. Silakan namai notebooknya sesuka Anda (di sini saya namai ESP32). Maka akan muncul halaman kosong seperti ini.
# Program Python Untuk ESP32CAM Object Detection/Identification

Buka `Idle code editor` atau segala editor code untuk bahasa python. Copy line dibawah dan ganti bagian-bagian seperti yang diinstruksikan sebelumnya.

1. Silakan memasukkan code berikut pada sel pertama Notebook Anda!
```
!pip install opencv-python
!pip install requests
!pip install pytest-shutil
!pip install cvlib
!pip install tensorflow
```
Lalu jalankan sel dengan menggunakan Shift + Enter. Code tersebut bertujuan untuk menginstall library yang diperlukan, seperti OpenCV untuk library standar Computer Vision dan Tensorflow yakni library untuk Machine Learning yang disediakan oleh Google.

![image](https://user-images.githubusercontent.com/92637327/206004274-9396f38b-73fa-4b1f-bf9c-7aa72dc7b3f8.png)

2. Setelah itu, masukkan code berikut.
```
import cv2
import requests
import time
import shutil
import cvlib as cv
from cvlib.object_detection import draw_bbox

url='http://192.168.0.119' # Silakan ganti url ini dengan alamat server ESP32 kalian. Dapat dilihat setelah kalian menjalankan Camera Web Server.

while True:
    response=requests.get(f'{url}/capture?_cb={int(round(time.time() * 1000))}', stream=True)
    with open('img.png', 'wb') as out_file:
        shutil.copyfileobj(response.raw, out_file)
    image=cv2.imread('img.png')

    bbox, label, conf = cv.detect_common_objects(image)
    im = draw_bbox(image, bbox, label, conf)

    cv2.imshow('object_dectection',image)
    if cv2.waitKey (2) == 27:
        break
cv2.destroyAllWindows()
```
Lalu klik Shift + Enter untuk menjalankan program dalam sel.
![image](https://user-images.githubusercontent.com/92637327/206005062-650499ec-098b-4178-acb6-e0b3a00a528f.png)


3. Setelah sel tersebut berjalan, maka akan ada window yang menampilkan aplikasi object detection kita. Artinya selamat! Program Anda telah berhasil berjalan dengan baik.
![image](https://user-images.githubusercontent.com/92637327/206006443-d2f786df-aa57-4d6a-aef4-cfdca716bdfe.png)
