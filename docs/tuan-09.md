# Tuần 9 · 14–20/12/2026 (Cập nhật ngày 16/12/2026)

Toàn bộ linh kiện đã được mua đủ và bàn giao cho **Hào** để hàn hoàn chỉnh lên phíp lỗ, nạp firmware V1 và chạy kiểm thử nhanh. Kế hoạch bên dưới phản ánh đúng phân công mới từ tối 16/12; tiến độ chi tiết theo dõi trong [Issues](https://github.com/Nguyen-Cong-Dong/RUOI-5/issues).

## 1. Phân công nhiệm vụ cập nhật

| Thành viên | Vai trò chính | Đầu việc trong tuần | Sản phẩm bàn giao |
| --- | --- | --- | --- |
| **Hào** | Hàn mạch + Firmware V1 + Gói test nhanh (`Gói A`) | Hàn phíp lỗ và header cái; chạy **4 cổng nguồn `TC-01`–`TC-04`** trước khi cắm ESP32/cảm biến; phối hợp `TC-05` kiểm tra cụm pin/sạc; nạp firmware V1 chạy **`TC-06`, `TC-07`**; duyệt lưu đồ Vòng 2. | Mạch đã hàn sạch, ảnh/log trong [phiếu bàn giao nhanh](../tests/phieu-ban-giao-nhanh.md), mã nguồn `firmware/main`. |
| **Huy · nhóm trưởng** | Cloud (`ThingSpeak`) + Repo & Nhật ký | Tạo kênh ThingSpeak, chốt field/đơn vị, hướng dẫn API & `bulk_update.json`, gửi Write API Key qua kênh riêng cho Hào; quản lý Issues, nhật ký Tuần 9; cùng Đông chạy nghiệm thu `TC-08`, `TC-12`–`TC-14`. | Cấu hình Cloud trong [cloud/README.md](../cloud/README.md), kênh nhận dữ liệu thử, nhật ký Tuần 9. |
| **Đông** | Bộ Test Case + Nghiệm thu `PCN` (`Gói B`) & BOM thực nhận | Hoàn thiện 15 Test Case trong [test-cases.csv](../tests/test-cases.csv), hướng dẫn đo và cập nhật [bom.csv](../hardware/bom.csv); tiếp nhận mạch đã hàn từ Hào để chạy `TC-05` (nếu chưa test pin), bơm lỗi (`TC-08`–`TC-10`) và nghiệm thu `PCN` (`TC-11`–`TC-15`). | Bộ 15 Test Case, BOM thực nhận, biên bản `results.csv` và dữ liệu đo `tests/measurements/`. |
| **Đức** | Lưu đồ hai vòng + `BH1750` & Hiệu chuẩn `BAT_ADC` | Chốt lưu đồ Vòng 1 với Hào; hỗ trợ `BH1750 MTreg = 31` và công thức hiệu chuẩn 2 điểm `BAT_ADC` (`120 kΩ / 33 kΩ`); chạy `TC-11`, `TC-12` cùng Đông và cập nhật 3 lưu đồ Vòng 2 theo commit chạy thật. | 3 file lưu đồ chuẩn trong [docs/flowcharts/](flowcharts/README.md), hệ số hiệu chuẩn `BAT_ADC`. |
| **Huy · báo cáo** | Báo cáo chính thức + Truy vết `PCN` + 5 Slide | Cập nhật báo cáo phần cứng theo BOM thực nhận, giữ bảng truy vết `PCN-01`–`PCN-05` trong [docs/report/](report/README.md), tiếp nhận số liệu thực nghiệm và dựng 5 slide báo cáo tuần. | Khung báo cáo cập nhật, bảng truy vết `PCN`, 5 slide Tuần 9. |

## 2. Nguyên tắc kiểm thử bắt buộc khi hàn một thể

1. **Chặn rủi ro trước khi cắm ESP32 (`TC-01`–`TC-04`):** Hàn xong toàn bộ phíp lỗ và header cái nhưng để trống `ESP32`, `SHT31-D`, `BH1750`, `OLED`; chỉ cắm lên mạch sau khi đo nguội không chập, chỉnh `LM2596` sao cho `TP2 = 4,9–5,1 V` có tải, và kiểm tra `TP4 (BAT_ADC) <= 1,90 V` ở `8,4 V` cùng điện áp các header `<= 3,3 V`.
2. **Cách ly khi dùng pin thật (`TC-05`):** Không gắn cụm pin `Lishen LR1865SK 2S` vào tải chính khi chưa kiểm tra cầu `SET = 8,4 V`, dòng sạc `<= 1,0 A` trên `TP5100 2S` và mạch bảo vệ `BMS 2S 3A`.
3. **Tách `Gói A` và `Gói B` để không nghẽn tiến độ:** Hào chỉ cần hoàn tất 6 ca nhanh (`TC-01`–`TC-04`, `TC-06`, `TC-07`, tổng ~20–30 phút) kèm ảnh/Serial log là có thể bàn giao mạch sang cho Đông và Huy (nhóm trưởng) chạy các bài bơm lỗi và bài đo dài `PCN-02`–`PCN-05`.

## 3. Các điểm bàn giao trong tuần

- **Huy (nhóm trưởng) → Hào:** Channel ID, bảng thứ tự field/đơn vị, hướng dẫn `bulk_update.json` (gửi Write API Key qua kênh riêng, không lưu lên Git).
- **Đông → Hào & cả nhóm:** Bộ 15 Test Case ([test-cases.csv](../tests/test-cases.csv)), [phiếu bàn giao nhanh](../tests/phieu-ban-giao-nhanh.md) và bảng BOM/tham số thực nhận ([hardware/README.md](../hardware/README.md)).
- **Đức → Hào:** Lưu đồ Vòng 1, cấu hình `MTreg = 31` cho `BH1750` và công thức hiệu chuẩn 2 điểm `BAT_ADC` (`DIVIDER_RATIO = 4,6364`).
- **Hào → Đông, Huy (nhóm trưởng), Đức:** Mạch đã hàn + [phiếu bàn giao nhanh](../tests/phieu-ban-giao-nhanh.md) + ảnh/log `TC-01`–`TC-04`, `TC-06`, `TC-07` và mã commit firmware chạy thật để Đức đối chiếu lưu đồ Vòng 2 và Đông chạy tiếp `TC-08`–`TC-15`.
