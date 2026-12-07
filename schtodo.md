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

P1111 session 14: [P1111-prompts.md §14](P1111-prompts.md#14-strangers-and-the-rating), strangers, the rating, fair play (5.2–5.4), on branch `cld20261208_rating` (all three repos, made from `cld20261207_duel`). Started 2026-12-08 in the owner's live session (8ee856c7) on the owner's "let's do the next task", on Opus.

Done: branch made; read the prompt, P1111 5.2–5.4, research (Elo, one table); the contract written in `api-geo-shafaq/api/openapi.yaml` (`/v1/match`, `/v1/ratings`, `RoomState.stranger`, `RoomDuel.ratings`, `AppConfig.strangers`, `User/PublicUser.rating`; `make gen` + `npm run gen` done). Design (lead): a quiet "Notanish bilan duel" key under Play → sheet "Reyting uchun" (all Uzbekistan, accounts) / "Shunchaki" (the picked place) + "Halol o‘yin"; a `/duel` search page polling every 2 s, "nobody there" after 15 s with Kutaman / Do‘st bilan / Yolg‘iz; stranger rooms with no host, "Yangi raqib" at the end, rating change under the bars; Profil row → `/rating` table; Elo K 32 from 1 000; `fair_flags` (≤0.1 km in ≤8 s) + `shafaq-tools suspects`; `STRANGERS` env, on in lcl; `cmd/matchsim`. Building: Codex xhigh on both repos at once (briefs `~/.claude/jobs/8ee856c7/tmp/brief-s14-api.md`, `brief-s14-web.md`).

Built by Codex (both repos, uncommitted) until **Codex ran out of credits** (5-hour window, ~02:30); Claude carries on. Server: `internal/match` (queue), `internal/rating` (Elo), `internal/room/stranger.go`, `internal/httpapi/match.go`, migration 00027 (`users.rating`, `rated_duels`, `fair_flags`), `cmd/matchsim`, `shafaq-tools suspects`; lead fixed stranger rooms to use `rules.Default` (the map row's rules failed validation); `make test` green. Web: `StrangerSheet.svelte`, `/duel`, `/rating`, Profil row, the room's stranger mode, playtest journey `strangers`; check/test green.

docker up done; `matchsim` passes (two rated duels 1000 → 1016 / 984, fun unchanged, lone sees 0); playtest `strangers` phone-light passes (shots `~/.claude/jobs/8ee856c7/tmp/s14a/`). Written: decision 0040, local.md (matchsim), before-launch.md (STRANGERS off until the license). Steve-jobs review running (Opus agent, shots in `tmp/sj14/`).

Left (after the review): fix its musts, one re-check, P1111 5.2–5.4 ticks, roadmap, design.md, Claude's final review, commit + push `cld20261208_rating`, the report into Waiting.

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

### P1111 session 13 (5.1): the duel · branch `cld20261207_duel`

Finished and pushed 2026-12-08. Begun in your live session (a0bc5aa8) on 12-07, finished by the run `schtodo geo` of 12-08 01:34 (8ee856c7), on Opus.

Ready to try: http://localhost:8130 (phone on the laptop's Wi-Fi: http://10.42.0.1:8130)

What changed
- Do‘stlar → switch on "Duel": two seats with VS, the empty seat is the invite. 6 000 health each; after every round the lower score loses the difference × the winner's multiplier (+0.5 per round won); once one has guessed, the other has 15 s.
- Health bars at the top. After each round the scores count up, crash, and the hit flies into the loser's bar; on the hit player's phone the edges beat red, as strong as the clock's last seconds.
- The end: "G‘ALABA!" / "Bu safar {name}" / "Durang", the two bars, and on a phone the rounds' map right under them (every flag and both pins over Tashkent), staying at the top while the rounds scroll; tap a round and the map zooms to it. "Yana duel".
- From the code review: a phone that drops for a moment keeps its 15 s; a player who leaves or is kicked keeps their face on the end screen; no street swap after the first guess; a duel's share says who won, not "2nd of 2".

Try this
- On two phones: Do‘stlar → "Duel" → send the link → BOSHLASH; play to the end, then tap a round on the end screen.

Not done / known issues
- The lobby with two players is 38 words (35 asked): most are the map's region names; left.
- Declined from the code review: a guest renames only in the lobby, not during a duel; the rounds list scrolls with the page under the map, not in its own panel.
- On a short phone (iPhone SE), the winner's face and title share one line to leave room for the map; not played at that size.
- Assumed: Opus led in Fable's place. Decision 0038. Your "push" merges this branch (`cld20261207_photo` comes with it) into `main`.

## Next

1. P1111 session 15: [P1111-prompts.md §15](P1111-prompts.md#15-finished), finished (6.1)

## Log

- 2026-12-08 02:21: session 14 (strangers, the rating) started in the owner's live session (8ee856c7), branch `cld20261208_rating`.
- 2026-12-08 02:04: session 13 (the duel) finished, committed on `cld20261207_duel` and pushed (all three repos); report in Waiting; State: ready.
- 2026-12-08 01:34: schtodo run (Opus) continues session 13 from Now step 2 (end map, red pulse).
- 2026-12-07 23:15: session 13 committed so far on `cld20261207_duel` and pushed; left: the phone end map, the red pulse, a Codex review (see Now). Review points 23:15: (1) one score in the band only (2) hit felt: red edges + red bar piece (3) end map on phone (4) lobby: empty seat is the invite, no plate/QR when full (5) no DO‘STNI CHAQIRISH on the end (6) end: two bars, no ♥ rows (7) ×badge on the face's corner (8) one-line waiting bar (9) "O‘rta · ♥ 6 000" (10) no "Yana bir bor?".
- 2026-12-07 22:35: session 13 (the duel) started in the live session on the owner's order, branch `cld20261207_duel`.
- 2026-12-07 23:40: session 12 committed on `cld20261207_photo` and pushed (all three repos); the queue goes on (decision 0037, the owner's choice); State: ready.
- 2026-12-07 23:10: run a0bc5aa8 finished P1111 session 12 (your own photo); State: review.
- 2026-12-07 20:00: run a0bc5aa8 started P1111 session 12 (Profil; your own photo).
- 2026-12-07: queue set up with P1111 sessions 12–15.
