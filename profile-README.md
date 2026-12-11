### Hi, I'm Shailendra (Shailu) 👋

Backend engineer in the making. I build **Java / Spring Boot** services the way production teams do: ADRs before code, CI that blocks merges, secrets scanning, and tests that prove the hard parts (ordering, auth, failure modes).

**2025 Computer Engineering grad · India · open to SDE-1 / backend roles**

---

#### 🔨 What I'm building

**[ChatConnect](https://github.com/shailendrabhosale/Chat-Connect)**: a real-time chat platform built as Spring Cloud microservices.
- Gateway + auth-service + chat-service, database-per-service on PostgreSQL, Flyway migrations
- RS256 JWT with JWKS, rotating refresh tokens in HttpOnly cookies, login throttling, RFC 7807 errors
- Message ordering enforced in the database (gapless per-conversation sequence, idempotent client message ids)
- GitHub Actions: changed-module build matrix, gitleaks, a single required merge gate
- 13 Architecture Decision Records · 185 tests (JUnit 5, Testcontainers)
- Roadmap: Kafka outbox, gRPC, WebSockets at scale, Redis, Elasticsearch, Kubernetes, Prometheus/Grafana/Jaeger

#### 🧰 Stack

| | |
|---|---|
| **Backend** | Java 17/21, Spring Boot 3, Spring Cloud Gateway, Spring Security (JWT, OAuth2), JPA/Hibernate, REST, gRPC, Kafka, WebSockets |
| **Data** | PostgreSQL, MySQL, MongoDB, Redis |
| **Testing** | JUnit 5, Mockito, Testcontainers |
| **DevOps** | Docker, Docker Compose, GitHub Actions, Azure (AZ-900 certified) |
| **Frontend** | React, Vite, TypeScript, Astro, Tailwind |

#### 📌 Other work
- **Campus Connect**: event management system (Spring Boot, JPA, MongoDB, React, JWT + RBAC), deployed on Azure
- **[Pritam Tours](https://github.com/shailendrabhosale/pritam-tours)**: production site for a travel business (Astro, PHP 8 enquiry API, Vitest, Playwright, Lighthouse CI, automated deploys)
- **[PoseAlign](https://github.com/shailendrabhosale/PoseAlign)**: final-year project, real-time yoga posture correction with MediaPipe + OpenCV + an ML classifier

#### 📫 Reach me
[Portfolio](https://shailu.is-a.dev) · [LinkedIn](https://www.linkedin.com/in/shailendrabhosale) · shailu.codes@gmail.com
