# AI Rules — Quy tắc tối ưu token & an toàn

> Tài liệu này quy định cách AI tối ưu chi phí token và đảm bảo an toàn hệ thống.

---

## 🎯 Nguyên tắc tối ưu token

### Thứ tự truy cập context (từ rẻ → đắt)

```
Step 1: codegraph_search / serena find_symbol      ← Rẻ nhất
Step 2: codegraph_explore để hiểu flow
Step 3: codegraph_impact trước khi sửa
Step 4: Đọc module summary (.ai/03_module_summaries/)
Step 5: Đọc API inventory (.ai/04_api_inventory/)
Step 6: Chỉ mở file cần thiết                     ← Đắt hơn
Step 7: Sau sửa, dùng codegraph_affected để chọn test
```

### ❌ Không feed những thứ sau vào prompt

- `node_modules/`
- `dist/` hoặc `build/`
- Lock file lớn (package-lock.json, yarn.lock)
- File binary hoặc base64
- Log dài hơn 200 dòng
- Toàn bộ repo mỗi lần hỏi

---

## 🏷️ Model routing rules

| Task | Model | Lý do |
|---|---|---|
| Tóm tắt file/module | **Ollama local** | Rẻ, không cần mạnh |
| Phân loại route/API | **Ollama / model rẻ** | Output có cấu trúc |
| Viết testcase thô | **Ollama / model rẻ** | Có thể review lại |
| Viết tài liệu user guide | **Model trung bình** | Chủ yếu diễn đạt |
| Implement feature đơn | **Model trung bình** | Cân bằng chi phí |
| Thiết kế kiến trúc | **Model mạnh** | Cần reasoning tốt |
| Sửa bug phức tạp | **Model mạnh + CodeGraph** | Cần hiểu dependency |
| Security review | **Model mạnh** | Rủi ro cao |

---

## 💰 Token budget theo loại task

| Task | Budget gợi ý | Cách giảm |
|---|---|---|
| Hỏi nhanh về function | 5k–15k token | CodeGraph/Serena trước |
| Phân tích 1 module | 20k–60k token | Module summary + relevant APIs |
| Sinh use case 1 module | 20k–50k token | Không đưa source code thô |
| Sinh testcase 1 use case | 10k–30k token | Dùng template cố định |
| Sửa bug nhỏ | 20k–80k token | Chỉ diff + files liên quan |
| Refactor lớn | 100k+ token | Chia PR nhỏ |
| Review production | 100k+ token | Checklist + module summaries |

---

## 📊 Token Ledger (theo dõi chi phí)

Ghi vào `.ai/token_ledger.md` sau mỗi session:

| Trường | Mô tả |
|---|---|
| Date | Ngày thực hiện |
| Agent | BA/SA/Dev/Test/DevOps/Reviewer |
| Task | Mô tả task |
| Model | Model đã dùng |
| Input tokens | Số token input |
| Output tokens | Số token output |
| Cost (USD) | Chi phí ước tính |
| Result | Kết quả (OK/Cần sửa) |
| Reusable? | Output có tái dùng được không |

---

## 🔒 MCP Security Rules

| MCP | Quyền được phép | Quyền bị cấm |
|---|---|---|
| Filesystem MCP | Read/write trong project root | Truy cập ngoài repo |
| DB MCP | Read-only trên dev/staging | Write bất kỳ env nào |
| Git MCP | diff, branch, commit history, blame | Push thẳng main |
| GitHub MCP | Đọc issue, tạo PR, review | Auto-merge |
| CI/CD MCP | Đọc build status, log lỗi | Deploy production |
| Playwright MCP | Test UI, chụp màn hình | Thao tác production |

---

## ✅ Checklist trước khi trả lời

Agent tự kiểm tra trước khi gửi output:

- [ ] Có đọc module summary liên quan chưa?
- [ ] Có dùng CodeGraph/Serena trước khi mở file chưa?
- [ ] Output có đúng format theo role không?
- [ ] Có nêu rủi ro và rollback chưa?
- [ ] Có commit/push thẳng không? (phải là KHÔNG)
- [ ] Có chứa secrets/credentials trong output không? (phải là KHÔNG)
