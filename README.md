# RUOI-5

**ET3300 · Kỹ thuật vi xử lý · Nhóm 6 · Học kỳ 2026.1**

RUOI-5 dùng ESP32 để ghi nhiệt độ, độ ẩm không khí, độ rọi, nhiệt độ bề mặt pin và điện áp bộ pin 2S. Nhóm so sánh đường cong xả ở các điều kiện môi trường khác nhau và ước tính điện năng tiêu thụ mỗi ngày.

[Phân công Tuần 9](docs/tuan-09.md) · [Sơ đồ chân & BOM thực nhận](hardware/README.md) · [15 Test Case & Phiếu bàn giao](tests/README.md) · [Dữ liệu Cloud](cloud/README.md) · [Cách đóng góp](CONTRIBUTING.md)

## Tiến độ

| Hạng mục | Trạng thái cập nhật ngày 16/12/2026 |
| --- | --- |
| Thiết kế và mô phỏng | Đã có sơ đồ Rev 1.2 và mô phỏng Tuần 8 (giữ nguyên sơ đồ kết nối). |
| Linh kiện & Lắp ráp | Đã mua đủ 100% linh kiện theo BOM thực nhận và bàn giao toàn bộ cho Hào để hàn tích hợp. |
| Firmware ESP32 | Hào phụ trách viết và nạp firmware V1 sau khi hoàn tất 4 cổng kiểm tra nguồn (`TC-01`–`TC-04`). |
| ThingSpeak | Huy (nhóm trưởng) phụ trách tạo kênh, chốt field/đơn vị, API/`bulk_update` và chuyển API Key riêng cho Hào. |
| Kiểm thử & Nghiệm thu | Đông hoàn thiện bộ 15 Test Case (`TC-01`–`TC-15`); Hào chạy Gói A kiểm tra nhanh rồi bàn giao mạch chạy Gói B nghiệm thu `PCN`. |

## Quy trình triển khai hiện hành

```sh
git clone https://github.com/Nguyen-Cong-Dong/RUOI-5.git
cd RUOI-5
```

Toàn bộ linh kiện đã được gom giao một mối cho **Hào** hàn lên phíp đục lỗ và gắn header cái cho các module. Trước khi cắm ESP32 và cảm biến, Hào bắt buộc đo kiểm đủ **4 cổng nguồn (`TC-01`–`TC-04`)**, sau đó chạy **Gói A (`TC-06`, `TC-07`)** và ghi [phiếu bàn giao nhanh](tests/phieu-ban-giao-nhanh.md) để **Đông** và **Huy (nhóm trưởng)** tiếp nhận mạch chạy tiếp các ca bơm lỗi (`TC-08`–`TC-10`) và thực nghiệm `PCN-02`–`PCN-05` (`TC-11`–`TC-15`).

| Thư mục | Nội dung | Người phụ trách |
| --- | --- | --- |
| [firmware/main](firmware/main/) | Firmware tích hợp V1 (đọc cảm biến, OLED, LittleFS, ThingSpeak) | Hào |
| [firmware/tests](firmware/tests/) | Ghi nhận kiểm thử nhanh sau hàn và kịch bản cô lập lỗi | Hào |
| [hardware](hardware/) | Sơ đồ Rev 1.2, bảng chân, BOM thực nhận và thông số nguồn 2S | Đông (BOM/hồ sơ) · Hào (hàn mạch) |
| [cloud](cloud/) | Cấu hình kênh ThingSpeak, bảng field, API và yêu cầu gửi bù | Huy (nhóm trưởng) |
| [docs/flowcharts](docs/flowcharts/) | Lưu đồ thuật toán hai vòng và mã commit đối chiếu | Đức |
| [tests](tests/) | 15 Test Case, phiếu bàn giao nhanh, phép đo và minh chứng | Đông (viết TC & nghiệm thu) · Hào, Huy, Đức |
| [docs](docs/) | Kế hoạch tuần, nhật ký, báo cáo và 5 slide | Huy (nhóm trưởng) & Huy (báo cáo) |

Không đưa mật khẩu Wi-Fi, khóa ThingSpeak, địa chỉ cá nhân hay thông tin vận đơn vào Git. Xem [hướng dẫn cấu hình cục bộ](cloud/README.md).
