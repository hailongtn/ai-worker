# Architecture Decision Records (ADR)

Thư mục này lưu các quyết định kiến trúc quan trọng do **SA Agent** + human review.

## Cấu trúc

```
docs/ADR/
├── README.md
├── ADR-001-[tên quyết định].md
├── ADR-002-[tên quyết định].md
└── ...
```

## Khi nào cần tạo ADR?

- Chọn technology/framework mới
- Thay đổi kiến trúc module quan trọng
- Quyết định trade-off quan trọng (SQL vs NoSQL, monolith vs microservice...)
- Thay đổi cách xử lý auth/security
- Breaking change API

## Template ADR

```markdown
# ADR-[NNN]: [Tiêu đề quyết định]

**Date:** [DD/MM/YYYY]
**Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXX
**Author:** [Tên / SA Agent]

## Context
[Vấn đề gì cần giải quyết, tại sao cần quyết định này]

## Decision
[Quyết định đã chọn là gì]

## Rationale
[Lý do chọn option này]

## Options Considered

### Option A: [Tên] ← Đã chọn
- Ưu: ...
- Nhược: ...

### Option B: [Tên]
- Ưu: ...
- Nhược: ...
- Lý do không chọn: ...

## Consequences

✅ Lợi ích:
- [Benefit 1]

⚠️ Trade-offs:
- [Trade-off 1]

## Review
- [ ] Tech Lead approved
- [ ] Team reviewed
```

## ADR Index

| ADR | Tiêu đề | Status | Date |
|---|---|---|---|
| _(chưa có)_ | | | |
