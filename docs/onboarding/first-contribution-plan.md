# First contribution plan: PREIshare onboarding

## Author
- Name / GitHub handle: Hunter Evans / @hunterevans06
- Feature branch: `docs/first-contribution-hunterevans06`
- Date: 2026-12-07

## One-sentence goal
Add myself as a contributor in a new `CONTRIBUTORS.md` and add a short PREIshare intro to the top of `README.md`, so the team can practice reviewing a small, docs-only first PR.

## Why this surface (link to prior artifacts)
- From `docs/onboarding/repo-map.md`: section 6 lists `docs/onboarding/` and `README.md` as **safe first-touch** ("Docs-only; still the generic starter text, could use a PREIshare intro"). `CONTRIBUTORS.md` doesn't exist yet, and a new root docs file has no runtime impact.
- From `docs/onboarding/team-orientation-notes.md`: my definition of done says to start small, work on my own branch, explain what changed and why, look over my own changes before asking for review, and have it reviewed before it's added. Two small docs edits on one branch fits that.
- From `docs/onboarding/ai-tooling-verification.md`: all four smoke tests passed with a **GO** decision, so the Cursor agent (with `.cursor/rules/preishare.mdc`) is verified enough to help implement this next.

## In scope (only these)
1. Create `CONTRIBUTORS.md` at the repo root with my name, GitHub handle, and a one-line role ("Onboarding engineer, INFO 3330 Fall 2026").
2. Second touch: add a short "About PREIshare" intro (2 to 4 sentences, in my words) at the top of `README.md`, above the existing TanStack starter text. Leave the rest of the README as it is.
3. Capture implementation notes later in `docs/onboarding/first-contribution-notes.md` (next step, not done here).

## Out of scope (explicitly not this PR)
- Auth, sessions, or environment secrets (`.env`)
- Database schema, migrations, Supabase, PostgreSQL, or pgvector changes
- Dependency upgrades or changes to `package.json` / `package-lock.json`
- Any file under `src/` (including `src/routes/about.tsx`), config files (`vite.config.ts`, `tsconfig.json`, `tsr.config.json`), or agent config (`.cursorrules`, `AGENTS.md`, `.cursor/rules/`)
- Rewriting or reformatting the rest of `README.md`
- Multi-file refactors, renames, or formatting the whole repo
- CI/CD workflow edits (there is no CI yet)

## Likely files to change
| File | Action | Why |
|------|--------|-----|
| `CONTRIBUTORS.md` | create | Add my contributor entry |
| `README.md` | edit (top only) | Add a short PREIshare intro above the starter text; repo-map marks it safe first-touch |
| `docs/onboarding/first-contribution-notes.md` | create (next step) | Record what the agent did and what I verified |

## Acceptance criteria
- [ ] I am on feature branch `docs/first-contribution-hunterevans06`, not `main`.
- [ ] `CONTRIBUTORS.md` exists at the repo root and lists "Hunter Evans", "@hunterevans06", and a one-line role.
- [ ] `README.md` diff only adds lines at the top (the PREIshare intro); no existing lines are removed or changed.
- [ ] The README intro says PREIshare is a real-estate intelligence product and does not claim features that aren't built yet (no Supabase/database claims as if installed).
- [ ] `git diff --stat main` shows only `CONTRIBUTORS.md`, `README.md`, and files in `docs/onboarding/`.
- [ ] No secrets, `.env` files, `node_modules/`, or build output are included.
- [ ] A teammate can review the diff in under 10 minutes.

## Verification plan (how I will know it worked)
1. `git branch --show-current` prints `docs/first-contribution-hunterevans06`.
2. `git status` shows only the expected files.
3. `git diff main -- README.md` shows only added lines at the top.
4. Open `CONTRIBUTORS.md` and `README.md` in Cursor's Markdown preview (Cmd+Shift+V) and confirm they render cleanly.
5. `git diff --stat main` lists nothing outside the likely-files table.
6. No UI/code change, so no need to run `npm run dev` for this PR.

## Risks and mitigations
- Risk: The agent expands scope (touches `src/`, config, or rewrites the whole README). Mitigation: reject any diff touching files not in the table; re-prompt with the out-of-scope list.
- Risk: The README intro overpromises features that don't exist yet. Mitigation: check the intro against repo-map section 4 (Supabase/pgvector are planned, not installed).
- Risk: Editing `main` by mistake. Mitigation: run `git branch --show-current` before every edit session.

## Definition of done for this planning step
- [ ] Feature branch created from updated `main`.
- [ ] This plan saved at `docs/onboarding/first-contribution-plan.md` with every section filled in (no placeholders).
- [ ] Ready to implement in the next step without re-deciding scope.
