# Kế hoạch viết báo cáo & Phân công 3 thành viên — Smart Warehouse

Tài liệu này hướng dẫn chi tiết cách phân chia công việc viết báo cáo LaTeX cho 3 thành viên (**Phần cứng & Firmware**, **PC Gateway & Edge AI**, **CoreIOT & Cloud**) theo đúng chuẩn mẫu `BaoCaoMau_BaiTapLon_IoT.docx` và thể hiện rõ **tư duy kỹ thuật — thiết kế — làm sản phẩm**.

---

## 1. Quy ước làm việc trên LaTeX (tránh xung đột Git)

- **File chính:** `main.tex` — chỉ chỉnh sửa khi bật/tắt chế độ hướng dẫn:
  - Khi đang viết: giữ `\showguidetrue` để thấy các hộp gợi ý xanh dương và nhãn `[Phụ trách: ...]`.
  - Khi xuất PDF nộp bài: đổi thành `\showguidefalse` và xử lý hết các thẻ `\todo{...}` màu đỏ.
- **Tách file theo người phụ trách:** Chương 3 được tách thành 3 file riêng:
  - `content/ch3_hw.tex` → **Thành viên 1 (Phần cứng & Firmware)**
  - `content/ch3_gw.tex` → **Thành viên 2 (PC Gateway & Edge AI)**
  - `content/ch3_coreiot.tex` → **Thành viên 3 (CoreIOT & Cloud)**
- **Lưu ảnh:** Đặt tất cả ảnh chụp mạch, sơ đồ kiến trúc, ảnh Dashboard, biểu đồ vào thư mục `images/` (tạo mới khi có ảnh) và thay thế các lệnh `\placeholderfig{...}{...}` bằng `figure` + `\includegraphics`.

---

## 2. Phân công chi tiết từng thành viên

### Thành viên 1 — Phan Quốc Huy (2411250) — Phần cứng, Node cảm biến & ESP-NOW (`grain_node`, `outdoor_node`, `EspNow_node`)
- **Các mục phụ trách:**
  - `1.5` Phạm vi và giới hạn (lý do gộp quạt demo vào `grain_node`, giữ interface để tách sau).
  - `2.3.1` Lớp cảm biến và chấp hành + `2.6` Danh sách thiết bị phần cứng.
  - `2.3.2` (nửa đầu) Giao tiếp ESP-NOW & Serial JSON Lines.
  - `3.1`, `3.2`, `3.3` (`content/ch3_hw.tex`).
  - `4.1` Kịch bản 1 & 4 + số liệu đo ESP-NOW (tỉ lệ mất gói theo khoảng cách, độ trễ serial).
  - `6.2`, `6.4` (phần PlatformIO build/upload).
- **Cần chuẩn bị trước khi viết:**
  1. Sơ đồ đấu nối GPIO (Fritzing / Draw.io) + ảnh chụp phần cứng thực tế có chú thích rõ.
  2. Bảng định nghĩa khung nhị phân ESP-NOW (kích thước từng trường, CRC, `__attribute__((packed))`).
  3. Log Serial thực tế chứng minh tách bạch hoàn toàn log debug khỏi luồng JSON Lines và lọc trùng `sequence`.
  4. Số liệu đo tỉ lệ mất gói ESP-NOW ở các khoảng cách (ví dụ 5 m, 15 m, 30 m có vật cản).

### Thành viên 2 — Nguyễn Duy Khánh (2411516) — `PC_GateWay` & Edge AI (`src/PC_GateWay`)
- **Phối hợp:** Cùng Trương Đình Huấn thiết kế phần cloud kết nối cho `PC_GateWay`.
- **Các mục phụ trách:**
  - `1.2` Các giải pháp liên quan (phối hợp TV3).
  - `2.1` Kiến trúc tổng thể (vẽ sơ đồ 5 thành phần & 2 luồng dữ liệu/lệnh) + `2.2` Phân rã chức năng.
  - `2.3.2` (nửa sau) Giao tiếp MQTT/HTTPS với CoreIOT + `2.3.3` Lớp IoT Gateway + `2.3.4` Lớp AI + `2.5` Công nghệ mới (nếu có).
  - `3.4`, `3.5` (`content/ch3_gw.tex`).
  - `4.1` Kịch bản 2 & 3 + `4.2` Tổng hợp bảng kết quả đo đạc & vẽ biểu đồ.
  - `6.1`, `6.2`, `6.3`, `6.4` (phần Python / PC Gateway).
- **Cần chuẩn bị trước khi viết:**
  1. Sơ đồ kiến trúc tổng thể (`Hình 2.1`) và sơ đồ phân rã chức năng (`Hình 2.2`).
  2. Sơ đồ luồng pipeline trong `PC_GateWay`: `Serial_client` → Validate → Hàng đợi offline (store-and-forward) → Edge AI → CoreIOT MQTT/HTTPS.
  3. Ảnh chụp giao diện giám sát–điều khiển local trên PC Gateway (`T10`).
  4. Bảng/biểu đồ kết quả mô hình Edge AI (Accuracy, F1, Confusion Matrix, thời gian suy luận).
  5. Log chứng minh khi rút mạng Internet 5–10 phút, dữ liệu được lưu đệm và gửi bù 100% khi có mạng lại.

