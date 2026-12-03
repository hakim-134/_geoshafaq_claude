# 0032 — The world: up from Uzbekistan on the same map; the whole world in two steps; flags and capitals asked on the country's shape; tiny countries as dots

- **Date:** 2026-12-03
- **Status:** accepted; point 1's "always named" home changed by [0033](0033-every-map-zooms-names-by-room.md)
- **Deciders:** the owner (P1111 3.4: "basic things", by continent and then the whole world,
  flags, capitals, small countries easy to tap on a phone, Uzbek first); Claude for how

## Context

P1111 3.4 puts the world's 195 countries on O‘rganish, on the quiz engine of decision 0029. The
data was checked in 0.4 ([research/P1111-world.md](../research/P1111-world.md)): the UN's list and
map, Natural Earth's shapes, CLDR's names, Wikidata's capitals, flag-icons. Several choices
remained where a reasonable person could have gone another way.

## Decisions

1. **Where the world lives: up from Uzbekistan, on the same map.** Not a second map, a tab or a
   switch. On O‘rganish only, Uzbekistan's root gets the corner square every inner level has:
   Uzbekistan inside Asia, "Osiyo" under it. A tap goes up to Asia (48 countries, Uzbekistan among
   them, outlined and always named: the way home), Asia's square ("Dunyo") up to the world (six
   continents). A tap on a continent goes in; in a continent a tap names a country (with its flag
   on "Bayroqlar", its capital on "Poytaxtlar"), and a tap on Uzbekistan goes back home. The
   squares are named after where they lead, and no map sits under its square (the taste review:
   "Dunyo" that opened Asia, and Turkey under the square). The owner's rule "one
   map, one behaviour" (a tap goes in, the square goes up) holds all the way. O‘yin and Do‘stlar
   keep "no way up": the world is for learning only. The world's frames don't share coordinates
   with Uzbekistan's (other projections), so between the two the camera jumps and the map fades
   in; between the world and a continent it glides.
2. **The whole world in two steps** (the continent, then the country), as "Barcha tumanlar" does
   for districts, instead of one world map with pinch-zoom: on a 390 px phone 140 of the 195 are
   under 12 px. Knowing the continent is half the answer.
3. **21 quizzes:** for each continent and for the world, "Davlatlar", "Bayroqlar" and
   "Poytaxtlar" (`countries-<area>`, `flags-<area>`, `capitals-<area>`), biggest country first;
   on the world the continents take turns. A flag (`flag-fr`) and a capital (`capital-fr`) are
   known apart from the country (`country-fr`), and asked on the country's shape (the item's
   `place`): find it shows the flag or the capital in the question pill; name it lights the
   country and offers flags or capitals as keys. Israel and Palestine have no capital question
   (the UN has not settled Jerusalem); they stay on the map.
4. **Tiny countries are dots, not rings or an inset.** A country under 10 px on screen is also
   drawn as a 10 px dot in its own colour (how an atlas draws a microstate), hit directly.
   Research 0.4 proposed 22 px rings and a Caribbean inset; the owner's "no rings" for the map
   (2026-12-01) and "one map" ruled both out. Where dots crowd (the Caribbean, the Gulf, the
   Levant) the quiz's first tap zooms in, as on Uzbekistan's map; but on a continent a finger
   right on a big country with no dot under it picks that country at once (Kazakhstan,
   Saudi Arabia: found in play, where the crowd zoom wasted the first tap). Uzbekistan keeps the
   crowd zoom unchanged: there a town often lies inside its district.
5. **Their own tables, not places**, like the mahallas (decision 0030): `world_features`, loaded
   from `data/world/` (in git: public domain, CLDR's licence, CC0) by `shafaq-tools world`. The
   drawings are the existing `/v1/places/{slug}/map` and `/face` for `dunyo`, the continents and
   `country-<a2>`; the world never becomes a panorama place, a game place or a pick. They are
   drawn once per process (warmed at start) and cached a day.
6. **On the world map a continent keeps only its own pieces.** A country joins its continent's
   tile with its largest piece, the pieces within about 200 km of it and the pieces inside the
   continent's frame; the rest (French Guiana, Réunion, the Canaries, Svalbard) is plain ground,
   so a tap on South America never opens Europe. Russia's mainland stays in Europe, as the school
   atlas groups it. On a continent's map a country cut by the frame (Russia on Europe's) fades
   out just past it instead of ending in a straight line, and the neighbours' land fades out
   inside the frame: the taste review saw both as hard edges.
7. **Names** are the drafted CLDR short forms ("Amerika Qo‘shma Shtatlari", "Kot-d’Ivuar");
   31 of them wait for the owner's eye (research/P1111-world.md). Flags are flag-icons 4:3, served
   by the game from `static/flags/`.

## Consequences

- A whole-world quiz without two steps (pinch-zoom on 195 shapes) waits until someone asks.
- The credits line names Natural Earth, flag-icons and Unicode CLDR; `THIRD_PARTY.md` in both code
  repos carries the notices.
- Buses (3.5) and races (3.6) build on the same engine: a quiz is a catalogue entry with items
  and a drawing.
