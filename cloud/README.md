# ThingSpeak · Đề xuất cấu hình

**Chưa triển khai.** Đông phụ trách tạo kênh, xác nhận đơn vị và bàn giao cấu hình. Hào viết toàn bộ mã gửi dữ liệu, kể cả thử với dữ liệu giả.

| Trường đề xuất | Tên trong tệp đo | Đơn vị |
| --- | --- | --- |
| field1 | air_temp_c | °C |
| field2 | humidity_pct | % RH |
| field3 | illuminance_lx | lx |
| field4 | battery_surface_temp_c | °C |
| field5 | battery_voltage_v | V |
| field6 | overtemp | 0 hoặc 1 |

## Trước khi tích hợp

- [ ] Chốt thứ tự trường, cách biểu diễn số đo bị thiếu và trạng thái cảm biến lỗi.
- [ ] Tạo kênh, ghi lại Channel ID và kiểm tra dữ liệu thử trên kênh riêng.
- [ ] Xác nhận chu kỳ gửi dự kiến 30 giây. Lưu thời điểm đo theo UTC ở cột `created_at`.
- [ ] Khi mất Wi-Fi, dự kiến lưu bản ghi ở `/queue.csv` trên LittleFS. Khi gửi bù, giữ thời điểm gốc, tránh trùng và đối chiếu với dữ liệu trên kênh.
- [ ] Xác nhận khóa ghi không xuất hiện trong commit, URL minh chứng hoặc log Serial.

## Cấu hình cục bộ

Tệp `secrets.h` hoặc `.env` chứa thông tin thật chỉ lưu trên máy. Hào sẽ chốt định dạng khi tích hợp. Dùng tệp mẫu với giá trị trống nếu cần chia sẻ cấu trúc.

Tham khảo [giới hạn cập nhật kênh](https://www.mathworks.com/help/thingspeak/channel-control.html) và [API gửi nhiều bản ghi](https://www.mathworks.com/help/thingspeak/bulkwritejsondata.html).
