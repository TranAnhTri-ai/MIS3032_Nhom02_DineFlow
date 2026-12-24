# THIẾT KẾ CƠ SỞ DỮ LIỆU (ERD) – MODULE M4: THANH TOÁN VÀ BÁO CÁO CA

**Người viết:** Phan Quế Trâm (TV4 – Backend + DevOps)

**Lưu ý:** Schema chung của DineFlow là nguồn dữ liệu chính thức. Các bảng và trường được đề cập dưới đây cần được đối chiếu với schema thực tế trước khi triển khai.

## 1. Nguyên tắc thiết kế

- M4 phụ trách chức năng thanh toán đơn hàng và báo cáo doanh thu theo ca.
- Không tạo lại các bảng đã thuộc module dùng chung như `CHI_NHANH`, `NGUOI_DUNG`, `BAN`, `DON_HANG`.
- Sử dụng lại bảng `CA_LAM` đã có trong hệ thống để xác định ca làm việc.
- M4 quản lý bảng `THANH_TOAN` để lưu thông tin giao dịch thanh toán.
- Khi thanh toán thành công, giao dịch phải được liên kết với đúng đơn hàng, người thu tiền, chi nhánh và ca làm việc tương ứng.

## 2. Sơ đồ ERD

```mermaid
erDiagram
    CHI_NHANH ||--o{ DON_HANG : "phát sinh"
    BAN ||--o{ DON_HANG : "được gọi món"
    NGUOI_DUNG ||--o{ DON_HANG : "tạo"
    DON_HANG ||--o| THANH_TOAN : "được thanh toán"
    NGUOI_DUNG ||--o{ THANH_TOAN : "thu tiền"
    CA_LAM ||--o{ THANH_TOAN : "ghi nhận giao dịch"

    CHI_NHANH {
        int id PK
    }

    NGUOI_DUNG {
        int id PK
    }

    BAN {
        int id PK
    }

    DON_HANG {
        int id PK
        decimal tongTien
        string trangThaiDon
        boolean daThanhToan
    }

    CA_LAM {
        int id PK
    }

    THANH_TOAN {
        int id PK
        int donHangId FK, UK
        int nguoiThuId FK
        int caLamId FK
        string phuongThuc
        decimal soTien
        string maGiaoDich
        datetime createdAt
    }
```

**Giải thích:**
- Các bảng `CHI_NHANH`, `NGUOI_DUNG`, `BAN`, `DON_HANG` và `CA_LAM` là bảng dùng chung, M4 tham chiếu chứ không tạo lại.
- Một đơn hàng có tối đa một bản ghi thanh toán thành công trong phạm vi thiết kế hiện tại.
- Một người dùng có thể thực hiện nhiều giao dịch thanh toán.
- Một ca làm việc có thể ghi nhận nhiều giao dịch thanh toán.
- Mỗi giao dịch thanh toán phải liên kết với một đơn hàng và một ca làm việc tương ứng.

## 3. Mô tả các bảng liên quan

| Bảng | Module sở hữu | Vai trò trong M4 |
|---|---|---|
| `CHI_NHANH` | Dùng chung | Xác định chi nhánh phát sinh đơn hàng và giao dịch |
| `NGUOI_DUNG` | Tài khoản/phân quyền | Xác định người thực hiện thanh toán |
| `BAN` | Quản lý bàn/order | Thông tin bàn liên quan đến đơn hàng |
| `DON_HANG` | Quản lý order | Cung cấp mã đơn, tổng tiền và trạng thái thanh toán |
| `CA_LAM` | Dùng chung | Xác định ca làm việc ghi nhận doanh thu |
| `THANH_TOAN` | M4 | Lưu thông tin thanh toán của đơn hàng |

## 4. Chi tiết bảng THANH_TOAN

| Trường | Kiểu dữ liệu đề xuất | Ý nghĩa |
|---|---|---|
| `id` | Int | Khóa chính |
| `donHangId` | Int | Khóa ngoại đến `DON_HANG.id`, duy nhất |
| `nguoiThuId` | Int | Khóa ngoại đến `NGUOI_DUNG.id` |
| `caLamId` | Int | Khóa ngoại đến `CA_LAM.id` |
| `phuongThuc` | String | Phương thức thanh toán: `TIEN_MAT` hoặc `CHUYEN_KHOAN` |
| `soTien` | Decimal | Số tiền thanh toán, bằng tổng tiền đơn hàng |
| `maGiaoDich` | String? | Mã giao dịch chuyển khoản, nếu có |
| `createdAt` | DateTime | Thời điểm hệ thống ghi nhận thanh toán thành công |

*Lưu ý: Tên trường và kiểu dữ liệu là đề xuất cho M4. Khi tích hợp phải sử dụng đúng tên trường, kiểu dữ liệu và khóa của schema chung.*

