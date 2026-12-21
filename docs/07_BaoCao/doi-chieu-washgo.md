# Đối chiếu tài liệu mẫu WashGo và đầu ra DineFlow TV5

## 1. Đọc WashGo và rút ra cách làm

| Quan sát trong WashGo | Mẫu phương pháp/hình thức | Áp dụng cho DineFlow | Không mang sang |
|---|---|---|---|
| `docs/README.md` | Thứ tự tài liệu từ quản lý → phân tích → thiết kế → FS → test → release → AI log → báo cáo | Giữ luồng đọc ở `DineFlow/docs/README.md` và project README | Tên module/nghiệp vụ WashGo |
| `00_QuanLy` | Context, vai trò/phạm vi, kế hoạch/truy vết; ghi người viết, phiên bản, trạng thái | Tạo context và phạm vi TV5; tránh giả lập họp/charter toàn dự án | Số liệu, thành viên và quyết định giả định WashGo |
| `01_PhanTich` | REQ có mã/ưu tiên/module/nguồn/US; BR có ví dụ/test; User Story và AC Given/When/Then | REQ-09/10, BR-06 và BR-M5, hai US với AC cụ thể | Quy tắc kg, dịch vụ, tiệm giặt |
| `02_ThietKe` | Prototype note liệt kê màn hình, prompt và thay đổi; thiết kế giải pháp có luồng/schema | Mermaid, prompt, JSON, guardrail, mô tả prototype hai view | WashGo palette/UX/domain |
| `03_FS` | FS liên kết REQ, US, BR, NFR, quyết định, code; mô tả xử lý và lỗi | Tạo FS M5 thiết kế mức báo cáo lần 1 | API/đường dẫn/code chưa được chốt ở DineFlow |
| `04_Test` | Test Plan nêu scope, loại test, môi trường, bug process, exit; test case gắn story; AI eval cố định | Test Plan toàn hệ thống + JSON đúng 10 case + result Not Run | Kết quả 20/20, unit/API test và bug của WashGo |
| `05_Release` | Release note và user guide có ảnh thật | Chỉ tạo khung lần 2; prototype không được gọi là release | Ảnh và thông tin triển khai WashGo |
| `06_AI_Log` | Log từng lần dùng AI; prompt, AI làm gì, con người kiểm tra/sửa, file đầu ra | Log phiên hiện tại, rõ việc thực tế và phần chờ sinh viên xác nhận | Lịch sử AI minh họa của Em/TV5 WashGo |
| `07_BaoCao` | Kịch bản mở đúng file và nói về quyết định/bài học, câu hỏi phản biện | Báo cáo TV5, kịch bản 5 phút, hỏi đáp | Tên người, lịch họp, số liệu test WashGo |
| Source/tests/package | WashGo dùng Next.js/TypeScript, AI rule+LLM guardrail, Vitest; test M5 có JSON, fallback, mock lỗi | Mượn ý tưởng allowlist/hậu kiểm/fallback và test âm tính; prototype DineFlow hiện tĩnh | Framework/API/package WashGo như quyết định đã chốt cho DineFlow |

## 2. Thứ tự TV5 suy ra từ mẫu

1. Đọc project context và phạm vi; xác định module/truy vết.
2. Viết yêu cầu và business rules; diễn đạt User Story/AC có thể kiểm tra.
3. Thiết kế xử lý AI trước khi code: dữ liệu có thẩm quyền, prompt, schema, guardrail, lỗi và fallback.
4. Tạo prototype theo US/AC; gắn rõ mock data.
5. Viết Test Plan và bộ case cố định; khi có sản phẩm mới chạy và ghi kết quả thật.
6. Log sử dụng AI trong quá trình làm; kiểm tra thủ công và giữ bằng chứng.
7. Tổng hợp báo cáo/kịch bản trình bày, tiếp đó cập nhật FS/test/release ở lần 2.

WashGo cho thấy filename chủ yếu kebab-case tiếng Anh đơn giản (`test-plan.md`, `user-stories.md`); FS dùng `FS_Mx_Ten.md`, log dùng `AI_Usage_Log_Ten.md`. DineFlow giữ hai ngoại lệ có chủ đích để dễ nhận dạng theo mẫu: `FS_M5_AI.md` và `AI_Usage_Log_Tri.md`.

## 3. Những gì WashGo thực sự cho thấy về TV5

