# Token Ledger — Chi phí AI Agent

> **Mục đích:** Theo dõi chi phí token để tối ưu quy trình.
> Nếu dùng LiteLLM Gateway, lấy log tự động từ gateway thay vì ghi tay.

---

## 📊 Summary tháng này

| Metric | Giá trị |
|---|---|
| Tổng token input | — |
| Tổng token output | — |
| Chi phí ước tính | $— |
| Task hoàn thành | — |
| Token trung bình/task | — |

---

## 📝 Log chi tiết

| Date | Agent | Task | Model | Input tok | Output tok | Cost ($) | Result | Reusable? |
|---|---|---|---|---|---|---|---|---|
| DD/MM/YY | BA | Phân tích module auth | Claude | 15,000 | 3,000 | $0.05 | OK | ✅ |
| DD/MM/YY | Dev | Fix bug login | GPT-4o | 25,000 | 5,000 | $0.20 | OK | ❌ |

---

## 📈 KPI Tracking

### Token Efficiency

| Task type | Budget target | Actual avg | Status |
|---|---|---|---|
| Phân tích 1 module | ≤ 60k | — | — |
| Sinh use case 1 module | ≤ 50k | — | — |
| Sửa bug nhỏ | ≤ 80k | — | — |
| Sinh testcase 1 UC | ≤ 30k | — | — |

### Chất lượng Output

| Metric | Target | Actual |
|---|---|---|
| PR acceptance rate (không cần sửa) | > 70% | — |
| Bug sau merge (AI-generated code) | < 2/sprint | — |
| Testcase coverage đủ | > 80% UC | — |

---

## 💡 Ghi chú tối ưu

[Ghi lại những thứ giúp giảm token hiệu quả trong dự án này]

- Ví dụ: "Đưa module summary thay vì source code → giảm 40% token cho BA task"
- Ví dụ: "Dùng Ollama cho testcase draft → tiết kiệm $X/sprint"
