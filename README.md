<div align="center">

<img src="assets/banner.svg" alt="Jaser Kasim — Backend .NET Engineer. ASP.NET Core, PostgreSQL, Redis." width="100%">

Cairo, Egypt (UTC+2) · B.E. Computer Engineering, Nile University · **Open to junior backend roles and contract work**

<p>
  <a href="https://jaser1010.github.io/jaserverse/"><img src="assets/icons/portfolio.svg" width="20" height="20" alt="" align="absmiddle"> Portfolio</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/jaser-kasim-j1k2/"><img src="assets/icons/linkedin.svg" width="20" height="20" alt="" align="absmiddle"> LinkedIn</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://leetcode.com/u/Jaser_Kasim/"><img src="assets/icons/leetcode.svg" width="20" height="20" alt="" align="absmiddle"> LeetCode</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:jaserosama4@gmail.com"><img src="assets/icons/mail.svg" width="20" height="20" alt="" align="absmiddle"> jaserosama4@gmail.com</a>
</p>

</div>

---

I build backend services the way they're meant to ship: clean layer boundaries, a schema I can defend, caching where it actually pays, and tests that run against real infrastructure. My graduation project (A+) graded handwritten exams with Gemini vision and agreed with human markers 90%+ of the time. Right now I'm building an MCP server on top of my social platform API.

### Featured work

**SocialPlus API** — social platform backend · [code](https://github.com/Jaser1010/SocialPlus)

Profiles, posts, follows, comments, bookmarks, notifications, full-text search and safety controls (block / mute / report) across a six-project Clean Architecture solution.
Redis fan-out feed with pagination that survives past the cached window · transactional outbox for background jobs · PostgreSQL `tsvector` search · idempotency keys · health checks and structured logging via Serilog/Seq · integration tests against **real PostgreSQL and Redis through Testcontainers**.
`.NET 10` `EF Core` `PostgreSQL` `Redis` `SignalR` `JWT` `Docker`

**E-Commerce API** — catalog, baskets, orders, payments · [code](https://github.com/Jaser1010/E-Commerce.Web)

Specification-pattern querying for filtering, sorting and paging; a `[RedisCache]` action filter that makes response caching declarative; Unit of Work over a generic repository; Stripe payment intents; RFC 7807 `ProblemDetails` on every error path.
`.NET` `Onion Architecture` `SQL Server` `Redis` `Stripe`

**Gym Management System** — day-to-day operations for a gym · [code](https://github.com/Jaser1010/gym-management-system)

Members, trainers, plans, memberships, sessions, bookings and health records, with role-based access for Admin / Trainer / Member on a strict Presentation / BLL / DAL split.
`.NET` `ASP.NET Core MVC` `EF Core` `SQL Server` `Bootstrap`

**Qayyim** — automated exam grading · graduation project, **A+** · [case study](https://jaser1010.github.io/jaserverse/)

Scanned answer sheets in, scored and annotated results out. Gemini reads the PDF directly — no OCR stage — with a JSON-Schema-constrained response re-validated on my side, queued workers with retries, and S3 storage. **90%+ agreement with human markers across 1,000+ submissions.**
`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `Gemini` `Next.js` — backend mid-migration from Next.js/Prisma/MySQL

### Currently building

- **SocialPlus-MCP** — an MCP server exposing SocialPlus to AI clients on the official MCP C# SDK v2. Adapter only: tools call the API and never duplicate business logic.
- **Qayyim backend migration** — Spring Boot 4, PostgreSQL, Flyway migrations, Spring Modulith.

### Toolbox

| | |
|---|---|
| **Core** | C# · .NET 10 · ASP.NET Core Web API & MVC · EF Core · LINQ · SQL Server · PostgreSQL · Redis |
| **Production** | Clean/Onion Architecture · Redis caching · Outbox and background jobs · SignalR · JWT & Identity · Docker Compose · Serilog · Scalar/OpenAPI |
| **Testing** | xUnit · FluentAssertions · WebApplicationFactory · Testcontainers |
| **Also** | Dapper · AutoMapper · FluentValidation · Hangfire · Python (OpenCV) · Java · TypeScript · Git |

### Background

- **2025** — Back-End Trainee, Route (Giza): ASP.NET Core APIs with JWT and role-based authorization across 20+ endpoints.
- **Jun 2024 – Jun 2025** — Software Engineering Trainee, A2SV (remote): 500+ algorithm problems across LeetCode and Codeforces.
- **2021 – Jan 2026** — B.E. Computer Engineering, Nile University; graduation project graded A+.
- **398** problems solved on LeetCode · 100 Days badge, 2025.
