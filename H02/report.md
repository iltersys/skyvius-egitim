
# H02: Otopilot, Haberlesme ve Programlama Kutuphaneleri

## 1. Sistem Bilesenleri

| Bilesen | Siniflandirma | Gorevi |
|---|---|---|
| Pixhawk | Donanim | Otopilot yaziliminin calistigi ucus kontrol kartidir. |
| PX4 | Yazilim (Otopilot) | Sensor verilerini isler, ucus kontrolunu ve ucus modlarini yonetir. |
| MAVLink | Haberlesme Protokolu | Drone ile yer kontrol istasyonu ve diger sistemler arasindaki mesajlasmayi saglar. |
| QGroundControl (QGC) | Yer Kontrol Istasyonu | Drone'u izlemek, ucus modlarini degistirmek ve gorev planlamak icin kullanilir. |
| MAVSDK | Programlama Kutuphanesi | Python gibi programlama dilleri uzerinden drone kontrolunu kolaylastirir. |

### Sistem Iliskisi

Pixhawk, PX4 otopilot yaziliminin calistigi donanimdir. PX4, MAVLink protokolunu kullanarak QGroundControl ve MAVSDK gibi sistemlerle haberlesebilir.

MAVSDK, MAVLink'in alternatifi degildir. MAVSDK, MAVLink mesajlarini programlama yoluyla kullanmayi kolaylastirir.

## 2. Ucus Modlarinin Karsilastirilmasi

| Ozellik | PX4 Position | ArduPilot Loiter |
|---|---|---|
| Temel gorev | Drone'un yatay ve dikey konumunu korur. Kumanda birakildiginda aktif frenleme yapar. | Drone'un mevcut konumunu, yonunu ve irtifasini korumaya calisir. Kumanda birakildiginda yavaslayarak durur. |
| Konum ihtiyaci | Gecerli global konum tahmini gerekir. GPS veya uygun alternatif konum tahmini kullanilabilir. | Normal GPS kullaniminda 3D Lock ve HDOP degerinin 1.4 altinda olmasi gerekir. Optical Flow gibi alternatif konum kaynaklari da kullanilabilir. |

### 2.1 PX4 Position

Position modu, pilot kumanda cubuklarini biraktiginda drone'un aktif olarak fren yapmasini ve uc boyutlu uzaydaki konumunu korumasini saglar.

Roll ve Pitch girdileri yatay hizlanmayi, Throttle girdisi yukselme ve alcalma hizini kontrol eder. Drone ruzgar gibi dis kuvvetlere karsi konumunu korumaya calisir.

PX4 dokumantasyonuna gore bu mod icin global position estimate ve manuel kontrol girdisi gereklidir.

### 2.2 ArduPilot Loiter

Loiter modu, drone'un mevcut konumunu, yonunu ve irtifasini korumaya calisir.

Roll ve Pitch ile yatay konum, Throttle ile irtifa, Yaw ile yon kontrol edilir.

Normal GPS kullaniminda GPS 3D Lock ve HDOP degerinin 1.4 altinda olmasi gerekir. Optical Flow veya GPS disi navigasyon kaynaklari kullanildiginda EKF Origin ayarlanarak Loiter modu kapali alanlarda da kullanilabilir.

## 3. Protokol ve Programlama Kutuphanesi Farki

MAVLink, drone ile bilgisayar arasinda mesajlarin hangi formatta ve kurallarla iletilecegini belirleyen bir haberlesme protokoludur. MAVSDK ise Python gibi programlama dilleriyle bu mesajlari kullanmayi kolaylastiran bir programlama kutuphanesidir. Ornegin Python ile MAVSDK kullanarak drone'a kalkis komutu gonderebilirim. MAVSDK bu iletisimde MAVLink protokolunu kullanabilir.

## 4. Kaynaklar

1. PX4 Documentation: Position Mode (Multicopter)
   https://docs.px4.io/main/en/flight_modes_mc/position

2. ArduPilot Documentation: Loiter Mode
   https://ardupilot.org/copter/docs/loiter-mode.html

3. PX4 Documentation: Mode Requirements
   https://docs.px4.io/main/en/flight_modes/mode_requirements
