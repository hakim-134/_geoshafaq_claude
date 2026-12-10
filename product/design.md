# Look and feel

The game should feel **Uzbek, bold and playful**: a real game, as finished as GeoGuessr, but
ours. The owner chose the look himself, option by option, in a look lab
([decision 0024](../decisions/0024-look-chosen-in-a-lab.md)); since P1111 session 3 (2026-11-20) it
is on every screen ([decision 0025](../decisions/0025-place-faces.md)). The tokens and the kit are
in `geo-shafaq/src/app.css`, whose header lists every class.

## The look: Turquoise tile

- **The ground is Khiva's turquoise** (`#0D808D → #08606C` by day, `#0C3B43 → #062830` by
  night), a soft glow in the middle. Text straight on the ground is white.
- **Raised things are milk**, never plain white (`#FFF9EC`): panels, sheets, the map's tiles.
  Ink on milk is deep teal. By night the panels are deep teal and the map's tiles stay milk.
- **Colours mean things.** Gold: stars, what is learned, the face in the map's square. Green:
  the real place and the one key to press. Red: a miss, low time. The picked places: each its
  own colour of eight (`--pick-1…8`, light and dark), the same on the map at every level and on
  its picture in the list. A player's own colour: their pin and their line in a room (never
  green).
- **Lettering:** M PLUS Rounded 1c Black for titles, numbers and keys, leaning 8° (`.d`, and
  `.lbl` inside a key; the font has no italic, so the lean is a skew); Onest for text. Digits
  are one width, so a counting score doesn't jump. A title on the ground floats on a stacked
  shadow (`.float`); a small gold tag over it (`.kick-tag`) names a kind or a parent.
- **Keys are raised, with a lip, and go down when pressed; faces are flat** (no lip under a face,
  a press shrinks it: [decision 0041](../decisions/0041-a-face-is-flat.md)). Their words are capitals. One
  green key per screen (`.btn-primary`); everything else is quiet: a glass chip on the ground
  (`.btn-chip`), an outline on milk (`.btn-ghost`), a red outline for leaving (`.btn-danger`).
  Telegram's button keeps Telegram's blue.
- **Soft corners** (24 px), soft shadows, motion with a purpose (a podium rising, a key going
  down), still for reduced motion.
