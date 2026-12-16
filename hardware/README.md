# Phần cứng RUOI-5 · Rev 1.2

Bảng dưới đây phục vụ đối chiếu khi lắp, hàn mạch và viết chương trình cho ESP32 DevKit V1 theo sơ đồ `Rev 1.2` (không thay đổi netlist kết nối, chỉ cập nhật các linh kiện thay thế thực nhận trong [bom.csv](bom.csv)).

| Thiết bị | Chân ESP32 | Giao tiếp | Đại lượng hoặc chức năng |
| --- | --- | --- | --- |
| SHT31-D | SDA 21, SCL 22 | I²C · 0x44 | Nhiệt độ và độ ẩm không khí |
| BH1750 (GY-302) | SDA 21, SCL 22 | I²C · 0x23 | Độ rọi (lx), nối ADDR xuống GND |
| OLED 0,96" | SDA 21, SCL 22 | I²C · 0x3C | Hiển thị số đo (Pin 1 = GND, SSD1315/SSD1306) |
| DS18B20 | GPIO27 | 1-Wire | Nhiệt độ bề mặt pin (trở kéo R5 = 4,7 kΩ lên 3V3) |
| BAT_ADC | GPIO34 | ADC1 · CH6 | Điện áp qua cầu chia 120 kΩ (1%) và 33 kΩ (5%) |

## Linh kiện thực nhận cần lưu ý khi lắp và kiểm thử

- **Cầu chia áp `BAT_ADC`:** Thực tế lắp **`R1 = 120 kΩ (1%)`** và **`R2 = 33 kΩ (5%)`** thay cho `100 kΩ` trên bản vẽ ban đầu → tỉ số chia danh định `k = 33 / 153 = 0,2157`, hệ số nhân trong code `DIVIDER_RATIO = 4,6364` (`6,0–8,4 V` chia về `1,294–1,812 V`). Do `R2` có dung sai `5%`, bắt buộc đo kiểm và **hiệu chuẩn hai điểm (`TC-11`)** trước khi lấy số liệu `PCN`.
- **Diode `D1` & chỉnh áp `LM2596`:** Thay `1N5817` bằng **`1N5819`** (`1 A / 40 V, DO-41`). Chỉnh ngõ ra `LM2596` quanh `5,35–5,45 V` không tải sao cho `TP2` đạt **`4,9–5,1 V`** có tải trước khi cắm ESP32 (`TC-03`).
- **Pin 2S & Sạc:** Sử dụng **2 cell `Lishen LR1865SK`** (`2600 mAh, 3,65 V, 9,49 Wh/cell` → pack 2S `7,3 V`, `18,98 Wh`; dải sạc an toàn `0–45 °C`, dòng sạc chuẩn `<= 1,3 A`). Mạch sạc **`TP5100 2S`** phải hàn cầu `SET = 8,4 V`, kiểm tra trở `Rs (R100)` cho dòng `<= 1,0 A`, đo `8,40 ± 0,05 V` không tải trước khi nối pin, và luôn **tắt công tắc `SW1 (KCD1)`** khi sạc (`TC-05`). *(Không dùng module `TP5000 1S` với nguồn `12 V` hoặc pack `2S`.)*
- **Màn hình OLED:** Mô phỏng Tuần 8 dùng `SH1106`. Mạch thật dùng OLED `0,96"` (`SSD1315/SSD1306`, Pin 1 = `GND`), cần xác nhận thư viện hiển thị phù hợp trong `TC-06`.

## Hồ sơ phần cứng

- [Sơ đồ](schematic/) giữ nguyên hồ sơ Altium `Rev 1.2` và bản PDF tương ứng.
- [Mô phỏng](simulation/) lưu tệp Cirkit cùng phiên bản chương trình tương ứng.
- [Danh mục linh kiện](bom.csv) cập nhật đầy đủ mã linh kiện thực nhận, số lượng và tình trạng kiểm thử.
- [Biểu mẫu đo](../tests/measurements/) lưu kết quả kiểm thử nguồn, hiệu chuẩn và thực nghiệm.
