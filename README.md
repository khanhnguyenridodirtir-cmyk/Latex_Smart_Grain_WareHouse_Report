# Báo cáo Đồ án IoT — Smart Warehouse (Nhà kho lương thực thông minh)

Repository lưu trữ mã nguồn LaTeX cho báo cáo môn học IoT của nhóm.

- Xem phân công chi tiết 3 thành viên và checklist chuẩn bị minh chứng tại: [`document/KeHoach_VietBaoCao.md`](document/KeHoach_VietBaoCao.md)
- Xem mô tả kiến trúc & giao thức hệ thống tại: [`document/Readme.md`](document/Readme.md)

---

## Nguyên tắc viết báo cáo & sử dụng AI (Bắt buộc)

Để báo cáo phản ánh đúng sản phẩm thực tế, tư duy kỹ thuật của nhóm và tránh văn phong AI sáo rỗng / sai lệch chi tiết:

1. **Tự viết ý của mình trước, chỉnh sửa sau:**
   - Khi viết bất kỳ mục nào, hãy **tự gõ ra các ý chính hoặc bản nháp thô** dựa trên phần mình trực tiếp thực hiện (mạch, code, log Serial/MQTT, số liệu đo đạc, ảnh Dashboard...).
   - Sau khi đã có nội dung gốc của bản thân, mới dùng AI để **rà soát chính tả, trau chuốt câu chữ, hoặc hỗ trợ định dạng LaTeX** (bảng biểu, `figure`, `lstlisting`).

2. **Hạn chế tối đa việc giao toàn bộ cho AI viết:**
   - **Không** đưa đề mục/template rồi nhờ AI viết trọn vẹn cả mục hoặc cả chương từ đầu đến cuối.
   - Repo có cấu hình sẵn quy tắc cho AI tại [`AGENTS.md`](AGENTS.md): nếu bạn nhờ AI viết toàn bộ khi chưa có ý/bản nháp của mình, AI sẽ **chặn lại**, chỉ **hướng dẫn ngắn cách viết** hoặc **cấp dàn ý (outline)** nếu bạn chưa biết viết gì.
   - Mọi hỗ trợ từ AI cần trung thực với phần khai báo phạm vi sử dụng công cụ AI ở [`content/08_phu_luc.tex`](content/08_phu_luc.tex).

---

## Cấu trúc thư mục chính

- `main.tex` — File gốc tổng hợp toàn bộ báo cáo (bật/tắt chế độ gợi ý bằng `\showguidetrue` / `\showguidefalse`).
- `Common/` — Trang bìa (`Bia.tex`) và hình ảnh logo/nền.
- `content/` — Các chương báo cáo, tách file theo phần phụ trách để tránh xung đột Git:
  - `ch3_hw.tex` — Phần cứng & Firmware
  - `ch3_gw.tex` — PC Gateway & Edge AI
  - `ch3_coreiot.tex` — CoreIOT & Cloud
- `document/` — Tài liệu mẫu, thông báo, kế hoạch phân công.
- `images/` — Thư mục chứa ảnh chụp mạch, sơ đồ, dashboard, biểu đồ (tự tạo khi thêm ảnh).

---

## Quy ước làm việc Git & LaTeX

1. **Luôn `git pull` trước khi bắt đầu sửa** và chỉ chỉnh sửa đúng các file được phân công.
2. **Không commit file rác / file biên dịch tạm** (`.aux`, `.log`, `.toc`, `main.pdf`, ... đã được cấu hình bỏ qua trong `.gitignore`).
3. **Khi đang viết:** giữ `\showguidetrue` trong `main.tex` để xem các hộp hướng dẫn. **Khi xuất PDF nộp bài:** đổi thành `\showguidefalse` và xử lý hết các thẻ `\todo{...}`.
