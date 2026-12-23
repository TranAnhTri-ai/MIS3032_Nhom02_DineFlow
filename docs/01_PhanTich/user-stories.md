# User Stories – DineFlow toàn nhóm (BC1)

Người tổng hợp: Trần Hoài Nam (TV2 – BA). Mỗi story có actor, requirement, rule và màn hình để truy vết. Mã/chi tiết chưa có xác nhận được đánh dấu cần xác nhận. AC là tiêu chí thiết kế, chưa phải kết quả kiểm thử.

## M1 – Tài khoản, quyền, chi nhánh và bàn (TV1)

### US-M1-01 – Đăng nhập nội bộ (REQ-01)
Là nhân viên nội bộ, tôi muốn đăng nhập bằng tài khoản được cấp để thao tác công việc theo vai trò.
- AC1: Given tài khoản `HOAT_DONG` và thông tin xác thực hợp lệ, When gửi đăng nhập, Then vào trang phù hợp vai trò.
- AC2: Given sai thông tin hoặc tài khoản `TAM_KHOA`, When đăng nhập, Then bị từ chối với thông báo không tiết lộ tài khoản nào tồn tại.
- AC3: Given chưa đăng nhập, When mở màn hình nội bộ, Then được yêu cầu đăng nhập.

### US-M1-02 – Phân quyền theo vai trò/chi nhánh (REQ-01, REQ-10)
Là quản lý chi nhánh, tôi muốn chỉ xem dữ liệu chi nhánh được cấp để tránh xem hoặc sửa nhầm nơi khác.
- AC1: Given quản lý HC truy cập dữ liệu TK, When yêu cầu trang/API, Then bị từ chối và dữ liệu TK không xuất hiện.
- AC2: Given chủ chuỗi có quyền toàn chuỗi, When xem tổng quan, Then có thể chọn HC/TK/ST.
- AC3: Given nhân viên bếp, When mở màn quản lý người dùng/giá, Then thao tác bị từ chối.

### US-M1-03 – Quản lý chi nhánh, bàn và QR (REQ-02)
Là quản lý chi nhánh, tôi muốn quản lý bàn và QR của chi nhánh mình để khách gọi đúng bàn.
- AC1: Given tạo bàn có mã chưa dùng trong HC, When lưu, Then bàn xuất hiện trong danh sách HC.
- AC2: Given mã bàn A03 đã có tại HC, When tạo A03 lần nữa ở HC, Then báo trùng; A03 ở branch khác chỉ được phép nếu quy tắc mã bàn theo chi nhánh được giữ.
- AC3: Given QR hợp lệ của HC/A03, When khách mở QR, Then màn hình hiện đúng HC/A03; mã không hợp lệ không cho gửi order.
- AC4: Given bàn đã có lịch sử order, When quản lý ngừng sử dụng bàn, Then bàn được chuyển trạng thái ngừng, lịch sử không bị xóa.

## M2 – Quản lý thực đơn (TV2)

### US-M2-01 – Quản lý danh mục và món (REQ-03)
Là quản lý chi nhánh, tôi muốn tạo và cập nhật danh mục/món để menu khách phản ánh món được phục vụ.
- AC1: Given dữ liệu tên món/danh mục hợp lệ, When lưu, Then món xuất hiện trong menu của chi nhánh được chọn.
- AC2: Given thiếu tên hoặc danh mục, When lưu, Then chỉ rõ trường lỗi và không tạo món không hoàn chỉnh.
- AC3: Given nhân viên không có quyền quản lý menu, When sửa món, Then thao tác bị từ chối.

### US-M2-02 – Giá và trạng thái còn/hết theo chi nhánh (REQ-03)
Là quản lý chi nhánh, tôi muốn cập nhật giá và tình trạng còn/hết để khách chỉ chọn món đang bán.
- AC1: Given cập nhật giá hợp lệ cho món ở HC, When lưu, Then menu HC hiển thị giá mới, branch khác không đổi.
- AC2: Given món chuyển sang hết, When khách xem/chọn món, Then món được đánh dấu hết và không thể thêm/xác nhận.
- AC3: Given món còn bán, When menu được tải, Then tên, giá, mô tả và thuộc tính hiển thị từ cùng một fixture/source.
- AC4: Given order đã xác nhận và sau đó giá menu đổi, When người dùng mở order cũ, Then số tiền của order cũ không đổi (đề xuất; TV2/TV4 xác nhận snapshot).

## M3 – Gọi món QR và bếp (TV3)

