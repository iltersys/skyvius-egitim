# H02: Otopilot ve Haberlesme Sistemleri

## Calismanin Amaci

Bu calismada IHA sistemlerinde kullanilan otopilot yazilimlari, haberlesme protokolleri ve programlama kutuphaneleri incelenmistir.

Pixhawk, PX4, MAVLink, QGroundControl ve MAVSDK arasindaki iliski arastirilmis ve sistem mimarisi semasi hazirlanmistir.

## Yapilan Calismalar

- Pixhawk donanimi ve PX4 otopilot yazilimi incelendi.
- MAVLink protokolu ve MAVSDK kutuphanesi arasindaki fark aciklandi.
- QGroundControl'un sistemdeki gorevi incelendi.
- PX4 Position ve ArduPilot Loiter ucus modlari karsilastirildi.
- Resmi teknik dokumantasyon kaynaklari kullanildi.

## Dosya Yapisi

```text
H02/
├── README.md
├── rapor.md
└── sistem-semasi.png
```

## Ciktilar

- `sistem-semasi.png`: IHA sistem mimarisini gosteren sema.
- `report.md`: Sistem bilesenleri, ucus modu karsilastirmasi ve kaynaklar.

## Teknik Sonuc

Otopilot yazilimi ucusun kontrolunden sorumludur. MAVLink cihazlar arasindaki haberlesmeyi saglar. MAVSDK ise programlama yoluyla bu haberlesmenin kullanilmasini kolaylastirir.