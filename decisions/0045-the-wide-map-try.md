# 0045 — The wide map, a try: the map is the table, the page floats on it

- **Date:** 2026-12-10
- **Status:** a try, on branch `cld20261209_wide` only; it reaches `main` only on the owner's word
  that it stays ([decision 0043](0043-p1209-the-last-plan.md))
- **Deciders:** the owner (P1209 §1: *"the whole table is the map, and on that table some physical
  floating buttons"*; *"by default … it should look same … when you zoom in, it goes kind of
  out"*; *"don't overcomplicate it"*); Claude for how

## Context

In the mahallas the names crowd, and zoomed in the map's box is too small to read them (P1209 §1).
P1209 2.1 asked for the land to run to the screen's edges once zoomed, round the page's text and
keys, with a switch so the owner can compare. Built, it gave the laptop more names (Mirzo
Ulug‘bek zoomed: 19 → 25) but the phone **none**: on O‘rganish the card is a solid panel over the
lower half and the map's box already runs the full width, so the land only gained thin strips.

## Decisions

1. **A switch on this branch:** Sozlamalar → "Xarita: Odatiy | Keng", kept per device
   (`sg_map_wide`), Keng by default here. Odatiy is today's code path, unchanged.
2. **One component** (`Atlas.svelte`, `maps/wide.ts`): in Keng the drawing and its names live on a
   full-screen layer behind the page; the map's box stays where it is as the frame its rest view
   fits, so the camera maths and every page's layout are unchanged. **At rest Keng is
   pixel-identical to Odatiy** (phone, light and dark; laptop within text smoothing).
3. **The page lies on the map like objects on a table** (after the taste review: feathered margins
   and glow rings read as holes and smudges). What has a body (a card, a panel, a key, a list)
   sits straight on the land with its own shadow; bare text and icons get one solid tile per group
   (neighbours merged), in the ground's own colour with 24 px corners and the panels' shadow, shown
   only while land is under it, so rest is unchanged. The page's boxes are found by walking it, with
   small markers where a group or a key needs naming (`data-map-group`, `data-map-key`). A tap on a key or text is
   the page's; on the land, anywhere on screen, the map's. Names use the whole screen, never under
   a key or text. "−" returns to rest. Not in a quiz's small review map, a place's face, a round,
   or a page that scrolls (a phone on its side). The caption bubble stays in the frame.
4. **On a phone the panel folds while zoomed by hand** (the closest thing to the owner's aim there):
   after a pinch, wheel or drag-zoom, the panel under the map keeps only its main row (`data-fold-keep`):
   O‘yin's O‘YNASH, Do‘stlar's BOSHLASH, O‘rganish's O‘RGANISH | SINOV, Profil's O‘yinlarim, each
   working in one tap; "−" brings the whole panel back (the review: a title row left the main
   button hidden, a street two taps away). Never when the camera moves by itself (a tapped station or place
   framing itself, a reveal), never in a quiz, a race or a round. Mirzo Ulug‘bek's mahallas on a
   390 px phone: names at 3× 2 → 5, at 6× 5 → 11.
5. **Speed** (headless Chrome as a phone, CPU 4× slower, 3 runs; no GPU, so Keng against Odatiy,
   not a real phone): a drag draws 54.6 frames a second in Keng against 39.4 in Odatiy, a pinch 41
   against 30, paint 18 against 25 ms a frame. Keng is faster because zoomed in it drops the land's
   12 px glow (kept at rest) and fades with a still layer instead of a mask.
   `scripts/playtest/pan-speed.ts` measures it again.
6. **Tried and not kept:** a soft milk backing behind the panels: it smeared the land up to the
   card's edge; feathered ground-coloured margins: holes and smudges (the taste review).

## Consequences

- If the owner keeps it: the switch and the Odatiy path go, and the wide map is the one map; a
  new page needs nothing (its panels are found), except the fold's markers (`data-fold` on a panel
  under the map, `data-fold-keep` on its main row) and a group marker where text belongs together.
- If not: the branch is deleted, nothing reaches `main`.
