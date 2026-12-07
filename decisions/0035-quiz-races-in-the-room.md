# 0035 — Any quiz with friends: the same room races at it, each at their own pace, judged and timed by the server

- **Date:** 2026-12-07
- **Status:** accepted
- **Deciders:** the owner (P1111 3.6: "Do‘stlar bilan" on every quiz, the room on the Do‘stlar tab
  with the quiz chosen, the host may change its settings, the same questions for everyone, points
  for right answers and the time counted, judged by the server, the room's podium, and the street
  game no more complicated; the same day, O‘rganish's link carries the card); Claude for how

## Context

The owner, 2026-11-11: *"Two friends want to compare themselves, how good they are, and they will
play live … capitals or flags. But you don't have to mess up the room stuff … an option in the
learning part … they go to the room tab, and everything is set … We will give them points, and we
will also calculate the time when they finish it."* The quiz engine (decision 0029) runs a quiz
in the game and keeps the server for what quizzes are; rooms (Phase 5) play streets round by
round. Several choices remained where a reasonable person could have gone another way.

## Decisions

1. **The same room, holding a quiz; not a new kind of room.** "Do‘stlar bilan" opens the
   Do‘stlar tab: a host's own room between games takes the quiz (the friends in it stay); any
   other room is left for a new one. The room keeps its code, faces, invite, "Kodim bor",
   "BOSHLASH"; with a quiz set, "BOSHLASH" starts a race instead of streets. The room's map and
   rules stay for "Ko‘chalarga qaytish". On the server the race is its own file
   (`internal/room/race.go`) hooked into `Start`, the tick and the view; the street paths don't
   branch on it. In the game it is its own components (`QuizLobby`, `QuizRace`, Sinov's
   `QuizSession` in a race mode); `Room.svelte` only chooses.
2. **A race at your own pace, not lock-step.** Not everyone on the same question at once (a
   Kahoot): a 3-2-1, then the same questions in the same order (a fresh order every race), each
   player as fast as they can, with Sinov's clock per question. The others are live faces under
   the question, ringed by how far they are, with their ✓; who finishes first waits on a board.
   It is the owner's "calculate the time when they finish", and nobody waits on the slowest
   phone between questions.
3. **The server's clock, not the phone's.** Solo Sinov times each question on the phone and
   leaves the pauses out. A race's time is the server's, from the start to the player's last
   answer; it judges each answer by the shape tapped. The pauses after an answer are the same
   for everyone (a wrong one is a little longer, a fair cost); the network's delay is in it.
4. **Right answers, then time.** No speed points: the order is more right answers, then less
   time (as Sinov's best, decision 0029). A place on the podium is shared only when both are
   equal. The race ends when every racer still there has finished, or at its deadline (each
   question's clock plus 3 s, plus 5 s); what is unanswered then is wrong.
5. **What the host changes:** the level (‹ ›) and "Xaritada top" | "Nomini top"; the quiz itself
   is chosen on O‘rganish ("Do‘stlar bilan" again keeps the friends). A friend sees the card as one
   quiet line. Late joiners watch the race and play the next.
6. **What a race keeps** (changed the same day, below): no Barg and no Sinov best; its answers
   count toward what each player knows (decision 0029), as Sinov's do.
7. **O‘rganish's link is the card** (the owner, 2026-12-07: *"easy to share link and all configs
   in it"*): `/learn?at=toshkent&quiz=buses-toshkent&size=10` (and `kind=find|name`, except for
   buses). A link opened sets the switches once; every tap writes the link again; a quiz's ×
   comes back to the card as it was set.
8. **Every race is kept, question by question** (the owner, 2026-12-07, after playing it:
   *"players want to discuss about their mistakes … where did they make mistake and how much
   improvements are going … We need keep history of it so players after game talk about it"*).
   At its end a race is saved (`races`, `race_players`: every racer's pick and time for every
   question, their place) with each racer's previous race at the same quiz and size. Under the
   podium the questions in order, each with everyone's ✓ or ✗; a tap opens that question's small
   map, the right shape green and every wrong pick red with who picked it. The podium says "+1"
   and "−2 s" on last time (a race's time reads as a stopwatch; a tie shows tenths). On Profil "Poygalar" lists them; `/race/{id}` is one race for anyone with the
   link, to send to the group; "Xatolarimni o‘rganish" opens O‘rganish on exactly the places a
   player missed. Not a mix into street games' history: a race is a different thing (a quiz,
   not a map), and Profil is rebuilt in P1111 4.1 anyway.

## Consequences

- From the code reviews (2026-12-07): a quiz room needs no panoramas (it opens when Yandex's daily
  cap is spent; streets check it when they start); an answer names its race, so a late retry never
  lands in a rematch; the picks travel only on the podium, not with every live update; a finished
  race waits in the room's snapshot until Postgres has it; a race whose racers all left ends.
  Left open: a guest who signs in during a live race loses that race from their history (rare;
  the merge would have to reach live rooms).

- The duel (P1111 5.1) is a kind of room too; it can take the same shape (its own file, hooked
  into `Start`, the tick and the view).
- A player could read the questions' ids from the room's state before answering. Between friends
  that is accepted; rankings with strangers (5.2) are streets, not quizzes.
- After a race the next street game doesn't steer away from the streets of the one before it
  (a race clears the last game's rounds).
