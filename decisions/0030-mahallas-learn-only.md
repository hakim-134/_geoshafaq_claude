# 0030 — Mahallas are for learning only: their own table, not places; a tap on a district opens them only on O‘rganish; Salar is its own quiz

- **Date:** 2026-12-01
- **Status:** accepted
- **Deciders:** the owner (P1111 3.3: Tashkent's twelve old districts and Qibray, "my home:
  Salar"; the borders from the open SOATO set, decision 0023); Claude for how

## Context

P1111 3.3 puts Tashkent's and Qibray's 645 mahallas on O‘rganish, "drawn and learned the same way
as regions and districts, one level deeper". The borders are the cadastre's (decision 0023): if
anyone objects, everything built on them must come out in one go. A reasonable person could have
made mahallas a fourth level of the game's places, playable like a district.

## Decision

1. **Their own table, `mahallas`, not `places`.** Each row says its `source` (`soato`) and the
   source's own id (`ref`); a mahalla's id in quizzes and faces is `mahalla-<ref>`, stable across
   re-imports. As places they would spread into panoramas' place lists, maps, games, history and
   the picker, and "take it all out" would become a hunt. Loaded from the gitignored file by
   `shafaq-tools mahallas` (and `make setup` when `KADASTR_MAHALLAS` is set); the API is
   restarted after an import.
2. **Learning only.** Nobody plays street rounds in one mahalla (too few panoramas, a size too
   small to score), and P1111 doesn't ask for it. So on O‘yin and Do‘stlar a tap on a district
   still picks it; **on O‘rganish a tap on a district that has mahallas opens it**, the same rule
   as everywhere ("a tap goes into a place with places inside"). Yangi Toshkent has none: its tap
   bubble says "mahallalari tez orada".
3. **One drawing per district, laid exactly over its parent.** `GET /v1/places/{district}/mahallas`
   draws the district's mahallas in their own frame and says where that frame lies in the parent's
   drawing (`at`), so the faint neighbours, the district's own ground with no mahalla (the airport,
   Qibray's mountains) and the mahallas line up. A mahalla's face is the same drawing with it
   filled (`/v1/places/mahalla-<ref>/face`).
4. **A quiz per district, biggest first, and Salar's nine as its own quiz** (Salar's own quiz
   was replaced on 2026-12-03 by Qibray's mavzes, decision 0031: Salar is one of them). Biggest first would
   put Salar's mahallas (0.7–4 km²) in Qibray's last levels, and the owner's done line is
   learning *"the mahallas round Salar"*. So Qibray's card has a switch, "Qibray" (60) |
   "Salar" (9); Salar's quiz plays on Qibray's map, framed on its nine. Every mahalla quiz rests
   its map on all its places (never on the level's, which would show where the answers are).
5. **The names** are the city's Latin spelling with "mahallasi" (ru "махалля …" in the set's
   Cyrillic, en "… mahalla"); the map drops the word where a name fits. **The credit** is a small
   link on the map wherever mahallas are drawn: "Mahalla chegaralari: SOATO ochiq to‘plami
   (CC BY 4.0)".

## Consequences

- To take it all out (decision 0023): delete `mahallas` where `source = 'soato'`, `learned` where
  `item LIKE 'mahalla-%'`, `learn_bests` where `quiz LIKE 'mahallas-%'`, the file, and every line
  `grep -rn KADASTR` finds; restart the API. Since 2026-12-02 the mavzes go too (decision 0031): `mavze_mahallas`,
  `mavzes`, `learned` `mavze-%`, `learn_bests` `mavzes-%`. O‘rganish then stops at districts again.
- Playing in a mahalla, and "every mahalla of Tashkent in two steps", wait (P1111 §11) until the
  owner asks.
