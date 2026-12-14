# Phần cứng RUOI-5 · Rev 1.2

Bảng dưới đây phục vụ đối chiếu khi lắp và viết chương trình cho ESP32 DevKit V1. Địa chỉ I²C là giá trị dự kiến, cần kiểm tra trên module thực tế.

| Thiết bị | Chân ESP32 | Giao tiếp | Đại lượng hoặc chức năng |
| --- | --- | --- | --- |
| SHT31-D | SDA 21, SCL 22 | I²C · 0x44 | Nhiệt độ và độ ẩm không khí |
| BH1750 | SDA 21, SCL 22 | I²C · 0x23 | Độ rọi (lx) |
| OLED SSD1306 | SDA 21, SCL 22 | I²C · 0x3C | Hiển thị số đo |
| DS18B20 | GPIO27 | 1-Wire | Nhiệt độ bề mặt pin |
| BAT_ADC | GPIO34 | ADC1 · CH6 | Điện áp qua cầu chia 100 kΩ và 33 kΩ |

Mô phỏng Tuần 8 dùng SH1106. Khi chuyển sang SSD1306, nhóm cần kiểm tra lại thư viện và phần khởi tạo màn hình.

## Hồ sơ phần cứng

- [Sơ đồ](schematic/) lưu nguồn Altium và bản PDF cùng phiên bản.
- [Mô phỏng](simulation/) lưu tệp Cirkit cùng phiên bản chương trình tương ứng.
- [Danh mục linh kiện](bom.csv) ghi số lượng và mã module đã xác nhận khi nhận hàng.
- [Biểu mẫu đo](../tests/measurements/) lưu kết quả Trạm 1 và dữ liệu hiệu chuẩn.

Trạm 1 ghi rõ điều kiện tải khi đo TP1, TP2 và TP4. Phân biệt giá trị thiết kế với giá trị thực đo. Chỉ đánh giá mức tiêu thụ điện năng khi đã có điện áp, dòng và thời lượng tương ứng.
