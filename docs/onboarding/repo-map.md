# PREIshare repository map

> Onboarding map for first contribution planning. Built with AI-assisted
> inventory + human path verification. Do not treat this as architecture law
> if the real tree disagrees. Update this file when I learn more.

## Meta

- Clone path (from setup-log): `~/projects/PREIShare-org-repo`
- Date mapped: `2026-12-06`
- Agent tool used: coding-agent (Claude, reading the real working tree; read-only, no files changed except this map)
- Mapper: Hunter Evans (@hunterevans06)
- Commit mapped: `20d98f9` on `main` (plus my onboarding docs)

## 1. Overview

PREIshare appears to be organized as a **single package** (not a monorepo). There is one `package.json` at the root and no `apps/`, `packages/`, or workspace config.
In plain language, the product code lives in `src/`, with pages in `src/routes/` and reusable UI in `src/components/`.
Shared libraries or packages: **none found**. The closest thing is `src/lib/` (one placeholder file).
Right now it is basically the blank TanStack Start starter app (two pages: Home and About). The real-estate features, Supabase, and pgvector have not been added yet.
Docs and onboarding notes live in `docs/` (including this file).
I am intentionally not editing application code while building this map.

## 2. Top-level inventory

| Path | Kind | One-sentence purpose | Verified by me? |
|------|------|----------------------|-----------------|
| `src/` | app | All the app's source code: routes, components, styles, helpers | yes |
| `docs/` | docs | Onboarding and project documentation (my onboarding notes live in `docs/onboarding/`) | yes |
| `package.json` | config | Root package manifest: project name, dependencies, and npm scripts | yes |
| `package-lock.json` | config (lockfile) | Pins exact dependency versions so everyone installs the same thing | yes |
| `tsconfig.json` | config | TypeScript settings (strict mode on, `#/*` and `@/*` aliases point at `src/`) | yes |
| `vite.config.ts` | config | Build tool config; turns on devtools, Tailwind, TanStack Start, and React plugins | yes |
| `tsr.config.json` | config | TanStack Router route-generation settings (target: react) | yes |
| `.cta.json` | config | Metadata from the TanStack create-app scaffold (file-router, TypeScript, Tailwind, npm) | yes |
| `.cursorrules` | config (agent) | Rules that Cursor's AI agent reads for this project | yes |
| `AGENTS.md` | docs (agent) | Project context for AI agents: stack, layout, scripts, env rules, gotchas | yes |
| `README.md` | docs | Default TanStack Start getting-started guide | yes |
| `.vscode/` | config (editor) | VS Code/Cursor settings; marks `routeTree.gen.ts` as read-only | yes |
| `.gitignore` | config | Keeps `node_modules`, `.env`, build output, etc. out of Git | yes |

Not present (checked): `apps/`, `packages/`, `.github/`, `supabase/`, `.env.example`, `tests/`, `node_modules/` (not installed yet).

## 3. Frontend concerns (TypeScript, React, TanStack Start)

- Likely app root: repo root, with code in `src/`
- Clues I used: `package.json` depends on `react` 19, `@tanstack/react-start`, `@tanstack/react-router`, and `tailwindcss` v4; `vite.config.ts` loads `tanstackStart()`; `.cta.json` says `"framework": "react"`, `"mode": "file-router"`
- Entry / routes / UI areas worth knowing:
  - `src/router.tsx`: creates the router from the generated route tree
  - `src/routes/__root.tsx`: root layout (HTML shell, Header, Footer, devtools); every page renders inside it
  - `src/routes/index.tsx`: Home page (`/`)
  - `src/routes/about.tsx`: About page (`/about`)
  - `src/components/`: `Header.tsx`, `Footer.tsx`, `ThemeToggle.tsx`
  - `src/styles.css`: Tailwind entry and color tokens (like `--sea-ink`)
  - `src/routeTree.gen.ts`: **auto-generated** route list, do not edit by hand
  - `src/lib/user.ts`: placeholder `getUser()` that always returns `null` (no login yet)
- How this relates to screens: each file in `src/routes/` is a page users can visit; components are the shared pieces (header, footer, theme switch) on every page.

