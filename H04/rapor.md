# X500 Otonom Görev Raporu

## 1. Göreve Genel Bakış

PX4 SITL X500 simülasyonu üzerinde, QGroundControl kullanılarak otonom bir uçuş görevi oluşturulmuş ve Gazebo ortamında uygulanmıştır.

## 2. Görev Yapılandırması

- Araç: PX4 X500
- Yer Kontrol İstasyonu: QGroundControl
- Simülasyon Ortamı: Gazebo
- Kalkış İrtifası: 10 metre
- İrtifa Referansı: Relative (Göreceli)
- Waypoint Sayısı: 2
- Son Komut: Return to Launch (Kalkış Noktasına Dönüş)

## 3. Görev Sıralaması

1. 10 metre irtifaya kalkış.
2. Birinci waypoint'e ilerleme.
3. İkinci waypoint'e ilerleme.
4. Kalkış noktasına geri dönüş.

## 4. Gözlenen Sonuç

X500 simülasyonunda görev başarıyla gerçekleştirildi. Drone 10 metre irtifaya kalkış yaptı, sırasıyla iki waypoint'e ilerledi ve Return to Launch komutuyla kalkış noktasına geri döndü. Görev sonunda güvenli şekilde iniş gerçekleştirdi.

## 5. Geofence ve Failsafe Ayarları

Güvenlik ayarları QGroundControl üzerinden Vehicle Setup → Safety bölümünde incelenmiştir.

### Failsafe Ayarları

- RC Loss Failsafe: Return mode
- RC Loss Timeout: 0.5 saniye
- Data Link Loss Failsafe: Return mode
- Data Link Loss Timeout: 10 saniye
- Battery Emergency Level: %5

### Geofence Ayarları

- Action on Breach: Hold mode
- Max Radius: Etkin değil
- Max Altitude: Etkin değil

Geofence eylemi Hold olarak seçilmiş olsa da maksimum yarıçap ve irtifa sınırları etkinleştirilmemiştir.

### Return to Launch Ayarları

- Climb to Altitude: 30 metre

Bu ayarlar QGroundControl Vehicle Setup → Safety bölümünden görüntülenebilir.

## 6. Teslim Dosyaları

- `gorev.plan`: Oluşturulan uçuş görevi.
- `x500_mission_recording.mp4`: Uçuş ekran kaydı.
- `rapor.md`: Teknik görev raporu.