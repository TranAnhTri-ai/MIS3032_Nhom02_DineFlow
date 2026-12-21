# Checklist nghiệm thu phần TV5 – báo cáo lần 1

Ngày rà soát: 21/12/2026. Checklist này ghi bằng chứng đã quan sát trong workspace và những mục chưa thể xác minh. **Xác minh tài liệu/cú pháp không đồng nghĩa với kiểm thử nghiệp vụ hoặc AI Pass.**

| # | Hạng mục | Trạng thái | Bằng chứng / ghi chú |
|---:|---|---|---|
| 1 | Dự án DineFlow hiện có được giữ nguyên, đủ 8 thư mục docs | Đã xác minh tĩnh | Workspace có 24 file; `docs/00_QuanLy` đến `docs/07_BaoCao` đều tồn tại |
| 2 | Đã rà soát 24 file DineFlow hiện có và đối chiếu mẫu WashGo liên quan | Đã rà soát tài liệu | `doi-chieu-washgo.md`; đối chiếu README, cấu trúc, REQ/BR/US, FS M5, prototype, Test Plan, AI eval, workbook test case và AI Log |
| 3 | Mã REQ-09/10 → US-M5-01/02 → M5-01/02 thống nhất | Đã xác minh tĩnh | `requirements.md`, `user-stories.md`, `FS_M5_AI.md`, `test-plan.md`, `ai-eval-set.json` |
| 4 | BR-01/02 đề xuất, BR-06 và BR-M5 được truy tới case liên quan | Đã xác minh tĩnh; cần nhóm xác nhận mã | `business-rules.md`; BR-01/02 là đề xuất, chưa có toàn bộ rule nhóm để kiểm tra trùng mã |
| 5 | Bộ AI evaluation đủ 10 ID, tiêu chí chấm và trường mẫu; actual/evidence/date rỗng, Not Run | Đã xác minh bằng JSON parse | `ai-eval-set.json`; count=10, AI-01..10, assessment_criteria đủ |
| 6 | Món M5-01 nhất quán giữa AC, prompt/example, evaluation và prototype | Đã rà soát tĩnh | CN01: MON-101 Mì xào bò 65.000đ, MON-102 Cơm gà nướng 59.000đ, MON-103 Trà tắc 25.000đ; prototype minh họa bằng emoji, không phải ảnh món thật |
| 7 | Review M5-02 nhất quán ở fixture chính | Đã rà soát tĩnh | RV-001..RV-003 nói chờ lâu, RV-004 không gian; AI-06 và prototype CN01/12-2026 cho count 3 + 1 |
| 8 | Lọc review chi nhánh/kỳ có fixture ngoại phạm vi | Đã rà soát tĩnh | AI-08 dùng RV-201 thuộc CN02 và RV-803 ngoài kỳ; prototype filter demo CN01/CN02 và 12/11-2026 |
| 9 | JavaScript prototype không có lỗi cú pháp | Đã xác minh tĩnh | Trích script inline từ `prototype/index.html` sau các chỉnh sửa cuối và chạy `node --check`, exit 0 |
| 10 | Prototype đã chạy và thao tác bằng browser | Chưa xác minh | Chrome có trên máy nhưng Chrome DevTools không cung cấp page target; không có browser automation thay thế trong workspace. Không ghi kết quả tương tác hoặc ảnh bằng chứng |
| 11 | Mermaid qua parser | Chưa xác minh bằng parser | Chưa có `mmdc`/Mermaid package trong PATH hoặc global Node modules. Cấu trúc `flowchart TD`/`LR` được rà bằng mắt; chưa thể khẳng định parser hợp lệ |
| 12 | Mermaid có luồng chung và luồng riêng AI-1/AI-2 | Đã rà cấu trúc văn bản | `FS_M5_AI.md` có flowchart chung, flow M5-01 và flow M5-02; chưa chạy Mermaid parser do chưa có parser cài sẵn |
| 13 | AI Evaluation đã chạy với model/mock thật | Chưa chạy – Not Run | `ai-eval-result.md`; không có API key, run log hoặc actual output |
| 14 | Test Plan luồng QR→bếp→thanh toán→ca đã thực thi | Chưa chạy | `test-plan.md` là kế hoạch BC1; chưa có app DineFlow tích hợp trong workspace |
| 15 | AI Usage Log chỉ ghi hoạt động đã diễn ra | Đã rà soát; sinh viên cần xác nhận | `AI_Usage_Log_Tri.md`; log hỗ trợ AI/cú pháp đã ghi, không ghi AI case Pass; thao tác browser vẫn chờ xác nhận |
| 16 | Mọi giả định, fixture và bằng chứng cá nhân đã được Trần Anh Trí duyệt | Chưa xác minh | Cần Trí tự đọc tài liệu và xác nhận nội dung log/fixture trước khi nộp |
| 17 | WashGo không bị chỉnh sửa trong lượt rà soát này | Đã giữ nguyên theo thao tác workspace | Mọi patch chỉ nhắm `DineFlow/`; không có lệnh ghi vào `WashGo/` |
| 18 | Route M5 khớp với API/ERD chung DineFlow | Chưa xác minh | Chưa có `DineFlow/docs/02_ThietKe/API.md` hoặc `ERD.md`; route trong FS là đề xuất cần TV4/nhóm duyệt |

## Quyết định nghiệm thu

Hồ sơ có thể dùng để trình bày phân tích/thiết kế với trạng thái rõ ràng, nhưng checklist còn mục chưa xác minh: thao tác browser bằng tay, Mermaid parser, xác nhận mã BR/API/fixture/log của sinh viên. Mọi case AI và Test Plan vẫn Not Run.