Mẫu phân vai ghi VT5 phụ trách M5, Test Plan, Test Cases, Test Report, Bug List và AI evaluation. WashGo có FS M5, bộ đánh giá JSON, kết quả AI, bug list, tests TypeScript và log AI. Thiết kế code mẫu là phân tích quy tắc → lấy dữ kiện server → (nếu bật) LLM diễn đạt → hậu kiểm → fallback quy tắc; có test JSON sai, timeout, số tiền bịa và không cho AI hạ cờ chuyển nhân viên. DineFlow giữ nguyên cách kiểm soát nhưng thay domain bằng món ăn/đánh giá.

## 4. Thiếu ở workspace WashGo so với dòng yêu cầu

Tại thư mục `WashGo/`, có README và package.json. Không tìm thấy ở cấp đó `vitest.config.ts` dù đề bài yêu cầu đọc. Thư mục cha cũng không có README/package/vitest config và không phải Git repository. Đã đọc cấu trúc workbook `docs/04_Test/test-cases.xlsx`: mã, module, người viết, tình huống, tiền điều kiện, bước, dữ liệu, mong đợi, loại test, thực tế, trạng thái, bằng chứng, ngày chạy. Bộ AI JSON của DineFlow giữ các trường đánh giá được yêu cầu, đồng thời thêm loại test/người chạy/ngày/bằng chứng; actual, ngày chạy và evidence để trống đến khi chạy thật. WashGo có source/tests thật theo README; các lần chạy được ghi trong tài liệu mẫu của WashGo không phải kết quả DineFlow.

## 5. Bảng đối chiếu đầu ra

| WashGo TV5 | DineFlow TV5 |
|---|---|
| project-context và requirement/BR/US chung | `00_QuanLy/project-context.md`, `project-scope.md`, `01_PhanTich/requirements.md`, `business-rules.md`, `user-stories.md` |
| `03_FS/FS_M5_TroLyAI.md` | `02_ThietKe/FS_M5_AI.md` – mức phân tích/thiết kế BC1 |
| `02_ThietKe/prototype.md`, màn hình `/tro-ly` | `02_ThietKe/prototype.md`, `prototype/index.html` – M5-01 và M5-02 mô phỏng |
| `04_Test/test-plan.md` | `04_Test/test-plan.md` – M1–M5 |
| `ai-eval-set.json`, result | `ai-eval-set.json` đúng 10 case; `ai-eval-result.md` Not Run |
| AI_Usage_Log_Em.md | `06_AI_Log/AI_Usage_Log_Tri.md` – có phần chờ xác nhận |
| `07_BaoCao/kich-ban-bao-cao.md` | Báo cáo cá nhân, kịch bản 5 phút, câu hỏi vấn đáp và danh mục bằng chứng |

## 6. Bảng đối chiếu từng tệp hiện có

Tình trạng được đánh giá theo yêu cầu báo cáo lần 1 TV5. “Đã có và phù hợp” không có nghĩa là đã kiểm thử AI hoặc đã được chủ nghiệp vụ duyệt. Các tệp WashGo là ví dụ minh họa; mọi số liệu/kết quả WashGo không được chuyển thành kết quả DineFlow.

