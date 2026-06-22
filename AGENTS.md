# Agent Operating Rules

> **Đây là file quan trọng nhất. AI Agent PHẢI đọc file này trước khi làm bất cứ việc gì.**

---

## 📌 Context Rules (Bắt buộc)

1. **Không đọc toàn bộ repo** nếu chưa cần.
2. **Luôn dùng CodeGraph/Serena** để tìm symbol, flow, callers/callees trước khi mở file.
3. Khi sửa code, **chỉ đọc file liên quan trực tiếp** và file test liên quan.
4. **Mọi đề xuất thay đổi phải nêu rõ:**
   - `Files affected` — Các file bị ảnh hưởng
   - `Reason` — Lý do thay đổi
   - `Risk` — Rủi ro tiềm ẩn
   - `Tests required` — Test cần chạy
   - `Rollback plan` — Kế hoạch rollback

---

## 📂 Tài liệu phải đọc trước khi làm việc

| Thứ tự | File | Mục đích |
|---|---|---|
| 1 | `.ai/00_project_brief.md` | Tổng quan dự án |
| 2 | `.ai/01_repo_inventory.md` | Cấu trúc repo |
| 3 | `.ai/02_architecture_map.md` | Kiến trúc hệ thống |
| 4 | `.ai/03_module_summaries/<module>.md` | Summary module liên quan |
| 5 | `.ai/04_api_inventory/<module>.md` | Danh sách API liên quan |

---

## 📤 Output Rules (Theo từng agent)

### BA Agent Output
- BẮT BUỘC tạo file vật lý tại `docs/BA/<feature_name>.md` và cập nhật `.ai/06_use_cases/`
- Use case list, Use case detail
- Actor, Precondition, Main flow, Alternative flow
- Business rules catalog
- Screen/API mapping
- Open questions (những gì chưa rõ)

### SA Agent Output
- BẮT BUỘC tạo file vật lý tại `docs/SA/<feature_name>.md` và cập nhật `.ai/03_module_summaries/`, `.ai/04_api_inventory/`
- Architecture overview (C4 Context/Container/Component)
- Sequence diagram cho flow chính
- API design, Database design
- NFR checklist (Security, Performance, Scalability)
- ADR (Architecture Decision Records)

### Tester Agent Output
- BẮT BUỘC tạo file vật lý tại `docs/TEST/<feature_name>.md` và cập nhật `.ai/07_test_matrix/`
- Test scenario, Test data, Expected result
- Priority: P1/P2/P3
- Type: Positive/Negative/Boundary/Security/UI/API
- Automation Candidate: Yes/No

### Dev Agent Output
- BẮT BUỘC tạo file vật lý (mini plan) hoặc cập nhật tài liệu kỹ thuật
- Mini implementation plan trước khi code
- Patch/diff summary
- Test command cần chạy
- Risk và rollback

### DevOps Agent Output
- BẮT BUỘC tạo/cập nhật file vật lý tại `docs/DEVOPS/`
- Environment setup steps
- Build/deploy commands
- Monitoring/logging config
- Rollback procedure

---

## 🚫 Safety Rules (Bắt buộc tuyệt đối)

- ❌ **Không tự ý xóa file**
- ❌ **Không commit secrets hay credentials**
- ❌ **Không chạy migration production** khi chưa có human approval
- ❌ **Không push thẳng main/master**
- ❌ **Không tự merge PR**
- ❌ **Không deploy production** — phải có human approval
- ❌ **Không đưa .env thật vào prompt**
- ✅ Mọi thay đổi phải qua **PR → Review → Human approve**

---

## 🔄 Quy trình chuẩn cho mỗi task

```
1. Đọc task spec rõ ràng
2. Tra CodeGraph/Serena → tìm symbol liên quan
3. Đọc module summary liên quan
4. Viết mini implementation plan
5. Implement (chỉ file cần thiết)
6. Chạy test
7. Tạo PR với mô tả đầy đủ
8. Chờ human review
```

---

## 📏 PR Standards

- Mỗi PR chỉ xử lý **1 use case** hoặc **1 nhóm lỗi** liên quan
- PR description phải có: `What`, `Why`, `How to test`, `Risk`
- Không PR quá **400 lines changed** — chia nhỏ nếu cần
- Phải có test liên quan

---

## 💬 Prompt Contract chuẩn (6 phần)

Mỗi lần giao việc cho agent phải đủ 6 phần:

```
1. Role: Bạn là [Agent type] Agent
2. Task: [Mô tả task cụ thể]
3. Context: [Module summary + symbols + error log + expected]
4. Constraints: [Giới hạn không được vi phạm]
5. Output format: [Format output mong muốn]
6. Validation checklist: [Checklist tự kiểm tra trước khi trả lời]
```
