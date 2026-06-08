# Project Context — [Your Project Name]

## What this project is
[One sentence. What does it do? Who uses it?]

## Tech stack
- Frontend: [React / Next.js / Vue / Angular]
- Backend: [Node.js / NestJS / Python / etc.]
- Database: [PostgreSQL / MongoDB / Supabase / etc.]
- Deployment: [Vercel / Railway / AWS / etc.]

## File structure
```
src/
├── components/    ← React components
├── pages/         ← routes / pages
├── lib/           ← shared utilities
├── api/           ← API routes or controllers
└── styles/        ← CSS / Tailwind
```

## Conventions
- Commit messages: conventional commits (feat:, fix:, refactor:, docs:)
- Branch naming: feature/[ticket]-[short-description]
- PR titles: short, under 70 characters
- Tests: [Jest / Vitest / Playwright] — run before every PR

## Rules (Claude Code follows these)
- Never push directly to main. Always use a PR.
- Never commit .env files or API keys.
- Run lint before committing.
- One logical change per commit. Don't bundle unrelated changes.
- If unsure about a change, ask before making it.

## What I'm working on right now
[Update this weekly. Current sprint, current feature, current bug.]