### Thành viên 3 — Trương Đình Huấn (2411160) — CoreIOT, Dashboard (Local & Cloud) & Lắp đặt mô hình
- **Phối hợp:** Thiết kế dashboard ở local (`T10`), đồng bộ dashboard (`T15`), lắp đặt mô hình phần cứng thực tế và cùng Nguyễn Duy Khánh thiết kế phần cloud cho `PC_GateWay`.
- **Các mục phụ trách:**
  - `00_frontmatter.tex` (Thông tin nộp bài, Bảng phân công, Bảng tự đánh giá T01–T15, Danh mục viết tắt).
  - `1.1` Phát biểu vấn đề + `1.6` Cấu trúc báo cáo + `07_tai_lieu_tham_khao.tex` (đảm bảo tối thiểu 5 tài liệu IEEE).
  - `2.3.5` Lớp ứng dụng & CoreIOT + `2.4` Ánh xạ tính năng – yếu tố công nghệ.
  - `3.6`, `3.7` (`content/ch3_coreiot.tex`).
  - `5.1` Kết quả đạt được (tổng hợp bảng đối chiếu `F01–F09`).
  - `6.3` (phần cấu hình token, import Dashboard & RuleChain JSON).
- **Cần chuẩn bị trước khi viết:**
  1. Ảnh chụp cấu hình Gateway `gw-01` và các thiết bị con `grain-01`, `outdoor-01` trên CoreIOT (`T15`).
  2. Ảnh chụp Dashboard hoàn chỉnh hiển thị cả trong kho, khối hạt, ngoài kho và nút RPC quạt (`T11`).
  3. Ảnh chụp sơ đồ RuleChain + giải thích từng node + ảnh chụp Notification cảnh báo thực tế (`T12`, `T13`).
  4. Ảnh chụp/log quá trình tạo gói OTA trên CoreIOT và cập nhật thành công cho node (`T14`).
  5. File export JSON của Dashboard và RuleChain để đưa vào thư mục `coreiot/` trên GitHub.

### Phần làm chung (3 thành viên cùng chốt)
- `1.3` Mục tiêu đề tài & `1.4` Bảng tính năng `F01–F09` (chốt ngay từ đầu để không lệch khi viết Chương 2–5).
- `4.3` Đánh giá hệ thống & `5.2`, `5.3` Hạn chế, Hướng mở rộng.
- `08_phu_luc.tex` (khai báo phạm vi sử dụng công cụ AI).

---

## 3. Bí quyết viết để thể hiện tư duy Thiết kế & Làm sản phẩm (đạt tối đa 2 điểm báo cáo)

1. **Luôn giải thích "Tại sao chọn phương án này?" (Trade-off Analysis):**
   - *Không chỉ viết:* "Nhóm dùng ESP-NOW và PC Gateway."
   - *Hãy viết:* "Thay vì kết nối từng node trực tiếp vào Wi-Fi (tốn năng lượng, dễ rớt mạng trong kho kín, phụ thuộc Internet để xử lý), nhóm chọn mô hình **Edge Gateway nhiều tầng**: các node dùng ESP-NOW tiết kiệm năng lượng gửi về ESP32 Gateway, chuyển qua PC Gateway có hàng đợi lưu đệm khi mất mạng và chạy Edge AI tại chỗ."
2. **Nhấn mạnh tư duy thiết kế phần cứng theo hướng mở rộng:**
   - Giải thích rõ việc gộp quạt demo vào `grain_node` là quyết định tối ưu chi phí cho bản prototype, nhưng hợp đồng lệnh (`target_node_id`, `action: fan.set`) đã được trừu tượng hóa để sẵn sàng tách thành actuator node riêng mà không phải sửa kiến trúc PC Gateway hay CoreIOT.
3. **Thể hiện tư duy kỹ sư về độ tin cậy (Reliability & Fault Tolerance):**
   - Nhắc đến các chi tiết kỹ thuật thực chiến: tránh compiler struct padding trên ESP-NOW, chống trùng `sequence`, tách log debug khỏi luồng JSON Lines trên Serial, giới hạn `duration_s` an toàn khi bật quạt, cơ chế `command_ack` cho cả lệnh điều khiển và từng `ota_chunk` + kiểm tra MD5.
4. **Liên kết chặt chẽ bằng mã định danh:**
   - Mục tiêu (Mục 1.3) $\leftrightarrow$ Tính năng `F01–F09` (Mục 1.4) $\leftrightarrow$ Mã công nghệ `T06–T15` (Mục 2.4) $\leftrightarrow$ Hiện thực & Minh chứng (Chương 3) $\leftrightarrow$ Bảng đo đạc kiểm chứng (Chương 4) $\leftrightarrow$ Tổng kết (Chương 5).
5. **Mọi yếu tố đăng ký điểm trong Bảng A phải có minh chứng kép:**
   - Có mục trình bày rõ trong báo cáo (ảnh/log/sơ đồ) **và** có xuất hiện trong video demo 5–10 phút.
