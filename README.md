<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=5D8731&height=160&section=header&text=HARSHAD%20RAWAT&fontSize=52&fontColor=FFD700&fontAlignY=45&desc=JAVA%20BACKEND%20DEVELOPER%20%E2%80%A2%20SPRING%20BOOT%20%E2%80%A2%20DISTRIBUTED%20SYSTEMS&descAlignY=72&descSize=16&descColor=FFFFFF" width="100%" alt="Harshad Rawat Banner" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/CLASS-JAVA_BACKEND_DEVELOPER-5D8731?style=for-the-badge&logo=openjdk&logoColor=white" alt="Class" />
  <img src="https://img.shields.io/badge/BIOME-BENGALURU,_INDIA-7F7F7F?style=for-the-badge" alt="Biome" />
  <img src="https://img.shields.io/badge/STATUS-OPEN_TO_SDE_/_JAVA_ROLES-4AEDD9?style=for-the-badge&labelColor=2B2B2B" alt="Status" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/harshad-rawat-011406292"><img src="https://img.shields.io/badge/LINKEDIN-CONNECT-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:harshadrawat157@gmail.com"><img src="https://img.shields.io/badge/EMAIL-WHISPER_ME-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://drive.google.com/file/d/1Xgpc4VQ2NeM81n5LkFrjUALpZd2zvHPE/view?usp=drive_link"><img src="https://img.shields.io/badge/RESUME-OPEN_BOOK-2EA44F?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume"/></a>
</p>

---

## 🧭 Spawn Point // About Me

<pre>
> [PLAYER]    Harshad Rawat
> [SPECIALTY] Spring Boot · REST APIs · Distributed Systems Basics
> [HP]        ❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️  100% Backend Focus
> [XP BAR]    ████████████████░░░░  Always Benchmarking & Iterating
</pre>

I build backend systems that handle the hard parts: **concurrency, security, and real-time delivery**. I write down why I made each design decision and measure the results instead of guessing.

---

## 🏰 Featured Builds // World Saves

### ❤️ [LifeLink](https://github.com/HarshadRawat/lifelink-blood-donor-system) — Emergency Blood Donor Response Platform
`Java 17` `Spring Boot 4` `MySQL` `Redis` `RabbitMQ` `WebSocket (STOMP)` `Docker` `GitHub Actions`

> *Hospitals raise an emergency request and compatible donors nearby get alerted in real time.*

- **⚡ 9.3x faster matching** (116 ms → 12.5 ms median) on 100,000 donors, using a two-tier approach: an indexed bounding-box query in MySQL, then exact Haversine distance in the JVM. Benchmark method and results are in [`docs/BENCHMARK.md`](https://github.com/HarshadRawat/lifelink-blood-donor-system/blob/main/docs/BENCHMARK.md).
- **🔒 Prevents over-fulfilment** when many donors accept at once, using `SELECT ... FOR UPDATE` row locking. Verified with a 32-thread concurrency test.
- **📡 Event-driven alerts** through RabbitMQ with retry backoff and a dead-letter queue, pushed to donors over STOMP WebSockets.
- **🛡️ Security hardening:** 15-minute JWTs, refresh-token rotation with reuse detection, account lockout, and consent-based contact sharing.
- **📘 Engineering practice:** 22 Architecture Decision Records, 250+ backend tests, CI with coverage and Trivy scanning, and Flyway migrations.

[![Live Demo](https://img.shields.io/badge/ENTER_WORLD-LIVE_DEMO-5D8731?style=for-the-badge)](https://lifelink-blood-donor-system.vercel.app)
[![API Docs](https://img.shields.io/badge/CRAFTING_BOOK-API_DOCS-7F7F7F?style=for-the-badge)](https://lifelink-blood-donor-system.onrender.com/swagger-ui.html)
[![Design Decisions](https://img.shields.io/badge/LORE-DESIGN_DECISIONS-8B5A2B?style=for-the-badge)](https://github.com/HarshadRawat/lifelink-blood-donor-system/blob/main/DECISIONS.md)

---

### 📜 [HelpDesk](https://github.com/HarshadRawat/helpdesk-backend) — IT Ticket Management System
`Java` `Spring Boot` `Spring Security` `JWT` `JPA/Hibernate` `MySQL`

> *REST API for an ITSM portal with role-based workspaces for employees, IT agents, and admins.*

- **🔑 Access control:** JWT authentication with BCrypt, role-based access (`CUSTOMER` / `AGENT` / `ADMIN`), and ownership checks.
- **⚙️ Concurrency & workflow:** Ticket lifecycle with controlled status transitions, SLA tracking, and **optimistic locking** that returns `409 Conflict` when two agents edit the same ticket.
- **🧾 Auditability:** Admin audit trail with before/after diffs, pagination, filtering, and centralized exception handling.
- **🚀 Deployment:** Refresh-token flow for stateless sessions, with the API deployed on Railway and documented in Swagger UI.

[![Backend Repo](https://img.shields.io/badge/SOURCE-BACKEND_REPO-2B2B2B?style=for-the-badge&logo=github)](https://github.com/HarshadRawat/helpdesk-backend)
[![Live App](https://img.shields.io/badge/ENTER_WORLD-LIVE_APP-5D8731?style=for-the-badge)](https://harshadrawat.github.io/helpdesk-frontend/)
[![Swagger](https://img.shields.io/badge/CRAFTING_BOOK-SWAGGER-7F7F7F?style=for-the-badge)](https://helpdesk-backend-production-7f4522ed.up.railway.app/swagger-ui/index.html)

---

## 🎒 Inventory // Tech Stack

| Slot | Equipped Items |
| :--- | :--- |
| **⛏️ Languages** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) |
| **🔴 Redstone (Backend)** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white) ![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white) |
| **📦 Chests & Hoppers (Data)** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white) |
| **🛠️ Crafting Table (DevOps)** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white) |
| **📖 Enchantments (Core CS)** | `Data Structures & Algorithms` · `OOP` · `DBMS` · `Computer Networks` · `System Design Fundamentals` |

---

## 🏆 Achievements & XP // Problem Solving

[![LeetCode](https://img.shields.io/badge/LEETCODE-Harshad__Rawat12-FFA116?style=for-the-badge&logo=leetcode&logoColor=white)](https://leetcode.com/u/Harshad_Rawat12/)
![Problems Solved](https://img.shields.io/badge/ACHIEVEMENT_UNLOCKED-271_PROBLEMS_SOLVED-5D8731?style=for-the-badge)

---

## 🎓 Training Grounds // Education

**Bachelor of Engineering in Computer Science & Engineering**  
Acharya Institute of Technology · `2023 – 2027`

---

## 📋 Active Quest Log // Currently

- [ ] Deepening system design: caching, message queues, and consistency trade-offs
- [ ] Adding the Transactional Outbox pattern to **LifeLink**
- [ ] Grinding DSA quests on **LeetCode**

---

## 💬 Server Chat // Let's Talk

<pre>
&lt;System&gt; Harshad Rawat joined the server.
&lt;Harshad&gt; Looking for Software Development Engineer / Java Backend roles!
&lt;Harshad&gt; /msg LinkedIn or /mail harshadrawat157@gmail.com to connect.
</pre>

<p align="left">
  <a href="https://www.linkedin.com/in/harshad-rawat-011406292"><img src="https://img.shields.io/badge/LINKEDIN-MESSAGE_ME-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:harshadrawat157@gmail.com"><img src="https://img.shields.io/badge/EMAIL-harshadrawat157@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>
