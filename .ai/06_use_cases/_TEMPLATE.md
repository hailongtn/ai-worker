# Use Case Template

> **Module:** [module-name]
> **Cập nhật lần cuối:** [DD/MM/YYYY]

---

## 📋 Use Case List

| UC-ID | Tên Use Case | Actor | Priority | Status |
|---|---|---|---|---|
| UC-[MOD]-001 | [Tên UC] | [Actor] | P1 | Draft/Review/Done |
| UC-[MOD]-002 | [Tên UC] | [Actor] | P2 | Draft |

---

## 📝 Use Case Detail

---

### UC-[MOD]-001: [Tên Use Case]

| Trường | Nội dung |
|---|---|
| **Actor** | [Ai thực hiện: User / Admin / System] |
| **Trigger** | [Điều gì kích hoạt UC này] |
| **Precondition** | [Điều kiện phải đúng trước khi bắt đầu] |
| **Postcondition (success)** | [Trạng thái sau khi thành công] |
| **Postcondition (fail)** | [Trạng thái sau khi thất bại] |
| **Priority** | P1 / P2 / P3 |
| **Related API** | `POST /api/[endpoint]` |
| **Related Screen** | [Tên màn hình] |

**Main Flow (Happy Path):**

1. Actor [làm gì]
2. System [phản hồi gì]
3. Actor [tiếp tục]
4. System [kết quả cuối]

**Alternative Flows:**

- **2a.** [Điều kiện rẽ nhánh]
  1. System [xử lý khác]
  2. [Kết quả khác]

- **3a.** [Điều kiện lỗi]
  1. System hiển thị [error message]
  2. UC kết thúc / quay về bước N

**Business Rules áp dụng:**

| BR-ID | Nội dung rule |
|---|---|
| BR-001 | [Rule cụ thể] |

**Test Scenarios (tóm tắt):**

| # | Scenario | Type | Priority |
|---|---|---|---|
| 1 | [Happy path] | Positive | P1 |
| 2 | [Invalid input] | Negative | P1 |
| 3 | [Boundary] | Boundary | P2 |

**Open Questions:**

- [ ] [Câu hỏi chưa có trả lời]

---

### UC-[MOD]-002: [Tên Use Case]

> _(Lặp lại format trên)_

---

## 📋 Business Rules Catalog

| BR-ID | Module | Nội dung | Nguồn |
|---|---|---|---|
| BR-001 | [Module] | [Rule] | [BA/Khách hàng/Code] |
| BR-002 | [Module] | [Rule] | |

---

## 🗺️ Screen / API Mapping

| Use Case | Screen | API Endpoint | Method |
|---|---|---|---|
| UC-[MOD]-001 | [Tên màn hình] | `/api/[endpoint]` | POST |
| UC-[MOD]-002 | [Tên màn hình] | `/api/[endpoint]` | GET |
