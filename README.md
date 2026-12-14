# Skinet

An e-commerce ("Skinet") REST API built with ASP.NET Core and Entity Framework Core on PostgreSQL, organised as a layered solution (API → Infrastructure → Core).

## Tech stack

- .NET 11 / ASP.NET Core Web API (controllers)
- Entity Framework Core 11 with the Npgsql PostgreSQL provider
- PostgreSQL 18 (via Docker Compose)

Project references: `API` → `Infrastructure` → `Core`.

## Prerequisites

- [.NET 11 SDK](https://dotnet.microsoft.com/download)
- [Docker](https://www.docker.com/) (for PostgreSQL)
- EF Core CLI tools, for migrations:

  ```powershell
  dotnet tool install --global dotnet-ef
  ```

## Getting started

### 1. Configure the database credentials

Copy the sample environment file and adjust the values if needed:

```powershell
Copy-Item .env.sample .env
```

| Variable            | Default    |
|---------------------|------------|
| `POSTGRES_USER`     | `postgres` |
| `POSTGRES_PASSWORD` | `postgres` |
| `POSTGRES_DB`       | `skinet`   |

If you change them, update `ConnectionStrings:DefaultConnection` in [API/appsettings.json](API/appsettings.json) to match (or override it with user secrets — the API project has a `UserSecretsId`).

### 2. Start PostgreSQL

```powershell
docker compose up -d
```

This starts a `postgres:18-alpine` container named `postgres18` on port `5432`, with data persisted in the `pgdata` volume.

### 3. Apply the migrations

```powershell
dotnet ef database update -p Infrastructure -s API
```

### 4. Run the API

```powershell
dotnet run --project API
```

## Debugging SQL

To see every SQL statement Postgres runs, turn on statement logging and follow the container logs:

```powershell
.\postgres-log-on.bat
```

```powershell
docker logs -f postgres18
```

Turn it off again with:

```powershell
.\postgres-log-off.bat
```

## Code style

`.editorconfig` enforces file-scoped namespace declarations in C# files.
