<p align="center">
  <img src="./assets/banner.svg" width="100%" alt="Harshad Rawat - Java Backend Developer - 3D Minecraft world" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/harshad-rawat-011406292"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:harshadrawat157@gmail.com"><img src="https://img.shields.io/badge/EMAIL-WHISPER_ME-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://drive.google.com/file/d/1Xgpc4VQ2NeM81n5LkFrjUALpZd2zvHPE/view?usp=drive_link"><img src="https://img.shields.io/badge/RESUME-OPEN_BOOK-2EA44F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"/></a>
  <a href="https://leetcode.com/u/Harshad_Rawat12/"><img src="https://img.shields.io/badge/LEETCODE-271_SOLVED-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode"/></a>
</p>

<img src="./assets/divider-grass.svg" width="100%" alt="" />

<img src="./assets/h-player.svg" width="100%" alt="Player Profile" />
<p align="center">
  <img src="./assets/player.svg" width="100%" alt="Player card: Harshad Rawat, Java Backend Developer - Spring Boot, Redis, RabbitMQ, JWT, MySQL, Docker, GitHub Actions" />
</p>

<img src="./assets/h-hotbar.svg" width="100%" alt="Hotbar - Tech Stack" />
<p align="center">
  <img src="./assets/hotbar.svg" width="100%" alt="Tech stack hotbar: Java 17, Spring Boot, Security, Redis, RabbitMQ, MySQL, Docker, CI/CD, Spring AI" />
</p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,react,mysql,redis,rabbitmq,docker,githubactions,git,postman,intellij&perline=11" alt="Tech stack icons" />
</p>

<img src="./assets/divider-grass.svg" width="100%" alt="" />

<img src="./assets/h-terrain.svg" width="100%" alt="3D Overworld Terrain - Live Contributions" />

<!-- Generated daily by .github/workflows/profile-3d.yml (run it once manually: Actions > GitHub-Profile-3D-Contrib > Run workflow) -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-3d-contrib/profile-night-green.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./profile-3d-contrib/profile-green.svg" />
    <img alt="3D GitHub contribution terrain" src="./profile-3d-contrib/profile-night-green.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=HarshadRawat&show_icons=true&hide_border=true&bg_color=1B1B1B&title_color=55FF55&icon_color=FFAA00&text_color=FFFFFF&ring_color=55FF55&include_all_commits=true&custom_title=Player%20Stats" height="170" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=HarshadRawat&layout=compact&hide_border=true&bg_color=1B1B1B&title_color=55FF55&text_color=FFFFFF&custom_title=Ore%20Veins%20(Top%20Languages)" height="170" alt="Top languages" />
</p>

<img src="./assets/divider-grass.svg" width="100%" alt="" />

<img src="./assets/h-builds.svg" width="100%" alt="Featured Builds - World Saves" />

### 🧱 Build #1: [LifeLink](https://github.com/HarshadRawat/lifelink-blood-donor-system) — Emergency Blood Donor Response Platform

<p align="center">
  <a href="https://github.com/HarshadRawat/lifelink-blood-donor-system">
    <img src="./assets/card-lifelink.svg" width="100%" alt="LifeLink: 9.3x faster donor matching, row-level locking, RabbitMQ alerts, JWT security" />
  </a>
</p>

`Java 17` `Spring Boot 4` `React` `MySQL` `Redis` `RabbitMQ` `WebSocket (STOMP)` `Docker` `GitHub Actions`

> **World Lore:** *Hospitals trigger a crimson emergency beacon and compatible donors nearby get alerted in real time.*

