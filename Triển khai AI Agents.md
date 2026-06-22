## **KẾ HOẠCH TRIỂN KHAI AI AGENT CHO CODEBASE/NEW PRODUCT** 

Tối ưu chi phí token, hỗ trợ BA/SA/Test/Dev/DevOps, hoàn thiện MVP và Production 

Phiên bản tài liệu: 1.1 Author:TuânN (TÀI LIỆU LƯU HÀNH NỘI BỘ) 

**Vai trò tư vấn: Senior Developer · Solution Architect · BA · Tester · DevOps · Project Planner** 

Kế hoạch triển khai AI Agent cho Codebase lớn 

## **Mục lục nội dung** 

1. Nguyên tắc cốt lõi 

2. Kiến trúc tổng thể nên áp dụng 

3. Bộ công cụ khuyến nghị 

4. Cấu trúc thư mục nên tạo trong repo 

5. Thiết kế các Agent cần có 

6. Chiến lược tối ưu token 

7. MCP nên cài cho dự án 

8. Quy trình triển khai theo giai đoạn 

9. Ma trận Agent × Deliverable 

10. Cơ chế kiểm soát chi phí/token 

11. Prompt contract chuẩn cho mọi Agent 

12. Quy trình tạo tài liệu hướng dẫn sử dụng 

13. Chính sách an toàn khi dùng Agent 

14. Lộ trình triển khai thực tế 1 tuần 

15. Bộ KPI để biết triển khai có hiệu quả không 

16. Stack khuyến nghị 

17. Kết luận triển khai 

18. Nguồn tham khảo 

Kế hoạch triển khai AI Agent cho Codebase lớn 

## **1. Nguyên tắc cốt lõi** 

Với codebase lớn, sai lầm tốn token nhất là để AI tự “đi mò” bằng grep, read, cat, mở nhiều file lặp đi lặp lại. Thay vào đó, nên tổ chức theo mô hình: 

## **Codebase > Index/Graph > Context chọn lọc > Agent chuyên trách > Review bằng người > PR nhỏ > Test tự động > Release** 

Các công cụ như CodeGraph đi đúng hướng này: tạo knowledge graph cục bộ từ symbol, call graph, cấu trúc code để agent truy vấn thay vì đọc toàn repo. Số liệu giảm token/tool-call do từng repo công bố chỉ nên dùng tham khảo và phải đo lại trên repo thực tế của dự án. 

## **2. Kiến trúc tổng thể nên áp dụng** 

**==> picture [450 x 482] intentionally omitted <==**

**----- Start of picture text -----**<br>
┌─────────────────────────────────────────────────────────────┐<br>│                    AI Working Layer                         │<br>│   Cursor / Claude Code / Codex CLI / Continue / Aider          │<br>└─────────────────────── ─────────────────────────────────────┘<br>┬<br>                        │<br>▼<br>┌─────────────────────────────────────────────────────────────┐<br>│                     MCP Tool Layer                          │<br>│   CodeGraph MCP  | Serena MCP | Context7 | Git | DB readonly  │<br>│  Browser/Playwright | CI/CD | Issue tracker | Docs          │<br>└─────────────────────── ─────────────────────────────────────┘<br>┬<br>                        │<br>▼<br>┌─────────────────────────────────────────────────────────────┐<br>│                Local Context & Knowledge Layer              │<br>│  .codegraph/ | repo summaries | module maps | API inventory │<br>│  use case catalog | test matrix | ADR | runbook             │<br>└─────────────────────── ─────────────────────────────────────┘<br>┬<br>                        │<br>▼<br>┌─────────────────────────────────────────────────────────────┐<br>│                   Model Routing Layer                       │<br>│  LiteLLM Gateway: budget, log, fallback, provider routing    │<br>│  Ollama/local model: tóm tắt, phân loại, sinh checklist      │<br>│  Cloud model mạnh: SA, refactor khó, security review         │<br>└─────────────────────────────────────────────────────────────┘<br>**----- End of picture text -----**<br>


Kế hoạch triển khai AI Agent cho Codebase lớn 

MCP nên được coi là “cổng kết nối chuẩn” để AI truy cập tool, code, database, tài liệu và workflow thay vì phải tích hợp riêng từng công cụ. 

## **3. Bộ công cụ khuyến nghị** 

