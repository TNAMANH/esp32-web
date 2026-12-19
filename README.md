# ESP32 Wardriver – trang web thời gian thực

Trang bản đồ hiển thị dữ liệu WiFi/BLE và vị trí do ESP32-S3 gửi qua MQTT (broker.emqx.io, WebSocket bảo mật).
Mở bằng Safari/Chrome trên điện thoại, vào "Chi tiết" → "Cài đặt" để nhập tiền tố topic và bật gửi GPS của điện thoại.

- `index.html`: trang web (Leaflet, MapLibre/OpenFreeMap, mqtt.js)
- `ap_db.json`: bảng AP → tọa độ lấy từ dữ liệu WiGLE của nhóm
