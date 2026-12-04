# How to run the scaffolder

Full steps, from an empty machine to a running API. Short version: [README.md](README.md).

## 1. Check your machine

| Tool | Needed | Check |
|---|---|---|
| .NET 10 SDK | yes | `dotnet --list-sdks` shows `10.0.x` |
| nuget.org access | yes | `dotnet nuget list source` or open https://api.nuget.org/v3/index.json |
| PowerShell 7 | yes | `pwsh --version` |
| Claude Code | yes | `claude --version`, or the Claude desktop app (Code tab) |
| SQL Server or PostgreSQL | unless Docker hosting | service running, you know the connection details |
| Docker Desktop | only for Docker hosting | `docker version` works |
| git | optional | `git --version` |

Preflight inside `/scaffold-api` re-checks all of this and picks free local ports.

## 2. Get the toolkit

```powershell
git clone https://github.com/phongtnguyen-kms/dotnet-restapi-claude-scaffolder.git
cd dotnet-restapi-claude-scaffolder
```

No clone? Download the repo as zip and extract it. You need the `.claude` folder and `CLAUDE.md`.

## 3. Install

Pick one. Run from the repo root.

### Option A: per project (`.claude` of a folder you choose)

```powershell
$target = "D:\Work\MyApi"
New-Item -ItemType Directory -Force "$target\.claude" | Out-Null
Copy-Item .\.claude\* "$target\.claude" -Recurse -Force
Copy-Item .\CLAUDE.md "$target\CLAUDE.md" -Force
```

Then open Claude Code in `$target`.

### Option B: per user (`~\.claude`)

```powershell
$dest = Join-Path $HOME ".claude"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item .\.claude\* $dest -Recurse -Force
```

cmd:

```cmd
xcopy /E /I /Y .claude "%USERPROFILE%\.claude"
```

### Option C: run straight from the clone

No install. Open Claude Code **in the clone folder**. Everything is already in place.

### Notes

- Copy overwrites same-named files. Back up your own `rules`, `skills` or `agents` first.
- Installed items: `rules/01`–`10`, skills `scaffold-api`, `add-feature`, `modify-feature`, `csharp-dotnet`, `csharp-xunit`, `ef-core`, agents `CSharpExpert`, `conventions-reviewer`.
- Verify: start Claude Code, type `/` and look for `scaffold-api`. Missing → wrong folder, or restart Claude Code.

## 4. Prepare your answers

Decide before running (nothing is written until you confirm a summary):

1. Output folder: absolute path, empty or new
2. Project name: PascalCase, e.g. `OrderHub`
3. Description: domain, users, goals (2–5 sentences)
4. Database engine: SQL Server or PostgreSQL
5. Features, plural nouns: `Users`, `Products`, `Orders` ... with rough fields
6. Auth (JWT, roles, seeded admin)? Aspire AppHost? API versioning (`/api/v1/...`)?
7. Database hosting: your installed server, or Docker via Aspire (needs Aspire)
8. Connection string. Keep the password ready. Never paste it in chat.

Start the database now (service, or Docker Desktop).

## 5. Run `/scaffold-api`

1. In Claude Code, type `/scaffold-api`.
2. Answer the interview questions, in order. Defaults are offered where they exist.
3. Claude proposes a **field table** per feature. Check types, lengths, required flags, filters, sort fields. Correct anything before confirming.
4. Confirm the summary. Generation starts.
5. Claude works in phases: preflight → solution skeleton → each layer test-first (red run, code, green run) → features → migration → docs → verification.
6. Wait for the final report. Expected:
   - `dotnet build`: 0 warnings (also with code-style analyzers)
   - `pwsh scripts/test.ps1`: all tests pass, coverage ≥ 90% per gated assembly
   - `conventions-reviewer`: PASS
   - Red/Green log, coverage table, path to `coverage/report/index.html`
7. Typical duration: about 55 minutes of active work (see README, run time section). Allow longer with many features.