|Nhóm|Công cụ|Vai trò trong dự án|
|---|---|---|
|Code graph|<br>CodeGraph|<br>Tạo knowledge graph cục bộ, hỏi luồng xử lý,<br>callers/callees, impact analysis, tìm test bị ảnh<br>hưởng. Rất phù hợp cho codebase lớn.|
|Code visualization|Understand<br>Anything|Tạo interactive knowledge graph để BA/SA/PM/Dev<br>mới vào dự án hiểu module, file, function, class,<br>dependency.|
|Semantic code agent|Serena MCP|Semantic code retrieval/edit/refactor/debug ở mức<br>symbol, giống khả năng IDE/LSP, phù hợp khi cần<br>sửa code chính xác.|
|Token proxy|RTK|Proxy CLI nhằm giảm token ở các command dev<br>thường gặp; nên thử nghiệm A/B trước khi đưa vào<br>workflow chính.|
|Docs version|Context7 MCP|Lấy docs đúng phiên bản thư viện/framework, giảm<br>lỗi hallucinated API/outdated API.|
|und articles|LiteLLM|Gateway gọi nhiều provider qua một interface, hỗ<br>trợ routing, logging, spend tracking, fallback.|
|Local LLM|Ollama|<br>Chạy model local, REST API, có thể kết nối với<br>agent/coding tools; dùng cho task rẻ như tóm tắt<br>module, phân loại file, sinhchecklist.|
|PR checks|Continue.dev|Chạy AI checks theo PR, mỗi check là file<br>markdown trong repo; phù hợp để chuẩn hóa<br>review BA/Test/Security/Style.|



## **4. Cấu trúc thư mục nên tạo trong repo** 

Nên tạo một vùng làm việc chuẩn cho AI, commit các tài liệu ổn định, không commit index nặng như .codegraph/. 

project-root/ 

│ 

- ├── AGENTS.md 

- ├── AI_RULES.md 

├── .ai/ 

- │   ├── 00_project_brief.md 

- │   ├── 01_repo_inventory.md 

- │   ├── 02_architecture_map.md 

- │   ├── 03_module_summaries/ 

- │   ├── 04_api_inventory/ 

- │   ├── 05_database/ 

- │   ├── 06_use_cases/ 

- │   ├── 07_test_matrix/ 

- │   ├── 08_mvp_gap_analysis/ 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- │   ├── 09_production_readiness/ │   ├── prompts/ 

- │   │   ├── ba_agent.md 

- │   │   ├── sa_agent.md 

│   │   ├── tester_agent.md │   │   ├── dev_agent.md │   │   ├── devops_agent.md │   │   └── reviewer_agent.md │   └── outputs/ │ ├── docs/ 

│   ├── BA/ │   ├── SA/ │   ├── TEST/ │   ├── USER_GUIDE/ │   ├── DEVOPS/ │   └── ADR/ │ 

├── .codegraph/          # local only, add vào .gitignore 

├── repomix-output.xml   # chỉ tạo khi cần snapshot, thường không commit 

- └── .continue/ 

└── checks/ 

AGENTS.md là file quan trọng nhất. Nó quy định AI được làm gì, không được làm gì, phải đọc tài liệu nào trước, format output ra sao, tiêu chuẩn PR thế nào. 

## **Ví dụ nội dung chính của AGENTS.md** 

# Agent Operating Rules 

## Context rules 

1. Không đọc toàn bộ repo nếu chưa cần. 

2. Luôn dùng CodeGraph/Serena để tìm symbol, flow, callers/callees trước khi mở file. 

3. Khi sửa code, chỉ đọc file liên quan trực tiếp và file test liên quan. 

4. Mọi đề xuất thay đổi phải nêu rõ: 

- Files affected 

- Reason 

- Risk 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Tests required 

- Rollback plan 

## ## Output rules 

- BA output: Use case, actor, precondition, main flow, alternative flow, business rules. 

- SA output: component, sequence, data flow, API, DB impact, NFR. 

- Tester output: test scenario, test data, expected result, priority, automation candidate. 

- Dev output: small PR plan, patch summary, test command. 

- DevOps output: env, build, deploy, monitoring, backup, rollback. 

## ## Safety rules 

- Không tự ý xóa file. 

- Không commit secrets. 

- Không chạy migration production nếu chưa có human approval. 

- Không push thẳng main/master. 

## **5. Thiết kế các Agent cần có** 

## **5.1. PM/Planner Agent** 

Mục tiêu: chia việc, quản lý scope MVP/production, kiểm soát chi phí token. Đầu vào: 

