# Rà soát hồ sơ Báo cáo lần 1 – DineFlow Nhóm 02

Ngày rà soát: 23/12/2026
Phạm vi: Điểm 1 (nghiên cứu bài toán) và Điểm 2 (phân tích, thiết kế, prototype). Không đánh giá BC2.

> **Trạng thái hiện hành:** mục 13 là cập nhật mới nhất theo rubric người dùng đã cung cấp trực tiếp; mục 12 là bảng đối chiếu rubric từng TV. Các nhận xét trong mục 2–11 ghi nhận các lượt rà soát trước, nên nếu khác với mục 12–13 thì dùng trạng thái mới ở mục 12–13.

## 1. Cơ sở và giới hạn rà soát

Đã rà soát repository DineFlow hiện có, lịch sử nội bộ được lưu trong các tài liệu, prototype HTML và cây thư mục WashGo ở thư mục cha. `git status` lúc bắt đầu: nhánh `main`, khớp `origin/main`, working tree sạch. Không sửa WashGo.

**Nguồn chính thức còn thiếu:** rubric BC1 và tài liệu hướng dẫn MIS3032 không có trong workspace DineFlow hoặc thư mục cha `WashGo-du-an-mau`. Vì vậy trạng thái dưới đây dựa trên yêu cầu BC1 trong brief rà soát, tài liệu DineFlow và cấu trúc/phương pháp WashGo; không khẳng định đã đối chiếu rubric chính thức. Cần đưa rubric/đề cương môn học vào hồ sơ trước khi chốt mức đạt.

## 2. Đánh giá theo thành viên

Trạng thái: **Đạt** = có bằng chứng hồ sơ ở mức thiết kế; **Cần sửa** = có nội dung nhưng mâu thuẫn/thiếu; **Thiếu** = chưa có artifact; **Chưa xác minh** = không thể chứng minh bằng workspace; **Ngoài phạm vi** = BC2.

### TV1 – Nguyễn Thị Mẫn, PM/M1

| Tiêu chí | Bằng chứng | Trước rà soát | Sau rà soát |
|---|---|---|---|
| Hiểu bài toán, mục tiêu, phạm vi | `project-charter.md`, `project-scope.md`, `project-context.md` | Có; nhiều số liệu/địa điểm/khách hàng được giả định | Giữ nguyên và làm rõ là giả định, không coi như khảo sát |
| Vai trò, kế hoạch, quyết định | `team-roles.md`, `ke-hoach.md`, `decision-log.md`, `bien-ban-hop.md` | Có tài liệu; chưa có task board/card xác thực | Chưa xác minh board; không tạo card hoặc bằng chứng thay nhóm |
| 2–4 story, ≥2 AC | `user-stories.md` có M1/M2/M3/M4/M5 nhưng nội dung module phân tán; xem từng story | Chưa xác nhận đủ 2–4 story riêng M1 trong phần được đọc | PM rà soát danh sách story M1 và AC, gắn prototype M1 |
| Prototype M1: user/login/role/branch/table/QR | `prototype/index.html` | Không có; HTML chỉ có M5-01/M5-02 | Còn thiếu prototype M1 tương tác; cần TV1/TV3 bổ sung |
| Mỗi TV có log AI, báo cáo cá nhân, bài nói 5 phút | `06_AI_Log` có log Mẫn? không có; `07_BaoCao` có tài liệu cá nhân nhưng không xác nhận riêng TV1 | Chưa đủ bằng chứng cá nhân | TV1 bổ sung log thật và nội dung cá nhân/kịch bản; không tự dựng lịch sử |
| Bàn/QR gắn đúng chi nhánh | `project-context.md`, `decision-log.md` D-04 | Quy tắc mô tả nhưng chưa có artifact M1/prototype để xác minh | Chưa xác minh thực thi; cần thống nhất mã CN01 hay HC/TK/ST |

### TV2 – Trần Hoài Nam, BA/M2

| Tiêu chí | Bằng chứng | Trước rà soát | Sau rà soát |
|---|---|---|---|
| AS-IS/TO-BE, quy trình, yêu cầu | `nghien-cuu-bai-toan.md`, `requirements.md`, `business-rules.md` | Có mô tả bài toán; chưa tìm thấy tài liệu AS-IS/TO-BE độc lập/sơ đồ quy trình toàn nhóm | Cần BA xác nhận đã bao quát M1–M5 và bổ sung quy trình nếu rubric đòi hỏi |
| 2–4 story, ≥2 AC | `user-stories.md` | Có story các module; cần xác nhận số lượng M2 và AC cụ thể sau khi đọc/chuẩn hóa toàn bộ | Giữ mã hiện tại; BA rà soát và điền truy vết nhất quán |
| Yêu cầu ↔ BR ↔ US ↔ màn hình | `requirements.md`, `business-rules.md`, `user-stories.md` | Có bảng truy vết, nhưng BR-01/02 ở story M5 ghi đề xuất trong khi context diễn đạt như quy tắc | Cần BA thống nhất nguồn chuẩn và trạng thái các BR đề xuất trước khi chốt |
| Prototype quản lý danh mục/món/giá/tình trạng theo chi nhánh | Không thấy trong `prototype/index.html` | Thiếu prototype tương tác M2 | TV2/TV3 bổ sung mockup M2 hoặc ghi rõ artifact thực tế nếu nằm ngoài repo |
| Log AI, báo cáo cá nhân, kịch bản | Log Nam không có trong `06_AI_Log`; có báo cáo cá nhân/kịch bản chung | Chưa xác minh log và nội dung cá nhân đầy đủ | TV2 hoàn thiện dựa trên hoạt động thật; không tạo log hồi tố |

### TV3 – Tôn Thất Nhật Tân, UI/UX + Frontend/M3

