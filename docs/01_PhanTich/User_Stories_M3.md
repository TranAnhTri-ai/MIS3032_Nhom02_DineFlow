# User Stories & Acceptance Criteria – M3
## US-01 Truy cập menu bằng QR
Là khách hàng, tôi muốn quét QR tại bàn để mở đúng thực đơn của chi nhánh và bàn hiện tại.
- AC1: QR hợp lệ mở menu và hiển thị đúng chi nhánh/bàn.
- AC2: QR sai/hết hiệu lực hiển thị thông báo lỗi.
- AC3: Menu hiển thị tên, ảnh, mô tả, giá, tình trạng món.
- AC4: Món hết hàng không thể thêm vào giỏ.

## US-02 Chọn món và quản lý giỏ
Là khách hàng, tôi muốn thêm/xóa món, thay đổi số lượng và ghi chú.
- AC1: Thêm món còn hàng vào giỏ thành công.
- AC2: Tăng/giảm số lượng cập nhật tổng tiền ngay.
- AC3: Số lượng về 0 thì món bị xóa khỏi giỏ.
- AC4: Không thể thêm món hết hàng.
- AC5: Giỏ thể hiện món, số lượng, đơn giá, thành tiền và ghi chú.

## US-03 Xác nhận gửi đơn
Là khách hàng, tôi muốn xác nhận giỏ để gửi yêu cầu chế biến đến bếp.
- AC1: Màn hình xác nhận hiển thị đúng món, số lượng, ghi chú và tổng tạm tính.
- AC2: Giỏ trống không thể gửi.
- AC3: Gửi thành công trả về mã đơn và trạng thái Mới.
- AC4: Đơn xuất hiện trên màn hình bếp.
- AC5: Khi gửi thất bại, giỏ được giữ nguyên và có thông báo lỗi.

## US-04 Tiếp nhận và cập nhật đơn tại bếp
Là nhân viên bếp, tôi muốn xem đơn và cập nhật trạng thái chế biến.
- AC1: Đơn mới hiển thị mã đơn, bàn, thời gian và danh sách món.
- AC2: Ghi chú của khách hiển thị rõ ràng.
- AC3: Có thể chuyển Mới → Đang chế biến.
- AC4: Có thể chuyển Đang chế biến → Hoàn thành.
- AC5: Trạng thái mới được phản ánh ở giao diện theo dõi đơn của khách.
