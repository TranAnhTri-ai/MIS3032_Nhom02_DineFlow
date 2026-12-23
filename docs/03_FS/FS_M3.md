# DineFlow – Functional Specification M3
**Module:** Gọi món qua QR và màn hình bếp  
**Owner:** Tôn Thất Nhật Tân – VT3 UI/UX + Frontend  
**Version:** 1.0 – Draft

## 1. Mục tiêu
Cho phép khách tại bàn xem thực đơn, chọn món, gửi đơn đến bếp và theo dõi trạng thái chế biến. Nhân viên bếp xem đơn và cập nhật trạng thái.

## 2. Tác nhân
- Khách hàng: truy cập menu, quản lý giỏ, gửi đơn, xem trạng thái.
- Nhân viên bếp: xem đơn đến và cập nhật trạng thái chế biến.

## 3. Tiền điều kiện
- QR bàn đã được M1/M4 cấu hình và gắn với chi nhánh, bàn hợp lệ.
- Thực đơn và trạng thái còn/hết món do M2 cung cấp.
- API/backend của M4 sẵn sàng tiếp nhận đơn và trả trạng thái.

## 4. Đặc tả chức năng
### FR-M3-01 – Truy cập menu
Frontend nhận mã chi nhánh và bàn từ QR/deep link, yêu cầu dữ liệu menu, hiển thị đúng chi nhánh/bàn. Nếu mã không hợp lệ, hiển thị thông báo lỗi và hướng dẫn liên hệ nhân viên.

### FR-M3-02 – Hiển thị menu
Hiển thị tên, ảnh, mô tả, giá, danh mục và tình trạng còn món. Món hết hàng không cho thêm vào giỏ. Có thể lọc theo danh mục.

### FR-M3-03 – Quản lý giỏ hàng
Cho phép thêm món, tăng/giảm số lượng, xóa món và nhập ghi chú. Tổng tiền tạm tính được cập nhật tức thời. Số lượng phải là số nguyên dương; không chấp nhận món hết hàng.

### FR-M3-04 – Gửi đơn
Trước khi gửi, hiển thị món, số lượng, ghi chú và tổng tạm tính. Khi xác nhận, frontend gửi payload tới API tạo đơn. Nếu thành công, hiển thị mã đơn và xóa giỏ; nếu thất bại, giữ giỏ và hiển thị lỗi để khách thử lại. Chống gửi trùng bằng request idempotency do backend hỗ trợ.

### FR-M3-05 – Theo dõi trạng thái
Hiển thị mã đơn và trạng thái: Mới, Đang chế biến, Hoàn thành. Trạng thái lấy từ backend, cập nhật bằng polling hoặc WebSocket tùy quyết định kỹ thuật của nhóm.

### FR-M3-06 – Màn hình bếp
Hiển thị danh sách đơn theo thời gian nhận, mã đơn, bàn, thời gian, món, số lượng và ghi chú. Có bộ lọc trạng thái nếu được thống nhất với BA.

### FR-M3-07 – Cập nhật trạng thái bếp
Nhân viên bếp có thể chuyển trạng thái theo luồng hợp lệ Mới → Đang chế biến → Hoàn thành. UI cần phản ánh kết quả API; nếu API lỗi thì giữ trạng thái cũ và hiển thị thông báo.

## 5. Quy tắc nghiệp vụ
- BR-M3-01: Mỗi phiên gọi món phải gắn với một bàn hợp lệ.
- BR-M3-02: Không cho đặt món đang hết hàng.
- BR-M3-03: Số lượng mỗi món tối thiểu là 1.
- BR-M3-04: Đơn đã gửi không được sửa trực tiếp trong giỏ; yêu cầu thay đổi xử lý theo quy trình nhà hàng.
- BR-M3-05: Chỉ nhân viên bếp được phép cập nhật trạng thái chế biến.
- BR-M3-06: M3 không xử lý thanh toán; chỉ hiển thị thông tin cần thiết và bàn giao sang M4.

## 6. Dữ liệu giao tiếp đề xuất
**Create order request**
```json
{
  "branchId": "BR-01",
  "tableId": "TB-05",
  "items": [{"menuItemId": "FOOD-01", "quantity": 2, "note": "Ít cay"}],
  "customerNote": "Không hành",
  "idempotencyKey": "client-generated-unique-key"
}
```
**Create order response**
```json
{
  "orderId": "DF-0001",
  "trangThai": "MOI",
  "createdAt": "2026-12-21T12:00:00Z"
}
```
**State machine đồng bộ project-context:** trạng thái order `MOI → DANG_XU_LY → SAN_SANG → DA_PHUC_VU`; trạng thái món `MOI → DANG_CHE_BIEN → DA_XONG → DA_PHUC_VU`. Các mã trong tài liệu là thiết kế nghiệp vụ BC1, không phải API đã triển khai. Hủy order chỉ khi `MOI`; actor hủy cần PM/BA chốt vì context hiện ghi là giả định.

## 7. Giao diện
- Customer: Menu, chi tiết món (có thể là modal), giỏ hàng, xác nhận, theo dõi đơn.
- Kitchen: Danh sách đơn, chi tiết đơn, nút chuyển trạng thái.
- Responsive: ưu tiên mobile cho khách; tablet/desktop cho bếp.

## 8. Ngoại lệ
- QR không hợp lệ: hiển thị lỗi, không cho đặt món.
- Menu/API không tải được: hiển thị trạng thái lỗi và nút thử lại.
- Giỏ trống: không cho gửi đơn.
- Món hết hàng tại thời điểm gửi: backend từ chối item không khả dụng; frontend thông báo và yêu cầu cập nhật giỏ.
- Gửi đơn lỗi/mất mạng: giữ nội dung giỏ, không báo thành công giả.
- Cập nhật trạng thái thất bại: giữ trạng thái hiện tại, cho phép thử lại.

## 9. Giới hạn phiên bản prototype
Prototype hiện dùng dữ liệu giả lập trong JavaScript, chưa gọi API, chưa xác thực tài khoản bếp, chưa có QR thật, chưa lưu dữ liệu lâu dài. Các điểm này phải hoàn thiện khi tích hợp backend.
