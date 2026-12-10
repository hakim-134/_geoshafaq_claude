# 0044 — Tashkent's metro: its names, its colours, one card with one ladder, each step its own progress

- **Date:** 2026-12-09
- **Status:** accepted
- **Deciders:** the owner (P1209: the metro on its real map, the quizzes in their words, "don't
  overcomplicate it"; [decision 0043](0043-p1209-the-last-plan.md)); Claude for how

## Context

P1209 1.1 and 1.2 put Tashkent's metro on O‘rganish, built as the buses were
([decision 0034](0034-buses-on-tashkents-map.md)). Sources disagreed on names and on the Circle
line's colour, Chinor–Qipchoq was an open question, and the card's ‹ › already meant something.

## Decisions

1. **The data is a file in the server, as the buses'**: `api-geo-shafaq/data/metro/metro.json`
   (OSM's four route relations, chained whole; the names ours), drawn by
   `GET /v1/places/toshkent/metro` in the city map's frame. Its README says where each part came
   from, every choice below, and how it was checked over Yandex's map.
2. **Names as the signs and Yandex's map spell them**, Russian as Yandex's map gives it (the names
   Russian speakers use: Пушкинская, Дружба народов, Национальный парк …). Where sources
   disagreed: **Sergeli**, not Sirg‘ali (the 2023 naming decision, Yandex's label, the newest
   scheme); **Mingo‘rik** in one word (Yandex's label on its line, Uzbek spelling), not Ming O‘rik;
   each word capitalised as on the signs (Mustaqillik Maydoni, Xalqlar Do‘stligi).
3. **The Circle line is purple**, as Yandex's map draws it and OSM tags it. The one other scheme
   found (an information portal's, January 2026) draws it amber, which is also the game's gold for
   "known"; no operator's scheme was found. Changed in the data if the operator's says otherwise.
4. **Chinor–Qipchoq is a fifth meeting.** A passage joins them since 2024, direct since Chinor's
   2026 rebuild; the change is paid, unlike the other four, but it is where a rider goes from the
   Chilonzor line to the Circle line, and that is what the step teaches.
5. **Each metro step is a quiz of its own, with its own item ids** (`metroline-<x>`, `metro-<x>`,
   `metroname-<x>`), so each keeps its own progress: knowing which line Bodomzor is on is not
   knowing where its dot is. A step is passed when all 50 are known in it.
6. **One card; the steps have their own arrows.** The title row reads "‹ Qaysi liniya? ›", a dot
   per step under it (gold when passed); the level row's ‹ › steps only that step's 5, 10, 20, 50,
   as on every other card. Built first as one ladder (each step's levels, then the next step's):
   the taste review found "Bekatni top" four taps away and "Bu qaysi bekat?" eight, so the steps
   got their own arrows the same day. The card opens on the first step not yet passed, at its
   first unpassed level; the link carries the step and the level
   (`?quiz=metro-names-toshkent&size=10`). Session 2 adds steps 3, 4, 5 to the same arrows.
7. **Step 1 names the station** ("Bodomzor qaysi liniyada?"), with its dot lit on grey lines: the
   rider's own question, and it ties the name to the line.
8. **Not raced until 1.3.** The metro card has no "Do‘stlar bilan" and the server refuses metro
   quizzes for a room, until session 2 makes every step raceable with the server judging.
9. **No district names on the metro's map**, browsing or in a quiz: every word on it belongs to a
   station (the review: "Shayxontohur" under Paxtakor read as a station). Unlike the buses, whose
   district names say where a line goes.
10. **The quiz order** (the ladder's first 5, 10, 20): the stations most people know first, the
   first three lines taking turns at the start, the Circle line last.

Session 2 (P1209 1.3, 2026-12-09):

11. **Steps 3, 4 and 5 are quizzes of their own**, like steps 1, 2 and 6: `metro-meetings` (10:
    each meeting as "two lines, where do they meet?" and "X joins which station?"),
    `metro-neighbours` (50, a station each), `metro-order` (16: stretches of five per line, then
    each whole line). Kesishmalar's ladder asks each meeting once, the two ways taking turns, then
    each the other way, so a level of 5 is five meetings; **a meeting's two questions never come
    one after the other**, in learning (the client's queue) or a race (the server's order, by the
    item's hidden group).
12. **One judge on the server for every metro step** (`learn.Right`): a question's target says
    how it is judged: `a|b` either, `+` the same set, `>` in order from either end. A question of
    several taps is right only when every tap is. The server forces each step's kind and clock
    (10, 15, 15, 20, 60, 10 s for steps 1–6), so every step can be raced from a link.
13. **Tartib gives the first dot**, named, and asks for the rest in order from it ("Olmazordan
    keyingilarini tartib bilan bosing"): with five empty dots and five names nothing said where to
    start. While learning, a wrong name only shakes and the line still fills (the question counts
    as missed and comes again); in a test or a race a wrong name ends the question.
14. **Kesishmalar's "X joins which station?" doesn't light X** while asking: its pair is the dot
    beside it, so a lit X gave the answer away.
15. **A station's name sits at its own dot** (`placeStationNames`): never as near another named
    dot, beside it on its row, or over it; a long name goes on two lines; one that can't be placed
    safely is left out rather than misplaced. Every frame keeps its dots out from under the pill,
    the racers' faces and the keys. A race's reveal names its stations as soon as the map stops
    and lasts 2.2 s (1.5 s left no time to read them). Qo‘shnilar shows a ring per neighbour,
    filled with a ✓ as each is found.
16. **After the taste review** (the full round, 2026-12-10): one rule for gold on every step's
    card and result (`metroKnown`): a known item turns its stations gold (a station, a meeting's
    two, a stretch's or a whole line's), and a meeting with both ends gold is a gold capsule. Tartib
    after a wrong name answers ✗, the wrong station red. Tartib draws only its own line's dots (the
    other lines grey tracks), and a whole line is framed as wide as the screen allows, so all its
    names fit (Chilonzor 17 of 17). Qo‘shnilar's question is framed as its answer (the station and
    two each side), so the asked name has room at its dot (until 17: now the whole city).
17. **After the owner's review** (2026-12-10, [reviews/20261210-p1209.md](../reviews/20261210-p1209.md)):
    the metro's map at rest is **the whole city**, as Tumanlar and Avtobuslar frame it, on the card,
    in every step and in a race (it framed the network, ~90% of the city, and would not zoom out);
    a question or an answer still frames its stations closer. **Qaysi liniya?'s keys are plain**,
    a short bar of the line's colour before each name (painted keys read as decoration, not a
    quiz). **Qo‘shnilar is asked by name**: the station lit and named, no other dot while asking,
    six name keys (the neighbours and lookalikes, the same six for both racers, shuffled); a race
    asks it as `name`, and the judge is unchanged (`+`, the set). Point 15's rings stay.
    **A meeting's twin is never a key** (Bu qaysi bekat?, Qo‘shnilar): at the city's scale the
    two are one dot; Qo‘shnilar offers the twin's own neighbours instead.

## Consequences

- A station that opens is a new entry in `names.py` and `order`, a re-run of the scripts in
  `tmp/P1209/metro/build/`, and a check over Yandex's map.
- If players ask for Sirg‘ali or Ming O‘rik, it is one line in the data.
