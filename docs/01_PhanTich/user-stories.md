# User Stories

Người viết: mỗi thành viên viết story cho module của mình; Nam rà soát. Mẫu: **Là** [vai trò], **tôi muốn** [hành động] **để** [lợi ích]. Acceptance Criteria dạng Given/When/Then.

## M1 – Đăng nhập, người dùng, phân quyền, chi nhánh và bàn (Mẫn)

**US-M1-01.** Là nhân viên nội bộ, tôi muốn đăng nhập bằng email và mật khẩu để dùng đúng chức năng của nhà hàng.
- AC1: Given tài khoản `HOAT_DONG`, email và mật khẩu đúng, When bấm Đăng nhập, Then vào trang phù hợp vai trò.
- AC2: Given sai email hoặc mật khẩu, Then báo "Email hoặc mật khẩu không đúng" (không cho biết sai cái nào).
- AC3: Given tài khoản `TAM_KHOA`, Then báo "Tài khoản đã bị tạm khóa, vui lòng liên hệ quản lý".
- AC4: Given chưa đăng nhập, When mở trang `/quan-ly`, Then bị chuyển về trang đăng nhập.

**US-M1-02.** Là chủ chuỗi (`CHU_CHUOI`), tôi muốn mỗi nhân viên chỉ thấy dữ liệu chi nhánh mình để tránh sửa nhầm.
- AC1: Given nhân viên chi nhánh `TK`, When mở dữ liệu chi nhánh `HC`, Then báo "Bạn chỉ được thao tác trên dữ liệu chi nhánh của mình" (403).
- AC2: Given `CHU_CHUOI`, When xem danh sách, Then thấy dữ liệu cả 3 chi nhánh (`HC`, `TK`, `ST`).

**US-M1-03.** Là quản lý chi nhánh (`QUAN_LY`), tôi muốn thêm và khóa tài khoản nhân viên để quản lý ca làm.
- AC1: Given tôi là `QUAN_LY` chi nhánh `HC`, When tạo tài khoản nhân viên (`PHUC_VU`/`BEP`/`THU_NGAN`) cho `HC`, Then tạo thành công với trạng thái `HOAT_DONG`.
- AC2: Given tôi là `QUAN_LY`, When tạo tài khoản `QUAN_LY` hoặc `CHU_CHUOI`, Then báo không có quyền.
- AC3: Given tài khoản bị chuyển sang `TAM_KHOA`, When nhân viên đó đăng nhập, Then bị từ chối.

**US-M1-04.** Là chủ chuỗi (`CHU_CHUOI`) hoặc quản lý chi nhánh (`QUAN_LY`), tôi muốn quản lý chi nhánh, bàn và mã QR để mở rộng chi nhánh và giữ lịch sử đơn hàng.
- AC1: Given `CHU_CHUOI` nhập mã chi nhánh 2 chữ cái in hoa chưa dùng, When thêm chi nhánh, Then chi nhánh mới xuất hiện với trạng thái `HOAT_DONG`.
- AC2: Given mã chi nhánh đã tồn tại, Then báo "Mã chi nhánh đã tồn tại".
- AC3: Given `QUAN_LY` thêm bàn `B01` tại `HC`, When lưu, Then tạo bàn kèm QR chứa mã `HC` và `B01`; trùng `B01` trong `HC` báo lỗi, còn `B01` ở `TK` vẫn được phép.
- AC4: Given chi nhánh hoặc bàn đã có order, When ngừng sử dụng, Then chuyển sang `TAM_NGUNG` (không xóa cứng) để giữ lịch sử.

## M2 – Quản lý thực đơn và giá món (Nam)

**US-M2-01.** Là quản lý chi nhánh (`QUAN_LY`), tôi muốn tạo và cập nhật danh mục, món ăn, mô tả, thuộc tính và cờ dị ứng để thực đơn phản ánh đúng món đang phục vụ.
- AC1: Given dữ liệu tên món, danh mục, thuộc tính và cờ dị ứng hợp lệ, When lưu, Then món xuất hiện trong thực đơn của chi nhánh được chọn.
- AC2: Given thiếu tên món hoặc danh mục, When lưu, Then báo lỗi rõ trường thiếu và không tạo món.
- AC3: Given nhân viên không có quyền quản lý thực đơn, When tạo hoặc sửa món, Then bị từ chối (403).

