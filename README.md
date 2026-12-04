# Kamera Heater

Halaman web (PWA) untuk Smart Presence alat heater siklus. HP dipasang di alat,
kamera mendeteksi wajah operator, jarak dihitung dari ukuran wajah, lalu dikirim
ke ESP32 lewat Bluetooth (Web Bluetooth).

Buka: https://USERNAME.github.io/heater-kamera/

Syarat: Chrome/Edge di Android, HTTPS (GitHub Pages), Bluetooth HP aktif.
UUID BLE harus sama dengan di firmware ESP32 (`heater_wifi_BLE_cam_3.ino`).
