# 0038 — The duel: a room for two, GeoGuessr's health rules, its own screens

- **Date:** 2026-12-07
- **Status:** accepted
- **Deciders:** the owner (P1111 5.1: one against one, GeoGuessr's way, until one player's health
  is gone; later rounds hurt more; a short time after the first guess; built as a kind of room so
  two friends duel from the Do‘stlar tab; the health and the hit felt); Claude for how, in the
  owner's live session on Opus while he was away

## Context

GeoGuessr's duel was played and its rules read in P1111 session 1
([research](../research/P1111-references.md#for-the-duel-and-the-rating-p1111-5153)). Rooms
already play streets round by round, and the quiz race (decision 0035) showed how a room can
play something else without the street paths branching on it.

## Decisions

1. **A duel is a room the host switches on** ("Duel" in the Do‘stlar lobby, under it
   "Yakkama-yakka, joni tugaguncha"), not a new kind of room or a new tab. Two players only: a
   third gets "room full", and turning it on or starting with any other number is `duel_two`.
   A duel and a quiz race exclude each other.
2. **GeoGuessr's numbers, as researched:** 6 000 health ("jon") each; after each round the lower
   score loses (higher − lower) × the higher scorer's own multiplier, rounded, at most the health
   left; ×1 at first, +0.5 for every round won, +0.5 for both on a tie, which hurts nobody. No
   clock until the first guess, then 15 s for the other; at the deadline a placed pin counts, no
   pin scores 0. The rules' round count doesn't apply.
3. **How it ends:** a health at 0; a player who leaves loses (a kick ends it by health, so a host
   can't kick their way to a win; one who leaves or is kicked stays on the end screen, face and
   name, until the next game); after round 30 the higher health wins, equal is a draw. The
   deciding round's result shows like any other; then the end.
4. **Its own screens, the street screens untouched** (`src/lib/game/duel/`, `internal/room/duel.go`):
   two slanted health bars at the top with the faces, the health and a "×1.5" badge; the "15"
   pill after the first guess; a band over the result where the scores count up, crash, and the
   hit flies into the loser's bar, and on the phone that is hit the edges pulse red and the lost
   piece flashes; only the band shows numbers. At the end "G‘ALABA!" on the winner's phone and
   "Bu safar {name}" on the other (no red "you lost"), "Durang" on a draw, the two bars as they
   ended, the rounds on a map and as rows (a tap zooms to one), "Yana duel". In the lobby the
   empty seat is the invite; a full duel shows no invite at all.
5. **Kept like a room game:** each player's rounds are saved and earn Barg as in any room; the
   per-round hits live in the room's snapshot only; a duel's game is saved with no round count,
   so it stays out of best scores. The rating (5.3) will read duels later.
