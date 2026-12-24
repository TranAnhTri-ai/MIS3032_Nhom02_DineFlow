# DineFlow – hồ sơ BC1 TV5 (QA + AI)

Bộ tài liệu cá nhân của Trần Anh Trí, module M5, phục vụ báo cáo lần 1 – Phân tích và thiết kế. Nội dung nghiệp vụ DineFlow được xây riêng; WashGo chỉ được tham khảo về cách tổ chức tài liệu, truy vết, test và prototype.

## Đọc theo thứ tự báo cáo lần 1

1. `docs/07_BaoCao/doi-chieu-washgo.md` – cách dùng mẫu và danh mục đầu ra.
2. `docs/07_BaoCao/nghien-cuu-bai-toan.md` – bối cảnh, phạm vi, dữ kiện và giả định.
3. `docs/01_PhanTich/requirements.md`, `business-rules.md`, `user-stories.md` – yêu cầu M5 và truy vết.
4. `docs/03_FS/FS_M5_AI.md` – Functional Specification M5 ở mức thiết kế đề xuất; chưa tích hợp API/AI thật.
5. `docs/04_Test/test-plan.md` và `ai-eval-set.json` – kế hoạch, 10 tình huống dự kiến.
6. `prototype/index.html` – demo hai màn hình M5.
7. `docs/06_AI_Log/AI_Usage_Log_Tri.md` – nhật ký hỗ trợ AI; cần Trí xác nhận phần tự đánh giá.
8. `docs/07_BaoCao/checklist-nghiem-thu-tv5.md` – xem trạng thái xác minh và bằng chứng.
9. `docs/07_BaoCao/bao-cao-ca-nhan.md`, `kich-ban-trinh-bay-5-phut.md`, `cau-hoi-van-dap.md`.

## Mở prototype

Mở `prototype/index.html` trực tiếp bằng Chrome hoặc Edge. Chọn tab M1–M5 để xem đăng nhập/quyền/bàn, menu, gọi món/bếp, thanh toán/báo cáo và hai luồng AI. JavaScript dùng fixture cục bộ; không có xác thực, API, backend, database, thanh toán hay AI thật. Đây là prototype BC1, không phải bản phát hành.

## Ranh giới và trạng thái

- REQ-09 / US-M5-01 / M5-01: gợi ý món theo khẩu vị.
- REQ-08 / US-M5-02 / M5-02: tóm tắt đánh giá theo chủ đề.
- BR-14..19: quy tắc M5 về món/review hợp lệ, dị ứng, nguồn, allowlist và dữ liệu rỗng; xem `docs/01_PhanTich/business-rules.md`.
- Test Plan là kế hoạch, không phải báo cáo hoàn tất. Mười tình huống AI-01..AI-10 đang `Not Run`.
- Các số liệu mẫu, đánh giá và kết quả prototype đều là dữ liệu mô phỏng. Không có phỏng vấn, họp hoặc chạy đánh giá AI thật nào được khẳng định.

## Cấu trúc

`docs/00_QuanLy` giữ ngữ cảnh/phạm vi; `01_PhanTich` lưu yêu cầu, BR và US; `02_ThietKe` lưu design system, mockup và prototype; `03_FS` có FS M5 ở mức đề xuất cho BC1; `04_Test` lưu kế hoạch và bộ đánh giá; `05_Release` để giai đoạn sau; `06_AI_Log` lưu log cá nhân; `07_BaoCao` lưu nghiên cứu, đối chiếu, báo cáo và thuyết trình.