- **The top bar** (`GameBar`) is on every page: the gold eight-point star and "Geo**Shafaq**"
  ("Geo" white, "Shafaq" gold, leaning), the language, and light or dark (the player's face is
  Profil's tab). The same star on a turquoise tile is the app's icon.
- **A sub page** (`SubPage`) has a round glass back key and its title big, white and leaning;
  its content stands on milk panels and lists (`.panel`, `.panel-list`), big numbers on a milk
  strip (`.stats`).
- **On a laptop** the ground fills the window and the content stands in a centred column, or
  the map large at one side with a column beside it. Nothing stretched edge to edge, nothing
  stuck in the top half.
- **Yandex's maps stay light at night** (the owner, 2026-10-30): never darken or filter them.
- Avoid what makes a page look machine-made: a gradient banner with a giant slogan, rows of
  identical cards, stat pills, numbered circles.

## Places wear their faces

The owner: *"You may not know the shape of Buxoro, but by looking at its parent and the selected
part, you can recognise it easily."* A place is never a word alone and never a sign.

- **A place's face** is its parent's whole shape with the place filled gold (`PlaceInParent`,
  `<PlaceInParent place="jondor-tumani" on="panel|ground">`): milk tiles with teal seams on the
  ground, faint turquoise tiles on milk. About 32–42 px beside a name in a row, 64–160 px on a
  page's head. A place too small to see (Tashkent on the country, Kogon) gets a gold ring.
- **What frames it:** a Tashkent district in Tashkent's districts; a district or town elsewhere
  in its region; a region in Uzbekistan; Tashkent city in Toshkent viloyati, its shape filling
  the region's hole; Uzbekistan all gold; a mahalla or a mavze in its district (`KADASTR`); a
  country in its continent.
- **It stands wherever a place is named:** a round's result (on the plaque), the end of a game
  and each of its streets (the district's face), history, records, a room's place, a challenge,
  the picked places under the map, the wallet's learned districts, the Telegram card.
- **A street is its name** in the leaning letters, its district under it in small text, the
  district's face beside it. No street plates, no road signs, no banners.
- **The one real-world object kept: a room's code is an Uzbek number plate** (white, a black
  rim, the flag and UZ at the right end), raised off the ground: friends read it aloud like a
  car's number.

## The screens

- **The four tabs** (P1111 1.4): O‘yin, Do‘stlar, O‘rganish, Profil, an icon over a short
  label (Profil's icon is the player's face coin), in a bar at the bottom of a phone (with the
  safe area) and a narrow rail at the left of a laptop; the active one in the kit's gold. While your room is open, Do‘stlar wears a small green dot
  with the number of people in it. Hidden
  during a game and in a room once it starts. Nothing fixed at the bottom ever covers a tap:
  pages end above the bars. The top bar keeps the brand, the language and light or dark.
- **O‘rganish** (P1111 3.1, 3.2, [decision 0029](../decisions/0029-quiz-engine.md)): the map of
  Uzbekistan's 14 parts, what the player knows in gold; a tap on a part goes in, in place (its
  districts and towns, a name only where it fits inside its shape; a tap shows a name), the square
  at the top left goes back up. It is the game's one map (the O‘yin and Do‘stlar tabs use it
  too): places drawn as they are, no rings; Tashkent city is a tile inside Toshkent viloyati (a
  tap on it on the country goes into the region), and its square goes back to the region. On a
  laptop (a mouse or a pen, never a finger) the place under the pointer has its border drawn, the
  line only, deep teal (by night on a milk line, so it stays closed on the dark ground), on every
  map that takes taps (review 1208). Under it one card, the quiz of what is on screen: on the country a
  switch "Viloyatlar" | "Barcha tumanlar" (gold on the map follows it), in a part "Buxoro viloyati
  tumanlari"; "{n} / {m} bilasiz"; one line "2-bosqich · 10 ta" with ‹ ›; "Xaritada top" |
  "Nomini top"; the green "O‘rganish" and a quieter "Sinov"; a small quiet "Do‘stlar bilan" with
  the Do‘stlar tab's people icon beside the "{n} / {m} bilasiz" line (P1111 3.6: it never makes the
  card taller). Nothing under the card: the street
  lists ("Adashgan ko‘chalarim", "Ko‘chalarim") are on Profil. In a quiz a double tap answers.
  **The link is the card** (the owner, 2026-12-07): `/learn?at=toshkent&quiz=buses-toshkent&size=10`
  (`kind=find|name` too, but for buses) opens the same card; every tap writes the link again.
  **One level deeper** (P1111 3.3, [decision 0030](../decisions/0030-mahallas-learn-only.md),
  `KADASTR`): inside Tashkent city a tap on a district opens its mahallas, in place, over the faint
  parts of the city (ground with no mahalla stays plain); the card is "Yunusobod mahallalari".
  Qibray, in Toshkent viloyati, opens the same way. A mahalla card's map rests on its own
  mahallas (Qibray on its 60, not its empty mountains). Yangi Toshkent's tap bubble says "mahallalari tez orada". Wherever
  mahallas are drawn the set is credited in small faint plain text, "Mahalla chegaralari: SOATO
  ochiq to‘plami (CC BY 4.0)", linked: at the map's bottom right on the tab, just under the
  question pill in a quiz (never near a button), under the small map on the end screen. On O‘yin
  and Do‘stlar a tap on a district still picks it.
  **Mavzes, the bridge** ([decision 0031](../decisions/0031-mavze-a-bridge.md), `KADASTR`): a
  district switches "Mahallalar" | "Mavzelar", Qibray too (its "Qibray | Salar" went on 2026-12-03:
  Salar is one of Qibray's mavzes) ("Chilonzor mavzelari": a mavze is its
  1–3 mahallas joined into one clean outline, drawn plain like any tile). Both cards show the
  same whole district at the same size: on "Mavzelar" the mahallas in no mavze are plain ground,
  never an answer. A tap bubble with a bridge is two lines, the name bold over the small bridge
  ("Qatortol mahallasi" / "Chilonzor-9"; "Chilonzor-9" / "Qatortol va Cho‘ponota mahallalari"),
  up to 340 px wide so a long one wraps once, and stays 4 s instead of 2. A mahalla whose name
  already holds its mavze ("Katta Chilonzor-1") gets no bridge. In a quiz on O‘rganish the pill's small second line
  is the asked place's mavze (or a mavze's mahallas); Sinov never shows it.
  **The world** (P1111 3.4, [decision 0032](../decisions/0032-the-world-up-from-uzbekistan.md)): up,
  not in. Uzbekistan's root on O‘rganish gets the corner square too: Uzbekistan in Asia, "Osiyo"
  under it; it goes up to Asia's 48 countries, whose square ("Dunyo") goes up to the six
  continents (the world's top: no square; the continents named where the name fits). A world
  square is named after where it leads, and the map sits beside or under it, never below it. A
  tap on a continent goes in; in a continent a tap names a country (on "Bayroqlar" with its flag,
  on "Poytaxtlar" with "Poytaxti — Tokio" under it); on Asia's map Uzbekistan is outlined in the
  deep teal and always named, and a tap on it goes home. Between Uzbekistan and the world the map
  jumps and fades in (other projections); between the world and a continent it glides. Land asked
  in no quiz (Greenland, Western Sahara, the neighbours) is plain ground, fading to nothing inside
  the continent's frame; a country the frame cuts (Russia on Europe's map) fades out just past it,
  never a straight edge. A continent's face (the end card, the missed list) is cropped to its
  frame and draws no neighbours, as Uzbekistan's faces do. A
  country under 10 px is also a 10 px dot in its own colour, hit directly; the continent map can
  be pinched on the tab too. The card:
  "Davlatlar" | "Bayroqlar" | "Poytaxtlar", "Osiyo davlatlari" ("Dunyo bayroqlari" …). In a quiz:
  find it shows the name, the flag (44 px, "qaysi davlat bayrog‘i?") or the capital ("qaysi davlat
  poytaxti?"); on the world the two steps' lines instead. Name it lights the country; the keys are
  names, capitals ("Poytaxti qaysi?") or flags alone ("Bayrog‘i qaysi?", two per row). A wrong tap:
  "Bu — Fransiya", with its small flag in a flags quiz, "Poytaxti — Parij" under it in a capitals
  quiz. On a continent a finger on a big country picks it at once; where dots crowd the first tap
  zooms in.
  **Tashkent's buses** (P1111 3.5, [decision 0034](../decisions/0034-buses-on-tashkents-map.md)): on
  Tashkent city's card a switch "Tumanlar" | "Avtobuslar" (the card keeps its height: the
  "Xaritada top" row stays as empty room, so nothing jumps). With "Avtobuslar" the map draws all
  23 routes, the known ones gold on a deep-teal edge, the rest thin and quiet; lines take no taps.
  The card is "Toshkent avtobuslari", no "Xaritada top | Nomini top" (a bus is asked one way). In
  the quiz the city is plain ground with its district names quiet where they fit, off the line;
  the asked route is one bold gold line with a deep-teal edge and a light halo, round joins, a dot
  at each end; the camera holds the city and the whole route (24 and 115 leave the city). The pill
  "Bu qaysi avtobus?"; the keys are the numbers alone, big and leaning (2, then 4, then 6; 2 or 3
  a row). After the answer, right or wrong: the keys green or red as always, the district names
  fade, the camera glides to the route, its main stops appear as white dots with their names (the
  two ends always and bolder; a middle stop whose name fits nowhere loses its dot too, never a dot
  without a name), the pill says only "131-avtobus", and "Davom etish" waits. Stop names are 15 px
  on a laptop (16 px for the ends). A bus's face is the city's districts, plain, with its one gold
  line; the end card's picture is the city with the known routes gold.
  **Tashkent's metro** (P1209 1.2, [decision 0044](../decisions/0044-the-metro.md)): the city card's
  switch is "Tumanlar" | "Avtobuslar" | "Metro". With "Metro" the map frames the whole city, as
  Tumanlar and Avtobuslar do (the owner, 2026-12-10: "show Tashkent the way everyone is used to"),
  in every step and race too: the four lines thick in their colours (Chilonzor red, O‘zbekiston blue, Yunusobod
  green, the Circle line purple; tuned for dark), a dot per station (a white fill, a ring in the
  line's colour; the dark ground's colour in dark), a meeting two dots joined by a short bar; the
  districts quiet borders with **no names** (every word on the map is a station's), station names
  where they fit as one zooms in. A tap on a dot or its name: the bubble at the top of the map reads
  "Paxtakor · Chilonzor yo‘li ↔ Alisher Navoiy", its neighbours light and are named; "−" clears it.
  Known stations gold. One card for the metro's steps: the title row "‹ Qaysi liniya? ›" with a
  dot per step under it (gold when passed), the level row's ‹ › only 5 · 10 · 20 · 50; no "Xaritada
  top | Nomini top"; "Do‘stlar bilan" races any step (P1209 1.3). Step 1: the lines grey, one dot lit,
  "Bodomzor qaysi liniyada?", four plain keys, 2×2 on a phone, each with a short bar of its
  line's colour in front of the name (16 × 5 px, round ends; painted keys looked "dance-colour",
  the owner, 2026-12-10); after the answer they read as every name key's: the right one green, a
  wrong pick red, the rest faded, the bars kept. Step 2 "Bekatni top": the station named, a tap on
  its dot (crowds zoom first); a wrong tap stays red and named ("Bu — Turkiston"), the right dot
  blinks green, the view fits both. Step 6 "Bu qaysi bekat?": one dot lit, its name among 2, 4, 6
  of the nearest; after it the other keys fade. After every answer the verdict is a round ✓ or ✗
  badge at the pill's left, the map frames the station with two each side on its line, named,
  and "Davom etish" waits. Step 3 "Kesishmalar": "where do two lines meet?" (the two lines in
  colour, the rest grey; a tap, then Tasdiqlash) or "Paxtakor bilan qaysi bekat tutashgan?" (the
  named station not lit: its pair is the dot beside it); a meeting's two questions never back to
  back; a learned meeting (both its dots gold) is a gold capsule. Step 4 "Qo‘shnilar": one station lit and
  named on the whole city, no other dot drawn while asking; its neighbours are picked **by name**
  among six keys (the true one or two and lookalikes: two stops along, its meeting twin's own
  neighbours (never the twin: the same dot), three stops along, then the nearest on other lines); under the question a ring per neighbour fills
  green with a ✓ as each is found, and its dot appears, green and named; a wrong name ends it.
  (Tapping the dots beside a lit one gave the answer away: "so obvious", the owner, 2026-12-10.) Step 5 "Tartib": the line (a stretch of five, or a whole line)
  drawn with empty dots (the other lines grey tracks without dots), the first one filled and named ("Olmazordan keyingilarini tartib bilan
  bosing"); the other names shuffled as chips under the map; each right chip fills the next dot,
  named; while learning a wrong chip shakes red and the line still fills, and the answer is a ✗
  with that station red; in a test or a race a wrong chip ends it; a learned stretch's stations
  gold; a whole line framed as wide as the screen allows, every station named. Every step's card:
  a known item's stations gold. Names sit at their own dot, never nearer another named one; every frame keeps its dots
  clear of the pill and the keys. A race's answer names its stations as soon as the map stops and
  holds 2.2 s. A station's face: the city, the four lines thin and grey, its own line
  in colour, its dot lit.
  **Switching quizzes keeps the map** (the owner, 2026-12-10): on a place's card, a switch
  (Mahallalar | Mavzelar, Tumanlar | Avtobuslar | Metro, the world's topics, a step's ‹ ›, a level)
  keeps the camera's scale and centre; only what is drawn changes. A new place flies to its home.
- **A quiz** (`/learn/<quiz>`, the tabs hidden): StudyGe's screen. The map is the whole screen;
  the question is one line in a pill at the top (the name; "Bu qayer?" for name it; a second
  line for the two steps); × top left, "4 / 10" bottom left, "✓ 7" top right in Sinov. A tap
  selects (a dark outline), "Tasdiqlash" answers. Right: gold, by itself on to the next. Wrong:
  red, "Bu — Chilonzor tumani" in one line beside it, the right one blinking green, "Davom etish",
  and the map back to the whole area. Where shapes are too small for a thumb, the first tap zooms
  in. In a quiz gold means only "right in this session" (the map fills as you go); in Sinov
  nothing turns gold. Name it: the place gold with a deep-teal outline, the names as big keys
  (2, then 4, then 6). Sinov: a thin clock line in the pill, red under 5 s with the edges glowing.
  The end: the area's map with what you know; learning a whole set holds the gold map with a
  shimmer and a chime first.
- **Profil**: the profile, with the rating, races, history, records, the wallet, the shop and
  settings under it.
- **O‘yin, the home** (P1111 1.1, 1.3, 1.4): "Xayrli kun, Ukki 42", the map of Uzbekistan as milk tiles
  and, under it, the picked places (each its face with its short name and an ×; on a laptop rows
  at the left; a "+" for the ready-made maps). O‘yin and Do‘stlar are laid out alike on a phone
  (the same top band, the map and the places' row in the same pixels), so switching tabs never
  moves the map.
  The map is the picker ([decision 0027](../decisions/0027-several-places-one-mixed-map.md)): it
  opens on Uzbekistan with no way up; a tap goes in, in place (a region; Tashkent city through
  Toshkent viloyati); a tap on a district or town selects it (outlined, named); the square at the
  top left wears the face of what is on screen and goes up one level; one quiet outline key,
  "Tanlash", adds the place on screen to the list ("✓ Tanlangan" in its colour takes it out;
  "Tez orada", disabled, where there are no streets yet). Picked places are filled in their own
  colour; on the country a region holding a picked district wears it as an outline. It is the same
  plain map as O‘rganish's: no hatching, stars or rings. The
  settings as one quiet line of facts that opens a sheet; the big green "O‘YNASH", its second
  line naming what it plays (the place on screen if it isn't picked, else the list). Above them,
  when strangers are on, the mode is chosen, not switched on: **Yakka | Duel** (`.segmented.on-ground`:
  a glass track, the chosen half a milk tile; remembered; review 1208, [decision 0042](../decisions/0042-modes-and-addresses.md)). Duel: the
  map read-only, the rating in place of the settings line, the key's second line "Butun
  O‘zbekiston" (the country's face in the place row), "Halol o‘yin" quiet under the key; a guest's key
  opens the sign-in. Switching never moves the control or the key: every row keeps its height. Friends and
  "Kodim bor" live on the Do‘stlar tab.
- **A round:** little over the street: small dark capsules with a lip (round, score, the clock
  only when there is one), no blur. A round opens with a slanted plaque, gone in a second and a
  half. Under 0:10 the clock is red and beats and the screen's edges glow red, "like low health
  in a game". On a phone one big key says what to do ("Xaritada belgilash") and the map slides
  up as a sheet with the street still in sight. **A tap on the compass turns the view to north**,
  the short way, keeping the tilt (P1111 2.2); in the fully still mode it is only a picture. The
  compass's look is the player's own (Profil → Sozlamalar, or the round's menu); a game's or a
  room's rules say only whether there is one ("Kompas: Bor / Yo‘q"). **Back to start** is a
  quiet round capsule at the top right, beside pause (the round arrow, no word, no glow; the
  owner, 2026-11-24): the round's first panorama and its first way; R on a laptop. In a
  game across several places the guess map opens framed on the picked places, each outlined
  3 px in its pick colour on a milk edge, no fill.
- **The reveal is the reward:** the line runs from the guess to the real place, the 🏁 badge
  drops with a ring, the verdict pops, up to three stars light (1 000, 2 500, 4 000), the score
  counts up big in the leaning numbers, and the place's plaque swings in: deep teal with a gold
  seam, the district in gold capitals over the street, its face at the left. A round of
  4 900 or more gets confetti.
- **The 5 000 moment** (P1111 2.4; made big in review 1208, **Shafaq**, the owner's pick of three
  on 2026-12-09): exactly 5 000 (after any hint's cost) is an event, **on the map's 🏁 badge and
  inside the map, never over the card**, gone in about 3 s, every tap passing through it, with its
  own short sound (a warm chord, a bell as the number settles) and a buzz on phones: a gold dawn
  rises from the map's foot, rays fan out behind the place's face, "5 000" rises into the light
  and settles with a bloom ("Oltin tong otadi, nurlar taraladi"; GeoShafaq's own name is that
  glow). Still for reduced motion. **Someone
  else's 5 000 is theirs, not yours:** the others in the room see the same family smaller and
  calmer, with the scorer's face, name and a small 5 000, their own score still the biggest
  number. It replaces the confetti for that round, plays once (a reload
  doesn't replay it), and only fades for reduced motion. That round's score stays gold with a
  small 🏁 in the game's list; the shared squares give it 🏁 (`FiveK.svelte`).
- **The end of a game is the streets collected**, on the ground under the map: the map's face
  and name with its kind, the headline ("Yangi rekord!", "Birinchi o‘yin!"), the total counting
  up, the stars and the distance, then the streets on one milk panel: the round's number on a
  gold coin (the same number as its badge on the map), then the district's face, whole, then the
  street in the leaning letters over its district. A room's end has the same list. A tap shows
  that round on the map. "YANA O‘YNASH" green and fixed at the bottom; "Do‘stni
  chaqirish" and home quiet under it. On a laptop the column at the left, the map large beside it.
- **History** (`/games`): days in small white capitals, each a milk panel of rows: the map's
  face, its name, rounds and hints, the score.
- **The profile is about the streets, and short:** the face as a big gold coin with a pen, the
  name floating, the Barg chip; **"Sizning Toshkentingiz"**, Tashkent's districts as milk tiles
  in gold as strong as what is learned (a district's sheet lists its streets and plays there; a
  learned street shows its gold tick and how close it was, "120 m uzoqda" ("Aniq topildi" under
  10 m), a missed one its red ↔ and distance; the distance big with a small unit, in a box of one
  width on every row (up to "14.9 km" and "999 km"; "4 512 km" smaller to fit), so the ticks and
  arrows stand in one column); three numbers on a milk strip; a milk menu with raised colour tiles (Reyting,
  O‘yinlarim, Poygalarim once there is a race, Rekordlarim, …). On a laptop the map large at the
  right.
- **The shop** is calm milk tiles with the thing itself, its name and its price in Barg: no
  sales, no timers, no "new", nothing random, "Faqat chiroy uchun: ballni o‘zgartirmaydi". A
  tap shows it big with one key; too little Barg says how much is missing, never a dead key.
  **The wallet** is the leaf coin and the balance big, how Barg is earned, and its history.
- **Settings show each choice as what it looks like:** the words in each language, a tiny home
  by day and by night, the compasses over a street, the map looks. The chosen tile has a gold
  ring and a tick.
- **The error page:** the milk map with a gold "?" pin looking about, "Bu ko‘cha bizda yo‘q",
  one green key home.

## Rooms

- **The lobby is the Do‘stlar tab, round the map** (P1111 2.1): the Do‘stlar tab opens your
  room (made at the first tap, kept until you leave). Top to bottom: the friends' faces across
  the top with their count ("👥 3"), popping in with the two-note sound (👑 on the host's; the
  dashed seat with the person-plus icon invites; a long name wraps at a space, never inside a
  word); the map as the main thing, the same picker as O‘yin, where the host
  picks the places and the friends see them appear in their colours (no Tanlash, no ×); the
  picked places as faces with their short names, under the map as on O‘yin; for the host the
  room's mode, **Birga | Duel** (`.segmented.on-ground`, one quiet line under it: "Hamma birga, eng ko‘p
  ball yutadi" or "Yakkama-yakka, joni tugaguncha"); "DO‘STLARNI CHAQIRISH" (the share sheet only on this tap), the number
  plate with its QR key, quiet once a friend is in; one line of rules (the host taps it);
  "Kodim bor" and "Xonadan chiqish" as one quiet row (a friend who joined sees only
  "Xonadan chiqish"); "BOSHLASH" in a bar above the tab bar, a
  quiet glass key while the host is alone; a friend sees "Xona egasi boshlaydi". On a laptop
  the map at the right, the rest in a column at the left. A room on several places shows their
  faces in their colours with their short names wherever it names its map (in a round, on the
  second row by the compass; the players' chip with the count and the clock never shrinks),
  never a joined name cut short.
- **A room can race at a quiz** (P1111 3.6, [decision 0035](../decisions/0035-quiz-races-in-the-room.md)):
  "Do‘stlar bilan" on a quiz card opens the Do‘stlar tab with the quiz in the room. The lobby is
  the same, but in place of the picker, the places and the rules line: the quiz's own map, plain
  and zoomable, and its card (its face and name, "‹ 10 ta savol ›", "Xaritada top" | "Nomini top"),
  the host's quiet "Ko‘chalarga qaytish" under it; a friend sees the card as one quiet line.
  "BOSHLASH" stays dimmed while the host is alone: a race needs two. The race: 3, 2, 1, "Ketdik!"
  over the quiz's map, then Sinov's screen on the room's questions (☰ in place of ×; a bus's stops
  show 1.5 s, no "Davom etish"); under the pill the others' faces, each ringed in its colour by
  how far it is, its ✓ under it, 🏁 when done. Finished first: "5 / 5 to‘g‘ri", "⏱ 0:42" and
  everyone's progress as rows until the last one ends. Who joined after the start watches. The end
  is the room's podium with "✓ 5" over "⏱ 0:42" on each step (more right answers, then less time),
  against the player's last race at that quiz and size, small plain gold text right after the
  number it changes: "✓ 5 +1", "⏱ 0:09 −2 s" (faster by a whole second or more; nothing when
  worse; no pills). Two places side by side with the same ✓ and seconds show tenths ("0:09.2",
  "0:09.7"): nobody loses without a reason. "YANA O‘YNASH" is a new order.
- **Every race is kept, question by question** (the owner, 2026-12-07: friends talk it over).
  Under the podium "Savollar" (on a laptop the right column): each question a milk row with its
  face (the flag, the place's face, the bus's number), its name, and every racer's small face with
  a green ✓ or red ✗; a row everyone missed is all red. A tap opens it in place: the question's
  small map (the right shape green, every wrong pick red) and one line per racer who missed:
  "<face> Ali → Latviya ⏱ 0:05" ("Vaqt tugadi" for a timeout); the small map has no zoom keys.
  Under the list, for the player who missed any, a quiet "Xatolarimni o‘rganish": O‘rganish on
  exactly those places. A share chip at the right of "Savollar" (and ⋯ "Ulashish") sends
  `/race/{id}`: the same race for anyone with the link (its face and name, the standings with ✓,
  ⏱ and the gains, each racer in the colour the room gave them, then "Savollar" with the first
  missed question open; for someone who wasn't in it, one green "O‘YNASH" to the quiz's card at
  that size). Profil: a menu row "Poygalarim · 3 ta poyga" to `/races` (review 1208), the races
  as rows there (the other racers' faces, overlapping, "bugun 14:32", "✓ 8/10", "2-o‘rin"); no row
  until there is a race.
- **A room goes on by itself** (P1028 2.2 c): after a reveal a green ring counts ten seconds on
  every phone; the host has ⏸ and a green "HOZIR"; held, the host gets the big key back. A
  room's round has ☰ "Menyu" with "Xonadan chiqish", never a pause: a room's clock never stops.
- **A room's round shows its clock in the players' chip,** "👥 1/2 · 0:45". After the first
  guess the others get 45 s; the clock turns gold under 0:15 and red under 0:10 with the red
  edges.
- **A room's end is a stage** on the ground: "Siz 2-o‘rindasiz" floating white; third, second
  and first rise as raised bronze, silver and gold steps with big leaning numbers, then a
  fanfare and confetti on every phone; then the streets on milk with their faces, the map with
  every badge, and one next step: the host's "YANA O‘YNASH" (friends are taken in; new streets),
  the friends' "Xona egasi yangi o‘yin boshlaydi" beside the host's face; "Do‘stni chaqirish"
  quiet; the rest under ⋯.

## Rules that stay

- **A hint's cost is shown, never explained** (P1028 2.3): small over the big score, the score
  before the hint and a gold "−20% 💡" chip: "4 412 −20% 💡" over "3 530", counting up, then
  ticking down. A room's row carries "💡 ~~4 412~~"; the podium "💡 −639"; history "💡 2". Free
  hints show nothing.
- **The real place is a round 🏁 badge** (P1028 3.1, `flagSvg` in `src/lib/map/map.ts`): a white
  ring, a green disc, a white finish flag, a short point to the spot. On the end map each badge
  wears its round's number in a gold dot. A tap opens the place's panorama on Yandex Maps
  (P1028 3.2), only after the result.
- **The crowd's ring** (P1028 3.3): a soft gold ring round the real place at the round's average
  distance, pulsing out twice as the badge lands, "O‘rtacha 2.3 km" on its edge, and one line:
  "O‘rtachadan 1.2 km yaqinroq" or "uzoqroq".
- **Every count counts the learned streets:** "23 / 177 o‘rganildi". **Gold on a map is learned
  streets only** (the taste review, 2026-11-23): a district only played in stays milk; the first
  learned street is a light gold wash, all of them full gold. On the home's map gold is the chosen
  place instead. **No zero is ever shown**: no "0 / 177", no "0 Aniq topildi", no Barg at 0, no
  "O‘rganilgan · 0"; what isn't earned stays out of sight. Under a guess within 500 m,
  "✓ Ko‘cha o‘rganildi" with a rising note.
- **A face on the gold coin must show**: no mostly-yellow emoji among the faces (🌙 ⭐ 🍋 🌽 🌻
  went, 2026-11-23).
- **The duel** (P1111 5.1, [decision 0038](../decisions/0038-the-duel.md)): GeoGuessr's feel in our
  kit. Two slanted health bars at the top (yours at the left), each with the face, the name, the
  health in the heavy digits and "×1.5" on the face's corner; gold under 3 000, red under 1 000.
  The "15" pill once the first guess is in. The result's band is the only place with numbers:
  scores count up, crash, the hit flies into the loser's bar, and the one hit gets a red pulse
  at the edges, as strong as the last seconds' glow (two beats, held, gone in 1.5 s). The end is
  kind: "G‘ALABA!" or "Bu safar {name}", never a red "you lost". The rounds read like
  GeoGuessr's summary (review 1208): a header row names the two players (faces, no hover), and
  each round gives each player their own cell, the score (the round's winner in gold) and, under
  the score of the one who took it, the hit in red with the winner's multiplier ("−4 217 · ×1.5"); both names in one colour, gold only on a round's winner.
  On a phone the rounds' map
  (300 px, every flag and both pins, framed on Uzbekistan, far guesses drawn but not framed)
  sits under the bars and stays at the top while the rounds scroll under it, so a tap on a
  round zooms it in place; a laptop keeps it as the right-hand column.
- **Strangers and the rating** (P1111 5.2–5.4, [decision 0040](../decisions/0040-strangers-and-the-rating.md)):
  O‘yin's "Duel" mode and its one green key (above); there is no duel with a stranger just for
  fun ("Yakka" is the fun; a duel for fun is with a friend, in a room). The search is
  one calm screen: the place's face faint behind, a gold pulse, "Raqib qidirilmoqda…", the line of
  what is sought, the clock, real others only; alone after 15 s it says so in four words and
  gives three choices. The found beat (1.6 s) shows the rival's face, name and rating. At a rated
  end, "Reyting 1 016 +16" under each bar: the gain gold, a loss quiet (never red). The table
  "Eng yaxshilar" is a milk list with faces; your row gold-edged.
- **A face is the player's own photo, or their emoji** (P1111 4.2, [decision 0036](../decisions/0036-own-photo.md)):
  one `Face` everywhere (Profil's coin, the tab bar, lobbies, tables, result pins, podiums,
  boards), round, inside the bought frame; no photo, or it fails to load: the emoji. A signed-in
  player's photo is the first tile of the picker on "Ism va belgi" (a camera tile until there is
  one), cropped in a sheet with a round mask, "Tayyor"; a guest's camera tile asks them to sign in.
- **Every map zooms, and its names show where they fit** ([decision 0033](../decisions/0033-every-map-zooms-names-by-room.md)):
  pinch and drag on a phone, the wheel on a laptop, the "−" key back to the whole place; zoom only
  looks closer, a tap goes in. A name stands whole inside its own shape, from the zoom it fits at,
  the bigger place first, the same size at every zoom, fading in when the fingers stop; no pills,
  no lines, never in a quiz. A page with a map never scrolls: the map takes the height left
  (Profil's list scrolls in its own panel under the fixed map).
- **Barg is the owner's leaf coin** (`Coin.svelte`), never an emoji; shown when earned and beside
  the name, nowhere at 0, not on the home. **Frames** are a ring on the face's own edge.
- **Guests' names are words** (P1028 2.4): "Ukki 42", the same in every language. **A guest
  renames any time** in a room (P1111 2.3): "name ✎" under the own face in the lobby, the
  waiting bar's second line "Ismingiz: … ✎" once they have guessed, the own row (✎) on a result
  and on the podium; everyone sees the new name at once.
- **A challenge's link is a friend saying "beat this"** ([decision 0018](../decisions/0018-challenge-links.md)):
  the sender's face, "Suvsar 86 sizni chaqirdi", their score big in gold, "Yenga olasizmi?", the
  map's card with its face, one green key; after playing, "Siz 2-o‘rindasiz" and the board. In
  Telegram the card is the game's ground with the star, the map's face and name, the score in
  gold, its squares and a green "O‘YNASH" (`internal/card` in the server).
- **Qiyinlik is how hard the place is to guess, nothing else** ([0017](../decisions/0017-difficulty-is-the-place.md)).
- **Long lists have numbered pages**, not endless scrolling. **A name wraps at its spaces**,
  never inside a word (`src/lib/fit.ts`).

## Feel

- **Phone first.** Big tap targets, one hand, nothing hidden behind hover.
- **Show, don't explain.** A colour, a glow, a shape or a sound says more than a sentence.
- **Small rewards:** every round names the street, the district and the nearest metro, and shows
  the district's face, so every round teaches something.
- **The first game teaches by showing:** a finger swipes over the street, the big key breathes,
  the map shows where to tap. Never again on that device.
- **Sounds are made on the spot** and soft: a pop for the pin, rising notes for stars, a short
  fanfare for a perfect round or a new best, a falling note (not a buzzer) for a far miss.
- Text is short and friendly, Uzbek first (Latin, with `o‘` and `g‘`).
- **Decent:** nothing a family in Tashkent would mind seeing ([players.md](players.md)).

The owner's test: play it as a 5-year-old would. Anything a child can't read at a glance gets a
picture, a colour or a motion instead of words. The game UI skills
([game-ui-frontend](../skills/game-ui-frontend/SKILL.md) first) carry the details.

## Before calling a design done

- Looks right on a phone and on a laptop.
- Looks right in light and in dark.
- Reads well in all three languages (Russian and English words can be longer).
- Every place named has its face; nothing on the screen is in another style.
