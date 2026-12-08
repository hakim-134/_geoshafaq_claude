# 0037 — Queued tasks run on branches, one after another; the owner reviews them later

- **Date:** 2026-12-07
- **Status:** accepted
- **Deciders:** the owner (after P1111 session 12 ran in the schtodo queue while he was away:
  *"for the next prompt, let them know they need to check out from the branch you're gonna push"*;
  asked to choose, *"I choose 1. It was my original intention actually."*)

## Context

schtodo ran one task per run, and a finished task waited for the owner's "push" before the next
one started (`State: review`). The owner is often away from the laptop for long, so the queue stood
still. His intention from the start: the queue goes on, each task building on the last, and he
reviews when he can. Decision 0002 kept one branch, `main`.

## Decision

1. **A queued task runs on its own branch**, `cldYYYYMMDD_<word>` (`cld20261207_photo`), the same
   name in all three repos, made from the branch of the task before it (from `main` when no task
   waits). The run checks it out before its first edit.
2. **A finished task is committed on its branch and the branch is pushed** to GitHub, never
   `main`. Its report moves to "Waiting" in [schtodo.md](../schtodo.md) with the branch's name, and
   the queue goes on (`State: ready`): the next run starts from that branch.
3. **The owner reviews when he can.** His "push" about a waiting task merges its branch into
   `main` (a fast-forward: the chain sits on `main`) and pushes `main`; the tasks before it in the
   chain come with it. Merged branches go, locally and on GitHub. Feedback on a waiting task is
   fixed on the newest branch of the chain, so the chain stays one line.
   *Confirmed by the owner on 2026-12-08, after a mix-up:* a finished task's branch is pushed
   without his word, and **his "push" always means `main`**: *"My words should take bigger
   things, so that's why my push means pushing to main."*
4. **Everything else is as before:** sessions with the owner work in the checked-out tree, and his
   "push" there commits and pushes as [access.md §2](../work/access.md#2-git) says. `main` is still the
   only long-lived branch and what a server would run ([decision 0002](0002-deploy-branches.md)).

## Consequences

- `localhost:8130` shows the newest branch's game, with every waiting task in it.
- A task the owner rejects after others were built on it is undone by a fix on the newest branch,
  not by dropping the branch.
- The general schtodo rules (`_claude/skills/schtodo`) gained `After a task: continue` for this.
