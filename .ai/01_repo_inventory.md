# Repo Inventory

> **Cập nhật lần cuối:** [DD/MM/YYYY]
> Agent đọc file này để hiểu cấu trúc repo TRƯỚC khi mở bất kỳ file nào.

---

## 📁 Cấu trúc thư mục chính

```
project-root/
├── [thư mục 1]/     — [mục đích]
├── [thư mục 2]/     — [mục đích]
├── [thư mục 3]/     — [mục đích]
└── ...
```

---

## 🔧 Tech Stack

| Layer | Technology | Version | Ghi chú |
|---|---|---|---|
| Frontend | | | |
| Backend | | | |
| Database | | | |
| Cache | | | |
| Message Queue | | | |
| Infrastructure | | | |

---

## 📦 Modules chính

| Module | Thư mục | Mô tả tóm tắt | Summary file |
|---|---|---|---|
| Auth | `/src/auth` | Xác thực, phân quyền | `.ai/03_module_summaries/auth.md` |
| User | `/src/user` | Quản lý người dùng | `.ai/03_module_summaries/user.md` |
| [Module] | `/src/[path]` | [Mô tả] | `.ai/03_module_summaries/[module].md` |

---

## 🌐 Entry Points

| Loại | Path/URL | Mô tả |
|---|---|---|
| Frontend | `src/app/` | Next.js App Router |
| Backend API | `src/api/` hoặc port `3000` | REST API |
| Admin | `/admin` | Trang quản trị |

---

## 🗄️ Database

| DB | Tên | Mô tả |
|---|---|---|
| Primary | [DB name] | [Loại DB, mục đích] |
| Cache | [Redis, etc.] | [Mục đích] |

Schema summary: `.ai/05_database/schema_summary.md`

---

## 🧪 Test

| Loại test | Framework | Lệnh chạy | Thư mục |
|---|---|---|---|
| Unit | [Jest/Vitest] | `npm run test` | `__tests__/` |
| Integration | | | |
| E2E | [Playwright] | `npm run e2e` | `e2e/` |

---

## 📜 Scripts quan trọng

```bash
# Cài dependencies
npm install

# Chạy local dev
npm run dev

# Chạy test
npm run test

# Build production
npm run build

# Chạy migration DB
npm run db:migrate
```

---

## 🔑 Environment Variables

Xem `.env.example` để biết danh sách đầy đủ.

| Key | Mô tả | Required |
|---|---|---|
| `DATABASE_URL` | Connection string DB | ✅ |
| `JWT_SECRET` | Secret cho JWT | ✅ |
| `[KEY]` | [Mô tả] | ✅/❌ |

---

## 📌 Các điểm đặc biệt cần lưu ý

- [Lưu ý 1 về codebase]
- [Lưu ý 2 về convention]
- [Known technical debt]
