# PREIshare setup log

**Learner:** Hunter Evans
**Date:** 2026-12-06
**OS:** macOS (Apple Silicon)
**Team repo (upstream):** https://github.com/EdTechForLearning/PREIShare-org-repo
**Orientation notes used:** `docs/onboarding/team-orientation-notes.md`

## 1. Accounts and fork

| Check | Result | Notes |
| --- | --- | --- |
| GitHub sign-in works | PASS | Account username: @hunterevans06 |
| Can view team repo https://github.com/EdTechForLearning/PREIShare-org-repo | PASS | Page loads, name reads EdTechForLearning/PREIShare-org-repo |
| Fork created in my account | PASS | My fork URL: https://github.com/hunterevans06/PREIShare-org-repo (shows "forked from EdTechForLearning/PREIShare-org-repo") |

Fork settings: name left as `PREIShare-org-repo`, "Copy the main branch only" checked.

## 2. Git install and identity

```text
$ git --version
git version 2.15.0

$ git config --global user.name
Hunter Evans

$ git config --global user.email
hun***@outlook.com   (redacted for the shared log)
```

Identity configured: PASS

### Node and npm (added 2026-12-07, run in the repo folder)

```text
hunterevans@Mac PREIShare-org-repo % node --version
v20.18.0
hunterevans@Mac PREIShare-org-repo % npm --version
10.8.2
```

Node installed: PASS. Note: recent Vite versions (this repo uses Vite 8) need Node 20.19+ or 22.12+, so I may need to upgrade Node before `npm run dev` works. Not run yet.

## 3. Clone (of MY fork)

- Parent directory used: `~/projects`
- Clone command used: `git clone https://github.com/hunterevans06/PREIShare-org-repo.git`
- Cloned my fork (not the team repo): PASS
- Clone completed without error: PASS

```text
Cloning into 'PREIShare-org-repo'...
remote: Enumerating objects: 41, done.
remote: Total 41 (delta 0), reused 0 (delta 0), pack-reused 41 (from 1)
Unpacking objects: 100% (41/41), done.
```
- Local project path: `~/projects/PREIShare-org-repo`
- Terminal used: Ghostty (zsh)

## 4. Remotes (run inside the repo)

- `git remote add upstream https://github.com/EdTechForLearning/PREIShare-org-repo.git` run: PASS

### git remote -v

```text
origin	https://github.com/hunterevans06/PREIShare-org-repo.git (fetch)
origin	https://github.com/hunterevans06/PREIShare-org-repo.git (push)
upstream	https://github.com/EdTechForLearning/PREIShare-org-repo.git (fetch)
upstream	https://github.com/EdTechForLearning/PREIShare-org-repo.git (push)
```

origin points at MY fork: PASS
upstream points at the team repo: PASS

**origin vs upstream (my words):** origin is my fork, the copy I own and push branches to. upstream is the team repo. I only fetch from it to stay current and aim my pull requests at it. I never push to upstream.

## 5. Post-clone verification

### git status

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Default branch

```text
$ git branch
* main
```

Note (corrected 2026-12-07): this log originally showed `git branch --show-current`, but that option doesn't exist in my Git 2.15.0 (it was added in 2.22). The default branch was confirmed as `main` by the AI agent's own git check on my clone and by `git status` ("On branch main"). On my machine, use `git branch` and look for the `*`.

Default branch name: `main`
Working tree clean after clone: PASS
Latest commit after clone: `20d98f9 Merge pull request #1 from thortek/onboarding/first-pr`

## 6. Auth notes (no secrets)

- Clone method: HTTPS
- Auth method used (if prompted): none, no login prompt (my fork is public, so cloning over HTTPS didn't need credentials). Pushing later will need GitHub auth.
- Auth succeeded: PASS
- **Do not paste tokens or private keys here**

## 7. Issues and fixes

| Issue | What I tried | Outcome |
| --- | --- | --- |
| Git version is 2.15.0, which is old | Noted it; clone, remotes, and status all worked fine | Works for now. Plan to update Git (e.g. through Homebrew) before later steps if anything breaks |
| Tried having an AI agent type the commands into my terminal | Terminal apps only allow the agent to click, not type | Ran every command myself in Ghostty, which is what this step asks for anyway |

## 8. Ready for next step

I have a fork I own, a local clone of it with origin and upstream set, and a setup log another teammate could audit: YES