- **⚡ 9.3x faster matching** (`116 ms → 12.5 ms` median) on 100,000 donors using a two-tier approach: an indexed bounding-box query in MySQL, then exact Haversine distance in the JVM. Benchmark method and results are in [`docs/BENCHMARK.md`](https://github.com/HarshadRawat/lifelink-blood-donor-system/blob/main/docs/BENCHMARK.md).
- **🔒 Prevents over-fulfilment** when many donors accept at once using `SELECT ... FOR UPDATE` row locking. Verified with a 32-thread concurrency test.
- **📡 Redstone event-driven alerts** through RabbitMQ with retry backoff and a dead-letter queue, pushed to donors over STOMP WebSockets.
- **🛡️ Security hardening:** 15-minute JWTs, BCrypt encryption, refresh-token rotation with reuse detection, account lockout, role-based access (Donor / Hospital / Admin), and consent-based contact sharing.
- **📘 Engineering blueprints:** 22 Architecture Decision Records, 250+ backend tests, CI with coverage and Trivy scanning, and Flyway migrations.

<p align="left">
  <a href="https://lifelink-blood-donor-system.vercel.app"><img src="https://img.shields.io/badge/ENTER_WORLD-LIVE_DEMO-5D8731?style=for-the-badge" alt="Live Demo"/></a>
  <a href="https://lifelink-blood-donor-system.onrender.com/swagger-ui.html"><img src="https://img.shields.io/badge/CRAFTING_BOOK-API_DOCS-7F7F7F?style=for-the-badge" alt="API Docs"/></a>
  <a href="https://github.com/HarshadRawat/lifelink-blood-donor-system/blob/main/DECISIONS.md"><img src="https://img.shields.io/badge/LORE-DESIGN_DECISIONS-8B5A2B?style=for-the-badge" alt="Design Decisions"/></a>
  <a href="https://github.com/HarshadRawat/lifelink-blood-donor-system"><img src="https://img.shields.io/badge/WORLD_SAVE-SOURCE_CODE-2B2B2B?style=for-the-badge&logo=github" alt="Source Code"/></a>
</p>

<img src="./assets/divider-nether.svg" width="100%" alt="" />

### 🧱 Build #2: [HelpDesk](https://github.com/HarshadRawat/helpdesk-backend) — IT Ticket Management System

<p align="center">
  <a href="https://github.com/HarshadRawat/helpdesk-backend">
    <img src="./assets/card-helpdesk.svg" width="100%" alt="HelpDesk: role-based access, optimistic locking, SLA tracking, audit trail" />
  </a>
</p>

`Java` `Spring Boot` `Spring Security` `JWT` `JPA/Hibernate` `MySQL`

> **World Lore:** *A role-based IT command fortress with dedicated workspaces for employees, IT agents, and admins.*

- **🔑 Role-based permissions:** JWT authentication with BCrypt, role-based access (`CUSTOMER` / `AGENT` / `ADMIN`), and ownership checks.
- **⚙️ Concurrency & SLA redstone logic:** Ticket lifecycle with controlled status transitions, SLA tracking, and **optimistic locking** returning `409 Conflict` when two agents edit the same ticket simultaneously.
- **🧾 Command-block audit trail:** Admin audit trail with before/after diffs, pagination, filtering, and centralized exception handling.
- **🚀 Server deployment:** Refresh-token flow for stateless sessions, deployed on Railway and documented in Swagger UI.

<p align="left">
  <a href="https://github.com/HarshadRawat/helpdesk-backend"><img src="https://img.shields.io/badge/WORLD_SAVE-BACKEND_REPO-2B2B2B?style=for-the-badge&logo=github" alt="Backend Repo"/></a>
  <a href="https://harshadrawat.github.io/helpdesk-frontend/"><img src="https://img.shields.io/badge/ENTER_WORLD-LIVE_APP-5D8731?style=for-the-badge" alt="Live App"/></a>
  <a href="https://helpdesk-backend-production-7f4522ed.up.railway.app/swagger-ui/index.html"><img src="https://img.shields.io/badge/CRAFTING_BOOK-SWAGGER-7F7F7F?style=for-the-badge" alt="Swagger"/></a>
</p>

<img src="./assets/divider-nether.svg" width="100%" alt="" />

### 🧱 Build #3: [LedgerFlow](https://github.com/Bean-Pay/LedgerFlow) — Payments, Ledger & Reconciliation Platform

<p align="center">
  <a href="https://github.com/Bean-Pay/LedgerFlow">
    <img src="./assets/card-ledgerflow.svg" width="100%" alt="LedgerFlow: payments, double-entry ledger, AI-assisted reconciliation with Spring AI" />
  </a>
</p>

`Java` `Spring Boot` `Spring AI` `Payments` `Ledger` `Reconciliation`

> **World Lore:** *An emerald-and-gold financial vault powering payments, double-entry ledger tracking, and automated reconciliation with Spring AI.*

- **💎 Payments & Ledger Engine:** Built with **Spring Boot** to handle payment flows, transaction recording, and consistent ledger accounting.
- **🤖 AI-Powered Reconciliation:** Integrates **Spring AI** to streamline ledger checks and reconciliation workflows.
- **🚧 Status:** Active collaborative build under **Bean-Pay**.

<p align="left">
  <a href="https://github.com/Bean-Pay/LedgerFlow"><img src="https://img.shields.io/badge/WORLD_SAVE-LEDGERFLOW_REPO-2B2B2B?style=for-the-badge&logo=github" alt="LedgerFlow Repo"/></a>
</p>

<img src="./assets/divider-grass.svg" width="100%" alt="" />

<img src="./assets/h-adv.svg" width="100%" alt="Advancements" />
<p align="center">
  <img src="./assets/advancements.svg" width="100%" alt="Advancements: Diamonds, Cover Me With Diamonds, Redstone Engineer, Enchanter, Librarian, Free the End" />
</p>

<p align="center">
  <a href="https://leetcode.com/u/Harshad_Rawat12/"><img src="https://img.shields.io/badge/LEETCODE-Harshad__Rawat12-FFA116?style=for-the-badge&logo=leetcode&logoColor=white" alt="LeetCode Profile"/></a>
  <img src="https://img.shields.io/badge/ACHIEVEMENT_UNLOCKED-271_PROBLEMS_SOLVED-5D8731?style=for-the-badge" alt="271 Problems Solved"/>
</p>

<img src="./assets/h-chat.svg" width="100%" alt="Server Chat - Contact" />
<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="Nether portal and server chat: Harshad Rawat is open to work" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/harshad-rawat-011406292"><img src="https://img.shields.io/badge/LINKEDIN-MESSAGE_ME-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:harshadrawat157@gmail.com"><img src="https://img.shields.io/badge/EMAIL-harshadrawat157@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://drive.google.com/file/d/1Xgpc4VQ2NeM81n5LkFrjUALpZd2zvHPE/view?usp=drive_link"><img src="https://img.shields.io/badge/RESUME-OPEN_BOOK-2EA44F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"/></a>
</p>
