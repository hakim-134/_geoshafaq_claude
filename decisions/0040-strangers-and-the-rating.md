# 0040. Strangers and the rating: a polling queue, stranger rooms, Elo from 1 000

Date: 2026-12-08. Status: accepted. P1111 5.2–5.4, session 14.

## Context

The owner: on the O‘yin tab, *"for rating"* (the whole of Uzbekistan, accounts only) and *"just
for fun"* (*"pick one place, like Yunusobod"*, no rating); nobody there → *"just let him know
about the current situation, that's it"*; one Elo-style number and one table. The free Yandex
key (~100 views a day) cannot carry strangers, so it must be possible to close it all with one
switch.

## Decision

1. **One switch:** `STRANGERS` (env, off by default, on in `docker-compose.lcl.yml`).
   `AppConfig.strangers` tells the game; off, nothing of this shows and `/v1/match` answers
   `403 strangers_off`. On the live server it stays off until the Yandex license
   ([before-launch.md](../product/before-launch.md)).
2. **A polling queue, in the API's memory** (`internal/match`): the page calls `POST /v1/match`
   every 2 s; 6 s without a call drops the entry. Queues by kind + place + test providers. Fun:
   first come, first paired. Rated: the closest ratings, but anyone once the older has waited
   10 s (few players). A restart forgets the queue (the pages simply call again); a match already
   made lives in its room, which survives a restart like any room. Simpler than a socket for a
   screen that only waits; one API instance for now.
3. **A stranger room is a duel room nobody hosts** (`RoomState.stranger`, `internal/room/stranger.go`):
   the two seats reserved, the game's default rules (never the map row's), the duel starts when
   both pages are in; nobody in 20 s → the room closes and the one who came goes back to the
   search. No rules, invite, kick or "start again"; at the end each player's key is "Yangi raqib".
4. **Elo from 1 000, K = 32** (`internal/rating`), a draw ½, leaving = losing; applied once per
   duel in one transaction, keyed by the room's game id (`rated_duels`). The table is the top 50
   with a rating duel behind them, banned players left out; the caller's own row too.
   No divisions, seasons, decay or placement games ([research](../research/P1111-references.md#the-rating)).
5. **Nothing invented:** `others` is the real count in the same queue; after 15 s alone the page
   says so plainly and offers to keep waiting, a friend, or a solo game. No bots.
6. **Fair play, said honestly:** rating only for accounts; reporting from the player's profile;
   in a rated duel a guess within 0.1 km made within 8 s of the player's own panorama showing is
   written to `fair_flags`; `shafaq-tools suspects` lists the last 30 days. Nothing automatic.
   The "Halol o‘yin" sheet says it is not cheat-proof.
7. **Tested with simulated players:** `go run ./cmd/matchsim` (four accounts, rated duels to the
   end, a fun pair, a lone player), and the `strangers` playtest journey (two accounts).

## Consequences

- Two API instances would need the queue in Redis; that is the change to make then.
- Bots and test panoramas never meet real players: test providers are part of the queue's key.
