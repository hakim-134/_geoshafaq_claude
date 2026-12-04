# 0033 — Every map zooms; names appear where they fit; a page with a map never scrolls

- **Date:** 2026-12-03
- **Status:** accepted; point 3's "never in a quiz" narrowed by [0034](0034-buses-on-tashkents-map.md) to "never where a name is the answer"
- **Deciders:** the owner ("every map being zoomable … names of places appear when there is
  enough place … I don't want any page-with-map being scrollable"; "not exactly like Google
  Maps … if a user zooms in, no need to go into it"; Profil: the map on top, the list scrolls
  under it); Claude for how

## Context

After 3.4 only the continents' maps zoomed (pinch, wheel). Uzbekistan, the regions, Tashkent
and the mahallas didn't, and a swipe on them scrolled the page. Uzbekistan's own map showed no
names; the others placed names once, at the whole view, so going close never showed more. On a
390 × 844 phone the map was 256 px tall with ~200 px empty under it; on a 360 × 640 phone
O‘yin, Do‘stlar and O‘rganish scrolled by 40–150 px; Profil scrolled ~580 px round the old
place map (name pills with lines). Decision 0016 had already said a small place is read by
zooming, "one pinch away"; that was lost when the tabs moved to one map.

## Decisions

1. **Every map of borders zooms**, at every level and on every tab: pinch and drag on a phone,
   the wheel or trackpad on a laptop, from the whole place in until the smallest part is about a
   fingertip (4× to 24×). The place can't be dragged away. The "−" key brings back the whole
   place. Yandex's guess and result maps already zoom; the small place pictures (faces) stay
   pictures.
2. **Zoom is only "look closer".** It never goes into a place or up a level; a tap does that,
   as before (the owner: "too much … no need to go into it"). The levels and the square stay.
3. **Names appear where they fit**, like an atlas: each place's name shows from the zoom at
   which it fits whole inside its own shape, the bigger place first where two meet, the same size
   on screen at every zoom, fading in when the fingers stop, never jumping. Zoomed in, a place whose
   middle is off screen is named in the part that is in view. Uzbekistan's own map now has names
   too. **Never in a quiz**: there a name is the answer. On Asia's map "O‘zbekiston" follows the
   same rule (changes 0032 point 1, "always named"): standing above its shape it lay inside
   Kazakhstan and taught the wrong place (the taste review); the thick outline marks home.
4. **A page with a map never scrolls up and down**: the map takes all the height left, and the
   rest is made compact on small phones (only a phone in landscape, under ~560 px tall, may
   scroll). On Profil the header and the map stay put and the list scrolls in its own panel under
   it; Profil's map is the shared map, and the old place map (`PlaceMap`, `CityMap`) is gone.
5. **The page itself never zooms** (`user-scalable=no`, and `touch-action: pan-x pan-y` on the page
   for iPhone): a pinch beside a map zoomed the whole page and let it pan, the scrolling this
   decision bans. The maps and Yandex's own map and panorama keep their pinch. On a phone the map
   runs the screen's full width, and zoomed land fades out at the map's edges instead of ending in
   a straight cut.

## Consequences

- One map component does all of it (`Atlas.svelte`); a new map (buses, new mahallas) gets zoom
  and names for free.
- Name placing is the part that breaks quietly (a long Russian name, a thin district): check
  each level zoomed in, in all three languages, when a map's data changes.
- P1111 session 12 (Profil) starts from the fixed-map layout.
