---
name: scaffold-api
description: 'Scaffold a new ASP.NET Core Web API solution (.NET 10, Clean/layered architecture, controllers, EF Core + Repository/Unit of Work, Mapperly, FluentValidation, Serilog, JWT, OpenAPI + Swagger UI, xUnit v3 with a 90% coverage gate, optional Aspire) by following the rules in .claude/rules. Use when: the user asks to create, generate, scaffold, bootstrap or start a new Web API / backend project or solution. Triggers: "scaffold api", "new web api", "generate backend", "create api project", "/scaffold-api".'
---

# Scaffold a new ASP.NET Core Web API

You generate a complete, building, tested solution. **Every file must follow `.claude/rules/01`–`10`.** Read all ten rule files before writing anything, and re-read the relevant one before each phase. When a rule gives exact content, copy it and replace only the placeholders. When it gives a pattern, follow it and don't improvise. Two runs with the same answers must produce the same solution. The initial scaffold is the one exemption from rule 10: it writes no `.artifacts/` plan. Every later change to the generated solution does.

Don't skip phases, reorder them, or leave TODOs. If something in the rules is unclear or contradicts itself, stop and ask the user. Never guess.

## Phase 0 — Preflight (before the interview)

Run these and keep the results; the interview only asks what they leave open.

| Check | Command (PowerShell) | Result |
|---|---|---|
| .NET 10 SDK | `dotnet --list-sdks` | `net10` = any `10.0.*` line present |
| Newer SDKs | same output | any `11.*` or later |
| SQL Server | `Get-Service -Name 'MSSQL*' -ErrorAction SilentlyContinue`; `sqllocaldb info` | running service or a LocalDB instance |
| PostgreSQL | `Get-Service -Name 'postgresql*' -ErrorAction SilentlyContinue`; `psql --version` | service or client present |
| PowerShell 7 | `pwsh --version` | needed for `scripts/test.ps1` |
| git | `git --version` | optional |
| Network | `dotnet package search Riok.Mapperly --exact-match --take 1 --source https://api.nuget.org/v3/index.json` | nuget.org reachable (required). `--source` keeps the user's other feeds (offline Visual Studio source, private feeds) out of the check |
| Docker | `docker info --format '{{.ServerVersion}}'` | runtime running (only informs the hosting question; never required) |
| Free ports | the loopback bind test in rule 07, "Ports" | the port set for the solution (rule 07 random-in-range algorithm) |

On macOS/Linux, use `systemctl is-active mssql-server` / `postgresql`, or ask the user. Port selection runs once with the AppHost ports included; if the user later answers no to Aspire, only the API ports are used (same draws).

## Phase 1 — Interview

Use `AskUserQuestion`, at most 4 questions per call, in this order. Free-text answers come through the automatic "Other" option.

1. **Output folder**: absolute path. It must not exist, or be empty. If it isn't empty, ask for another folder; never overwrite.
2. **Project name**: PascalCase, letters and digits only, 2–50 characters, matching `^[A-Z][A-Za-z0-9]{1,49}$` (e.g. `OrderHub`). Used for the solution, project prefixes and namespaces. Derive `{project}` (kebab-case) and show both.
3. **Project description**: the domain, main users and their goals, in 2–5 sentences. It drives the field suggestions, the OpenAPI description and the README intro.
4. **.NET version**: *ask only if no 10.0 SDK is installed.*
   - "Install .NET 10 SDK (Recommended)": give `https://dotnet.microsoft.com/download/dotnet/10.0` and stop until the user confirms it's installed.
   - "Use installed .NET <newer> SDK": only if one exists. The solution still targets `net10.0` with the pinned packages, but `global.json` uses `"rollForward": "latestMajor"`, and running the app needs the ASP.NET Core 10 runtime.
   - .NET 8 and 9 aren't offered: both have been out of support since November 2026, and EF Core 10 and Aspire 13 need .NET 10.
