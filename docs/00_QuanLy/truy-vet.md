# Bảng truy vết REQ → User Story → Màn hình → Business Rule → thiết kế

Người tổng hợp: Trần Hoài Nam (TV2 – BA). Đây là truy vết thiết kế BC1; chưa có test case chạy.

| REQ | User Story | Màn hình prototype | Business Rule | Thiết kế liên quan | Trạng thái |
|---|---|---|---|---|---|
| REQ-01 | US-M1-01, US-M1-02 | M1-01 | BR-01, BR-02 | project-context, API/auth đề xuất | Prototype mô phỏng |
| REQ-02 | US-M1-03 | M1-02 | BR-03..05, BR-08 | ERD; context | Prototype mô phỏng |
| REQ-03 | US-M2-01, US-M2-02 | M2-01 | BR-06, BR-07 | requirements, user stories, menu fixture | Prototype mô phỏng |
| REQ-04 | US-M3-01..04 | M3-01..04 | BR-08..11 | `03_FS/FS_M3.md`, ERD/API chung | Prototype mô phỏng; hợp đồng cần xác nhận |
| REQ-05 | US-M3-03/04 | M3-03/04 | BR-02, BR-10/11 | `03_FS/FS_M3.md` | Prototype mô phỏng; hủy đơn còn xung đột |
| REQ-06 | US-M4-01 | M4-01 | BR-12 | `02_ThietKe/ERD.md`, `API.md`, `03_FS/FS_M4_ThanhToan_BaoCao.md` | Thiết kế/prototype; chưa chạy |
| REQ-07 | US-M4-02 | M4-02 | BR-02, BR-13 | ERD/API M4 | Thiết kế/prototype; giờ ca cần xác nhận |
| REQ-08 | US-M5-02 | M5-02 | BR-17..19 | `03_FS/FS_M5_AI.md`; AI-06..10 | Prototype mô phỏng; AI Not Run |
| REQ-09 | US-M5-01 | M5-01 | BR-14..16 | `03_FS/FS_M5_AI.md`; AI-01..05 | Prototype mô phỏng; AI Not Run |
| REQ-10 | US-M1-02, US-M3-01, US-M4-01, US-M5-02 | M1–M5 | BR-01/02, 08/09, 12/17 | API/auth, prototype, Test Plan design | Nguyên tắc liên module; cần BA chốt |

## Lưu ý mã và trạng thái

- BR được quản lý tập trung tại `docs/01_PhanTich/business-rules.md`. Các tham chiếu M5 cũ BR-M5-* được thay bằng BR-14..19.
- Mã `HC/TK/ST` trong context chưa khớp fixture `CN01/CN02/CN03`; demo dùng HC/A03 trong prototype mới, còn fixture M5 giữ tên CN trong một số tài liệu. PM/BA cần quyết định canonical code và ánh xạ.
- `Đã có` ở bảng này nghĩa là có thiết kế/artifact, không có nghĩa test đạt hay nghiệp vụ đã duyệt.
