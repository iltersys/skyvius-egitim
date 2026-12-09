# H04 - PX4 SITL X500 Otonom Görev Simülasyonu

## Proje Hakkında

Bu çalışmada PX4 SITL kullanılarak X500 drone'unun Gazebo ortamında simülasyonu gerçekleştirilmiştir. QGroundControl üzerinden otonom uçuş görevi hazırlanmış, uçuş kontrolcüsüne yüklenmiş ve simülasyonda uygulanmıştır.

## Kullanılan Teknolojiler

- PX4 Autopilot
- PX4 SITL
- Gazebo Sim
- QGroundControl
- Ubuntu / WSL

## Görev Yapılandırması

Hazırlanan uçuş görevi aşağıdaki adımlardan oluşmaktadır:

1. 10 metre irtifaya kalkış (Takeoff).
2. Birinci waypoint'e ilerleme.
3. İkinci waypoint'e ilerleme.
4. Kalkış noktasına geri dönüş (Return to Launch).

**Görev parametreleri:**
- Kalkış irtifası: 10 metre
- Waypoint sayısı: 2
- İrtifa referansı: Relative
- Son görev komutu: Return to Launch

## Nasıl Çalıştırılır?

PX4 Autopilot kaynak kodlarının bulunduğu dizinde aşağıdaki komut çalıştırılır:

```bash
cd ~/PX4-Autopilot
make px4_sitl gz_x500
```

Simülasyon başlatıldıktan sonra QGroundControl açılarak PX4 bağlantısı kurulur. Hazırlanan görev QGroundControl üzerinden araca yüklenir ve başlatılır.

## Dosya Yapısı

| Dosya | Açıklama |
|---|---|
| `gorev.plan` | QGroundControl uçuş görev planı |
| `rapor.md` | Görev ve güvenlik ayarları raporu |
| `x500_mission_recording.mp4` | Simülasyon ekran kaydı |
| `README.md` | Proje açıklaması ve çalıştırma bilgileri |

## Sonuç

X500 drone'u için iki waypoint içeren otonom uçuş görevi hazırlanmış ve PX4 SITL ile Gazebo simülasyon ortamında uygulanmıştır. Görev planı QGroundControl üzerinden kaydedilmiş ve uçuş kontrolcüsüne yüklenmiştir.