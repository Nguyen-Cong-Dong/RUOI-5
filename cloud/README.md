# ThingSpeak · Cấu hình Cloud (Tuần 9)

**Huy (nhóm trưởng)** phụ trách tạo kênh ThingSpeak, chốt danh sách field/đơn vị, kiểm tra thử API và `bulk_update.json` rồi bàn giao cấu hình cho **Hào** tích hợp vào `firmware/main/`. Write API Key thật được gửi qua kênh riêng, tuyệt đối không đưa lên Git.

| Trường đề xuất | Tên trong tệp đo | Đơn vị | Ghi chú |
| --- | --- | --- | --- |
| field1 | air_temp_c | °C | Nhiệt độ không khí (SHT31-D) |
| field2 | humidity_pct | % RH | Độ ẩm tương đối (SHT31-D) |
| field3 | illuminance_lx | lx | Cường độ ánh sáng (BH1750, `MTreg = 31`) |
| field4 | battery_surface_temp_c | °C | Nhiệt độ bề mặt pin (DS18B20) |
| field5 | battery_voltage_v | V | Điện áp pin 2S đã hiệu chuẩn 2 điểm (`BAT_ADC`) |
| field6 | overtemp | 0 hoặc 1 | Cờ cảnh báo quá nhiệt `>= 45 °C` |
| field7 *(tùy chọn)* | status_code | mã số | Gợi ý dự phòng cho cờ lỗi cảm biến `CN-03` hoặc pin yếu (`0 = OK`) |

## Checklist trước khi tích hợp (`TC-07`, `TC-08`)

- [ ] Huy chốt thứ tự field (`field1`–`field6`/`field7`), quy ước biểu diễn khi cảm biến lỗi (không gửi số đo giả) và chuyển Channel ID + API Key qua kênh riêng cho Hào.
- [ ] Kiểm tra gửi thử dữ liệu hợp lệ trên kênh theo chu kỳ **30 giây** (đáp ứng giới hạn 15 giây của kênh ThingSpeak miễn phí), dùng thời điểm đo UTC từ NTP trong `created_at`.
- [ ] Xác nhận cơ chế lưu đệm `/queue.csv` trên `LittleFS` khi mất Wi-Fi và xả bù theo lô bằng `bulk_update.json` khi có mạng lại, giữ nguyên `created_at` gốc và chỉ xóa hàng đợi sau khi máy chủ xác nhận thành công.
- [ ] Kiểm tra mọi commit, URL minh chứng và Serial log bảo đảm không lộ khóa API hoặc mật khẩu Wi-Fi.

## Cấu hình cục bộ

Tệp `secrets.h` hoặc `.env` chứa SSID, mật khẩu Wi-Fi và Write API Key thật chỉ lưu cục bộ (đã chặn trong `.gitignore`). Khi cần chia sẻ cấu trúc cho thành viên khác, chỉ đưa tệp mẫu (`.env.example` hoặc `secrets.example.h`) với giá trị để trống lên repository.

Tham khảo [giới hạn cập nhật kênh ThingSpeak](https://www.mathworks.com/help/thingspeak/channel-control.html) và [API gửi nhiều bản ghi (`bulk_update.json`)](https://www.mathworks.com/help/thingspeak/bulkwritejsondata.html).