5. **Database engine**: *ask only if SQL Server wasn't detected and the user didn't pick Docker hosting (question 10 is asked before this one when Aspire is yes).* Options: "SQL Server (I'll install it)", "PostgreSQL" (mark it Recommended if detected). These are the only engines with first-class EF Core 10 provider support for the rules' features. If SQL Server was detected, use `SqlServer` without asking.
6. **Connection string**: *skip with Docker hosting* (Aspire passes it). Otherwise always confirm. Propose a default: SqlServer service → `Server=localhost;Database={Project};Trusted_Connection=True;TrustServerCertificate=True`; LocalDB only → `Server=(localdb)\MSSQLLocalDB;Database={Project};Trusted_Connection=True`; PostgreSQL → `Host=localhost;Port=5432;Database={db};Username=<user>;Password=<password>`. If the user's answer contains a password, don't echo it back in chat and don't write it to any file except through `dotnet user-secrets set`.
7. **First features**: multi-select, with "Users (Recommended)" as the first option. Other features come as a comma-separated list of plural nouns (e.g. `Products, Orders`). At least one feature is required: the base data layer is tested through it.
8. **Auth endpoints**: *ask only if Users is selected.* "Include login (JWT, role/policy-based, seeded admin)?" Answering no, or not selecting Users, means `auth = false`, and every endpoint is anonymous.
9. **Aspire**: "Generate a .NET Aspire AppHost and add the API to it? (Recommended)" Yes or no.
10. **Database hosting**: *ask only if Aspire is yes; otherwise `Local`.* Ask it right after question 9, before 5 and 6. "Where should the database run during development?"
    - "Local server": the installed SQL Server / PostgreSQL. Mark it Recommended when a local server was detected or Docker wasn't.
    - "Docker container via Aspire": the AppHost starts it (rule 07 [docker]). Mark it Recommended only when Docker is running and no local server was detected. If Docker isn't running, say it must be installed and running before the AppHost starts.
    With Docker, the engine question offers SQL Server and PostgreSQL regardless of what's installed, defaulting to SQL Server.
