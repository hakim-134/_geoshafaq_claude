# 0039. "push" saves the work on its branch; only "merge to main" touches `main`

Date: 2026-12-08. Status: accepted. Changes [0037](0037-queued-tasks-on-branches.md) point 3 and
[access.md §2](../access.md#2-git).

## The owner's words

After session 13's run, the owner said "LGTM … please push", and Claude began merging the waiting
branches into `main` (as 0037 said). The owner stopped it:

> *"I didn't say to you to push it in main branch. I didn't review it yet. … Right now, just we are
> pushing to certain branch, specific branch, to save our changes. The progress that has been done
> needs to be saved on remote servers. … It will be merged into main when it will be reviewed by
> me. Since I'm at home, I'm unable to review it from home."*

## Decision

1. **"push" (also `p2r`, "git push") saves progress:** commit the work on the task's own
   `cldYYYYMMDD_<word>` branch in each repo that changed and push that branch. Never `main`.
2. **Every task works on such a branch**, in a live session too: made from the newest branch that
   waits for review (Waiting in [schtodo.md](../schtodo.md)), or from `main` when none waits.
3. **`main` changes only on the owner's own "merge to main"** (or the like: "merge it", "into
   main"), given after he has reviewed the work at the laptop. Then the reviewed branches go into
   `main` (fast-forward), `main` is pushed, the merged branches are deleted, and Waiting moves to Log.
4. "LGTM" or "looks good" is not "merge". When unsure which one he meant, push the branch: it
   loses nothing.

## Why

The owner often reads the report on the phone, away from the laptop, and can't try the game from
there. Pushing the branch keeps the work safe on GitHub; `main` should hold only what he has played.