**US-M2-02.** Là quản lý chi nhánh (`QUAN_LY`), tôi muốn cập nhật giá bán và trạng thái còn/hết theo chi nhánh để khách chỉ chọn món khả dụng.
- AC1: Given cập nhật giá hợp lệ cho món tại chi nhánh `HC`, When lưu, Then thực đơn `HC` hiển thị giá mới và các chi nhánh khác không đổi.
- AC2: Given món chuyển sang hết món tại chi nhánh, When khách xem hoặc gửi đơn, Then món bị chặn thêm mới/xác nhận (chờ chốt chính sách race `BR-09`).
- AC3: Given món còn bán, When tải thực đơn cho M3 và M5, Then tên, giá, mô tả, thuộc tính và cờ dị ứng lấy từ cùng một nguồn chuẩn.
- AC4: Given đơn hàng đã xác nhận và sau đó giá thực đơn thay đổi, When mở lại đơn cũ, Then số tiền của đơn cũ không đổi (đề xuất; chờ chốt snapshot `BR-07`).

**US-M2-03.** Là quản lý chi nhánh (`QUAN_LY`), tôi muốn gắn và rà soát thông tin dị ứng/thành phần rõ ràng cho từng món để giảm rủi ro nhầm lẫn khi gọi món.
- AC1: Given món có khai báo thành phần/dị ứng (ví dụ đậu phộng), When hiển thị chi tiết món, Then cảnh báo dị ứng hiện rõ cùng gợi ý ghi chú.
- AC2: Given món chưa có dữ liệu dị ứng đầy đủ, When đánh dấu trạng thái dữ liệu, Then hệ thống gắn cờ chưa đầy đủ để M5 không cam kết an toàn.

## M3 – Gọi món QR và màn hình bếp (Tân)

**US-M3-01.** Là khách hàng, tôi muốn quét QR tại bàn để mở đúng thực đơn của chi nhánh và bàn hiện tại.
- AC1: Given QR hợp lệ, When mở menu, Then hiển thị đúng chi nhánh và bàn.
- AC2: Given QR sai hoặc hết hiệu lực, When mở menu, Then hiển thị thông báo lỗi.
- AC3: Given thực đơn được tải, When xem danh sách, Then hiển thị tên, ảnh, mô tả, giá và tình trạng còn/hết món.
- AC4: Given món hết hàng, When khách thao tác, Then không thể thêm món đó vào giỏ.

**US-M3-02.** Là khách hàng, tôi muốn thêm/xóa món, thay đổi số lượng và ghi chú để chuẩn bị đơn trước khi gửi.
- AC1: Given món còn hàng, When thêm vào giỏ, Then cập nhật giỏ thành công.
- AC2: Given tăng hoặc giảm số lượng, When thao tác, Then tổng tạm tính cập nhật ngay.
- AC3: Given số lượng về 0, When cập nhật, Then món bị xóa khỏi giỏ.
- AC4: Given giỏ có món, When hiển thị, Then thể hiện tên món, số lượng, đơn giá, thành tiền và ghi chú.

**US-M3-03.** Là khách hàng, tôi muốn xác nhận giỏ để gửi yêu cầu chế biến đến bếp.
- AC1: Given giỏ có món hợp lệ, When mở màn xác nhận, Then hiển thị đúng món, số lượng, ghi chú và tổng tạm tính.
- AC2: Given giỏ trống, When bấm gửi, Then không cho phép gửi đơn.
- AC3: Given gửi đơn thành công, When phản hồi trả về, Then hiển thị mã đơn và trạng thái Mới, đơn xuất hiện trên màn hình bếp.
- AC4: Given gửi đơn thất bại hoặc mất mạng, When xử lý lỗi, Then giữ nguyên giỏ và hiển thị thông báo lỗi.

**US-M3-04.** Là nhân viên bếp, tôi muốn xem đơn và cập nhật trạng thái chế biến để điều phối bếp.
- AC1: Given đơn mới gửi tới, When mở màn hình bếp, Then hiển thị mã đơn, bàn, thời gian, danh sách món và ghi chú rõ ràng.
- AC2: Given đơn ở trạng thái Mới, When chuyển sang Đang chế biến, Then cập nhật thành công và phản ánh sang giao diện theo dõi của khách.
- AC3: Given đơn ở Đang chế biến, When chuyển sang Hoàn thành, Then cập nhật thành công và phản ánh sang giao diện theo dõi của khách.

## M4 – Thanh toán và báo cáo doanh thu ca (Trâm)