| Tiêu chí | Bằng chứng | Trước rà soát | Sau rà soát |
|---|---|---|---|
| Design system và màn hình M3 | `Design_System_v1_DineFlow_M3.md`, `prototype.md`, ảnh trong `05_Release/` | Có thiết kế/ảnh; prototype HTML hiện không khớp phạm vi M3 | Ảnh là bằng chứng bổ sung; không thay prototype thao tác được |
| 2–4 story, ≥2 AC; luồng QR→đơn→bếp | `User_Stories_M3.md`, `user-stories.md`, `FS_M3.md` | Có artifacts thiết kế; prototype hiện tại không thể hiện luồng M3 | Cần prototype M3 tương tác; kiểm tra empty/error và branch/table context |
| Liên thông prototype và responsive | `prototype/index.html` | Hiện chỉ hai tab M5; không có màn khách order hay bếp | Còn thiếu; không thể xác nhận liên thông 5 module |
| AI log và báo cáo cá nhân/kịch bản | `AI_Usage_Log_Tan.md`, `bao-cao-ca-nhan.md`, `kich-ban-trinh-bay-5-phut.md` | Log có; nội dung kịch bản cần TV3 xác nhận là phần cá nhân thật | Giữ log; thành viên xác nhận nội dung/đóng góp và evidence |
| Mã màn hình/tên liên kết | `prototype.md` ghi 9 màn hình M3; index M5 | Tài liệu thiết kế và prototype khác phạm vi | Cập nhật chỉ dẫn mở prototype sau khi M3 prototype được đưa vào repo |

### TV4 – Phan Quế Trâm, Backend + DevOps/M4

| Tiêu chí | Bằng chứng | Trước rà soát | Sau rà soát |
|---|---|---|---|
| ERD, quan hệ/khóa, API mức thiết kế | `02_ThietKe/ERD.md`, `API.md`, `kien-truc.md` | Có thiết kế, ghi rõ đề xuất/chờ xác nhận schema chung | BC1 phù hợp mức thiết kế; chốt tên trường/quyền/ca là việc nhóm xác nhận |
| 2–4 story, ≥2 AC; thanh toán/báo cáo ca | `user-stories.md`, `FS_M4_ThanhToan_BaoCao.md` | Có thiết kế M4; prototype không có màn M4 | Còn thiếu prototype thanh toán và báo cáo ca tương tác |
| Tổng tiền, chống thanh toán trùng, đúng ca | ERD/API/FS M4 | Có ràng buộc unique đơn-thanh toán; thời điểm và biên ca cần xác nhận | Thiết kế có đề cập; chưa có backend/test chạy, không kết luận đã kiểm chứng |
| README/cách mở prototype | `README.md` | Hướng dẫn mở `prototype/index.html` đúng cho artifact hiện tại M5 | Cần cập nhật sau khi hợp nhất đủ prototype M1–M5 |
| Log AI, báo cáo cá nhân/kịch bản | `AI_Usage_Log_Tram.md`, báo cáo/kịch bản | Log có; chưa xác nhận nội dung cá nhân/5 phút | TV4 xác nhận, bổ sung task card/evidence thật nếu có |

### TV5 – Trần Anh Trí, QA + AI/M5

| Tiêu chí | Bằng chứng | Trước rà soát | Sau rà soát |
|---|---|---|---|
| Hiểu bài toán, M5, 2 story và AC | `nghien-cuu-bai-toan.md`, `requirements.md`, `user-stories.md` | Có REQ-09/10 và US-M5-01/02, AC kiểm tra được | Đạt ở mức tài liệu BC1; rubric chính thức chưa đối chiếu |
| AI design, prompt, schema, guardrail, 10 case | `03_FS/FS_M5_AI.md`, `04_Test/ai-eval-set.json` | Có thiết kế; case kết quả chưa chạy | Giữ `Not Run`; không đánh dấu AI thật Pass |
| M5-01/M5-02 prototype, empty/error | `prototype/index.html` | Có 2 tab, trạng thái rỗng/lỗi/dị ứng và source review | Có thể kiểm tra tĩnh; prototype chỉ mô phỏng fixture, không gọi AI/backend |
| AI-08, fixture, review source | `ai-eval-set.json`, FS, prototype | Có liên hệ fixture/review; phải xác nhận case AI-08 đồng bộ chính xác với ID/source | Đưa vào danh sách xác minh của TV5; không coi là chạy test |
| Test Plan v1, scope và tiêu chí | `04_Test/test-plan.md` | Có plan toàn hệ thống, có ngưỡng và luồng tích hợp | Phù hợp thiết kế BC1; chưa chạy sản phẩm, môi trường chưa chốt |
| AI Usage Log cá nhân | `AI_Usage_Log_Tri.md` | Có log nhưng cần chủ log xác nhận chi tiết là hoạt động thật | Chờ TV5 xác nhận; không sửa lịch sử thay người viết |

## 3. Đồng bộ toàn nhóm và vấn đề cần quyết định

