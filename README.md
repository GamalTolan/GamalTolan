<h1 align="center">Hi 👋, I'm Gamal Tolan</h1>

<p align="center">🌿 &nbsp;☕ &nbsp;💻 &nbsp;📚 &nbsp;🌙</p>

<h3 align="center"><i>.NET Backend Developer</i></h3>

<p align="center">
  I'm a Computer Science student at the <b>Faculty of Computers and Information, Tanta University</b> 🇪🇬<br>
  I love turning messy problems into <b>calm, clean, scalable backend systems</b>,<br>
  built with <b>ASP.NET Core</b> and structured around <b>Clean Architecture</b>, <b>CQRS</b>, and <b>MediatR</b>.<br><br>
  I believe good code should feel like a tidy, welcoming room:<br>
  <b>easy to read, easy to test, and easy to grow</b> 🏡
</p>

<div align="center">
  <img src="https://skillicons.dev/icons?i=cs,dotnet,cpp,py,html,css,bootstrap" alt="Core Languages and Frameworks" />
  <br><br>
  <img src="https://skillicons.dev/icons?i=visualstudio,vscode,git,github,postman,swagger" alt="Development Tools" />
</div>

<br>

<img align="right" alt="Coding" width="400" src="https://user-images.githubusercontent.com/74038190/229223263-cf2e4b07-2615-4f87-9c38-e37600f8381a.gif">

- 🔭 I'm currently building **.NET Web APIs** with **Clean Architecture**
- 🏛️ I design with **Clean Architecture**, **CQRS**, and **MediatR**
- 💬 Ask me about **C#, ASP.NET Core, EF Core, SQL Server, and Clean Architecture**
- ⚡ My philosophy: *"Clean code always looks like it was written by someone who cares."*

<br clear="right">

---

<h3 align="center">Connect with me</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/GamalTolan" target="_blank" rel="noopener noreferrer">
    <img src="https://raw.githubusercontent.com/rahuldkjain/github-profile-readme-generator/master/src/images/icons/Social/linked-in-alt.svg" alt="LinkedIn" height="40" valign="middle" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="mailto:gamaltolan4@gmail.com" target="_blank" rel="noopener noreferrer">
    <img src="https://cdn.simpleicons.org/gmail/EA4335" alt="Gmail" height="40" valign="middle" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/GamalTolan" target="_blank" rel="noopener noreferrer">
    <img src="https://skillicons.dev/icons?i=github" alt="GitHub" height="40" valign="middle" />
  </a>
</p>

---

### Languages and Tools

| Category | Stack |
| :--- | :--- |
| **Languages** | <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=cs,cpp,py" alt="Languages" /></a> |
| **Backend (.NET)** | ![ASP.NET Core MVC](https://img.shields.io/badge/ASP.NET_Core_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![Web API](https://img.shields.io/badge/Web_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![EF Core](https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![LINQ](https://img.shields.io/badge/LINQ-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![MediatR](https://img.shields.io/badge/MediatR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-FB015B?style=for-the-badge&logo=jsonwebtokens&logoColor=white) |
| **Architecture and Design** | ![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-9B4F96?style=for-the-badge&labelColor=1a1b27) ![CQRS](https://img.shields.io/badge/CQRS-9B4F96?style=for-the-badge&labelColor=1a1b27) ![MediatR](https://img.shields.io/badge/MediatR-9B4F96?style=for-the-badge&labelColor=1a1b27) ![SOLID](https://img.shields.io/badge/SOLID-9B4F96?style=for-the-badge&labelColor=1a1b27) ![Design Patterns](https://img.shields.io/badge/Design_Patterns-9B4F96?style=for-the-badge&labelColor=1a1b27) ![Onion Architecture](https://img.shields.io/badge/Onion_Architecture-9B4F96?style=for-the-badge&labelColor=1a1b27) ![N-Tier](https://img.shields.io/badge/N--Tier-9B4F96?style=for-the-badge&labelColor=1a1b27) |
| **Database** | ![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white) |
| **Frontend** | <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=html,css,bootstrap" alt="Frontend" /></a> |
| **Tools and Methodologies** | <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=visualstudio,vscode,git,github,postman,swagger" alt="Tools and Methodologies" /></a> |

---

### How I Structure a Request

```mermaid
flowchart LR
  A[Client / Swagger] --> B[ASP.NET Core API]
  B --> C[MediatR Pipeline]
  C --> D[CQRS Handler]
  D --> E[(SQL Server / EF Core)]
  C -.-> F[SignalR Events]
```

### Backend Standards I Care About

- **Boundaries first:** Keep domain rules independent of EF Core, controllers, and transport concerns.
- **Predictable data access:** Explicit projections, cancellation support, and clean indexing in SQL Server.
- **Observable failures:** Consistent error contracts, validation pipelines, and auth checks at the edge.

### Trade-Offs I Think About

| Decision | Default Choice | When I Reconsider |
| :--- | :--- | :--- |
| **CQRS + MediatR** | Medium/large write-heavy domains | Simple CRUD apps where indirection adds noise |
| **SignalR** | Live notifications & updates | Low-frequency polling or strict stateless edges |

### Currently Exploring

- **Distributed reliability:** Outbox pattern, idempotency keys, and background workers
- **Testing depth:** Integration testing APIs and database migrations cleanly
- **Performance:** Query profiling, caching strategies, and payload shaping

---

### Open To

Backend engineering roles, internships, and technical discussions around **C#**, **ASP.NET Core**, **Clean Architecture**, and **SQL Server**.
