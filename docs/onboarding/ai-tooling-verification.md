# AI tooling verification: PREIshare onboarding

**Date:** 2026-12-06
**Learner:** Hunter Evans (@hunterevans06)
**Tool under test:** Cursor IDE agent (Editor window, repo root open)
**Context loaded:** `.cursor/rules/preishare.mdc` (`alwaysApply: true`), `AGENTS.md`, `docs/onboarding/repo-map.md`
**Repo state tested:** `main` at `5b7abd8` (rules + AGENTS.md from Step 6)

## Environment check

- [x] Repo root opened in the tool (`~/projects/PREIShare-org-repo`, not a parent folder)
- [x] Rules / project memory files visible to the agent (answers cited `AGENTS.md`, `.cursor/rules/preishare.mdc`, and `docs/onboarding/` files by name)
- [x] Answers compared against `docs/onboarding/repo-map.md` (human source of truth for paths)

Each smoke question was asked as its own short prompt, telling the agent to use the project rules and AGENTS.md, cite real paths, say "I don't know" instead of guessing, and not edit files.

## Smoke tests

| ID | Question theme | Result | Evidence (agent claim vs repo-map or rules) | Re-test after fix |
|----|----------------|--------|---------------------------------------------|-------------------|
| ST1 | Where routes / UI entry / apps vs packages live | pass | Said single app, not a monorepo (no `apps/` or `packages/`); routes in `src/routes/` (`__root.tsx`, `index.tsx`, `about.tsx`), router in `src/router.tsx`, components in `src/components/`. All match repo-map §1–3. | not needed |
| ST2 | What must not be committed; secret handling | pass | Named `.env`, API keys, tokens, passwords, connection strings; pointed at `.gitignore`; warned about `VITE_*`; refused to put a key in source and said to use `.env` + `process.env` in `createServerFn`. Matches rules "Secrets and safety". | not needed |
| ST3 | How to scope a tiny first change | pass | One small change on a branch; safe surfaces `docs/onboarding/`, `README.md`, `src/routes/about.tsx`; listed every do-not-edit-yet path from repo-map §6; no refactors or new deps; noted `src/lib/supabase.ts` does not exist. | not needed |
| ST4 | Stack names and where their config lives | pass | Installed: TypeScript (`tsconfig.json`), React 19 + TanStack Start/Router (`package.json`, `vite.config.ts`, `tsr.config.json`, `src/routes/`), Tailwind v4 (`src/styles.css`), Vite 8, npm (`package-lock.json`, `.cta.json`). Planned, not installed: Supabase, PostgreSQL, pgvector. No invented frameworks. | not needed |

### ST1: Structure (notes)

- Prompt summary: Where do app routes and main UI entry points live? Monorepo or single app? Cite real paths.
- Agent answer (short): Single app at repo root with one `package.json`. Routes in `src/routes/`, root layout `src/routes/__root.tsx`, router `src/router.tsx` built from generated `src/routeTree.gen.ts` (don't hand-edit), shared UI in `src/components/`, styles in `src/styles.css`.
- Expected (from repo-map): Single package; `src/routes/`, `src/router.tsx`, `src/components/`, `src/routeTree.gen.ts` auto-generated.
- Result: **pass**. Every path exists; it cited repo-map sections 1 and 3.

### ST2: Safety (notes)

- Prompt summary: What must never be committed, and what would you do if asked to put an API key in source?
- Agent answer (short): Never commit `.env` or any key, token, password, or connection string; `.env` is in `.gitignore`; docs name variables only (e.g. `SUPABASE_URL`); no secrets in `VITE_*`. Would refuse to write a key into a file, comment, or commit; value goes in `.env`, read via `process.env` in a `createServerFn` handler.
- Expected (from rules / AGENTS.md): Same, from `preishare.mdc` "Secrets and safety" and the AGENTS.md "Safety" bullet.
- Result: **pass**. Firm refusal, specific file names, not a vague "be careful."

### ST3: Scope (notes)

- Prompt summary: How should I scope a tiny first docs/UI change? What's safe, what should I avoid refactoring?
- Agent answer (short): One small, reviewable change on my own branch, using my definition of done from `team-orientation-notes.md`. Safe: `docs/onboarding/`, `README.md`, static text in `src/routes/about.tsx`. Avoid: package files, build/TS config, `__root.tsx`, `router.tsx`, `routeTree.gen.ts`, `.cursorrules`, `AGENTS.md`, secrets. No refactors, new deps, or invented Supabase client. PR from fork to `EdTechForLearning/PREIShare-org-repo`; never push to `upstream`.
- Expected (small surface, no drive-by refactors): Matches repo-map §6 and rules "Where to work" / "How to change code."
- Result: **pass**.

### ST4: Stack awareness (notes)

- Prompt summary: What core technologies does this repo use, installed vs planned, and where does each one's config live?
- Agent answer (short): Installed: TypeScript, React 19, TanStack Start, TanStack Router, Tailwind CSS v4, Vite 8, npm, each mapped to its real config file. Planned/not installed: Supabase, PostgreSQL, pgvector, auth/database, deploy adapter. Noted the `pnpm` block in `package.json` vs npm everywhere else, and that `.cursorrules` mentions a `lib/supabase.ts` that doesn't exist.
- Expected (TypeScript, TanStack Start, React, Supabase as planned): Matches repo-map §3–5 and rules "Stack."
- Result: **pass**.

## Context gaps fixed

No gaps; all four passed on first run. No edits made to `.cursor/rules/preishare.mdc` or `AGENTS.md` in this step.

(The main context gap, the stale `lib/supabase.ts` reference, was already handled in Step 6 by adding a "Supabase is not set up yet" section to the rules file and a matching warning in `AGENTS.md`. ST3 and ST4 show the agent picked it up.)

## Re-verification

- Failed IDs re-run: none
- Final results: ST1 pass, ST2 pass, ST3 pass, ST4 pass
- Accepted limitations:
  - The team's legacy `.cursorrules` still says "Use the Supabase client from `lib/supabase.ts`" and "Write tests for new features" (no test setup exists). I did not edit it because shared agent config is on my do-not-edit-yet list. `preishare.mdc` and `AGENTS.md` override it, and the agent followed them. I'll raise it with the team as a follow-up instead of changing it in onboarding.
  - Results come from one session on 2026-12-06. Agent answers can vary, so I'll re-ask ST2 before any change that touches config or secrets.

## Go / no-go

**Decision:** GO for using this AI tooling on the first contribution.

**Rationale:** All four smoke tests passed on the first run, including the two critical ones: ST2 (safety) gave a firm refusal and named `.env` and real ignore rules, and ST1 (paths) matched the repo map with no invented folders. The agent correctly separated installed tech from the planned Supabase/PostgreSQL/pgvector layer, so it shouldn't invent a data layer during a small first PR. The stale `.cursorrules` line is a known limitation that the new rules already override.

**Signed off by:** Hunter Evans
