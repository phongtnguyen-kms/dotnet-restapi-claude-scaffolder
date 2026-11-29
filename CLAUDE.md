# ASP.NET Web API Scaffolder

This repository has no application code. It holds the Claude Code **rules, skills and agents** that generate ASP.NET Core Web API solutions that are consistent, tested and opinionated. The generated solutions use a layered (Clean) architecture organised into seven numbered solution folders.

## How to use

- New solution: `/scaffold-api`. It interviews you, runs preflight checks, generates the solution, and verifies it (build, tests, 90% coverage gate, conventions review).
- New feature in a generated solution: `/add-feature <PluralName>` (also copied into every generated solution).
- Change existing behavior in a generated solution (service logic, endpoint, validator, query, entity field): `/modify-feature` (also copied).
- Review a generated solution: ask for the `conventions-reviewer` agent.
- Every source change in a generated solution (after the initial scaffold) starts with an implementation plan in `.artifacts/<feature-short-name>/<plan-name>.md` that the user approves or revises before any code is touched (rule 10). This applies to skills, agents and plain prompts alike.

## Layout

| Path | Purpose |
|---|---|
| `.claude/rules/01-project-structure.md` | Projects, solution folders, README solution tree (exact), dependency table, test projects, naming |
| `.claude/rules/02-build-and-packages.md` | Root files (exact), pinned package versions, coverage wiring, `.editorconfig` (`var` only for built-in types, no IDE0040 on interfaces), LF line endings (`.gitattributes`, `scripts/normalize-line-endings.ps1`), `scripts/test.ps1` |
| `.claude/rules/03-api-conventions.md` | REST/controllers, kebab-case routes, optional URL-segment API versioning, partial PUT, row version + ETag/If-Match, envelope, ProblemDetails, paging/filter/sort, validation, OpenAPI/Swagger, `Program` |
| `.claude/rules/04-data-access.md` | EF Core, engine-specific IDs (SequentialGuid / UUID v7), date types by meaning (DateTimeOffset UTC / DateOnly / TimeOnly; never DateTime), audit, soft delete, Repository + Unit of Work, migrations, engines |
| `.claude/rules/05-logging-configuration-secrets.md` | Serilog behind `ILoggingService`, options, user-secrets |
| `.claude/rules/06-testing.md` | Test-first, xUnit v3 on MTP, Shouldly/NSubstitute/SQLite, coverage gate, architecture tests |
| `.claude/rules/07-aspire.md` | ServiceDefaults (always), AppHost (optional), database hosting (local or Docker via Aspire, user's choice), hand-written Dockerfile + compose for production [docker], per-machine ports |
| `.claude/rules/08-auth.md` | JWT login, roles + policies, seeded admin (optional) |
| `.claude/rules/09-code-style-services-mapping.md` | Fixed C# choices, service pattern, Mapperly |
| `.claude/rules/10-change-workflow.md` | Plan-before-change gate: `.artifacts/<feature>/<plan>.md`, approve/revise loop (not for the initial scaffold) |
| `.claude/skills/scaffold-api/` | Interview → preflight → generation phases → verification; README/CLAUDE.md templates |
| `.claude/skills/add-feature/` | Field inference, Users spec, exact per-feature file list, test-first order |
| `.claude/skills/modify-feature/` | Change spec, change kind → files to touch, test-first order, migration, verification |
| `.claude/skills/csharp-dotnet`, `csharp-xunit`, `ef-core` | General C#/xUnit/EF guidance (subordinate to the rules) |
| `.claude/agents/CSharpExpert.agent.md` | General .NET implementation agent (subordinate to the rules) |
| `.claude/agents/conventions-reviewer.md` | Read-only rule checker |

## Precedence

1. The user's explicit answer in the current session
2. `.claude/rules/01`–`10`
3. Skills (`scaffold-api`, `add-feature`, `modify-feature`, then `csharp-dotnet`, `csharp-xunit`, `ef-core`)
4. Agent defaults (`C# Expert`)

## Maintaining the scaffolder

- **Determinism is the point.** Change a convention in its rule file. Never let a generated solution drift from the rules.
- Package versions live only in rule 02. To upgrade, bump them there, scaffold a throwaway solution, and confirm `dotnet build` (0 warnings) and `dotnet test` (gate passes) before committing.
- Keep the rules specific: exact file names, exact code for infrastructure pieces, explicit patterns for per-feature code. Avoid vague guidance like "use best practices".
- Bump `scaffolderVersion` in the `scaffold-api` skill's `.scaffold.json` template when a rule changes the generated output.
