# KIẾN TRÚC HỆ THỐNG – MODULE M4: THANH TOÁN VÀ BÁO CÁO CA

**Người viết:** Phan Quế Trâm (VT4 – Backend + DevOps)

Đây là kiến trúc đề xuất cho module M4, được tham khảo cách tổ chức dự án mẫu WashGo và điều chỉnh theo nghiệp vụ DineFlow. Khi triển khai cần đối chiếu với repository và công nghệ thực tế của nhóm.

## 1. Kiến trúc tổng thể

DineFlow được tổ chức theo mô hình Client – Backend – Database. Các module sử dụng chung hệ thống xác thực, phân quyền và cơ sở dữ liệu.

```mermaid
flowchart TB
    subgraph CLIENT["Giao diện người dùng"]
        PV["Nhân viên phục vụ"]
        BK["Nhân viên bếp"]
        TN["Thu ngân"]
        QL["Quản lý chi nhánh"]
        CC["Chủ chuỗi"]
    end

    subgraph BACKEND["Backend DineFlow"]
        AUTH["Xác thực và phân quyền dùng chung - M1"]
        ORDER["Quản lý order - M2"]
        KITCHEN["Quản lý trạng thái và hiển thị order - M3"]
        M4["M4 - Thanh toán và báo cáo ca"]
        M5["M5 - Trợ lý AI"]
    end

    DB[("Cơ sở dữ liệu dùng chung")]

    PV --> AUTH
    PV --> ORDER
    ORDER --> DB
    ORDER --> KITCHEN
    BK --> AUTH
    BK --> KITCHEN

    TN --> AUTH
    QL --> AUTH
    CC --> AUTH

    AUTH --> M4
    M4 --> ORDER
    M4 --> DB

    AUTH --> M5
    M5 --> DB
```

### Mô tả các thành phần

| Thành phần | Chức năng |
|---|---|
| Client | Giao diện dành cho nhân viên phục vụ, bếp, thu ngân, quản lý và chủ chuỗi. |
| AUTH | Xử lý đăng nhập, phiên làm việc và phân quyền dùng chung. |
| ORDER | Quản lý đơn hàng, tổng tiền và thông tin đơn hàng. |
| KITCHEN | Xử lý trạng thái và hiển thị thông tin order cho bộ phận bếp. |
| M4 | Tiếp nhận thanh toán, lưu giao dịch và tổng hợp báo cáo doanh thu theo ca. |
| M5 | Module trợ lý AI, hoạt động độc lập theo phạm vi nghiệp vụ của M5. |
| DB | Cơ sở dữ liệu dùng chung của DineFlow. |

**Nguyên tắc tích hợp:** M4 không tự tạo lại chức năng đăng nhập, quản lý order hoặc quản lý trạng thái bếp. Khi cần thông tin đơn hàng, M4 sử dụng dữ liệu và nghiệp vụ dùng chung của module order.

## 2. Cấu trúc thư mục code

Cấu trúc dưới đây tham khảo cách tổ chức của WashGo (Next.js App Router, Prisma, API Route và thư mục `src/lib`). Đây là cấu trúc đề xuất, không khẳng định toàn bộ đường dẫn đã tồn tại trong repository DineFlow.

| Đường dẫn | Nội dung | Module phụ trách |
|---|---|---|
| `prisma/schema.prisma` | Khai báo cấu trúc CSDL dùng chung và các quan hệ giữa bảng | Backend/CSDL |
| `prisma/seed.ts` | Tạo dữ liệu mẫu phục vụ kiểm thử | Backend/CSDL |
| `src/middleware.ts` | Kiểm tra quyền truy cập các trang cần đăng nhập | M1 |
| `src/lib/session.ts` | Đọc và kiểm tra phiên đăng nhập | M1 |
| `src/lib/api.ts` | Xử lý yêu cầu API, xác thực người dùng và lỗi chung | M1 |
| `src/lib/db.ts` | Khởi tạo kết nối Prisma với CSDL | Dùng chung |
| `src/lib/donService.ts` | Xử lý nghiệp vụ đơn hàng dùng chung, cung cấp dữ liệu cho M4 | M2, M3, M4 |
| `src/lib/validate.ts` | Kiểm tra dữ liệu đầu vào bằng Zod | Dùng chung |
| `src/lib/thanhToanService.ts` | Xử lý nghiệp vụ ghi nhận và kiểm tra thanh toán | M4 |
| `src/lib/baoCaoService.ts` | Tổng hợp doanh thu theo ca và phương thức thanh toán | M4 |
| `src/app/api/don/[maDon]/thanh-toan/route.ts` | API tiếp nhận thanh toán cho đơn hàng | M4 |
| `src/app/api/bao-cao/ca/route.ts` | API lấy báo cáo doanh thu theo ca | M4 |
| `src/app/quan-ly/` | Giao diện quản lý nội bộ | Theo module |
| `tests/` | Kiểm thử các nghiệp vụ thanh toán và báo cáo ca | M4 |

