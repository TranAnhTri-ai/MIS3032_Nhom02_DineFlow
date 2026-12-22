# Bảng truy vết REQ → User Story → Màn hình/API → Test

Người viết: Nguyễn Thị Mẫn (PM). Các mã theo quy ước chung DineFlow, gắn với stories M1 và test case sẽ chạy ở Báo cáo 2.

| REQ | User Story | Màn hình / API | Business Rule | Test case | Kết quả |
| --- | --- | --- | --- | --- | --- |
| REQ-01 | US-M1-01 | `/dang-nhap`; `POST /api/auth/dang-nhap`; middleware | BR-01, BR-02 | TC-M1-01..05 | Chưa chạy – dự kiến BC2 |
| REQ-08 | US-M1-02 | `/quan-ly/nguoi-dung`; `/api/nguoi-dung` | BR-01, BR-02 | TC-M1-06..10 | Chưa chạy – dự kiến BC2 |
| REQ-09 | US-M1-03 | `/quan-ly/chi-nhanh`; `/api/chi-nhanh`, `/api/ban` | BR-03, BR-04, BR-05 | TC-M1-11..15 | Chưa chạy – dự kiến BC2 |

REQ-01/08/09 và BR-01..05 là mã khởi tạo để BA dùng thống nhất. Cột kết quả thể hiện đúng trạng thái hiện tại, chưa khẳng định test đạt.
