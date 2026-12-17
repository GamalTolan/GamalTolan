<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=220&section=header&text=Gamal%20Tolan&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=.NET%20Backend%20Developer%20%7C%20Clean%20Architecture%20%7C%20CQRS&descAlignY=60&descSize=18" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=9B4F96&center=true&vCenter=true&width=720&lines=Hi+there!+I'm+Gamal+%F0%9F%91%8B;.NET+Backend+Developer+%F0%9F%92%BB;Clean+Architecture+%7C+CQRS+%7C+MediatR+%F0%9F%8F%97%EF%B8%8F;Building+Scalable%2C+Maintainable+Systems+%F0%9F%A7%A0" alt="Typing SVG" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/Focus-Backend%20Development-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
<img src="https://img.shields.io/badge/Architecture-Clean%20Architecture-512BD4?style=for-the-badge&labelColor=1a1b27"/>
<img src="https://img.shields.io/badge/Pattern-CQRS%20%2B%20MediatR-0052CC?style=for-the-badge&labelColor=1a1b27"/>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=GamalTolan&label=Profile%20Views&color=9b4f96&style=flat-square" alt="Profile views"/>

</div>

---

<h2 align="center">🚀 About Me</h2>

I'm a **.NET backend developer** and Computer Science student at the **Faculty of Computers and Information, Tanta University**. I care about code that is easy to read, easy to test, and easy to change.

<div align="center">

|  |  |
|:---:|:---|
| 🎯 | Building **backend systems** with **ASP.NET Core** and **Web APIs** |
| 🏛️ | Structuring solutions with **Clean Architecture** and **SOLID** principles |
| ⚡ | Separating reads and writes with **CQRS** and **MediatR** |
| 🧠 | Passionate about **problem solving** and **system design** |
| 📚 | Always learning: **microservices**, **distributed systems**, **performance** |

</div>

---

<h2 align="center">🏛️ How I Structure My Backends</h2>

I design around the **dependency rule**: business logic sits at the center and never depends on frameworks, databases, or UI.

```mermaid
flowchart LR
    Client([Client]) --> API[API Layer<br/>Controllers / Endpoints]
    API -->|Send| MED{{MediatR<br/>Pipeline}}
    MED --> VAL[Validation<br/>Behavior]
    VAL --> LOG[Logging<br/>Behavior]
    LOG --> CMD[Command Handler<br/>writes]
    LOG --> QRY[Query Handler<br/>reads]
    CMD --> DOM[(Domain<br/>Entities and Rules)]
    QRY --> DOM
    CMD --> INF[Infrastructure<br/>EF Core / SQL Server]
    QRY --> INF
```

| Layer | Responsibility |
|:---|:---|
| **Domain** | Entities, value objects, domain rules. No external dependencies. |
| **Application** | Use cases as **Commands** and **Queries**, MediatR handlers, validators, DTOs, interfaces. |
| **Infrastructure** | EF Core, repositories, external services, identity, email. |
| **API / Presentation** | Thin controllers, authentication, filters, Swagger. |

### 🧩 CQRS with MediatR in practice

```csharp
// Command: changes state
public record CreateOrderCommand(Guid CustomerId, List<OrderItemDto> Items)
    : IRequest<Result<Guid>>;

public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, Result<Guid>>
{
    private readonly IOrderRepository _orders;
    private readonly IUnitOfWork _uow;

    public CreateOrderHandler(IOrderRepository orders, IUnitOfWork uow)
        => (_orders, _uow) = (orders, uow);

    public async Task<Result<Guid>> Handle(CreateOrderCommand request, CancellationToken ct)
    {
        var order = Order.Create(request.CustomerId, request.Items);
        await _orders.AddAsync(order, ct);
        await _uow.SaveChangesAsync(ct);
        return Result.Success(order.Id);
    }
}

// Query: reads state, never modifies it
public record GetOrderByIdQuery(Guid Id) : IRequest<OrderDto?>;
```

