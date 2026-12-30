# Social Platform API

SocialPlatform is a C# REST API built with **ASP.NET Core 8**. It uses separate API, Application, Domain, and Infrastructure projects and provides user, post, comment, authentication, and token-revocation workflows.

## Features
- User registration, login, profile retrieval and profile update.
- JWT authentication and logout with token tracking / revocation.
- Authenticated post listing, search, creation, update and deletion.
- Authenticated comment listing, retrieval, creation, update and deletion.
- Comment counts by post and by current user.
- An administrator-only endpoint to delete a user account.
- SQL Server persistence through Entity Framework Core and ASP.NET Core Identity.

## Architecture
- **SocialPlatform.Api** — controllers, JWT configuration, middleware, Swagger and startup.
- **SocialPlatform.Application** — DTOs, service interfaces, mapping and application services.
- **SocialPlatform.Domain** — user, post, comment, refresh-token and user-ban entities, enums and repository contracts.
- **SocialPlatform.Infrastructure** — DbContext, EF Core migrations, repositories and JWT token service.

## Technology
- .NET 8, C#, ASP.NET Core Web API
- Entity Framework Core 8, SQL Server
- ASP.NET Core Identity and JWT Bearer
- AutoMapper
- Swagger / OpenAPI

## API routes verified in controllers
| Method | Route | Access |
|---|---|---|
| POST | /api/Auth/register | Public |
| POST | /api/Auth/login | Public |
| GET | /api/Auth | Authenticated |
| PATCH | /api/Auth | Authenticated |
| POST | /api/Auth/logout | Authenticated |
| DELETE | /api/Auth/{userId} | Admin role |
| GET | /api/Posts | Authenticated |
| GET | /api/Posts/{postId} | Admin role |
| GET | /api/Posts/search?content=... | Authenticated |
| POST | /api/Posts | Authenticated |
| PUT | /api/Posts/{postId} | Authenticated |
| DELETE | /api/Posts/{postId} | Authenticated |
| GET | /api/Comments | Authenticated |
| GET | /api/Comments/{commentId} | Authenticated |
| POST | /api/Comments | Authenticated |
| PUT | /api/Comments/{commentId} | Authenticated |
| DELETE | /api/Comments/{commentId} | Authenticated |
| GET | /api/Comments/count/post/{postId} | Authenticated |
| GET | /api/Comments/count/my-comments | Authenticated |

## Run locally
### Requirements
- .NET 8 SDK
- SQL Server
- Visual Studio 2022 or .NET CLI

### Steps
1. Clone:
   ```bash
   git clone https://github.com/ahmadyoussefabuhassan/SocialPlatform.git
   cd SocialPlatform
   ```
2. Configure ConnectionStrings:DefaultConnection and JWT:Key / Issuer / Audience through private user-secrets or environment variables.
3. Restore and build:
   ```bash
   dotnet restore SocialPlatform.sln
   dotnet build SocialPlatform.sln
   ```
4. Apply migrations:
   ```bash
   dotnet ef database update --project SocialPlatform.Infrastructure --startup-project SocialPlatform.Api
   ```
5. Run:
   ```bash
   dotnet run --project SocialPlatform.Api
   ```
6. Open Swagger at /swagger on the local API URL.

## Security and code-review notes
- The currently committed JWT key is weak and public. Rotate it and use a randomly generated high-entropy secret stored outside Git.
- The post update and delete actions are authenticated but their controller methods do not show ownership checks; verify authorization in the service layer before production.
- The token middleware performs its own token validation; review its relationship with the configured JwtBearer validation and expired/revoked token behavior.
- Never commit passwords, JWT keys or database credentials.

---

Maintainer: Ahmad Youssef Abu Hassan.
