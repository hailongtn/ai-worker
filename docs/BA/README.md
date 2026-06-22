# BA Documents

Thư mục này chứa tài liệu phân tích nghiệp vụ do **BA Agent** sinh ra.

## Cấu trúc

```
docs/BA/
├── README.md                 ← File này
├── use_case_list.md          ← Danh sách tất cả use case
├── [module]_use_cases.md     ← Use case chi tiết theo module
└── business_rules.md         ← Business rules catalog
```

## Quy trình tạo tài liệu BA

1. PM Agent xác định module cần phân tích
2. BA Agent dùng prompt tại `.ai/prompts/ba_agent.md`
3. Feed context: module summary + CodeGraph symbols
4. Output lưu vào thư mục này
5. SA Agent và Tester Agent đọc để làm việc tiếp

## Files hiện có

| File | Module | Cập nhật lần cuối | Status |
|---|---|---|---|
| _(chưa có)_ | | | |
