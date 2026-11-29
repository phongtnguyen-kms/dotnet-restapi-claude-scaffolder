# 🏗️ ASP.NET Web API Scaffolder

Claude Code toolkit. Generates a full, tested ASP.NET Core Web API solution from a short interview.

No app code here. Only **rules, skills and agents** that tell Claude exactly what to build.

> `.NET 10` · `SQL Server / PostgreSQL` · `Clean architecture` · `90% coverage gate` · `Aspire (optional)`

## 🎯 Purpose

- ⚡ Skip days of setup. Get a building, tested API in one session.
- 📏 Same rules every time. Same answers → same solution.
- 🧱 Opinionated layers, so every team project looks alike.
- 🧪 Test-first. Build has 0 warnings. Coverage ≥ 90%.

## 🚀 How to use

Open Claude Code in this folder, then:

| Command | What it does |
|---|---|
| `/scaffold-api` | 🆕 New solution. Interview → generate → verify |
| `/add-feature <PluralName>` | ➕ New entity + CRUD endpoints in a generated solution |
| `/modify-feature` | ✏️ Change service logic, endpoint, validator, query or field |
| `conventions-reviewer` agent | 🔍 Read-only check against the rules |

Both `add-feature` and `modify-feature` are copied into every generated solution. Use them there.

## ❓ What the tool asks you

`/scaffold-api` interviews you (nothing is written until you confirm the summary):

1. 📁 **Output folder**: absolute path, must be empty or new
2. 🏷️ **Project name**: PascalCase, e.g. `OrderHub`
3. 📝 **Description**: domain, users, goals (2–5 sentences)
4. 🧩 **.NET version**: only if no .NET 10 SDK found
5. 🗄️ **Database engine**: SQL Server or PostgreSQL (only if not detected)
6. 🔌 **Connection string**: confirm default (skipped for Docker hosting)
7. 📦 **First features**: `Users` plus any plural nouns, e.g. `Products, Orders`
8. 🔑 **Auth**: JWT login, roles, seeded admin? (only if Users picked)
9. 🛰️ **Aspire**: add AppHost? (recommended)
10. 🐳 **Database hosting**: local server or Docker via Aspire (only with Aspire)
11. 🔢 **API versioning**: URL segment `/api/v1/...` or none

Then Claude proposes **fields per feature**. You confirm each table.

## 📋 Decide before you run

- 📁 Empty output folder path
- 🏷️ Project name
- 🎯 Domain description and the features you need (with rough fields)
- 🗄️ Engine: SQL Server or PostgreSQL
- 🏠 DB location: installed server, or Docker container
- 🔑 Need login and roles? Need Aspire? Need versioning?
- 🔒 Connection string. Have the password ready, but never paste it in chat. Claude prints the command for you to run.

### ✅ Machine requirements

| | Needed | Notes |
|---|---|---|
| .NET 10 SDK | ✅ | Required |
| nuget.org access | ✅ | Required |
| PowerShell 7 (`pwsh`) | ✅ | For `scripts/test.ps1` |
| SQL Server or PostgreSQL | ⚠️ | Unless using Docker hosting |
| Docker Desktop | 🐳 | Only for Docker hosting |
| Aspire CLI | 💡 | Only to generate the compose file |
| git | 💡 | Optional. `git init` only, no commit |

Preflight checks all of this for you and picks free local ports.

## 📦 What you get

A solution in your folder:

- 🧱 **7 solution folders**, 12 projects, test project per project with logic
- 🌐 REST controllers, kebab-case routes, optional `/api/v1`
- 📨 Standard envelope, ProblemDetails errors with `code` + `traceId`
- 📄 Paging, filter, sort on every list
- ✏️ Partial `PUT`, 🔄 `ETag` / `If-Match` concurrency
- 🗄️ EF Core, Repository + Unit of Work, soft delete, audit columns, `InitialCreate` migration
- 🔑 JWT auth, roles, policies, seeded admin *(optional)*
- 🛰️ Aspire AppHost + ServiceDefaults *(AppHost optional)*
- 📖 OpenAPI + Swagger UI
- 📝 Serilog, correlation id
- 🧪 xUnit v3 tests, HTML coverage report
- 📚 `README.md`, `CLAUDE.md`, `.scaffold.json`, copied `.claude/` rules
- 🗂️ `.artifacts/` folder for change plans

