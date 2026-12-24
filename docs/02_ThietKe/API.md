# TÀI LIỆU API – MODULE M4 THANH TOÁN VÀ BÁO CÁO CA

**Người viết:** Phan Quế Trâm (VT4 – Backend + DevOps)

Mọi API trả về JSON. Lỗi luôn có dạng `{ "loi": "<thông báo tiếng Việt>" }` với mã HTTP 400 (dữ liệu sai), 401 (chưa đăng nhập), 403 (không có quyền), 404 (không tìm thấy), 409 (xung đột nghiệp vụ), 500 (lỗi hệ thống). API nội bộ cần cookie `dineflow_session` từ đăng nhập.

## 1. Tổng hợp API

| Method | Đường dẫn | Mô tả | Quyền | Module |
|---|---|---|---|---|
| POST | `/api/don/{maDon}/thanh-toan` | Ghi nhận thanh toán cho đơn hàng | THU_NGAN | M4 |
| GET | `/api/bao-cao/doanh-thu/ca?caId=` | Báo cáo doanh thu theo ca và phương thức thanh toán | QUAN_LY, CHU_CHUOI | M4 |

## 2. Nguyên tắc tích hợp

- Module đơn hàng tạo đơn và lưu thông tin món, bàn, chi nhánh, tổng tiền.
- M4 nhận mã đơn để tìm đơn hàng đã có.
- Backend tự lấy tổng tiền và chi nhánh từ đơn hàng, không nhận tổng tiền do client gửi.
- Khi thanh toán thành công, M4 ghi nhận giao dịch thanh toán và cập nhật trạng thái thanh toán của đơn.
- Doanh thu được ghi nhận vào ca đang mở của chi nhánh tại thời điểm thanh toán.

## 3. Chi tiết API

### API 1 – Ghi nhận thanh toán

**POST** `/api/don/{maDon}/thanh-toan`

**Quyền:** `THU_NGAN`, chỉ được thanh toán đơn thuộc chi nhánh của tài khoản.

**Request – Tiền mặt:**

```json
{
  "phuongThuc": "TIEN_MAT"
}
```

**Request – Chuyển khoản:**

```json
{
  "phuongThuc": "CHUYEN_KHOAN",
  "maGiaoDich": "FT26354123456"
}
```

Backend tự lấy số tiền từ đơn hàng, không nhận `soTien` từ client.

**HTTP 201 – Thành công:**

```json
{
  "thanhToan": {
    "id": 1,
    "maDon": "DF-HC-261222-001",
    "phuongThuc": "TIEN_MAT",
    "soTien": 155000,
    "maGiaoDich": null,
    "createdAt": "2026-12-22T11:30:00+07:00"
  }
}
```

**Lỗi:**
- `400`: Dữ liệu không hợp lệ; thiếu mã giao dịch khi chuyển khoản.
- `401`: Chưa đăng nhập.
- `403`: Không có quyền hoặc đơn không thuộc chi nhánh được phép truy cập.
- `404`: Không tìm thấy đơn hàng.
- `409`: Đơn đã thanh toán hoặc đã bị hủy.
- `500`: Lỗi hệ thống.

### API 2 – Báo cáo doanh thu ca

**GET** `/api/bao-cao/doanh-thu/ca?caId=1`

**Quyền:** `QUAN_LY`, `CHU_CHUOI`.

**Tham số:**
- `caId`: Mã ca cần xem báo cáo.
- Quản lý chỉ xem báo cáo thuộc chi nhánh của mình.
- Chủ chuỗi có thể xem báo cáo theo chi nhánh và ca.

**HTTP 200 – Thành công:**

```json
{
  "caId": 1,
  "maChiNhanh": "HC",
  "tongDoanhThu": 240000,
  "soDonThanhToan": 2,
  "tienMat": 155000,
  "chuyenKhoan": 85000
}
```

**Trường hợp không có giao dịch:**

```json
{
  "caId": 1,
  "maChiNhanh": "HC",
  "tongDoanhThu": 0,
  "soDonThanhToan": 0,
  "tienMat": 0,
  "chuyenKhoan": 0,
  "thongBao": "Chưa có giao dịch"
}
```

**Lỗi:**
- `400`: Mã ca không hợp lệ.
- `401`: Chưa đăng nhập.
- `403`: Không có quyền xem báo cáo ca.
- `404`: Không tìm thấy ca.
- `500`: Lỗi hệ thống.

## 4. Quy tắc xử lý chung

1. Kiểm tra đăng nhập và vai trò người dùng ở backend.
2. Kiểm tra quyền truy cập chi nhánh; quản lý chỉ xem dữ liệu chi nhánh của mình.
3. Không tin tổng tiền do client gửi; lấy tổng tiền từ đơn hàng đã lưu.
4. Chỉ thanh toán đơn tồn tại, chưa bị hủy và chưa thanh toán.
5. Chuyển khoản phải có mã giao dịch.
6. Ghi nhận thanh toán và cập nhật trạng thái đơn trong cùng một transaction.
7. Mỗi đơn chỉ có một giao dịch thanh toán thành công; không ghi nhận doanh thu trùng khi xác nhận lại.
8. Doanh thu được tính từ các giao dịch thanh toán thành công thuộc ca được chọn, phân tách theo tiền mặt và chuyển khoản.
