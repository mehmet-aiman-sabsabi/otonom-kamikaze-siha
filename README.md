# Otonom Kamikaze SİHA Prototipi (Python + ESP32-CAM)

Sistem Analizi ve Tasarımı dersi kapsamında geliştirilen; görüntü işleme tabanlı otonom hedef tespit ve uçuş kontrol prototipidir.

## Proje Özeti
Bu proje, el yapımı B-2 tarzı fotoblok gövde üzerine entegre edilen **ESP32-CAM** modülü, servo motorlar ve ESC kontrollü ana motor ile yer kontrol istasyonu (GCS) arasındaki haberleşmeyi sağlar. Python tabanlı yer istasyonu, kameradan gelen canlı görüntüyü işleyerek hedef tespiti yapar ve uçuş kontrolcüsüne otonom manevra komutu gönderir.

## Donanım ve Prototip Görselleri

| B-2 Tarzı Fotoblok Gövde | ESP32 ve Devre Bağlantıları |
| :---: | :---: |
| ![Gövde](images/b2_airframe.jpg) | ![ESP32 Bağlantıları](images/esp32_wiring.jpg) |

| Fırçasız Motor, ESC ve Servo | Gövde İçi Elektronik Montajı |
| :---: | :---: |
| ![Motor ESC Servo](images/motor_esc_servo.jpg) | ![Gövde İçi Montaj](images/internal_assembly.jpg) |

## Klasör Yapısı
* `OtonomKamikaze.py` – OpenCV ve YOLOv8 tabanlı canlı görüntü işleme, hedef takibi ve yer kontrol istasyonu (GCS) betiği.
* `Kamikaze_Kamera_Yayini/` – ESP32-CAM modülü için düşük gecikmeli canlı video akışı (MJPEG stream) kodu.
* `Kamikaze_Ucus_Kontrolcusu/` – ESP32 üzerinde çalışan HTTP komut sunucusu, ESC motor ve servo kontrol yazılımı.
* `images/` – Prototipin fotoblok gövde, devre bağlantıları ve donanım montaj görselleri.

## Kullanılan Teknolojiler ve Donanım
* **Yazılım:** Python, OpenCV, Ultralytics YOLOv8, Requests, Arduino/C++ (ESP32)
* **Donanım:** ESP32-CAM, ESP32 Uçuş Kontrolcüsü, Servo Motorlar, ESC ve Ana Motor, B-2 Tipi Fotoblok Gövde

## Çalışma Mantığı
1. Ana motor çalışır durumda iken ESP32-CAM üzerinden Wi-Fi aracılığıyla yer kontrol ekranına (`Kamikaze GCS Ekrani`) canlı video akışı sağlanır.
2. `OtonomKamikaze.py` betiği, OpenCV ve YOLOv8 modeli ile gerçek zamanlı hedef tespiti ve 1.5 saniye hafızalı kilitlenme takibi yapar.
3. Hedef üzerinde 4 saniye kesintisiz kilitlenme sağlandığında uçuş kontrolcüsüne HTTP `/saldir` komutu gönderilerek dalış manevrası tetiklenir.

## Kurulum (Yer İstasyonu)
```bash
pip install ultralytics opencv-python requests
python OtonomKamikaze.py
```

> **Not:** Güvenlik nedeniyle ESP32 kodlarındaki Wi-Fi ağ adı (`ssid`) ve şifre (`password`) alanları yer tutucu olarak bırakılmıştır. Çalıştırmadan önce kendi ağ bilgilerinize ve yerel IP adreslerinize göre güncelleyiniz.
