# H03 - PX4 SITL ve Gazebo X500 Simülasyonu

## Proje Hakkında

Bu çalışmada PX4 Autopilot, Gazebo Sim ve QGroundControl kullanılarak sanal bir İHA simülasyon ortamı hazırlanmıştır.

Kurulum Windows üzerinde WSL2 ve Ubuntu kullanılarak gerçekleştirilmiştir. PX4, SITL modunda çalıştırılmış ve Gazebo üzerinde X500 quadcopter modeli simüle edilmiştir.

## Kullanılan Teknolojiler

- Ubuntu 24.04.5 LTS
- WSL2
- PX4 Autopilot v1.18.0-beta1-1903-g61c7da73ac
- Gazebo Sim 8.16.0
- QGroundControl

## Klasör Yapısı

```text
H03/
├── README.md
├── rapor.md
├── qground-and-gazebo.png
└── px4-terminal.png
```

## Çalıştırma

Öncelikle Ubuntu terminalinde PX4 kaynak kodlarının bulunduğu dizine gidilir:

```bash
cd /mnt/c/Users/turan/Desktop/Ubuntu-WSL/PX4-Autopilot
```

Ardından simülasyon aşağıdaki komutla başlatılır:

```bash
make px4_sitl gz_x500
```

Komut, PX4 SITL ortamını başlatır ve Gazebo üzerinde X500 modelini yükler.

QGroundControl, simüle edilen araçla bağlantı kurarak uçuş durumu ve telemetri bilgilerinin görüntülenmesini sağlar.

## Çalışma Sonuçları

- PX4 SITL ortamı başlatıldı.
- Gazebo üzerinde X500 quadcopter modeli görüntülendi.
- QGroundControl üzerinden simüle edilen araçla bağlantı sağlandı.
- Simülasyon ortamı ekran görüntüleriyle belgelendi.

## Dokümantasyon

- [Kurulum ve Simülasyon Raporu](rapor.md)
- [Gazebo ve QGroundControl Ekran Görüntüsü](qground-and-gazebo.png)
- [PX4 Terminal Çıktısı](px4-terminal.png)