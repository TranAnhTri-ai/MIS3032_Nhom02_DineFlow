# project-context.md – Ngữ cảnh dự án cho AI

> Dán file này vào ChatGPT/Claude/Gemini trước khi hỏi AI về DineFlow. Chi tiết ghi “giả định” phỏng theo cách làm của WashGo để có ngữ cảnh nhất quán; đề bài chỉ xác nhận 3 chi nhánh, order giấy, bếp hay làm nhầm và module M1–M5.

## Doanh nghiệp

DineFlow là chuỗi 3 nhà hàng tại Đà Nẵng: Hải Châu (HC), Thanh Khê (TK), Sơn Trà (ST) (giả định). Giờ mở cửa 10:00–22:00 (giả định). Khoảng 180 order/ngày toàn chuỗi (giả định). Nhà hàng hiện dùng phiếu giấy và bếp hay làm nhầm món .

## Người dùng 

- `CHU_CHUOI`: chủ chuỗi; xem cả 3 chi nhánh, quản lý chi nhánh và tài khoản quản lý.
- `QUAN_LY`: quản lý một chi nhánh; quản lý bàn, menu của chi nhánh, nhân viên trong chi nhánh; xem báo cáo ca chi nhánh.
- `PHUC_VU`: nhân viên phục vụ; xem bàn/order chi nhánh mình, hỗ trợ order, không sửa menu/giá.
- `BEP`: nhân viên bếp; xem order của chi nhánh mình, cập nhật món đang chế biến/đã xong.
- `THU_NGAN`: thu ngân; xem bill/order, ghi nhận thanh toán, không quản lý tài khoản.
- `KHACH`: không cần tài khoản; quét QR tại bàn, xem menu và gửi order.

Mỗi tài khoản nội bộ gắn một chi nhánh, trừ `CHU_CHUOI`. Tài khoản trạng thái `HOAT_DONG` mới đăng nhập được. Quản lý chi nhánh không xem dữ liệu của chi nhánh khác.

## Thuật ngữ 
| Thuật ngữ | Nghĩa |
| --- | --- |
| Chi nhánh | Một nhà hàng thuộc chuỗi; mã `HC`, `TK`, `ST` |
| Bàn | Bàn thuộc một chi nhánh; mã ví dụ `B01`, được dùng lại ở chi nhánh khác |
| QR bàn | Mã QR chứa mã chi nhánh và mã bàn; mở menu đúng bàn |
| Order | Yêu cầu món của một bàn, mã `DF-<mã chi nhánh>-<yymmdd>-<stt>` |
| Ca | Ca sáng 10:00–16:00 hoặc ca tối 16:00–22:00 |

## Trạng thái

- Bàn: `TRONG` → `DANG_PHUC_VU` → `CHO_THANH_TOAN` → `TRONG` .
- Món: `MOI` → `DANG_CHE_BIEN` → `DA_XONG` → `DA_PHUC_VU`; chỉ món ở trạng thái `MOI` (bếp chưa bắt đầu chế biến) mới được chuyển sang `DA_HUY` khi có quản lý đồng ý.
- Order: `MOI` → `DANG_XU_LY` → `SAN_SANG` → `DA_PHUC_VU`; chỉ order ở trạng thái `MOI` (trước khi bếp bắt đầu chế biến) mới được hủy; người có quyền hủy là quản lý hoặc nhân viên phục vụ (giả định).

## Quy tắc nghiệp vụ M1 (BR-01..05)

- **BR-01:** Chỉ tài khoản `HOAT_DONG` được đăng nhập; tài khoản `TAM_KHOA` bị từ chối.
- **BR-02:** Mỗi tài khoản nội bộ gắn một chi nhánh, trừ `CHU_CHUOI`; quản lý chi nhánh chỉ xem/sửa dữ liệu chi nhánh mình.
- **BR-03:** Mã chi nhánh gồm 2 chữ cái in hoa và duy nhất toàn hệ thống.
- **BR-04:** Mã bàn duy nhất trong một chi nhánh; có thể lặp giữa các chi nhánh.
- **BR-05:** Không xóa cứng chi nhánh/bàn đã có order; chuyển sang `TAM_NGUNG` để giữ lịch sử.

## Thanh toán, báo cáo và AI

- Thanh toán hỗ trợ tiền mặt hoặc chuyển khoản; chuyển khoản lưu mã giao dịch, không tích hợp ngân hàng thật.
- Báo cáo ca gồm tổng doanh thu, số order, doanh thu tiền mặt/chuyển khoản và thống kê theo chi nhánh.
- AI chỉ nhận menu hiện hành, đánh giá và thông tin khẩu vị do khách cung cấp; không bịa món/thành phần. Thiếu dữ liệu thì trả lời không đủ căn cứ và mời nhân viên hỗ trợ.

## Công nghệ
Next.js 15 (App Router, TypeScript), Prisma 6, SQLite (local) / Postgres (deploy), Zod, jose (JWT), Vitest. 

## Quy ước

- Tên biến, hàm, bảng viết tiếng Việt không dấu kiểu camelCase (ví dụ: tinhGia, maDon, maBan).
- Giao diện hiển thị tiếng Việt có dấu.
- Mọi lỗi API trả về định dạng JSON: { "loi": "<thông báo tiếng Việt>" }.
