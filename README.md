# RUOI-5

**ET3300 · Kỹ thuật vi xử lý · Nhóm 6 · Học kỳ 2026.1**

RUOI-5 dùng ESP32 để ghi nhiệt độ, độ ẩm không khí, độ rọi, nhiệt độ bề mặt pin và điện áp bộ pin 2S. Nhóm sẽ so sánh đường cong xả ở các điều kiện môi trường khác nhau và ước tính điện năng tiêu thụ mỗi ngày.

[Phân công Tuần 9](docs/tuan-09.md) · [Sơ đồ chân](hardware/README.md) · [Kiểm thử](tests/README.md) · [Dữ liệu Cloud](cloud/README.md) · [Cách đóng góp](CONTRIBUTING.md)

## Tiến độ

| Hạng mục | Trạng thái khi khởi tạo repo ngày 14/12/2026 |
| --- | --- |
| Thiết kế và mô phỏng | Đã có sơ đồ Rev 1.2 và mô phỏng Tuần 8. Cần đối chiếu với mạch thực tế. |
| Firmware ESP32 | Đang chờ Hào bổ sung mã kiểm thử và firmware V1. Repo chưa có bản để nạp. |
| ThingSpeak | Chưa triển khai. Bảng trường dữ liệu đang ở mức đề xuất. |
| Thử nghiệm thực tế | Chưa có kết quả trong repo. Các biểu mẫu hiện để trống. |

## Bắt đầu

```sh
git clone https://github.com/Nguyen-Cong-Dong/RUOI-5.git
cd RUOI-5
```

Nhóm chỉ có một bộ linh kiện. Trạm 1 kiểm tra nguồn độc lập trong lúc Trạm 2 dùng ESP32 để kiểm tra từng cảm biến và màn hình. Sau khi hai trạm ghi nhận kết quả, nhóm mới ghép hệ thống và chạy firmware tích hợp.

| Thư mục | Nội dung | Người phụ trách |
| --- | --- | --- |
| [firmware/main](firmware/main/) | Firmware tích hợp, gồm cả mã gửi dữ liệu | Hào |
| [firmware/tests](firmware/tests/) | Sáu chương trình kiểm tra riêng | Hào |
| [hardware](hardware/) | Sơ đồ, nguồn 2S, bảng chân và hồ sơ tích hợp | Đông |
| [cloud](cloud/) | Cấu hình kênh, trường dữ liệu và yêu cầu gửi bù | Đông |
| [docs/flowcharts](docs/flowcharts/) | Lưu đồ và phiên bản mã tương ứng | Đức |
| [tests](tests/) | Ca kiểm thử, phép đo và minh chứng | Huy phụ trách báo cáo và hai trạm |
| [docs](docs/) | Phân công, nhật ký, báo cáo và slide | Huy nhóm trưởng và Huy phụ trách báo cáo |

Không đưa mật khẩu Wi-Fi, khóa ThingSpeak hay ảnh chứa thông tin đăng nhập vào Git. Xem [hướng dẫn cấu hình cục bộ](cloud/README.md).
