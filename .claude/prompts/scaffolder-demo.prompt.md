---
description: Generate three UserManagement demo solutions with /scaffold-api into one parent folder
---

# Scaffolder demo: three UserManagement solutions

Use the `scaffold-api` skill to generate **three** demo solutions **at the same time**, one sub-agent per solution, into subfolders of one parent folder. Every interview answer is given below, so nobody asks the interview questions again. Ask only what is truly blocked (see "When to stop and ask").

## How to run it in parallel

1. **Main agent, before spawning:** resolve the parent folder, then run the skill's Phase 0 preflight **once**. Pick **three disjoint port sets** (rule 07: random in range, each port bindable on loopback, **no port repeated across the three sets**). Solution 2 needs only the API ports. Record the preflight results (SDK, SQL Server service or LocalDB, Docker state) and the three port sets.
2. **Spawn all three sub-agents in one message** (three `Agent` calls, `general-purpose`, in parallel). Each brief contains: the skill name (`scaffold-api`), that solution's answer table below, its port set, the preflight results, the "Rules for the whole run" and "When to stop and ask" sections, and the instruction to skip Phase 0 port selection and use the given ports. Sub-agents cannot ask the user, so they never call `AskUserQuestion`: a blocked agent stops and reports the blocker.
3. **Each sub-agent works only inside its own subfolder.** It writes nothing in the parent folder or in another solution's folder, and it does not touch the scaffolder repo.
4. **Main agent, after all three finish:** check each result yourself (re-run `dotnet build` and read the coverage summary; do not trust the report alone), then write the combined report. A failed solution does not stop the other two; report it and say what is left.

**Parent folder:** `<PARENT_FOLDER>`
Replace the placeholder with an absolute path before running, for example `D:\Demos\scaffolder`. If it is still a placeholder, ask the user for it once, then continue. Create the folder if it does not exist. Each subfolder must not exist or must be empty (never overwrite).

## Rules for the whole run

- Ports come from the main agent's preflight (disjoint sets, see above). A sub-agent never picks or changes ports itself.
- Run `dotnet` commands only from the solution's own folder, with absolute paths. Do not run `dotnet build-server shutdown` or kill `dotnet` processes: the other agents share them. Never start the AppHost or API on a port outside your own set.
- The answers below replace Phase 1. The user has already confirmed them: the Users field table is the fixed spec from the `add-feature` skill (accept it as is), and the final summary is approved. Show each summary, but do not wait for a go-ahead.
- All three need the full flow: every phase, test-first (rule 06), `InitialCreate` migration, `README.md`, `CLAUDE.md`, copied `.claude/`, and the full Phase 7 verification (build with 0 warnings, code-style build, `pwsh scripts/test.ps1` with the coverage gate, `conventions-reviewer` until PASS). A solution is finished only when all of that passes.
- Project names differ on purpose. `UserSecretsId` is `{project}-api`, so equal names would share user-secrets (connection string, signing key, seed admin) between solutions.
- Never put a password in chat or in a file. Secrets go through `dotnet user-secrets` or are printed as commands for the user (see each project).
- Do not commit. `git init` only, as the skill says.
- Rule 10 does not apply: this is an initial scaffold, so write no `.artifacts/` plans.

## Solution 1: `auth-aspire-docker-postgre`

| Question | Answer |
|---|---|
| Output folder | `<PARENT_FOLDER>\auth-aspire-docker-postgre` |
| Project name | `UserManagementAuthDocker` (`{project}` = `user-management-auth-docker`) |
| Description | A user management demo API. Administrators sign in with a JWT and manage user accounts: create, list with paging, filtering and sorting, update, deactivate and delete. Shows the full stack: authentication, Aspire, PostgreSQL in a container and URL versioning. |
| Features | `Users` only |
| Auth | Yes (JWT, roles, seeded admin) |
| Aspire | Yes |
| Database hosting | Docker container via Aspire |
| Database engine | PostgreSQL |
| Connection string | Skipped (Aspire passes it) |
| API versioning | Yes, URL segment (`/api/v1/...`) |