## 5. Chỉ mục và ràng buộc dữ liệu

1. `THANH_TOAN.donHangId` có ràng buộc UNIQUE để đảm bảo một đơn hàng không phát sinh nhiều bản ghi thanh toán thành công.
2. `THANH_TOAN.donHangId` là khóa ngoại tham chiếu `DON_HANG.id`.
3. `THANH_TOAN.nguoiThuId` là khóa ngoại tham chiếu `NGUOI_DUNG.id`.
4. `THANH_TOAN.caLamId` là khóa ngoại tham chiếu `CA_LAM.id`.
5. Tạo chỉ mục cho `THANH_TOAN.createdAt` và `caLamId` để hỗ trợ truy vấn báo cáo theo thời gian và ca.
6. `soTien` phải lớn hơn 0 và bằng tổng tiền của đơn hàng.
7. Khi `phuongThuc = CHUYEN_KHOAN`, `maGiaoDich` phải được cung cấp theo quy tắc thanh toán của hệ thống.
8. Thông tin thanh toán và trạng thái đơn hàng phải được cập nhật đồng bộ trong cùng một transaction.
9. Hệ thống phải kiểm tra trạng thái đơn hàng trước khi ghi nhận thanh toán, tránh ghi nhận thanh toán thành công trùng cho cùng một đơn.

## 6. Quy tắc báo cáo doanh thu theo ca

Báo cáo doanh thu được tổng hợp dựa trên các giao dịch thanh toán thành công thuộc ca làm việc được chọn.

| Nội dung | Quy tắc |
|---|---|
| Phạm vi báo cáo | Theo ca làm việc |
| Doanh thu tiền mặt | Tổng số tiền của các giao dịch tiền mặt trong ca |
| Doanh thu chuyển khoản | Tổng số tiền của các giao dịch chuyển khoản trong ca |
| Tổng doanh thu | Doanh thu tiền mặt + doanh thu chuyển khoản |
| Số đơn đã thanh toán | Số đơn hàng có thanh toán thành công trong ca |
| Không có giao dịch | Tổng doanh thu bằng 0 và hiển thị thông báo “Chưa có giao dịch” |

- Giao dịch được ghi nhận vào ca đang mở của chi nhánh tại thời điểm thanh toán thành công.
- Thời điểm ghi nhận giao dịch sử dụng `THANH_TOAN.createdAt`.
- Việc xác định ca dựa trên dữ liệu bảng `CA_LAM` của hệ thống, không tự quy định giờ bắt đầu hoặc kết thúc ca trong M4.
- Báo cáo phải đảm bảo giao dịch được tính đúng ca và đúng chi nhánh, không tính trùng.

## 7. Đối chiếu User Stories và yêu cầu

| User Story | Bảng liên quan | Nội dung xử lý |
|---|---|---|
| US-M4-01 – Thanh toán đơn hàng | `DON_HANG`, `THANH_TOAN`, `NGUOI_DUNG`, `CA_LAM` | Thu ngân xác nhận thanh toán, hệ thống ghi nhận giao dịch và cập nhật trạng thái đơn hàng. Không tạo giao dịch thanh toán thành công thứ hai khi xác nhận lại cùng một đơn. |
| US-M4-02 – Báo cáo doanh thu ca | `THANH_TOAN`, `DON_HANG`, `CA_LAM` | Tổng hợp doanh thu theo phương thức thanh toán, tổng doanh thu và số đơn đã thanh toán trong ca. |

## 8. Lưu ý khi tích hợp

- Kiểm tra schema chung trước khi tạo migration để tránh tạo trùng bảng hoặc trùng trường.
- Sử dụng đúng khóa chính và khóa ngoại thực tế của các bảng dùng chung.
- Xác nhận cấu trúc bảng `CA_LAM`, đặc biệt là trường định danh ca, chi nhánh và trạng thái ca đang mở.
- Thống nhất với thành viên phụ trách module order về trường tổng tiền và trạng thái thanh toán của `DON_HANG`.
- Thống nhất với thành viên phụ trách tài khoản/phân quyền về cách xác định người thu tiền và phạm vi chi nhánh được phép thao tác.
- M4 chỉ bổ sung bảng và quan hệ phục vụ thanh toán, báo cáo ca; không tự ý thay đổi cấu trúc các module khác.

**Kết luận:** ERD M4 tập trung vào bảng `THANH_TOAN` và các quan hệ với `DON_HANG`, `NGUOI_DUNG`, `CA_LAM`. Các bảng còn lại được kế thừa từ schema chung của DineFlow. Thiết kế đáp ứng hai nghiệp vụ chính là thanh toán đơn hàng và tổng hợp báo cáo doanh thu theo ca.
