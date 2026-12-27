# GasDetector

Hệ thống cảnh báo cháy và rò rỉ gas dùng ESP32 + FreeRTOS (ESP-IDF, ngôn ngữ C). Dự án để học FreeRTOS, không thay thế thiết bị báo cháy đạt chuẩn.

## Build Commands

Mở PowerShell:

```powershell
# 1. Nạp môi trường ESP-IDF v5.3.5 (chạy lại mỗi khi mở terminal mới)
. C:\Espressif\tools\Microsoft.v5.3.5.PowerShell_profile.ps1

# 2. Vào thư mục Workspace, KHÔNG phải thư mục gốc GasDetector
cd C:\Users\ITUser\Desktop\LearnNewThing\FreeRTOS\GasDetector\Workspace

# 3. Build
idf.py build

# 4. Nạp và xem log (đổi COM3 thành cổng thật)
idf.py -p COM3 flash monitor
```

## Thiết kế hệ thống

- Khí gas (MQ-2) hoặc nhiệt độ (DHT22) vượt ngưỡng: còi kêu, quạt hút chạy.
- Nhấn nút: tắt còi 30 giây, quạt vẫn chạy. Hết 30 giây mà còn nguy hiểm thì còi kêu lại.
- OLED hiển thị số đo và trạng thái.
- Gửi cảnh báo và nhận ngưỡng mới qua WiFi/MQTT. Mất mạng thì báo động tại chỗ vẫn hoạt động.

| Task | Ưu tiên | Nhân | Việc |
|---|---|---|---|
| `AlarmTask` | 10 | 1 | Điều khiển còi, quạt |
| `SensorTask` | 8 | 1 | Đọc cảm biến, xét ngưỡng |
| `ButtonTask` | 6 | 1 | Xử lý nút nhấn |
| `DisplayTask` | 2 | 1 | Vẽ OLED |
| `NetworkTask` | 2 | 0 | WiFi, MQTT |

### Sơ đồ chân

| Tín hiệu | GPIO | Ghi chú |
|---|---|---|
| MQ-2 AO | 34 | **Phải qua cầu chia áp 10 kΩ / 10 kΩ**, chân AO có thể lên tới 5 V |
| DHT22 DATA | 4 | Kéo lên 3,3 V |
| OLED SDA / SCL | 21 / 22 | Cấp 3,3 V |
| Buzzer | 25 | Qua điện trở 1 kΩ và transistor NPN |
| Relay quạt | 26 | Kiểm tra module kích mức thấp hay cao |
| Nút nhấn | 27 | Nối xuống GND, kéo lên bên trong |
| Chân đo độ trễ | 33 | Cho máy hiện sóng |