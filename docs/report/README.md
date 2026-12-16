# Báo cáo và slide

Thư mục dành cho bản báo cáo chính thức, bảng truy vết `PCN` và 5 slide báo cáo của **Huy (báo cáo)**. Mỗi kết luận thực nghiệm phải dẫn trực tiếp tới một dòng trong [bảng kết quả kiểm thử](../../tests/results.csv) và số liệu trong [tests/measurements/](../../tests/measurements/README.md).

## Bảng truy vết Yêu cầu Phi chức năng (`PCN`)

| Yêu cầu | Lưu đồ (`docs/flowcharts`) | Mã ca kiểm thử | Kết quả | Minh chứng |
| --- | --- | --- | --- | --- |
| PCN-01a/b · Chu kỳ lấy mẫu `10–60 s` & đồng bộ thời gian `<= 2 s` | `01`, `02` | `TC-07` | Chờ đo | — |
| PCN-02 · Sai số nhiệt độ không khí `MAE <= 0,5 °C` so với đối chứng chuẩn | `02` | `TC-12` | Chờ đo | — |
| PCN-03 · Tỉ lệ bản ghi đủ trường `>= 99%` trong `24 giờ` (`LittleFS` + gửi bù) | `01`, `03` | `TC-08`, `TC-13` | Chờ đo | — |
| PCN-04 · Xả pin 2S (`8,3–8,4 → 6,8 V`) ở `>= 2` mức nhiệt độ chênh `>= 10 °C` & `Lux–ΔT` | `02` | `TC-14` | Chờ đo | — |
| PCN-05 · Ước lượng `Wh/ngày` từ đo dòng `JP1` & cảnh báo quá nhiệt `>= 45 °C` | `02` | `TC-10`, `TC-15` | Chờ đo | — |

*(Ghi chú: Cột Lưu đồ đối chiếu theo mã `01`, `02`, `03` trong [docs/flowcharts/README.md](../flowcharts/README.md) sau khi Đức chốt bản Vòng 2 khớp commit chạy thật của Hào.)*

## Gợi ý khung 5 slide Tuần 9

1. Mục tiêu đề tài và yêu cầu `CN/PCN` phạm vi `V1 (Rev 1.2)`.
2. Cấu trúc phần cứng thực nhận (`BOM`) và sơ đồ khối nguồn–cảm biến.
3. Lưu đồ thuật toán V1 (đọc cảm biến, hiệu chuẩn `BAT_ADC`, `LittleFS`, ThingSpeak).
4. Quy trình kiểm thử 4 tầng (`TC-01`–`TC-15`) và kết quả minh chứng bước đầu (`Gói A`).
5. Công việc tiếp theo cho Tuần 10 (`TC-08`–`TC-15` nghiệm thu chính thức).
