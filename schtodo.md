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

P1111 session 15: [P1111-prompts.md §15](P1111-prompts.md#15-finished), finished (6.1), on branch `cld20261208_finish` (all three repos, made from `cld20261208_rating`). Started 2026-12-08 in the owner's live session (8ee856c7) on the owner's "continue to the next task", on Opus. Codex is out of credits until ~06:38: Claude agents do its share.

Plan: (1) the full playtest, phone-light + laptop (the Yandex key: stop on 403); (2) steve-jobs of every tab (fresh Opus agent) → fix musts → one re-check; (3) leftovers hunt (Go deadcode/staticcheck, unused routes, i18n keys, API fields) by agents → remove; (4) uz/ru/en check by script; (5) KB true again (CLAUDE.md, design.md, roadmap.md, READMEs); (6) play §0's picture; (7) the owner's one-page report (artifact); write down, commit, push the branch.

Done: branch made; (4) uz/ru/en checked by script (`~/.claude/jobs/8ee856c7/tmp/i18n.mjs`): 464 keys in each, no wrong `o‘`/`g‘`, nothing empty or untranslated; server texts clean. (1) full playtest phone-light + laptop done (`tmp/full/`, 304 shots): 24/26; solo's page error was a real old bug (DistrictSheet read the place after closing; it broke the page, the next came up blank) — fixed (`src/lib/maps/DistrictSheet.svelte` keeps the last card); shop failed on test races (tab bar under the target; the wallet's Do‘kon tapped while leaving) — playtest fixed, shop passes both views (`tmp/re5/`). Migration 00028 applied in lcl. (3) leftovers agent done: removed `maps.IsMiss`, query `GetPanorama`, API fields `Stats.avgRound`, `ProfileStats.avgRound/rounds/km`, 5 dead game bits, 9 i18n keys ×3, 5 CSS classes/tokens, 2 coin images; checks green. The SVG `outline` fields then removed by an agent (contract, import steps, queries, migration 00028 drops `places.outline_svg`; checks green). Kept: real-data fields nobody reads (kept); `/places` redirect (old links); `coin-*.png` masters; `barg.ReasonRefund`.
 (5) KB agent done (CLAUDE.md, design, roadmap, local, owner, deploy, both READMEs fixed; uncommitted). Its leftovers, fixed by the lead: env.example `STRANGERS`, Makefile `setup` comment, P1111 §12 item 1 struck; open: `deploy/env.example` lacks `STRANGERS`; Makefile `setup` comment; playtest header (30 guests/h → 120, six journeys missing); P1111 §12 item 1 not struck; `shafaq-lab` container still runs (local.md says remove after the look: ask-free, but keep for now); README row for `/places` if the leftovers agent removes it.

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

### P1111 session 14 (5.2–5.4): strangers and the rating · branch `cld20261208_rating`

Finished and pushed 2026-12-08, in your live session (8ee856c7), on Opus. Codex built most of it until its credits ran out (~02:30); Claude finished, fixed and reviewed it.

Ready to try: http://localhost:8130 (phone on the laptop's Wi-Fi: http://10.42.0.1:8130)

What changed
- O‘yin: under the green key, "Notanish bilan duel". Two cards: "Reyting uchun" (all of Uzbekistan, accounts only, your rating) and "Shunchaki" (the place you picked, no rating), plus "Halol o‘yin" (four honest lines: not cheat-proof).
- The search says what it looks for over that place's face and counts only real players. Alone after 15 s: "Hozir boshqa hech kim qidirmayapti" with Kutaman / Do‘st bilan / Yolg‘iz o‘ynash. No bots.
- Found: the rival's face, name and rating, then the duel. Nobody hosts it; at the end "Reyting 1 016 +16" under each bar and "Yangi raqib".
- Elo from 1 000 (K 32). Profil → "Reyting" → "Eng yaxshilar", the top 50 with your row.
- Fair play: too-good-too-fast guesses are written down (`shafaq-tools suspects`); nothing automatic.
- All of it behind one server switch, `STRANGERS`: on here, off on the live server until the Yandex license.

Try this
- Sign in on two phones (or a phone and the laptop): O‘yin → "Notanish bilan duel" → "Reyting uchun" on both; play to the end, then Profil → Reyting.
- Alone: "Shunchaki" and wait 15 s.

Not done / known issues
- From the taste review, declined: the rating as Profil's big number (it is a row for now).
- The queue lives in the server's memory: fine for one server, needs Redis if there are ever two.
- Assumed: Opus led in Fable's place; Claude did Codex's share after its credits ran out (no Codex review of this task). Decision 0040. Your "push" merges this branch (the photo and the duel come with it) into `main`.

## Next

(empty: P1111 ends with session 15)

## Log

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
