# Chương trình kiểm tra từng thiết bị

Hào bổ sung mã chạy độc lập vào từng thư mục. Nhóm trưởng dùng các chương trình này để kiểm tra Trạm 2 và ghi kết quả vào [bảng kiểm thử](../../tests/results.csv).

| Thư mục | Điều cần quan sát |
| --- | --- |
| [i2c_scanner](i2c_scanner/) | Địa chỉ thực tế của ba thiết bị I²C |
| [sht31](sht31/) | Nhiệt độ, độ ẩm và trạng thái lỗi đọc |
| [bh1750](bh1750/) | Độ rọi và thiết lập đo đang dùng |
| [ds18b20](ds18b20/) | Nhiệt độ bề mặt và trạng thái mất đầu dò |
| [oled_ssd1306](oled_ssd1306/) | Khả năng hiển thị trên màn hình thật |
| [bat_adc](bat_adc/) | Số đọc tại GPIO34 và điện áp đối chứng do Trạm 1 cung cấp |

Khi thêm chương trình, ghi tên thư viện, phiên bản, tốc độ Serial và ví dụ đầu ra đã kiểm tra. Chưa có kết quả thực nghiệm trong các thư mục này.
