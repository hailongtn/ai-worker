# Test Documents

Thư mục này chứa tài liệu kiểm thử do **Tester Agent** sinh ra.

## Cấu trúc

```
docs/TEST/
├── README.md
├── test_strategy.md            ← Chiến lược kiểm thử tổng thể
├── testcase_matrix.md          ← Ma trận testcase (hoặc .xlsx)
├── api_test_cases.md           ← API test cases (Postman/Newman)
├── regression_checklist.md     ← Danh sách test hồi quy
└── [module]_testcases.md       ← Testcase chi tiết theo module
```

## Quy trình

```
Use Case Detail (docs/BA/)
    ↓
Tester Agent (dùng .ai/prompts/tester_agent.md)
    ↓ Tối đa 20-30 TC/lần
Test Scenario Summary → Testcase chi tiết
    ↓
Lưu vào docs/TEST/
    ↓
Cập nhật .ai/07_test_matrix/
```

## Files hiện có

| File | Module | TC Count | Pass Rate | Cập nhật |
|---|---|---|---|---|
| _(chưa có)_ | | | | |