## 4. Backend / data concerns (Supabase, PostgreSQL, pgvector, APIs)

- Supabase or data config paths: **not found yet**. No Supabase package in `package.json` and no `supabase/` folder.
- Migrations / SQL / schema-related paths: **not found yet**
- Env examples (NOT secret values): **not found**. `AGENTS.md` says no env vars are needed for the blank scaffold, and `.env` is gitignored.
- Server code: none yet. `AGENTS.md` and `.cursorrules` say server logic should use `createServerFn` when it's added.
- Notes for a beginner: when Supabase gets added, never commit a real `.env`, never put secrets in `VITE_*` variables (those ship to the browser), and don't touch production data or migrations without a task and review.

## 5. Tooling and CI

- TypeScript / lint / format config: `tsconfig.json` (strict). No ESLint or Prettier config found.
- CI workflows: **none found** (no `.github/` folder)
- Editor or agent config already present: `.cursorrules`, `AGENTS.md`, `.vscode/settings.json`
- Scripts from `package.json`: `dev`, `build`, `preview`, `generate-routes`
- No `test` script and no test files found.

## 6. Safe first-touch vs do-not-edit-yet

### Safe first-touch (good candidates for a tiny onboarding PR)

| Path or area | Why it is relatively safe | Risk if handled carelessly |
|--------------|---------------------------|----------------------------|
| `docs/onboarding/` | Docs-only, helps the team, doesn't run | Misleading or outdated docs |
| `README.md` | Docs-only; still the generic starter text, could use a PREIshare intro | Wrong setup instructions confuse new teammates |
| `src/routes/about.tsx` (text only) | Simple page with just static text, no logic | Breaking JSX syntax would break the page |

### Do not edit yet (wait until you have tests, review, and a real task)

| Path or area | Why wait | What could break |
|--------------|----------|------------------|
| `package.json` / `package-lock.json` | Dependency graph and lockfile | Install failures for everyone |
| `vite.config.ts`, `tsconfig.json`, `tsr.config.json` | Shared build and type config | Builds or type checks fail for the whole team |
| `src/routes/__root.tsx`, `src/router.tsx` | Every page depends on them | The whole app stops rendering |
| `src/routeTree.gen.ts` | Auto-generated | Gets overwritten; manual edits cause route bugs |
| `.cursorrules`, `AGENTS.md` | Shared AI-agent instructions | Every teammate's agent gets wrong guidance (handled in the AI tooling steps, not my first PR) |
| Future Supabase / migrations / `.env` | Data and secrets | Data loss or leaked secrets |

## 7. Open questions for the team

- `.cursorrules` says "Use the Supabase client from `lib/supabase.ts`," but **that file doesn't exist** and Supabase isn't installed. Is that planned, or should the rule be updated? (Agents may invent code based on it.)
- `.cursorrules` says "Write tests for new features," but there's no test setup or `test` script. What test tool should we use?
- `package.json` has a `pnpm` section, but `.cta.json` and `AGENTS.md` say the package manager is npm. Which one is official?
- Several dependencies use `"latest"` instead of a pinned version. Is that on purpose?
- Is there a plan for CI (GitHub Actions) on pull requests?

## 8. How I will use this map next

- Configure AI project rules/memory using the paths above (next tooling steps), and fix the `lib/supabase.ts` context gap there.
- Pick a first contribution only from **Safe first-touch** unless a mentor expands scope.
- Revisit and edit this file when a path claim is proven wrong.

## Appendix: how I built this (5 short agent cycles)

1. **Top-level inventory:** listed root files/folders only, one-line purpose each.
2. **Manifests:** found a single `package.json` (no workspaces), read its scripts and dependencies.
3. **Entry points / UI:** traced `src/router.tsx` → `src/routes/__root.tsx` → page routes and components.
4. **Data layer:** searched for Supabase, PostgreSQL, pgvector, migrations, and env examples. None found.
5. **Tooling / CI:** checked `tsconfig.json`, `.vscode/`, agent config, and looked for `.github/`. No CI found.

Each claim above points at a path that exists in the clone (or is marked "not found").
