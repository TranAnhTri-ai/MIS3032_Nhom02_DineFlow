# Phân vai nhóm DineFlow

Nhóm 5 người, mỗi người giữ 1 vai trò chung và tự làm trọn 1 module (từ user story đến code và test). Chốt ngày 21/12/2026.

| Thành viên | Vai trò chung | Module cá nhân | Trách nhiệm chung với nhóm | Liên hệ |
| --- | --- | --- | --- | --- |
| Nguyễn Thị Mẫn (MSSV: 241121514132; Lớp: 50K14.1) | VT1 – PM (Trưởng nhóm) | M1 – Đăng nhập, người dùng, phân quyền, danh mục chi nhánh, bàn | Project Charter, kế hoạch, bảng công việc (Trello/GitHub Projects), biên bản họp, Release Note | Facebook: Mẫn Nguyễn |
| Trần Hoài Nam (MSSV: 241121514137; Lớp: 50K14.1) | VT2 – BA | M2 – Thực đơn | Quy trình AS-IS/TO-BE, Requirements (REQ-xx), Business Rules, User Stories cho cả nhóm | Facebook: Hoai Nam|
| Tôn Thất Nhật Tân (MSSV: 241121514155; Lớp: 50K14.1) | VT3 – UI/UX + Frontend | M3 – Gọi món qua QR và màn hình bếp | Wireframe, prototype bấm được, design system (màu, font, component), dựng khung frontend | Facebook: Tan Nhat|
| Phan Quế Trâm (MSSV: 241121514165; Lớp: 50K14.1) | VT4 – Backend + DevOps | M4 – Thanh toán và báo cáo ca | Thiết kế CSDL (ERD), danh sách API, repo GitHub, triển khai bản demo lên cloud | Facebook: Trâm Phan |
| Trần Anh Trí (MSSV: 241121514169; Lớp: 50K14.1) | VT5 – QA + AI Engineer | M5 – Tóm tắt đánh giá của khách theo chủ đề; gợi ý món theo khẩu vị | Test Plan, Test Cases cho cả nhóm, báo cáo lỗi, đánh giá chất lượng tính năng AI | Facebook: Trần Trí|

## Quy ước làm việc

- Họp nhóm 20 phút tối thứ Hai và thứ Tư qua Google Meet; Mẫn ghi biên bản trong `bien-ban-hop.md`.
- Mỗi việc là 1 thẻ trên GitHub Projects, có người phụ trách và hạn. Không có thẻ = không tính đóng góp.
- Mỗi người code trên nhánh `feature/Mx-ten-chuc-nang`, mở Pull Request, 1 người khác review rồi mới merge vào `main`.
- Quyết định ảnh hưởng người khác (đổi API, đổi bảng, đổi quy tắc nghiệp vụ) ghi vào `decision-log.md` trước khi làm.
- Mọi lần dùng AI đáng kể ghi vào `06_AI_Log/AI_Usage_Log_<Ten>.md`.
- Definition of Done của 1 user story: code đã merge, có test case trong `test-cases.xlsx` với kết quả Đạt, FS đã cập nhật, chạy được trên bản demo.