## 🗂️ Folder structure

### This repo

```
.claude/
├── rules/    01–10  the law: structure, packages, API, data, logging, tests, Aspire, auth, style, change workflow
├── skills/   scaffold-api · add-feature · modify-feature  (scaffolder-specific)
│             csharp-dotnet · csharp-xunit · ef-core       (community, customized)
└── agents/   CSharpExpert · conventions-reviewer
CLAUDE.md     entry guidance and precedence
```

| Rule | Topic |
|---|---|
| 01 | 🧱 Projects, layers, dependencies |
| 02 | 📦 Build files, pinned packages, `.editorconfig` |
| 03 | 🌐 REST, envelope, errors, paging, OpenAPI |
| 04 | 🗄️ EF Core, ids, dates, audit, soft delete |
| 05 | 📝 Serilog, options, user-secrets |
| 06 | 🧪 Test-first, coverage gate |
| 07 | 🛰️ Aspire, DB hosting, ports |
| 08 | 🔑 JWT auth |
| 09 | 🎨 Code style, services, Mapperly |
| 10 | 📋 Plan before every change |

**Precedence:** your answer → rules → skills → agent defaults.

### 🤝 Community tools

| Skill | Origin | Role here |
|---|---|---|
| `csharp-dotnet` | 🌍 Community-built, 🔧 customized for this scaffolder | General C# / .NET 10 guidance |
| `csharp-xunit` | 🌍 Community-built, 🔧 customized for this scaffolder | xUnit testing guidance |
| `ef-core` | 🌍 Community-built, 🔧 customized for this scaffolder | EF Core guidance |

- ⚠️ They are **subordinate to the rules**. If a skill and a rule disagree, the rule wins (e.g. rule 04 overrides the "no public setters" advice).
- 🔧 Edits made to fit this scaffolder are intentional. Re-check them before pulling updates from the original sources.
- 📦 They are copied into every generated solution under `.claude/skills/`.
- 🧩 `scaffold-api`, `add-feature`, `modify-feature` and `conventions-reviewer` are scaffolder-specific, not community tools.

### Generated solution

```
{project}-api.slnx
├── 1. API             AppHost (optional), ServiceDefaults, API
├── 2. Business        Logging, Services
├── 3. Data            Contracts
├── 4. Infrastructure  Infrastructure, Repository
├── 5. Domain          Domain
├── 6. Shared          Configuration, Messages, Validators
└── 7. Tests           Test/{Project}.<X>.Tests
```

Dependencies point inward. Domain depends on nothing. `Architecture.Tests` enforces it.

## 🧭 Recommended steps

1. 📝 Write your domain description and feature list first.
2. 🔌 Start SQL Server / PostgreSQL, or Docker Desktop.
3. 🆕 Run `/scaffold-api`. Scaffold **one solution at a time** (ports are picked per machine).
4. 👀 Check each feature's field table carefully before confirming.
5. ✅ Wait for verification: build (0 warnings), full tests ≥ 90%, reviewer PASS.
6. 🔒 Run the printed secret commands (passwords, seed admin).
7. 🔐 `dotnet dev-certs https --trust`, then run the AppHost or API.
8. 🌐 Open Swagger UI at `https://localhost:{port}/swagger`.
9. ➕ Grow with `/add-feature` and `/modify-feature` inside the new solution.
10. 📋 Approve the plan in `.artifacts/` before any change lands.
11. 💾 Commit yourself. Scaffolder never commits.

### 💡 Tips

- Never edit generated migrations or compose files by hand.
- Run `pwsh scripts/normalize-line-endings.ps1` after generating files (keeps LF).
- Change a convention in the **rule file**, not in one generated solution.
- Bump package versions only in rule 02. Test with a throwaway scaffold.

## 🛠️ Maintaining the scaffolder

- 🎯 Determinism is the point. Rules give exact files and code.
- 📦 Versions live only in rule 02.
- 🔖 Bump `scaffolderVersion` in the `scaffold-api` skill's `.scaffold.json` when output changes.
