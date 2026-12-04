# PX4 SITL ve Gazebo X500 Kurulum Raporu

## 1. Kurulum Yöntemi

Kurulum, Windows üzerinde WSL2 (Windows Subsystem Linux) kullanılarak gerçekleştirilmiştir. Linux çalışma ortamı olarak Ubuntu tercih edilmiştir.

PX4, fiziksel bir uçuş kontrol kartına ihtiyaç duymadan SITL (Software-in-the-Loop) modunda çalıştırılmıştır. Gazebo Sim ise X500 quadcopter modelinin sanal ortamda simüle edilmesi için kullanılmıştır.

## 2. Yazılım Sürümleri

| Bileşen | Sürüm |
|---|---|
| İşletim Sistemi | Ubuntu 24.04.5 LTS |
| PX4 Autopilot | v1.18.0-beta1-1903-g61c7da73ac |
| Gazebo Sim | 8.16.0 |
| Kurulum Yöntemi | WSL2 |

## 3. Simülasyonu Başlatma Komutu

Komut PX4-Autopilot dizininde çalıştırılmıştır:

```bash
make px4_sitl gz_x500
```

Bu komut PX4'ü SITL modunda derleyip çalıştırır ve Gazebo üzerinde X500 quadcopter simülasyonunu başlatır.

## 4. Simülasyon Sonuçları

X500 quadcopter modeli Gazebo Sim ortamında başarıyla görüntülenmiştir.

QGroundControl uygulaması simüle edilen araçla bağlantı kurmuş ve telemetri ile uçuş durumu bilgilerini göstermiştir.

Kurulum ve çalışma ortamına ait ekran görüntüleri:

- `qground-and-gazebo.png`: Gazebo X500 simülasyonu ve QGroundControl arayüzü.
- `px4-terminal.png`: Simülasyon sırasında PX4 terminal çıktısı.

## 5. Karşılaşılan Hatalar ve Notlar

Simülasyon sırasında PX4 terminalinde aşağıdaki hata mesajları görülmüştür:

- `gyro timestamp error`
- `accel timestamp error`
- `NodeShared::Publish() Error: Interrupted system call`

Buna rağmen Gazebo ortamında araç görüntülenmiş ve QGroundControl üzerinden araç durum bilgileri alınmıştır.

Bu hata mesajlarının kesin nedeni belirlenmemiş ve doğrulanmış bir çözüm uygulanmamıştır.

## 6. Sonuç

PX4 SITL ve Gazebo Sim ortamı, WSL2 üzerinde Ubuntu 24.04.5 LTS kullanılarak kurulmuş ve çalıştırılmıştır.

Gazebo üzerinde X500 quadcopter simülasyonu başlatılmış, QGroundControl ile simüle edilen araç arasında bağlantı sağlanmıştır.

Kurulum ve simülasyon süreci ekran görüntüleriyle belgelenmiştir.