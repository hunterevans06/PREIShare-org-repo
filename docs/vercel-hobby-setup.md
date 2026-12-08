# Vercel Hobby setup: PREIshare investor app

**Date:** 2026-12-07
**Vercel plan:** Hobby (free), not Pro. No Pro trial started.

## URLs (the same ones I'll reuse all semester)

| Item | Value |
| --- | --- |
| GitHub repository (I can push) | `https://github.com/hunterevans06/PREIShare-org-repo` |
| Instructor collaborator | `thortek` invited: yes (invite sent 2026-12-07, pending until he accepts) |
| Vercel Production URL | `https://prei-share-org-repo-ten.vercel.app` |
| Vercel project | `prei-share-org-repo` (team `evans25`, Hobby) |
| Preview URLs | Do **not** submit these to Canvas |

## Hobby constraints I will keep

- One Vercel project for this course (`prei-share-org-repo`). Never click "Add New Project" again for INFO 3330.
- Production deploys from `main` only.
- No cron jobs, Fluid Compute, long function timeouts, or paid add-ons.
- Secrets (like Supabase keys later) go in the Vercel dashboard's Environment Variables, never in git or this file.

## What I changed to make it deploy

1. **Added the Nitro plugin** (`build: add Nitro plugin so TanStack Start deploys on Vercel`, `28684ab`). Installed `nitro` and added `nitro()` to `vite.config.ts` right after `tanstackStart()`, so Vercel runs the app server-side instead of returning 404s. I did **not** use a static `outputDirectory: "dist"` workaround.
2. **First deploy failed (security block).** Vercel refused to build because the lockfile had `@tanstack/react-start@1.168.32`, which has a known XSS vulnerability (CVE-2026-102989; fixed in 1.168.60+). Vercel offered a `DANGEROUSLY_DEPLOY_VULNERABLE_TANSTACK_START_XSS=1` override. I did **not** use it.
3. **Fix:** pinned the TanStack packages in `package.json` (they were set to `"latest"`) and updated `@tanstack/react-start` to `^1.170.1` (`fix(deps): pin TanStack versions and update react-start past XSS advisory`, `62b122c`). Test-built with `VERCEL=1 npm run build` first; the build produced `.vercel/output/functions` and served `/` and `/about` with HTTP 200 in a local preview.

## First production deploy

- `28684ab` (Nitro only): **Error.** Blocked by Vercel's dependency security check (see above).
- `62b122c` (TanStack update): **Ready.** Built in about 14s.
- Incognito-style check of the Production URL: **pass.** Loaded from a logged-out request; shows the app's home page ("Start simple, ship quickly."), not the Vercel dashboard, a login page, or a 404.

## Notes / still to do

- The site still shows the TanStack starter UI. That's expected for Sprint 1; no product UI has been built yet.
- I still haven't run `npm run dev` on my own Mac (my Node is 20.18.0; Vite may need 20.19+). Vercel builds with its own Node, so this doesn't block the live URL.
- My repo is public (it's a fork of a public repo). Canvas mentions a private repo, so I'll confirm with the instructor.
