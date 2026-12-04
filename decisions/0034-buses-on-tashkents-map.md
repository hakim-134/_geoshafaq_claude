# 0034 — Tashkent's buses: on the city's own card, asked one way, the stops named after every answer

- **Date:** 2026-12-04
- **Status:** accepted
- **Deciders:** the owner (P1111 3.5: a route drawn on Tashkent's map, pick its number from a few;
  after the answer the main stops named, "that is the useful part"; the 23 routes approved
  2026-11-12; every line checked against Yandex's map); Claude for how

## Context

P1111 3.5 puts the owner's 23 popular buses (research/P1111-buses.md) on the quiz engine of
decision 0029. OpenStreetMap has 19 of them; 131, 116, 67 and 115 had to be built. Several
choices remained where a reasonable person could have gone another way.

## Decisions

1. **Where the buses live: on Tashkent city's card, behind "Tumanlar | Avtobuslar".** Not a new
   tab, a list or a place of their own. The buses are Tashkent's, the city's map is already there
   (O‘rganish → Toshkent viloyati → Toshkent), and "one map, one behaviour" holds: with
   "Avtobuslar" on, the same map draws every route, the known ones gold, the rest a quiet thin
   line; a tap on a district still names it or goes into its mahallas. Lines take no taps.
2. **Asked one way only: the line is drawn, the player picks its number** (the owner's own words).
   No "find it on the map" for buses: 23 lines share the same avenues, and a tap on a line is not
   a fair question. The card has no "Xaritada top | Nomini top" switch. The wrong choices are the
   routes whose middle is nearest the asked one's, so they are plausible; their number grows as
   in every name-it quiz (2, 4, 6).
3. **District names show in the bus quiz**, where they fit and clear of the line: here they are
   not the answer, they are how a player reads where the bus goes. Decision 0033's "never in a
   quiz" now reads "never where a name is the answer".
4. **After every answer, right or wrong, in both ways to play, the route is named and waits**:
   the map goes to the route, the district names fade, its 5–8 main stops appear on the line
   (the two ends always; a middle stop whose name fits nowhere loses its dot too: no dot without
   a name), the pill reads only "131-avtobus" (the ends are already named on the map; the route's
   ends in the pill took up to four lines on a phone), and "Davom etish" moves on. No
   auto-advance after a bus: the stops are the useful part. In Sinov the clock stops at the
   answer, so reading costs no time.
5. **A bus's face** is the city's districts, plain, with its one line: on the missed list and
   wherever a bus is named outside the map. The end screen draws the known routes gold.
6. **The data is a file in the server, not a table**: `data/buses/buses.json` (OpenStreetMap,
   ODbL), embedded and drawn by `GET /v1/places/toshkent/buses` in the same frame as the city's
   own map. 23 routes do not need a database, an import command or a migration.
7. **One line per route, one direction, as the street runs**, from OSM where it is whole (15),
   repaired where it isn't (93's hole, 58's end at Darxon, 11's new end at Ibn Sino-1 since
   26 Nov, 28's start), and built by us on OSM's roads in Wikiroutes' stop order (131, 116, 67,
   115). Out-and-back spurs where a bus can't turn left are cut: on a map they read as mistakes
   (`data/buses/README.md`).

## Consequences

- Refreshing the buses is a script run outside git (`tmp/P1111/buses/build/`), then a check
  against Yandex's map; a relation whose version changed is checked again.
- A route the carrier changes is wrong in the game until someone refreshes it; the carrier's
  Telegram is where changes show first.
- More cities or more routes are more entries in the same file; a route quiz for another city
  needs that city's map card.
