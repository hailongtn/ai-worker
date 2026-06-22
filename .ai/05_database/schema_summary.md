# Database Schema Summary

> **Cập nhật lần cuối:** [DD/MM/YYYY]
> Agent đọc file này thay vì query trực tiếp vào DB.

---

## 📊 Tổng quan Database

| Thông tin | Giá trị |
|---|---|
| DB Engine | [PostgreSQL / MySQL / MongoDB] |
| Version | [x.x] |
| Total tables | [N] |
| ORM | [Prisma / TypeORM / Hibernate] |

---

## 🗂️ Entity Relationship (Text)

```
[users] 1 ──── N [orders]
[orders] 1 ──── N [order_items]
[order_items] N ──── 1 [products]
[products] N ──── 1 [categories]
```

---

## 📋 Danh sách bảng

### Table: `users`

| Column | Type | Nullable | Constraint | Mô tả |
|---|---|---|---|---|
| `id` | UUID | NO | PK | Primary key |
| `email` | VARCHAR(255) | NO | UNIQUE | Email đăng nhập |
| `password_hash` | VARCHAR(255) | NO | | Bcrypt hash |
| `role` | ENUM | NO | DEFAULT 'user' | user/admin |
| `created_at` | TIMESTAMP | NO | DEFAULT NOW() | |
| `updated_at` | TIMESTAMP | NO | | |

**Indexes:** `email` (UNIQUE), `role`
**Relations:** → `orders.user_id`

---

### Table: `[table_name]`

| Column | Type | Nullable | Constraint | Mô tả |
|---|---|---|---|---|
| `id` | | | PK | |
| `[column]` | | | | |

**Indexes:** [...]
**Relations:** [...]

---

## ⚠️ Constraints quan trọng cho Tester Agent

| Table | Column | Constraint | Test case |
|---|---|---|---|
| `users` | `email` | UNIQUE | Tạo 2 user cùng email → error |
| `orders` | `user_id` | FK NOT NULL | Order không có user → error |
| `[table]` | `[col]` | [constraint] | [test scenario] |

---

## 🔄 Migration History

| Version | Date | Mô tả |
|---|---|---|
| V1 | [Date] | Initial schema |
| V2 | [Date] | [Thêm gì] |

---

## 📝 Known Issues / Technical Debt

- [Issue DB 1]
- [Missing index trên cột X → query chậm]