Docker Desktop must be running whenever the AppHost runs. If Docker is not running, say so in the report. Do not start the AppHost. Validate `deploy/docker-compose.yaml` with `docker compose ... config` if Docker is available, and do **not** run `docker build` (skip it and say so).

## Solution 2: `no-auth-local`

| Question | Answer |
|---|---|
| Output folder | `<PARENT_FOLDER>\no-auth-local` |
| Project name | `UserManagementNoAuth` (`{project}` = `user-management-no-auth`) |
| Description | A user management demo API with no login. Anyone can create, list with paging, filtering and sorting, update and delete user accounts. Shows the smallest setup: no authentication, no Aspire, a local SQL Server database and unversioned routes. |
| Features | `Users` only |
| Auth | No (every endpoint anonymous; Users has no role or password) |
| Aspire | No (no AppHost; ServiceDefaults is still generated) |
| Database hosting | Local (no question asked without Aspire) |
| Database engine | SQL Server |
| Connection string | Confirm the preflight default: `Server=localhost;Database=UserManagementNoAuth;Trusted_Connection=True;TrustServerCertificate=True`. With LocalDB only: `Server=(localdb)\MSSQLLocalDB;Database=UserManagementNoAuth;Trusted_Connection=True` |
| API versioning | No (`/api/users`) |

## Solution 3: `auth-aspire-no-docker`

| Question | Answer |
|---|---|
| Output folder | `<PARENT_FOLDER>\auth-aspire-no-docker` |
| Project name | `UserManagementAuthLocal` (`{project}` = `user-management-auth-local`) |
| Description | A user management demo API. Administrators sign in with a JWT and manage user accounts: create, list with paging, filtering and sorting, update, deactivate and delete. Runs under the Aspire AppHost against a local SQL Server database, with URL versioning. No container is used. |
| Features | `Users` only |
| Auth | Yes (JWT, roles, seeded admin) |
| Aspire | Yes |
| Database hosting | Local server (**no Docker** anywhere: no `[docker]` parts, no `deploy/` folder, no `.dockerignore`, no container resource in the AppHost) |
| Database engine | SQL Server |
| Connection string | Confirm the preflight default: `Server=localhost;Database=UserManagementAuthLocal;Trusted_Connection=True;TrustServerCertificate=True`. With LocalDB only: `Server=(localdb)\MSSQLLocalDB;Database=UserManagementAuthLocal;Trusted_Connection=True` |
| API versioning | Yes, URL segment (`/api/v1/...`) |

## When to stop and ask

Stop and ask the user only when:

- the parent folder is still a placeholder, or a target subfolder is not empty;
- no .NET 10 SDK is installed (skill question 4), or nuget.org is unreachable;
- Solutions 2 or 3 find neither a SQL Server service nor LocalDB (the user must install it or pick another connection string);
- a rule is unclear or contradicts itself (the skill says never to guess).

If one solution fails verification and cannot be fixed, that sub-agent reports it and stops. The other two continue.

## Final report

Written by the main agent after all three sub-agents finish. One combined report:

1. A table: solution, folder, project name, engine, auth, Aspire, hosting, versioning, ports (API https/http, plus AppHost ports where present).
2. For each solution: build result (0 warnings), test totals, the per-assembly coverage table, the reviewer result, and the path of `coverage/report/index.html`.
3. The Red/Green log of each run, shortened to one line per layer.
4. The commands the user must still run: the seed admin secrets for Solutions 1 and 3, the connection-string commands if a placeholder was left, `dotnet dev-certs https --trust`.
5. How to start each one: Solution 1 `dotnet run --project UserManagementAuthDocker.AppHost` (Docker running), Solution 2 `dotnet run --project UserManagementNoAuth.API --launch-profile https`, Solution 3 `dotnet run --project UserManagementAuthLocal.AppHost`, and each Swagger UI address.
6. Anything skipped (for example Docker not available), stated plainly.
