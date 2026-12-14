# Kiểm thử và minh chứng

1. Huy phụ trách báo cáo điền mục tiêu, điều kiện và tiêu chí đạt cho từng ca trong [test-cases.csv](test-cases.csv).
2. Mỗi lần chạy tạo một dòng trong [results.csv](results.csv). Ghi rõ môi trường thử, mã commit và phiên bản phần cứng. Giữ lại cả lần lỗi để so sánh sau khi sửa.
3. Lưu số liệu theo [mẫu đo](measurements/README.md). Ảnh và log đã loại thông tin riêng đặt trong [evidence](evidence/) theo từng mã lần chạy.

| Nguồn kết quả | Nội dung |
| --- | --- |
| Trạm 1 | Điện áp từng điểm đo và điều kiện tải |
| Trạm 2 | Cảm biến, màn hình, log Serial và thư viện |
| Tích hợp | Firmware đã nạp, cảnh báo và dữ liệu gửi lên kênh |
| Mô phỏng | Tệp mô phỏng, giá trị đặt và đầu ra quan sát được |

Tên lần chạy đề xuất là `YYYYMMDD-TC-01-01`. Bảng ca kiểm thử chỉ mới giữ chỗ cho mười mã. Chưa có ca nào được xác nhận đạt.
