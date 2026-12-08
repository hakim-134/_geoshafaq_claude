# 0042 — Modes are chosen, not switched on; addresses say what and where

- **Date:** 2026-12-08
- **Status:** accepted
- **Deciders:** the owner (review 2026-12-08, F1 and F6); Claude for how, in the owner's live
  session

## Context

O‘yin had one green key and, under it, a chip "Notanish bilan duel" with a sheet: "Reyting
uchun" (rated, all of Uzbekistan) or "Shunchaki" (a stranger, unrated, at the picked place). The
room's host had a "Duel" on/off toggle. The owner: *"We are not turning on and off something …
switching the mode"*, and *"the big green button should just go to play."* Addresses didn't say
what they were: `/room/AQ47P` was a finished duel with a stranger, `/room/DCXVD` a race naming
the regions. The owner: *"By URL I want you to understand the context."*

## Decisions

1. **O‘yin: `Yakka | Duel`**, the kit's `.segmented` (as O‘rganish's "Tumanlar | Avtobuslar"),
   above the one green key, remembered on the device. Yakka plays the place on screen, as
   before. Duel: the key starts the rated search (all of Uzbekistan, accounts only; a guest gets
   the sign-in sheet), the map is read-only, the rating stands where the settings line was,
   "Halol o‘yin" under the key. With strangers off (the live server, until the Yandex licence)
   there is no control: O‘yin is Yakka.
2. **"Shunchaki" goes**, front and server: one stranger queue, rated. Yakka is the fun; a duel
   for fun is with a friend, in a room. `MatchKind` and the queue's `kind`/`place` left the
   contract; `RoomStranger` is a marker.
3. **The room's host chooses `Birga | Duel`** (the same `.segmented`), one quiet line under it.
   The server still decides; a refusal leaves the old mode pressed.
4. **One address scheme** (`src/lib/address.ts`), kept up to date with `replaceState`, never
   naming a round's answer:
   - path, whose game: `/game/<id>` alone, `/room/<code>` with friends, `/duel/<code>` with a
     stranger (`/duel` stays the search; a code under the wrong path is corrected in place);
   - query, what is played: `mode=game|duel|race`, then `place=<the map's slug>`, or
     `quiz=<id>&kind=find|name` for a race (the keys `/learn` uses);
   - hash, where you are: `#lobby`, `#round-<n>` (playing or seeing round n's result; a racer's
     own question), `#result`.
   Query and hash are never inputs: an old one opens the page as it is now and is corrected.

## Consequences

Copying any game's address mid-round says which kind, what and which round. A link shared before
this (`/room/<code>` of a stranger duel) still opens, and moves to `/duel/<code>`.
