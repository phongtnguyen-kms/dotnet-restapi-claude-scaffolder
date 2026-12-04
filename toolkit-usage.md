# 📊 Run time and token usage

Back to [README.md](README.md). Measured from 7 full `/scaffold-api` sessions on **Sonnet 5.5** (auth, Docker/PostgreSQL, Aspire variants), 2026-11-29 to 2026-12-04. Read from Claude Code session transcripts. Each session ran the whole flow: interview, generate, red/green tests, full test run, conventions review.

| Metric | Average | Range |
|---|---|---|
| Active run time | **~55 min** | 38 – 77 min |
| Model calls | ~92 | 76 – 117 |
| Output tokens | **~262 K** | 248 K – 305 K |
| Fresh input tokens | ~193 | 158 – 240 |
| Cache-write tokens | ~0.62 M | 0.43 M – 0.94 M |
| Cache-read tokens | ~34.4 M | 28.1 M – 40.5 M |

- **Active time** = sum of gaps between events, each gap capped at 10 min, so time you spent away (answering the interview, overnight idle) is not counted.
- Almost all input is cache reads: the rules are re-read every turn, which is cheap. The billable bulk is output (~262 K) plus cache writes (~0.6 M).
- Smaller runs (`/add-feature`) are much shorter. Not measured here.
- Numbers vary with options chosen (more features, auth, Docker, Aspire add time), machine speed and NuGet restore.
- Short or aborted sessions, and runs on other models, are excluded.
