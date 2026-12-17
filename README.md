# SurveyBasket 🗳️

A production-ready **Survey & Polling RESTful Web API** built with **ASP.NET Core (.NET 9)**, **Entity Framework Core**, and **SQL Server**. It provides a complete backend for managing polls, questions, answers, voting workflows, analytics, and role/permission-based access control.

---

## ✨ Features

### 🔐 Authentication & Authorization
* **JWT Authentication** with **Refresh Tokens** rotation.
* Full account lifecycle management:
  * Register, Login, and Change Password.
  * Email Confirmation & Resend Confirmation Email.
  * Forget Password & Reset Password flows.
* **Permission-Based Authorization** using custom `HasPermission` attribute, authorization handler, and policy provider.
* **API Key Middleware** for additional endpoint security.
* **Rate Limiting** to protect against abuse.

### 📊 Core Modules
* **Polls:** Create, update, toggle publish status, and manage polls.
* **Questions & Answers:** Dynamic question and answer management per poll.
* **Voting:** Submit votes with validation and duplicate-vote prevention.
* **Results & Analytics:** Detailed reporting including:
  * Votes per poll
  * Votes per day
  * Votes per question & answer
* **Users & Roles:** Complete user and role management with granular permissions.
* **Account:** User profile retrieval and updates.

### 🏗️ Architecture & Production Patterns
* **Result Pattern** (`Result`, `Error`, `ResultExtensions`) for clean error handling without relying on exceptions for business logic.
* **Global Exception Handling** (`GlobalExceptionHandler`).
* **Request Validation** using dedicated validators for all contracts/DTOs.
* **Pagination & Filtering** (`PaginatedList`, `RequestFilters`).
* **Auditable Entities** for tracking creation and modification metadata.
* **Object Mapping** configurations.
* **Health Checks** for monitoring external services (e.g., Mail Provider).
* **Email Service** with customizable HTML email body builder.

---

## 🛠️ Tech Stack

* **Framework:** .NET 9 / ASP.NET Core Web API
* **Database & ORM:** SQL Server, Entity Framework Core
* **Authentication:** JWT Bearer, ASP.NET Core Identity
* **Documentation & Testing:** Swagger / OpenAPI, Postman

---

## 📁 Project Structure

```text
SurveyBasket/
├── Abstractions/       # Constants (Permissions, Roles), Result Pattern, Pagination
├── Authentication/     # JWT Provider, Options, Permission Filters & Handlers
├── Contracts/          # Request/Response DTOs & Validators
├── Controllers/        # API Controllers (Auth, Account, Polls, Questions, Votes, Results, Roles, Users)
├── Entities/           # Domain Entities & AuditableEntity base class
├── Errors/             # Domain-specific Errors & GlobalExceptionHandler
├── Extensions/         # Helper Extension Methods
├── Health/             # Health Checks (MailProviderHealthCheck)
├── Helpers/            # EmailBodyBuilder & utilities
├── Mapping/            # Object Mapping Configurations
├── Middlewares/        # Custom Middlewares (ApiKeyMiddleware)
└── DependencyInjection.cs
