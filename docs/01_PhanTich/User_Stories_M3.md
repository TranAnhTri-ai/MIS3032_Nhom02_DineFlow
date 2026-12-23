# User Stories & Acceptance Criteria – M3 (TV3)

Đây là chi tiết bổ sung cho M3. Mã và nội dung phải đồng bộ với bản tổng hợp `user-stories.md`; AC mô tả tiêu chí thiết kế, chưa phải kết quả chạy.

## US-M3-01 – Mở menu theo QR và chọn món (REQ-04)

Là khách hàng tại bàn, tôi muốn quét QR và chọn món còn bán để order gắn đúng bàn.

- AC1: Given QR hợp lệ của HC/A03, When khách mở liên kết, Then menu hiện HC/A03 và món của HC.
- AC2: Given QR thiếu mã bàn hoặc sai chữ ký/ngữ cảnh, When khách mở liên kết, Then hiện lỗi và không cho tạo order.
- AC3: Given món còn bán tại HC, When khách thêm món và nhập số lượng nguyên dương, Then giỏ hiện đúng món, giá, số lượng và ghi chú.
- AC4: Given món hết hàng, When khách thử thêm món, Then thao tác bị chặn và trạng thái hết món được thông báo.

## US-M3-02 – Xem lại và gửi order (REQ-04)

Là khách hàng, tôi muốn xem lại món và ghi chú trước khi gửi để tránh nhầm order.

- AC1: Given giỏ có món, When khách mở xác nhận, Then thấy tên món, số lượng, ghi chú và tổng tạm tính.
- AC2: Given giỏ rỗng, When khách chọn xác nhận, Then order không được gửi và trạng thái rỗng được giải thích.
- AC3: Given giỏ hợp lệ, When hệ thống nhận tạo order thành công, Then trả mã order gắn branch/table của QR.
- AC4: Given gửi thất bại, When API trả lỗi, Then giỏ được giữ nguyên và UI không báo thành công.
- AC5: Given cùng request được gửi lặp, When backend nhận lại request có idempotency key, Then chỉ tạo tối đa một order (cơ chế đề xuất, cần TV4 xác nhận).

## US-M3-03 – Bếp tiếp nhận và cập nhật trạng thái (REQ-04, REQ-05)

Là nhân viên bếp, tôi muốn xem order thuộc chi nhánh mình và cập nhật trạng thái để chế biến đúng yêu cầu.

- AC1: Given có order mới của HC/A03, When bếp HC mở danh sách, Then thấy mã order, bàn, giờ nhận, món, số lượng và ghi chú.
- AC2: Given bếp TK đăng nhập, When tải danh sách, Then order HC không xuất hiện.
- AC3: Given item ở `MOI`, When bếp bắt đầu chế biến, Then item thành `DANG_CHE_BIEN`; khi hoàn tất, item thành `DA_XONG`.
- AC4: Given cập nhật trạng thái lỗi, When UI nhận lỗi, Then giữ trạng thái trước và hiển thị thông báo.
- AC5: Given các item trong order đã hoàn tất, When bếp xác nhận hoàn tất order, Then order chuyển `SAN_SANG` theo state machine trong project-context (cần TV1/TV3 xác nhận rule aggregate).

## US-M3-04 – Theo dõi order tại bàn (REQ-04, REQ-05)

Là khách hàng, tôi muốn xem trạng thái order đã gửi để biết món đang được xử lý đến đâu.

- AC1: Given khách có mã order hợp lệ gắn với bàn hiện tại, When mở trang theo dõi, Then thấy mã order và trạng thái mới nhất.
- AC2: Given order chưa sẵn sàng, When khách xem trạng thái, Then hệ thống không hiển thị là đã phục vụ.
- AC3: Given order chuyển sang `SAN_SANG`, When trạng thái được tải lại, Then khách thấy món sẵn sàng; chỉ chuyển `DA_PHUC_VU` khi nhân viên xác nhận đã phục vụ.
- AC4: Given mã order không hợp lệ, When khách tra cứu, Then hiện lỗi không tiết lộ dữ liệu order khác.

## Màn hình

| Mã | Màn hình | Stories |
|---|---|---|
| M3-01 | Menu QR/chi tiết món | US-M3-01 |
| M3-02 | Giỏ/xác nhận/gửi order | US-M3-02 |
| M3-03 | Màn hình bếp | US-M3-03 |
| M3-04 | Theo dõi trạng thái khách | US-M3-04 |

Prototype BC1 hiện gộp các màn thành tab M3; chưa có route thật, persistence hoặc backend.