1. **Mã chi nhánh không thống nhất:** `project-context.md`/ERD dùng HC, TK, ST; fixtures và prototype dùng CN01, CN02, CN03; brief demo nói CN01. PM/BA cần chốt một bộ mã chuẩn và bảng ánh xạ, sau đó cập nhật tài liệu/fixture.
2. **Vị trí FS M5:** README và một số tài liệu chỉ dẫn `docs/02_ThietKe/FS_M5_AI.md`, trong khi file thực tế nằm ở `docs/03_FS/FS_M5_AI.md`. Liên kết tương đối `prototype.md` cần rà lại. Dùng đường dẫn thực tế `docs/03_FS/FS_M5_AI.md` trong chỉ dẫn mới.
3. **Prototype toàn nhóm chưa có:** `prototype/index.html` mang title “Prototype M5”, chỉ có M5-01/M5-02; chưa chứng minh prototype tương tác M1–M4 hay demo xuyên suốt A03→bếp→thanh toán→ca→AI. Chưa thay đổi giao diện module khác vì artifact/thiết kế của chủ sở hữu chưa có ở file này.
4. **Quy tắc trạng thái/hủy:** project-context mô tả hủy order khi `MOI` và quyền người phục vụ/quản lý; charter nói món `MOI` cần quản lý đồng ý. Cần PM/BA/M3 thống nhất entity bị hủy, actor và điều kiện; không gộp hai quy tắc.
5. **BR và quyền:** story M5 gắn BR-01/02 là “đề xuất”, trong khi project-context trình bày như quy tắc. BA xác nhận trạng thái; quản lý M5 được lọc chi nhánh nào cần thống nhất với mô hình phân quyền một chi nhánh.
6. **Dữ liệu demo:** 155.000 đồng (2 × 65.000 + 25.000), review RV-001..RV-004 và mã món là fixture mô phỏng theo Test Plan. Không phải dữ liệu khảo sát hay menu đã được chủ nghiệp vụ duyệt.
7. **Bằng chứng cá nhân/nhóm:** không thấy AI log của Nam và Mẫn; không thấy task board/card, link GitHub/Drive hoặc bằng chứng họp ngoài biên bản đã lưu. Các mục này cần thành viên cung cấp/xác nhận, không được tái tạo hồi tố.
8. **Tài liệu BC2:** giữ nguyên. `03_FS`, test result, release guide/notes hiện là thiết kế/khung; không mở rộng hoặc đánh giá như deliverable BC1 hoàn tất.

## 4. Danh sách file rà soát/thay đổi

| File | Hành động | Lý do | Chủ sở hữu liên quan |
|---|---|---|---|
| `docs/07_BaoCao/kiem-tra-bc1-toan-nhom.md` | Thêm báo cáo này | Tổng hợp bằng chứng, trạng thái, giới hạn và việc cần làm | Cả nhóm; tổng hợp QA/PM |

Không sửa các tài liệu module khác vì điểm thiếu chính là artifact chưa có (prototype M1–M4), bằng chứng ngoài repo, hoặc quyết định nghiệp vụ chưa được nhóm chốt. Không tạo log, biên bản, task card, kết quả test hay xác nhận giả.

## 5. Kiểm tra prototype và giới hạn

Kiểm tra được bằng đọc mã nguồn HTML/JS: có hai màn M5; tab chuyển màn; chọn khẩu vị/chi nhánh/kỳ; gợi ý tối đa ba món; giỏ đếm số món; trạng thái không có món/dị ứng/lỗi; tổng hợp review, lọc kỳ rỗng, mở review nguồn và mô phỏng lỗi. Đây là **xác minh tĩnh mã nguồn**, chưa phải kiểm thử browser thực tế. Chưa mở trình duyệt, chưa chạy luồng thao tác, chưa xác nhận responsive/render hoặc liên kết runtime. Toàn bộ kết quả vẫn mô phỏng; AI-01..10 vẫn Not Run. Prototype toàn nhóm chưa kiểm thử được vì màn M1–M4 chưa có trong file.

## 6. Việc còn thiếu theo thành viên

- **TV1:** bổ sung prototype M1; xác nhận mã branch/QR, đăng nhập/quyền; cung cấp task card và log AI cá nhân thật; xác nhận báo cáo/kịch bản 5 phút và bằng chứng họp.
- **TV2:** xác nhận quy trình AS-IS/TO-BE và số lượng AC từng story; chuẩn hóa BR trạng thái đề xuất/đã chốt; bổ sung prototype M2; cung cấp log AI cá nhân thật.
- **TV3:** tích hợp prototype M3 vào prototype tương tác chung; xác nhận thiết kế hiện hành, trạng thái rỗng/lỗi, thao tác điện thoại/bếp; kiểm tra link ảnh và báo cáo cá nhân.
- **TV4:** bổ sung prototype M4; xác nhận ERD/API với schema chung, idempotency và mốc ca; cập nhật đường dẫn prototype/README khi tích hợp; xác nhận AI log/báo cáo cá nhân.
- **TV5:** xác nhận log AI cá nhân; kiểm tra JSON đủ đúng 10 case, đồng bộ fixture và AI-08; giữ kết quả Not Run đến khi có bản chạy và bằng chứng thật.
- **PM + BA:** chốt mã chi nhánh, trạng thái/hủy, BR/quyền, bộ dữ liệu demo chuẩn và cung cấp rubric/hướng dẫn môn chính thức.

## 7. Hướng dẫn mở và thứ tự demo

**Artifact hiện có:** mở `prototype/index.html` bằng Chrome/Edge; chọn tab “Khách · M5-01” hoặc “Quản lý · M5-02”. Dữ liệu/AI được mô phỏng. Không trình bày đây là prototype của cả 5 TV.

**Luồng demo nhóm sau khi M1–M4 được bổ sung:** M1 xác thực QR CN01/A03 → M2 xác nhận hai Mì xào bò (65.000đ) và một Trà tắc (25.000đ) còn bán → M3 gửi đơn 155.000đ và bếp nhận đúng bàn/món → M4 thu ngân ghi nhận một lần, đưa doanh thu vào đúng ca → M5 gợi ý theo khẩu vị và quản lý xem review đúng branch/kỳ. Đây là kịch bản thiết kế, chưa phải luồng đã chạy end-to-end.

## 8. Checklist trước khi nộp BC1

- [ ] Đối chiếu rubric/đề cương chính thức và chốt trạng thái từng tiêu chí.
- [ ] Mỗi TV có 2–4 story đúng actor, mỗi story tối thiểu 2 AC quan sát được.
- [ ] Mọi REQ truy vết tới BR, US/AC, màn hình và thiết kế liên quan; xác nhận mã không trùng.
- [ ] Prototype tương tác M1–M5 mở được, cùng design system, có nhánh thành công/rỗng/lỗi; PNG chỉ là bằng chứng phụ.
- [ ] Chốt mã chi nhánh, quy trình hủy, quyền, ca, tổng tiền và fixture demo thống nhất.
- [ ] Mỗi TV xác nhận AI Usage Log có dữ liệu thật, báo cáo cá nhân và kịch bản 5 phút.
- [ ] PM xác nhận task card, deadline, biên bản và link GitHub; nhóm xác nhận bản Drive/nộp.
- [ ] Rà link nội bộ, spelling/Markdown/Mermaid, đường dẫn FS M5 thực tế.
- [ ] Không đưa kết quả AI/test mô phỏng thành Pass; giữ deliverable BC2 hiện hữu nguyên trạng.