- Project brief 

- Repo inventory 

- Business goal 

- Deadline 

- Current bug/feature list 

## Đầu ra: 

- Roadmap MVP 

- Roadmap production 

- Sprint backlog 

- Risk register 

- Token/cost budget by task 

- Definition of Done 

Quy tắc: 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Không cho Dev Agent sửa code khi chưa có task rõ. 

- Mỗi task phải nhỏ hơn 1–2 ngày công. 

- Mỗi PR chỉ nên xử lý 1 use case hoặc 1 nhóm lỗi liên quan. 

## **5.2. BA Agent** 

Mục tiêu: viết tài liệu phân tích nghiệp vụ từ codebase hiện có. 

Nhiệm vụ: 

1. Quét route/controller/API/menu/screen. 

2. Suy ra actor, use case, business flow. 

3. Tách rule nghiệp vụ khỏi rule kỹ thuật. 

4. Liệt kê thông tin còn thiếu cần hỏi khách hàng. 

5. Sinh tài liệu: Use Case List, Use Case Detail, Business Rule Catalog, Screen/API Mapping, Gap Questions. 

Prompt chuẩn: 

Bạn là BA Agent. Hãy phân tích module [module_name]. 

Chỉ sử dụng context được cung cấp từ CodeGraph/Serena/API inventory. 

Không suy đoán quá mức. Nếu thiếu thông tin, ghi vào mục "Open Questions". 

Output: 

1. Tổng quan module 

2. Actor 

3. Use case list 

4. Use case detail 

5. Business rules 

6. API/screen/database mapping 

7. Open questions 

## **5.3. SA Agent** 

Mục tiêu: viết tài liệu phân tích thiết kế và kiến trúc. 

Nhiệm vụ: 

1. Lập C4 Context/Container/Component. 

2. Xác định module boundary. 

3. Phân tích luồng xử lý chính. 

4. Phân tích DB/schema/entity relationship. 

5. Xác định integration points. 

6. Viết ADR cho quyết định kiến trúc. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

7. Đánh giá NFR: security, performance, scalability, maintainability. 

Output nên có: 

- Architecture Overview 

- Component Diagram 

- Sequence Diagram 

- API Design 

- Database Design 

- Security Design 

- Deployment Architecture 

- NFR Checklist 

- ADR 

Agent này nên dùng CodeGraph để hỏi kiểu: 

- Request login đi qua những class/function nào? 

- API tạo đơn hàng gọi đến service/repository nào? 

- Nếu sửa hàm calculatePrice thì ảnh hưởng đến đâu? 

CodeGraph có các nhóm tool như explore, callers, callees, impact, affected; rất phù hợp cho phân tích luồng và impact. 

## **5.4. Tester Agent** 

Mục tiêu: tạo testcase, test matrix, automation test, regression plan. 

Nhiệm vụ: 

1. Từ use case → sinh test scenario. 

2. Từ API → sinh API testcase. 

3. Từ DB constraint → sinh boundary/negative test. 

4. Từ bug history → sinh regression test. 

5. Từ changed files → xác định affected tests. 

Output testcase nên theo format: 

- Test Case ID 

- Module 

- Feature 

- Scenario 

- Preconditions 

- Test Data 

- Steps 

- Expected Result 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Priority 

- Type: Positive/Negative/Boundary/Security/UI/API 

- Automation Candidate: Yes/No 

Quy trình tiết kiệm token: 

Use case detail > test scenario summary > testcase chi tiết theo từng use case 

Không nên yêu cầu AI sinh 3.000 testcase trong một lần. Hãy chia theo module/use case, sau đó merge. 

## **5.5. Dev Agent** 

Mục tiêu: hoàn thiện MVP, sửa lỗi, refactor nhỏ, viết test. 

Quy tắc bắt buộc: 

1. Trước khi sửa: dùng CodeGraph/Serena để tìm đúng symbol. 

2. Trước khi code: viết mini implementation plan. 

3. Chỉ sửa file liên quan. 

4. Sau khi sửa: nêu test command cần chạy. 

5. Không refactor lan rộng nếu task không yêu cầu. 

Mẫu task: 

Task: Hoàn thiện chức năng đăng nhập JWT. 

Context: 

- Use case: UC-AUTH-001 

- API: POST /api/auth/login 

- Expected behavior: ... 

- Current problem: ... 

Agent steps: 

1. Tìm controller/service/repository liên quan. 

2. Xác định flow hiện tại. 

