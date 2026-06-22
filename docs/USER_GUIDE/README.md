# User Guide Documents

Thư mục này chứa tài liệu hướng dẫn sử dụng cho end user.

## Cấu trúc

```
docs/USER_GUIDE/
├── README.md
├── overview.md                 ← Giới thiệu hệ thống
├── getting_started.md          ← Bắt đầu nhanh
├── [role]_guide.md             ← Hướng dẫn theo từng role
│   ├── user_guide.md
│   └── admin_guide.md
├── faq.md                      ← Câu hỏi thường gặp
└── troubleshooting.md          ← Lỗi thường gặp + cách xử lý
```

## Quy trình tạo User Guide

Theo tài liệu, không nên để AI **tưởng tượng UI**. Quy trình đúng:

```
1. Dùng Playwright MCP thao tác trên staging
2. Chụp màn hình từng bước tự động
3. Ghi action log (click menu nào, nhập gì, kết quả gì)
4. BA Agent / User Guide Agent viết hướng dẫn từ screenshots
5. Tester Agent kiểm tra lại từng bước
```

## Cấu trúc nội dung mỗi guide

1. Giới thiệu chức năng
2. Đối tượng sử dụng (role)
3. Điều kiện trước (đã đăng nhập, có quyền...)
4. Hướng dẫn từng bước (có hình minh họa)
5. Kết quả mong đợi
6. Lỗi thường gặp
7. FAQ

## Files hiện có

| File | Phiên bản | Cập nhật lần cuối |
|---|---|---|
| _(chưa có)_ | | |