## 9. Kết luận mức sẵn sàng (trước cập nhật theo mẫu mới)

**Chưa đủ bằng chứng để kết luận nhóm hoàn thành BC1 hoặc sẵn sàng nộp.** Hồ sơ thiết kế M4/M5 và một phần tài liệu phân tích có sẵn; điểm nghẽn rõ nhất là prototype tương tác M1–M4 chưa có trong `prototype/index.html`, rubric chính thức chưa được cung cấp, và một số bằng chứng cá nhân/nhóm chưa xác minh. Mức sẵn sàng hiện tại: **chưa xác minh/đang cần hoàn thiện**, không phải Pass.

## 10. Cập nhật sau khi đọc mẫu WashGo bổ sung

WashGo được cung cấp trong `WashGo-tham khảo/WashGo` trong workspace. README mẫu phân định BC1 ở `00_QuanLy`, `01_PhanTich`, `02_ThietKe`; BC2 ở `03_FS`, `04_Test`, `05_Release`. `06_AI_Log` cần theo dõi xuyên hai kỳ và `07_BaoCao` chứa báo cáo/thuyết trình. Workbook test, test report, bug list, source và ảnh release của WashGo không được coi là bằng chứng DineFlow. Không tìm thấy rubric BC1/hướng dẫn môn chính thức trong cây mẫu.

Phần mô tả prototype và kết luận ở các mục trước là ảnh chụp trạng thái **trước cập nhật lượt này**. Hiện `prototype/index.html` đã được mở rộng thành prototype tương tác M1–M5; mục 7 cần đọc cùng cập nhật dưới đây. Tất cả thao tác, role và dữ liệu vẫn mô phỏng cục bộ; chưa xác minh browser và chưa chạy backend/AI.

### File đã thêm/sửa trong lượt cập nhật

| File | Nội dung | Thành viên liên quan |
|---|---|---|
| `docs/01_PhanTich/quy-trinh-AS-IS-TO-BE.md` | Mermaid AS-IS/TO-BE và vấn đề DineFlow theo dữ kiện đề bài | TV2, cả nhóm |
| `docs/01_PhanTich/requirements.md` | REQ-01..10 dùng chung, NFR thiết kế và trace | TV2, TV1–TV5 |
| `docs/01_PhanTich/business-rules.md` | BR-01..19 tập trung; tách xung đột mã M1/M5, ghi rule cần xác nhận | TV2, TV1–TV5 |
| `docs/01_PhanTich/user-stories.md` | 13 user story cho M1–M5, AC kiểm tra được | TV1–TV5 |
| `docs/00_QuanLy/truy-vet.md` | REQ→US→screen→BR→design, trạng thái BC1 | TV1–TV5 |
| `docs/02_ThietKe/prototype.md` | Design system chung, màn hình, luồng demo, giới hạn | TV3, TV1/2/4/5 |
| `prototype/index.html` | Thêm UI mô phỏng M1/M2/M3/M4 và nối luồng với M5 hiện hữu | TV1–TV5 |
| Báo cáo này | Ghi nhận nguồn mẫu mới và cập nhật kết luận | Cả nhóm |

### Trạng thái sau cập nhật

- TV1: đã có mockup đăng nhập/role/branch/table/QR ở mức local demo; chưa có xác thực/phân quyền thật, log AI cá nhân và task board vẫn chưa xác minh.
- TV2: đã có AS-IS/TO-BE, bộ REQ/BR/US chung và AC; cần xác nhận nội dung rule/code với nhóm, log cá nhân và prototype quản menu đã có.
- TV3: prototype chung có luồng gọi món và bếp ở mức demo; màn chi tiết/điều khiển đầy đủ, mobile/browser runtime còn cần kiểm tra; ảnh cũ là phụ trợ.
- TV4: prototype payment/report demo và ERD/API sẵn có; chưa chứng minh transaction/ca bằng runtime, cần chốt ca, schema và xác nhận log.
- TV5: M5 vẫn là fixture/mô phỏng; evaluation 10 case giữ `Not Run`; không có AI thật.

Mã BR M5 dùng chuẩn chung BR-14..19 trong tài liệu hiện tại; mã branch HC/TK/ST so với CN01..03, quyền M5, actor hủy và biên ca vẫn cần PM/BA xác nhận. Chưa kết luận nhóm sẵn sàng nộp.

## 11. Tra cứu file rubric được thông báo bổ sung (đã được giải quyết bằng tiêu chí dán trực tiếp)

Ngày 23/12/2026, đã tìm đúng đường dẫn tương đối người dùng cung cấp: `../MIS3032-Huong-dan.md` từ thư mục DineFlow, tức `C:/Users/admin/Downloads/WashGo-du-an-mau/MIS3032-Huong-dan.md`. File không tồn tại tại đường dẫn này. Đã tìm tên file `MIS3032-Huong-dan.md` và pattern `*MIS3032*` trong `C:/Users/admin/Downloads`; không thấy bản nào. Thư mục cha chỉ có `DineFlow/` và `WashGo/` tại thời điểm kiểm tra.

Tại thời điểm tra cứu file, **chưa thể trích tiêu chí từ file**. Sau đó người dùng đã dán đầy đủ output và rubric trong hội thoại; bảng hiện hành theo nguồn đó nằm ở mục 12–13. Không dùng đoạn tra cứu file này để phủ nhận rubric đã được cung cấp trực tiếp.

