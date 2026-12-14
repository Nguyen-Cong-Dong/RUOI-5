# Tuần 9 · 14–20/12/2026

Mục tiêu của tuần là kiểm tra riêng hai trạm, ghép hệ thống và đối chiếu firmware đã chạy với lưu đồ. Đây là kế hoạch, tiến độ thực tế theo dõi trong [Issues](https://github.com/Nguyen-Cong-Dong/RUOI-5/issues).

| Phụ trách | Đầu tuần | Giữa tuần | Cuối tuần |
| --- | --- | --- | --- |
| Hào | Thống nhất luồng với Đức, tách sáu chương trình kiểm thử | Viết firmware V1, xử lý lỗi và hàng đợi LittleFS | Tích hợp mã gửi Cloud, hiệu chuẩn, chạy thử và duyệt lưu đồ |
| Đông | Dựng repo, khảo sát và cấu hình ThingSpeak, bàn giao trường dữ liệu | Kiểm tra Trạm 1 và ghi số đo nguồn | Ghép hai trạm, đo dưới tải và tổng hợp dữ liệu điện năng |
| Huy · nhóm trưởng | Kiểm kê linh kiện, lập Issue cho từng thành viên | Chạy Trạm 2, lưu ảnh và log Serial | Chuẩn bị thiết bị đối chứng và tổng hợp nhật ký |
| Đức | Chốt lưu đồ vòng 1 với Hào | Kiểm tra BH1750 và tính hệ số hiệu chuẩn BAT_ADC | Cập nhật ba lưu đồ vòng 2 theo commit chạy thật |
| Huy · báo cáo | Soạn TC-01 đến TC-10 và biểu mẫu PCN-02 đến PCN-05 | Đối chiếu yêu cầu, lưu đồ và ca kiểm thử | Tổng hợp kết quả, báo cáo và năm slide |

## Điểm bàn giao

- Đông gửi Hào cấu hình kênh và bảng trường dữ liệu đã thống nhất. Hào phụ trách toàn bộ mã, gồm cả phần thử và gửi dữ liệu.
- Hào gửi nhóm trưởng đường dẫn chương trình kiểm thử cùng phiên bản thư viện. Nhóm trưởng trả lại log và lỗi quan sát được.
- Đông và Đức ghi số đo đối chứng. Đức chuyển hệ số hiệu chuẩn kèm cách tính cho Hào.
- Hào gửi Đức mã commit đã chạy. Đức đối chiếu lưu đồ, Huy phụ trách báo cáo liên kết từng kết quả với ca kiểm thử.
