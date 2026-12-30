# Social Platform API

![.NET 8](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?style=for-the-badge&logo=dotnet)
![SQL Server](https://img.shields.io/badge/Database-SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver)
![Architecture](https://img.shields.io/badge/Architecture-Layered-0284C7?style=for-the-badge)

A RESTful social-platform backend built with **C# and ASP.NET Core 8**. The solution is organized into API, Application, Domain and Infrastructure projects and includes account workflows, posts, comments, token tracking and moderation-related entities.

## 📌 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Technology Stack](#-technology-stack)
- [API Reference](#-api-reference)
- [Getting Started](#-getting-started)
- [Security Review](#-security-review)

## 🎯 Overview

The API manages users and social content. Authentication is implemented with ASP.NET Core Identity and JWT. Tokens are tracked through a repository and custom middleware, while Entity Framework Core provides SQL Server persistence.

## ✨ Features

| Area | Description |
|---|---|
| Authentication | Register, login, retrieve current profile, update profile and logout. |
| Tokens | JWT authentication with token records and logout / revocation workflow. |
| Posts | List, search, create, update, retrieve and delete posts. |
| Comments | List, retrieve, create, update and delete comments. |
| Statistics | Comment counts per post and for the current user. |
| Administration | Admin-only user deletion endpoint. |
| Moderation Model | User-ban records exist in the domain model. |

## 🏛️ Architecture

| Project | Responsibility |
|---|---|
| **SocialPlatform.Api** | Controllers, authentication setup, middleware, Swagger and startup. |
| **SocialPlatform.Application** | DTOs, service contracts, AutoMapper mapping and services. |
| **SocialPlatform.Domain** | User, post, comment, refresh-token and user-ban entities; repository contracts. |
| **SocialPlatform.Infrastructure** | DbContext, EF Core migrations, repositories and JWT token service. |

## 🧰 Technology Stack

| Category | Technology |
|---|---|
| Runtime | .NET 8 |
| Web | ASP.NET Core Web API |
| Language | C# |
| Database | SQL Server |
| ORM | Entity Framework Core |
| Identity | ASP.NET Core Identity |
| Authentication | JWT Bearer |
| Mapping | AutoMapper |
| Documentation | Swagger / OpenAPI |

## 🔌 API Reference

The table reflects the controller attributes and routes currently present in the repository.

| Method | Endpoint | Access |
|---|---|---|
| POST | /api/Auth/register | Public |
| POST | /api/Auth/login | Public |
| GET | /api/Auth | Authenticated |
| PATCH | /api/Auth | Authenticated |
| POST | /api/Auth/logout | Authenticated |
| DELETE | /api/Auth/{userId} | Admin role |
| GET | /api/Posts | Authenticated |
| GET | /api/Posts/{postId} | Admin role |
| GET | /api/Posts/search?content={text} | Authenticated |
| POST | /api/Posts | Authenticated |
| PUT | /api/Posts/{postId} | Authenticated |
| DELETE | /api/Posts/{postId} | Authenticated |
| GET | /api/Comments | Authenticated |
| GET | /api/Comments/{commentId} | Authenticated |
| GET | /api/Comments/count/post/{postId} | Authenticated |
| GET | /api/Comments/count/my-comments | Authenticated |
| POST | /api/Comments | Authenticated |
| PUT | /api/Comments/{commentId} | Authenticated |
| DELETE | /api/Comments/{commentId} | Authenticated |

## 🚀 Getting Started

### Prerequisites
- .NET 8 SDK
- SQL Server
- Visual Studio 2022 or .NET CLI
- EF Core tools for migration commands

### 1. Clone

~~~bash
git clone https://github.com/ahmadyoussefabuhassan/SocialPlatform.git
cd SocialPlatform
~~~

### 2. Configure Local Settings

Provide these values privately:

| Key | Purpose |
|---|---|
| ConnectionStrings:DefaultConnection | SQL Server connection |
| JWT:Key | Strong, randomly generated signing key |
| JWT:Issuer | Expected token issuer |
| JWT:Audience | Expected token audience |

### 3. Restore and Build

~~~bash
dotnet restore SocialPlatform.sln
dotnet build SocialPlatform.sln
~~~

### 4. Apply Migrations

~~~bash
dotnet ef database update --project SocialPlatform.Infrastructure/SocialPlatform.Infrastructure.csproj --startup-project SocialPlatform.Api/SocialPlatform.Api.csproj
~~~

### 5. Run

~~~bash
dotnet run --project SocialPlatform.Api/SocialPlatform.Api.csproj
~~~

Open Swagger at /swagger when running in Development.

## 🔐 Security Review

The current source deserves a security review before production:

1. The committed JWT key is weak and public. Rotate it, invalidate tokens signed with it where appropriate, and use a strong secret from a secure configuration provider.
2. Post update and delete controller actions require authentication, but the reviewed controller and service code do not demonstrate an ownership check. Add authorization ensuring users can change only their own content, with an explicit admin policy if intended.
3. Comment update and delete actions also need ownership checks or explicit moderator / admin policies.
4. The custom token middleware validates tokens separately from JwtBearer. Review expiration, signature, issuer, audience and revocation behavior as one consistent validation pipeline.
5. Avoid returning internal exception messages to clients in production.

---

**Maintainer:** Ahmad Youssef Abu Hassan