| STT | Tệp mẫu WashGo thực tế | Mục đích / nội dung chính | Vai trò / giai đoạn | Tệp DineFlow tương ứng | Tình trạng | Việc cần làm | Ưu tiên |
|---:|---|---|---|---|---|---|---|
| 1 | `WashGo/README.md` | Chạy ứng dụng, cấu trúc repo, lệnh và đường dẫn | VT4, dùng cả nhóm; BC1/2 | `DineFlow/README.md` | Đã có và phù hợp | Giữ hướng dẫn prototype tĩnh; không nhận lệnh WashGo | P1 |
| 2 | `WashGo/docs/README.md` | Thứ tự đọc bộ hồ sơ 00–07, phân vai | Nhóm; BC1/2 | `DineFlow/docs/README.md` | Đã có và phù hợp | Giữ phạm vi TV5 | P1 |
| 3 | `WashGo/docs/00_QuanLy/project-context.md` | Context, vai trò, thuật ngữ, stack, quy ước | BA/nhóm; BC1 | `DineFlow/docs/00_QuanLy/project-context.md` | Đã có nhưng cần sửa | Bổ sung QR/chi nhánh và mã BR sau khi rà soát | P1 |
| 4 | `WashGo/docs/00_QuanLy/team-roles.md`, `project-charter.md` | Vai trò, trách nhiệm, phạm vi, rủi ro/mốc | PM/nhóm; BC1 | `DineFlow/docs/00_QuanLy/project-scope.md` | Đã có và phù hợp trong phạm vi cá nhân | Không tạo charter/role toàn nhóm thay TV1 | P2 |
| 5 | `WashGo/docs/00_QuanLy/truy-vet.md` | REQ→US→screen/API→BR→test | PM; BC1/2 | `DineFlow/docs/01_PhanTich/requirements.md` | Đã có nhưng cần sửa | Gắn BR-01/02 đề xuất, BR-06, BR-M5 và AI cases | P1 |
| 6 | `WashGo/docs/00_QuanLy/decision-log.md`, `ke-hoach.md`, `bien-ban-hop.md` | Quyết định/lịch sử nhóm; không thuộc riêng TV5 | PM/nhóm; BC1/2 | Không tạo bản nhóm trong DineFlow | Không thuộc phạm vi TV5 | Không tự tạo biên bản, lịch họp hoặc quyết định DineFlow | P3 |
| 7 | `WashGo/docs/01_PhanTich/requirements.md` | Functional/non-functional requirements | BA; BC1 | `DineFlow/docs/01_PhanTich/requirements.md` | Đã có nhưng cần sửa | Cập nhật truy vết BR global và đề xuất | P1 |
| 8 | `WashGo/docs/01_PhanTich/business-rules.md` | Mã BR, ví dụ, điểm áp dụng và test | BA; BC1 | `DineFlow/docs/01_PhanTich/business-rules.md` | Đã có nhưng cần sửa | Đánh dấu BR-01/02, BR-M5 là đề xuất; chờ đối chiếu mã nhóm | P1 |
| 9 | `WashGo/docs/01_PhanTich/user-stories.md` | Story theo actor/benefit, AC Given/When/Then | Mỗi TV, BA rà soát; BC1 | `DineFlow/docs/01_PhanTich/user-stories.md` | Đã có và phù hợp | Nhóm rà mã BR đề xuất khi hợp nhất yêu cầu | P1 |
| 10 | `WashGo/docs/01_PhanTich/quy-trinh-AS-IS-TO-BE.md` | Mô tả quy trình nghiệp vụ toàn hệ thống | BA; BC1 | `DineFlow/docs/07_BaoCao/nghien-cuu-bai-toan.md` | Đã có và phù hợp theo phạm vi M5 | Không tự mô tả chi tiết luồng M1–M4 ngoài dữ kiện đề | P1 |
| 11 | `WashGo/docs/02_ThietKe/ERD.md`, `API.md`, `kien-truc.md` | CSDL, API, kiến trúc toàn hệ thống | VT4; BC1 | Chưa có artifact chung tương ứng trong DineFlow | Không thuộc phạm vi thiết kế chung TV5 | Đề xuất API M5 và xin TV4 rà soát; không tạo ERD/API chung thay TV4 | P2 |
| 12 | `WashGo/docs/02_ThietKe/prototype.md` | Prompt, danh sách màn hình và góp ý prototype | VT3; BC1 | `DineFlow/docs/02_ThietKe/prototype.md` | Đã có nhưng cần sửa | Ghi đầy đủ tương tác, mock data, QR/table context | P1 |
| 13 | `WashGo/docs/03_FS/FS_M5_TroLyAI.md` | Mục tiêu, UI, pipeline, prompt, guardrail, fallback, evaluation | VT5; chi tiết chủ yếu BC2 | `DineFlow/docs/02_ThietKe/FS_M5_AI.md` | Đã có và phù hợp cho BC1 | Route/API đề xuất còn chờ TV4 review; chưa coi là FS triển khai | P1 |
| 14 | `WashGo/docs/03_FS/FS_M1..M4_*.md` | Đặc tả module của thành viên khác | VT1–VT4; BC2 | Không tạo FS M1–M4 | Không thuộc phạm vi TV5 | Test Plan chỉ nêu coverage liên module | P3 |
| 15 | `WashGo/docs/04_Test/test-plan.md` | Scope, loại test, môi trường, lỗi, exit criteria | VT5 QA; khung BC1, cập nhật BC2 | `DineFlow/docs/04_Test/test-plan.md` | Đã có và phù hợp cho BC1 | Môi trường/role/chi tiết transaction cần nhóm xác nhận trước khi chạy | P1 |
| 16 | `WashGo/docs/04_Test/test-cases.xlsx` | Test case có mã, module, actor, steps, data, expected/actual/status/evidence/date | VT5 QA và từng TV; BC2 | `DineFlow/docs/04_Test/ai-eval-set.json` | Đã có và phù hợp về cấu trúc | Kết quả/ngày/evidence còn rỗng vì Not Run | P1 |
| 17 | `WashGo/docs/04_Test/ai-eval-set.json` | Dataset cố định tình huống AI | VT5; thiết kế BC1, chạy BC2 | `DineFlow/docs/04_Test/ai-eval-set.json` | Đã có và phù hợp sau sửa | Giữ đúng 10 case, đồng bộ fixture và Not Run | P1 |
| 18 | `WashGo/docs/04_Test/ai-eval-result.md`, `test-report.md`, `bug-list.md` | Kết quả chạy/bugs/retest thật | VT5 QA; BC2 | `DineFlow/docs/04_Test/ai-eval-result.md` | Dành cho báo cáo lần 2 (giữ mẫu Not Run) | Không ghi result/bug giả; cập nhật khi có run thật | P3 |
| 19 | `WashGo/docs/04_Test/bang-chung/*`, `tests/troLy.test.ts`, các test còn lại | Output chạy thật và regression/unit tests | VT5 + nhóm; BC2 | `DineFlow/docs/07_BaoCao/danh-muc-bang-chung.md` | Chưa có, cần thu thập sau | Hiện chưa có source/backend để chạy unit/API; checklist nêu giới hạn | P3 |
| 20 | `WashGo/src/lib/ai/*`, `src/app/api/ai/chat/route.ts` | Rule extraction, LLM, hậu kiểm, DB, endpoint | VT5 AI; BC2 | `DineFlow/docs/02_ThietKe/FS_M5_AI.md` | Đã có ở mức thiết kế | Đề xuất API; không port code giặt là | P1 |
| 21 | `WashGo/src/app/tro-ly/page.tsx`, `docs/05_Release/hinh/*` | Chat UI và ảnh bản chạy thật | VT3/VT5; BC2 | `DineFlow/prototype/index.html` | Đã có prototype; chưa có ảnh bằng chứng browser | Hoàn thiện UI M5; giữ mock label, chụp ảnh sau xác nhận thủ công | P1 |
| 22 | `WashGo/package.json`, `vitest.config.ts` (thực tế không tìm thấy tại WashGo), `scripts/ai-eval.ts` | Lệnh chạy, cấu hình test, evaluator | VT4/VT5; BC2 | Không có runtime config DineFlow ở BC1 | Chưa có, không cần cho prototype BC1 | Không sao chép package/config; chưa có evaluator thực thi | P3 |
| 23 | `WashGo/docs/05_Release/release-note.md`, `user-guide.md` | Hướng dẫn và nội dung phát hành có ảnh thật | PM/VT4/VT3; BC2 | `DineFlow/docs/05_Release/README.md` | Dành cho báo cáo lần 2 | Giữ khung; không gọi prototype là bản release | P3 |
| 24 | `WashGo/docs/06_AI_Log/README.md`, `AI_Usage_Log_Em.md` | Mẫu log sử dụng AI có kiểm tra/chỉnh sửa/bằng chứng | Từng TV; BC1/2 | `DineFlow/docs/06_AI_Log/README.md`, `AI_Usage_Log_Tri.md` | Đã có nhưng cần sinh viên xác nhận | Chỉ giữ hoạt động thật; hoàn thiện phần tự rà soát | P1 |
| 25 | `WashGo/docs/07_BaoCao/kich-ban-bao-cao.md` | Kịch bản mở file/demo/vấn đáp | Mỗi TV; BC1/2 | `DineFlow/docs/07_BaoCao/bao-cao-ca-nhan.md`, `kich-ban-trinh-bay-5-phut.md`, `cau-hoi-van-dap.md` | Đã có nhưng cần sửa | Căn thời lượng demo với prototype mới | P1 |
| 26 | Không có một tệp đơn tương ứng trong WashGo | Research cá nhân/checklist là tổng hợp từ yêu cầu; checklist ghi evidence state | TV5/QA; BC1 | `DineFlow/docs/07_BaoCao/nghien-cuu-bai-toan.md`, `checklist-nghiem-thu-tv5.md` | Đã có nhưng cần sửa | Làm rõ dữ kiện/giả định và browser/parser chưa xác minh | P1 |
| 27 | `WashGo/docs/06_AI_Log/*` và các tài liệu liên quan | Tài liệu tổng hợp phương pháp TV5 | Suy luận từ cấu trúc + nhiệm vụ; BC1/2 | `DineFlow/docs/07_BaoCao/doi-chieu-washgo.md` | Đã có và phù hợp | Giữ bảng theo tệp; tiếp tục cập nhật khi nhóm cung cấp API/BR chung | P1 |

