# Hiểu bài toán – TV3 Tôn Thất Nhật Tân (UI/UX + Frontend/M3)

## Bối cảnh và vấn đề

Đề bài cho biết order được ghi bằng giấy và bếp thường làm nhầm món. Thông tin món, số lượng và ghi chú cần đi từ bàn tới bếp dễ đọc, có thể kiểm tra lại. Tài liệu chưa có số đo thật về số order sai hoặc thời gian chờ.

Luồng giấy có thể tốn thời gian chuyển/đọc lại, phát sinh công và nguyên liệu khi phải chế biến lại, đồng thời tăng sai món/bàn; hiện chưa có phép đo hay số tiền đã xác nhận.

## Module M3 giải quyết gì

M3 thiết kế luồng khách mở menu theo QR, chọn món/số lượng/ghi chú, xem lại và gửi order; màn hình bếp của cùng chi nhánh nhận order và cập nhật trạng thái. Thiết kế ưu tiên mobile cho khách, tablet/desktop cho bếp, có lỗi/rỗng và giữ giỏ khi gửi lỗi. QR, API và trạng thái hiện chỉ mô phỏng trong prototype.

## Người dùng và công việc

- Khách: quét QR đúng bàn, xem món, xác nhận order.
- Nhân viên bếp: đọc mã order, bàn, món, số lượng, ghi chú và cập nhật trạng thái.
- Nhân viên phục vụ/quản lý: hỗ trợ luồng bàn/order theo quyền; quyền hủy cần thống nhất trong nhóm.

## Tiêu chí đo thành công

AC thiết kế kiểm tra QR đúng branch/table, order không rỗng, món hết bị chặn, bếp chỉ nhận order cùng branch và cập nhật trạng thái hợp lệ. Mục tiêu thời gian trong Charter là giả định, chưa đo. Prototype M3 hiện chạy bằng fixture cục bộ.

**Bằng chứng:** Design System M3, `docs/02_ThietKe/prototype.md`, `03_FS/FS_M3.md`, US-M3, prototype tab M3 và ảnh cũ trong `05_Release/` (ảnh chỉ bổ trợ). Thành viên cần tự mở browser và xác nhận evidence.