3. Đề xuất patch nhỏ. 

4. Viết/cập nhật test. 

5. Trả về diff summary. 

## **5.6. DevOps Agent** 

Mục tiêu: đưa MVP lên môi trường chạy được và production-ready. 

Nhiệm vụ: 

1. Chuẩn hóa .env.example. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

2. Dockerfile/docker-compose. 

3. CI/CD pipeline. 

4. Migration strategy. 

5. Backup/restore. 

6. Monitoring/logging. 

7. Rollback plan. 

8. Runbook vận hành. 

Tài liệu cần sinh: 

docs/DEVOPS/ 

- ├── environment_setup.md 

- ├── docker_guide.md 

- ├── ci_cd_pipeline.md 

- ├── deployment_runbook.md 

- ├── monitoring_logging.md 

- ├── backup_restore.md 

- └── rollback_plan.md 

Lý do cần Agent DevOps riêng: nhiều thất bại thực tế không nằm ở code logic mà ở setup môi trường, dependency, timeout, build/run/test. 

## **5.7. Security/Reviewer Agent** 

Mục tiêu: kiểm soát rủi ro trước khi merge. 

Checklist: 

- Secrets leak 

- SQL injection 

- XSS 

- Auth bypass 

- Broken access control 

- Sensitive data logging 

- Dependency vulnerabilities 

- Missing validation 

- Missing audit log 

- Missing rate limit 

Quy tắc: 

- Agent chỉ được comment hoặc tạo suggested diff. 

- Không tự merge. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Các thay đổi liên quan auth/payment/data deletion bắt buộc human approval. 

## **6. Chiến lược tối ưu token** 

## **6.1. Chia tầng model** 

|Loại việc|Model nên dùng|Lý do|
|---|---|---|
|Tóm tắt file/module|<br>Local model qua Ollama|Rẻ, không cần model quá mạnh|
|Phân loại route/API/use case|<br>Local hoặc model rẻ|<br>Output có cấu trúc|
|Viết testcase thô|Local/model rẻ|Có thể review lại|
|Thiết kế kiến trúc, phân tích rủi<br>ro|Model mạnh|<br>Cần reasoning tốt|
|Sửa code phức tạp|Model mạnh +<br>CodeGraph/Serena|Cần hiểu dependency|
|Review security|<br>Model mạnh|Rủi ro cao|
|Viết tài liệu user guide|Model trung bình|Chủ yếu diễn đạt|



Dùng LiteLLM làm gateway để gom logging, routing, fallback, cost tracking thay vì mỗi agent gọi API riêng. 

## **6.2. Không feed toàn repo** 

Chỉ feed theo thứ tự: 

1. Project brief 

2. Module summary 

3. Relevant API/use case 

4. Relevant symbols từ CodeGraph/Serena 

5. Relevant file snippets 

6. Git diff 

Không feed: 

- node_modules 

- dist/build 

- vendor generated files 

- lock file lớn nếu không cần 

- binary/base64 

- log dài 

- toàn bộ repo mỗi lần hỏi 

## **6.3. Sinh “module memory” trước** 

Mỗi module nên có file summary riêng: 

.ai/03_module_summaries/auth.md 

.ai/03_module_summaries/user.md 

.ai/03_module_summaries/order.md 

Kế hoạch triển khai AI Agent cho Codebase lớn 

.ai/03_module_summaries/payment.md 

.ai/03_module_summaries/report.md 

Mỗi file chỉ nên 1–3 trang, gồm: 

- Module purpose 

- Main APIs/screens 

- Main entities 

- Main services/classes 

- Business rules 

- External dependencies 

- Known risks 

- Test notes 

Sau đó, khi cần xử lý task, prompt chỉ cần đưa module_summary + symbol context + diff, không cần mở lại toàn bộ code. 

## **6.4. Dùng graph trước, file sau** 

Quy tắc cho agent: 

Step 1: codegraph_search / serena find_symbol 

Step 2: codegraph_explore để hiểu flow 

Step 3: codegraph_impact trước khi sửa 

Step 4: chỉ mở file cần thiết 

Step 5: sau sửa, dùng codegraph affected để chọn test liên quan 

Cách này phù hợp với repository-level code understanding: dùng cấu trúc repo/call graph/dependency graph để lấy phần liên quan thay vì context thô toàn bộ repo. 

## **6.5. Dùng RTK ở tầng command/output** 