### Đối chiếu chi tiết từng file mã nguồn/test M5 của WashGo

| Tệp thực tế WashGo | Mục đích trong mẫu | Vai trò/giai đoạn | Artifact DineFlow tương ứng | Trạng thái / bước tiếp |
|---|---|---|---|---|
| `src/lib/ai/types.ts` | Kiểu input/output và hợp đồng dữ liệu trợ lý | VT5 AI; BC2 | `docs/02_ThietKe/FS_M5_AI.md` – JSON schemas | Thiết kế có; type code chưa thuộc BC1 |
| `src/lib/ai/phanTich.ts` | Tiền xử lý câu hỏi bằng quy tắc | VT5 AI; BC2 | FS M5-01/02 – filter/normalize trước model | Chuyển phương pháp, không sao chép logic giặt là |
| `src/lib/ai/quyTac.ts` | Tạo câu trả lời quy tắc/fallback | VT5 AI; BC2 | FS M5 – `NO_MATCH`, insufficient/error behavior | Fallback DineFlow cần nhóm xác nhận trước implement |
| `src/lib/ai/llm.ts` | System prompt, đóng gói dữ liệu, parse JSON, timeout | VT5 AI; BC2 | System Prompt + schema + timeout ở FS M5 | Prototype không gọi LLM |
| `src/lib/ai/troLy.ts` | Điều phối lấy dữ kiện→LLM→guardrail→fallback | VT5 AI; BC2 | Flow Mermaid chung + flow riêng M5-01/M5-02 | Mới là thiết kế đề xuất |
| `src/lib/ai/duLieuDb.ts` | Nạp nguồn thật và cấu hình LLM | VT5 AI; BC2 | Data lineage/payload notes trong FS M5 | DineFlow chưa có schema/DB trong workspace |
| `src/app/api/ai/chat/route.ts` | Endpoint AI thực tế, validate payload và ghi log | VT5 + backend; BC2 | Hai API candidate trong FS M5 | TV4/nhóm cần duyệt route/auth/error contract |
| `src/app/tro-ly/page.tsx` | UI AI được tích hợp trong app WashGo | VT3/VT5; prototype BC1, code BC2 | `prototype/index.html` M5-01/M5-02 | HTML demo, chưa tích hợp app |
| `scripts/evalData.ts` | Đọc evaluation JSON, dựng fixture và chấm `phaiCo`/`khongDuocCo` | VT5; BC2 | `ai-eval-set.json` với `assessment_criteria` | Dataset thiết kế; chưa có runner DineFlow |
| `scripts/ai-eval.ts` | Chạy các case, in kết quả và sinh Markdown report | VT5; BC2 | `ai-eval-result.md` giữ Not Run | Không có code runner ở BC1; không tạo output giả |
| `tests/troLy.test.ts` | Regression cho cases, sai JSON, timeout và hallucination | VT5; BC2 | AI-01..10 là kế hoạch case | Chưa có M5 implementation/test runner |
| `tests/pricing.test.ts`, `trangThai.test.ts`, `validate.test.ts` | Unit test các module còn lại/validation dùng trong QA chung | Các TV + VT5 rà; BC2 | `test-plan.md` scope M1–M5 | Không sao chép test giặt là; chờ team app/requirements |
| `package.json` | Scripts/dependencies test/AI | VT4 + VT5; BC2 | Không có package DineFlow ở BC1 | Không cần cài framework chỉ để demo HTML |
| `vitest.config.ts` | Cấu hình Vitest | QA/dev; BC2 | Không có DineFlow config; file này không tồn tại trong WashGo thực tế được kiểm tra | Không giả định/copy cấu hình |

### Cách dùng bảng

Làm theo P1 trong phạm vi báo cáo lần 1 trước. P2 là dependency/chốt với TV4 hoặc phạm vi cá nhân. P3 được giữ khung/chưa thực hiện vì thuộc BC2 hoặc module khác. Trạng thái browser và Mermaid parser phải được cập nhật theo đúng bằng chứng, không theo dự định.
