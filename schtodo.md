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

1. **Review 1208, task 2: modes and addresses**, branch `cld20261208_modes` (all three repos, from `main`), the owner's live session 4a4bad8e.
   - **O‘yin:** above the green key, **Yakka | Duel** (remembered). Yakka plays the place on the map, as before. Duel: the map shows all of Uzbekistan and can't be tapped, your rating stands where the rules were, O‘YNASH starts the rated search, "Halol o‘yin" under it; a guest's key opens the sign-in. Switching moves nothing on the screen. "Notanish bilan duel" and "Shunchaki" are gone, front and server (one rated queue; an old "Shunchaki" link opens O‘yin). The search's "Yolg‘iz o‘ynash" is now "Yakka o‘ynash".
   - **Room:** the host chooses **Birga | Duel** with one line under it, instead of a Duel on/off toggle. The chosen half is a milk tile on a glass track (easy to see in light and dark).
   - **Addresses:** `/game/<id>`, `/room/<code>` (friends), `/duel/<code>` (a stranger), `?mode=game|duel|race&place=<map>` or `&quiz=…&kind=…`, `#lobby` / `#round-3` / `#result`, kept up to date as you play; an old `/room/<code>` of a stranger duel moves to `/duel/<code>` ([decision 0042](decisions/0042-modes-and-addresses.md)).
   - Try: http://10.42.0.1:8130 on the phone: switch Yakka ↔ Duel; in Do‘stlar switch Birga ↔ Duel; play a round and copy the address.
   - Assumed: `place=` is the map's slug (a mix is `mix-…`); a race's `#round-N` is your own question. Taste review: "Not yet" for one must (the switch jumped), fixed and measured; not taken: keeping the invite row in a duel lobby (your session-13 choice: the empty seat is the invite) and rewriting "Halol o‘yin" (decision 0040). Codex built most of it; a second Codex run at the same time fails on its login refresh, so the server part was a Claude agent's.
2. **Review 1208, task 3: feel**, branch `cld20261208_feel` (all three repos, made from `cld20261208_modes`), the owner's live session 4a4bad8e.
   - **The duel's end table** reads like GeoGuessr's: a header with the two players, then each round gives each player their own cell, the score (the round's winner in gold) and, under the one who took it, the hit in red with the winner's multiplier ("−4 217 · ×1.5"). On a laptop the last round is no longer hidden by the fade.
   - **The 5K moment:** three versions to pick on **http://10.42.0.1:8130/lab/5k**: Shafaq (a gold dawn), Zarba (a flash, a crash, stars), Medal (a star medal drops, spins, lands with a flash and a ring of stars, "5 000" stamped on it). Tap a tile, then "Yana bir bor"; "O‘zim | Do‘stim" shows a friend's. The game plays **Medal** until you pick (both the builder and the taste review chose it: earned, not luck; the place's face on it). Say which one, and the other two and the page go.
   - Try: the lab page with sound on your phone; a duel to its end.
   - Assumed: the moment lasts ~3 s (was ~2.5). Taste review: one must ("−2 118· ×1.5" lost its space) fixed; its shoulds done. Codex built most of it; its 5-hour window was at 84 % (resets 21:54).

## Next

The owner sets when they run (`schtodo HH:MM`); Claude only fills this list (2026-12-08).

(empty: the three tasks of review 2026-12-08 are in Waiting or in Now)

## Log

- 2026-12-08 18:58: review 1208 task 3 (feel) finished in the owner's live session, committed on `cld20261208_feel` and pushed (all three repos); report in Waiting; the queue is empty; State: ready.
- 2026-12-08 18:02: review 1208 task 3 (feel) started in the owner's live session, branch `cld20261208_feel` from `cld20261208_modes`.
- 2026-12-08 18:00: review 1208 task 2 (modes and addresses) finished in the owner's live session, committed on `cld20261208_modes` and pushed (all three repos); report in Waiting; task 3 next, from this branch.
- 2026-12-08 17:08: review 1208 task 2 (modes and addresses) started in the owner's live session 4a4bad8e, branch `cld20261208_modes`.
- 2026-12-08 17:05: the owner's "push": `cld20261208_fixes` (review 1208 task 1, small fixes, and its feedback) merged into `main` and deleted; tasks 2 and 3 to run in the owner's live session (4a4bad8e), on their own branches.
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