**Lưu ý:** Nếu nhóm đã có `donService.ts`, `api.ts`, `session.ts` hoặc các thư mục tương ứng thì M4 sử dụng lại, không tạo thêm file trùng chức năng. Tên file có thể điều chỉnh theo quy ước hiện tại của repository.

## 3. Luồng xử lý thanh toán (M4)

Khi thu ngân thực hiện thanh toán, hệ thống tiếp nhận mã đơn hàng và phương thức thanh toán. Backend tự lấy số tiền từ đơn hàng trong CSDL, kiểm tra trạng thái và ghi nhận giao dịch.

```mermaid
sequenceDiagram
    actor TN as Thu ngân
    participant AUTH as Xác thực và phân quyền
    participant API as API thanh toán M4
    participant SERVICE as Nghiệp vụ đơn hàng
    participant DB as CSDL

    TN->>AUTH: Gửi yêu cầu thanh toán
    AUTH->>AUTH: Kiểm tra phiên đăng nhập và quyền
    AUTH-->>API: Xác nhận người dùng hợp lệ

    TN->>API: Mã đơn + phương thức + mã giao dịch (nếu có)
    API->>SERVICE: Lấy thông tin đơn hàng
    SERVICE->>DB: Truy vấn đơn hàng
    DB-->>SERVICE: Thông tin đơn và tổng tiền
    SERVICE-->>API: Trả thông tin đơn hàng

    API->>API: Kiểm tra trạng thái đơn và phương thức thanh toán
    API->>DB: Bắt đầu transaction
    API->>DB: Tạo bản ghi THANH_TOAN
    API->>DB: Cập nhật trạng thái đơn đã thanh toán
    API->>DB: Commit transaction

    API-->>TN: Trả kết quả thanh toán thành công
```

### Các bước xử lý

1. Thu ngân chọn đơn hàng cần thanh toán và phương thức thanh toán.
2. Backend kiểm tra phiên đăng nhập và quyền thực hiện thanh toán.
3. Backend truy vấn đơn hàng để lấy tổng tiền và trạng thái hiện tại.
4. Kiểm tra đơn hàng có tồn tại, chưa bị hủy và chưa được thanh toán.
5. Lấy số tiền thanh toán từ CSDL, không sử dụng số tiền do client tự gửi.
6. Xác định chi nhánh và ca làm việc tương ứng theo dữ liệu hệ thống.
7. Tạo bản ghi thanh toán và cập nhật trạng thái đơn hàng trong cùng một transaction.
8. Trả kết quả thanh toán cho giao diện thu ngân.

Nếu quá trình ghi nhận gặp lỗi, transaction được rollback để tránh tình trạng đã lưu thanh toán nhưng đơn hàng chưa cập nhật trạng thái hoặc ngược lại.

## 4. Luồng xử lý báo cáo doanh thu theo ca

```mermaid
flowchart TD
    A["Quản lý/Thu ngân yêu cầu xem báo cáo ca"] --> B["Kiểm tra đăng nhập và quyền truy cập"]
    B --> C["Xác định ca làm việc và chi nhánh"]
    C --> D["Truy vấn giao dịch thanh toán thuộc ca"]
    D --> E["Phân loại theo phương thức thanh toán"]
    E --> F["Tính doanh thu tiền mặt"]
    E --> G["Tính doanh thu chuyển khoản"]
    F --> H["Tính tổng doanh thu và số đơn"]
    G --> H
    H --> I["Trả dữ liệu báo cáo"]
```

