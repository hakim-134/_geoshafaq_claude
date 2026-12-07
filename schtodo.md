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

State: working

## Now

P1111 session 13: [P1111-prompts.md §13](P1111-prompts.md#13-the-duel), the duel (5.1), on branch `cld20261207_duel` (all three repos, made from `cld20261207_photo`). Built and played; **almost done**. Stopped 23:15 in the owner's live session (a0bc5aa8) at Claude 91% of the 5-hour window; the work so far is committed on the branch and pushed.

Done: the duel on the server (`internal/room/duel.go`, `make test` green) and in the game (`src/lib/game/duel/`, npm check/test green); a `duel` playtest journey (`npm run playtest -- --only duel --views phone-light`, passes); the steve-jobs review ("Not yet", 10 points) and one fix round: 8 of 10 pass the re-check (shots `~/.claude/jobs/a0bc5aa8/tmp/pt-duel2/`). Written down: P1111 5.1 ticked, roadmap, design.md, decision 0038, both AGENTS.md.

**Left for the next run (in this order):**
1. `git -C <each repo> checkout cld20261207_duel` (it should already be checked out).
2. Fix the duel's end screen on a phone (`src/lib/game/duel/DuelEnd.svelte` and what it uses): the rounds map between the table and "YANA DUEL" is a thin ~150 px strip cut by a fade, showing no pins or lines, and a tap on a round row only tints it. Wanted: full width, ~300 px tall, every round's flag and both pins with lines, framed on Uzbekistan; a row tap zooms that map to that round, in place. (The `duel` journey sends the friend's guess to lat −30, lon 20 on purpose; frame on the real places and guesses, not on far junk.) Also make the red edge pulse on the hit player's phone clearly visible (today a faint pink): the same strength as the 15-s clock's glow. Lobby with two players is 38 words; trim to under 35 if easy.
3. Codex review of both repos' diffs against `cld20261207_photo` (`git diff cld20261207_photo`), effort high; fix what a player or the data would hit.
4. `npm run lcl`, `make lcl`; `npm run playtest -- --only duel --views phone-light,phone-dark`; one Sonnet re-check of the end map, the red pulse, and 1–10 from the review (list in Log 23:15 below).
5. Commit on `cld20261207_duel`, push; move this report into Waiting (replace "almost done" with the finished report in owner.md's format; to try: Do‘stlar → "Duel" → send the link → BOSHLASH, on two phones); State: ready; Log line.

## Waiting

Finished tasks the owner hasn't reviewed yet, oldest first. Each next task's branch is made from the last one here.

### P1111 session 12 (4.1, 4.2): your own photo · branch `cld20261207_photo`

Finished and pushed 2026-12-07. Run `schtodo geo 12-07 20:00` (a0bc5aa8), on Opus.

Before & after (11 numbered pairs, on the phone too): https://claude.ai/artifact/B6HGBPvhSXkiZcfDE7KsqC (pictures in `~/131/github.com/hakim-134/tmp/ba/261207-photo/`).

Ready to try: http://localhost:8130 (phone on the laptop's Wi-Fi: http://10.42.0.1:8130)

What changed
- Profil → tap your face → "Ism va belgi": the first tile is a camera ("Rasm"). Pick a photo, move and pinch it in the round window, "Tayyor". It is your face at once: Profil, the tab bar, a room's lobby and table, the pins on a round's map, the podium, inside the frame you wear.
- Guests keep emojis; their camera tile opens sign-in, titled for the photo. Choosing an emoji and saving removes the photo; the page says so first.
- "Odobsiz rasm" on the report sheet; `shafaq-tools photo-off <player>` takes one down. Profil already held the rest of 4.1: no new screen.

Try this
- Sign in with Telegram, put your photo, then open a room with a friend and play to the podium.

Not done / known issues
- `photo-off` doesn't reach a room that is already open; the photo stays there until the room ends.
- From the taste review, declined: keeping a spare photo when you switch to an emoji (one face at a time); merging "Hamyon" into "Do‘kon" (your "as they are"); the guest's sign-in sheet is 79 words (the Telegram sheet's own text).
- Assumed: Opus led in Fable's place. Decision 0036. The owner's "push" merges this branch into `main`.

## Next

1. P1111 session 14: [P1111-prompts.md §14](P1111-prompts.md#14-strangers-and-the-rating), strangers and the rating (5.2–5.4)
2. P1111 session 15: [P1111-prompts.md §15](P1111-prompts.md#15-finished), finished (6.1)

## Log

- 2026-12-07 23:15: session 13 committed so far on `cld20261207_duel` and pushed; left: the phone end map, the red pulse, a Codex review (see Now). Review points 23:15: (1) one score in the band only (2) hit felt: red edges + red bar piece (3) end map on phone (4) lobby: empty seat is the invite, no plate/QR when full (5) no DO‘STNI CHAQIRISH on the end (6) end: two bars, no ♥ rows (7) ×badge on the face's corner (8) one-line waiting bar (9) "O‘rta · ♥ 6 000" (10) no "Yana bir bor?".
- 2026-12-07 22:35: session 13 (the duel) started in the live session on the owner's order, branch `cld20261207_duel`.
- 2026-12-07 23:40: session 12 committed on `cld20261207_photo` and pushed (all three repos); the queue goes on (decision 0037, the owner's choice); State: ready.
- 2026-12-07 23:10: run a0bc5aa8 finished P1111 session 12 (your own photo); State: review.
- 2026-12-07 20:00: run a0bc5aa8 started P1111 session 12 (Profil; your own photo).
- 2026-12-07: queue set up with P1111 sessions 12–15.
