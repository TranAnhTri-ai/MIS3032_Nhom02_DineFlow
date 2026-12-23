# Kiến trúc hệ thống

Người viết: Phan Quế Trâm (VT4 – Backend + DevOps). Đây là kiến trúc đề xuất; cần điều chỉnh theo repo và công nghệ nhóm đang sử dụng.

```mermaid
flowchart LR
  subgraph Client[Trình duyệt / Thiết bị nhà hàng]
    PV[Nhân viên phục vụ]
    BK[Bếp]
    TN[Thu ngân]
    QL[Quản lý]
    CC[Chủ chuỗi]
  end
  subgraph App[Backend DineFlow]
    AUTH[Xác thực và phân quyền dùng chung]
    ORDER[Module Quản lý order]
    KITCHEN[Luồng hiển thị order cho bếp]
    M4[M4 - Thanh toán và báo cáo]
  end
  DB[(Cơ sở dữ liệu dùng chung)]
  PV --> ORDER
  ORDER --> DB
  ORDER --> KITCHEN
  BK --> KITCHEN
  TN --> AUTH --> M4
  QL --> AUTH --> M4
  CC --> AUTH --> M4
  M4 --> DB
```

## Cấu trúc thư mục code

| Đường dẫn | Nội dung | Module |
| --- | --- | --- |
| `prisma/schema.prisma` | Thiết kế CSDL (9 bảng) | M4 – Dũng |
| `prisma/seed.ts` | Dữ liệu demo: 4 tiệm, 9 tài khoản, 12 khách, ~230 đơn | M4 – Dũng |
| `src/middleware.ts`, `src/lib/session.ts`, `src/lib/api.ts` | Phiên đăng nhập JWT, kiểm tra quyền, xử lý lỗi chung | M1 – An |
| `src/lib/pricing.ts`, `src/lib/maDon.ts` | Tính giá, giờ hẹn, mã đơn | M2 – Bình |
| `src/lib/trangThai.ts`, `src/lib/thongBao.ts` | Vòng đời trạng thái, nội dung tin nhắn | M3 – Chi |
| `src/lib/donService.ts` | Nghiệp vụ đơn dùng chung cho API | M2, M3, M4 |
| `src/lib/ai/*` | Trợ lý AI: phân tích, quy tắc, LLM, guardrail | M5 – Em |
| `src/lib/validate.ts` | Kiểm tra dữ liệu đầu vào (Zod) theo FS | Cả nhóm |
| `src/app/api/**` | 21 API | Theo module |
| `src/app/quan-ly/**` | Màn hình nội bộ | Theo module |
| `src/app/tra-cuu`, `src/app/tro-ly` | Màn hình cho khách | M3, M5 |
| `tests/*.test.ts` | 60 unit test (Vitest) | M5 – Em |
| `scripts/api-test.ts`, `scripts/ai-eval.ts` | 43 API test, bộ đánh giá AI 20 câu | M5 – Em |

## Luồng trợ lý AI (M5)

```mermaid
sequenceDiagram
  participant TN as Thu ngân
  participant API as API M4
  participant DB as CSDL
  TN->>API: Gửi mã đơn + phương thức + mã giao dịch (nếu có)
  API->>DB: Đọc đơn hàng và chi nhánh
  API->>API: Kiểm tra quyền, đơn chưa hủy/chưa thanh toán
  API->>DB: Bắt đầu transaction
  API->>DB: Tạo THANH_TOAN theo tổng tiền từ đơn
  API->>DB: Cập nhật đơn đã thanh toán
  API->>DB: Commit transaction
  API-->>TN: Trả kết quả thành công
```

## Bảo mật

| Rủi ro | Biện pháp |
| --- | --- |
| Giả mạo chi nhánh | Không tin chiNhanhId do client gửi; lấy phạm vi từ tài khoản đăng nhập |
| Sửa tổng tiền | Không tin tổng tiền do client gửi; lấy từ đơn hàng |
| Thanh toán đơn đã hủy hoặc đã thanh toán | Kiểm tra trạng thái đơn trước khi thanh toán |
| Thanh toán trùng | Unique constraint theo `donHangId` |
| Lỗi khi ghi nhận thanh toán | Ghi thanh toán và cập nhật trạng thái đơn trong cùng transaction |
| Lộ thông tin nhạy cảm | Không ghi log dữ liệu nhạy cảm hoặc thông tin xác thực |