| Yêu cầu mới | Trạng thái | Bằng chứng/việc cần làm |
|---|---|---|
| Đọc yêu cầu BC1 trong hướng dẫn chính thức | Chưa thể thực hiện | File không có tại đường dẫn đã nêu hoặc trong Downloads theo pattern đã tìm; cần đặt file đúng đường dẫn hoặc cung cấp đường dẫn chính xác |
| Đọc rubric Điểm 1 và đối chiếu từng tiêu chí 5 TV | Chưa xác minh theo rubric | Các hồ sơ hiện có đã được lập bảng theo brief cũ; cần mapping từng hàng rubric khi nguồn có mặt |
| Đọc rubric Điểm 2 và đối chiếu từng tiêu chí 5 TV | Chưa xác minh theo rubric | User stories/AC, design, prototype và truy vết đã bổ sung; cần mapping/điều chỉnh theo nội dung rubric thật |
| Sửa nội dung thiếu/sai rubric | Chưa thể kết luận | Không thay đổi nghiệp vụ đã xác nhận khi chưa biết tiêu chí; tiếp tục giữ trạng thái cần xác nhận trong bảng hiện hữu |
| Chuẩn bị bằng chứng cá nhân | Còn thành viên tự xác nhận | Mỗi TV mở prototype/tài liệu mình phụ trách, xác nhận nội dung và cung cấp task card, AI log, ảnh/evidence thật theo yêu cầu chính thức |

### Trạng thái hồ sơ khi chờ tài liệu

- Có thể tiếp tục dùng bộ hồ sơ BC1 hiện tại để PM/BA/TV review nội bộ; nội dung này chưa được chứng nhận đạt rubric MIS3032.
- Không tạo ra tiêu chí/điểm số giả định, không sửa nghiệp vụ đã được nhóm xác nhận, không biến prototype mô phỏng hoặc test `Not Run` thành bằng chứng đạt.
- Khi hướng dẫn được đặt đúng vị trí, đối chiếu từng criterion theo cấu trúc: tiêu chí nguyên văn → TV phụ trách → file/màn hình evidence → trạng thái trước → sửa cần thiết/trạng thái sau → evidence thành viên cần bổ sung. Các mục không đủ bằng chứng sẽ ghi “cần thành viên xác nhận”.

## 12. Đối chiếu theo rubric BC1 do nhóm cung cấp

Trạng thái dưới đây dùng đúng tiêu chí và trọng số được người dùng dán trực tiếp trong hội thoại. Đây là đánh giá hồ sơ/artifact tại workspace, không tự chấm phần thuyết trình, trả lời vấn đáp, làm việc nhóm hoặc đúng hạn nếu thiếu evidence tương ứng. Không quy đổi trạng thái thành điểm số.

### TV1 – Nguyễn Thị Mẫn, PM/M1

| Điểm/rubric | Minh chứng hiện có | Trạng thái sau rà soát | Còn cần TV1 xác nhận/chuẩn bị |
|---|---|---|---|
| Điểm 1.1 Hiểu nghiệp vụ (3) | `hieu-bai-toan-tv1.md`, Charter, M1 scope | Đã bổ sung trang hiểu bài toán; tổn thất mô tả định tính, số liệu giả định được gắn nhãn | Xác nhận hiểu bài và mọi con số trước khi trình bày |
| Điểm 1.2 Người dùng/quy trình (3) | Charter, context, US-M1; AS-IS/TO-BE chung | Có role và trách nhiệm; process toàn nhóm ở mức thiết kế | Xác nhận actor/quyền M1 và đưa ví dụ QR branch/table nhất quán |
| Điểm 1.3 AI có kiểm chứng (2) | `AI_Usage_Log_Man.md` | Còn thiếu: file là template trống, không phải log | Ghi prompt, kết quả, kiểm tra/sửa và evidence đúng hoạt động thật |
| Điểm 1.4 Trình bày/vấn đáp (2) | Dàn ý 5 phút TV1, câu hỏi đáp nhóm | Chưa thể đánh giá nội dung nói thực tế | Tự tập đủ 30+90+150+30 giây; chuẩn bị trả lời câu hỏi và evidence |
| Điểm 2.1 Tài liệu vai trò (3) | Charter, plan 6 tuần, team roles, decision log, meeting minutes | Hồ sơ có; charter có mục tiêu đo được nhưng các baseline/targets phần lớn giả định; plan giao việc theo owner | Xác nhận task board/card có tên/hạn; bổ sung link/evidence thật. Mockup M1 đã được thêm vào prototype chung |
| Điểm 2.2 User Stories (2) | 3 story M1 trong `user-stories.md`, 10 AC Given/When/Then | Đã có đủ 2–4 story và AC thiết kế | TV1 kiểm tra vai trò/quyền và nghiệp vụ đã được nhóm xác nhận |
| Điểm 2.3 Mockup (2) | Prototype tab M1: login success/error, role/branch/table/QR | Đã có thao tác local và nhánh lỗi; chưa browser-tested, role không phải auth thật | Tự mở Chrome/Edge và chụp evidence prototype BC1 thật nếu rubric yêu cầu |
| Điểm 2.4 Traceability (1) | REQ-01/02/10, US-M1, M1-01/02, BR-01..05; `truy-vet.md` | Đã chuẩn hóa và có trace | Xác nhận mã branch canonical HC/TK/ST hay CN01..03 |
| Điểm 2.5 Làm việc nhóm (1) | Biên bản lưu trong repo nêu phân công; không có task board | Chưa đủ bằng chứng thẻ cá nhân | TV1 cung cấp link/card có tên, deadline; PM xác minh xuất hiện trong biên bản đúng thực tế |
| Điểm 2.6 Đúng hạn/cấu trúc (1) | Cây repo có docs/00..07; deadline 24/12/2026 23:59 | Cấu trúc repo đủ; chưa xác minh Drive; chưa kết luận đúng hạn | TV1 kiểm tra bản Drive và lưu evidence thời điểm nộp; không tự chấm đúng hạn |

### TV2 – Trần Hoài Nam, BA/M2