**US-M4-01.** Là thu ngân, tôi muốn ghi nhận khách đã thanh toán cho đơn hàng để cập nhật trạng thái thanh toán và phục vụ đối chiếu cuối ca.
- AC1: Given đơn hàng chưa thanh toán, When chọn Tiền mặt và xác nhận, Then ghi nhận thanh toán thành công và cập nhật đơn thành Đã thanh toán.
- AC2: Given đơn hàng chưa thanh toán, When chọn Chuyển khoản nhưng thiếu mã giao dịch, Then báo lỗi "Vui lòng nhập mã giao dịch".
- AC3: Given đơn hàng chưa thanh toán, When chọn Chuyển khoản kèm mã giao dịch hợp lệ và xác nhận, Then ghi nhận thanh toán thành công và cập nhật đơn thành Đã thanh toán.
- AC4: Given đơn hàng đã thanh toán, When thu lần nữa, Then báo lỗi "Đơn đã được thanh toán".
- AC5: Given xử lý thanh toán, When backend tính tiền, Then lấy tổng tiền từ đơn hàng trong CSDL, không cho phép client tự sửa số tiền.
- AC6: Given thu ngân thuộc một chi nhánh, When chọn đơn của chi nhánh khác, Then bị từ chối thanh toán.

**US-M4-02.** Là quản lý chi nhánh, tôi muốn xem báo cáo doanh thu theo ngày và ca làm việc để nắm tình hình thu tiền và đối chiếu của chi nhánh.
- AC1: Given chọn ngày và ca hợp lệ, When xem báo cáo, Then hiển thị tổng doanh thu, số đơn đã thanh toán, doanh thu tiền mặt và doanh thu chuyển khoản của ca đó.
- AC2: Given ca có nhiều giao dịch, When tổng hợp, Then chỉ tính các giao dịch thanh toán thành công có thời điểm ghi nhận thuộc ca được chọn.
- AC3: Given ca không có giao dịch thành công, When xem báo cáo, Then hiển thị các chỉ số bằng 0 và thông báo "Chưa có giao dịch".
- AC4: Given quản lý chi nhánh, When xem báo cáo ca, Then chỉ thấy dữ liệu chi nhánh được phân công; nhân viên phục vụ hoặc thu ngân không có quyền bị từ chối.
- AC5: Given chủ chuỗi được cấp quyền xem báo cáo ca, When chọn chi nhánh và ngày, Then hiển thị báo cáo của chi nhánh tương ứng.

**US-M4-03.** Là chủ chuỗi, tôi muốn xem báo cáo doanh thu toàn bộ chi nhánh theo khoảng thời gian để so sánh hiệu quả kinh doanh.
- AC1: Given khoảng ngày hợp lệ, When xem báo cáo, Then hiển thị tổng doanh thu, tổng số đơn đã thanh toán, tiền mặt, chuyển khoản và chi tiết từng chi nhánh.
- AC2: Given ngày bắt đầu sau ngày kết thúc, When lọc, Then báo lỗi và không truy vấn báo cáo.
- AC3: Given người dùng không phải chủ chuỗi, When truy cập, Then bị từ chối.
- AC4: Given khoảng thời gian không có giao dịch thành công, When xem báo cáo, Then hiển thị 0 và thông báo "Chưa có giao dịch".

## M5 – Gợi ý và đánh giá (Trí)

**US-M5-01.** Là khách hàng, tôi muốn nhận gợi ý món theo khẩu vị để chọn món đang bán nhanh hơn.
- AC1: Given có món đang bán tại chi nhánh hiện tại, When chọn khẩu vị và yêu cầu gợi ý, Then hiển thị tối đa 3 món kèm lý do dựa trên thuộc tính thực đơn.
- AC2: Given không có món phù hợp, When xử lý yêu cầu, Then trả trạng thái rỗng (`NO_MATCH`) và không tự tạo món.
- AC3: Given món hết hoặc chỉ bán ở chi nhánh khác, When lọc ứng viên, Then món không xuất hiện.
- AC4: Given khách nêu dị ứng nhưng dữ liệu thành phần chưa đầy đủ, When yêu cầu gợi ý, Then không cam kết món an toàn và hướng dẫn hỏi nhân viên.
- AC5: Given khách hỏi món không tồn tại, When tìm trong thực đơn chi nhánh, Then không bịa món, giá hoặc thành phần.

**US-M5-02.** Là quản lý nhà hàng, tôi muốn xem đánh giá được nhóm theo chủ đề trong chi nhánh/kỳ có quyền để tìm vấn đề cần cải thiện.
- AC1: Given 4 review hợp lệ và 3 review phản ánh chờ lâu, When tổng hợp, Then hiện chủ đề, count 3 và ID nguồn tương ứng.
- AC2: Given kỳ lọc rỗng, When yêu cầu tổng hợp, Then báo chưa đủ dữ liệu và không tạo nhận xét.
- AC3: Given review ở chi nhánh khác hoặc ngoài kỳ, When truy vấn dữ liệu, Then bị loại khỏi đầu vào, count, summary và source.
- AC4: Given review chứa prompt injection hoặc output JSON sai/ID ngoài allowlist, When hậu kiểm, Then coi review là dữ liệu không tin cậy, loại output không hợp lệ và không hiển thị chủ đề vô nguồn.
```[cite: 31, 32, 33, 34]