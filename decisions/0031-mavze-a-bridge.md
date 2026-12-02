# 0031 — Mavzes: a bridge to the mahallas, not a level between district and mahalla

- **Date:** 2026-12-02
- **Status:** accepted
- **Deciders:** the owner (asked the question, played the prototype, "LGTM … we should have
  it"); Claude for how

## Context

After P1111 3.3 the owner noticed that in Tashkent people name places by **mavze** (also
kvartal, massiv, daha: "Chilonzor-9", "Yunusobod-4", "Qoraqamish-2/1", "Sergeli-7"), not by the
mahalla ("Qatortol"). The question: put mavzes between district and mahalla, or not?

What was found (2026-12-02):

- **The law doesn't count it.** Mavze and daha are not administrative units (shaharcha, qishloq
  and ovul are; the mahalla is self-government). But the mavze is part of real addresses:
  "Chilonzor-9 mavzesi, 13A" works like a street name.
- **Our mahalla names hide the places people know.** Qoraqamish, Sergeli-8, Yunusobod-9 or the
  numbered kvartals are not mahalla names.
- **Only the Soviet-built parts have mavzes** (Chilonzor, Yunusobod, Sergeli, Qoraqamish,
  Qorasuv, Tuzel, Aviasozlar, Qo‘yliq, the centre's C-kvartals). In the old city the mahalla's
  name *is* the place name; Qibray has villages instead.
- **There are no mavze borders anywhere official**, and OpenStreetMap draws only 8. But its house
  addresses carry the mavze names (`addr:place`, e.g. "Chilonzor 9 kvartal"). Laid over the
  SOATO mahallas: **91 mavzes holding 149 mahallas, and no mahalla split between two mavzes.**
  A mavze is 1–3 whole mahallas (Chilonzor-9 = Qatortol + Cho‘ponota). So a mavze's shape is
  its mahallas joined, nothing drawn by hand.
- About a quarter of the city's mahallas lie in a mavze; some mavzes are missing because their
  houses have no address in OpenStreetMap yet (Chilonzor-4).

The owner played a prototype (three ways: the groups on the map, the mavze as a hint in a
mahalla quiz, "where is this mavze?") and approved it.

## Options

1. **A level** (district → mavze → mahalla). Empty in half the city, one more tap everywhere,
   and the mavze isn't official.
2. **A bridge**: the mavze name appears next to the mahalla's (a hint while learning, the tap
   bubble), and districts with mavzes get a small mavze quiz.
3. Nothing.

## Decision

**Option 2.** The mavze is a known name that leads to an unknown one; it never sits between
district and mahalla.

- **Data:** `shafaq-tools mavzes` reads the mavze names from OpenStreetMap's house addresses in
  the local OSM file and links each mahalla to the mavze most of its addressed houses name
  (≥ 6 houses, ≥ 60 %): 96 mavzes and 154 mahallas on 2026-12-02, ten districts with a quiz
  (Chilonzor's kvartals 11–31 lie in Uchtepa, so Uchtepa's quiz is "Chilonzor-…"). Names as people say them: "Sergeli-7" (addresses say "Sirg‘ali"); the
  centre's kvartals as addresses write them, "Minor (C-6)". The names fall under the game's
  "Place names: © OpenStreetMap" credit.
- **The bridge:** a mahalla quiz item's `hint` is its mavze ("Chilonzor-9"); a mavze's hint is
  its mahallas. The question pill shows the hint as a small second line **in O‘rganish only,
  never in Sinov**: you learn with the bridge and test yourself without it. The tap bubble on
  O‘rganish shows it too.
- **The mavze quiz:** a district with 3 or more mavzes gets a card `mavzes-<district>` next to
  its mahallas, behind the switch "Mahallalar | Mavzelar" (Qibray keeps "Qibray | Salar"). It
  plays on `/v1/places/{district}/mavzes`, drawn in the mahalla drawing's frame.
- **One plain map stays** (decision 0029): no tinted groups or extra labels, unlike the
  prototype.
- **KADASTR:** a mavze's shape is its mahallas, so everything mavze comes out with the mahallas
  (decision 0023): `mavzes` and its links, `learned` `mavze-%`, `learn_bests` `mavzes-%`.

## Consequences

- When OpenStreetMap's addresses grow, a re-run of `shafaq-tools mavzes` finds more mavzes.
- Mavzes outside Tashkent (Chirchiq's, Navoiy's mikrorayons) wait, like mahallas outside it.
