### Pratik C. Ghag

Technical Lead at **KognitoAI Solutions** in Mumbai. For 12+ years I have built .NET, SQL Server and Azure systems, mostly ERP, public-sector and content management software.

[LinkedIn](https://www.linkedin.com/in/pratik-ghag/) · [pratikghag1089@gmail.com](mailto:pratikghag1089@gmail.com)

---

### SqlMigrationGuard

[![NuGet](https://img.shields.io/nuget/v/SqlMigrationGuard.svg)](https://www.nuget.org/packages/SqlMigrationGuard)
[![Downloads](https://img.shields.io/nuget/dt/SqlMigrationGuard.svg)](https://www.nuget.org/packages/SqlMigrationGuard)
[![CI](https://github.com/pratikcghag/SqlMigrationGuard/actions/workflows/ci.yml/badge.svg)](https://github.com/pratikcghag/SqlMigrationGuard/actions/workflows/ci.yml)

Finds EF Core, SQL Server and PostgreSQL migrations that lock tables, lose data or break a rolling deploy, before they merge.

This line can pass code review and every local test:

```csharp
migrationBuilder.DropColumn(name: "LegacyStatus", table: "Orders");
```

During the deploy, the old version of the app is still running and still reading that column. SqlMigrationGuard stops the build:

```text
error SMG002: Forward migration drops column 'LegacyStatus'. Remove all application
references and deploy first, then drop the column in a subsequent migration.
```

It checks 20 rules and runs as a [command line tool](https://www.nuget.org/packages/SqlMigrationGuard), a [Roslyn analyzer](https://www.nuget.org/packages/SqlMigrationGuard.Analyzers) in your IDE, a [GitHub Action](https://github.com/marketplace/actions/sqlmigrationguard) and an MCP server. **[See the code](https://github.com/pratikcghag/SqlMigrationGuard)** or **[browse the rules](https://pratikcghag.github.io/SqlMigrationGuard/)**.

---

### Selected Work

- **Manufacturing ERP (current).** Estimating, work orders and jobs, built with .NET, React, Next.js and PostgreSQL and deployed in containers on Azure Kubernetes Service. I work on features, API design and performance problems.
- **Emergency response app for a state police force.** Citizens use it to send an SOS, report incidents and get travel safety help on Android and iOS. Built with Xamarin.Forms, ASP.NET Web API and SQL Server.
- **Content management systems for an oil company and an international airport.** Built with ASP.NET. The oil company's system has more than 30 configurable modules, plus recruitment forms and online radio.

---

### Also Here

| Project | What it does |
| :--- | :--- |
| [**StranglerKit**](https://github.com/pratikcghag/StranglerKit) | An HTTP proxy that checks a rewritten service against the old one using real requests, and rolls back when the answers differ |
| [**LedgerPulse**](https://github.com/pratikcghag/LedgerPulse) | Reference implementation of payment reconciliation with idempotent posting and a transactional outbox |
| [**azure-dotnet-terraform-blueprint**](https://github.com/pratikcghag/azure-dotnet-terraform-blueprint) | Terraform modules for a .NET app on Azure with SQL, Key Vault and a staging slot |

---

**Backend:** C#, ASP.NET Core, EF Core, SQL Server, PostgreSQL, xUnit, OpenTelemetry  
**Frontend:** Blazor, React, Next.js, Angular, TypeScript  
**Cloud:** Azure, Docker, Kubernetes, Terraform, Bicep, GitHub Actions

I change old systems in small steps, and I prove each step with tests before moving on.
