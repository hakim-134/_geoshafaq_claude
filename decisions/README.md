# Decision log — Shafaq Geo

Short records of real decisions: cases where a reasonable person would have chosen
differently, and the reasoning would be forgotten in three months.

Format: one file per decision, `NNNN-short-slug.md`, with Date, Status, Deciders,
Context, Options, Decision, Why and Consequences. Never rewrite an accepted one; supersede
it with a new file and mark the old one `superseded by NNNN`.

## Index

- [0001](0001-front-back-split.md) — split UzbGuessr into `geo-shafaq` and `api-geo-shafaq` (accepted)
- [0002](0002-deploy-branches.md) — one branch, `main`, for now (accepted)
- [0003](0003-kb-on-github.md) — the knowledge base lives on GitHub as `hakim-134/_geoshafaq_claude` (accepted)
- [0004](0004-rebuild-from-scratch.md) — rebuild from scratch in the same two repos, v0 kept as a tag (accepted)
- [0005](0005-stack.md) — Go + Postgres/PostGIS + Valkey, SvelteKit + MapLibre (accepted)
- [0006](0006-panorama-providers.md) — several panorama providers behind one interface (superseded by 0008)
- [0007](0007-hosting.md) — Docker Compose on servers in Uzbekistan, a CDN in front (accepted; its local half superseded by 0010)
- [0008](0008-yandex-and-google.md) — panoramas from Yandex and Google only; no open street imagery (accepted)
- [0009](0009-full-access.md) — full access for Claude; the owner tests the product, not the code (accepted)
- [0010](0010-local-docker.md) — the local game: two containers on the shared Postgres and Redis (accepted)
- [0011](0011-server-stack.md) — the server stack: one compose file deployed by hand, no CI; Caddy, Prometheus/Grafana, Loki, GlitchTip, pgBackRest (accepted)
- [0012](0012-yandex-map.md) — Yandex's map for guessing and results, instead of MapLibre on OpenStreetMap (accepted; supersedes the map part of 0005)
- [0013](0013-accounts.md) — accounts: Telegram through the bot's link, merging, moderation by the command line (accepted)
- [0014](0014-taste-review.md) — the taste review (`steve-jobs`) gates every change players see (accepted; the loop capped by 0026)
- [0015](0015-place-map.md) — our own map of borders for choosing a place, Yandex's for playing (accepted)
- [0016](0016-place-map-whole.md) — the place map: whole places, shared borders, no place cut off: few panoramas, an italic name (accepted)
- [0017](0017-difficulty-is-the-place.md) — Qiyinlik is how hard the place is to guess, and nothing else (accepted)
- [0018](0018-challenge-links.md) — challenge links: one try each, the share button becomes the challenge, a card for link previews (accepted)
- [0019](0019-missed-streets.md) — streets I miss: each player's own private map, rewritten at each new game (accepted)
- [0021](0021-barg.md) — Barg: an append-only ledger, earned by learning and winning, never by time; a shop of looks at fixed prices (accepted)
- [0022](0022-four-tabs.md) — the finished game: four tabs round the map of Uzbekistan, place-in-parent for banners, a new look, a health duel; a fixed finish line for November (accepted; supersedes the home of P1028 2.1 and the style of design.md)
- [0023](0023-kadastr-borders.md) — Tashkent's mahalla borders: the cadastre's data from the open SOATO set (585, all twelve old districts; Qibray's 60), without the agency's yes; marked `KADASTR`, the file out of git, removable in one go (accepted)
- [0024](0024-look-chosen-in-a-lab.md) — the new look, Turquoise tile with M PLUS Rounded, chosen by the owner option by option in a look lab; the home's map zooms in place; the name players read is GeoShafaq (accepted on three screens)
- [0025](0025-place-faces.md) — every place wears its face (place-in-parent, `GET /v1/places/{slug}/face`); the road signs and banners go; the room code stays a number plate; the new look is the only look (accepted)
- [0026](0026-codex-and-lean-sessions.md) — save Claude tokens: Codex reviews every task and builds well-defined slices; the taste review is one round plus one re-check; screenshots read by agents; `+w/b&as` only on the owner's word; knowledge in this base, not long chats (accepted)
- [0027](0027-several-places-one-mixed-map.md) — several places in one game are one mixed map (`POST /v1/maps/mix`, `mix-…`): each place in its turn, each round scored by its own place's size; the picker's list always holds one; `/places` goes (accepted)
- [0028](0028-codex-default-subagent.md) — Codex is the default subagent for code, on `gpt-6.2-astra` with the effort by the task (medium / high / xhigh); `AGENTS.md` in both code repos gives it the context; Claude's own final review before every report (accepted; changes 0026 point 1)
- [0029](0029-quiz-engine.md) — O‘rganish: the game runs a quiz, the server owns the quizzes (`/v1/learn`) and what each player knows, per place; levels are the first N places, biggest first; in a quiz gold is only this session's; the Mirzo Ulug‘bek / Yashnobod line redrawn from the mahallas (`KADASTR`) (accepted)
- [0030](0030-mahallas-learn-only.md) — mahallas are for learning only: their own table (`source`, `ref`), not places; on O‘rganish a tap on a district opens its mahallas, drawn exactly over its parent; a quiz per district and Salar's nine as their own; the SOATO credit on the map (accepted)
- [0031](0031-mavze-a-bridge.md) — mavzes (Chilonzor-9, Yunusobod-4) are a bridge to the mahallas, not a level: from OpenStreetMap's house addresses, 91 mavzes of 1–3 whole mahallas; the mavze as a hint while learning (never in Sinov) and in the tap bubble; a mavze quiz per district behind "Mahallalar | Mavzelar"; widened the same day to every name people use between tuman and mahalla (233 mavzes over 397 mahallas, a researched list in `data/mavzes/mavzes.tsv`; Salar one of Qibray's); `KADASTR` (accepted)
- [0032](0032-the-world-up-from-uzbekistan.md) — the world on O‘rganish: up from Uzbekistan on the same map ("Dunyo" in its square; Asia, then the world); the whole world in two steps; countries, flags and capitals for each continent and the world (21 quizzes), flags and capitals asked on the country's shape; tiny countries as 10 px dots, no rings or inset; their own tables, not places (accepted)
- [0033](0033-every-map-zooms-names-by-room.md) — every map of borders zooms (pinch, drag, wheel), only to look closer: a tap still goes in; names appear where they fit, from their own zoom, never in a quiz; a page with a map never scrolls, the map takes the room left; Profil's list scrolls under a fixed map, the old place map goes (accepted)
- [0034](0034-buses-on-tashkents-map.md) — Tashkent's buses on the city's own card ("Tumanlar | Avtobuslar"): asked one way only (the line drawn, pick the number; the nearest routes as wrong choices); district names show in that quiz; after every answer the map goes to the route, names its main stops and waits for "Davom etish"; the data a file in the server (OSM, ODbL), spurs cut (accepted)
- [0035](0035-quiz-races-in-the-room.md) — any quiz with friends: "Do‘stlar bilan" puts the quiz on the player's room; a race at your own pace (3-2-1, the same questions in a fresh order, the others live as rings), judged and timed by the server, right answers then time, the room's podium; the race in its own files, the street game untouched; every race kept question by question (who picked what, +3 on last time, "Poygalar" on Profil, `/race/{id}`); O‘rganish's link carries the card (accepted)
- [0036](0036-own-photo.md) — your own photo: one 256 px JPEG per signed-in player in Postgres (EXIF dropped), `photo` beside `avatar` everywhere a face goes, one `Face` component; the first tile of the face picker, cropped in a sheet; guests keep emojis; report reason `photo`, `shafaq-tools photo-off`/`photo-on` (accepted)
- [0037](0037-queued-tasks-on-branches.md) — queued (schtodo) tasks run on branches, `cldYYYYMMDD_<word>` in all three repos, each made from the one before; a finished task is committed and its branch pushed, never `main`, and the queue goes on; the owner reviews later, his "push" merges a branch into `main` (accepted)
- [0038](0038-the-duel.md) — the duel: a room the host switches to "Duel", two players; 6 000 health, the hit = the difference × the winner's own multiplier (+0.5 per round won), 15 s after the first guess; ends at 0 health, a leave, or round 30; its own screens (health bars, the hit band, "G‘ALABA!"), street screens untouched (accepted)
- [0040](0040-strangers-and-the-rating.md) — strangers and the rating: one `STRANGERS` switch (off live until the Yandex license); a polling queue in the API's memory; a stranger room is a duel nobody hosts; Elo from 1 000, K 32, one table; nothing invented; fair play said honestly, `fair_flags` (accepted)
- [0041](0041-a-face-is-flat.md) — a face is flat: no lip under any face (a photo with a frame showed a gold "moon"), a press shrinks it; keys keep theirs (accepted)
- [0042](0042-modes-and-addresses.md) — modes are chosen, not switched on: O‘yin `Yakka | Duel` over the one green key, the room's `Birga | Duel`; "Shunchaki" (a stranger just for fun) goes, one rated queue; one address scheme: `/game/<id>`, `/room/<code>`, `/duel/<code>`, `?mode=…&place=…` or `&quiz=…&kind=…`, `#lobby` / `#round-<n>` / `#result` (accepted)
- [0043](0043-p1209-the-last-plan.md) — P1111 closed on the owner's "LGTM"; P1209 is the last plan before release: the metro on O‘rganish (four lines, six steps) in two sessions, the wide map as a try on its own branch with a switch, merged only on the owner's word; small things as the owner plays (accepted)
- [0044](0044-the-metro.md) — Tashkent's metro: a data file from OSM, names as the signs and Yandex spell them (Sergeli, Mingo‘rik), the Circle line purple (Yandex, OSM), Chinor–Qipchoq a fifth meeting (a paid passage); each step a quiz of its own with its own progress; one card, the steps with their own ‹ › on the title row, the levels as on every card, opening on the first step not passed; no district names on the metro's map; not raced until 1.3 (accepted)
- [0045](0045-the-wide-map-try.md) — the wide map, a try on its own branch: Sozlamalar "Xarita: Odatiy | Keng"; in Keng the land runs to the screen's edges once zoomed, the page lies on it as objects on a table (solid tiles, no glows), at rest pixel-identical; on a phone the panel under the map keeps only its main row while zoomed by hand (names at 6×: 5 → 11); faster than Odatiy under a slowed CPU (a try)
- [0046](0046-v1-0.md) — v1.0: `main` as pushed on 2026-12-10, the finished game plus Tashkent's metro and the owner's review fixes, tagged `v1.0` in both code repos; the wide map (Keng) not in it, still a try on its branch; next is release (accepted)
