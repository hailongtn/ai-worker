# API Inventory Template — [Module Name]

> **Module:** [module-name]
> **Cập nhật lần cuối:** [DD/MM/YYYY]

---

## 📋 API List

| Method | Endpoint | Auth | Role | Mô tả |
|---|---|---|---|---|
| POST | `/api/[module]/` | ✅ JWT | user | Tạo mới |
| GET | `/api/[module]/` | ✅ JWT | user | Lấy danh sách |
| GET | `/api/[module]/:id` | ✅ JWT | user | Lấy theo ID |
| PUT | `/api/[module]/:id` | ✅ JWT | user | Cập nhật |
| DELETE | `/api/[module]/:id` | ✅ JWT | admin | Xóa |

---

## 📝 API Detail

### POST `/api/[module]/`

**Mô tả:** [Tạo mới X]
**Auth:** Bearer JWT
**Role:** user, admin

**Request Body:**
```json
{
  "field1": "string (required)",
  "field2": "number (required)",
  "field3": "string (optional)"
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "field1": "value",
  "createdAt": "2024-01-01T00:00:00Z"
}
```

**Error Responses:**
| Status | Code | Khi nào |
|---|---|---|
| 400 | VALIDATION_ERROR | Input không hợp lệ |
| 401 | UNAUTHORIZED | Không có token |
| 409 | CONFLICT | Dữ liệu đã tồn tại |

**Business rules áp dụng:**
- BR-[NNN]: [Rule]

---

### GET `/api/[module]/`

**Mô tả:** [Lấy danh sách có pagination]
**Auth:** Bearer JWT

**Query Params:**
| Param | Type | Default | Mô tả |
|---|---|---|---|
| `page` | number | 1 | Trang hiện tại |
| `limit` | number | 20 | Số item/trang |
| `search` | string | — | Tìm kiếm theo tên |

**Response 200:**
```json
{
  "data": [...],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 100,
    "totalPages": 5
  }
}
```

---

## 🔗 Liên quan đến Use Cases

| API | Use Case | Priority |
|---|---|---|
| `POST /api/[module]/` | UC-[MODULE]-001 | P1 |
| `GET /api/[module]/` | UC-[MODULE]-002 | P1 |
