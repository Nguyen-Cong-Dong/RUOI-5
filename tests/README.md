# Kiểm thử và minh chứng

Bộ kiểm thử của `RUOI-5` gồm **15 ca (`TC-01`–`TC-15`)** định nghĩa trong [test-cases.csv](test-cases.csv), tách làm **hai gói thực thi độc lập tiến độ** để không bị tắc khi chỉ có một bộ phần cứng:

1. **Gói A — Kiểm thử nhanh khi hàn xong (`Hào` thực hiện, ~20–30 phút):**
   - **Cổng an toàn nguồn (`TC-01`–`TC-04`):** Bắt buộc đo kiểm ngoại quan, thông mạch, điện áp `TP2 = 4,9–5,1 V` có tải và cầu chia `BAT_ADC` **trước khi cắm ESP32 và các module cảm biến**.
   - **Kiểm tra tích hợp & Cloud (`TC-06`, `TC-07`):** Quét I²C (`0x44`, `0x23`, `0x3C`), đọc đủ 3 cảm biến + OLED + `LittleFS`, gửi thử 3 bản ghi lên ThingSpeak (do Huy nhóm trưởng cấu hình và cấp khóa qua kênh riêng).
   - Điền kết quả vào [Phiếu bàn giao nhanh](phieu-ban-giao-nhanh.md) và gửi kèm ảnh/Serial log.
2. **Gói B — Nghiệm thu lỗi & thực nghiệm PCN (`Đông`, `Huy nhóm trưởng`, `Đức` tiếp nhận mạch thực hiện):**
   - **An toàn pin 2S (`TC-05`):** Xác minh `Lishen LR1865SK 2S`, `BMS 2S 3A` và `TP5100 2S` (`<= 1,0 A`) trước khi chạy pin thật.
   - **Bơm lỗi (`TC-08`–`TC-10`):** Mất Wi-Fi lưu đệm `LittleFS (/queue.csv)` và gửi bù `bulk_update.json`, tháo từng cảm biến không treo mạch, ngưỡng cảnh báo quá nhiệt `>= 45 °C`.
   - **Hiệu chuẩn & Thực nghiệm PCN (`TC-11`–`TC-15`):** Hiệu chuẩn hai điểm `BAT_ADC` (`120 kΩ 1% / 33 kΩ 5%`), đo `MAE` nhiệt độ (`PCN-02`), chạy bền 24 giờ (`PCN-03`), xả pin ở hai mức nhiệt độ chênh `>= 10 °C` & tương quan `Lux–ΔT` (`PCN-04`), đo dòng nối tiếp qua `JP1` ước lượng `Wh/ngày` (`PCN-05`).

## Quy tắc ghi nhận kết quả

- Mỗi lần chạy ghi một dòng vào [results.csv](results.csv) với mã lần chạy gợi ý `YYYYMMDD-TC-XX-01`, ghi rõ môi trường thử, phiên bản mạch và mã commit firmware. Giữ lại cả lần `FAIL` để đối chiếu sau khi sửa.
- Lưu số liệu thô theo mẫu trong [measurements/](measurements/README.md).
- Ảnh chụp và log Serial đã loại bỏ thông tin Wi-Fi, khóa API và dữ liệu cá nhân lưu trong [evidence/](evidence/) theo từng mã ca (ví dụ `evidence/TC-06/`). Nếu lưu log dạng `.txt` hoặc `.log`, bảo đảm đã lọc sạch bí mật trước khi commit.
