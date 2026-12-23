# Tài liệu API

Người viết: Phan Quế Trâm (TV4 - Backend + DevOps). API dưới đây là hợp đồng đề xuất cho M4; mọi API nội bộ dùng cơ chế xác thực chung của DineFlow. Lỗi thống nhất dạng `{ "loi": "Thông báo lỗi" }`.

## 1. Tổng hợp API
| Method | Đường dẫn | Mô tả | Quyền | Module |
|---|---|---|---|---|
| POST | `/api/thanh-toan` | Ghi nhận thanh toán | THU_NGAN | M4 |
| GET | `/api/thanh-toan/{maDon}` | Xem thanh toán của đơn | THU_NGAN cùng chi nhánh, QUAN_LY cùng chi nhánh, CHU_CHUOI | M4 |
| GET | `/api/bao-cao/doanh-thu/ca` | Báo cáo theo ngày và ca | QUAN_LY, CHU_CHUOI | M4 |
| GET | `/api/bao-cao/doanh-thu/chi-nhanh` | Doanh thu từng chi nhánh | CHU_CHUOI | M4 |
| GET | `/api/bao-cao/doanh-thu/tong-quan` | Tổng doanh thu toàn chuỗi | CHU_CHUOI | M4 |

## 2. Nguyên tắc tích hợp
- Module order tạo đơn và lưu chi tiết món, bàn, tổng tiền.
- M4 nhận mã đơn để tìm đơn đã có.
- Backend tự lấy `tongTien`, `chiNhanhId`, `trangThaiDon`, `daThanhToan`.
- Không nhận danh sách món/tổng tiền từ client để tạo lại đơn.
- Khi thanh toán thành công, M4 ghi THANH_TOAN và cập nhật trạng thái thanh toán trong transaction.

## 3. Chi tiết API

### API 1 – Ghi nhận thanh toán
**POST** `/api/thanh-toan`

Quyền: `THU_NGAN`, chỉ thanh toán đơn thuộc chi nhánh của tài khoản.

Tiền mặt:
```json
{ "maDon": "DF-HC-261222-001", "phuongThuc": "TIEN_MAT" }
```

Chuyển khoản:
```json
{ "maDon": "DF-HC-261222-002", "phuongThuc": "CHUYEN_KHOAN", "maGiaoDich": "FT26354123456" }
```

Backend không tin `soTien` do client gửi; số tiền lấy từ đơn hàng.

HTTP 201:
```json
{
  "thanhCong": true,
  "thongBao": "Thanh toán thành công",
  "duLieu": {
    "id": 1,
    "maDon": "DF-HC-261222-001",
    "phuongThuc": "TIEN_MAT",
    "soTien": 155000,
    "createdAt": "2026-12-22T11:30:00+07:00"
  }
}
```

Lỗi: 400 dữ liệu sai; 401 chưa đăng nhập; 403 sai quyền/chi nhánh; 404 không tìm thấy đơn; 409 đã thanh toán/đơn hủy; 422 thiếu mã giao dịch; 500 lỗi hệ thống.

### API 2 – Xem thanh toán
**GET** `/api/thanh-toan/{maDon}`

HTTP 200:
```json
{
  "thanhCong": true,
  "duLieu": {
    "maDon": "DF-HC-261222-001",
    "phuongThuc": "TIEN_MAT",
    "soTien": 155000,
    "maGiaoDich": null,
    "nguoiThu": "Nguyễn Văn A",
    "createdAt": "2026-12-22T11:30:00+07:00"
  }
}
```

Lỗi: 401, 403, 404.

### API 3 – Báo cáo doanh thu ca
**GET** `/api/bao-cao/doanh-thu/ca?ngay=2026-12-22&ca=CA_SANG`

Tham số: `ngay` bắt buộc; `ca` là `CA_SANG` hoặc `CA_TOI`; `chiNhanhId` chỉ dành cho chủ chuỗi. Quản lý luôn lấy chi nhánh từ tài khoản.

HTTP 200:
```json
{
  "thanhCong": true,
  "duLieu": {
    "ngay": "2026-12-22",
    "ca": "CA_SANG",
    "maChiNhanh": "HC",
    "tongDoanhThu": 240000,
    "soDonThanhToan": 2,
    "tienMat": 155000,
    "chuyenKhoan": 85000
  }
}
```
Không có giao dịch: các chỉ tiêu bằng 0, thông báo `Chưa có giao dịch`.

### API 4 – Báo cáo theo chi nhánh
**GET** `/api/bao-cao/doanh-thu/chi-nhanh?tuNgay=2026-12-01&denNgay=2026-12-22`

Quyền: `CHU_CHUOI`. Ngày kết thúc được tính trọn ngày.

HTTP 200:
```json
{
  "thanhCong": true,
  "duLieu": [
    { "maChiNhanh": "HC", "tongDoanhThu": 5000000, "soDonThanhToan": 50 },
    { "maChiNhanh": "TK", "tongDoanhThu": 4200000, "soDonThanhToan": 42 },
    { "maChiNhanh": "ST", "tongDoanhThu": 3800000, "soDonThanhToan": 38 }
  ]
}
```

### API 5 – Tổng quan toàn chuỗi
**GET** `/api/bao-cao/doanh-thu/tong-quan?tuNgay=2026-12-01&denNgay=2026-12-22`

Quyền: `CHU_CHUOI`.

HTTP 200:
```json
{
  "thanhCong": true,
  "duLieu": {
    "tongDoanhThu": 13000000,
    "soDonThanhToan": 130,
    "tienMat": 8000000,
    "chuyenKhoan": 5000000,
    "soChiNhanh": 3
  }
}
```

## 4. Quy tắc xử lý chung
1. Kiểm tra đăng nhập/vai trò ở backend.
2. Không tin chi nhánh client gửi; lấy từ tài khoản.
3. Không tin tổng tiền client gửi; lấy từ DON_HANG.
4. Chỉ thanh toán đơn tồn tại, chưa hủy, chưa thanh toán.
5. Chuyển khoản phải có mã giao dịch.
6. Ghi THANH_TOAN và cập nhật đơn trong cùng transaction.
7. Chống trùng bằng unique constraint theo `donHangId`.
8. Báo cáo chỉ tính thanh toán thành công theo `createdAt`, múi giờ UTC+7.
