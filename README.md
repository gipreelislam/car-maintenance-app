# MechanicShop Workshop

MechanicShop Workshop is a .NET-based workshop management solution that combines a backend API, a Blazor WebAssembly client, and supporting infrastructure for managing customers, vehicles, repair tasks, work orders, employees, billing, and authentication.

## Overviews

The solution is organized as a layered .NET application with clear separation between presentation, application logic, domain rules, and infrastructure concerns.

### Key capabilities

- Manage customers, vehicles, employees, repair tasks, and labor catalog entries
- Create, update, and track work orders through scheduling and state transitions
- Generate invoices and invoice PDFs for completed work orders
- Support secure user authentication with JWT-based access and refresh tokens
- Deliver real-time work order updates through SignalR
- Run locally with Docker and SQL Server, with observability via OpenTelemetry, Prometheus, Grafana, and Seq

## Solution structure

- src/MechanicShop.Api - ASP.NET Core API hosting the REST endpoints and OpenAPI documentation
- src/MechanicShop.Application - Application-layer use cases, commands, queries, and validation
- src/MechanicShop.Domain - Core business entities, domain rules, and value objects
- src/MechanicShop.Infrastructure - EF Core, identity, background jobs, caching, and integrations
- src/MechanicShop.Client - Blazor WebAssembly frontend for interacting with the system
- src/MechanicShop.Contracts - Shared request/response contracts
- tests - Unit, integration, and subcutaneous test projects

## Technology stack

- .NET
- ASP.NET Core
- Blazor WebAssembly
- EF Core with SQL Server
- MediatR and FluentValidation
- JWT authentication and role-based authorization
- SignalR
- Docker Compose
- OpenTelemetry, Prometheus, Grafana, and Seq

## Prerequisites

- .NET SDK
- Docker Desktop (recommended for local infrastructure)
- A terminal with access to the repository

## Running locally

### Option 1: Docker Compose

The repository includes a Docker Compose setup for the API, SQL Server, Seq, Prometheus, and Grafana.

```bash
docker compose up -d --build
```

This provides the core services needed to run the application locally.

### Option 2: Run the API directly

If you prefer to run the API directly, restore packages and start the project with:

```bash
dotnet restore
dotnet build MechanicShop.slnx
dotnet run --project src/MechanicShop.Api/MechanicShop.Api.csproj
```

In development mode, the API exposes Swagger UI and Scalar API documentation.

## Testing

Run the test suite with:

```bash
dotnet test MechanicShop.slnx
```

## Notes

This repository is intended as a practical example of a layered .NET application with backend workflows, relational data modeling, authentication, observability, and a modern client experience.