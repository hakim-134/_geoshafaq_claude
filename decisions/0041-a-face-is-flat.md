# 0041 — A face is flat: no lip under it, a press shrinks it

- **Date:** 2026-12-08
- **Status:** accepted
- **Deciders:** the owner (review 2026-12-08, F3: *"no lip under a face, anywhere; a press is a
  small shrink"*); Claude for how, in a schtodo run while the owner was away

## Context

The key look ([decision 0024](0024-look-chosen-in-a-lab.md)) gives keys a lip, a solid strip under
them that goes away when pressed. Faces had taken it too: Profil drew the player's face as a gold
coin with a `0 5px 0 var(--gold-lo)` strip, and the lobby, the podium, the duel and a dozen other
places a milk or gold strip. With a photo and a shop frame (the owner has the blue one) only the
strip shows round the bottom, a gold "moon" under the circle, and a press moved the circle while
the strip stayed, so it didn't feel like a key either.

## Decisions

1. **No face has a lip**, wherever a `Face` is drawn: Profil and another player's profile, the face
   picker and its preview, the tab bar's coin, the lobby, the room's wait line, the podium, the
   duel's seats, bars and end, a race's rings, a challenge's sender, someone else's game, the
   sign-in sheet, the shop's frame preview, the 5K scorers. A soft blurred shadow stays where there
   was one: depth, not a strip.
2. **A face that is pressed shrinks a little** (`scale(.92–.94)`), never moves down.
3. Keys keep their lip; a gold coin that is not a face (the tick of a learned street, a badge)
   keeps its own.

## Consequences

A photo with a frame is a clean circle and its ring. A new place that draws a face gives it no
`0 Npx 0` shadow.
