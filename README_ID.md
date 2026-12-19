# MULTI AUDIO Android BLE - License Status Fix

Perbaikan komunikasi lisensi untuk firmware MULTI AUDIO DLMS MINI v2.78 BLE.

- Scan perangkat BLE bernama `DLMS MINI`.
- Setelah notifikasi TX (CCCD) aktif, aplikasi otomatis mengirim `LICENSE|INFO`.
- Tombol `STATUS / AKTIVASI LISENSI` dapat meminta status ulang.
- Balasan `0x52` dibaca sebagai teks UTF-8; firmware v2.78 paket pendamping mengirim balasan lisensi dalam satu notifikasi agar tidak terpotong.
- Jika status `LOCKED`, dialog token muncul dan mengirim `LICENSE|ACTIVATE|<token>`.
- Jika status `ACTIVE`, aplikasi meminta `STATE`.

Build APK melalui GitHub Actions: buka tab Actions, jalankan workflow `Build MULTI AUDIO APK`, lalu unduh artifact APK.

Firmware pendamping berada di folder `firmware/`.
