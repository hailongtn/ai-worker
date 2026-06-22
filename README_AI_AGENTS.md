# AI Agent Infrastructure

> Bộ công cụ triển khai AI Agents cho dự án — tối ưu token, hỗ trợ BA/SA/Test/Dev/DevOps.
> Tác giả tài liệu gốc: TuânN | Phiên bản: 1.1

---

## 🚀 Bắt đầu nhanh

### Bước 1 — Điền thông tin dự án (làm NGAY)

```bash
# 1. Điền thông tin dự án
notepad .ai/00_project_brief.md

# 2. Mô tả cấu trúc repo
notepad .ai/01_repo_inventory.md

# 3. Vẽ kiến trúc hệ thống
notepad .ai/02_architecture_map.md
```

### Bước 2 — Cài công cụ (Ngày 1)

| Công cụ | Link | Mục đích |
|---|---|---|
| **CodeGraph MCP** | [GitHub](https://github.com/colbymchenry/codegraph) | Knowledge graph từ code |
| **Serena MCP** | [GitHub](https://github.com/oraios/serena) | Semantic code navigation |
| **Context7 MCP** | [GitHub](https://github.com/upstash/context7) | Docs đúng version |
| **Ollama** | [ollama.com](https://ollama.com) | Local model (task rẻ) |
| **LiteLLM** | [GitHub](https://github.com/BerriAI/litellm/) | Gateway quản lý chi phí |

```bash
# Cài Ollama model cho task rẻ
ollama pull qwen2.5-coder:7b
```

### Bước 3 — Tạo module summaries (Ngày 1)

```bash
# Copy template cho mỗi module
copy .ai\03_module_summaries\_TEMPLATE.md .ai\03_module_summaries\auth.md
copy .ai\03_module_summaries\_TEMPLATE.md .ai\03_module_summaries\user.md
# ... thêm module khác
```

---

## 📁 Cấu trúc thư mục

```
project-root/
│
├── AGENTS.md                    ⭐ Quy tắc AI — ĐỌC ĐẦU TIÊN
├── AI_RULES.md                  ⚡ Token optimization rules
│
├── .ai/                         🧠 AI Working Memory
│   ├── 00_project_brief.md      ← Tổng quan dự án
│   ├── 01_repo_inventory.md     ← Cấu trúc repo
│   ├── 02_architecture_map.md   ← Kiến trúc hệ thống
│   ├── token_ledger.md          ← Theo dõi chi phí token
│   ├── 03_module_summaries/     ← Memory theo module (1-3 trang/module)
│   ├── 04_api_inventory/        ← Danh sách API theo module
│   ├── 05_database/             ← DB schema summary
│   ├── 06_use_cases/            ← Use case documents
│   ├── 07_test_matrix/          ← Test matrix
│   ├── 08_mvp_gap_analysis/     ← Gap analysis MVP
│   ├── 09_production_readiness/ ← Production checklist
│   └── prompts/                 ← Prompt chuẩn cho từng agent
│       ├── pm_agent.md
│       ├── ba_agent.md
│       ├── sa_agent.md
│       ├── dev_agent.md
│       ├── tester_agent.md
│       ├── devops_agent.md
│       └── reviewer_agent.md
│
├── docs/                        📄 Output tài liệu
│   ├── BA/                      ← Use cases, business rules
│   ├── SA/                      ← Architecture, sequence diagrams, ADR
│   ├── TEST/                    ← Test cases, regression checklist
│   ├── USER_GUIDE/              ← Hướng dẫn sử dụng
│   ├── DEVOPS/                  ← Runbook, CI/CD, rollback
│   └── ADR/                     ← Architecture Decision Records
│
├── .continue/checks/            🔍 Continue.dev PR checks
│   ├── security-review.md
│   └── test-coverage-check.md
│
└── .codegraph/                  ← LOCAL ONLY — thêm vào .gitignore
```

---

## 🤖 Dùng Agent như thế nào

### Quy trình chuẩn

```
PM Agent     → Tạo task, sprint backlog, token budget
    ↓
BA Agent     → Phân tích nghiệp vụ, use case, business rules
    ↓
SA Agent     → Kiến trúc, sequence diagram, impact analysis
    ↓
Dev Agent    → Mini plan → implement → diff
    ↓
Tester Agent → Testcase (từng UC, max 30/lần)
    ↓
Reviewer     → Security check → suggest (không merge)
    ↓
Human        → Approve → Merge PR
```

### Cách dùng prompt

1. Mở file prompt tương ứng trong `.ai/prompts/`
2. Copy **Task Template** từ file prompt
3. Điền `[module]`, `context`, `constraints`
4. Gửi cho AI (kèm module summary + CodeGraph symbols)
5. Nhận output, review, lưu vào `docs/`

---

## 💰 Tối ưu token — 3 quy tắc vàng

1. **CodeGraph trước, file sau** — Hỏi graph trước khi mở file
2. **Module summary thay vì source code** — Feed 1-3 trang summary thay vì cả file
3. **Chia nhỏ theo UC** — Không yêu cầu AI làm tất cả trong 1 lần

---

## 📊 KPI cần đo

| KPI | Mục tiêu | Đo ở đâu |
|---|---|---|
| Token/task | Giảm dần theo sprint | `.ai/token_ledger.md` |
| PR acceptance rate | > 70% không cần sửa | Git history |
| Bug sau merge | < 2/sprint | Issue tracker |
| Module có summary | 100% module chính | Đếm file trong `03_module_summaries/` |

---

## 🔒 Safety Rules — Không bao giờ vi phạm

```
❌ Không đưa .env thật vào prompt
❌ Không cho AI deploy production
❌ Không tự merge PR
❌ DB MCP chỉ dùng read-only account
❌ Không push thẳng main/master
✅ Mọi output AI → PR review → Human approve
```

---

## 📚 Nguồn tham khảo

- [CodeGraph](https://github.com/colbymchenry/codegraph)
- [Serena MCP](https://github.com/oraios/serena)
- [Context7 MCP](https://github.com/upstash/context7)
- [LiteLLM](https://github.com/BerriAI/litellm/)
- [Ollama](https://github.com/ollama/ollama)
- [Continue.dev](https://github.com/continuedev/continue)
- [Model Context Protocol](https://modelcontextprotocol.io)
