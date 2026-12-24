# FS – M4 THANH TOÁN VÀ BÁO CÁO DOANH THU CA

| Thông tin | Nội dung |
|---|---|
| Người viết | Phan Quế Trâm (VT4 – Backend + DevOps) |
| Phiên bản | 1.0 – Báo cáo lần 1 |
| Module | M4 – Thanh toán và báo cáo doanh thu ca |
| Màn hình | Thanh toán trong Chi tiết đơn; Báo cáo doanh thu ca |
| User Story | US-M4-01, US-M4-02 |
| Yêu cầu liên quan | REQ-07, REQ-08 |
| Code dự kiến | `src/lib/thanhToanService.ts`, `src/lib/baoCaoService.ts` |
| API dự kiến | `/api/thanh-toan`, `/api/bao-cao/doanh-thu/ca` |

## 1. Mục đích và phạm vi

Module M4 có nhiệm vụ ghi nhận thanh toán cho các đơn hàng đã được tạo trong module Quản lý order, đồng thời cung cấp báo cáo doanh thu theo ca cho người dùng có quyền.

Module M4 bao gồm hai chức năng chính:

- Thanh toán đơn hàng.
- Xem báo cáo doanh thu theo ca.

**Phạm vi không xử lý:**

M4 không tạo đơn hàng, không chỉnh sửa món ăn, số lượng, bàn hoặc tổng tiền của đơn hàng. Các thao tác điều chỉnh thông tin đơn phải được thực hiện tại module Quản lý order.

## 2. Chức năng thanh toán

### 2.1. Thông tin chung

| Thuộc tính | Nội dung |
|---|---|
| Mã chức năng | M4-01 |
| Người sử dụng | Thu ngân (THU_NGAN) |
| Mục đích | Ghi nhận khách hàng đã thanh toán cho đơn hàng |
| Điều kiện trước | Người dùng đã đăng nhập, có quyền thanh toán và đơn hàng tồn tại |
| Điều kiện sau | Thanh toán được ghi nhận thành công, trạng thái thanh toán của đơn được cập nhật |

### 2.2. Thông tin hiển thị và nhập liệu

| Trường | Kiểu dữ liệu | Bắt buộc | Quy tắc kiểm tra |
|---|---|---|---|
| Mã đơn | Chọn/tìm kiếm | Có | Đơn phải tồn tại, thuộc chi nhánh được phép thanh toán và chưa được thanh toán |
| Bàn | Hiển thị | Không | Lấy từ thông tin đơn hàng |
| Danh sách món | Hiển thị | Không | Lấy từ chi tiết đơn hàng |
| Tổng tiền | Hiển thị | Không | Lấy từ `tongTien` trong CSDL, không cho phép chỉnh sửa |
| Phương thức thanh toán | Danh sách chọn | Có | Chỉ chấp nhận `TIEN_MAT` hoặc `CHUYEN_KHOAN` |
| Mã giao dịch | Văn bản | Có điều kiện | Bắt buộc nhập khi chọn chuyển khoản |

### 2.3. Quy trình xử lý

1. Thu ngân chọn đơn hàng cần thanh toán.
2. Hệ thống lấy thông tin bàn, danh sách món và tổng tiền từ module Quản lý order.
3. Thu ngân kiểm tra thông tin đơn hàng và chọn phương thức thanh toán.
4. Nếu chọn chuyển khoản, thu ngân nhập mã giao dịch.
5. Thu ngân xác nhận thanh toán.
6. Backend kiểm tra quyền người dùng, chi nhánh, trạng thái đơn hàng và thông tin thanh toán.
7. Backend lấy tổng tiền trực tiếp từ CSDL, không sử dụng số tiền do client gửi lên.
8. Hệ thống ghi nhận giao dịch thanh toán và cập nhật trạng thái đơn hàng trong cùng một transaction.
9. Hệ thống trả về kết quả thanh toán thành công hoặc thông báo lỗi tương ứng.

### 2.4. Quy tắc nghiệp vụ

