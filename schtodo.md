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
- Runs go on (the owner, 2026-12-09, for P1209; this overrides the skill's "one task per run" and "only the owner schedules" for this queue): see "For every run" below.
- Done means: P1111 §4 steps 2–8 done (built, docker up, played, steve-jobs reviewed, written down), then committed on the task's branch and the branch pushed in all three repos; the report in Waiting with the branch's name. The game on :8130 is the newest branch's.

## For every run (the owner, 2026-12-09)

The owner: *"In case he can't finish all tasks, tell him to put new schtodo for next 5-hour-reset."*

1. **First, the safety net.** Check the meter: `claude -p "/usage"` (run it in the scratch folder; it reads "Current session: N% used · resets <time>" and "Current week … resets <time>"). If anything is left in Now or Next, make sure a run is set 10 minutes after the session's reset: `schtodo status`, and if none is set then, `schtodo HH:MM`. If the week is the limit (95 % or more), set it 10 minutes after the week's reset instead. A session can be cut off without warning, so this comes before any work.
2. **Don't stop after one task.** With a task finished, committed on its branch, pushed and its report in Waiting, start the next item of Next in the same run, from that branch. Check the meter again before each new task and set the next run again if the reset has passed (step 1).
3. **Don't take over the owner's live session.** If Now says a task is being done in the owner's live session and files in the repos changed in the last 30 minutes, it is still going: a Log line, step 1, stop.
4. **The wide-map try (P1209 2.1)** is pushed on its branch like any task, but the owner's "push" never merges it until the owner says it stays (decision 0043).

## State

State: ready

## Now

Nothing in progress. Next: P1209 session 3 (the wide map), set to run Mon 2026-12-14 00:10, after the week's reset.

## Waiting

Finished tasks the owner hasn't reviewed yet, oldest first. Each next task's branch is made from the last one here.

1. **P1209 session 1: the metro's data, its card, steps 1, 2 and 6**, branch `cld20261209_metro` (all three repos, from `main`), the owner's live session.
   - **Metro on Tashkent's card:** O‘rganish → Toshkent viloyati → Toshkent: **Tumanlar | Avtobuslar | Metro**. The map frames the network: four lines in their colours, a dot per station, a meeting two joined dots, station names as you zoom in, no district names (they read as stations). A tap on a station (or its name): the bubble at the top says "Paxtakor · Chilonzor yo‘li ↔ Alisher Navoiy", its neighbours light up and are named; "−" clears it. Known stations gold.
   - **Three steps** on the card's title row, "‹ Qaysi liniya? ›" with a dot each (the levels 5 · 10 · 20 · 50 on the row below, as on every card); it opens on the first step you haven't finished. **Qaysi liniya?**: "Bodomzor qaysi liniyada?", four keys in the lines' colours. **Bekatni top**: tap the named station (the crowded centre zooms first); a wrong tap stays red with its name. **Bu qaysi bekat?**: one dot lit, pick its name. After every answer the map shows the station with two neighbours each side, named, and waits for "Davom etish". Each step keeps its own progress.
   - **The data:** OSM's four lines, 50 stations, every one within ~30 m of Yandex's, the same ends and order. Names: **Sergeli** (the 2023 naming decision, Yandex, the newest scheme; not Sirg‘ali), **Mingo‘rik** in one word, each word capitalised as on the signs (Mustaqillik Maydoni), Russian as on Yandex's map (Пушкинская, Дружба народов). **The Circle line is purple** (Yandex and OSM; the one other scheme found has amber, which is our gold for "known"; no scheme of the metro's own was found). **Chinor–Qipchoq is a meeting**, the fifth (a passage since 2024, direct since Chinor's rebuild; the change is paid). The street round's "nearest metro" now uses the same 50 stations (it missed Sergeli and spelled names differently).
   - Try: http://10.42.0.1:8130 on the phone: O‘rganish → Toshkent viloyati → Toshkent → Metro; tap Paxtakor; play each step's first level, miss one on purpose; then in dark.
   - Assumed: no "Do‘stlar bilan" on the metro until session 2 (races); step 1 names the station. Taste review: "Not yet", 4 musts (district names, a wrong tap looked right, keys painted green/red, steps 2 and 6 hidden behind the level arrows), all fixed and checked on the shots; not taken: lower-case names (the signs settled capitals). Left: labels crowd in the very centre at some reveals; in one reveal the top pill hides the line's end station. Codex built it and ran out of credits at the end ([decision 0044](decisions/0044-the-metro.md)).
2. **P1209 session 2: the metro's steps 3, 4, 5 and races**, branch `cld20261209_races` (all three repos, from `cld20261209_metro`), begun in the owner's live session, finished by schtodo run e78c63f9 after the live one was cut off.
   - **Three more steps** on the Metro card's arrows: **Kesishmalar** ("Chilonzor va O‘zbekiston qayerda tutashadi?", tap, Tasdiqlash; or "Paxtakor bilan qaysi bekat tutashgan?", Paxtakor not lit, since its pair is the dot beside it). **Qo‘shnilar**: one station lit, tap its neighbours, each fills green. **Tartib**: the line's dots empty but the first, named ("Olmazordan keyingilarini tartib bilan bosing"); tap the other names in order, each fills the next dot; while learning a wrong name only shakes and the line still fills (the question counts as missed); in a test or race a wrong name ends it.
   - **Races on every metro step**: "Do‘stlar bilan" on the card; the server judges every tap (a multi-tap question is right only when every tap is) and times each step (10, 15, 15, 20, 60, 10 s).
   - Try: http://10.42.0.1:8130 on the phone: O‘rganish → Toshkent viloyati → Toshkent → Metro; the arrows to Tartib, learn a stretch, tap one name out of order; then Qo‘shnilar → Do‘stlar bilan, send the link to a second browser and race; then in dark.
   - Assumed: the taste review was cut off half-way (draft `tmp/P1209/metro/steve-jobs-s2.md`); its two biggest points fixed (Tartib had no start and one wrong name ended it; Kesishmalar lit the answer's neighbour), no re-check. Left: a level may ask the same meeting both ways in a row; a race's answer shows no station names; Qo‘shnilar's "0/2" is small; at some reveals a name sits beside the wrong dot; a far station can sit under the top bar (it made one playtest run fail; two reruns passed). Played: `metro` and `metro-race` journeys, phone and laptop, light and dark. Codex still out of credits; Claude built it.

## Next

The owner sets when they run (`schtodo HH:MM`); Claude only fills this list (2026-12-08).

1. P1209 session 3: the wide map, a try: [P1209-prompts.md §3](plans/P1209-prompts.md#3-the-wide-map-a-try)

## Log

- 2026-12-09 21:53: P1209 session 2 finished by run e78c63f9, committed on `cld20261209_races` and pushed (all three repos); report in Waiting. Not starting session 3 now: the week is 96 % used, and the last few % are left for the owner's own work; session 3 runs Mon 2026-12-14 00:10 (set by hand, the script takes no date).
- 2026-12-09 21:41: run e78c63f9 (Opus) took over P1209 session 2 (no file touched since 20:55: the live session was cut off); week 95 %: the next run set for 2026-12-14 00:10.
- 2026-12-09 19:52: P1209 session 2 (steps 3, 4, 5, races) started in the owner's live session, branch `cld20261209_races` from `cld20261209_metro`; Codex out of credits, Claude agents build.
- 2026-12-09 19:51: P1209 session 1 (the metro's data, card, steps 1, 2, 6) finished in the owner's live session, committed on `cld20261209_metro` and pushed (all three repos); report in Waiting; session 2 next, from this branch.
- 2026-12-09 18:59: P1209 session 1 (the metro's data, card, steps 1, 2, 6) started in the owner's live session, branch `cld20261209_metro` from `main`.
- 2026-12-09 18:56: the owner said "LGTM, push" on P1209; its three sessions queued in Next; a run set for 21:41 (the session's reset is 21:30; the week was 83 % used, resetting 2026-12-14 00:00); runs go on and set the next run themselves ("For every run").
- 2026-12-09: the owner picked Shafaq for the 5K moment (Zarba, Medal and `/lab/5k` removed) and said "push": `cld20261208_feel` (task 3, with task 2's `cld20261208_modes` under it) merged into `main`, both branches deleted.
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
