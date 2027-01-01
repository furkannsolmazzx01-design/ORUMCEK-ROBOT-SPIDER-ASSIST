<p align="center">
  <img src="docs/dort_bacak_crop.jpeg" alt="SPIDER ASSIST - Dört Bacaklı Robot" width="700">
</p>

# SPIDER ASSIST (Dört Bacaklı Robot)

Bu proje, her bacağında iki eklem (**Coxa** ve **Tibia**) bulunan ve toplam 8 servo motor ile hareket eden dört bacaklı (**quadruped**) bir robotun donanım, 3B mekanik tasarım ve yazılım altyapısını içermektedir. Sistem, **ESP32** mikrodenetleyicisi üzerinden **Bluetooth Low Energy (BLE)** protokolü ile haberleşmekte ve **Python** tabanlı bir masaüstü arayüzü ile kontrol edilmektedir.

## Demo Video

Robotun çalışma videosunu izlemek için: [YouTube Demo Videosu](https://www.youtube.com/watch?v=8QM3omB4kXw)

## Proje Amacı

Bu projenin temel amacı, hareket kısıtlılığı yaşayan bireylerin çevresel bağımsızlıklarını artırmak üzere; Bluetooth Low Energy (BLE) üzerinden uzaktan kontrol edilebilen, otonom engel algılama refleksine sahip, 8 serbestlik dereceli (8-DOF) bir masaüstü mekatronik robot asistan geliştirmektir. Kullanıcı dostu bir arayüz ile mekatronik donanımı birleştirerek, engelli bireylerin asgari fiziksel eforla kısıtlı alanlarda güvenli erişim ve kontrol sağlamalarına olanak tanımayı hedefler.

## Proje Özellikleri

- **Kablosuz Kontrol:** BLE (Bluetooth Low Energy) teknolojisi kullanılarak düşük gecikmeli, asenkron motor kontrolü.
- **Engelden Kaçma Otonomisi:** HC-SR04 ultrasonik sensörü ile 15 cm altındaki engellerin tespiti; engel algılandığında motorlar durdurulur ve arayüze anlık uyarı gönderilir.
- **Yumuşak Hareket Algoritması (Smooth Kinematics):** Servo motorların ani akım çekmesini ve mekanik hasar görmesini önlemek amacıyla `yumusakHareket` fonksiyonu ile kademeli açı geçişleri.
- **Güç Tasarrufu:** Robot durur pozisyondayken PWM sinyalleri kesilerek motorlar serbest bırakılır (`motorlariSerbestBirak`), böylece aşırı ısınma ve gereksiz güç tüketimi önlenir.
- **Kullanıcı Arayüzü (GUI):** Python `Tkinter` ve `Bleak` kütüphaneleriyle geliştirilmiş, klavye kısayollarını `(W: İleri, S: Geri, X: Dur)` destekleyen asenkron masaüstü kontrol yazılımı.

## Donanım Gereksinimleri

- 1x ESP32 (veya ESP32-S3) Mikrodenetleyici
- 1x PCA9685 16-Kanal PWM Servo Sürücü Modülü (I2C Adresi: `0x40`)
- 8x Servo Motor (SG90, MG90S vb.)
- 1x HC-SR04 Ultrasonik Mesafe Sensörü
- 1x XL4015 Voltaj Düşürücü (Buck)
- 1x 3.3V-5V Lojik Dönüştürücü
- 2x 18650 Li-ion Pil (Sistem güç kaynağı)

## Devre Şeması

![SPIDER ASSIST Devre Şeması](docs/şema.jpeg)

## 3B Baskı ve Mekanik Tasarım

Robotun gövde ve eklem parçalarına ait tüm `.stl` uzantılı 3B model dosyaları `3d_models/` klasöründe yer almaktadır. Üretim için standart **PLA** malzeme ve dayanıklılık/ağırlık dengesi açısından **%30 doluluk (infill)** oranı önerilir.

## Klasör Yapısı

```text
ORUMCEK-ROBOT-SPIDER-ASSIST/
├── 3d_models/                      # Baskıya hazır .stl gövde ve eklem parçaları
├── docs/                           # Robot fotoğrafları ve devre şeması
├── firmware/esp32_robot_control/   # ESP32 Arduino kodu (.ino)
├── software/python_ble_gui/        # Python BLE masaüstü kontrol arayüzü (controller.py)
├── .gitignore
├── LICENSE
└── README.md
```

## Kullanılan Teknolojiler ve Kütüphaneler

**Gömülü Yazılım (C++ / Arduino IDE):**
- `Wire.h` — I2C iletişimi
- `Adafruit_PWMServoDriver.h` — PCA9685 kontrolü
- `BLEDevice.h`, `BLEServer.h`, `BLEUtils.h`, `BLE2902.h` — Bluetooth Low Energy protokolü

**Masaüstü Yazılımı (Python):**
- `tkinter` — Grafiksel kullanıcı arayüzü (GUI)
- `asyncio` & `threading` — Asenkron BLE haberleşmesi ve arayüz tepkiselliği
- `bleak` — Platform bağımsız BLE istemci bağlantısı

## Kurulum ve Çalıştırma

### 1. Mikrodenetleyicinin Programlanması
1. Arduino IDE üzerinde ESP32 kart paketinin yüklü olduğundan emin olun.
2. `Adafruit PWM Servo Driver Library` kütüphanesini kütüphane yöneticisinden kurun.
3. `firmware/esp32_robot_control/esp32_robot_control.ino` dosyasını ESP32 kartınıza yükleyin.

### 2. Python Arayüzünün Kurulumu
Gerekli kütüphaneyi kurun (`asyncio` Python ile yerleşik olarak gelir):

```bash
pip install bleak
```

### 3. Arayüzün Başlatılması
`software/python_ble_gui` dizinine gidin ve kontrol arayüzünü çalıştırın:

```bash
cd software/python_ble_gui
python controller.py
```

### 4. Robota Bağlanma ve Kontrol
Arayüz açıldığında **"Bluetooth ile Robota Bağlan"** butonuna tıklayarak eşleşmeyi tamamlayın. Klavye kısayolları `(W: İleri, S: Geri, X: Dur)` veya ekrandaki butonlar aracılığıyla robotu kontrol edebilirsiniz.

## Proje Ekibi

| Ekip Üyesi | Rol | Sorumluluklar |
| :--- | :--- | :--- |
| **[Furkan Solmaz](https://github.com/furkannsolmazzx01-design)** | Proje Lideri & Proje Yürütücüsü | Taslak aşamasında robot çizimleri, 3B parça baskıları (Fusion), motor yerleşimi için 3B baskı parçalarının uyarlanması (Elif ile birlikte), Bluetooth (BLE) ve Python ile bilgisayar kontrollü robot entegrasyonu, teknik dokümantasyon ve mühendislik defteri |
| **[Elif Nur Demirezen](https://github.com/elifnurdemirezen4-oss)** | Ekip Üyesi & Proje Yürütücüsü | Motorların stabilizasyonu ve çalışır duruma getirilmesi, motor yerleşimi için 3B baskı parçalarının uyarlanması (Furkan ile birlikte) |

## Lisans

Bu proje MIT Lisansı ile lisanslanmıştır. Ayrıntılar için `LICENSE` dosyasına göz atabilirsiniz.
