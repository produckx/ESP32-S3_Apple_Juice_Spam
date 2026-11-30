# EvilAppleJuice-ESP32

Dự án nghiên cứu và mô phỏng giao thức phát sóng quảng bá BLE (Bluetooth Low Energy) trên dòng vi điều khiển **ESP32** (tương thích ESP32, ESP32-C3, ESP32-S3).

---

## 1. Yêu cầu hệ thống & Môi trường

- **Hệ điều hành**: Windows 10 / 11, Linux hoặc macOS.
- **Python**: Phiên bản 3.9 trở lên (đã cấu hình virtualenv `venv` trong dự án).
- **PlatformIO Core (CLI)** hoặc extension **PlatformIO IDE** trên VS Code / Trae IDE.
- **Driver USB-to-UART**: CH340, CP210x hoặc ESP32-S3 USB JTAG/CDC tùy thuộc vào board của bạn.

---

## 2. Cài đặt môi trường & Thư viện

### Bước 1: Kích hoạt môi trường ảo Python
Nếu chưa có sẵn môi trường ảo, bạn có thể tạo mới:
```powershell
# Tạo môi trường ảo (nếu chưa có thư mục venv)
python -m venv venv

# Kích hoạt virtualenv trên Windows PowerShell
.\venv\Scripts\Activate.ps1
```

### Bước 2: Cài đặt PlatformIO Core
Cài đặt PlatformIO trực tiếp vào môi trường ảo:
```powershell
pip install platformio
```

*Lưu ý: Dự án sử dụng framework Arduino ESP32 có sẵn thư viện `BLEDevice` và `Preferences`, PlatformIO sẽ tự động tải toolchain và các gói SDK tương ứng khi build lần đầu tiên.*

---

## 3. Cấu hình phần cứng (`platformio.ini`)

Mở file `platformio.ini` để kiểm tra hoặc chọn cấu hình phù hợp với loại chip của bạn:

- **Board ESP32-S3 N16R8 (16MB Flash, 8MB PSRAM - Mặc định trong cấu hình):**
  ```ini
  [platformio]
  default_envs = esp32-s3-n16r8

  [env:esp32-s3-n16r8]
  platform = espressif32@6.9.0
  board = esp32-s3-devkitc-1
  framework = arduino
  monitor_speed = 115200
  upload_speed = 921600
  board_build.flash_mode = dio
  board_build.arduino.memory_type = dio_opi
  build_flags =
      -DBOARD_HAS_PSRAM
  ```
  *(Lưu ý: Đối với ESP32-S3 N16R8 trên thị trường, cần dùng chế độ `flash_mode = dio` và `memory_type = dio_opi` để tránh lỗi reset liên tục/bootloop).*

- **Board ESP32 tiêu chuẩn (ESP32-WROOM-32 / NodeMCU-32S):**
  ```ini
  [env:esp32dev]
  platform = espressif32
  board = esp32dev
  framework = arduino
  monitor_speed = 115200
  ```

---

## 4. Biên dịch và Nạp firmware (Upload)

1. **Kết nối mạch ESP32** vào cổng USB máy tính.
2. Kiểm tra cổng COM (ví dụ: `COM7`) trong Device Manager.
3. Chạy các lệnh sau trong terminal:

```powershell
# 1. Biên dịch dự án
.\venv\Scripts\pio run -e esp32-s3-n16r8

# 2. Biên dịch và nạp trực tiếp vào ESP32
.\venv\Scripts\pio run -e esp32-s3-n16r8 -t upload

# 3. Mở Serial Monitor để theo dõi log hoạt động (Baud rate 115200)
.\venv\Scripts\pio device monitor -b 115200
```

---

## 5. Hướng dẫn sử dụng & Điều khiển qua nút bấm (BOOT Button)

Hệ thống hỗ trợ chuyển chế độ và tạm dừng hoạt động bằng **Nút BOOT** (GPIO 0 hoặc GPIO 9 tùy mạch) cùng với đèn chỉ báo:

| Thao tác trên nút BOOT | Thời gian giữ nút | Chức năng | Chỉ báo RGB (GPIO 48) |
| :--- | :--- | :--- | :--- |
| **Nhấn nhả nhanh** | < 1 giây | **Next Mode**: Chuyển sang Beacon tiếp theo (lưu vào Flash NVS) | Giữ trạng thái hoạt động |
| **Nhấn giữ vừa** | 1 - 2 giây | **Reset Mode**: Quay lại chế độ mặc định (Mode 0: AirPods) | Giữ trạng thái hoạt động |
| **Nhấn giữ lâu** | ≥ 2 giây | **Toggle Pause/Resume**: Bật/Tắt phát BLE tạm thời | **Đỏ**: Tạm dừng (Pause)<br>**Xanh**: Đang chạy (Resume) |

### Danh sách các chế độ phát (Modes):
- **Mode 0**: AirPods
- **Mode 1**: Random Devices (Phát ngẫu nhiên tất cả các loại thiết bị trong danh sách)
- **Mode 2**: Software Update
- **Mode 3**: AirPods Gen 2
- **Mode 4**: Apple Vision Pro
- **Mode 5**: AirPods Max
- **Mode 6**: Apple TV Setup
- **Mode 7**: Transfer Number
- **Mode 8**: Apple TV Pair