| Mã | Quy tắc |
|---|---|
| BR-M4-01 | Chỉ người dùng có quyền thanh toán mới được thực hiện chức năng này. |
| BR-M4-02 | Thu ngân chỉ được thanh toán các đơn thuộc chi nhánh được phân quyền. |
| BR-M4-03 | Chỉ thanh toán đơn hàng tồn tại và chưa được thanh toán thành công. |
| BR-M4-04 | Số tiền thanh toán được lấy từ tổng tiền đơn hàng trong CSDL. |
| BR-M4-05 | Phương thức thanh toán chỉ gồm tiền mặt hoặc chuyển khoản. |
| BR-M4-06 | Mã giao dịch bắt buộc khi chọn phương thức chuyển khoản. |
| BR-M4-07 | Mỗi đơn hàng chỉ được ghi nhận một giao dịch thanh toán thành công. |
| BR-M4-08 | Ghi nhận thanh toán và cập nhật trạng thái đơn phải được thực hiện trong cùng transaction. |

### 2.5. Xử lý lỗi

| Tình huống | Thông báo |
|---|---|
| Không tìm thấy đơn hàng | Không tìm thấy đơn hàng. |
| Đơn thuộc chi nhánh khác | Bạn không có quyền thanh toán đơn hàng này. |
| Đơn đã được thanh toán | Đơn hàng đã được thanh toán. |
| Chưa chọn phương thức | Vui lòng chọn phương thức thanh toán. |
| Chưa nhập mã giao dịch khi chuyển khoản | Vui lòng nhập mã giao dịch. |
| Người dùng không có quyền | Bạn không có quyền thực hiện chức năng này. |
| Lỗi khi ghi nhận giao dịch | Thanh toán thất bại. Vui lòng thử lại. |

## 3. Chức năng báo cáo doanh thu ca

### 3.1. Thông tin chung

| Thuộc tính | Nội dung |
|---|---|
| Mã chức năng | M4-02 |
| Người sử dụng | Quản lý chi nhánh (QUAN_LY); chủ chuỗi (CHU_CHUOI) theo quyền được cấp |
| Mục đích | Theo dõi doanh thu và số đơn thanh toán thành công trong một ca |
| Điều kiện trước | Người dùng đã đăng nhập và có quyền xem báo cáo |
| Điều kiện sau | Hiển thị số liệu doanh thu theo ngày, ca và phạm vi chi nhánh được phép xem |

### 3.2. Bộ lọc báo cáo

| Trường | Kiểu dữ liệu | Bắt buộc | Quy tắc |
|---|---|---|---|
| Ngày | Ngày tháng | Có | Chọn ngày cần xem báo cáo |
| Ca | Danh sách chọn | Có | Chọn ca sáng hoặc ca tối |
| Chi nhánh | Danh sách chọn | Tùy quyền | Quản lý chỉ xem chi nhánh được phân công; chủ chuỗi xem theo phạm vi được cấp quyền |

### 3.3. Quy định thời gian ca

| Ca | Thời gian |
|---|---|
| Ca sáng | Từ 10:00 đến trước 16:00 |
| Ca tối | Từ 16:00 đến trước 22:00 |

*Lưu ý: Khung giờ trên là đề xuất áp dụng trong phạm vi FS phiên bản 1.0. Thời gian được xác định theo múi giờ Việt Nam (UTC+7).*

### 3.4. Thông tin báo cáo

| Chỉ tiêu | Cách tính |
|---|---|
| Tổng doanh thu | Tổng số tiền của các giao dịch thanh toán thành công trong ca |
| Số đơn đã thanh toán | Số giao dịch thanh toán thành công |
| Doanh thu tiền mặt | Tổng số tiền của các giao dịch có phương thức `TIEN_MAT` |
| Doanh thu chuyển khoản | Tổng số tiền của các giao dịch có phương thức `CHUYEN_KHOAN` |

### 3.5. Quy tắc nghiệp vụ

| Mã | Quy tắc |
|---|---|
| BR-M4-09 | Doanh thu được xác định theo thời điểm thanh toán `THANH_TOAN.createdAt`, không theo thời điểm tạo đơn hàng. |
| BR-M4-10 | Chỉ tính các giao dịch thanh toán thành công. |
| BR-M4-11 | Tổng doanh thu bằng doanh thu tiền mặt cộng doanh thu chuyển khoản. |
| BR-M4-12 | Quản lý chi nhánh chỉ được xem báo cáo của chi nhánh mình được phân quyền. |
| BR-M4-13 | Chủ chuỗi chỉ được xem báo cáo doanh thu ca theo phạm vi quyền được cấp. Không có chức năng báo cáo doanh thu toàn chuỗi trong M4. |
| BR-M4-14 | Nếu không có giao dịch trong ca, các chỉ tiêu hiển thị bằng 0 và thông báo “Chưa có giao dịch”. |