> **Why it matters:** small, focused handlers keep each use case isolated, testable, and independent. Cross-cutting concerns like validation, logging, and caching plug in as **MediatR pipeline behaviors** instead of leaking into business code.

---

<h2 align="center">🛠️ Tech Stack</h2>

<h3 align="center">🧠 Core Languages</h3>
<p align="center">
  <img src="https://img.shields.io/badge/C%23-9B4F96?style=for-the-badge&logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=ffdd54"/>
</p>

<h3 align="center">🌐 Backend (.NET Ecosystem)</h3>
<p align="center">
  <img src="https://img.shields.io/badge/ASP.NET_Core_MVC-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Web_API-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/EF_Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/LINQ-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/SignalR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/MediatR-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/JWT-FB015B?style=for-the-badge&logo=jsonwebtokens&logoColor=white"/>
</p>

<h3 align="center">🏗️ Architecture and Patterns</h3>
<p align="center">
  <img src="https://img.shields.io/badge/Clean_Architecture-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/CQRS-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/MediatR_Pipeline-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/SOLID-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/Design_Patterns-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/Onion_Architecture-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/N--Tier-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/Repository_%2B_Unit_of_Work-9B4F96?style=for-the-badge&labelColor=1a1b27"/>
</p>

<h3 align="center">🗄️ Database</h3>
<p align="center">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white"/>
</p>

<h3 align="center">🎨 Frontend</h3>
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white"/>
  <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white"/>
</p>

<h3 align="center">🔄 Methodologies and Tools</h3>
<p align="center">
  <img src="https://img.shields.io/badge/Agile_/_Scrum-0052CC?style=for-the-badge&logo=jira&logoColor=white"/>
  <img src="https://img.shields.io/badge/SDLC-0052CC?style=for-the-badge&labelColor=1a1b27"/>
  <img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white"/>
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/>
  <img src="https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black"/>
</p>

---

<h2 align="center">⚡ Developer Snapshot</h2>

<div align="center">

<table>
<tr>
<td align="center" width="50%">

### 🎯 What I Do

Design and build **scalable .NET backends**
using **Clean Architecture**, **CQRS**, and **MediatR**,
turning complex problems into **clean solutions**.

</td>
<td align="center" width="50%">

### 💡 Philosophy

> *"Clean code always looks like it was written*
> *by someone who cares."*

</td>
</tr>
</table>

### 🔭 Currently Focused On

| 🔥 Building | 📚 Learning | 🎯 Goal |
|:---:|:---:|:---:|
| **.NET Web APIs** | **System Design** | **Scalable Architecture** |
| **Clean Architecture + CQRS** | **Microservices** | **Production-Ready Code** |

</div>

---

<h2 align="center">📌 Featured Projects</h2>

<!-- Replace the repo names below with your own, or pin repos on your profile instead. -->

<div align="center">

<a href="https://github.com/GamalTolan/YOUR-REPO-1">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=GamalTolan&repo=YOUR-REPO-1&theme=tokyonight&hide_border=true" />
</a>
<a href="https://github.com/GamalTolan/YOUR-REPO-2">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=GamalTolan&repo=YOUR-REPO-2&theme=tokyonight&hide_border=true" />
</a>

</div>

---

<h2 align="center">📊 GitHub Stats</h2>

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=GamalTolan&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=GamalTolan&layout=compact&theme=tokyonight&hide_border=true" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=GamalTolan&theme=tokyonight&hide_border=true" />

</div>

---

<h2 align="center">🌐 Let's Connect</h2>

<p align="center">
  Open to collaboration, internships, and backend engineering opportunities.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/GamalTolan" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="mailto:gamaltolan4@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
  <a href="https://github.com/GamalTolan" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>
</p>

<div align="center">

### 💭 Random Dev Quote

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Dev Quote"/>

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" width="100%"/>
