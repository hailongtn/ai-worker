# Production Readiness Checklist

> **Cập nhật lần cuối:** [DD/MM/YYYY]
> DevOps Agent + SA Agent + Reviewer Agent duy trì file này.
> **Human approval bắt buộc trước khi deploy production.**

---

## 🔐 Security

| # | Checklist | Status | Owner | Ghi chú |
|---|---|---|---|---|
| S-01 | Auth/permission rõ ràng cho mọi API | ⬜ | Dev | |
| S-02 | Không có secret/credential hardcode trong code | ⬜ | Reviewer | |
| S-03 | Input validation đầy đủ (DTO, schema) | ⬜ | Dev | |
| S-04 | Rate limiting cho API nhạy cảm (auth, payment) | ⬜ | Dev | |
| S-05 | Log không chứa password/token/PII | ⬜ | Dev | |
| S-06 | Dependency scan (npm audit / OWASP) sạch | ⬜ | DevOps | |
| S-07 | CORS chỉ allow domain cần thiết | ⬜ | Dev | |
| S-08 | SQL injection safe (parameterized query) | ⬜ | Reviewer | |
| S-09 | XSS safe (sanitize output) | ⬜ | Reviewer | |
| S-10 | Broken access control test pass | ⬜ | Tester | |

---

## ⚡ Performance

| # | Checklist | Status | Owner | Target |
|---|---|---|---|---|
| P-01 | DB index đầy đủ cho query phổ biến | ⬜ | Dev | |
| P-02 | Tất cả API list có pagination | ⬜ | Dev | max 100/page |
| P-03 | Cache được dùng ở đúng chỗ | ⬜ | Dev | |
| P-04 | API response time < 500ms (p95) | ⬜ | DevOps | load test |
| P-05 | Không có N+1 query | ⬜ | Dev | |
| P-06 | File upload có giới hạn size | ⬜ | Dev | max 10MB |

---

## 🛡️ Reliability

| # | Checklist | Status | Owner | Ghi chú |
|---|---|---|---|---|
| R-01 | Health check endpoint `/health` hoạt động | ⬜ | Dev | |
| R-02 | Retry policy cho external API calls | ⬜ | Dev | max 3 retries |
| R-03 | Timeout được config cho tất cả external calls | ⬜ | Dev | 30s default |
| R-04 | Backup DB tự động đã được setup | ⬜ | DevOps | daily |
| R-05 | Restore DB đã được test | ⬜ | DevOps | |
| R-06 | Rollback plan đã được viết và test | ⬜ | DevOps | |
| R-07 | Graceful shutdown được implement | ⬜ | Dev | |

---

## 👁️ Observability

| # | Checklist | Status | Owner | Tool |
|---|---|---|---|---|
| O-01 | Structured logging (JSON format) | ⬜ | Dev | |
| O-02 | Error tracking setup | ⬜ | DevOps | Sentry / ... |
| O-03 | Application metrics dashboard | ⬜ | DevOps | Grafana / ... |
| O-04 | Alert rules cho critical errors | ⬜ | DevOps | |
| O-05 | Log aggregation setup | ⬜ | DevOps | ELK / Loki / ... |
| O-06 | Uptime monitoring | ⬜ | DevOps | |

---

## 🚀 DevOps / Deployment

| # | Checklist | Status | Owner | Ghi chú |
|---|---|---|---|---|
| D-01 | Dockerfile build thành công | ⬜ | DevOps | |
| D-02 | docker-compose cho staging | ⬜ | DevOps | |
| D-03 | CI/CD pipeline chạy đúng | ⬜ | DevOps | |
| D-04 | Migration script idempotent | ⬜ | Dev | |
| D-05 | Staging config tách riêng prod config | ⬜ | DevOps | |
| D-06 | .env.example đầy đủ và cập nhật | ⬜ | Dev | |
| D-07 | Deployment runbook được viết | ⬜ | DevOps | |
| D-08 | Rollback đã test thành công trên staging | ⬜ | DevOps | |

---

## 📄 Documentation

| # | Checklist | Status | Owner |
|---|---|---|---|
| DOC-01 | README cập nhật với hướng dẫn setup local | ⬜ | Dev |
| DOC-02 | API documentation (Swagger/Postman) | ⬜ | Dev |
| DOC-03 | User guide bản production | ⬜ | BA |
| DOC-04 | Deployment runbook | ⬜ | DevOps |
| DOC-05 | Known issues list | ⬜ | PM |

---

## ✅ Final Approval

| Role | Approved | Date | Signature |
|---|---|---|---|
| Tech Lead | ⬜ | | |
| QA Lead | ⬜ | | |
| Security | ⬜ | | |
| Product Owner | ⬜ | | |
| DevOps Lead | ⬜ | | |

> ⚠️ **Không deploy production nếu chưa có tất cả approval trên.**

---

**Legend:** ✅ Done | ⬜ Todo | 🔄 In Progress | ❌ Fail | N/A Not applicable
