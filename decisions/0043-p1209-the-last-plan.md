# 0043 — P1111 is closed; P1209 is the last plan before release

- **Date:** 2026-12-09
- **Status:** accepted
- **Deciders:** the owner ("Basically, LGTM" on P1111; the metro and the wide map, "a final plan
  after all. After this we will release and we will keep going as we go"); Claude for the plan

## Context

P1111's 15 sessions and the three tasks of review 2026-12-08 are in `main`; a check of the code
on 2026-12-09 found nothing missing (type check and tests clean in both repos). Decision 0022
had fixed P1111 as the finish line: nothing new until it was done. The owner then gave two last
things: the metro on O‘rganish, and a map that runs to the screen's edges when zoomed.

## Decisions

1. **P1111 is closed.** Its open bits (the taste review's points from 6.1, the 31 Uzbek country
   names, small "Left:" notes in 1.3 and 2.1) are done as the owner plays, not planned.
2. **[P1209](../plans/P1209.md) is the last plan before release**, in three sessions: the metro
   (two), the wide map (one). Nothing else is added to it; a new idea goes to its §5. Then
   release (P1028 Stages 5 and 7), and after it the game grows as players play.
3. **The wide map is a try**: built on its own branch with a switch to compare, merged into
   `main` only on the owner's word. The owner's "push" pushes that branch, without merging it.
4. **The metro has four lines**, the Circle line included (the owner thought three), and six
   quiz steps: the owner's five plus "Bekatni top", the basic find-the-place step every map quiz
   has.

## Consequences

- CLAUDE.md, the README and the roadmap point to P1209 as the order now.
- Release waits only for P1209 and the owner's purchases ([before-launch.md](../product/before-launch.md)).
