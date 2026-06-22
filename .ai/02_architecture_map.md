# Architecture Map

> **Cập nhật lần cuối:** [DD/MM/YYYY]

---

## 🏗️ System Overview (C4 Level 1 — Context)

```
[User / Browser]
      |
      ▼
[Frontend — Next.js]
      |
      ▼
[Backend API — ]
      |
   ┌──┴──┐
   ▼     ▼
[DB]  [Cache]
```

---

## 📦 Components (C4 Level 2 — Container)

| Component | Technology | Port | Vai trò |
|---|---|---|---|
| Frontend | Next.js | 3000 | UI, routing, SSR |
| Backend | [Spring Boot / NestJS / ...] | 8080 | Business logic, API |
| Database | [PostgreSQL / MySQL] | 5432 | Lưu trữ chính |
| Cache | [Redis] | 6379 | Session, cache |

---

## 🔄 Main Flows (Sequence Overview)

### Flow 1: Authentication

```
User → FE → POST /api/auth/login → AuthService → DB
                                 ← JWT Token ←
```

### Flow 2: [Main Business Flow]

```
User → FE → POST /api/[endpoint] → [Service] → [Repository] → DB
```

---

## 🗂️ Module Boundaries

| Module | Owns | Depends on | Exposes |
|---|---|---|---|
| Auth | User sessions, tokens | User module | JWT middleware |
| User | User profiles | Auth module | User service |
| [Module] | | | |

---

## 🔗 Integration Points

| Integration | Protocol | Direction | Ghi chú |
|---|---|---|---|
| [Service] | REST/gRPC | In/Out | |

---

## 📊 Data Flow

```
[Source] → [Transform] → [Destination]
```

---

## ⚡ NFR Summary

| NFR | Target | Hiện trạng |
|---|---|---|
| Response time API | < 500ms | [?] |
| Concurrent users | [N] users | [?] |
| Uptime | 99.9% | [?] |
| Data retention | [N] months | [?] |

---

## 📝 ADR (Architecture Decision Records)

| ADR | Quyết định | Lý do | Ngày |
|---|---|---|---|
| ADR-001 | [Quyết định] | [Lý do] | [Date] |

Xem chi tiết: `docs/ADR/`
