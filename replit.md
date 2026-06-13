# SpeakWise – AI Communication Coach

An AI-powered communication learning platform that helps users master interviews, public speaking, networking, leadership, and everyday conversations through structured modules, AI coaching, practice arenas, and assessments.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, served at /api)
- `pnpm --filter @workspace/speakwise run dev` — run the frontend (served at /)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — token signing key

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS + Wouter (routing) + Recharts (charts) + Framer Motion
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Auth: Custom HMAC token (stored as `speakwise_token` in localStorage)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — single source of truth for all API contracts
- `lib/db/src/schema/` — Drizzle schema files (users, modules, chat, practice, assessments, gamification)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/api-server/src/lib/auth.ts` — HMAC token generation/verification
- `artifacts/speakwise/src/` — React frontend
- `lib/api-client-react/src/generated/` — generated React Query hooks (do not edit)
- `lib/api-zod/src/generated/` — generated Zod schemas (do not edit)

## Architecture decisions

- Contract-first API: OpenAPI spec gates codegen which gates the frontend — never hand-write types that codegen produces
- Custom HMAC auth (no external JWT library) using `SESSION_SECRET` env var; tokens stored client-side in localStorage
- AI responses are rule-based with scenario awareness (not LLM-backed); designed for easy swap to real LLM later
- 16 learning modules seeded in DB; lesson content is editable via admin panel
- Communication scores (confidence, clarity, listening, professionalism, persuasion) are computed per session and averaged into a single `communicationScore` on the user record

## Product

- **Landing page** — Hero, features, how-it-works, testimonials
- **Auth** — Register, login, forgot password (with route guards)
- **Dashboard** — Stats overview, daily challenge, recent activity, radar chart
- **Learning Modules** — 16 modules (beginner → advanced), lesson tracking, progress indicators
- **AI Coach** — Chat interface with 7 scenario types (interview, public speaking, networking, etc.)
- **Practice Arena** — Choose scenario type, submit response, receive scored evaluation
- **Assessments** — 5 assessment types with question flows and score breakdowns
- **Progress Analytics** — Area chart (trend), bar chart (weekly XP), radar chart (skill scores)
- **Achievements** — 12 badges (common/rare/epic/legendary), XP/level tracker
- **Profile** — View info, certificates, learning history
- **Admin Panel** — User table, platform stats (admin role only)

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- After any change to `lib/db/src/schema/`, run `pnpm run typecheck:libs` before running the API server typecheck, otherwise `@workspace/db` exports appear missing
- After schema changes, run `pnpm --filter @workspace/db run push` to apply to dev DB
- Always re-run codegen after OpenAPI spec changes: `pnpm --filter @workspace/api-spec run codegen`
- Auth token key in localStorage: `speakwise_token`
- Admin credentials: admin@speakwise.com / admin123
- Demo user: alex@example.com / password123

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
