# Review response notes: first PREIshare PR

## PR under review
- Branch name: `docs/contributors-hunterevans06`
- PR title (after any edits): docs: add Hunter Evans to CONTRIBUTORS and PREIshare intro to README (unchanged)
- Link: https://github.com/EdTechForLearning/PREIShare-org-repo/pull/28
- Related files: `CONTRIBUTORS.md`, `README.md`, `docs/onboarding/pr-description.md`, `docs/onboarding/first-contribution-notes.md`

## Simulated reviewer setup
- Tool used: chat-assistant (Claude) role-playing a kind but strict PREIshare mentor
- What context I gave the reviewer: the live PR #28 description, the 2-file diff (`CONTRIBUTORS.md`, `README.md`), the commit message, and `docs/onboarding/first-contribution-notes.md`
- Constraint given: stay inside the first-contribution surface (CONTRIBUTORS.md, README top, PR text); label each comment blocking or non-blocking
- Date of simulation: 2026-12-07

## Feedback received

### Comment 1
- **Theme:** verification
- **Blocking?** yes
- **Reviewer said:** Test plan step 4 says "Check out the branch and run `npm run dev`. Nothing should change." Did you actually run it? Dependencies aren't even installed. Don't claim a check you didn't do. Run it or reword it as not tested.
- **My decision:** accept-now
- **Why:** The reviewer was right. I never ran the dev server, so the test plan was implying a check that didn't happen. Being honest about what was verified matters more than looking complete.
- **Action taken:** edited the PR description (on GitHub and in `docs/onboarding/pr-description.md`)
- **Evidence:** Test plan step 4 now reads: "Not run: `npm run dev` / `npm run build`. This PR is docs-only and doesn't touch `src/`, `package.json`, or config, so the app build isn't affected. (I haven't installed dependencies locally yet, so I'm not claiming a dev-server check.)"

### Comment 2
- **Theme:** commits
- **Blocking?** no
- **Reviewer said:** The commit message says *what* changed but not *why*. Next time add a short body. Not worth rewriting history over.
- **My decision:** accept-later
- **Why:** Fair point, but rewriting a pushed commit just to add a body would mean a force-push, which is riskier than the problem. The "why" is already in the PR description's Problem section.
- **Action taken:** none on this PR; habit noted for next time
- **Evidence:** N/A. Next commit format: subject line + blank line + one sentence on why.

### Comment 3
- **Theme:** PR clarity
- **Blocking?** no
- **Reviewer said:** Your notes file says the branch is `docs/first-contribution-hunterevans06`, but this PR is from `docs/contributors-hunterevans06`. A reviewer following your links might get confused about which branch is real.
- **My decision:** accept-now
- **Why:** A reviewer only sees the PR, not my memory. The branch switch was a good decision (it kept the PR to 2 files), but it needs to be explained.
- **Action taken:** edited the PR description (on GitHub and in `docs/onboarding/pr-description.md`)
- **Evidence:** Approach bullet now adds: "(My onboarding notes mention an earlier branch, `docs/first-contribution-hunterevans06`. That one also carried all my onboarding docs, so I opened this PR from this clean branch instead.)"

### Comment 4
- **Theme:** scope
- **Blocking?** no
- **Reviewer said:** Right under your new intro, the README still says "Welcome to your new TanStack Start app!" It reads a little weird now. Should you clean that up?
- **My decision:** decline
- **Why:** My plan's out-of-scope list says "Rewriting or reformatting the rest of README.md." Cleaning up the starter text is a reasonable idea, but doing it here would be a drive-by change. It should be its own small PR later.
- **Action taken:** none
- **Evidence:** `git diff --stat upstream/main origin/docs/contributors-hunterevans06` still shows only `CONTRIBUTORS.md` (+9) and `README.md` (+6).

## Follow-up commits (if any)
| Commit message | Files touched | Addresses which comment # |
| --- | --- | --- |
| none | none | n/a |

No follow-up commits were needed. Comments 1 and 3 were fixed in the PR description text only, Comment 2 was parked for next time (rewriting a pushed commit isn't worth the risk), and Comment 4 was declined as out of scope. The PR branch is still at `c2802d2`.

## PR description edits (if any)
- Sections changed: Test plan (step 4) and Approach (branch bullet)
- Before → after:
  - Test plan 4: "(Optional) run `npm run dev`, nothing should change" → "Not run; docs-only, doesn't touch `src/`/`package.json`/config; I'm not claiming a dev-server check."
  - Approach: added a sentence explaining why the PR uses `docs/contributors-hunterevans06` instead of `docs/first-contribution-hunterevans06`.
- Why the edit helps a reviewer: the test plan now only claims checks that actually happened, and the branch names in my notes and the PR no longer look contradictory.

## Re-verification checklist
- [x] PR still comes from the same feature branch (`docs/contributors-hunterevans06`), not main. No second PR opened.
- [x] Latest commit pushed; PR head is `c2802d2` (unchanged, since no new commits were needed)
- [x] Diff includes only intended files: `git diff --stat upstream/main origin/docs/contributors-hunterevans06` shows `CONTRIBUTORS.md` (+9) and `README.md` (+6), 0 deletions
- [x] No secrets, .env values, or machine-specific paths: searched the diff for tokens, passwords, `/Users/`, and my email. None found.
- [x] Checks claimed in the PR still pass: Files changed shows 2 files; Markdown renders; secret search is clean. The dev-server check is now honestly marked "not run."
- [x] Blocking comments all have a written resolution (Comment 1 fixed)
- [x] Non-blocking items either fixed (Comment 3) or parked/declined with a reason (Comments 2 and 4)
- [x] Live PR description on GitHub matches `docs/onboarding/pr-description.md`

## Merge-readiness statement
From a beginner-onboarding view, PR #28 is ready to merge: it's 2 docs-only files and 15 added lines, the one blocking issue (an overclaimed test step) is fixed, and every other comment has a written decision. Nothing in `src/`, config, or dependencies changed, so it can't break the app. A human mentor should still double-check that the README intro describes PREIshare the way the team wants, and whether the class wants `CONTRIBUTORS.md` rows to include the course name in the Role column. Since there's no CI, a mentor should also glance at the Files changed tab themselves instead of trusting my checklist.

## What I learned about review culture
- One habit I will keep: only put checks in a test plan that I actually ran, and say "not run" when I didn't.
- One mistake I will avoid next time: committing onboarding work straight to my fork's `main`, which made my first branch carry 10 files. Next time I'll branch from `upstream/main` before starting, and write commit messages with a "why" line.
