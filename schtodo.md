# schtodo — Shafaq Geo's queue

The tasks Claude runs while the owner is away, one per run, each run picking up where the last
one stopped. How it works:
[_claude/skills/schtodo](../../../git.sriss.uz/abdullayevsh/_claude/skills/schtodo/SKILL.md).
Runs rewrite State, Now and Log; the owner edits Next.

## Settings

- Start in: ~/131/github.com/hakim-134
- Model: opus (P1111 asks for Fable, but on this account Fable needs paid usage credits, and spending money is the owner's call)
- Permissions: auto
- After a task: continue (the owner, 2026-12-07, [decision 0037](decisions/0037-queued-tasks-on-branches.md)): each task on its own branch `cldYYYYMMDD_<word>` in all three repos, made from the branch of the last task in Waiting (from `main` if Waiting is empty), checked out before the first edit. A finished task is committed there and the branch pushed (`git push -u origin <branch>`), never `main`; its report goes to Waiting and the next run goes on.
- Done means: P1111 §4 steps 2–8 done (built, docker up, played, steve-jobs reviewed, written down), then committed on the task's branch and the branch pushed in all three repos; the report in Waiting with the branch's name. The game on :8130 is the newest branch's.

## State

State: ready

## Now

(empty)

## Waiting

Finished tasks the owner hasn't reviewed yet, oldest first. Each next task's branch is made from the last one here.

1. **Review 1208, task 1: small fixes**, branch `cld20261208_fixes` (all three repos, from `main`), run 4a4bad8e.
   - **Faces are flat:** no gold "moon" under your face on Profil, and no lip under any face anywhere (lobby, podium, duel, tab bar…); a press shrinks it. A photo with a frame is a clean circle in its ring ([decision 0041](decisions/0041-a-face-is-flat.md)).
   - **Profil:** the race list is gone; a row "Poygalarim · 2 ta poyga" under O‘yinlarim opens `/races` (no row before the first race). A learned street says how close it was ("120 m uzoqda", or "Aniq topildi" under 10 m), in Ko‘chalarim and a district's sheet.
   - **Maps:** on a laptop the place under the mouse has its border drawn (line only; by night on a milk line), on Profil, Do‘stlar and O‘rganish; a phone is as before.
   - **The owner's feedback (2026-12-08, in run 4a4bad8e), done the same day:** the distance big with a small "m"/"km", in a box of one width on every row, so the gold ticks and red arrows stand in one column and don't jiggle as you scroll (checked: every row's tick at the same x, "4 512 km" included); the red ↔ a little bolder.
   - Try: http://10.42.0.1:8130/me on the phone and the MacBook, hover Tashkent's districts, tap one with learned streets; Ko‘chalarim for the distance column.
   - Assumed: Codex answered 402 (workspace deactivated), so Claude built it (it answers again, checked 16:50); the Poygalarim tile is blue (`--picked`); the playtest checks all four (race, solo hover on a laptop, challenge's learned street). Taste review: "Ship it", its three shoulds fixed.

## Next

The owner sets when they run (`schtodo HH:MM`); Claude only fills this list (2026-12-08).

1. Review 2026-12-08, task 2: modes and addresses (Yakka | Duel on O‘yin, the room's mode control, `/duel/<code>`, addresses that say what and where): [reviews/20261208-p1111-sess12_15.md § Task 2](reviews/20261208-p1111-sess12_15.md#task-2-modes-and-addresses)
2. Review 2026-12-08, task 3: feel (the duel's end table, the 5K moment): [reviews/20261208-p1111-sess12_15.md § Task 3](reviews/20261208-p1111-sess12_15.md#task-3-feel)

## Log

- 2026-12-08 16:56: the owner's feedback on task 1 (the distance column: one width, ticks in one column; the owner's address is 10.42.0.1) done in run 4a4bad8e, committed on `cld20261208_fixes` and pushed; State stays ready.
- 2026-12-08 15:58: review 1208 task 1 (small fixes) finished, committed on `cld20261208_fixes` and pushed (all three repos); report in Waiting; State: ready.
- 2026-12-08 15:25: run 4a4bad8e (Opus) started review 1208 task 1 (small fixes), branch `cld20261208_fixes`.
- 2026-12-08: the knowledge base put in folders (product/, work/, plans/, reviews/); three tasks from review 2026-12-08 queued in Next, not scheduled.
- 2026-12-08: the owner reviewed sessions 12–15 (feedback: reviews/20261208-p1111-sess12_15.md); their "push" merged `cld20261208_finish` (photo, duel, strangers with it) into `main`; the four `cld2026120…` branches deleted.
- 2026-12-08 04:39: session 15 (finished) done, committed on `cld20261208_finish` and pushed (all three repos); report in Waiting; P1111 complete; State: ready.
- 2026-12-08 03:35: session 15 (finished) started in the owner's live session (8ee856c7), branch `cld20261208_finish`.
- 2026-12-08 02:57: session 14 (strangers, the rating) finished, committed on `cld20261208_rating` and pushed (all three repos); report in Waiting; State: ready.
- 2026-12-08 02:21: session 14 (strangers, the rating) started in the owner's live session (8ee856c7), branch `cld20261208_rating`.
- 2026-12-08 02:04: session 13 (the duel) finished, committed on `cld20261207_duel` and pushed (all three repos); report in Waiting; State: ready.
- 2026-12-08 01:34: schtodo run (Opus) continues session 13 from Now step 2 (end map, red pulse).
- 2026-12-07 23:15: session 13 committed so far on `cld20261207_duel` and pushed; left: the phone end map, the red pulse, a Codex review (see Now). Review points 23:15: (1) one score in the band only (2) hit felt: red edges + red bar piece (3) end map on phone (4) lobby: empty seat is the invite, no plate/QR when full (5) no DO‘STNI CHAQIRISH on the end (6) end: two bars, no ♥ rows (7) ×badge on the face's corner (8) one-line waiting bar (9) "O‘rta · ♥ 6 000" (10) no "Yana bir bor?".
- 2026-12-07 22:35: session 13 (the duel) started in the live session on the owner's order, branch `cld20261207_duel`.
- 2026-12-07 23:40: session 12 committed on `cld20261207_photo` and pushed (all three repos); the queue goes on (decision 0037, the owner's choice); State: ready.
- 2026-12-07 23:10: run a0bc5aa8 finished P1111 session 12 (your own photo); State: review.
- 2026-12-07 20:00: run a0bc5aa8 started P1111 session 12 (Profil; your own photo).
- 2026-12-07: queue set up with P1111 sessions 12–15.
