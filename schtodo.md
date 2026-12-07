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

Nothing.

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

1. P1111 session 13: [P1111-prompts.md §13](P1111-prompts.md#13-the-duel), the duel (5.1). Start: in all three repos `git checkout cld20261207_photo && git checkout -b cld<today>_duel`.
2. P1111 session 14: [P1111-prompts.md §14](P1111-prompts.md#14-strangers-and-the-rating), strangers and the rating (5.2–5.4)
3. P1111 session 15: [P1111-prompts.md §15](P1111-prompts.md#15-finished), finished (6.1)

## Log

- 2026-12-07 23:40: session 12 committed on `cld20261207_photo` and pushed (all three repos); the queue goes on (decision 0037, the owner's choice); State: ready.
- 2026-12-07 23:10: run a0bc5aa8 finished P1111 session 12 (your own photo); State: review.
- 2026-12-07 20:00: run a0bc5aa8 started P1111 session 12 (Profil; your own photo).
- 2026-12-07: queue set up with P1111 sessions 12–15.
