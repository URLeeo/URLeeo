<a href="https://github.com/URLeeo">
  <img src="assets/header.svg" width="100%" alt="Aslan Mammadzada — Backend Developer, C# / .NET" />
</a>

<p>
  <a href="https://www.linkedin.com/in/aslan-mammadzada">LinkedIn</a> ·
  <a href="mailto:mammadzadaaslan05@gmail.com">mammadzadaaslan05@gmail.com</a> ·
  Baku, Azerbaijan
</p>

I build backend services in **C# and ASP.NET Core**: REST APIs, auth flows, EF Core data layers, and the boring parts that keep them fast under load. I've been doing it commercially since mid-2025.

I'm also a final-year Information Security student and in the Technion Red Team program, so I read my own code the way an attacker would. Backend comes first; security is how I check it.

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services
    .AddDbContext<AppDbContext>(o => o.UseNpgsql(cs))   // or SQL Server
    .AddStackExchangeRedisCache(o => o.Configuration = redis)
    .AddMediatR(cfg => cfg.RegisterServicesFromAssembly(typeof(Program).Assembly))
    .AddValidatorsFromAssemblyContaining<Program>();

builder.Services.AddAuthentication().AddJwtBearer();     // + refresh tokens, RBAC

var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
app.MapGroup("/api").RequireAuthorization();
app.Run();                                               // this is most of my day
```

### Work

| | |
|---|---|
| **Kronos Enterprises** · Software Developer<br><sub>Dec 2025 – Feb 2026 · remote contract</sub> | Backend for an international sports-event platform in Abu Dhabi. Logged the badge-generation path, found the slow DB lookups, fixed the queries and added Redis caching: **20 min → 13 min (−35%)**. Throttled bulk generation so Azure queues stayed stable during live events, and moved routine rule changes into config. |
| **RB Group of Companies** · Backend Developer<br><sub>Jul 2025 – Nov 2025</sub> | Rebuilt a legacy app in **3 weeks**, splitting 15+ endpoints into modular services. Real-time chat and video calls with SignalR, vacancy management, dynamic filters, and distance-based job search. Reworked validation and exception handling; fixed the CORS issues that were breaking the frontend. |
| **INNOWAY Academy** · Backend Intern → Instructor<br><sub>Jun 2025 – Aug 2025</sub> | Built .NET / EF Core features with Redis, RabbitMQ and Kafka, then taught the same material: SOLID, Clean Architecture, code review. |

### Projects

**.NET**

| Project | What it does | Stack |
|---|---|---|
| [**Nexora**](https://github.com/URLeeo/Nexora.Web) | Multi-tenant business management. Per-org data isolation, Owner/Staff roles, automatic stock movements on orders, Excel bulk import, soft deletes via global query filters. | .NET 10 · MVC · EF Core 10 · SQL Server · Identity |
| [**AboutMeApp**](https://github.com/URLeeo/AboutMeApp) | Portfolio and CV API in Clean Architecture layers. JWT with refresh tokens, roles, validation, public CV links. | ASP.NET Core 8 · EF Core · FluentValidation · AutoMapper |
| [**GlorriJob**](https://github.com/URLeeo/GlorriJob) | Job search API, team of three. I did the generic repository layer, paginated services, auth and token services. | ASP.NET Core · EF Core · PostgreSQL · JWT |
| [**BLACKOUT**](https://github.com/URLeeo/BLACKOUT-Survive-the-Dark) | Top-down survival game, engine written from scratch in C#. For fun. | C# |

**Security**

| Project | What it does | Stack |
|---|---|---|
| **FailSafe** <sub>(private)</sub> | Email security and phishing triage. Team of six; I own the repo. SPF/DKIM/DMARC/MTA-STS audits with a path to `p=reject`, lookalike-domain detection, SOAR-style case scoring, CSRF, lockout, custom SOC roles, SSRF-guarded lookups. **700+ tests.** | Python · FastAPI · SQLite · Docker |
| [**cve-report-tool**](https://github.com/URLeeo/cve-report-tool) | CLI that merges NVD, CISA KEV, Exploit-DB and Vulmon, then scores patch urgency P1–P4. Led a team of five. | Python |

**Java** <sub>(second stack)</sub>

| Project | What it does | Stack |
|---|---|---|
| [**Umbrelio LMS**](https://github.com/URLeeo/Umbrelio-LMS) | Built the whole assessment module: quizzes, submissions, auto-scoring, duplicate-submission block, role checks. | Java 21 · Spring Boot · Spring Security · JPA |
| [**Loopin**](https://github.com/the-loopin) | Local events platform, **2nd place** at IT SkillSprint. JUnit tests for the API, map and card features in Next.js. | Spring Boot · Next.js · JUnit |

### Stack

```text
Aslan.Backend (net10.0)
├── core ........ C#, ASP.NET Core (Web API, MVC), EF Core, LINQ, SignalR
├── design ...... Clean Architecture, CQRS / MediatR, Repository + UoW, SOLID
├── data ........ PostgreSQL, SQL Server, MySQL, Redis, Cosmos DB, migrations
├── messaging ... RabbitMQ, Kafka, Azure queues
├── quality ..... xUnit, NUnit, FluentValidation, Swagger / OpenAPI
├── ops ......... Docker, Compose, CI/CD, Azure, Git
└── also ........ Java 21 + Spring Boot, Python, TypeScript

Aslan.Security
├── web ......... OWASP Top 10, Burp Suite, ZAP, API testing, JWT / OAuth 2.0
├── infra ....... Active Directory, privilege escalation, Nmap, Metasploit, Wireshark
└── now ......... working toward HTB CWES
```

### Security track

Technion Red Team program at the Azerbaijan Cybersecurity Center: Active Directory, web app hacking, OSINT, penetration testing and red vs. blue exercises. On the side, PortSwigger Web Security Academy and Hack The Box labs, working toward **HTB CWES**.

### Activity

<a href="https://github.com/URLeeo">
  <img src="https://streak-stats.demolab.com/?user=URLeeo&hide_border=true&background=0D1117&stroke=30363D&ring=512BD4&fire=B9A8FF&currStreakNum=E6EDF3&sideNums=E6EDF3&currStreakLabel=B9A8FF&sideLabels=8B949E&dates=8B949E&date_format=M%20j%5B%2C%20Y%5D" alt="GitHub streak" />
</a>

### Education

B.Sc. Information Security, Azerbaijan Technical University · 2023 – 2027<br>
Ironhack, Software Development + AI · 2026<br>
Code Academy, Software Development · 2025 – 2026
