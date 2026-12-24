# Danh sách Requirements – DineFlow BC1

Người tổng hợp: Trần Hoài Nam (VT2 – BA). Mã `REQ-01..10` dùng xuyên suốt hồ sơ; mức ưu tiên là đề xuất của nhóm.

## Yêu cầu chức năng

| Mã | Yêu cầu | Ưu tiên | Module | User Story | Màn hình/thiết kế |
|---|---|---|---|---|---|
| REQ-01 | Người dùng nội bộ đăng nhập và thao tác trong vai trò/chi nhánh được cấp; `CHU_CHUOI` xem toàn chuỗi | Cao | M1 | US-M1-01, US-M1-02 | M1-01, M1-02; auth/session |
| REQ-02 | Quản lý chi nhánh, bàn và QR; QR xác định đúng một bàn thuộc đúng chi nhánh | Cao | M1 | US-M1-03 | M1-03, M1-04; ERD |
| REQ-03 | Quản lý danh mục/món, mô tả, giá, thuộc tính/cờ dị ứng và trạng thái còn/hết theo chi nhánh | Cao | M2 | US-M2-01, US-M2-02 | M2-01, M2-02; ảnh 01-Thuc-don (mô phỏng) |
| REQ-04 | Khách xem menu, chọn món/số lượng/ghi chú, gửi order gắn bàn; bếp nhận đúng order và cập nhật trạng thái | Cao | M3 | US-M3-01..04 | M3-01..05; `FS_M3_GoiMonQR.md` |
| REQ-05 | Bếp chỉ xử lý order cùng chi nhánh; giao diện thể hiện trạng thái tải/rỗng/lỗi và dữ liệu món rõ | Cao | M3 | US-M3-02..04 | M3-04, M3-05; `design-system.md` |
| REQ-06 | Thu ngân ghi nhận thanh toán `TIEN_MAT`/`CHUYEN_KHOAN` cho order; số tiền lấy từ order ở server | Cao | M4 | US-M4-01 | M4-01; `API.md`, `ERD.md`, `FS_M4` |
| REQ-07 | Mỗi order tối đa một thanh toán; báo cáo doanh thu/số đơn theo ca và chi nhánh (UTC+7) | Cao | M4 | US-M4-02 | M4-02; `API.md`, `ERD.md`, `FS_M4` |
| REQ-08 | Quản lý xem/tổng hợp đánh giá theo chi nhánh/kỳ có quyền, kèm chủ đề, count, tóm tắt và ID nguồn | Cao | M5 | US-M5-02 | M5-02; `FS_M5_AI.md`, AI-06..10 |
| REQ-09 | Khách nhận tối đa ba gợi ý món đang bán tại chi nhánh theo thuộc tính xác nhận; có nhánh dị ứng | Cao | M5 | US-M5-01 | M5-01; `FS_M5_AI.md`, AI-01..05 |
| REQ-10 | Mọi dữ liệu order, menu, payment, review giới hạn theo branch/role; lỗi không làm mất dữ liệu nhập | Cao | M1–M5 | Liên module | API/auth, prototype, `test-plan.md` |

## Yêu cầu phi chức năng đề xuất

| Mã | Yêu cầu | Cách kiểm tra dự kiến | Trạng thái |
|---|---|---|---|
| NFR-01 | Giao diện tiếng Việt có dấu; chữ thân >= 16px, nút/input >= 44px, bo góc 12px, màu chủ đạo `#EA580C` | Review `design-system.md` và ảnh UI | Đề xuất BC1 |
| NFR-02 | Mobile cho khách, tablet/desktop cho bếp/quản lý; có trạng thái tải/rỗng/lỗi | Review prototype và ảnh 01–09 | Mô phỏng; chưa xác minh browser |
| NFR-03 | Kiểm tra role/branch và tính tiền ở server; lỗi JSON `{ "loi": "..." }` | Review `API.md`, `decision-log.md` (D-03) | Đề xuất từ `project-context.md` |
| NFR-04 | AI chỉ nhận dữ liệu đã lọc; hậu kiểm schema/allowlist; không gọi dịch vụ AI thật ở BC1 | Review `FS_M5_AI.md`, `ai-eval-set.json` | Not Run |

## Truy vết và điểm vênh cần chốt

| REQ | BR liên quan | Story/AC | Prototype | Trạng thái BC1 |
|---|---|---|---|---|
| REQ-01..02 | BR-01..05 | US-M1-01..03 | M1-01..04 | Thiết kế/prototype mô phỏng |
| REQ-03 | BR-06/07/09 | US-M2-01/02 | M2-01/02 | Chưa có ERD/API riêng cho M2 |
| REQ-04..05 | BR-08..11 | US-M3-01..04 | M3-01..05 | `FS_M3` có; M3-04 gộp trong tab M3 |
| REQ-06..07 | BR-12/13 | US-M4-01/02 | M4-01/02 | Lệch endpoint giữa `API.md`, `kien-truc.md`, `FS_M4`; FS ghi `REQ-07, REQ-08` |
| REQ-08..09 | BR-02, BR-14..19 | US-M5-01/02 | M5-01/02 | Có `FS_M5_AI.md`; AI Not Run |
| REQ-10 | BR-01..19 | Liên module | Tất cả | Đề xuất liên module; cần BA/PM xác nhận |