### 3.6. Ví dụ minh họa

Giả sử trong ca có hai giao dịch thanh toán thành công:

- Tiền mặt: 155.000đ.
- Chuyển khoản: 85.000đ.

Kết quả báo cáo:

| Chỉ tiêu | Giá trị |
|---|---:|
| Tổng doanh thu | 240.000đ |
| Số đơn đã thanh toán | 2 |
| Tiền mặt | 155.000đ |
| Chuyển khoản | 85.000đ |

## 4. Quy định phân quyền

| Vai trò | Thanh toán | Báo cáo doanh thu ca |
|---|---|---|
| THU_NGAN | Được thanh toán đơn thuộc chi nhánh mình | Không mặc định |
| QUAN_LY | Không theo đề xuất hiện tại; chờ nhóm thống nhất | Được xem báo cáo chi nhánh mình |
| CHU_CHUOI | Không mặc định | Được xem theo quyền được cấp |
| NHAN_VIEN_PHUC_VU | Không | Không |

**Lưu ý:** Quyền thanh toán của QUAN_LY và quyền xem báo cáo ca của CHU_CHUOI cần được nhóm thống nhất trước khi triển khai. Backend phải kiểm tra quyền ở phía server, không chỉ ẩn chức năng trên giao diện.

## 5. Yêu cầu bảo mật và toàn vẹn dữ liệu

1. Backend xác định người dùng và chi nhánh từ phiên đăng nhập, không tin chi nhánh do client tự gửi.
2. Backend lấy số tiền thanh toán từ đơn hàng trong CSDL.
3. Giao dịch thanh toán và cập nhật trạng thái đơn hàng phải nằm trong cùng transaction.
4. Sử dụng ràng buộc duy nhất phù hợp để ngăn một đơn hàng được thanh toán thành công nhiều lần.
5. Thời điểm thanh toán được tạo bởi server, không lấy thời gian do client gửi.
6. Các truy vấn báo cáo phải giới hạn dữ liệu theo quyền và phạm vi chi nhánh của người dùng.
7. Thời gian hiển thị và lọc báo cáo được quy đổi theo múi giờ Việt Nam (UTC+7).

## 6. Kiểm thử

Các trường hợp kiểm thử của module M4 được lưu trong:

`04_Test/test-cases-M4.xlsx`

Các nhóm kiểm thử bao gồm:

- Kiểm tra thanh toán thành công bằng tiền mặt và chuyển khoản.
- Kiểm tra mã giao dịch bắt buộc khi chuyển khoản.
- Kiểm tra đơn không tồn tại, đơn đã thanh toán và đơn khác chi nhánh.
- Kiểm tra ngăn thanh toán trùng.
- Kiểm tra tổng doanh thu và số đơn theo ca.
- Kiểm tra báo cáo khi không có giao dịch.
- Kiểm tra quyền truy cập của từng vai trò.

**Trạng thái:** Hiện tại các trường hợp kiểm thử mới ở mức thiết kế. Chỉ cập nhật kết quả Pass/Fail sau khi thực hiện kiểm thử trên hệ thống.

## 7. API và cấu trúc code dự kiến

| Thành phần | Đường dẫn dự kiến | Trách nhiệm |
|---|---|---|
| Thanh toán Service | `src/lib/thanhToanService.ts` | Xử lý nghiệp vụ thanh toán, kiểm tra đơn và ghi nhận giao dịch |
| Báo cáo Service | `src/lib/baoCaoService.ts` | Tổng hợp doanh thu theo ca |
| API thanh toán | `/api/thanh-toan` | Tiếp nhận yêu cầu thanh toán |
| API báo cáo ca | `/api/bao-cao/doanh-thu/ca` | Trả dữ liệu báo cáo doanh thu ca |

*Các đường dẫn trên là cấu trúc dự kiến, cần điều chỉnh theo cấu trúc dự án và quy ước API chung của nhóm.*

## 8. Kết luận

Module M4 đảm nhiệm việc ghi nhận thanh toán cho các đơn hàng đã tồn tại và cung cấp báo cáo doanh thu theo ca. Việc triển khai phải bảo đảm đúng phạm vi nghiệp vụ, phân quyền người dùng, tính chính xác của số tiền và tính toàn vẹn dữ liệu giữa giao dịch thanh toán với trạng thái đơn hàng.
