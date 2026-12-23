# Hiểu bài toán – TV1 Nguyễn Thị Mẫn (PM/M1)

## Bối cảnh và vấn đề

Theo đề bài, DineFlow có ba chi nhánh đang nhận order bằng giấy và bếp thường làm nhầm món. Phiếu giấy có thể làm thông tin bàn, ghi chú hoặc món thiếu rõ; tài liệu hiện chưa có số liệu khảo sát đã xác nhận để định lượng thiệt hại. Các con số trong Charter là giả định học tập, không phải kết quả đo thực tế.

Hệ quả cần giải quyết gồm thời gian hỏi lại/đối chiếu phiếu, chi phí nhân công và nguyên liệu khi phải làm lại, cùng sai sót gắn nhầm bàn/chi nhánh. Đây là tác động định tính; chưa có số tiền hay tần suất thực đo.

## Module M1 giải quyết gì

M1 thiết kế tài khoản nội bộ, vai trò, quyền theo chi nhánh, danh mục chi nhánh, bàn và ngữ cảnh QR. Mục tiêu là nhân viên chỉ thao tác trong phạm vi được cấp và order bắt đầu từ đúng chi nhánh/bàn. M1 không tự quyết định nghiệp vụ menu, chế biến, thanh toán hay AI.

## Người dùng và công việc

- Chủ chuỗi: theo dõi phạm vi toàn chuỗi, quản lý chi nhánh và tài khoản cấp quản lý.
- Quản lý chi nhánh: quản lý bàn/tài khoản trong chi nhánh được cấp.
- Nhân viên bếp, phục vụ, thu ngân: chỉ vào các màn hình theo trách nhiệm và chi nhánh.
- Khách: không cần tài khoản nội bộ; QR dẫn đến branch/table được cấu hình.

## Tiêu chí đo thành công

AC thiết kế gồm đăng nhập thành công/bị từ chối, chặn truy cập sai role/branch, và QR HC/A03 mở đúng bàn. Mục tiêu định lượng trong Charter như thời gian xử lý cần được xác nhận/đo sau khi có sản phẩm; chưa có kết quả đo trong BC1. Prototype M1 hiện mô phỏng UI, không xác thực thật.

**Bằng chứng:** `project-charter.md`, `project-context.md`, `user-stories.md` (US-M1), `business-rules.md` (BR-01..05), prototype tab M1. Thành viên cần xác nhận nội dung cá nhân và bổ sung task card/log/evidence thật.
