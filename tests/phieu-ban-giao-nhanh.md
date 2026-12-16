# Phiếu kiểm tra và bàn giao phần cứng nhanh (Gói A)

Dành cho **Hào** thực hiện ngay sau khi hàn xong phíp lỗ và nạp firmware V1 (**mất khoảng 20–30 phút**).  
**Nguyên tắc an toàn:** Bắt buộc hoàn thành **4 cổng `TC-01` → `TC-04`** khi chưa cắm ESP32 và các module cảm biến; **chỉ chạy bằng pin `Lishen 2S` thật khi `TC-05` đạt `ĐẠT`**.

---

## 1. Thông tin lần kiểm tra

- **Ngày kiểm tra:** `____/12/2026`
- **Người kiểm tra (Hàn mạch & Firmware):** `Hào`
- **Người tiếp nhận nghiệm thu (`Gói B`):** `Đông / Huy (nhóm trưởng)`
- **Phiên bản / Mã commit firmware:** `__________________`
- **Nguồn cấp thử nghiệm (`TC-03`–`TC-07`):** `[ ] Nguồn bàn / Adapter + LM2596   [ ] USB 5V (tạm cho TC-06/07)`

---

## 2. Kết quả Gói A (Bắt buộc trước khi bàn giao mạch)

| Bước | Hạng mục | Số liệu thực đo / Quan sát | Kết quả | Minh chứng lưu |
| :-: | :--- | :--- | :---: | :--- |
| **TC-01** | Ngoại quan sau hàn *(chiều `1N5819`, cực tụ `470 µF`, `OLED 1:GND`, `SW1 KCD1`, cầu chì `2 A`, không cầu thiếc)* | Ghi chú: `__________________` | `ĐẠT / CHƯA` | Ảnh 2 mặt phíp: `tests/evidence/TC-01/...` |
| **TC-02** | Đo nguội thông mạch `GND`, chống chập `VBAT/TP2/3V3–GND`, kiểm `SW1` & cầu chì `F1` | `R(TP2-GND) = ____` ; `R(3V3-GND) = ____` | `ĐẠT / CHƯA` | Ảnh đồng hồ: `tests/evidence/TC-02/...` |
| **TC-03** | Chỉnh `LM2596` (`5,35–5,45 V`) & đo **`TP2` (`4,9–5,1 V` có tải)** *(chưa cắm ESP32)* | • `Vin = 8,4 V` → `V_LM = ___ V`, `TP2 = ___ V`<br>• `Vin = 7,3 V` → `V_LM = ___ V`, `TP2 = ___ V`<br>• `Vin = 6,8 V` → `V_LM = ___ V`, `TP2 = ___ V`<br>• `Vin = 6,0 V` *(ghi nhận)* → `TP2 = ___ V` | `ĐẠT / CHƯA` | Ảnh đo TP2: `tests/evidence/TC-03/...` |
| **TC-04** | Đo **`BAT_ADC` (`120 kΩ 1% / 33 kΩ 5%`)** & áp trên các header (`<= 3,3 V`) | • `Vin = 8,4 V` → `TP4 = ____ V` *(cần `<= 1,90 V`)*<br>• `Vin = 7,3 V` → `TP4 = ____ V`<br>• `Vin = 6,0 V` → `TP4 = ____ V`<br>• Cắm riêng ESP32: `TP3 (3V3) = ____ V` | `ĐẠT / CHƯA` | Bảng đo & ảnh: `tests/evidence/TC-04/...` |
| **TC-06** | Khởi tạo tích hợp `I²C`, 3 cảm biến, `OLED`, `LittleFS` | • `I²C Scanner`: `0x44 [ ]  0x23 [ ]  0x3C [ ]`<br>• Chip OLED thực tế: `[ ] SSD1306  [ ] SSD1315`<br>• `DS18B20 (GPIO27)`: `OK / ERR`<br>• `LittleFS`: `OK / ERR` | `ĐẠT / CHƯA` | Serial log & ảnh OLED: `tests/evidence/TC-06/...` |
| **TC-07** | Gửi dữ liệu thử lên `ThingSpeak` (`30 s`, `NTP <= 2 s`) | • Số bản ghi thành công: `____ / 3`<br>• Chênh đồng bộ NTP: `____ s` | `ĐẠT / CHƯA` | Log & ảnh kênh *(đã che API Key)*: `tests/evidence/TC-07/...` |

---

## 3. Xác nhận an toàn khối Pin & Sạc 2S (`TC-05` — trước khi chạy bằng pin thật)

- [ ] Đã kiểm tra chênh áp 2 cell `Lishen LR1865SK`: `U_cell1 = ____ V`, `U_cell2 = ____ V` (`ΔU < 0,05 V`).
- [ ] Đã hàn `BMS 2S` đúng thứ tự `B− → BM → B+`, đo áp không tải `P+/P− = ____ V`.
- [ ] Đã hàn cầu **`SET = 8,4 V`** trên `TP5100`, đo không tải `BAT–GND = ____ V` (`8,40 ± 0,05 V`).
- [ ] Đã kiểm trở đặt dòng `Rs` (`R100`) và xác nhận dòng sạc CC `= ____ A` (`<= 1,0 A`, không vượt `1,3 A` của `LR1865SK`), **tắt `SW1` khi sạc**.
- **Kết luận cho phép vận hành bằng pin thật:** `[ ] ĐƯỢC PHÉP   [ ] CHƯA (giữ dùng nguồn thử/USB)`

---

## 4. Ghi nhận lỗi tồn đọng & Bàn giao sang Gói B

- **Lỗi/hạn chế còn mở (nếu có):** `____________________________________________________`
- **Giới hạn điện áp vận hành an toàn đã kiểm tra:** `___________________________________`
- **Các ca chuyển tiếp cho Đông / Huy (nhóm trưởng) / Đức chạy (`Gói B`):** `TC-08` (LittleFS gửi bù), `TC-09` (rút cảm biến), `TC-10` (quá nhiệt `45 °C`), `TC-11` (hiệu chuẩn 2 điểm `BAT_ADC`), `TC-12..TC-15` (`PCN-02..05`).