### Dữ liệu báo cáo

- Doanh thu tiền mặt.
- Doanh thu chuyển khoản.
- Tổng doanh thu của ca.
- Số đơn hàng đã thanh toán thành công.
- Thông báo “Chưa có giao dịch” nếu ca chưa phát sinh thanh toán.

Việc xác định ca sử dụng dữ liệu ca làm việc hiện có của hệ thống. M4 không tự tạo thêm bảng ca hoặc tự quy định khung giờ ca nếu nhóm chưa thống nhất.

## 5. Bảo mật và kiểm soát dữ liệu

| Rủi ro | Biện pháp xử lý |
|---|---|
| Người không có quyền thực hiện thanh toán | Kiểm tra phiên đăng nhập và vai trò người dùng trước khi xử lý API. |
| Giả mạo chi nhánh | Lấy phạm vi chi nhánh từ tài khoản và dữ liệu hệ thống, không tin `chiNhanhId` do client tự gửi. |
| Sửa số tiền thanh toán | Backend lấy `tongTien` trực tiếp từ đơn hàng trong CSDL. |
| Thanh toán đơn đã hủy hoặc đã thanh toán | Kiểm tra trạng thái đơn hàng trước khi ghi nhận giao dịch. |
| Thanh toán trùng | Sử dụng ràng buộc duy nhất theo đơn hàng và kiểm tra trạng thái trước khi ghi nhận. |
| Lỗi khi ghi nhận thanh toán | Tạo thanh toán và cập nhật trạng thái đơn hàng trong cùng transaction. |
| Truy cập báo cáo sai chi nhánh | Kiểm tra quyền và phạm vi chi nhánh trước khi truy vấn dữ liệu báo cáo. |
| Lộ thông tin nhạy cảm | Không ghi log mật khẩu, token hoặc thông tin xác thực. |

## 6. Công nghệ và cách triển khai

Tham khảo dự án mẫu WashGo:

| Thành phần | Công nghệ tham khảo | Mục đích |
|---|---|---|
| Frontend và Backend | Next.js | Xây dựng giao diện và API Route |
| Ngôn ngữ | TypeScript | Phát triển mã nguồn |
| ORM | Prisma | Truy vấn và quản lý dữ liệu |
| Database | Theo cấu hình CSDL chung của nhóm | Lưu đơn hàng, thanh toán và dữ liệu ca |
| Validation | Zod | Kiểm tra dữ liệu đầu vào |
| Authentication | JWT/session theo module dùng chung | Xác thực và phân quyền |
| Testing | Vitest | Kiểm thử nghiệp vụ |

Các công nghệ trên là hướng tham khảo từ WashGo. Khi triển khai DineFlow phải ưu tiên công nghệ và cấu hình đã được nhóm thống nhất.

## 7. Phạm vi trách nhiệm của M4

M4 chịu trách nhiệm:

- Xây dựng nghiệp vụ thanh toán đơn hàng.
- Ghi nhận phương thức và số tiền thanh toán.
- Đảm bảo một đơn hàng không bị ghi nhận thanh toán thành công nhiều lần.
- Cập nhật trạng thái thanh toán của đơn hàng.
- Liên kết giao dịch với người thu tiền, chi nhánh và ca làm việc.
- Tổng hợp báo cáo doanh thu theo ca và phương thức thanh toán.
- Kiểm thử các trường hợp thanh toán thành công, thanh toán trùng, đơn đã hủy và ca chưa có giao dịch.

M4 không chịu trách nhiệm:

- Xây dựng lại đăng nhập và phân quyền.
- Tạo hoặc quản lý đơn hàng, chi tiết món và bàn.
- Quản lý trạng thái chế biến món ăn.
- Tạo lại các bảng dùng chung đã có trong schema tổng.
- Tự bổ sung báo cáo toàn chuỗi nếu yêu cầu nghiệp vụ chưa quy định.

**Kết luận:** Kiến trúc M4 được xây dựng theo hướng kế thừa các thành phần dùng chung của DineFlow. Module tập trung vào hai nghiệp vụ chính là thanh toán đơn hàng và báo cáo doanh thu theo ca, đảm bảo dữ liệu được ghi nhận chính xác, không trùng lặp và đúng phạm vi chi nhánh.
