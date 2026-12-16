# Kiểm thử phần cứng & tích hợp sau hàn (`Gói A`)

Theo kế hoạch cập nhật ngày 16/12/2026, **Hào** hàn hoàn chỉnh toàn bộ phíp đục lỗ cùng hệ thống header cái cho module rồi kiểm tra tích hợp với `firmware/main`. Các thư mục con (`i2c_scanner/`, `sht31/`, `bh1750/`, `ds18b20/`, `oled_ssd1306/`, `bat_adc/`) được giữ sẵn để lưu các đoạn mã kiểm tra nhanh khi cần cô lập lỗi từng module (`TC-09` hoặc gỡ lỗi I²C/ADC).

## Trình tự bắt buộc trước khi cắm ESP32 và cảm biến (`TC-01`–`TC-07`)

1. **Hoàn tất 4 cổng Power-on Gate (`TC-01`–`TC-04`) khi chưa cắm ESP32/module:**
   - Kiểm tra ngoại quan: chiều `D1 (1N5819)`, tụ hóa `470 µF/16 V`, thứ tự **`Pin 1 = GND`** trên header `OLED J5`, công tắc `SW1 (KCD1)` và cầu chì `F1 (2 A)`.
   - Đo nguội thông mạch `GND` và bảo đảm không chập `VBAT / TP2 / 3V3` với `GND`.
   - Cấp nguồn thử và chỉnh `LM2596` quanh `5,35–5,45 V` sao cho `TP2 (5V_VIN)` đạt **`4,9–5,1 V` có tải** (`8,4 V` và `7,3 V`).
   - Đo cầu chia áp **`BAT_ADC` (`120 kΩ 1% / 33 kΩ 5%`)** tại `TP4`: tỉ số `V_ADC / V_IN` thuộc `0,2055–0,2258` (`<= 1,90 V` ở `8,4 V`, hệ số danh định `DIVIDER_RATIO = 4,6364`). Kiểm tra điện áp tại các header cảm biến/OLED `<= 3,3 V` và xác nhận `TP3 = 3,3 V` khi cắm riêng ESP32.
2. **Kiểm tra khối pin & sạc (`TC-05`) trước khi chạy bằng pin `Lishen LR1865SK 2S` thật:**
   - Hàn cầu `SET = 8,4 V` trên `TP5100`, kiểm tra điện trở `Rs` đặt dòng `<= 1,0 A`, đo không tải `8,40 ± 0,05 V` và luôn tắt `SW1` khi sạc.
3. **Chạy tích hợp và gửi Cloud (`TC-06`, `TC-07`):**
   - Quét đủ 3 địa chỉ I²C (`0x44`, `0x23`, `0x3C`), xác nhận chip OLED thực tế (`SSD1306` hay `SSD1315`), kiểm tra đọc `DS18B20` (`GPIO27`), `LittleFS` và gửi 3 bản ghi thử lên kênh ThingSpeak của Huy.
   - Ghi toàn bộ số đo, mã commit và đường dẫn ảnh/log vào [Phiếu bàn giao nhanh](../../tests/phieu-ban-giao-nhanh.md) và [tests/results.csv](../../tests/results.csv).