| Điểm/rubric | Minh chứng hiện có | Trạng thái sau rà soát | Còn cần TV2 xác nhận/chuẩn bị |
|---|---|---|---|
| Điểm 1.1 Hiểu nghiệp vụ (3) | `hieu-bai-toan-tv2.md`, nghiên cứu bài toán, Charter | Đã bổ sung trang theo dữ kiện; tổn thất thời gian/chi phí chưa có số khảo sát thật | Xác nhận nội dung và chỉ dùng số giả định đúng nhãn |
| Điểm 1.2 Người dùng/quy trình (3) | AS-IS/TO-BE Mermaid, user personas trong Charter, M2 stories | Đã có quy trình, vai trò và ví dụ M2 | TV2 xác nhận AS-IS là mô tả theo đề/bài tập, không phải quan sát thực địa |
| Điểm 1.3 AI có kiểm chứng (2) | `AI_Usage_Log_Nam.md` | Còn thiếu: template trống | Tự điền prompt/kết quả/kiểm tra/sửa/evidence thật |
| Điểm 1.4 Trình bày/vấn đáp (2) | Dàn ý 5 phút TV2 | Chưa thể đánh giá thực tế | Tập đúng khung 5 phút; chuẩn bị giải thích nguồn dữ kiện và quyết định BA |
| Điểm 2.1 Tài liệu vai trò (3) | AS-IS/TO-BE, requirements, business rules, stories; REQ-01..10/BR-01..19 chung | Có bộ phân tích cụ thể và Mermaid; BR-07, 09–11, 13 được gắn cờ đề xuất/chưa chốt | TV2/PM rà mã và quyết định nghiệp vụ; không coi đề xuất là xác nhận |
| Điểm 2.2 User Stories (2) | 2 story M2, 7 AC Given/When/Then | Đủ số lượng/AC | TV2 xác nhận điều kiện snapshot giá và scope cập nhật menu |
| Điểm 2.3 Mockup (2) | Prototype tab M2: listing, trạng thái còn/hết, thêm món, validate lỗi | Đã có thao tác local/error; chưa kiểm tra browser | Tự chạy browser, xác nhận fixture và lưu ảnh nếu cần |
| Điểm 2.4 Traceability (1) | REQ-03, US-M2, M2-01, BR-06/07, truy-vet | Đã nối mã trong tài liệu chung | Rà tài liệu legacy để tránh mã/nội dung cũ khác baseline |
| Điểm 2.5 Làm việc nhóm (1) | Biên bản phân công TV2; chưa thấy task card | Chưa đủ bằng chứng card | TV2 cung cấp card có tên/hạn và xác nhận biên bản |
| Điểm 2.6 Đúng hạn/cấu trúc (1) | docs/00..07 hiện diện trong repo | Repo có cấu trúc; Drive/time chưa xác minh | Xác nhận snapshot nộp Drive trước 23:59 24/12; không tự chấm |

### TV3 – Tôn Thất Nhật Tân, UI/UX + Frontend/M3

| Điểm/rubric | Minh chứng hiện có | Trạng thái sau rà soát | Còn cần TV3 xác nhận/chuẩn bị |
|---|---|---|---|
| Điểm 1.1 Hiểu nghiệp vụ (3) | `hieu-bai-toan-tv3.md`, M3 FS/design | Đã bổ sung trang hiểu bài, mô tả luồng khách/bếp và giới hạn dữ kiện | Xác nhận lời giải thích thuộc hiểu biết/đóng góp cá nhân |
| Điểm 1.2 Người dùng/quy trình (3) | US-M3, Charter, Mermaid chung | Có actor khách/bếp và luồng order; role phục vụ/hủy còn cần chốt | Nêu ví dụ order rõ món/số lượng/ghi chú và không giả làm khảo sát thật |
| Điểm 1.3 AI có kiểm chứng (2) | `AI_Usage_Log_Tan.md` | Có dòng placeholder, chưa phải evidence hoàn chỉnh | TV3 thay bằng prompt/result/check/fix thực tế; đính evidence nếu có |
| Điểm 1.4 Trình bày/vấn đáp (2) | Dàn ý 5 phút TV3 | Chưa thể đánh giá trình bày thực tế | Tập thao tác prototype trong 150 giây và trả lời về responsive/state |
| Điểm 2.1 Tài liệu vai trò (3) | Design System, prototype spec, M3 FS/ảnh | Có Design System và prototype M3 mô tả; đã bổ sung bảng/form vào Design System | Xác nhận ảnh cũ đúng artifact/version; không dùng ảnh thay thao tác prototype |
| Điểm 2.2 User Stories (2) | 4 story chi tiết M3, 18 AC Given/When/Then trong `User_Stories_M3.md` | Đủ số lượng/AC sau khi mở rộng và chuẩn hóa | Xác nhận luồng status/hủy với TV1/BA; idempotency còn đề xuất |
| Điểm 2.3 Mockup (2) | Prototype tab M3: add, empty, order success, bếp update; lỗi validation có ở giỏ rỗng | Luồng bấm được trong mã; browser/render chưa xác minh | TV3 mở thật trên mobile/tablet viewport và chuẩn bị evidence |
| Điểm 2.4 Traceability (1) | REQ-04/05, US-M3, M3-01/02, BR-08..11 | Trace đã có; M3 FS còn dùng enum tiếng Anh khác context | TV3/BA chốt enum canonical và đồng bộ FS trước nộp |
| Điểm 2.5 Làm việc nhóm (1) | Biên bản giao M3; chưa có task-card evidence | Chưa đủ bằng chứng card | TV3 cung cấp card có owner/due date và biên bản liên quan |
| Điểm 2.6 Đúng hạn/cấu trúc (1) | docs/00..07 trong repo | Cấu trúc repo có; Drive/deadline chưa xác minh | TV3 kiểm tra bản Drive và evidence nộp |

### TV4 – Phan Quế Trâm, Backend + DevOps/M4