RTK phù hợp khi agent chạy command tạo output dài như: 

ls -R 

tree 

grep 

npm test 

pytest 

mvn test 

docker logs 

kubectl logs 

Kế hoạch triển khai AI Agent cho Codebase lớn 

Tuy nhiên, vì claim giảm token là từ chính repo RTK, nên hãy đo lại: 

Baseline: 

- Token/task khi không dùng RTK 

- Token/task khi dùng RTK 

- Thời gian/task 

- Tỷ lệ agent hiểu sai do output bị nén 

Chỉ đưa vào workflow chính khi giảm token nhưng không làm mất thông tin quan trọng. 

## **7. MCP nên cài cho dự án** 

## **Nhóm bắt buộc** 

1. CodeGraph MCP 

- Hỏi luồng code 

- Impact analysis 

- Affected tests 

## 2. Serena MCP 

- Tìm/sửa symbol 

- Refactor mức function/class 

- Semantic code navigation 

3. Git MCP hoặc Git CLI kiểm soát 

- diff 

- branch 

- commit history 

- blame khi cần 

4. Filesystem MCP giới hạn trong repo 

- Chỉ cho phép read/write trong project root 

- Không cho phép truy cập toàn máy 

## 5. Context7 MCP 

- Lấy docs đúng phiên bản framework/thư viện 

## 6. Database MCP readonly 

- Chỉ dùng account read-only 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Chỉ kết nối dev/staging 

- Không cho AI quyền write production 

## **Nhóm nên có sau khi ổn định** 

7. Playwright/Browser MCP 

- Test UI 

- Chụp lỗi màn hình 

- Sinh user guide từ thao tác thật 

## 8. GitHub/GitLab MCP 

- Đọc issue 

- Tạo PR 

- Review PR 

- Không auto-merge 

## 9. CI/CD MCP 

- Đọc trạng thái build 

- Đọc log lỗi 

- Không tự deploy production 

## 10. Monitoring MCP 

- Đọc log, metrics, alert 

- Sinh incident report 

MCP rất mạnh nhưng phải cấu hình an toàn: giới hạn quyền, chỉ cho truy cập đúng tài nguyên cần thiết, không cấp quyền ghi production hoặc quyền shell tự do có chứa credentials. 

## **8. Quy trình triển khai theo giai đoạn** 

## **Giai đoạn 0 — Chuẩn hóa repo trước khi dùng AI** 

Mục tiêu: AI không bị rối. 

Việc cần làm: 

1. Đảm bảo repo build được local. 

2. Có README chạy dự án. 

3. Có .env.example. 

4. Có seed/test data cơ bản. 

5. Có lệnh test rõ ràng. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

6. Có branch strategy. 

7. Có coding convention. 

8. Có folder docs. 

Output: 

README chuẩn 

.env.example local_setup.md test_command.md branch_policy.md 

## **Giai đoạn 1 — Tạo bản đồ codebase** 

Mục tiêu: AI hiểu repo trước khi sinh tài liệu/sửa code. 

Việc cần làm: 

1. Cài CodeGraph. 

2. Index repo. 

3. Cài Understand Anything để xem graph trực quan. 

4. Chạy Repomix một lần nếu cần snapshot. 

5. Sinh repo inventory. 

6. Sinh module summaries. 

Output: 

.ai/01_repo_inventory.md 

.ai/02_architecture_map.md 