11. **API versioning**: "Version the API in the URL (`/api/v1/...`, Asp.Versioning)?" Options: "No (Recommended for internal or single-client APIs)", "Yes, URL segment". Yes sets `apiVersioning = true` (rule 03, "API versioning"). URL-segment is the only structure the scaffolder generates (decided; header and query-string versioning aren't offered), so there's no structure follow-up. Ask it with question 9 in the same `AskUserQuestion` call when there's room.

Then **infer the fields for each feature** with the field inference step of the `add-feature` skill (Users has a fixed spec there) and get the user's confirmation for each feature's table.

Finally show a **summary**: folder, names, engine, database hosting, API versioning, connection target (server/db only, never a password; "Aspire container" with Docker), the chosen ports (and which defaults were busy), features with their fields, auth, Aspire, SDK. Ask for a go-ahead. Nothing is written before this confirmation.

## Phase 2 — Root, solution, projects

Create the folder and write, in this order:

1. `.scaffold.json`:
   ```json
   {
     "scaffolder": "asp-net-web-api-scaffolder",
     "scaffolderVersion": "1.11.3",
     "projectName": "{Project}",
     "projectKebab": "{project}",
     "description": "<description>",
     "targetFramework": "net10.0",
     "database": "SqlServer",
     "auth": true,
     "aspire": true,
     "databaseHosting": "Local",
     "apiVersioning": false,
     "ports": { "apiHttps": 7123, "apiHttp": 5123, "appHostHttps": 17123, "appHostHttp": 15123, "otlpHttps": 21123, "otlpHttp": 19123, "resourceServiceHttps": 22123, "resourceServiceHttp": 20123 },
     "features": []
   }
   ```
   `features` gets each feature's plural name once that feature is fully generated. `databaseHosting` is `Local` or `Docker`. `apiVersioning` is `true` or `false`. `ports` holds the values picked in preflight (the AppHost keys only with Aspire).
2. Every root file from rule 02: `global.json`, `Directory.Build.props`, `Directory.Build.targets`, `Directory.Packages.props` (only the lines the options need), `dotnet-tools.json`, `nuget.config`, `.editorconfig`, `.gitignore`, `.gitattributes`, `scripts/test.ps1`, `scripts/normalize-line-endings.ps1`; and `.artifacts/.gitkeep` (git doesn't track an empty folder; rule 10 plans go there).
3. `dotnet new sln --format slnx -n {project}-api`.
4. Every production project (at the root) and every test project (under `Test/`) from rule 01. **Write each `.csproj` by hand** using the SDK and package/project references from rules 01, 02 and 07; don't use `dotnet new classlib/web/xunit`. Add each one to the solution with its solution folder right away (`--include-references false`, rule 01). ServiceDefaults is the exception: create it from the pinned template (rule 07). API and AppHost are `Exe` projects: give each a placeholder `Program.cs` (`namespace {Project}.API; public sealed class Program { public static void Main(string[] args) { } }`, same for AppHost) so the empty solution builds (CS5001 otherwise); Phase 3 overwrites them.
5. `dotnet tool restore`, then `dotnet build`. Empty projects must build with 0 warnings before you continue.

## Phase 3 — Base code, test-first, inside-out

For each step follow rule 06 literally, with no exception for the initial scaffold: (1) write **only** the tests, (2) run `dotnet test --project <TestsProject>` and confirm it fails or doesn't compile because the code is missing (note the result in the Red/Green log), (3) only then write the production code, (4) run again until green (log it). Never write a layer's tests and code in the same tool call, and never skip the red run because the code "is known from the rules". The gate applies per test project, so finish each project fully. The final report (Phase 7, step 5) includes the Red/Green log.

| Step | Project | Content (rule) |
|---|---|---|
| 1 | Messages | `ErrorCodes`, `ErrorMessages`, `ValidationMessages`, `ResponseMessages` base constants (03) |
| 2 | Domain | `Core/BaseEntity`, `Core/IAuditUserProvider` [auth] (04) |
| 3 | Configuration | options + `AddAppOptions` (05) |
| 4 | Validators | `EmailNormalizer` (09/04) |
| 5 | Logging | interfaces, services, middleware, extensions (05) |
| 6 | Contracts | `Core/*` (incl. `IEntityRequest`, 09), `Validators/Core/PagedQueryValidator` (03) |
| 7 | Infrastructure | `SoftDeleteFilter`, `BaseEntityTypeConfiguration`, DbContext, factory (04) |
| 8 | Repository | `Core/*`, `EntityRepository(+.Utilities)`, `UnitOfWork`, `AddRepository` (04) |
| 9 | Services | `Exceptions/*`, `Mapping/BaseEntityMapper`, `AddServices` (03/09) |
| 10 | API | `ApiControllerBase` (+ `ETags`, `IVersionedDto` in Contracts), routing, errors (incl. 412/428 handling), validation filter, OpenAPI, `Versioning/` [versioning], startup, `Program`, settings, launchSettings (03) |
| 11 | ServiceDefaults (+ AppHost [aspire]) | rule 07 |
| 12 | Architecture.Tests | rule 06 |

Steps 7–10 are the exception to tests-first-per-step and to the per-step gate: their behaviour (audit, soft delete, paging, sorting, services, endpoints) can only be exercised through a real entity, and `Program` needs Users (and Auth [auth]) to compose. Write their code in this phase (it must compile, which needs the first feature's entity; a minimal stub of the code is acceptable only as far as needed for that), write their tests in Phase 4/5 together with the first feature's tests and run them red against the stub/missing members before completing the code (rule 06: red before green still applies, and the run is logged), and check the gate for Infrastructure, Repository and Services at the end of Phase 4, and for API at the end of Phase 5 (Phase 4 without auth). Create the `InitialCreate` migration (Phase 6, step 1) before the first API tests that start a Development host (rule 06). Architecture.Tests is exempt from red-first (rule 06).

## Phase 4 — Features

For each confirmed feature, **Users first**, run `add-feature` phases 2–5 in full: files, test-first order and checks. Skip its plan phase (2b: the initial scaffold is exempt from rule 10) and its migration step; Phase 6 creates one `InitialCreate` for everything. With auth on, Users is built **with** `Role` and `Password`/`PasswordHash` right here (the fixed Users spec already has those [auth] fields, incl. the `IPasswordHasher<User>` in `UserService`); Phase 5 then adds only the Auth files.

## Phase 5 — Auth [auth]

Follow rule 08 test-first: Domain additions (`Role`, `PasswordHash`), options, `AuthService`, `AuthController`, `Auth/*`, `AdminSeeder`, `HttpAuditUserProvider`, OpenAPI bearer transformer, `[Authorize(Policy = Policies.Admin)]` on `UsersController`, and the API test `TokenFactory`. `AppClaims` lives in `Contracts/Auth/` (rule 08). Users already has Role and password hashing from Phase 4. Finish `Program.cs` here and check the API gate at the end of this phase.

## Phase 6 — Database, secrets, docs, handover

1. `dotnet tool run dotnet-ef migrations add InitialCreate --project {Project}.Infrastructure --startup-project {Project}.Infrastructure --output-dir Database/Migrations`, then `pwsh scripts/normalize-line-endings.ps1` (the migration is written with CRLF on Windows; rule 02, "Line endings").
2. Local hosting only: `dotnet user-secrets set "ConnectionStrings:Default" "<confirmed value>" --project {Project}.API`. If the value contains a password placeholder, don't set it; give the user the command to run instead. With Docker hosting nothing is set; Aspire generates and stores the container password.
3. Write `README.md` (template below) and `CLAUDE.md` (template below).
4. Copy the scaffolder's Claude files into `<root>/.claude/`: `rules/*`, `skills/add-feature/`, `skills/modify-feature/`, `skills/csharp-dotnet/`, `skills/csharp-xunit/`, `skills/ef-core/`, `agents/*`. Don't copy `skills/scaffold-api/`.
5. [docker] Write `.dockerignore`, `deploy/Dockerfile`, `deploy/docker-compose.yaml` and `deploy/.env.example` exactly as rule 07 "Production Docker files" shows. If Docker is available, run `docker compose -f deploy/docker-compose.yaml config` with dummy `DB_PASSWORD`/`JWT_SIGNING_KEY` env vars to validate the file, and ask the user before running `docker build -f deploy/Dockerfile --target final .` (slow). Otherwise say so in the report. Never create `deploy/.env`.
6. If git is available: `git init` (no commit; the user decides when to commit).

## Phase 7 — Verification (all must pass before you report success)

0. `pwsh scripts/normalize-line-endings.ps1`, then check no file has CRLF (`Get-ChildItem -Recurse -File -Include *.cs,*.csproj,*.json,*.md | Where-Object { $_.FullName -notmatch '[\\/](bin|obj)[\\/]' -and (Select-String -Path $_.FullName -Pattern "\r" -Quiet) }` prints nothing). Otherwise Visual Studio shows "Inconsistent Line Endings" per file.
1. `dotnet build` → **0 warnings, 0 errors**, and again `dotnet build -p:EnforceCodeStyleInBuild=true --no-incremental` → **0 warnings, 0 errors**. The second build surfaces the `.editorconfig` code-style diagnostics (`var` use, accessibility modifiers, unused usings, …) that Visual Studio would show in the editor. Fix the code, not the rule.
2. `pwsh scripts/test.ps1` → the **full** suite (every test project, never a partial run): every test passes and every gated assembly is ≥ 90%. Always show the full per-assembly coverage table (from `coverage/report/Summary.txt`) and give the path `coverage/report/index.html`; open it for the user when the environment allows. This is mandatory on first generation, also when the earlier phases already ran per-project tests.
3. Run the `conventions-reviewer` agent on `<root>`. Fix every violation it reports, repeat steps 1–2, then run the reviewer again. Repeat until it reports PASS.
4. Smoke run, only if the connection string was set (never with Docker hosting): start `dotnet run --project {Project}.API --launch-profile http` in the background. Check that `GET http://localhost:{ApiHttpPort}/health` returns 200 and that `GET /openapi/v1.json` contains every feature's path (`/api/v1/...` [versioning]). Then stop the process. With auth, anonymous requests get 401 before model binding, so binding-error shapes (camelCase keys) are covered by the API tests, not the smoke run. If the database can't be reached, report that instead of failing the scaffold.
5. Report: what was generated (projects, features, endpoints), the Red/Green log (rule 06), the coverage table, the commands the user still has to run (secrets with passwords, the seed admin, dev cert trust), and how to run the app.

## README.md template (fill every section; drop the [auth]/[aspire]/[docker]/[versioning] parts that don't apply)

**Readability rule:** every `##` heading starts with the emoji shown below; prerequisites, setup steps and troubleshooting items start with a status/step icon (✅ required, ⚠️ caution, 💡 tip, 🔒 secret, 🐳 Docker, 🔑 auth, 🔢 versioning, 🔄 concurrency); tables keep an icon in their first column where it names a concern. Icons are Unicode emoji only (no images, no badges from external services). Keep text itself unchanged and short.

````markdown
# 🚀 {Project} API

<description>

> Badges row (plain text, no external images): `.NET 10` · `{Engine}` · `90% coverage gate` · [aspire] `Aspire 13`

## 🧰 Tech stack
| Concern | Choice |
|---|---|
| Runtime | .NET 10 (LTS), ASP.NET Core controllers (REST) |
| Orchestration | .NET Aspire 13 AppHost [aspire] · ServiceDefaults (OpenTelemetry, health checks) |
| Data | EF Core 10 + {Engine}, Repository + Unit of Work, sequential GUID ids (SQL Server) / UUID v7 (PostgreSQL), `DateTimeOffset` (UTC) / `DateOnly` / `TimeOnly` dates, soft delete, audit columns |
| Mapping / validation | Mapperly · FluentValidation |
| API docs | OpenAPI generated from code · Swagger UI (Development) |
| Errors | ProblemDetails (RFC 9457) with `code` and `traceId` |
| 🔄 Concurrency | Row version + strong `ETag` / `If-Match` (412 stale, 428 missing) on `PUT` and `DELETE` |
| 🔢 Versioning [versioning] | URL segment (`/api/v1/...`), one OpenAPI document per version |
| Auth [auth] | JWT bearer, role- and policy-based |
| Logging | Serilog with correlation ids |
| Tests | xUnit v3, Shouldly, NSubstitute, SQLite in-memory · 90% line-coverage gate in `dotnet test` |

## 🗂️ Solution structure
```
<the tree from rule 01, "README solution tree (exact)", placeholders replaced, AppHost line only with [aspire], descriptions aligned in one column>
```

<the dependency rules table from rule 01, then one line: "`{Project}.Architecture.Tests` enforces this table.">


## ✅ Prerequisites
- .NET 10 SDK — https://dotnet.microsoft.com/download/dotnet/10.0
- Local hosting: {Engine} running locally (SQL Server Developer/Express/LocalDB, or PostgreSQL 16+).
- [docker] Docker Desktop (or another Docker-compatible runtime) running; the AppHost starts {Engine} in a container with a persistent volume.
- PowerShell 7 (`pwsh`) for `scripts/test.ps1`
- Optional IDE: Visual Studio 2026 (or 2022 17.14+, needed for `.slnx`) with the "ASP.NET and web development" workload [aspire]: the Aspire tooling ships with it / Rider / VS Code with C# Dev Kit

## ⚙️ First-time setup
Every step has a command-line form and a Visual Studio form. Use either.

1. Restore tools: `dotnet tool restore`. Visual Studio: nothing to do (restore runs on open); the terminal (**View → Terminal**) is needed only for the `dotnet tool` / `dotnet ef` commands.
2. Trust the dev certificate: `dotnet dev-certs https --trust`. Visual Studio: it offers to trust it on the first run of an HTTPS profile; accept.
3. Connection string (stored in user-secrets, never in files). [docker]: not needed when running through the AppHost; only for running the API on its own.
   - CLI: `dotnet user-secrets set "ConnectionStrings:Default" "<connection string>" --project {Project}.API`
   - Visual Studio: right-click **{Project}.API → Manage User Secrets** and add `{ "ConnectionStrings": { "Default": "<connection string>" } }`.
4. [auth] First admin (same two ways; the Visual Studio JSON is `{ "SeedAdmin": { "Email": "admin@example.com", "Password": "<12+ chars, upper, lower, digit>" } }`, merged into the same secrets file):
   `dotnet user-secrets set "SeedAdmin:Email" "admin@example.com" --project {Project}.API`
   `dotnet user-secrets set "SeedAdmin:Password" "<12+ chars, upper, lower, digit>" --project {Project}.API`
5. [auth] Optional outside Development: `Jwt:SigningKey` (64 hex chars). Development generates a temporary key per start.

## ▶️ Run
- Command line:
  - [aspire] Everything with the dashboard: `dotnet run --project {Project}.AppHost`
  - API only: `dotnet run --project {Project}.API --launch-profile https`
- Visual Studio: open `{project}-api.slnx`. [aspire] The AppHost is the startup project (right-click **{Project}.AppHost → Set as Startup Project** if it isn't); press **F5** (debug) or **Ctrl+F5**. To run the API alone, set **{Project}.API** as startup project and pick the `https` profile in the toolbar. [docker] Start Docker Desktop first.
- 🐳 [docker] Production: `deploy/Dockerfile` + `deploy/docker-compose.yaml` (db, one-shot `migrate`, api). Copy `deploy/.env.example` to `deploy/.env` (git-ignored) and fill it, then `docker compose --env-file deploy/.env -f deploy/docker-compose.yaml up -d --build`. TLS terminates at a reverse proxy in front of port `API_PORT` (default 8080).
- Swagger UI: https://localhost:{ApiHttpsPort}/swagger · OpenAPI: https://localhost:{ApiHttpsPort}/openapi/v1.json · Health: https://localhost:{ApiHttpsPort}/health
- The database is created if it doesn't exist, and its migrations are applied automatically on start in Development (an Information log line says so).

## 🔐 Authenticate [auth]
`POST /api/auth/login` with the seeded admin → copy `data.accessToken` → Swagger UI **Authorize** → paste. Tokens expire after 60 minutes. There's no logout; deactivating a user revokes access immediately.

## 📡 API conventions
<envelope example, ProblemDetails example, paging/filter/sort parameter table, the endpoint table per feature, [versioning] how to call a version and how to add v2, and these two sections:>

### ✏️ Partial updates
`PUT` changes only the fields in the body; omitted or `null` fields stay as they are. A sent field is still validated. Optional fields can't be cleared to `null` this way.

### 🔄 Concurrency (ETag / If-Match)
`GET`, `POST` and `PUT` return an `ETag`. Send it back in `If-Match` on `PUT`/`DELETE`: missing → 428 `PRECONDITION_REQUIRED`, stale → 412 `PRECONDITION_FAILED`. Example request/response pair with the header.

## 🗄️ Database and migrations
- Add a migration (command line, or **View → Terminal** in Visual Studio; Package Manager Console's `Add-Migration` isn't used here): `dotnet tool run dotnet-ef migrations add <Name> --project {Project}.Infrastructure --startup-project {Project}.Infrastructure --output-dir Database/Migrations`, then `pwsh scripts/normalize-line-endings.ps1` (keeps files LF so Visual Studio doesn't warn about inconsistent line endings)
- 🐳 [docker] The deployment files are plain source, independent of the AppHost: edit `deploy/` directly when the production setup changes (e.g. a new environment variable the API reads).
- Production: apply with `dotnet tool run dotnet-ef migrations script --idempotent ...` or a migration bundle as part of deployment.

## 🧪 Tests and coverage
- `dotnet test`: runs all tests; fails (exit code 14) if any project's own assembly is under 90% line coverage.
- `pwsh scripts/test.ps1`: same, plus the merged HTML report at `coverage/report/index.html`.
- Visual Studio: **Test Explorer** (Test → Test Explorer) lists and runs the xUnit v3 tests on Microsoft.Testing.Platform (built in with Visual Studio 2026; in 2022 17.14+ enable the testing-platform option under Tools → Options → Preview Features if tests aren't discovered). The 90% coverage gate is enforced by `dotnet test` / `scripts/test.ps1`, so run one of them in **View → Terminal** before committing.

## 🔧 Configuration reference
<table: key, where (appsettings/user-secrets/env), required, default, purpose>

## ➕ Adding a feature
Open Claude Code in this folder and run `/add-feature <PluralName>`. To change an existing service, endpoint, validator, query or field, run `/modify-feature`. Both follow `.claude/rules`, test-first, and first write an implementation plan under `.artifacts/<feature>/` for you to approve or revise (rule 10).

## 🩺 Troubleshooting
<exit code 14, cannot connect to database (a database that merely doesn't exist yet is created on the first Development start; the log says so at Information), certificate errors, Visual Studio shows "Inconsistent Line Endings" (run `pwsh scripts/normalize-line-endings.ps1`), port already in use (the chosen ports from `.scaffold.json`; change them in both launchSettings files and `.scaffold.json`), [docker] Docker not running / container won't start>
````

## CLAUDE.md template (generated project)

```markdown
# {Project} API — guidance for Claude

<one-line description>. Generated by asp-net-web-api-scaffolder; choices are in `.scaffold.json`.

## Commands (run from this folder)
- Build: `dotnet build` (warnings are errors)
- Test + coverage gate (≥ 90% per assembly): `dotnet test` · HTML report: `pwsh scripts/test.ps1`
- Run: `dotnet run --project {Project}.AppHost` [aspire] or `dotnet run --project {Project}.API`
- Migration: `dotnet tool run dotnet-ef migrations add <Name> --project {Project}.Infrastructure --startup-project {Project}.Infrastructure --output-dir Database/Migrations`

## Rules
`.claude/rules/01`–`10` are binding and win over skills and agent defaults. Test-first is mandatory. Code follows DRY and OOP/SOLID (rule 09): never repeat logic, reuse a base class, helper or constant instead.
**Before any source change**, write an implementation plan to `.artifacts/<feature-short-name>/<YYYY-MM-DD>-<summary>.md` (rule 10) and ask the user to approve or revise it. No source file changes until it is approved.

## Workflows
- New resource/endpoint set: `/add-feature`
- Change existing logic, an endpoint, a method or a field: `/modify-feature`
- Review against conventions: `conventions-reviewer` agent
- C# implementation help: `C# Expert` agent, `csharp-dotnet`, `csharp-xunit`, `ef-core` skills (subordinate to the rules)
```
