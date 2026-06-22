e:\a-work2\
├── README_AI_AGENTS.md          ← Hướng dẫn tổng thể
├── AGENTS.md                     Quy tắc AI
├── AI_RULES.md                   Token optimization
│
├── .ai/  (10 files)
│   ├── 00–02: Project brief, Repo inventory, Architecture map
│   ├── token_ledger.md          ← Theo dõi chi phí
│   ├── 03–07: Templates cho module, API, DB, UC, Test matrix
│   ├── 08: MVP Gap Analysis
│   ├── 09: Production Readiness Checklist
│   └── prompts/ (7 files)      ← PM, BA, SA, Dev, Tester, DevOps, Reviewer
│
├── docs/ (6 folders)            ← Output của agents
│   ├── BA/ SA/ TEST/ USER_GUIDE/ DEVOPS/ ADR/
│
└── .continue/checks/ (2 files)  ← PR auto-checks



1	Điền thông tin dự án	.ai/00_project_brief.md
2	Mô tả cấu trúc repo thực tế	.ai/01_repo_inventory.md
3	Vẽ kiến trúc hệ thống	.ai/02_architecture_map.md
4	Copy _TEMPLATE.md → tạo module summaries	.ai/03_module_summaries/
5	Thêm .codegraph/ vào .gitignore	Xem .gitignore_ai_additions.md
6	Cài CodeGraph + Serena + Ollama	Xem README_AI_AGENTS.md