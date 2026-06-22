# Module Summary Template: [Module Name]

> **Module:** [module-name]
> **Cập nhật lần cuối:** [DD/MM/YYYY]
> **Độ dài:** Giữ trong 1–3 trang. Không mô tả chi tiết code.

---

## 🎯 Module Purpose

[Mô tả ngắn gọn 2–3 câu module này làm gì, tại sao tồn tại]

---

## 🌐 Main APIs / Screens

| Method | Endpoint / Screen | Mô tả | Auth? |
|---|---|---|---|
| POST | `/api/[module]/` | [Tạo mới] | ✅ |
| GET | `/api/[module]/:id` | [Lấy theo ID] | ✅ |
| PUT | `/api/[module]/:id` | [Cập nhật] | ✅ |
| DELETE | `/api/[module]/:id` | [Xóa] | ✅ Admin |

---

## 🗃️ Main Entities

| Entity | Table | Mô tả |
|---|---|---|
| [Entity] | `[table_name]` | [Mô tả] |

Key fields:
- `id` — Primary key
- `[field]` — [Mô tả]

---

## ⚙️ Main Services / Classes

| Class/Service | File path | Vai trò |
|---|---|---|
| `[ServiceName]` | `src/[module]/[file]` | [Xử lý logic gì] |
| `[RepositoryName]` | `src/[module]/[file]` | [Truy vấn DB] |
| `[ControllerName]` | `src/[module]/[file]` | [Handle HTTP request] |

---

## 📋 Business Rules

1. [Rule 1: ví dụ "User phải verify email trước khi đăng nhập"]
2. [Rule 2]
3. [Rule 3]

---

## 🔗 External Dependencies

| Dependency | Mục đích | Ghi chú |
|---|---|---|
| [Module khác] | [Dùng để làm gì] | |
| [External service] | [Dùng để làm gì] | |

---

## ⚠️ Known Risks / Technical Debt

- [Risk 1]
- [Technical debt 1]

---

## 🧪 Test Notes

- Test quan trọng nhất: [scenario]
- File test: `[path]`
- Cần mock: [dependencies cần mock]
- Known flaky tests: [nếu có]

---

## 📝 Open Questions

- [ ] [Câu hỏi chưa có câu trả lời]