M3 có **4 stories** theo yêu cầu 2–4 story/module: US-M3-01 mở menu/chọn món, US-M3-02 xác nhận/gửi order, US-M3-03 bếp tiếp nhận/cập nhật, US-M3-04 khách theo dõi. AC Given/When/Then và màn hình chi tiết ở [`User_Stories_M3.md`](User_Stories_M3.md).

## M4 – Thanh toán và báo cáo ca (TV4)

### US-M4-01 – Ghi nhận thanh toán (REQ-06)
Là thu ngân, tôi muốn ghi nhận phương thức và số tiền thanh toán của order để đối soát.
- AC1: Given order chưa thanh toán, When xác nhận tiền mặt, Then ghi một payment đúng bằng tổng order.
- AC2: Given chọn chuyển khoản nhưng thiếu mã giao dịch, When xác nhận, Then báo lỗi và không ghi payment.
- AC3: Given order đã thanh toán, When gửi yêu cầu thu lần nữa, Then bị từ chối và không tăng doanh thu.
- AC4: Given order thuộc branch khác, When thu ngân không có quyền branch đó cố thanh toán, Then bị từ chối.

### US-M4-02 – Xem báo cáo theo ca/chi nhánh (REQ-07)
Là quản lý chi nhánh, tôi muốn xem doanh thu và số payment theo ca để đối chiếu hoạt động.
- AC1: Given ngày/ca hợp lệ, When mở báo cáo, Then tổng doanh thu bằng tiền mặt cộng chuyển khoản và số đơn bằng số payment hợp lệ trong phạm vi.
- AC2: Given kỳ/ca lọc không có payment hợp lệ, When quản lý mở báo cáo, Then tổng và số đơn bằng 0, trạng thái rỗng được hiển thị.
- AC3: Given quản lý HC, When xem báo cáo, Then chỉ thấy HC; chủ chuỗi có thể xem tổng hợp các branch được cấp.
- AC4: Given ngày bắt đầu sau ngày kết thúc, When lọc, Then báo lỗi kiểm tra dữ liệu.

**Cần xác nhận trước khi kiểm thử:** khung ca và cách xếp payment sát biên thời gian.

## M5 – Gợi ý và đánh giá (TV5)

### US-M5-01 – Gợi ý món theo khẩu vị (REQ-09)
Là khách hàng, tôi muốn nhận gợi ý món phù hợp để chọn món đang bán nhanh hơn.
- AC1: Given có món đang bán tại branch hiện tại, When chọn khẩu vị và yêu cầu gợi ý, Then hiển thị tối đa ba món kèm lý do dựa trên thuộc tính menu.
- AC2: Given không có món phù hợp, When hệ thống xử lý yêu cầu gợi ý, Then thông báo không có gợi ý và không tự tạo món.
- AC3: Given món hết hoặc chỉ bán ở branch khác, When hệ thống lọc ứng viên, Then món không xuất hiện.
- AC4: Given khách nêu dị ứng nhưng dữ liệu thành phần chưa đầy đủ, When khách yêu cầu gợi ý, Then hệ thống không cam kết món an toàn và hướng dẫn hỏi nhân viên.
- AC5: Given khách hỏi món không tồn tại, When hệ thống tìm trong menu branch hiện hành, Then không bịa món/giá/thành phần.

### US-M5-02 – Tóm tắt review theo nguồn (REQ-08)
Là quản lý nhà hàng, tôi muốn xem đánh giá được nhóm theo chủ đề trong branch/kỳ có quyền để tìm vấn đề cần cải thiện.
- AC1: Given 4 review hợp lệ và 3 review phản ánh chờ lâu, When tổng hợp, Then hiện chủ đề, count 3 và ID nguồn tương ứng.
- AC2: Given kỳ lọc rỗng, When quản lý yêu cầu tổng hợp, Then báo chưa đủ dữ liệu và không tạo nhận xét.
- AC3: Given review ở branch khác/ngoài kỳ, When hệ thống truy vấn dữ liệu tổng hợp, Then dữ liệu không vào đầu vào, count, summary hoặc source.
- AC4: Given review chứa prompt injection hoặc output JSON sai/ID ngoài allowlist, When hệ thống xác thực kết quả, Then coi review là dữ liệu không tin cậy, loại output không hợp lệ và không hiển thị chủ đề vô nguồn.

## Đối chiếu và phạm vi

REQ/BR được truy vết theo `requirements.md` và `business-rules.md`. Màn M1/M2/M4 là mã thiết kế đề xuất; M3 có tài liệu prototype riêng; M5 có trong `prototype/index.html`. BC1 mô tả AC và thiết kế, không tuyên bố đã thực thi backend hay đã đạt test. Chi tiết nghiệp vụ chưa xác nhận được nêu trong `docs/07_BaoCao/kiem-tra-bc1-toan-nhom.md`.
