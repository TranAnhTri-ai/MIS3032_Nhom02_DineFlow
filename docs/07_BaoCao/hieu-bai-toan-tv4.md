# Hiểu bài toán – TV4 Phan Quế Trâm (Backend + DevOps/M4)

## Bối cảnh và vấn đề

Đề bài nêu order giấy và bếp hay làm nhầm tại chuỗi ba chi nhánh. Cuối quy trình, thanh toán và doanh thu phải gắn với đúng order/branch/ca để quản lý đối soát. Chưa có số liệu thực tế xác nhận về sai lệch doanh thu hoặc thời gian tổng hợp.

Đối soát thủ công có thể tiêu tốn thời gian cuối ca; ghi nhận sai hoặc lặp làm lệch báo cáo và cần công sức sửa, còn món làm lại có thể gây tốn nguyên liệu/nhân công. Chưa có số đo chi phí thật.

## Module M4 giải quyết gì

M4 thiết kế thanh toán tiền mặt/chuyển khoản và báo cáo doanh thu theo ca/chi nhánh. Số tiền phải lấy từ order đã tạo; mỗi order chỉ ghi nhận thanh toán một lần; báo cáo tổng từ payment thành công. M4 tham chiếu bảng order/branch/user chung, không tạo hệ thống riêng. ERD/API đang ở mức thiết kế, chưa có backend/database.

## Người dùng và công việc

- Thu ngân: mở order, chọn phương thức, nhập mã giao dịch nếu chuyển khoản và xác nhận.
- Quản lý chi nhánh: xem báo cáo ca trong branch được cấp.
- Chủ chuỗi: xem tổng hợp theo branch.

## Tiêu chí đo thành công

AC thiết kế kiểm tra số tiền bằng order total, thiếu transaction ID bị từ chối, thanh toán lặp không cộng hai lần, và báo cáo theo đúng quyền/phạm vi. Khung giờ ca hiện còn cần PM/BA xác nhận. Không có kết quả transaction/test thật trong BC1.

**Bằng chứng:** `ERD.md`, `API.md`, `FS_M4_ThanhToan_BaoCao.md`, US-M4, BR-12/13, prototype tab M4. Thành viên cần xác nhận schema/ca và bổ sung log cá nhân thật.
