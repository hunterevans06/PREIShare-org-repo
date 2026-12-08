# Pull request description: first PREIshare contribution

**PR URL:** https://github.com/EdTechForLearning/PREIShare-org-repo/pull/28
**Base repository:** EdTechForLearning/PREIShare-org-repo
**Base branch:** main
**Head repository (my fork):** hunterevans06/PREIShare-org-repo
**Compare branch:** docs/contributors-hunterevans06
**Author:** Hunter Evans (@hunterevans06)
**Date opened:** 2026-12-07

**PR title:** docs: add Hunter Evans to CONTRIBUTORS and PREIshare intro to README

---

## Problem
PREIshare had no contributors roster, and `README.md` still opened with the generic TanStack starter text, so a visitor couldn't tell what PREIshare is. As a new teammate, I also needed a small, low-risk first PR to prove the fork → branch → review → merge path works without touching app code.

## Approach
- Created `CONTRIBUTORS.md` with a roster table and one row for me (name, GitHub handle, role, onboarded date).
- Added a short "PREIshare" title and 4-sentence intro at the top of `README.md`, above the existing starter text. No existing lines were removed or changed.
- Docs-only: no changes to `src/`, `package.json`, config, or agent rules.
- Branched from `upstream/main` so this PR contains only these 2 files. (My onboarding notes mention an earlier branch, `docs/first-contribution-hunterevans06`. That one also carried all my onboarding docs, so I opened this PR from this clean branch instead.) My onboarding docs (plan, notes, repo map, setup log, AI tooling verification) stay on my fork: https://github.com/hunterevans06/PREIShare-org-repo/tree/main/docs/onboarding
- I used an AI coding agent in small cycles and reviewed each diff. I rejected one extra README line the agent added that wasn't in my plan.

## What reviewers should look at
- [ ] `CONTRIBUTORS.md`: my row is accurate and the table renders correctly
- [ ] `README.md`: only lines added at the top; the intro doesn't claim features that aren't built yet
- [ ] Diff contains only these 2 files (no `.env`, build output, or editor files)

## Test plan
1. Open the **Files changed** tab and confirm only `CONTRIBUTORS.md` and `README.md` appear (2 files, 15 additions, 0 deletions).
2. Click **"Display the rich diff"** on both files and confirm the table and intro render as clean Markdown.
3. Search the diff for tokens, passwords, emails, or local file paths. Expect none.
4. Not run: `npm run dev` / `npm run build`. This PR is docs-only and doesn't touch `src/`, `package.json`, or config, so the app build isn't affected. (I haven't installed dependencies locally yet, so I'm not claiming a dev-server check.)

## Screenshots / notes
No UI screenshots (docs-only change).
Plan: `docs/onboarding/first-contribution-plan.md` and notes: `docs/onboarding/first-contribution-notes.md` (on my fork's `main`).

## Checklist before requesting review
- [x] Feature branch is pushed and up to date with this description
- [x] PR title is specific
- [x] Description states problem, approach, and test plan
- [x] I can explain every staged line if a reviewer asks