| Điểm/rubric | Minh chứng hiện có | Trạng thái sau rà soát | Còn cần TV4 xác nhận/chuẩn bị |
|---|---|---|---|
| Điểm 1.1 Hiểu nghiệp vụ (3) | `hieu-bai-toan-tv4.md`, M4 docs | Đã bổ sung trang về payment/report; số liệu tổn thất không giả là thực tế | Xác nhận giải thích mục tiêu và ranh giới M4 |
| Điểm 1.2 Người dùng/quy trình (3) | US-M4, API/ERD và flow chung | Thu ngân/quản lý/chủ chuỗi và luồng payment/report có mô tả | Chốt giờ ca, timezone, role và trường hợp ngoài ca |
| Điểm 1.3 AI có kiểm chứng (2) | `AI_Usage_Log_Tram.md` | Chủ yếu là dòng/kế hoạch placeholder; không chứng minh hoạt động thực tế | TV4 thay bằng prompt/result/check/fix thực tế, không dùng kế hoạch tương lai làm log |
| Điểm 1.4 Trình bày/vấn đáp (2) | Dàn ý 5 phút TV4 | Chưa thể đánh giá trình bày thực tế | Tập giải thích ERD/API và thao tác mô phỏng 150 giây |
| Điểm 2.1 Tài liệu vai trò (3) | ERD, API, kiến trúc, M4 FS | ERD và API có; API gồm method/route và chi tiết input/output; FS giữ nguyên BC2 design | Xác nhận schema dùng chung và sửa typo vai trò trong ERD nếu cần; repo có remote nhưng không thấy khung app/package trong workspace |
| Điểm 2.2 User Stories (2) | 2 story M4, 8 AC Given/When/Then | Đủ số lượng/AC; khung ca được tách thành decision cần xác nhận | TV4 xác nhận phương thức/ca và không mở rộng sang implement |
| Điểm 2.3 Mockup (2) | Prototype tab M4: chuyển khoản thiếu mã lỗi, payment demo, báo cáo demo | Có thao tác và lỗi local; chưa browser-tested, không có backend | TV4 tự kiểm tra browser và chuẩn bị evidence giao diện |
| Điểm 2.4 Traceability (1) | REQ-06/07, US-M4, M4-01/02, BR-12/13 | Đã có trace | Rà nhất quán enum/payment fields với ERD/API và M1/M3 |
| Điểm 2.5 Làm việc nhóm (1) | Biên bản phân công TV4; git remote `origin` cấu hình | Có evidence phân công trong biên bản; task card chưa thấy | TV4/PM cung cấp task card và link GitHub/project scaffold phù hợp |
| Điểm 2.6 Đúng hạn/cấu trúc (1) | docs/00..07 tồn tại; `origin` cấu hình | Cấu trúc repo có; Drive và thời điểm nộp chưa xác minh | Xác nhận bản Drive và evidence hạn nộp |

### TV5 – Trần Anh Trí, QA + AI/M5

| Điểm/rubric | Minh chứng hiện có | Trạng thái sau rà soát | Còn cần TV5 xác nhận/chuẩn bị |
|---|---|---|---|
| Điểm 1.1 Hiểu nghiệp vụ (3) | `hieu-bai-toan-tv5.md`, nghiên cứu, M5 FS | Đã có trang hiểu bài; mô tả không coi review fixture là dữ liệu thật | Xác nhận cá nhân và ví dụ minh họa |
| Điểm 1.2 Người dùng/quy trình (3) | US-M5, requirements, FS | Có khách/quản lý, flow input/filter/output/provenance | Chốt quyền review scope và taxonomy nếu nhóm đã quyết định |
| Điểm 1.3 AI có kiểm chứng (2) | `AI_Usage_Log_Tri.md`, 10 AI case | Có log ghi hoạt động hỗ trợ, nhiều xác nhận còn chờ; AI evaluation Not Run | TV5 tự xác nhận log, prompt, kết quả và cách sửa; không gọi 10 case là đã chạy |
| Điểm 1.4 Trình bày/vấn đáp (2) | Dàn ý 5 phút TV5 | Chưa thể chấm phần trình bày thực tế | Tập thao tác M5 và nói rõ fixture/Not Run trong 5 phút |
| Điểm 2.1 Tài liệu vai trò (3) | Test Plan, M5 design, prompt/schema/output mẫu, 10 tình huống | Có Test Plan, AI design, 10 case; vẫn là thiết kế BC1, không phải evaluation result | Xác nhận môi trường/threshold là đề xuất nếu chưa được chốt; giữ result Not Run |
| Điểm 2.2 User Stories (2) | 2 story M5, 9 AC Given/When/Then | Đủ số lượng/AC sau chuẩn hóa mã REQ/BR | Rà tài liệu legacy còn mapping REQ cũ; thống nhất REQ-08 review, REQ-09 recommendation |
| Điểm 2.3 Mockup (2) | Prototype tab M5: suggestion, empty/no match, allergy warning, review filter/empty | Có thao tác và trạng thái; local fixture, không gọi AI; browser chưa thử | Tự mở browser và lưu evidence prototype nếu rubric yêu cầu |
| Điểm 2.4 Traceability (1) | REQ-08/09, US-M5-01/02, M5-01/02, BR-14..19 và AI-01..10 | Tài liệu mới đã chuẩn hóa; kiểm tra legacy mapping còn cần làm | TV5 rà eval fixture/AI-08 và link cũ trong checklist/đối chiếu |
| Điểm 2.5 Làm việc nhóm (1) | Biên bản giao M5; không thấy task card | Chưa đủ bằng chứng card | Cung cấp card có tên/hạn và biên bản/evidence thực |
| Điểm 2.6 Đúng hạn/cấu trúc (1) | docs/00..07 tồn tại | Repo có cấu trúc; Drive/time chưa xác minh | Xác nhận bản nộp Drive và timestamp |

### Kết luận rubric và điều kiện còn mở

