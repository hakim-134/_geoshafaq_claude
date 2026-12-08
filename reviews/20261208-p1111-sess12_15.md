# Review of P1111 sessions 12–15, 2026-12-08

The owner played the four queued tasks (photo, duel, strangers and rating, finished) on :8130,
said "push" (all four are in `main`), and gave the feedback below. The plan was agreed the same
day ("LGTM"): three tasks, queued in [schtodo.md](../schtodo.md) Next, **run when the owner
schedules them** (never by Claude's own choice). Usage then: Claude 63 % of the week (resets
2026-12-14 00:00), Codex out of credits since 02:30, so the tasks are lean.

The owner on the duel: *"implemented really nicely … Feels the way I wanted it."*

## Feedback

### F1. Addresses

1. **A stranger duel is not a room.** `/room/AQ47P` for a finished duel with a stranger: rooms
   are for friends; a duel needs its own address.
2. **The address says where you are**: which round, the results. *"By URL I want you to
   understand the context"*; it may help players too.
3. **The address says what is played.** `/room/DCXVD` was a race naming Uzbekistan's regions on
   the map; nothing in the address says so. A GeoGuessr-style game of a place, a quiz race, a
   duel: the address should tell.

### F2. The duel's end table

Kept: the winner's points in gold. Not clear: the red numbers between the two players (the hit:
`−2 157`, `−4 217 ×1.5`), which don't say who took it. The owner wants it the way GeoGuessr's
duel summary reads. The owner's game (Sherlock vs Basketbol 57, rounds 1–5): `4 297 · −2 157 ·
2 140`, `11 · −320 · 331`, `0 · −4 217 ×1.5 · 2 811`, `0 · −1 236 ×2 · 618`, `7 · −227 ×2.5 · 595`.

The names row (the players) has another colour than the round rows, but on hover it takes theirs
and looks like one more round. It only names the players: set apart, no hover.

### F3. The avatar's gold "moon"

On Profil a gold crescent shows under the avatar. It is the 3D lip of the key look
([decision 0024](../decisions/0024-look-chosen-in-a-lab.md)): Profil draws the face as a gold
coin-button (`.face :global(.coin)` in `routes/me/+page.svelte`, `box-shadow: 0 5px 0
var(--gold-lo)`). With a photo and a frame from Ramkalar (the owner has the blue one) only the
strip shows, and a press moves the circle while the strip stays, so it doesn't feel like a key.
Decided: **no lip under a face, anywhere**; a press is a small shrink.

### F4. Profil's races

"Poygalar" on Profil lists the last races in the page. The owner: give it a row like the others
(Reyting, O‘yinlarim, Rekordlarim, Adashgan ko‘chalarim, Ko‘chalarim …) that opens them on their
own page (`/races` exists).

### F5. The 5K moment

*"Good, but not that awesome … It's something big … the animation is not enjoyable enough."*
A perfect round must feel big. The owner chooses by trying: a page with versions to switch.

### F6. Modes are chosen, not switched on

1. **The room's Duel switch** (`DuelSwitch.svelte`, a toggle) should be a mode choice, like
   "Tumanlar / Avtobuslar" on `/learn?at=toshkent&quiz=uz-toshkent&kind=find&size=10` (the
   `.segmented` kit class): *"We are not turning on and off something … switching the mode."*
2. **O‘yin: "Notanish bilan duel"** should be the same: a mode choice above the big green key,
   **Yakka** (alone, for fun) | **Duel** (with a stranger, for the rating), and O‘YNASH plays the
   chosen mode. *"The big green button should just go to play."*
3. Decided: **"Shunchaki"** (a stranger duel just for fun, at a chosen place) **goes**: Yakka is
   the fun, Duel is the rating, duels with friends live in Do‘stlar.

### F7. Maps: hover draws the border

On Profil's "Sizning Toshkentingiz" (the owner liked the sheet), and on every map: **hovering a
place draws its border** (the outline only, not a fill), so it reads as tappable before the tap.

### F8. The district sheet: how close

A learned street shows only a gold tick; the owner wants **how close it was** too (a missed one
already shows its distance). The Yandex link on a row is good as it is.

### F9. The knowledge base in folders

Done the same day: `product/`, `work/`, `plans/`, `reviews/` ([README](../README.md)).

## The three tasks

Each: follow [P1111 §4](../plans/P1111.md#4-how-each-session-works), lean: **one taste review,
no re-check**. Codex if it has credits again (check its newest session log), otherwise Claude
agents, Sonnet for plain work. Record a decision where a rule changes.

### Task 1: small fixes

1. **F3.** No 3D lip under any face (Profil's big one first; check every place a `Face` is
   drawn); a press shrinks the face a little. A photo with a frame looks clean.
2. **F4.** Profil: a row "Poygalarim" with the count, like "O‘yinlarim", opening `/races`; the
   race list leaves Profil. With no race, no row.
3. **F8.** A learned street's row shows its best distance beside the gold tick
   (`lib/maps/StreetRow.svelte` hides it today when `learned`).
4. **F7.** On every map (the one map, `Atlas` and its kin), a hover draws the hovered place's
   border, line only, in the kit's colours, light and dark; only on devices that hover. A tap
   behaves as now.

Done when: on a laptop, hovering districts on Profil, Do‘stlar's and O‘rganish's maps draws
their borders; on a phone, Profil has the Poygalarim row, the avatar has no crescent, a learned
street says how close.

### Task 2: modes and addresses

1. **F6.2, F6.3.** O‘yin: a segmented control **Yakka | Duel** above O‘YNASH, remembered. Yakka:
   the key plays the place on screen, as now. Duel: the key starts the rated search (all of
   Uzbekistan, accounts only; a guest gets the sign-in sheet); "Halol o‘yin" sits under it.
   The "Notanish bilan duel" button and "Shunchaki" go, front and server (the fun queue), with
   their texts. `STRANGERS` off: no Duel segment.
2. **F6.1.** The room: the Duel toggle becomes a segmented control of the room's modes, the
   `.segmented` kit, as on O‘rganish.
3. **F1.** Addresses, one scheme for every game page:
   - path, whose game: `/game/<id>` alone, `/room/<code>` with friends, `/duel/<code>` with a
     stranger (`/duel` stays the search; an old `/room/<code>` of a stranger duel redirects);
   - query, what is played: `mode=game|duel|race`, then `place=<slug>` for a game,
     `quiz=<quiz>&kind=find|name` for a race (the keys `/learn` uses);
   - hash, where you are: `#lobby`, `#round-3`, `#result`.
   Kept up to date with `replaceState` (no extra history), never naming a round's answer.
   Loading an address with an old hash just opens the page as it is now.

Done when: the owner can copy any game's address mid-round and it says which kind, what and
which round; O‘yin has the two modes and one key.

### Task 3: feel

1. **F2.** The duel's end table redrawn: each round shows both scores, and the hit (with its
   ×multiplier) sits under the player who took it, in red; the winner's gold stays. Take
   GeoGuessr's idea (look at its duel summary first), draw it in our look. The names row is a
   header: its own colour or a line, no hover.
2. **F5.** The 5K moment made big: three versions on one page where the owner switches and
   picks (as the look lab did); the task ships its own best as the default, and the other two
   go once the owner has picked.

Done when: a stranger can read the end table without help, on a phone; the 5K page has three
versions that each feel like an event.
