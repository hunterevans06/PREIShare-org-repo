# First contribution implementation notes

## Plan reference
- Plan file: `docs/onboarding/first-contribution-plan.md`
- Feature branch: `docs/first-contribution-hunterevans06`
- In-scope paths from plan: `CONTRIBUTORS.md`, `README.md` (top only), `docs/onboarding/first-contribution-notes.md`
- Agent used: Claude as a repo-aware coding agent, following `.cursor/rules/preishare.mdc` and `AGENTS.md`. I reviewed every diff before accepting.

## Before starting: branch check
- `git branch --show-current` showed I was still on `main`. `git switch -c` had failed because my Git is 2.15.0 and `git switch` was added in Git 2.23.
- Fix: created the branch with the older command `git checkout -b docs/first-contribution-hunterevans06` and pushed it with `git push -u origin docs/first-contribution-hunterevans06`.
- Confirmed I was on the feature branch with a clean working tree before any edits.
- Side effect: my plan commit from Step 9 landed on `main` instead of the branch. It's docs-only, and the feature branch was created from that commit, so nothing is lost.

## Multi-cycle log

### Cycle 1: CONTRIBUTORS.md
- Goal: Create `CONTRIBUTORS.md` with only my roster row.
- Context given to agent: plan's in-scope item 1 and acceptance criteria, rules/AGENTS.md pointers, my name, GitHub handle, role, and date.
- Files agent proposed: `CONTRIBUTORS.md` (new file only)
- Review result: **Accepted.** One table row with name, `@hunterevans06`, role "Onboarding engineer, INFO 3330 Fall 2026", date 2026-12-07. No email or private info. No other files touched.
- Follow-up prompt used: none

### Cycle 2: README.md intro (approved second touch)
- Goal: Add a short PREIshare intro at the top of `README.md` without changing existing lines.
- Context given to agent: my own draft intro, plan's in-scope item 2, the out-of-scope rule "don't rewrite or reformat the rest of README.md."
- How the text was made: I wrote a first draft from my Step 1 mission. The agent suggested splitting the long sentence, replacing "and many more" with the real stack names, and adding that the repo is an early starter. I dropped an unclear sentence ("PREIshare helps us complete and stay on track") and approved the final 4 sentences.
- Files agent proposed: `README.md` (8 added lines at the top)
- Review result: **Partially rejected.** The agent added an extra line I didn't ask for ("New contributors: start with AGENTS.md and the onboarding docs... See CONTRIBUTORS.md for the team roster."). It was docs-only and helpful, but it wasn't in my approved text, so I rejected it to keep the diff exactly to plan.
- Follow-up prompt used: "Remove the 'New contributors' line; keep only my 4-sentence intro." Re-checked the diff: title, my 4 sentences, and a `---` divider added; zero existing lines removed or changed.

### Cycle 3: notes
- This file was created to document the work for PR review. I reviewed it to make sure it matches what actually happened.

## Final diff summary
- Paths changed: `CONTRIBUTORS.md` (new), `README.md` (6 lines added at top), `docs/onboarding/first-contribution-notes.md` (new)
- Paths intentionally NOT changed: the rest of `README.md`, everything in `src/` (including `src/routes/about.tsx`), `package.json`, config files, `.cursorrules`, `AGENTS.md`, `.cursor/rules/`
- Agent suggestion I rejected: the extra "New contributors" line in `README.md`

## Acceptance criteria checklist (from plan)
- [x] Only in-scope files modified
- [x] CONTRIBUTORS.md includes accurate name, GitHub, role, date
- [x] README.md diff only adds lines at the top; no existing lines removed or changed
- [x] README intro doesn't claim features that aren't built (Supabase/database not mentioned as installed)
- [x] No secrets or personal data beyond my public GitHub handle
- [x] Notes explain agent cycles and review decisions
- [x] Ready for commit + PR in the next step

## Risks / open questions
- The PR to the team repo will also include my earlier onboarding commits (Steps 1 to 9), because I committed those to my fork's `main`. I'll check the PR's "Files changed" tab and explain that in the PR description, or ask if the team wants only the roster + README change.
- My Git version (2.15.0) is old. I'll use `git checkout -b` instead of `git switch` until I update it.