- Hồ sơ BC1 đã có cấu trúc Git `docs/00_QuanLy` đến `docs/07_BaoCao`; chưa kiểm tra bản chuẩn bị nộp Drive.
- Có dàn ý 5 phút cho cả năm thành viên, nhưng không thể tự chấm delivery/vấn đáp.
- Chưa có task board/card trong workspace; biên bản phân công không thay thế evidence thẻ có owner và hạn.
- TV1/TV2 log AI trống; TV3/TV4 log có placeholder/kế hoạch; TV5 có log nhưng cần chủ log xác nhận. Vì vậy tiêu chí AI dùng có kiểm chứng chưa thể coi đạt cho cả nhóm.
- TV4: remote GitHub được cấu hình trong repo, nhưng workspace không có package/code scaffold; cần TV4 xác nhận link repo và phần khung dự án BC1 (không tạo backend/DB ở lượt này).
- Không chấm điểm số tổng hoặc khẳng định đủ điểm khi các tiêu chí trình bày, làm việc nhóm, deadline và evidence cá nhân chưa kiểm chứng.

## 13. Cập nhật theo rubric BC1 được cung cấp trực tiếp

Người dùng đã cung cấp đầy đủ output bắt buộc, rubric Điểm 1/2, cấu trúc hồ sơ và dàn ý 5 phút trong hội thoại. Bảng mục 12 là đối chiếu theo nguồn trực tiếp này; không còn phụ thuộc vào file `MIS3032-Huong-dan.md`.

### File bổ sung/chỉnh sửa ở lượt này

| File | Thay đổi | Liên quan |
|---|---|---|
| `docs/07_BaoCao/hieu-bai-toan-tv1.md` đến `hieu-bai-toan-tv5.md` | Thêm trang hiểu bài toán riêng theo module, dùng dữ kiện và nhãn giả định hiện có | TV1–TV5 |
| `docs/06_AI_Log/AI_Usage_Log_Man.md`, `AI_Usage_Log_Nam.md` | Thêm template trống vì chưa có log; không ghi lịch sử giả | TV1, TV2 |
| `docs/06_AI_Log/README.md` | Liệt kê trạng thái log của cả 5 TV, phân biệt template và evidence | TV1–TV5 |
| `docs/01_PhanTich/user-stories.md` | Bổ sung When cho AC còn thiếu; bỏ câu cần xác nhận ra khỏi dạng AC | TV1, TV2, TV4, TV5 |
| `docs/01_PhanTich/User_Stories_M3.md` | Chuẩn hóa 4 story M3 với AC Given/When/Then và mã US/REQ | TV3 |
| `docs/03_FS/FS_M3.md`, `docs/01_PhanTich/business-rules.md` | Đồng bộ state order/item theo project-context; ghi rõ decision cần xác nhận | TV3, TV2, TV1 |
| `docs/02_ThietKe/Design_System_v1_DineFlow_M3.md` | Bổ sung quy tắc bảng dữ liệu và biểu mẫu theo rubric UI | TV3 |
| `docs/07_BaoCao/nghien-cuu-bai-toan.md` | Cập nhật trace M5 sang REQ-08/09 và BR-14..19 | TV5 |
| Báo cáo này | Thêm bảng riêng từng TV cho tất cả tiêu chí rubric Điểm 1/2 | TV1–TV5 |

### Kiểm tra theo output bắt buộc

| Output | Trạng thái hồ sơ | Bằng chứng/giới hạn |
|---|---|---|
| TV1 Charter, mục tiêu đo được, scope, users, risks | Có | Charter có đủ mục; số baseline/đích ghi là giả định, chưa có khảo sát |
| TV1 kế hoạch 6 tuần và công việc/owner | Có kế hoạch/owner; task card thiếu | `ke-hoach.md` ghi trách nhiệm/hạn; chưa có GitHub Projects/Trello evidence |
| TV1 2–4 story, AC, M1 mockup | Có thiết kế | 3 story, AC GWT; mockup M1 local trong prototype; chưa browser-tested |
| TV2 AS-IS/TO-BE Mermaid, REQ/BR, stories, M2 mockup | Có thiết kế | AS-IS/TO-BE mới có Mermaid; 2 story M2 và mockup M2 local |
| TV3 prototype, design system màu/font/button/form/table, stories/M3 | Có thiết kế/prototype | 4 story M3 trong file riêng; Design System có form/table; cần TV3 kiểm tra browser và evidence |
| TV4 ERD/API method/path/input/output, repo scaffold, stories/M4 | Phần lớn có; scaffold cần xác nhận | ERD/API đầy đủ design; `origin` remote có; workspace không có app package/source scaffold |
| TV5 Test Plan, AI design, 2–4 story, M5 mockup, 10 AI cases | Có design; test không chạy | `test-plan.md`, FS M5, AI eval set 10 case `Not Run`; không gọi AI thật |
| Mỗi TV có trang hiểu bài toán và AI Log v1 | Trang hiểu bài đã thêm; log evidence không đồng đều | TV1/TV2 log template trống; TV3/TV4 placeholder; TV5 log cần xác nhận. Chỉ chủ log được xác nhận/sửa |
| Đúng cấu trúc 00–07 trong Drive | Repo có docs/00–07; Drive chưa kiểm | Không có quyền/evidence snapshot Drive trong workspace |

### Kiểm tra định dạng AC

Danh sách canonical `user-stories.md` và chi tiết `User_Stories_M3.md` đã được rà để AC có Given/When/Then và mỗi module nằm trong mức 2–4 story: M1=3, M2=2, M3=4, M4=2, M5=2. Mọi dòng AC là tiêu chí thiết kế; chưa phải kết quả kiểm thử. Các rule được đánh dấu đề xuất/chờ xác nhận vẫn không coi là nghiệp vụ đã duyệt.

Đã chạy `node --check` trên JavaScript nội tuyến trong `prototype/index.html` (thành công), parse `ai-eval-set.json` (hợp lệ, có 10 cases) và kiểm tra hình thức GWT cho 52 dòng AC (đều có Given/When/Then). Chưa mở browser để xác minh thao tác/render; chưa chạy backend, AI hoặc test sản phẩm.
