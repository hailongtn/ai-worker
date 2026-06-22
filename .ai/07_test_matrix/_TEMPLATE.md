# Test Matrix — [Module / Sprint]

> **Cập nhật lần cuối:** [DD/MM/YYYY]
> Tester Agent cập nhật file này sau mỗi sprint.

---

## 📊 Summary

| Metric | Giá trị |
|---|---|
| Tổng testcase | [N] |
| Pass | [N] |
| Fail | [N] |
| Not run | [N] |
| Pass rate | [X]% |
| P1 pass rate | [X]% |

---

## 🔴 P1 — Smoke Test (phải pass trước mỗi release)

| TC-ID | Module | Scenario | Type | Status | Auto? |
|---|---|---|---|---|---|
| TC-AUTH-001 | Auth | Đăng nhập thành công | Positive | ⬜ | Yes |
| TC-AUTH-002 | Auth | Đăng nhập sai password | Negative | ⬜ | Yes |
| TC-AUTH-003 | Auth | Token hết hạn | Security | ⬜ | Yes |

---

## 🟠 P2 — Regression Test (chạy trước major release)

| TC-ID | Module | Scenario | Type | Status | Auto? |
|---|---|---|---|---|---|
| TC-[MOD]-001 | [Module] | [Scenario] | [Type] | ⬜ | No |

---

## 🟡 P3 — Extended Test (chạy khi có thời gian)

| TC-ID | Module | Scenario | Type | Status | Auto? |
|---|---|---|---|---|---|
| TC-[MOD]-001 | [Module] | [Scenario] | [Type] | ⬜ | No |

---

## 📋 Test Coverage by Use Case

| UC-ID | Use Case | TC Count | P1 | P2 | P3 | Coverage |
|---|---|---|---|---|---|---|
| UC-AUTH-001 | Đăng nhập | 5 | 3 | 1 | 1 | ✅ |
| UC-[MOD]-001 | [Tên UC] | 0 | 0 | 0 | 0 | ❌ |

---

## 🔧 API Test Collection

| Endpoint | Method | Test cases | Tool |
|---|---|---|---|
| `/api/auth/login` | POST | 5 | Postman |
| `/api/[endpoint]` | GET | 3 | Postman |

---

## 📝 Regression Checklist

Chạy trước mỗi release:

```
[ ] Smoke test P1 (tất cả pass)
[ ] Auth flow (login, logout, token refresh)
[ ] CRUD flow chính (tạo, đọc, cập nhật, xóa)
[ ] Permission test (user không làm được việc của admin)
[ ] Payment/Order flow (nếu có)
[ ] Import/Export (nếu có)
[ ] API error handling (400, 401, 403, 404, 500)
```

---

## 🐛 Known Failing Tests

| TC-ID | Lý do fail | Owner | ETA fix |
|---|---|---|---|
| [TC-ID] | [Lý do] | [Tên] | [DD/MM] |
