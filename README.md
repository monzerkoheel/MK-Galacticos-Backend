# MK Galácticos Backend

ASP.NET Core Web API for a football jersey storefront. Built with .NET 8, EF Core and SQL Server.

## Features

- Product and collection management, inventory and orders
- Identity, JWT authentication and role-based authorization
- Coupons, loyalty points and fan requests
- Background jobs, audit logging and multilingual resources

## Structure

- `MK.API` - HTTP endpoints and middleware
- `MK.Core` - domain models and contracts
- `MK.Repository` - persistence and data access
- `MK.Service` - application services

## Local setup

Install the .NET 8 SDK and SQL Server. Configure the connection string, JWT signing key and email settings using .NET user secrets or environment variables. Google OAuth settings are optional for Google login. Never commit credentials.

```bash
dotnet restore MK_Galacticos.Solution.sln
dotnet run --project MK.API
```

Apply the EF Core migrations for your local database before running. Seed accounts are demonstration data and must be disabled or replaced for production. Uploaded media is excluded from this repository.

Frontend: [MK Galácticos](https://github.com/monzerkoheel/mk-galacticos)
