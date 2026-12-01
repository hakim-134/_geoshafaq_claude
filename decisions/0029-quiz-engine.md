# 0029 — O‘rganish: the game runs a quiz, the server owns what quizzes are and what you know; a place known once is known everywhere

- **Date:** 2026-11-25
- **Status:** accepted
- **Deciders:** the owner (P1111 3.1–3.2: StudyGe's "find it on the map", Squiz's "name it",
  O‘rganish and Sinov, levels that grow, progress kept with the account and coloured in); Claude
  for how

## Context

P1111 3.1 asks for one engine for every quiz to come (Uzbekistan now; mahallas, the world, buses
and races with friends later), and 3.2 puts Uzbekistan's regions and districts on it. A reasonable
person could have built it several ways.

## Options, and the decision

1. **Who runs a session:** the server, question by question (every tap a round trip), or **the
   game**. Chosen: the game. Solo learning has nothing at stake (no Barg, no rating), and the next
   question must come in under a second on a slow phone. The server owns **what the quizzes are**
   (`GET /v1/learn`, `GET /v1/learn/{quiz}`: the places, easy first, the ladder) so that 3.6 can
   race friends on the same questions judged by the server, and **what the player knows**
   (`POST /v1/learn/{quiz}/answers`, sent as each answer is given; the session never waits).
2. **What "known" is:** per quiz, or **per place**. Chosen: per place. Jondor answered right in
   Buxoro's quiz is known in "Barcha tumanlar" too, and the map shows one truth. A place is known
   while its streak is at least 1: a right answer adds one, a wrong one sets it to 0. Guests have
   progress too, and it moves with them when they sign in (merge: counts added, the later streak
   kept, the better test kept).
3. **The quizzes of Uzbekistan:** `uz-regions` (the country's 14 parts: 13 regions and Tashkent
   city), one per part (`uz-buxoro-viloyati`, `uz-toshkent`: its districts and towns, the part's
   own drawing), and `uz-districts` (all 203 in two steps: the part on the country's map, then the
   district inside it). 16 in all. The shapes are the drawings the game already has
   (`/v1/places/{slug}/map`); no new geometry.
4. **Easy first, and levels:** by fame (panoramas), or **by size, biggest first** (a big shape is
   easy to find, and size doesn't drift as panoramas are added). In "Barcha tumanlar" the parts take
   turns (each part's biggest, then each part's second …), so the first levels visit many regions.
   A level is the first N places: 5, 10, 20, 50, 100 where smaller than the quiz, then all. The card
   opens on the first level with a place not yet known, and any level can be chosen. Jondor is the
   45th of 203, in the level of 50. The level is one line, "2-bosqich · 10 ta", stepped with ‹ ›
   (a row of bare numbers read as a form to the taste review).
5. **Sinov's score:** points with a speed bonus, or **the number right, and the time**. Chosen:
   right answers and the time, as the owner said for races (*"we will give them points, and we will
   also calculate the time"*). The best per level size is kept; "Yangi rekord" only when it is beaten.
6. **What gold means in a quiz:** what the player knows, or **only what was answered right in this
   session**. Chosen: this session's. Known places gold from the start (or the session's places
   drawn apart from the rest) give the answer away: the unknown are asked first, and step two's
   district was the only one drawn differently (the taste review). So the map starts milk and
   fills as the player goes (StudyGe's clear map); in Sinov nothing turns gold. What the player
   knows shows on the tab and on the end screen.
7. **One map for the whole game** (the owner, 2026-12-01: *"two maps … this is inconsistency … I
   like the one in /learn: simple, everything as is"*): O‘rganish's map was first built beside the
   home's picker; it now replaces it on O‘yin and Do‘stlar too, and the picker's extras (hatching,
   italics, stars, rings) are gone. A tap goes into a place with places inside; a tap on a district
   selects it. Small places are drawn as they are, never ringed. Tashkent city is reached through
   Toshkent viloyati (a tap on the city on the country's map goes into the region), and its corner
   square goes back to the region. In a quiz a double tap answers.
8. **The Mirzo Ulug‘bek / Yashnobod line** (found in 0.2): redrawn from the cadastre's mahallas by
   `shafaq-tools border` (`KADASTR:`, decision 0023): ground a mahalla covers goes to that
   mahalla's district, the rest keeps OpenStreetMap's line. 38.7 / 78.3 km² became 56.6 / 60.4
   (the city says 59.4 / 58.9; the difference is ground no mahalla covers). `make setup` runs it
   only when `KADASTR_MAHALLAS` names the file; re-running `places`, then `tag`, brings OSM's
   line back.

## Consequences

- Later quizzes (mahallas, the world, buses) are new entries in the server's catalogue with their
  own item ids (`flag:fr`, `bus:67`) and drawings; the engine, the progress and the screens stay.
- A player can cheat their own learning; nothing else is at stake. 3.6 (races) is judged by the
  server.
- Quizzes earn no Barg (P1111 §11).
