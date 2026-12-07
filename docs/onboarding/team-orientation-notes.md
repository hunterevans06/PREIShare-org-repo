# PREIshare team orientation notes

Author: Hunter Evans
Date: 2026-12-06

## 0. Team repository of record

- **Team repo (upstream):** https://github.com/EdTechForLearning/PREIShare-org-repo
- **My fork (created in Step 3):** https://github.com/hunterevans06/PREIShare-org-repo
- I contribute by forking this repo and opening pull requests from my fork. I do not push to the team repo directly.

## 1. Product mission (my words)

PREIshare is a real-estate intelligence product and it takes property and market data and turns it into useful info so people can make better real-estate decisions. It is also a web app built in TypeScript, React, TanStack, and many more.

Since lots of people work on the same code, changes get reviewed so nothing breaks.

## 2. Everyday collaboration → engineering workflow

| Everyday picture | PREIshare engineering parallel |
| --- | --- |
| Shared final document | Shared default branch (`main`) on the team repository |
| My draft copy | My feature branch with a small change |
| Save history / version notes | Commits with clear messages |
| Ask a peer to review before publish | Open a pull request (PR) for review |
| Peer approves, then we publish | Review passes, then the PR can merge |

## 3. Actors in a pull-request workflow

- **Contributor (me):** picks a tiny safe change, works on a branch, describes the change, responds to feedback.
- **Reviewer (teammate or simulated reviewer):** checks correctness, scope, and clarity before merge.
- **Shared repository:** the team's source of truth on GitHub. The default branch is protected by process, even when tools would allow edits.
- **Automation (later):** checks like GitHub Actions may run on the PR. Failing checks are blockers, not noise.

## 4. First-PR definition of done (my words)

My first PR is done when:

- Start small when applying a change so you don't change the whole project.
- Separate your work using your own copy, so your own branch. That way you don't mess with the main version that everyone is using.
- Explain what was changed and why it was changed, with details.
- Always have it checked and reviewed before it gets added.
- Done basically means that I looked over the changes I made and fixed any mistakes before asking someone to review.

## 5. Out of scope for the first PR

- Large refactors, dependency upgrades, or database schema changes
- Secrets, production credentials, or real customer data
- "While I was here" unrelated edits that make the review bigger

## 6. How I will use AI on this team

Honestly I love using AI as another teacher, helping me understand things and what I did wrong. Using it has really helped me progress and increased my knowledge.

AI is a great tool, but I need to use it one step at a time and not go for one giant prompt.

Also, AI is not law, meaning it's not perfect. I should have it explain things to me so I understand and know if it's the right path to take or not. I need to understand what it's doing and be able to explain it myself.