Scaffold **one solution at a time**: local ports are picked per machine.

## 6. First run of the generated API

Work in the output folder.

1. **Secrets.** Claude prints the commands. Run them yourself (the scaffolder never sets passwords):

   ```powershell
   dotnet user-secrets set "ConnectionStrings:Default" "<your connection string>" --project <Project>.API
   dotnet user-secrets set "SeedAdmin:Email" "admin@example.com" --project <Project>.API
   dotnet user-secrets set "SeedAdmin:Password" "<strong password>" --project <Project>.API
   ```

   Skip the connection string with Docker hosting through Aspire (the AppHost passes it). Skip `SeedAdmin` without auth.
2. **Trust the dev certificate:**

   ```powershell
   dotnet dev-certs https --trust
   ```
3. **Start it.**
   - With Aspire: `dotnet run --project <Project>.AppHost`. Open the dashboard, find resource `api`.
   - Without Aspire, or API alone: `dotnet run --project <Project>.API --launch-profile https`
4. **Open Swagger UI:** `https://localhost:<ApiHttpsPort>/swagger`. The port is in `<Project>.API/Properties/launchSettings.json` and `.scaffold.json`.
5. **With auth:** `POST /api/auth/login` (or `/api/v1/auth/login`) with the seeded admin → copy `data.accessToken` → **Authorize** → paste. Tokens last 60 min. No logout.
6. **PUT and DELETE** need `If-Match`: paste the `ETag` from the last GET/POST/PUT, quotes included.
7. Development applies migrations itself on start.

### Production with Docker hosting

```powershell
Copy-Item deploy\.env.example deploy\.env   # fill every value
docker compose --env-file deploy/.env -f deploy/docker-compose.yaml up -d --build
```

Services: `db`, one-shot `migrate`, `api` (port `API_PORT`, default 8080). Put a TLS reverse proxy in front.

## 7. Run the tests yourself

```powershell
pwsh scripts/test.ps1
```

Runs every test project, enforces the 90% gate (exit code 14 when below), writes `coverage/report/index.html`.

## 8. Grow the solution

Open Claude Code **inside the generated solution** (it has its own copy of the rules and skills).

| Need | Command |
|---|---|
| New entity with CRUD endpoints | `/add-feature <PluralName>` |
| Change logic, endpoint, validator, query, field | `/modify-feature` |
| Check against the rules | ask for the `conventions-reviewer` agent |

Before any code changes, Claude writes a plan to `.artifacts/<feature>/<date>-<name>.md`. Read it, then **Approve** or **Revise** (free text). Code is touched only after approval. Plans are committed with the code.

## 9. Commit

The scaffolder only runs `git init`. Review and commit yourself. Keep `.artifacts/`, never commit `deploy/.env` or secrets.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `/scaffold-api` not listed | Wrong folder, or install target not `.claude` at the root of the opened folder. Restart Claude Code |
| Preflight: no .NET 10 SDK | Install it from https://dotnet.microsoft.com/download. `global.json` pins `10.0.100` |
| Restore fails | Check nuget.org access, proxy, VPN. `nuget.config` clears all other sources |
| Tests exit code 14 | Coverage under 90% in one assembly. Open `coverage/report/index.html` |
| Mixed line endings warning | `pwsh scripts/normalize-line-endings.ps1` |
| Port in use | Edit ports in the launchSettings files and `.scaffold.json` `ports` |
| Docker hosting: API cannot connect when run alone | Run through the AppHost, or set `ConnectionStrings:Default` in the API user-secrets |
| Browser warns about HTTPS | `dotnet dev-certs https --trust` |
| HTTP 428 / 412 on PUT or DELETE | Send `If-Match` with the current `ETag`; fetch the resource again if stale |

## Update the toolkit later

Pull the repo, then run the install command again. Existing generated solutions keep their copied rules. Re-copy by hand if you want new rules there.
