# Cách đóng góp

1. Mở một Issue theo mẫu **Công việc** hoặc **Lỗi kiểm thử**. Ghi đầu ra cần bàn giao, người phụ trách và cách xác nhận hoàn thành.
2. Đồng bộ nhánh `main`, sau đó tạo nhánh riêng cho công việc. Ví dụ dưới đây dùng số Issue minh họa.
3. Kiểm tra danh sách tệp thay đổi. Chỉ thêm tệp thuộc phạm vi công việc. Ghi rõ nội dung trong commit, ví dụ `test: bổ sung kết quả đọc SHT31 trên ESP32`.
4. Khi đã sẵn sàng, mở pull request, liên kết Issue và ghi cách kiểm tra. Nếu chưa có phần cứng, ghi rõ phần chưa thử.
5. Khi chạy thực tế, ghi mã commit đã nạp vào [bảng kết quả](tests/results.csv) để nhóm đối chiếu với lưu đồ và báo cáo.

```sh
git switch main
git pull --ff-only
git switch -c test/12-sht31
git status --short
```

## Trước khi gửi thay đổi

- Xem nội dung sẽ commit bằng `git diff --cached`. Kiểm tra cả tệp mới và ảnh chụp.
- Giữ mật khẩu, khóa API, dữ liệu thô và hóa đơn ngoài repo. Chỉ chia sẻ minh chứng đã rà soát.
- Mỗi kết quả ghi rõ nguồn là mô phỏng, dữ liệu giả hay phép đo trên mạch thật.
- Với firmware, ghi phiên bản board, thư viện và hướng dẫn chạy trong thư mục tương ứng.
