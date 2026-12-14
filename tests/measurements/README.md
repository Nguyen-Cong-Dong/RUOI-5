# Biểu mẫu đo

Sao chép tệp mẫu theo mã lần chạy. Giữ nguyên hàng tiêu đề, dùng dấu chấm thập phân và để trống ô thiếu dữ liệu. Tách dữ liệu giả, mô phỏng và đo thật thành các lần chạy riêng.

| Tệp | Nội dung |
| --- | --- |
| [environment.csv](environment.csv) | Thời điểm đo, năm đại lượng và cờ cảnh báo theo bảng trường Cloud |
| [power.csv](power.csv) | Điện áp tại TP1, TP2, TP4, dòng tải và thời lượng mỗi chế độ |
| [calibration.csv](calibration.csv) | Điện áp suy ra từ ADC trước hiệu chuẩn và số đo đối chứng cùng thời điểm |

Với PCN-04, ghi điều kiện môi trường, tải, mã bộ pin và mốc bắt đầu, kết thúc của từng lần xả. Khi đánh giá PCN-05, dùng điện áp và dòng đo trên cùng nhánh. Ghi rõ khoảng thời gian quan sát và giả thiết khi quy đổi sang Wh/ngày.
