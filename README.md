# SeedWebApplication

A starter ASP.NET Core minimal API on .NET 10. It uses EF Core with an in-memory database and Swagger UI.

## Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Docker (only if you want to run it in a container)

## Run locally

```bash
dotnet run --project SeedWebApplication --launch-profile SeedWebApplication
```

- API: `https://localhost:7285/weatherforecast`
- Swagger UI: `https://localhost:7285/swagger`

If your browser doesn't trust the HTTPS certificate, run `dotnet dev-certs https --trust` once.

## Run with Docker

Run these from the repository root:

```bash
docker build -f SeedWebApplication/Dockerfile -t seed-web-app .
docker run --rm -p 8080:8080 -e ASPNETCORE_ENVIRONMENT=Development seed-web-app
```

- API: `http://localhost:8080/weatherforecast`
- Swagger UI: `http://localhost:8080/swagger`

Swagger is only turned on in the `Development` environment.

## API

| Method | Path               | Description                |
|--------|--------------------|----------------------------|
| GET    | `/weatherforecast` | Lists the weather forecasts |

## Data

The app adds 20 random forecasts at startup. The database lives in memory, so the data resets on every restart.

## Project layout

```
SeedWebApplication/
├── Program.cs     # Service setup and endpoints
├── Data/          # DbContext, repository and seed data
├── Entities/      # Database models
├── DTOs/          # API response shapes
└── Extensions/    # Entity-to-DTO mapping
```
