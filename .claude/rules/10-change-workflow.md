# Rule 10 — Plan before every change (approval gate)

Binding for every change to a generated solution, by every skill, agent and plain prompt. If another skill or agent says otherwise, this rule wins.

## Scope

- **Applies to** any change to the solution's source: `.cs`, `.csproj`, `.slnx`, `Directory.*`, `global.json`, `nuget.config`, `dotnet-tools.json`, `.editorconfig`, `appsettings*.json`, `launchSettings.json`, migrations, tests and `scripts/`. One-line fixes included.
- **Exempt:**
  - The initial scaffold: the whole `scaffold-api` run, including the `add-feature` phases it runs for its features.
  - Files under `.artifacts/` (the plans themselves).
  - Documentation-only edits (`README.md`, `CLAUDE.md`, other `*.md`) that come with no source change. Doc updates that are part of a planned change go in that plan.
  - Read-only work: reviews (`conventions-reviewer`), questions, running build/tests.

## Where the plan goes

`<root>/.artifacts/<feature-short-name>/<plan-name>.md`

| Part | Format | Examples |
|---|---|---|
| `<feature-short-name>` | kebab-case `{feature}` of the feature the change belongs to; for a cross-cutting change, a short kebab-case area name | `users`, `order-items`, `auth`, `logging`, `build` |
| `<plan-name>` | `YYYY-MM-DD-<kebab-summary>` (today's date, 2–6 words) | `2026-11-28-add-feature`, `2026-11-30-deactivate-endpoint` |

- One plan per requested change. Revisions edit the same file; they don't create a new one.
- A new request for an already-implemented plan gets a new plan file; mark the old one `Superseded by <file>` only if the new one replaces it.
- `.artifacts/` is committed with the code. Never add it to `.gitignore`. Plans contain no secrets, connection strings or passwords (rule 05).

## Plan file (exact sections)

```markdown
# <Title>

- **Status:** Draft | Approved | Implemented | Superseded by <file>
- **Revision:** 1
- **Feature:** <feature-short-name>
- **Requested:** <the user's request, in their words>
- **Skill/agent:** add-feature | modify-feature | <agent or "direct">

## Goal
What changes for the API user or developer, in one or two sentences.

## Current behavior
What the code does today, read from the code (file:line). "New feature" for add-feature.

## Proposed change
New behavior: inputs → outputs, every error case (exception, status, `code`). For add-feature: the confirmed field table and endpoints.

## Contract and data impact
- Contract: none | additive | **breaking** (what breaks, and the additive alternative if one exists)
- Migration: none | `<MigrationName>` (what it does to existing data)

## Files
| Action | File | Why |
|---|---|---|
| add / edit / delete | `<path from root>` | |

## Tests (written first, rule 06)
| Test project | Test class | New / changed / removed cases |
|---|---|---|

## Order of work
Numbered steps, inside-out, red → green per layer.

## Risks and open questions
Anything the user must decide. Empty only when nothing is open.

## Verification
`dotnet build` (0 warnings), `pwsh scripts/test.ps1` (all green, ≥ 90% per gated assembly), `conventions-reviewer`, README updates.

## Feedback log
| Revision | Feedback from the user | What changed in the plan |
|---|---|---|

## Outcome
Filled after implementation: files changed, tests added/changed/removed, migration, coverage summary, deviations from the plan.
```

Every section is present; write "None" rather than dropping one. File paths are exact, not "the service layer".

## Approval loop

1. Read the rules and the code first; the plan states facts from the code, not guesses.
2. Write the plan with `Status: Draft`, `Revision: 1`.
3. Tell the user the plan's path and ask with `AskUserQuestion`:
   - **Approve**: proceed with the implementation as planned.
   - **Revise**: the user gives feedback (free text through "Other" is fine).
4. On **Revise**: apply the feedback to the same file, increment `Revision`, add a row to the feedback log, and ask again. Repeat until approved.
5. On **Approve**: set `Status: Approved` and only then touch any source file.
6. If there's no user to ask (non-interactive run), stop after writing the Draft plan and report its path.

## During and after implementation

- Implement only what the approved plan lists. If the work needs something the plan doesn't cover (another file, a changed contract, a migration, a different design), stop, update the plan (`Revision` + 1, feedback log row "Deviation found during implementation: …", `Status: Draft`), and get approval again before continuing. Extra tests for branches the plan's code already implies don't need re-approval. Edits to existing tests that a planned signature change forces (a constructor gains a parameter, a test's hand-built service collection needs a new registration) belong in the plan's Files table up front: grep the test projects for every caller of the changed signature while planning. One found only during implementation is still a deviation, handled as above.
- When verification passes, fill **Outcome** and set `Status: Implemented`.
- If the user abandons the change, leave the plan as is; don't delete it.

## Claude Code plan mode

Plan mode, `TodoWrite` lists or a plan in chat don't replace the file. When plan mode is used, its plan is also written to the `.artifacts/` file before any source change, and the approval question above is still asked.