.ai/03_module_summaries/*.md 

.ai/04_api_inventory/*.md 

.ai/05_database/schema_summary.md 

## **Giai đoạn 2 — Sinh tài liệu BA/SA nền** 

Mục tiêu: từ code hiện có → tài liệu có cấu trúc. 

Việc cần làm: 

1. API inventory 

2. Screen/menu inventory 

3. Entity/DB inventory 

4. Use case list 

5. Use case detail 

6. Business rule catalog 

7. Architecture overview 

Kế hoạch triển khai AI Agent cho Codebase lớn 

8. Sequence diagram cho flow chính 

9. Data flow 

10. NFR checklist 

## **Giai đoạn 3 — Test baseline** 

Mục tiêu: trước khi sửa MVP phải biết hiện tại đang ổn/lỗi gì. 

Việc cần làm: 

1. Chạy toàn bộ test hiện có. 

2. Nếu chưa có test, tạo smoke test. 

3. Sinh test matrix từ use case. 

4. Ưu tiên test cho login/auth, CRUD chính, payment/order/report nếu có, permission, import/export, API lỗi dữ liệu. 

5. Tạo regression checklist. 

Output: 

docs/TEST/test_strategy.md 

docs/TEST/testcase_matrix.xlsx hoặc .md 

docs/TEST/api_test_cases.md 

docs/TEST/regression_checklist.md 

## **Giai đoạn 4 — Hoàn thiện MVP** 

Mục tiêu: có bản chạy được, demo được, đủ flow chính. 

Việc cần làm: 

1. PM Agent tạo task nhỏ. 

2. BA Agent xác nhận expected behavior. 

3. SA Agent kiểm tra impact. 

4. Dev Agent sửa code. 

5. Tester Agent sinh/chạy test. 

6. Reviewer Agent review. 

7. Human approve. 

8. Merge PR. 

## **Giai đoạn 5 — Production hardening** 

Mục tiêu: từ “chạy được” thành “vận hành được”. 

Definition of Done cho MVP: 

- Chạy được local/staging. 

- Flow chính không lỗi. 

- Có tài khoản demo/test data. 

- Có tài liệu hướng dẫn sử dụng bản MVP. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Có smoke test. 

- Có API collection nếu là web/API. 

- Có file hướng dẫn deploy staging. 

- Có danh sách known issues. 

Checklist production: 

Security: 

- Auth/permission rõ 

- Không hard-code secrets 

- Validate input 

- Rate limit API nhạy cảm 

- Log không chứa password/token 

- Dependency scan 

Performance: 

- Index DB cần thiết 

- Pagination 

- Cache nếu cần 

- Kiểm tra API chậm 

Reliability: 

- Health check 

- Retry policy 

- Timeout 

- Backup/restore 

- Rollback plan 

Observability: 

- Structured log 

- Error tracking 

- Metrics 

- Alert 

DevOps: 

- Dockerfile/docker-compose 

- CI/CD 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Migration script 

- Staging/prod config tách riêng 

Output production: 

docs/PRODUCTION/production_readiness_checklist.md 

docs/DEVOPS/deployment_runbook.md 

docs/DEVOPS/rollback_plan.md 

docs/SECURITY/security_review.md 

## **9. Ma trận Agent × Deliverable** 

|Deliverable|PM|BA|SA|Dev|Tester|DevOps|Reviewer|
|---|---|---|---|---|---|---|---|
|Project roadmap|Chính|Phụ|Phụ|||||
|<br>Use case||<br>Chính|<br>Phụ||Phụ|||
|Business rules||Chính|Phụ||Phụ|||
|Architecture docs||Phụ|Chính|Phụ||Phụ|Review|
|API inventory||Phụ|Chính|Phụ|Phụ|||
|<br>Testcase||Phụ||Phụ|Chính||Review|
|MVPcoding|||Phụ|Chính|Phụ||Review|
|CI/CD|||Phụ|Phụ||Chính|Review|
|Production checklist|Phụ||Chính|Phụ|Phụ|Chính|Chính|
|<br>User guide|<br>Phụ|Chính|||<br>Phụ||Review|



## **10. Cơ chế kiểm soát chi phí/token** 

## **10.1. Token budget theo task** 

|Task type|Token budget gợi ý|Cách giảm|
|---|---|---|
|Hỏi nhanh về function|5k–15k|CodeGraph/Serena trước|
|Phân tích 1 module|20k–60k|<br>Module summary + relevant APIs|
|Sinh use case 1 module|20k–50k|Không đưa source code, chỉ đưa<br>API/screen summary|
|Sinh testcase 1 use case|10k–30k|<br>Dùng template cố định|
|Sửa bug nhỏ|20k–80k|Chỉ diff + files liên quan|
|<br>Refactor lớn|100k+|<br>Chia PR nhỏ|
|Reviewproduction|100k+|Checklist+ module summaries|



## **10.2. Token ledger** 

Tạo file: 

.ai/token_ledger.md 

Ghi: 

- Ngày 

- Agent 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Task 

- Model 

- Input tokens 

- Output tokens 

- Cost 

- Kết quả 

- Có tái sử dụng được không 

Nếu dùng LiteLLM Gateway, nên lấy log/cost tự động từ gateway để không phải ghi tay. 

## **10.3. Quy tắc model routing** 

Local model: 

- summarize 

- classify 

- extract endpoints 

- generate checklist 

- draft testcase 

- draft user guide 

Cloud model trung bình: 

- implement simple feature 

- write test 

- refactor nhỏ 

- explain module 

Cloud model mạnh: 

- architecture decision 

- security review 

- complex bug 

- production risk 

- cross-module refactor 

## **11. Prompt contract chuẩn cho mọi Agent** 

Mỗi prompt nên có 6 phần cố định: 

1. Role 

2. Task 

Kế hoạch triển khai AI Agent cho Codebase lớn 

3. Context 

4. Constraints 

5. Output format 

6. Validation checklist 

Ví dụ: 

Role: 

Bạn là Senior Backend Developer Agent. 

Task: 

Sửa lỗi [mô tả lỗi]. 

## Context: 

- Module summary: ... 

- Related symbols from CodeGraph: ... 

- Current error log: ... 

- Expected behavior: ... 

Constraints: 

- Không sửa ngoài các file liên quan. 

- Không đổi public API nếu không cần. 

- Không xóa test hiện có. 

- Phải nêu test command. 

## Output: 

1. Root cause 

2. Files to change 

3. Implementation plan 

4. Patch/diff 

5. Tests 

6. Risk and rollback 

## **12. Quy trình tạo tài liệu hướng dẫn sử dụng** 

Để sinh user guide tốt, không nên bắt AI tưởng tượng UI. Nên làm như sau: 

1. Dùng Browser/Playwright MCP thao tác trên staging. 

2. Chụp màn hình từng bước. 

3. Ghi action log: click menu nào, nhập dữ liệu gì, kết quả mong đợi. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

4. User Guide Agent viết hướng dẫn. 

5. Tester Agent kiểm tra lại từng bước. 

Cấu trúc tài liệu: 

1. Giới thiệu 

2. Đối tượng sử dụng 

3. Đăng nhập/đăng xuất 

4. Phân quyền 

5. Hướng dẫn từng chức năng 

6. Lỗi thường gặp 

7. FAQ 

8. Phụ lục dữ liệu mẫu 

## **13. Chính sách an toàn khi dùng Agent** 

Đây là phần bắt buộc nếu dùng MCP/local agent trong dự án thật. 

1. MCP filesystem chỉ giới hạn trong thư mục repo. 

2. DB MCP chỉ dùng read-only account. 

3. Không đưa .env thật vào prompt. 

4. Không cho AI quyền deploy production. 

5. Không cho AI tự merge PR. 

6. Không cài MCP server không rõ nguồn. 

7. Không cho shell tự do với production credentials. 

8. Mọi migration phải có human approval. 

9. Tất cả output của AI phải qua PR review. 

10. Log prompt/output cần tránh chứa dữ liệu nhạy cảm. 

## **14. Lộ trình triển khai thực tế 1 tuần** 

## **Ngày 1 — Nền tảng AI cho repo** 

- Tạo AGENTS.md, AI_RULES.md 

- Cài CodeGraph 

- Cài Serena MCP 

- Cài Context7 

- Cài LiteLLM Gateway nếu team dùng nhiều model 

- Cài Ollama/local model cho task rẻ 

- Tạo repo inventory 

- Tạo module summaries bản đầu 

Kết quả cuối: AI đã hiểu cấu trúc repo, không còn đọc repo mù. 

Kế hoạch triển khai AI Agent cho Codebase lớn 

## **Ngày 2 — BA/SA baseline** 

- Sinh API inventory 

- Sinh screen/menu inventory 

- Sinh DB summary 

- Sinh use case list 

- Sinh architecture overview 

- Sinh 3–5 sequence diagram cho flow chính 

Kết quả cuối: Có tài liệu phân tích thiết kế nền để làm MVP. 

## **Ngày 3 — Test baseline** 

- Sinh test strategy 

- Sinh testcase theo module 

- Tạo smoke test 

- Tạo API test collection 

- Tạo regression checklist 

Kết quả cuối: Biết hệ thống đang lỗi gì trước khi sửa tiếp. 

## **Ngày 4 — Hoàn thiện MVP** 

- Chốt MVP scope 

- Chia task nhỏ 

- Dev Agent xử lý từng PR 

- Tester Agent sinh/chạy test 

- Reviewer Agent review 

- Deploy staging 

Kết quả cuối: Có bản MVP demo được. 

## **Ngày 5 — Tài liệu người dùng + ổn định** 

- Ghi lại thao tác bằng browser/playwright 

- Sinh user guide 

- Fix lỗi luồng chính 

- Bổ sung validation/error message 

- Kiểm tra permission 

Kết quả cuối: MVP có tài liệu hướng dẫn và dùng được bởi người ngoài team dev. 

## **Ngày 6 — Production readiness** 

- Docker/CI/CD 

- Env config 

- Backup/restore 

- Monitoring/logging 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- Security review 

- Performance checklist 

- Rollback plan 

Kết quả cuối: Có bản release candidate sẵn sàng production. 

## **15. Bộ KPI để biết triển khai có hiệu quả không** 

Token/cost: 

- Token trung bình/task giảm bao nhiêu % 

- Chi phí trung bình/PR 

- Số lần AI đọc file không cần thiết 

Chất lượng code: 

- PR acceptance rate 

- Số bug sau merge 

- Test pass rate 

- Coverage tăng/giảm 

Tài liệu: 

- % API có mô tả 

- % use case có testcase 

- % module có summary 

- % flow chính có sequence diagram 

Vận hành: 

- Build time 

- Deployment success rate 

- Rollback time 

- Số lỗi môi trường 

Hiệu quả team: 

- Thời gian onboarding dev mới 

- Thời gian phân tích 1 module 

- Thời gian tạo testcase 

- Thời gian fix bug 

Kế hoạch triển khai AI Agent cho Codebase lớn 

## **16. Stack khuyến nghị** 

AI Coding Client: 

- Cursor hoặc Claude Code hoặc Codex CLI 

- Có thể thêm Continue.dev cho PR checks 

## MCP: 

- CodeGraph MCP 

- Serena MCP 

- Context7 MCP 

- Git MCP 

- Filesystem MCP restricted 

- DB MCP readonly 

- Playwright/Browser MCP sau giai đoạn MVP 

## Local: 

- Ollama 

- Qwen Coder/DeepSeek Coder/Gemma tùy máy 

- Dùng cho summarize/classify/testcase draft 

## Gateway: 

- LiteLLM 

- Bật logging, budget, fallback, routing 

Token Optimization: 

- CodeGraph trước 

- Serena cho symbol edit 

- RTK thử nghiệm cho command output dài 

- Repomix chỉ dùng khi cần snapshot lớn 

## Documents: 

- .ai/ làm working memory 

- docs/BA 

- docs/SA 

- docs/TEST 

- docs/USER_GUIDE 

- docs/DEVOPS 

Kế hoạch triển khai AI Agent cho Codebase lớn 

- docs/ADR 

## **17. Kết luận** 

Cách làm hiệu quả nhất không phải là “cho AI đọc hết code rồi làm”, mà là xây dựng một AI software factory có kiểm soát: 

1. Tạo bản đồ repo. 

2. Tạo memory theo module. 

3. Dùng CodeGraph/Serena để lấy đúng context. 

4. Dùng agent chuyên trách theo BA/SA/Test/Dev/DevOps. 

5. Dùng local model cho việc rẻ. 

6. Dùng model mạnh cho việc khó. 

7. Dùng LiteLLM để kiểm soát chi phí. 

8. Dùng MCP nhưng khóa quyền chặt. 

9. Mọi thay đổi đi qua PR + test + human review. 

10. Đo token/cost liên tục. 

Với codebase lớn, chỉ cần làm tốt 3 việc đầu tiên: 

repo inventory, module summaries, CodeGraph/Serena retrieval, chi phí token và độ chính xác của AI sẽ cải thiện rõ rệt trước khi bước sang tài liệu BA/SA/Test/MVP/Production. 

## **18. Nguồn tham khảo** 

- CodeGraph GitHub: https://github.com/colbymchenry/codegraph 

- Model Context Protocol: https://github.com/modelcontextprotocol 

- Understand Anything GitHub: https://github.com/Lum1104/Understand-Anything 

- Serena MCP GitHub: https://github.com/oraios/serena 

- Repomix: https://repomix.com/ 

- RTK GitHub: https://github.com/rtk-ai/rtk 

- Context7 MCP GitHub: https://github.com/upstash/context7 

- LiteLLM GitHub: https://github.com/BerriAI/litellm/ 

- Ollama GitHub: https://github.com/ollama/ollama 

- Continue.dev GitHub: https://github.com/continuedev/continue 

- MCP Security Best Practices: https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices 

- RepoGraph paper: https://arxiv.org/abs/2410.14684 

- Agentic Coding Benchmark reference: https://arxiv.org/abs/2508.18993 

Kế hoạch triển khai AI Agent cho Codebase lớn 

