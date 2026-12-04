# git-archaeologist

> Answers the question every developer asks in an unfamiliar codebase: **"Why was this code written this way?"**

Select a piece of code and git-archaeologist digs through its history (git blame, commit messages, pull requests and review comments), retrieves the most relevant context and has an LLM explain the *intent* behind it. Every claim is cited back to a PR, commit or issue.

![Next.js](https://img.shields.io/badge/Next.js-14-black) ![TypeScript](https://img.shields.io/badge/TypeScript-5-blue) ![tRPC](https://img.shields.io/badge/tRPC-11-2596be) ![Postgres](https://img.shields.io/badge/Postgres-pgvector-336791) ![Status](https://img.shields.io/badge/status-MVP%20in%20progress-yellow)

## How it works

```
GitHub OAuth ──► pick repo & file ──► select lines
                                          │
              git blame → commits → PRs → review comments
                                          │
                     chunk + embed ──► pgvector similarity search
                                          │
               top-k context ──► LLM "code historian" prompt ──► cited answer
                                          │
                                stored as a Finding
```

The LLM is constrained to explain **why, not what**, to cite every claim (`PR #42`, `commit abc1234`) and to say *"Not enough history to determine this"* instead of guessing.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| App | Next.js 14 App Router | Full-stack in one repo; server components for auth-gated pages |
| API | tRPC | End-to-end type safety, no API contract drift |
| Data | Drizzle ORM + Postgres (Neon) + pgvector | Relational data and vector search in one database |
| Jobs | BullMQ + Redis | Repo ingestion is slow, so it runs async and retriable |
| Auth | NextAuth (GitHub OAuth) | Access to the user's repos |
| LLM | Groq | Fast inference for interactive answers |
| Billing | Stripe | SaaS plans |

## Data model

`users` · `repos` · `commits` · `pull_requests` · `embeddings` · `findings`

## Getting started

```bash
npm install
cp .env.example .env.local      # fill in DB, GitHub OAuth, Groq and Redis values
npm run db:push                 # create the schema
npm run dev                     # app on http://localhost:3000
npm run worker                  # background ingestion worker (separate terminal)
```

## Roadmap

- [x] GitHub OAuth, repo list and file tree
- [x] Blame + commit + PR retrieval via the GitHub API
- [x] Cited-answer prompt and Finding storage
- [ ] Full-history ingestion in the BullMQ worker
- [ ] Replace keyword-frequency embeddings with a real embedding model
- [ ] Pull linked issue threads into the context
- [ ] Stripe plans and usage limits

## License

MIT
