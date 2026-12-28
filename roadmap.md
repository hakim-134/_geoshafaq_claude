# What's next

Only what the owner has said. Remove a line when it's done. **v1.0 is out** (2026-12-10,
[decision 0046](decisions/0046-v1-0.md)): P1209's metro and the review's fixes in `main`, tagged
`v1.0`; **next is release** ([before-launch.md](product/before-launch.md)). P1209's wide map waits
for the owner's word. The full plan behind them is [PLAN.md](product/PLAN.md).

_Last checked: 2026-12-10 (v1.0: P1209's metro and the owner's review fixes pushed and tagged, decision 0046; P1209 session 3: the wide map, a try, decision 0045; P1209 session 2: the metro's steps 3, 4, 5 and races, decision 0044 11–14; P1209 session 1: Tashkent's metro on O‘rganish, its data checked over Yandex's map, steps 1, 2 and 6, decision 0044; P1111 closed on the owner's "LGTM" after a check of the code; P1209 written: the metro and a try of the wide map, decision 0043; review 1208 tasks 2 and 3 in `main`; task 3, feel: the duel's end table reads like GeoGuessr's, the 5K moment is Shafaq, the owner's pick of three; review 1208 task 2, modes and addresses: O‘yin Yakka | Duel, the room's Birga | Duel, "Shunchaki" gone, `/duel/<code>` and addresses that say what and where, decision 0042; review 1208 task 1, small fixes: faces flat, Poygalarim, how close, hover draws the border, decision 0041; review 2026-12-08 queued, the knowledge base in folders; P1111 session 15: finished, the whole game reviewed and cleaned; P1111 session 14: strangers, the rating, fair play, decision 0040; P1111 session 13: the duel, two friends until one's health is gone, decision 0038; queued tasks on branches, decision 0037; P1111 session 12: your own photo as your face everywhere, Profil checked as the one place, decision 0036; P1111 session 11: any quiz with friends, a race in the room, judged and timed by the server, decision 0035; O‘rganish's link carries the card; P1111 session 10: Tashkent's 23 buses on O‘rganish, each line checked against Yandex's map, decision 0034; every map zooms, names where they fit, map pages don't scroll, decision 0033; P1111 session 9: the world on O‘rganish, up from Uzbekistan, countries, flags and capitals, decision 0032; every mavze of Tashkent and Qibray, a researched list; mavzes as a bridge to the mahallas, decision 0031; P1111 session 8: Tashkent's and Qibray's mahallas on O‘rganish, Salar's nine, decision 0030; P1111 session 7: O‘rganish, the quiz engine, Uzbekistan's regions and districts, the Mirzo Ulug‘bek / Yashnobod line; P1111 session 6: the compass to north, guests rename any time, the 5 000 moment, back to start at the top right; P1111 session 5: the four tabs, the Do‘stlar tab as the room's lobby round the map; P1111 session 4: the map picker, several places in one game, `/places` gone, decision 0027; P1111 session 3: the look on every screen, every place's face, banners and road signs gone; Tashkent's and Qibray's mahalla borders settled and cleaned for session 8, decision 0023; P1111 session 2: the owner's pick from the look lab built on three screens, GeoShafaq; P1111 session 1: the model games played, the data for mahallas, buses and the world checked, this knowledge base brought up to date; PLAN 9.2–9.4, Barg and the shop; PLAN 8.5, streets I miss; P1028 4.3, my map; PLAN 8.3 and 3.5, challenge links; P1028 3.3, the crowd circle; sessions 7 and 8, the place map checked against its prompt; P1028 3.1–3.2, the badge and its panorama; P1028 2.4, the small fixes: Stage 2 done; the place map of Uzbekistan, P1028 4.1–4.2, and guests named "Ukki 42", ahead of their sessions; P1028 sessions 1–4 finished as asked, the taste review's last word "Ship it": the hint's cost over the score, the lobby's one line, new streets on "Yana o‘ynash"; rooms go on by themselves, a hint's cost shown; the home with one Play button; the taste review and the playtest; Phase 5 built: live rooms that survive a deploy; Phase 4 built: places, settings, compasses; Phase 3 built: accounts, profiles, the new home; Phase 2 done; Phase 1 built: the server stack waits only for a server, see [deploy.md](work/deploy.md#a-v1-the-server-stack))._

## Now

- **First thing when the owner is back on this project: keep or drop the wide map (Keng)** (the
  owner, 2026-12-28): *"last commit/feature that we tried to make it more futuristic and I think
  that made it glitchy, I saw it once; when I find time for this project, first thing I want to do
  is review that and decide should we keep/drop it"*. Read as the wide-map try
  ([decision 0045](decisions/0045-the-wide-map-try.md)), the last thing built: branch
  `cld20261209_wide` in `geo-shafaq`, not in `main` or v1.0. The glitch was seen once, and where is
  not noted: ask, then try to repeat it. To compare: http://10.42.0.1:8130 runs the branch,
  Sozlamalar → "Xarita: Odatiy | Keng". If the glitch shows in Odatiy too, it isn't the wide map's.
  Keep: merge, the switch goes. Drop: delete the branch, rebuild :8130 from `main`.
- **Review 2026-12-08** (2026-12-08): the owner played sessions 12–15 and said "push" (all in `main`);
  their feedback is three tasks, queued in [schtodo.md](schtodo.md) Next, run when the owner
  schedules them: small fixes, modes and addresses, feel ([reviews/20261208-p1111-sess12_15.md](reviews/20261208-p1111-sess12_15.md)).
  **Task 1 (small fixes) is done** and in `main` (2026-12-08): no lip under any face, a press shrinks it ([decision 0041](decisions/0041-a-face-is-flat.md));
  Profil's "Poygalarim" row to `/races`; a learned street says how close; a mouse over a place
  on any map draws its border.
  **Task 2 (modes and addresses) is done** and in `main` (2026-12-09,
  [decision 0042](decisions/0042-modes-and-addresses.md)). **Task 3 (feel) is done** and in `main`:
  the duel's end table (each player's score, the hit under the one who took it) and the 5K moment,
  Shafaq, the owner's pick of three.
- **P1209 is the order** (2026-12-09, [decision 0043](decisions/0043-p1209-the-last-plan.md)), the
  last plan before release, in three sessions ([P1209-prompts.md](plans/P1209-prompts.md)):
  1. the metro's data, "Metro" on Tashkent's card, steps 1, 2, 6; 2. the metro's own steps and
  races; 3. the wide map, tried on its own branch with a switch, merged only on the owner's word.
  Tashkent's metro has **four** lines (the Circle line too), 50 stations, 5 meetings
  ([research/P1209-metro.md](research/P1209-metro.md)). **Session 1 built** (2026-12-09, branch
  `cld20261209_metro`, [decision 0044](decisions/0044-the-metro.md)): the data from OSM, every station
  within ~30 m of Yandex's (Sergeli, Mingo‘rik; the Circle line purple; Chinor–Qipchoq the fifth
  meeting, a paid passage); "Metro" on Tashkent's card, the map, steps 1, 2 and 6 on the title row's
  own arrows. **Session 2 built** (2026-12-09, branch `cld20261209_races`, from session 1's):
  Kesishmalar, Qo‘shnilar, Tartib (the first dot given; while learning a wrong name only shakes),
  and every metro step raced with friends, the server judging; its full taste review and fix round
  after. **Session 3 built** (2026-12-10, branch `cld20261209_wide`, a try, [decision 0045](decisions/0045-the-wide-map-try.md)):
  Sozlamalar "Xarita: Odatiy | Keng"; zoomed in Keng the land runs to the screen's edges round the
  page as objects on a table, and on a phone the panel keeps only its main row while zoomed (names
  at 6×: 5 → 11). Waits for the owner:
  keep it (merged, the switch goes) or not (the branch deleted).
  **The owner's review** (2026-12-10, [reviews/20261210-p1209.md](reviews/20261210-p1209.md)):
  four fixes on `cld20261209_races` (the metro on the whole city, plain line keys with a colour
  bar, Qo‘shnilar by name, a card keeping the camera when its quiz changes), merged into the wide
  branch; all wait for "push".
- **P1111 is closed** (2026-12-09, the owner's "Basically, LGTM", after a check of the code: every
  task ticked, all in `main`, type check and tests clean).
- **P1111 was the order** (2026-11-11, [decision 0022](decisions/0022-four-tabs.md)): the game
  finished in November as four tabs round the map of Uzbekistan (O‘yin, Do‘stlar, O‘rganish,
  Profil), in 15 sessions, one prompt each ([P1111-prompts.md](plans/P1111-prompts.md)). All 15
  sessions are built and in `main` (2026-12-08). The rest of this list is what was built, P1111 first.
- **P1111 session 1 is done** (2026-11-12, tasks 0.1–0.4; nothing players see changed). All
  three model games were really played: Squiz, then StudyGe and GeoGuessr in the owner's
  Chrome once he had signed in (a full StudyGe round; GeoGuessr's daily challenge and a whole
  duel). Four findings in [research/](research/):
  - **The models** ([references](research/P1111-references.md)): what we take from StudyGe (the
    map is the whole screen, tap then confirm, a wrong tap names what you tapped and shows the
    right one), from Squiz (choices that start at two and grow), from GeoGuessr (the bold
    lettering, the duel's numbers, the 5 000 moment), and what we leave.
  - **Mahallas** ([finding](research/P1111-mahallas.md)): not possible now. The Kadastr agency
    has 426 of Tashkent's 585 with borders, three districts whole, but no licence;
    OpenStreetMap is half done. **Settled 2026-11-20:** an open set that republishes the
    cadastre's data (pdlpad/SOATO, CC BY 4.0), cleaned to the city's 585, all twelve old
    districts whole, and Qibray's 60 (the owner's Salar); marked `KADASTR` so it can be taken
    out ([decision 0023](decisions/0023-kadastr-borders.md)). Built in session 8.
  - **Buses** ([finding](research/P1111-buses.md)): OpenStreetMap has routes 1–60 well, almost
    nothing above. 23 proposed; 131, 116, 67 and 115 must be built by us. **Approved by the
    owner as it is, 2026-11-12.**
  - **The world** ([finding](research/P1111-world.md)): nothing blocks it. 195 countries on the
    UN's list and map, flags, capitals, three languages; 31 Uzbek names for the owner's eye.
  - Found on the way: **the game's border between Mirzo Ulug‘bek and Yashnobod is an old one**
    (redrawn in session 7).
- **P1111 session 2** (2026-11-12, the first half of 1.1): the first new look, "Lojuvard"
  (lapis), on the home, a round and a round's result ([P1111 1.1, "Shown"](plans/P1111.md#-11-the-new-look)).
- **The owner's answer to that look (2026-11-13): potential, but not yet.** A rounder font,
  softer colours with the old milk warmth, the home's map zooming in place with a "choose this
  place" button, and the name is **GeoShafaq**
  ([his words](plans/P1111-owner-words.md#11-after-seeing-the-first-new-look-2026-11-13)).
- **His pick from the look lab is built** (2026-11-19, [decision 0024](decisions/0024-look-chosen-in-a-lab.md)):
  Turquoise tile, M PLUS Rounded leaning 8°, on the home, a round and a round's result; the
  home's map zooms in place with "Shu joyni tanlash"; the name is GeoShafaq everywhere players
  read it. Before and after: `~/131/github.com/hakim-134/tmp/ba/261112-1106-new-look/before-after.html`.
  The lab still runs at `http://localhost:8133` (`shafaq-lab`, [local.md §1](work/local.md#1-what-runs)).
- **The look is on every screen; every place wears its face** (2026-11-20, P1111 session 3,
  1.1 and 1.2, [decision 0025](decisions/0025-place-faces.md)): the owner's yes to the look was
  sending session 3. No screen is left in the old style, phone and laptop, light and dark; the
  road signs and banners are gone (the API's `banner` too); a place is shown by its
  place-in-parent picture wherever it is named; the Telegram card and the app's icon are in the
  look; design.md is rewritten. Before and after:
  `~/131/github.com/hakim-134/tmp/ba/261120-1401-look-everywhere/before-after.html`.
- **The map picker; several places in one game** (2026-11-23, P1111 session 4, task 1.3,
  [decision 0027](decisions/0027-several-places-one-mixed-map.md)): the home's map goes in
  (region or Tashkent, then a district or town) and up (the square at the top left); "Tanlash"
  adds the place on screen to the list over the map; each pick has its own colour on the map
  and on its face. A new player's first pick replaces the default Toshkent. The green
  "O‘YNASH" plays the place on screen if it isn't picked, else the list, and says which on a
  second line. Several places are one mixed map (`POST /v1/maps/mix`): each place in its turn,
  each round scored by its own place's size; rooms and challenges play it as any map.
  `/places` is gone; its old links open the home's map there. Left: history's look for a mix
  (a joined name for now; a room shows each place's face); more than eight picks.
- **The four tabs** (2026-11-23, P1111 session 5, tasks 1.4 and 2.1): O‘yin, Do‘stlar,
  O‘rganish, Profil at the bottom of a phone, at the left of a laptop, hidden in a game. The
  Do‘stlar tab is your room's lobby round the same map: the host picks the places, the friends
  see them, invite, "Kodim bor", "Boshlash". The old home's friends buttons are gone.
- **The small fixes** (2026-11-24, P1111 session 6, tasks 2.2–2.4; the taste review's last
  word "Ship it"): a tap on the compass turns the view to north, the tilt kept; rooms' rules say
  only "Kompas: Bor / Yo‘q"; back to the round's start is at the top right beside pause, quiet
  (the owner's ask that day); a guest renames in the lobby, after
  their guess, on a result and on the podium, and the room sees it at once; the 5 000 moment on
  the map's badge (the scorer's coin on everyone else's phone), its round gold with 🏁 in the
  list and the shared squares; a mixed game's guess map framed on the picked places, outlined
  in their colours. To feel on a phone: the 5 000's motion, chime and buzz.
- **O‘rganish: the quiz engine; Uzbekistan's regions and districts** (2026-11-25, P1111 session 7,
  tasks 3.1 and 3.2, [decision 0029](decisions/0029-quiz-engine.md)): the O‘rganish tab is the map
  of Uzbekistan with what you know in gold; a tap goes into a region; one card plays its quiz.
  "Viloyatlar", each region's districts ("Toshkent tumanlari"), and "Barcha tumanlar" in two steps
  (the region, then the district). Find it on the map (tap, "Tasdiqlash") or name it (2, 4, then 6
  names); O‘rganish (no clock, a miss shown and asked again) or Sinov (right answers and time, the
  best kept); levels 5, 10, … all. Progress with the account, guests too. The Mirzo Ulug‘bek /
  Yashnobod line is redrawn from the cadastre's mahallas (`KADASTR`). To feel on a phone: tapping
  the small Fergana-valley regions. Left small: the zoom on small shapes could be framed tighter;
  two towns' rings overlap by Buxoro city; on a phone few district names fit (none in Russian), a
  tap shows each.
- **The world** (2026-12-03, P1111 session 9, task 3.4, [decision 0032](decisions/0032-the-world-up-from-uzbekistan.md)):
  on O‘rganish Uzbekistan's square, "Osiyo", goes up to Asia, and Asia's, "Dunyo", to the six
  continents, on the same map; a tap on a continent goes in, on Uzbekistan goes home. Countries, flags and capitals
  for each continent and the whole world (in two steps: the continent, then the country), 21
  quizzes on the same engine; tiny countries as dots. **Waits for the owner:** the 31 names to
  check by eye ([research/P1111-world.md](research/P1111-world.md#uzbek-names)).
- **Tashkent's buses** (2026-12-04, P1111 session 10, task 3.5,
  [decision 0034](decisions/0034-buses-on-tashkents-map.md)): O‘rganish → Toshkent viloyati →
  Toshkent → "Avtobuslar": the owner's 23 routes on the city's map, the known ones gold. A route is
  drawn, "Bu qaysi avtobus?", pick its number; after every answer the map goes to the route and
  names its main stops, "Davom etish". 131, 116, 67 and 115 built by us on OpenStreetMap's roads;
  every line laid over Yandex's map on 2026-12-04, all 23 the same. **To try on a phone:** the
  buses in O‘rganish, then a Sinov.
- **Any quiz, with friends** (2026-12-07, P1111 session 11, task 3.6,
  [decision 0035](decisions/0035-quiz-races-in-the-room.md)): "Do‘stlar bilan" on every quiz card
  opens the Do‘stlar tab with the quiz in the room (your friends stay if you host it); the host
  sets the level and find or name; "BOSHLASH" starts a race: 3-2-1, the same questions for
  everyone, each at their own pace, the others' faces filling as they answer; the server judges
  and times it; right answers, then time; the room's podium and "YANA O‘YNASH". The street game is
  as it was. **To try with a friend on two phones:** O‘rganish → Osiyo → "Bayroqlar" → "Do‘stlar
  bilan", send the link, race. And O‘rganish's link now carries the card's switch, find or name
  and level, so a shared link opens the same card (the owner's ask the same day). **After playing
  it, the owner asked for the race's history** (the same day): every race is kept question by
  question; under the podium each question with everyone's ✓ or ✗, a tap shows its map and
  "Ali → Latviya"; "+1" and "−2 s" on last time; "Poygalar" on Profil and `/race/{id}` to send to the group;
  "Xatolarimni o‘rganish".
- **Your own photo** (2026-12-07, P1111 session 12, tasks 4.1–4.2, a schtodo run on Opus while the
  owner was away, [decision 0036](decisions/0036-own-photo.md)): a signed-in player's face can be
  their photo: "Ism va belgi" → the camera tile → pick, move and pinch it in a round window →
  "Tayyor". It shows at once wherever a face does (Profil, the tab bar, lobbies, tables, a round's
  map pins, podiums, boards), inside the frame they wear. One 256 px JPEG per player in Postgres,
  EXIF and GPS dropped. Guests keep emojis (their camera tile asks them to sign in); an emoji
  chosen and saved removes the photo, said first. "Odobsiz rasm" on the report sheet;
  `shafaq-tools photo-off` / `photo-on`. Profil already held the rest of 4.1. Open: a taken-down
  photo stays in a room that is already open until it ends. On the branch `cld20261207_photo`,
  pushed; reviewed and merged into `main` on 2026-12-08 ([decision 0037](decisions/0037-queued-tasks-on-branches.md)). **To try:** sign in, Profil → the
  face → the camera tile, then open a room with a friend.
- **The duel** (2026-12-07/08, P1111 session 13, task 5.1, begun in the owner's live session on Opus, finished by a schtodo run on 12-08,
  [decision 0038](decisions/0038-the-duel.md)): in the Do‘stlar lobby the host switches on "Duel":
  two seats, VS, 6 000 health each; the lower score loses the difference × the winner's own
  multiplier (+0.5 per round won); 15 s after the first guess; health bars at the top, the hit
  counted, crashed and flown into the loser's bar, whose edges pulse red; "G‘ALABA!" / "Bu safar
  {name}" with the rounds on a map (on a phone under the bars, staying at the top while the rounds
  scroll; a tap on a round zooms it), "Yana duel"; a player who leaves stays on the end screen. On the branch `cld20261207_duel`, made from
  `cld20261207_photo`, pushed; reviewed and merged into `main` on 2026-12-08. **To try with a friend on two
  phones:** Do‘stlar → "Duel" → send the link → BOSHLASH. Then P1111 session 14, strangers and
  the rating (the next entry).
- **Finished** (2026-12-08, P1111 session 15, task 6.1, in the owner's live session on Opus):
  the whole game played (every journey, phone and laptop), leftovers removed (migration 00028
  drops the places' SVG outlines), texts checked in three languages, the knowledge base made
  true; two phone bugs fixed (Profil's map tap, a sheet that broke the page). The last taste
  review's open points are the owner's to decide; the one page for the owner (finished, waits,
  what to buy): https://claude.ai/artifact/TmCHReH9eH8AqsiUtWfwD5. On the branch
  `cld20261208_finish`, made from `cld20261208_rating`, pushed; reviewed and merged into `main` on 2026-12-08.
- **Strangers and the rating** (2026-12-08, P1111 session 14, tasks 5.2–5.4, in the owner's
  live session on Opus, [decision 0040](decisions/0040-strangers-and-the-rating.md)): "Notanish bilan
  duel" under O‘yin's key: "Reyting uchun" (all Uzbekistan, accounts, Elo from 1 000) or
  "Shunchaki" (the picked place); an honest search ("nobody there" after 15 s, real counts, no
  bots); a duel nobody hosts, "Reyting 1 016 +16" at the end, "Yangi raqib"; Profil → "Eng
  yaxshilar"; fair play said honestly, `fair_flags`; all behind `STRANGERS` (off live until the
  Yandex license). Codex built most of it until its credits ran out; Claude finished. On the
  branch `cld20261208_rating`, made from `cld20261207_duel`, pushed; reviewed and merged into `main`
  on 2026-12-08. **To try:** sign in on two phones (or one phone and the laptop), O‘yin → "Notanish bilan
  duel" → "Reyting uchun" on both. Next: P1111 session 15, finished.
- **Every map zooms; names where they fit; map pages don't scroll** (2026-12-03, the owner,
  [decision 0033](decisions/0033-every-map-zooms-names-by-room.md)): pinch, drag and wheel on every
  map of borders, only to look closer (a tap still goes in); names appear as they fit, Uzbekistan's
  own map named too, none in quizzes; O‘yin, Do‘stlar, O‘rganish and Profil never scroll, the map
  takes the height left (on a 390 × 844 phone O‘yin's map went from 256 to 424 px); Profil's list
  scrolls under its fixed map, now the shared map (`PlaceMap`, `CityMap` deleted).
- **Mavzes: every name people use between tuman and mahalla** (2026-12-03, the owner after
  playing the first build: *"we are giving it one simple name, mavze … we need to have them
  all"*, [decision 0031](decisions/0031-mavze-a-bridge.md)): a researched list, 233 mavzes over
  397 of the 645 mahallas (kvartals, massivs, dahas, old parts of the city, Qibray's shaharchas
  and villages: Salar, Kattasuv, Arg‘in …), in `api-geo-shafaq/data/mavzes/mavzes.tsv`; every
  district has a mavze quiz; Qibray switches "Mahallalar | Mavzelar" (Salar's own quiz gone);
  seven broken mahalla names cleaned (`”. Hamdo‘st`). It replaced the first 96, found in
  OpenStreetMap's house addresses on 2026-12-02. The tap bubble and, while learning (not in
  Sinov), the quiz pill show the bridge: "Qatortol mahallasi · Chilonzor-9". **For the owner's
  eye:** the list's doubts, [research/P1111-mavzes.md](research/P1111-mavzes.md#for-the-owners-eye).
- **O‘rganish one level deeper: Tashkent's mahallas** (2026-12-01, P1111 session 8, task 3.3,
  [decision 0030](decisions/0030-mahallas-learn-only.md), `KADASTR`): on O‘rganish a tap on one of
  Tashkent's twelve old districts, or on Qibray, opens its mahallas (585 and 60, the city's and the
  council's counts); a quiz each, the same engine (Salar's own quiz went on 2026-12-03: Salar
  is one of Qibray's mavzes). Yangi Toshkent: "mahallalari tez orada". The SOATO credit on the map. **For the
  owner's eye:** Qibray's 60 names (no official Latin list; `research/P1111-mahallas.md`).
- **One map for the whole game** (2026-12-01, the owner after playing O‘rganish): the O‘rganish map
  is now the map of O‘yin and Do‘stlar too (the old home map, its hatching, stars and rings are
  gone); Tashkent city is reached through Toshkent viloyati and goes back up to it; a double tap
  answers in a quiz; the street lists moved to Profil; the wallet's coin shows again.
- **The rebuild (v1)** is on `main` in both repos (pushed 2026-10-22): Phase 0 (free items), Phase 1
  (code side) and Phase 2 of the plan (done 2026-10-26, with 2.7: the server is ready for Google
  and keeps every provider inside a daily budget). A solo game plays end to end on a phone and a
  laptop, light and dark, scored by the server.
- **Yandex only** for now: panoramas *and* the map ([decision 0012](decisions/0012-yandex-map.md));
  players see nothing of any other provider (2026-10-26).
  Google comes later, when the game shows potential
  ([decision 0008](decisions/0008-yandex-and-google.md)); the backend stays ready for it.
- **Phase 1 is built** (pushed 2026-10-26): the whole server in one compose file with
  HTTPS, Grafana (metrics and logs), GlitchTip (errors from the server and from players'
  phones) and backups with a weekly checked restore, rehearsed on the laptop. Deploys by hand,
  no CI ([decision 0011](decisions/0011-server-stack.md)). It goes live when the server exists.
- **Phase 3 is built** (2026-10-26): sign in with Telegram (the bot's link or its QR code,
  and by itself inside Telegram), many ways in per player, merging, guests keep everything,
  profiles with the streets learned, reports and bans (`shafaq-tools`), a player's page and "All
  games". [Decision 0013](decisions/0013-accounts.md).
- **Phase 4 is built** (2026-10-26): pick any region, city or district (now the map picker) and play
  just there, with progress per place; rounds and time as sliders (endless, no limit); hints as
  a rule (how many, per round or game, region → district → circle, cost); Move / Stay / Still;
  three compasses. Most of the country has no panoramas yet (only v0's pools): the location
  pipeline (PLAN §4) is what fills it.
- **Phase 5 is built** (2026-10-26): live rooms with friends on the new engine (opened from the
  Do‘stlar tab since P1111 session 5); the code (shown as a number plate), a link, Telegram
  or a QR code brings friends in; the host starts, goes on, changes the rules, hands the room on
  or removes a player. Every player keeps the game in their history. A deploy in the middle of a
  round goes unnoticed (checked with 12 simulated phones).
- **The redesign** (2026-10-27, on `main`): the game's screens rebuilt for players, the game UI skills applied: a
  calmer round screen, the first game's tips, the reveal with stars, the streets collected at
  the end, sounds
  ([design.md → Feel](product/design.md#feel)); then the short
  profile with its own pages, "my streets" (the server's one addition: `GET /v1/me/streets`),
  friends mode's three steps, and sharing as a link.
- **The taste review** (2026-10-28, P1028 1.1 and 1.2): the `steve-jobs` skill plays the game
  like a stranger and hands exact fixes; `npm run playtest` in `geo-shafaq` plays every journey
  on demo panoramas and saves the screenshots. It now gates every change players see
  ([decision 0014](decisions/0014-taste-review.md)). The first review said "Not yet": its ten
  points are P1028's new §1, the leftovers in 2.4.
- **One Play button; the place map** (2026-10-28/29, P1028 2.1, 4.1–4.2): the home's one sign
  and green "O‘ynash", and the map of Uzbekistan behind the sign; both replaced by the map picker
  and the four tabs (P1111 sessions 4–5). Guests are "Ukki 42" (P1028 2.4's names item).
- **Rooms that explain themselves** (2026-10-28, P1028 2.2 a and b): the lobby is one big
  "Do‘stlarni chaqirish" (the phone's share sheet opens by itself after the tap where it can; a
  laptop copies the link and shows the QR), the plate and a QR icon, friends popping in as
  faces with a sound, one line for place and rules, "Boshlash ▶" at the bottom. The end is a
  podium on every phone, "Siz 2-o‘rindasiz", one "Yana o‘ynash" that takes everyone into a game
  on new streets, a quiet "Natijani ulashish" and ⋯.
- **Rooms go on by themselves; a hint's cost shows** (2026-10-28, P1028 2.2 c and 2.3): after a
  result a ten-second ring runs on every phone and the next round starts by itself; the host
  has "Hozir" and a pause. It survives a restart in the middle of the ring. On "O‘rta" every
  result shows "4 412 −20% 💡" small over the big number, which ticks down; a room's rows, the
  podium, the game page and history show the hint too.
- **The small fixes** (2026-10-30, P1028 2.4): Yandex's "open in Yandex Maps" box can't go
  on the free key, so it moved to the top of every map, away from the thumb; Tashkent's
  streets read once whole (177, no doubles, no English, `o‘`/`g‘` everywhere, each checked on
  Yandex's map); the settings sheet is three rows of big tiles and a closed "Ko‘proq"; the end of a game scrolls as one page with five readable flags; no street
  twice in one game; "Birinchi o‘yin!". Yandex's map stays light in dark mode (the owner).
- **The real place's badge** (2026-10-30, P1028 3.1–3.2): a round green 🏁 badge with a white
  ring, numbered on the end map like its guess; tap it (or a street in "my streets") and Yandex
  Maps opens that street's panorama,
  facing the way the round began.
- **The crowd circle** (2026-11-02, P1028 3.3): on every round's result a soft gold ring at the
  average distance, two pulses out from the badge, "O‘rtacha 2.3 km" on its edge, and "O‘rtachadan
  1.2 km yaqinroq" (or "uzoqroq") for each player. Rooms: that round's guesses, two or more. Alone:
  other players on the same panorama, three or more.
- **The place map, checked** (2026-11-02, session 8): regions drawn whole, neighbours on one shared
  border, no place cut off (few panoramas: an italic name and a short game).
  The map goes close (pinch, wheel), every place named up close. Qiyinlik is only how hard
  the place is to guess.
- **My map** (2026-11-02, P1028 4.3): Profil's big picture: Tashkent's 13 tumanlar in the stars'
  gold as far as the player knows them; a tap shows a district's streets and "Shu yerda o‘ynash".
  Every count now counts learned streets.
- **Challenge links** (2026-11-02, PLAN 8.3, 3.5): "Do‘stni chaqirish" on a game's end and a room's
  end; whoever opens the link, guests too, plays the same streets once and lands on one leaderboard;
  a card for Telegram. Built before the server: a real Telegram group waits for the soft launch.
- **Streets I miss** (2026-11-02, PLAN 8.5): "Adashgan ko‘chalarim", in my streets: the streets guessed
  far off, worst first, played until each is found within 500 m and leaves the list.
- **Barg and the shop** (2026-11-03, PLAN 9.2–9.4): the leaf coin; +5 a street learned, +50 a district, +20 a
  challenge won; a wallet on the profile; a shop of frames, pins and trails at fixed prices (compass skins and
  room emotes were tried and taken out for now). Earned only: nothing is sold (9.5 waits for a company and the license).
- **Players' maps are parked** (2026-11-03): the first map maker and map pages live on the branch
  `cld20261103_maps` in all three repos, with the owner's plan for the next version (`maps-next.txt`).
  Make the playtest cheaper before the next round of them: it loads Yandex's script on every page of
  every player, and that spends the key's daily limit ([local.md §1](work/local.md#1-what-runs)).
- **Waits until P1209 is done** ([P1209 §0](plans/P1209.md#0-what-this-is), [P1111 §11](plans/P1111.md#11-what-waits)): P1028's session 10, the soft launch (5.1), when the server, DNS and the bot exist: it also opens the
  real Telegram group test of Phase 8. **Session 12, the daily challenge (8.4), wasn't sent: sessions
  13–15, 20 and 21 were done without it, so it earns no Barg yet.**
- After P1209: release, then what is still open in [P1028.md](plans/P1028.md) (the friend test, the soft launch, the
  daily challenge, the map maker, launch), then PLAN's Phases 6 and 9.
- **The local game** runs in Docker for the owner to try, at <http://localhost:8130>, rebuilt
  by every `docker up` ([local.md](work/local.md)).

## The owner's to-dos

From P1111 ([§12](plans/P1111.md#12-for-the-owner)), when the owner gets to it:

- **31 Uzbek names** of countries and capitals to look over
  ([research/P1111-world.md](research/P1111-world.md#uzbek-names)); the world is built with the
  draft.
- The taste review's open points from P1111 6.1 (two big, four small), on the owner's page
  (https://claude.ai/artifact/TmCHReH9eH8AqsiUtWfwD5).

For P1209 ([§6](plans/P1209.md#6-for-the-owner)): say if an assumption there is wrong (four lines;
step 1 asks a station's line; "Bekatni top" added; Tartib by taps; the wide map merged only on
your word).

Older, still open:

- **The game's own Telegram bot** (BotFather, free; e.g. @ShafaqGeoBot, with the game's
  picture and a short description). Sign-in uses `tmp67bot` ("tmp") until then. Put its token
  in `TELEGRAM_BOT_TOKEN` (`~/131/github.com/hakim-134/.envrc` for the laptop). The laptop and
  the server need **different** bots: only one program can read a bot's messages.
- **Google sign-in:** Google Cloud console → APIs & Services → Credentials → OAuth client ID
  (type Web; authorised JavaScript origins `http://localhost:8130` and later
  `https://geo.shafaq.uz`), free. Its client id goes in `GOOGLE_CLIENT_ID`; the Google button
  appears by itself.
- **Look at the guest emojis** (61, `api-geo-shafaq/internal/players/players.go`); say what to
  change.
- **Try a room** (Phase 5): open one on the laptop, join from the phone with the QR code.
  The words to check: "Do‘stlar bilan o‘ynash", "xona egasi", "Xonadan chiqarish", and the
  code as a number plate.
- **Try Phase 4**: the settings, the three compasses (Profil → Sozlamalar, or a round's
  menu). The words to check: "Joyida" (no move), "Surat" (NMPZ), "Rasmli" (the picture
  compass), and the compass letters Sh / Shq / J / G‘. West on the picture compass: 🌵 now or
  🤠 (one line: `MNEMONIC` in `geo-shafaq/src/lib/compass.svelte.ts`).

- Yandex's own count of our requests: developer.tech.yandex.ru → Connect API → Developer's
  Account API, and put its key in `YANDEX_CABINET_KEY` (and a bot in `TELEGRAM_ALERT_TOKEN` /
  `_CHAT` for the warning). Then measure requests per round ([before-launch.md](product/before-launch.md)).
- Check where the HostKey VPS is: `curl -s ipinfo.io/country` on it (law: the accounts
  database must be in Uzbekistan).
- Let auto mode trust this project: add the entries in
  [decision 0009](decisions/0009-full-access.md#the-auto-mode-entries) to
  `~/.claude/settings.json` (or tell a session to).
- For the server (v1, [deploy.md §A](work/deploy.md#a-v1-the-server-stack)): the server and its
  SSH access, four DNS names, and later an S3 bucket in Uzbekistan for backups.
- For v0 online meanwhile: the server's address and access ([deploy.md §B](work/deploy.md#b-v0-for-friends-plan-only)), add
  `geo.shafaq.uz` to the Yandex key's allowed sites, copy the key file to the server by hand,
  point `geo.shafaq.uz` and `api.geo.shafaq.uz` at the server (DNS).

## Not decided yet

- The final name and address. `geo.shafaq.uz` is temporary.
- A separate test version (`dev`) once real players use it.
- Uzbekistan only, or other countries one day (the place tree starts at "country").
- When to add Google panoramas ("Google day" in `PLAN.md`): the owner decides, once the game shows
  potential.
