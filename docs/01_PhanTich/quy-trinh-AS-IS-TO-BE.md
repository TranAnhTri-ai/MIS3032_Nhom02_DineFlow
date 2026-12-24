# Quy trình AS-IS và TO-BE – DineFlow

Người phụ trách: Trần Hoài Nam (TV2 – BA). Phạm vi BC1. Bối cảnh có trong đề bài: ba chi nhánh, nhận món bằng giấy, bếp thường làm nhầm món. Mọi chi tiết khác được đánh dấu giả định hoặc cần xác nhận.

## AS-IS – Gọi món bằng giấy

# Quy trình AS-IS và TO-BE – DineFlow

Người phụ trách: Trần Hoài Nam (TV2 – BA). Phạm vi BC1. Bối cảnh có trong đề bài: ba chi nhánh, nhận món bằng giấy, bếp thường làm nhầm món. Mọi chi tiết khác được đánh dấu giả định hoặc cần xác nhận.

## AS-IS – Gọi món bằng giấy

```mermaid
flowchart LR
  A[Khách xem menu tại bàn] --> B[Khách báo món cho nhân viên]
  B --> C[Nhân viên ghi phiếu giấy]
  C --> D[Chuyển phiếu tới bếp]
  D --> E[Bếp đọc và chế biến]
  E --> F{Thông tin món rõ?}
  F -- Không --> G[Bếp hỏi lại / có thể làm nhầm]
  F -- Có --> H[Phục vụ món]
  H --> I[Thu ngân nhận thanh toán]
  I --> J[Quản lý tổng hợp cuối ca]


Bước|	Vấn đề theo bối cảnh |	Hệ quả
B–D	| Thông tin được ghi và chuyển bằng giấy |	Có thể thiếu/sai ghi chú hoặc chậm tới bếp
E–G	| Bếp thường làm nhầm món (dữ kiện đề bài)	|Phải hỏi lại hoặc làm lại
I–J	| Thu tiền và tổng hợp ca	| Dữ liệu doanh thu cần gắn đúng đơn, chi nhánh và ca
## TO-BE – Thiết kế đề xuất

flowchart LR
  A[M1: cấu hình chi nhánh, bàn, QR và quyền] --> B[M2: quản lý menu, giá, trạng thái bán và thuộc tính]
  B --> C[M3: khách quét QR đã gắn bàn]
  C --> D[M3: xem món, chọn số lượng và ghi chú]
  D --> E[M3: xác nhận đơn]
  E --> F[M3: bếp cùng chi nhánh nhận đơn và cập nhật trạng thái]
  F --> G[M4: thu ngân ghi nhận thanh toán]
  G --> H[M4: quản lý xem doanh thu theo ca]
  B --> I[M5: AI gợi ý món từ menu hợp lệ]
  H --> J[M5: AI tổng hợp review theo chi nhánh/kỳ]

| Thay đổi | Mục đích | Module |
|---|---|---|
Thay đổi	Mục đích	Module
QR gắn chi nhánh và bàn; quyền theo vai trò |	Giảm nhầm bàn/chi nhánh, giới hạn dữ liệu	| M1
Menu có giá, thuộc tính/dị ứng và trạng thái bán theo chi nhánh	| Khách, bếp và AI dùng cùng thông tin món	| M2
Đơn điện tử, ghi chú và trạng thái bếp | Giảm sai khác giữa order và chế biến	| M3
Ghi nhận thanh toán và báo cáo theo ca | Đối soát doanh thu từ giao dịch đã ghi nhận	| M4
Gợi ý/tóm tắt có nguồn dữ liệu rõ |	Hỗ trợ khách/quản lý, không tạo dữ kiện mới |	M5

#Giả định và câu hỏi cần xác nhận
Tên/mã ba chi nhánh HC, TK, ST đang ở project-context.md; fixture dùng CN01–CN03 (A03), FS M3 ví dụ BR-01/TB-05. Cần chốt ánh xạ trước khi nộp.

Khung giờ ca 10:00–16:00 và 16:00–22:00 là đề xuất trong hồ sơ, chưa thấy biên bản phê duyệt.

Thời điểm khóa giá, chính sách món hết sau khi thêm giỏ, quyền hủy đơn và thao tác khi bếp đã bắt đầu cần PM/BA/M2/M3/M4 chốt.

Không có số liệu định lượng về tỷ lệ nhầm món hoặc thời gian hiện tại được xác nhận trong đề bài; không đưa số giả định thành kết quả khảo sát.