# Thiết kế cơ sở dữ liệu (ERD)

Người viết: Phan Quế Trâm (TV4 - Backend + DecOps). Nguồn dữ liệu chính thức phải là schema chung của DineFlow sau khi nhóm xác nhận.

## 1. Nguyên tắc
DineFlow có module Quản lý order riêng. M4 không tạo lại bảng đơn hàng, chi tiết món, bàn, chi nhánh hoặc người dùng. ERD dưới đây thể hiện bảng dùng chung được M4 tham chiếu và bảng thanh toán do M4 quản lý.

## 2. Sơ đồ ERD
```mermaid
erDiagram
  CHI_NHANH ||--o{ NGUOI_DUNG : "phân công"
  CHI_NHANH ||--o{ BAN : "có"
  CHI_NHANH ||--o{ DON_HANG : "phát sinh"
  BAN ||--o{ DON_HANG : "được gọi món"
  NGUOI_DUNG ||--o{ DON_HANG : "tạo"
  DON_HANG ||--o| THANH_TOAN : "được thanh toán"
  NGUOI_DUNG ||--o{ THANH_TOAN : "thu tiền"
  CHI_NHANH {
    int id PK
    string ma UK
    string ten
    string diaChi
    string trangThai
  }
  NGUOI_DUNG {
    int id PK
    string hoTen
    string email UK
    string vaiTro
    int chiNhanhId FK
    string trangThai
  }
  BAN {
    int id PK
    string maBan
    int chiNhanhId FK
    string trangThai
  }
  DON_HANG {
    int id PK
    string maDon UK
    int chiNhanhId FK
    int banId FK
    int nhanVienId FK
    decimal tongTien
    string trangThaiDon
    boolean daThanhToan
    datetime createdAt
  }
  THANH_TOAN {
    int id PK
    int donHangId FK, UK
    int nguoiThuId FK
    string phuongThuc
    decimal soTien
    string maGiaoDich
    datetime createdAt
  }
```

## 3. Mô tả bảng
| Bảng | Module sở hữu | Mục đích |
|---|---|---|
| CHI_NHANH | Dùng chung | Ba chi nhánh; M4 chỉ đọc |
| NGUOI_DUNG | Tài khoản/phân quyền | Xác định thu ngân, quản lý, chủ chuỗi |
| BAN | Quản lý bàn/order | Hiển thị bàn của đơn |
| DON_HANG | Quản lý order | Đơn, chi nhánh, tổng tiền, trạng thái |
| THANH_TOAN | M4 | Lưu giao dịch thanh toán |

## 4. Trường quan trọng của THANH_TOAN
| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `id` | Int | Khóa chính |
| `donHangId` | Int | FK đến `DON_HANG.id`, unique |
| `nguoiThuId` | Int | FK đến `NGUOI_DUNG.id` |
| `phuongThuc` | String | `TIEN_MAT` hoặc `CHUYEN_KHOAN` |
| `soTien` | Decimal | Bằng tổng tiền đơn hàng |
| `maGiaoDich` | String? | Bắt buộc với chuyển khoản |
| `createdAt` | DateTime | Thời điểm hệ thống ghi nhận |

## 5. Chỉ mục và ràng buộc
1. `THANH_TOAN.donHangId` duy nhất để ngăn thanh toán trùng.
2. `THANH_TOAN.donHangId` tham chiếu `DON_HANG.id`.
3. `THANH_TOAN.nguoiThuId` tham chiếu `NGUOI_DUNG.id`.
4. `THANH_TOAN.createdAt` có chỉ mục phục vụ báo cáo ngày/ca.
5. `DON_HANG.chiNhanhId` có chỉ mục phục vụ lọc theo chi nhánh.
6. `soTien > 0` và phải bằng `DON_HANG.tongTien`.
7. `maGiaoDich` bắt buộc khi `phuongThuc = CHUYEN_KHOAN`.

## 6. Quy tắc báo cáo ca
| Ca | Thời gian đề xuất |
|---|---|
| Ca sáng | 10:00 đến trước 16:00 |
| Ca tối | 16:00 đến trước 22:00 |

Phân loại dựa trên `THANH_TOAN.createdAt` theo UTC+7.
- Tổng doanh thu = tiền mặt + chuyển khoản.
- Số đơn = số thanh toán thành công.
- Doanh thu toàn chuỗi = tổng doanh thu ba chi nhánh.
- Ngoài khung giờ trên: cần nhóm xác nhận cách xử lý.

## 7. Đối chiếu User Stories
| User Story | Bảng |
|---|---|
| US-M4-01 Thanh toán đơn | DON_HANG (đọc/cập nhật), THANH_TOAN (ghi), NGUOI_DUNG (đọc) |
| US-M4-02 Báo cáo ca | THANH_TOAN, DON_HANG, CHI_NHANH |
| US-M4-03 Báo cáo toàn chuỗi | THANH_TOAN, DON_HANG, CHI_NHANH |

**Cảnh báo tích hợp:** Không tạo lại các bảng dùng chung nếu schema tổng đã có. Tên trường hiện là đề xuất, cần đối chiếu schema thực tế.
