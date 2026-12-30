# Social Platform API

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet)
![Architecture](https://img.shields.io/badge/Architecture-Clean%20Architecture-0EA5E9)
![Database](https://img.shields.io/badge/Database-SQL%20Server-CC2927?logo=microsoftsqlserver)

A RESTful API for a social networking platform, built with ASP.NET Core 8. The project demonstrates layered backend architecture, account security, and content-management workflows.

## Features
### Authentication and Account Security
- User management with ASP.NET Core Identity.
- JWT authentication with tokens tracked in the database.
- Token revocation on logout.
- Middleware checks for inactive tokens and banned users.
- Role-based access for administrators and users.

### Architecture
- Clean Architecture with Domain, Application, Infrastructure, and API layers.
- Repository Pattern and Result Pattern.
- DTOs and AutoMapper.
- Startup data seeding for roles and the initial administrator account.

### Social Features
- Registration, login, and profile management.
- Create, update, list, and delete posts and comments.
- User-engagement statistics.
- Administrative ban and unban workflows with ban history.

## Tech Stack
| Area | Technology |
|---|---|
| Framework | ASP.NET Core 8 |
| Language | C# |
| Database | SQL Server |
| ORM | Entity Framework Core (Code First) |
| Mapping | AutoMapper |
| Authentication | ASP.NET Core Identity, JWT |
| API documentation | Swagger / OpenAPI |

## Database Model
The documented model includes users, posts, comments, refresh tokens, and user-ban records.

## Getting Started
### Prerequisites
- .NET 8 SDK
- SQL Server
- Visual Studio 2022 or VS Code

### Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/ahmadyoussefabuhassan/SocialPlatform.git
   cd SocialPlatform
   ```
2. Configure a local SQL Server connection string in the API project's local `appsettings.json`.
3. Store JWT settings and other credentials in user-secrets or environment variables.
4. Apply migrations:
   ```bash
   dotnet ef database update
   ```
5. Run the API:
   ```bash
   dotnet run
   ```
6. Open Swagger to explore the API.

## API Endpoints Snapshot
| Feature | Method | Endpoint |
|---|---|---|
| Login | POST | `/api/User/login` |
| Logout | POST | `/api/User/logout` |
| Ban user | POST | `/api/UserBans` |
| Ban history | GET | `/api/UserBans/{userId}` |
| Create post | POST | `/api/Posts` |
| Search posts | GET | `/api/Posts/search` |

## Security Notice
Default test administrator credentials have intentionally been removed from this public README. Do not publish real passwords, tokens, connection strings, or email credentials. If any credential previously shown in this README is still active, rotate it; removing it from the latest version does not erase earlier Git history.

---
Author: Ahmad Youssef Abu Hassan.
