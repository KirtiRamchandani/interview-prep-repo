# Full Stack Engineering Interview Guide

[← Roles](./README.md) · [← README](../README.md)

> Combines frontend + backend + integration. Common at startups and mid-size companies.

---

## Interview structure

| Round | Topics | Prep |
|-------|--------|------|
| Frontend coding | JS/TS, React, DOM | [Frontend guide](./frontend.md) |
| Backend coding | APIs, SQL, DSA | [Backend guide](./backend.md) |
| Full stack design | End-to-end architecture | [System Design](../system-design/README.md) |
| Take-home | CRUD app, auth, deployment | Build 2 portfolio projects |
| Behavioral | [Behavioral](../behavioral/README.md) | STAR stories |

---

## Full stack topics (40 questions)

| # | Question |
|---|----------|
| 1 | How does a browser request reach your API and back? |
| 2 | Design a CRUD app architecture (React + Node + PostgreSQL) |
| 3 | Authentication flow: login → JWT → protected routes |
| 4 | Session-based vs token-based auth |
| 5 | How to handle CORS in full stack apps |
| 6 | SSR vs CSR — when to use Next.js SSR |
| 7 | REST API design for a todo app |
| 8 | Database schema design for e-commerce |
| 9 | File upload flow: client → API → S3 |
| 10 | WebSocket chat implementation |
| 11 | Real-time updates: polling vs SSE vs WebSocket |
| 12 | State management across frontend and backend |
| 13 | Error handling: client vs server |
| 14 | Input validation on both layers |
| 15 | Environment variables and secrets management |
| 16 | Docker setup for full stack app |
| 17 | CI/CD pipeline for monorepo |
| 18 | Database migrations in production |
| 19 | Caching strategy: Redis + CDN |
| 20 | Rate limiting at API gateway |
| 21 | Pagination implementation end-to-end |
| 22 | Search feature: frontend debounce + backend query |
| 23 | Role-based access control (RBAC) |
| 24 | Multi-tenant architecture basics |
| 25 | Payment integration (Stripe) flow |
| 26 | Email notification system design |
| 27 | Background jobs: queue + worker |
| 28 | Logging and monitoring setup |
| 29 | API versioning in production |
| 30 | Testing pyramid: unit, integration, e2e |
| 31 | Monorepo vs polyrepo |
| 32 | GraphQL vs REST for full stack |
| 33 | TypeScript shared types between FE/BE |
| 34 | ORM vs raw SQL trade-offs |
| 35 | N+1 problem in ORM context |
| 36 | Optimistic UI updates |
| 37 | Offline-first architecture |
| 38 | SEO considerations for SPAs |
| 39 | Performance: lazy loading + API caching |
| 40 | Security checklist for full stack apps |

---

## Coding (combined list)

### Frontend essentials (15)
→ See [Frontend guide — Coding problems](./frontend.md#coding-problems-frontend-relevant)

### Backend essentials (15)
→ See [Backend guide — Coding problems](./backend.md#coding-problems-backend-focused)

### DSA core (20)
→ [Master List](../coding/MASTER-LIST.md) problems 1–40, 45, 34, 9, 18, 19

---

## System design (full stack scope)

| # | Design | Key integration points |
|---|--------|---------------------|
| 1 | Todo app with auth | JWT, CRUD, PostgreSQL |
| 2 | E-commerce platform | Cart, payments, inventory |
| 3 | Social media feed | Fan-out, cache, CDN |
| 4 | Real-time chat | WebSocket, message queue |
| 5 | URL shortener | Hash, redirect, analytics |

→ Full list: [System Design](../system-design/README.md)

---

## Portfolio project ideas

| Project | Skills demonstrated |
|---------|---------------------|
| Task manager with teams | Auth, RBAC, real-time, PostgreSQL |
| Blog with CMS | SSR, markdown, search, CDN |
| E-commerce MVP | Stripe, inventory, admin panel |
| Chat application | WebSocket, Redis pub/sub |
| Analytics dashboard | Data viz, API aggregation, caching |

---

## Best resources

| Resource | Link |
|----------|------|
| Frontend guide | [frontend.md](./frontend.md) |
| Backend guide | [backend.md](./backend.md) |
| System Design | [system-design/](../system-design/README.md) |
| Full stack open source | [awesome-coding-projects](https://github.com/ashishps1/awesome-coding-projects) |
