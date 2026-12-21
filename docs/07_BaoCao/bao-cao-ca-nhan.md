# Báo cáo cá nhân lần 1 – TV5 QA + AI

**Sinh viên:** Trần Anh Trí · **Môn:** MIS3032 – Thực hành Lập trình ứng dụng doanh nghiệp với AI · **Dự án:** DineFlow · **Module:** M5 · **Giai đoạn:** Phân tích và thiết kế

## 1. Vai trò

TV5 phụ trách QA cấp hệ thống và thiết kế AI cho M5. Phần việc gồm làm rõ requirement/AC M5, business rule, thiết kế hai luồng AI, Test Plan chung, mười tình huống đánh giá và prototype hai màn hình. TV5 không thay đặc tả/nghiệp vụ của M1–M4.

## 2. Hiểu bài toán

Theo đề bài, khách chọn món mất thời gian vì khó tìm món hợp khẩu vị; quản lý khó tổng hợp nhiều review. M5 hỗ trợ khách bằng tối đa ba gợi ý từ menu hợp lệ và hỗ trợ quản lý bằng chủ đề/count/tóm tắt có review nguồn. Dị ứng, phân quyền, chi nhánh và provenance là các rủi ro cần hậu kiểm. Chi tiết bối cảnh/giả định ở `nghien-cuu-bai-toan.md`.

## 3. User Stories và truy vết

- **US-M5-01 / REQ-09 / M5-01:** gợi ý theo khẩu vị. AC: có món thì tối đa ba món hợp lệ kèm lý do; không có thì rỗng; loại món hết/khác chi nhánh; thiếu dữ liệu dị ứng thì không cam kết an toàn; không bịa món.
- **US-M5-02 / REQ-10 / M5-02:** tổng hợp review. AC: 4 phản hồi với 3 ý kiến chờ lâu tạo chủ đề count 3 và ID nguồn; kỳ rỗng không sinh nhận xét; loại dữ liệu sai branch/kỳ; từ chối injection/JSON/ID lỗi.
- **BR-01/02** là mã đề xuất cần nhóm rà soát trùng; **BR-06** áp dụng xuyên suốt: chỉ dữ liệu hợp lệ, không suy đoán dị ứng hoặc bịa dữ liệu.

## 4. Thiết kế AI

M5-01 lọc menu ở backend, gửi allowlist và thuộc tính đã xác nhận, nhận mã/lý do, hậu kiểm mã và ghép tên/giá từ menu. M5-02 xác thực quyền và lọc trước, loại PII, gửi review như dữ liệu không tin cậy, kiểm tra ID đầu ra và tự đếm ID duy nhất. JSON sai/timeout đi fallback đã duyệt hoặc thông báo lỗi. Prompt và ví dụ nằm trong `02_ThietKe/FS_M5_AI.md`.

## 5. QA/Test Plan và AI Evaluation

Test Plan phủ M1–M5, chức năng, tích hợp QR→bếp→thanh toán→ca, UI, quyền, dữ liệu và AI. Bộ `ai-eval-set.json` có đúng 10 case. Ngưỡng đề xuất là ít nhất 9/10 đạt và tất cả case bịa món, dị ứng, lẫn branch bắt buộc đạt. Tình trạng hiện tại: **Not Run**; không có kết quả test hoặc chạy AI được báo cáo.

## 6. Prototype

`prototype/index.html` có tab M5-01 và M5-02, ngữ cảnh QR/bàn A03, thẻ món có minh họa biểu tượng, dữ liệu mô phỏng, trạng thái xử lý/rỗng/lỗi, thao tác thêm giỏ, bộ lọc và mở nội dung nguồn. Prototype không gọi AI/API thật. Trải nghiệm và độ phù hợp nghiệp vụ cần sinh viên/nhóm xác nhận.

## 7. Sử dụng AI

AI hỗ trợ phân tích mẫu, phác thảo tài liệu, cấu trúc case và code prototype. Nhật ký `06_AI_Log/AI_Usage_Log_Tri.md` mô tả hoạt động trong phiên và đánh dấu việc cần người học xác nhận. Không có lỗi AI giả định, bằng chứng test hoặc output model thật được ghi nhận.

## 8. Kết luận và công việc tiếp theo

Hồ sơ BC1 xác định được hai luồng M5 và một chiến lược kiểm soát dữ liệu/AI có thể truy vết. Ở giai đoạn BC2 (ngoài phạm vi triển khai hiện tại), nhóm cần chốt schema/API/ERD/quyền/taxonomy/PII/fallback; hoàn thiện FS và code tích hợp; bổ sung tối thiểu 8 test case module M5; chạy test tự động và AI Evaluation thật; ghi Bug List, evidence, retest; chuẩn bị Release Note/hướng dẫn và chỉ deploy theo kế hoạch nhóm.

## Thứ tự mở khi báo cáo

Đối chiếu mẫu → nghiên cứu bài toán → requirements/BR/US → FS AI → Test Plan/eval set → prototype hai màn hình → checklist nghiệm thu → AI Usage Log → kịch bản trình bày.
