# Review of the queued tasks, 2026-12-08

The owner reviews the four tasks in [schtodo.md](schtodo.md) Waiting (photo, duel, strangers
and rating, finished), all running on :8130 from branch `cld20261208_finish`. Feedback is
collected here first; **nothing gets fixed until the owner orders it, all at once**, after a plan.

## Feedback

### 1. A finished stranger duel (`/room/AQ47P`)

1. **The address says "room".** Rooms are for friends; a duel with a stranger should have its own
   address, e.g. `/duel/AQ47P`.
2. **The address should say where you are**: which round, or the results. A `?` or `#` part,
   e.g. `/duel/AQ47P#3` or `#natija`. Then a copied URL tells Claude the context; it may help
   players too.
3. **The end screen's rounds table is not intuitive.** Kept: the winner's points in gold. Not
   clear: the red numbers between the two players (the hit, e.g. `−2 157`, `×1.5`), which don't
   say who took it. The owner asks for it the way GeoGuessr's duel summary does it.
   The owner's example (Sherlock vs Basketbol 57, rounds 1–5):
   `4 297 · −2 157 · 2 140`, `11 · −320 · 331`, `0 · −4 217 ×1.5 · 2 811`,
   `0 · −1 236 ×2 · 618`, `7 · −227 ×2.5 · 595`.
4. **The table's first row (the players' names) merges with the rounds on hover.** It has another
   colour than the round rows, but on hover it takes theirs and looks like one more row. It only
   names the players: set it apart (a line, its own colour) and give it no hover.

## Plan

(written after the last feedback)
