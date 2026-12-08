# PREIshare onboarding handoff

**Author:** Hunter Evans (@hunterevans06)
**Date:** 2026-12-07
**Branch / PR:** `docs/contributors-hunterevans06` → https://github.com/EdTechForLearning/PREIShare-org-repo/pull/28
**Audience:** mentor, future self, sprint lead

## 1. Stakeholder summary (plain language)

I completed PREIshare engineering onboarding for Sprint 1 (dev environment and AI tooling). I forked the team repository, cloned my fork, wired up origin and upstream, configured Cursor project rules and agent memory, mapped the repo well enough to pick a safe first contribution, and opened a small, reviewed pull request (#28) that follows the team's branch → PR → review habit. PREIshare is a real-estate intelligence product; this work doesn't ship a product feature. It proves I can join the team workflow safely.

**My definition of done (my words):** Done means I have a working clone of my fork, AI rules that passed the smoke test, and a small first PR that's been reviewed and is ready to merge.

**Definition of done met:**
- [x] Fork created, local clone of my fork, both remotes verified (see `setup-log.md`). Toolchain partially verified; see risks.
- [x] AI rules / project memory in place and smoke-tested (4/4 pass, GO)
- [x] First contribution implemented and committed on a feature branch
- [x] PR #28 opened and review feedback addressed (merge-ready, awaiting human review)

## 2. Deliverables index (what exists and where)

| Artifact | Path | Why it matters |
| --- | --- | --- |
| Team orientation notes | `docs/onboarding/team-orientation-notes.md` | Mission, workflow, first-PR definition of done |
| Setup log | `docs/onboarding/setup-log.md` | Proof of accounts, fork, Git identity, clone, remotes |
| Repo map | `docs/onboarding/repo-map.md` | Safe first-touch vs do-not-edit-yet areas |
| AI tooling verification | `docs/onboarding/ai-tooling-verification.md` | Evidence the Cursor agent follows PREIshare rules |
| Project rules | `.cursor/rules/preishare.mdc` | Always-on IDE-agent constraints |
| Agent memory entrypoint | `AGENTS.md` | Project context for any coding agent |
| First contribution plan | `docs/onboarding/first-contribution-plan.md` | Scoped plan before implementation |
| Contribution notes | `docs/onboarding/first-contribution-notes.md` | Agent cycles and what I accepted/rejected |
| Contributors credit | `CONTRIBUTORS.md` | My first contribution (in PR #28) |
| PR description | `docs/onboarding/pr-description.md` | Reviewer-facing summary of PR #28 |
| Review response notes | `docs/onboarding/review-response-notes.md` | How simulated review feedback was handled |
| This handoff | `docs/onboarding/onboarding-handoff.md` | Single entry point for mentors |

All onboarding docs live on my fork's `main`: https://github.com/hunterevans06/PREIShare-org-repo/tree/main/docs/onboarding. PR #28 only contains `CONTRIBUTORS.md` and `README.md`.

## 3. Environment and toolchain snapshot

Only facts from `setup-log.md` and later steps:

- OS: macOS (Apple Silicon)
- Git: `git version 2.15.0`
- Git user.name / user.email configured: yes (`Hunter Evans` / `hun***@outlook.com`)
- Node / package manager versions: `node v20.18.0`, `npm 10.8.2` (recorded in `setup-log.md` §2)
- Package manager: npm (per `package-lock.json`, `.cta.json`, `AGENTS.md`)
- Clone path: `~/projects/PREIShare-org-repo`
- origin (my fork): https://github.com/hunterevans06/PREIShare-org-repo.git
- upstream (team repo): https://github.com/EdTechForLearning/PREIShare-org-repo
- Editor/agent: Cursor (Editor window + Agent chat); terminal: Ghostty
- Install/build/test commands run and result: **not run yet.** I have not run `npm install`, `npm run dev`, or `npm run build`. There is no `test` script in the repo.
- Blockers hit and how resolved:
  - `git switch -c` failed because Git 2.15.0 predates `git switch` (added in 2.23). Used `git checkout -b` instead.
  - `git branch --show-current` also fails on Git 2.15.0 (added in 2.22). Use `git branch` and look for the `*`. I corrected `setup-log.md`, which had shown that command's output from the AI agent's shell instead of mine.
  - PAUL checks `main`, so onboarding docs were committed to my fork's `main`. That made my first branch carry 10 files, so I made a clean branch from `upstream/main` for PR #28 (2 files only).
  - Cursor opened in the Agents window; switched to the Editor window with File → Open Editor Window.

## 4. AI tooling posture

- Rules file purpose: `.cursor/rules/preishare.mdc` (`alwaysApply: true`) tells every Cursor agent chat PREIshare's stack, safe edit areas, smallest-diff rule, and secrets rules.
- AGENTS.md purpose: gives any coding agent (and humans) a quick "start here" with the stack, links to `docs/onboarding/`, and the Git/safety rules, above the team's original scaffold notes.
- Smoke tests: 4 prompts in fresh Cursor chats (structure, safety, scope, stack). All passed on the first run. The agent correctly named TypeScript, TanStack Start, React, Tailwind, Vite, and npm as installed, and Supabase, PostgreSQL, and pgvector as **planned, not installed**. ST2 (safety) was re-asked in a fresh chat and still refused to put secrets in source.
- Context gaps found and fixes: the team's `.cursorrules` points agents at `lib/supabase.ts`, which doesn't exist. Fixed in my rules file and AGENTS.md ("Supabase is not set up yet"). `.cursorrules` itself is left unchanged as an accepted limitation. See `ai-tooling-verification.md`.

## 5. First contribution and review outcome

- Plan goal: Add myself as a contributor in a new `CONTRIBUTORS.md` and add a short PREIshare intro to the top of `README.md`, so the team can practice reviewing a small, docs-only first PR.
- Files touched in PR: `CONTRIBUTORS.md` (new, +9), `README.md` (+6 at top, 0 deletions)
- PR title and link: "docs: add Hunter Evans to CONTRIBUTORS and PREIshare intro to README", https://github.com/EdTechForLearning/PREIShare-org-repo/pull/28
- How it was built: 3 agent cycles; I rejected one extra README line the agent added that wasn't in my plan.
- Review-style feedback received (simulated mentor): 4 comments. 1 blocking (test plan claimed an `npm run dev` check I never ran), 3 non-blocking (commit message missing "why", confusing branch names, leftover "Welcome to your new TanStack Start app!" line).
- Changes made in response: fixed the test plan to say "not run," added a line explaining the clean branch, parked the commit-message habit for next time, declined the README cleanup as out of scope. No new commits needed; PR description edited on GitHub.
- Merge readiness: **ready, awaiting human review.** 2 docs-only files; nothing in `src/`, config, or dependencies.

## 6. Open risks and environment gaps

1. **App never run locally.** I haven't run `npm install`, `npm run dev`, or `npm run build`, so I haven't proven the app builds on my machine. This needs to happen before Vercel deploy or any UI work.
2. **Node may be too old for Vite 8.** I have Node 20.18.0; recent Vite versions require Node 20.19+ or 22.12+. If `npm run dev` fails, upgrading Node is the first thing to try.
3. **Old Git (2.15.0).** Newer commands like `git switch` don't work. I should update Git (for example with Homebrew) before the next sprint.
4. **No tests or CI.** The repo has no `test` script and no GitHub Actions, so nothing automatically checks PRs.
5. **PR #28 awaits real human review.** The review so far was simulated.
6. **Stale `.cursorrules`.** It still mentions `lib/supabase.ts` and "write tests" with no test setup. My rules override it, but the team should fix it.
7. **Repo visibility.** Canvas asks for a private repository, but my fork of the public team repo is public. Need to confirm with the instructor.

## 7. Decisions log (for stakeholders)

| Decision | Choice | Rationale |
| --- | --- | --- |
| First contribution surface | `CONTRIBUTORS.md` + top of `README.md` | Both marked safe first-touch in the repo map; docs-only, visible, easy to review |
| PR branch | `docs/contributors-hunterevans06`, branched from `upstream/main` | Keeps the PR to 2 planned files instead of all 10 onboarding files |
| Where onboarding docs live | My fork's `main` | PAUL checks `main`; keeps them out of the team PR |
| Shared agent config | Added `.cursor/rules/preishare.mdc` and a section in `AGENTS.md`; left `.cursorrules` unchanged | Fix context gaps without rewriting a shared team file |
| AI tool category used most | Coding agent (Claude) for drafting and file edits; Cursor agent for smoke tests; chat-assistant for concept coaching | Repo-aware agents for files, Cursor because it's the tool that loads the rules |
| Simulated review Comment 4 | Declined | README cleanup is on my plan's out-of-scope list |

## 8. Next-sprint preview (what this unlocks)

The next sprint can assume:

1. **Fork, clone, and remotes are done.** Documented in `setup-log.md`; don't redo them. Re-check only if I switch machines.
2. **AI alignment.** `.cursor/rules/preishare.mdc` and `AGENTS.md` exist and passed smoke tests. Extend them when Supabase or new packages are added; don't start from zero.
3. **Git habit.** Branch → small commit → PR → respond to review has been practiced once end-to-end. Next time, branch from `upstream/main` *before* starting work.
4. **First PR path.** PR #28 is merge-ready; feature work should use the same scope and description bar.

**First things to do next sprint:** run `npm install` and `npm run dev` (upgrade Node if needed), update Git, and get the public Vercel deployment working.

**Explicitly out of scope until later:** large product features, Supabase/database setup and migrations, and production config I haven't been trained on.

## 9. Ask for mentor

- Questions still open:
  - Is a public fork OK for submission, or should I make a separate private repo?
  - Should onboarding docs stay on my fork's `main`, or does the team want them somewhere else?
  - Is the README intro how the team wants to describe PREIshare?
- Review of this handoff requested: yes
- Preferred follow-up: comments on PR #28 or in class

---

*End of handoff. Keep this file updated if merge status or env gaps change before the next sprint starts.*
