# Ideas for later

Things the owner wants to keep in mind for after v1.0. **Notes, not plans:** nothing here is
built until the owner says they truly want it. Then it gets thought through and planned like
P1111 and P1209. Numbered in the order the owner gave them. Each idea starts with the owner's own words.

## 1. Teaching, not only quizzes (the owner, 2026-12-10)

*"Currently our learning tab is basically about quizzes … It doesn't try to teach. It tries to
quiz the learners, and they learn about those places from the quizzes. It's actually good, it's
pretty nice, and for most cases it's gonna be suitable. But in the future we might want to make
something that actually focuses on teaching, not just quizzes. There isn't any teaching part
right now. There is a thing called learning (O‘rganish), but it is also a quiz. It's not an exam,
but it's a quiz."*

**The point:** O‘rganish teaches only by asking. Its "learn" mode (O‘RGANISH, as against SINOV)
is a gentler quiz, not a lesson. One day the game could also **teach first**: show and tell
about a place before asking about it.

**To think about when it's planned:**
- What a lesson is here: a place shown on the map with what makes it itself (its shape, its
  neighbours, a few facts, pictures; see idea 2), then the quiz to check it.
- Show, don't type: it must stay visual, as the game is (the owner: *"I'm a really visual
  person"*).
- How it fits round the quizzes, which stay: a lesson before a level, or a place's own page.

## 2. Metro stations in pictures (the owner, 2026-12-10)

*"I want it to be more practical. Currently it's really good, I love it. … For each metro station
we're gonna have pictures: maybe 2 to 4 of its outer look, the entrance from outside, and 2 or 3
from inside: the roof, the hallway, a wall, the structure, how it feels, how it looks. It's gonna
help our players feel they've actually been there when they go there. It's not just names and
map positions: it's a place they know, because they've seen pictures. They can tell the metro
station just by looking at its picture. It makes it more practical in real life. … I think it's
gonna be a cherry on top, maybe even greater than that."*

**The point:** a player who has learned the metro should recognise a station when they stand in
it, or at its door. Per station: **2–4 pictures from outside** (the entrance) and **2–3 from
inside** (the hall, the ceiling, a wall: what makes it itself). Tashkent's stations are each
built differently, so they can be told apart by eye.

**To think about when it's planned:**
- Where the pictures come from: our own photos taken at the 50 stations (check the rules on
  photographing in the metro first), free-licence photos (Wikimedia Commons has many, credited),
  or later players' own. Yandex only for the map: the pictures are a separate thing to decide
  ([decision 0012](../decisions/0012-yandex-map.md)).
- How they're used: on a station's tap on the card, in the reveal after an answer, and as a quiz
  step of its own: "Bu qaysi bekat?" from a picture.
- It was already noted in P1209 as "a project in itself" (taking our own, or a licence).

## 3. Play from the keyboard, on a desktop (the owner, 2026-12-10; in mind from the project's start)

*"I wanted to make it easily accessible. We have buttons, we have quizzes. I want just clicking
on the keyboard: let's say we have numbers 1 to 4, and by just pressing the numbers on the
keyboard, without using the mouse, the player does the clicking. A mouse is not easy for getting
the job done quickly. … And two more keys: Enter and Space. Those will act like approving, like
clicking the primary button: the next question, or approving what I have selected. … I wanted to
give our players quick and fast ways of playing. A lot of such games use such quick things."*

**The point:** on a desktop or laptop, a quiz played without the mouse, fast. **Desktop only**
(the owner: *"this is about desktop; it is not possible on mobile"*): a phone is played by taps
and stays as it is. **1, 2, 3 … pick the keys** in
order (the answer keys under the map: names, lines, bus numbers); **Enter and Space press the
main button**: Tasdiqlash (confirm what is selected), Davom etish, the next question.

**What is there today:** the street round already takes keys (Space guesses, H the hint, R back
to the start, M the map, Esc closes it). The quizzes, the cards and the races take none.

**To think about when it's planned:**
- Each key shows its number, small, so a player sees which to press, on a laptop only (a phone
  has no keyboard).
- Quizzes tapped on the map (find it): the keys can't pick a place, but Enter and Space can still
  confirm and go on. Tartib's names and Qo‘shnilar's six keys take numbers too.
- The same keys everywhere the game asks a question: learning, Sinov, races, the street round.

## 4. More languages for foreigners living in Tashkent (the owner, 2026-12-12)

*"I see a lot of Indian people, some Pakistan people … maybe some Chinese people even … they are
students, they are working here, they are people who want to learn about our places since they
are currently living here … should we add those languages as an option? … On the other hand I
think all of them know English … if they have knowledge of English, we already have English, so
we might not need that."*

**The point:** foreigners who live in Uzbekistan are real players for the game: they need to
learn the city, the metro and the buses. The question is whether they need the game's words
(not the place names) in their own language, or whether English is enough.

**What the research found (2026-12-12, state statistics committee, 2025):**
- About **250 000 foreigners live in Uzbekistan** long-term: some 36 000 with work permits and
  24 000 students.
- **Students who came in 2025: 39 700.** India 17 241 (43%), Turkmenistan 9 349, Tajikistan
  2 904, Pakistan 1 779, China 1 428. The Indians and Pakistanis are mostly medical students
  taught in English; English is an official language in both countries.
- **Visitors in 2025: 11.7 million**, most from the neighbours (Kyrgyzstan 3.3 m, Tajikistan
  2.7 m, Kazakhstan 2.7 m, Russia 1 m, Afghanistan 0.5 m), then Turkmenistan, China (0.28 m),
  Turkey (0.17 m), India (0.08 m). Uzbek or Russian already reaches the neighbours.
- **The only group English doesn't reach well is the Chinese**, and they are few, mostly on
  short work or business stays.
- The game has 506 strings in each language today; English has all but 2.

**Verdict for now: English is enough.** A new language costs little to translate but adds to
every later change, and every screen must be played in it.

**To think about when it's planned:**
- **Measure first** (the owner liked this, 2026-12-12: *"I like this idea"*): from the release
  on, count visitors by browser language (zh, hi, ur, tr, fa). Add a language only when one
  shows up in real numbers. Chinese is the likely first. It's built with the launch, not before
  ([deploy.md](../work/deploy.md#7-yandex-key)).
- What reaches these players more than a language: English that reads naturally on every
  screen, and the game shared where they gather (student groups at the medical universities in
  Tashkent, Samarkand, Bukhara).

## 5. Famous places, the *orientir*s of Tashkent (the owner, 2026-12-15)

*"I want famous places next to metro stations. Just like metro stations, it will have pinned
locations. … It's like quizzes, and I want it to also include pictures: more than one, 3, 4 or
maybe even more. … The people who come from abroad or from the regions need to know this too. We
need to make our product useful for them. … They go by taxi, they communicate with people; of
course they will need to name places. I would like very famous places, very high buildings, close
to main roads, crossing roads. We have something in Uzbek called 'orientir': a place well known,
maybe historical, old enough that many people know it; they say that place, it's close to where
they want to go, and the conversation goes on. … I'm truly seeing value in it."*

*"In the GeoGuessr part of our game, in Tashkent, I also want to add famous places."*

*"Make it possible to learn them by district. Let's say I live in Yunusobod: I start learning my
own place first, then my workplace maybe, and the places I want to go. There are a lot of famous
places."*

*"Give each one a score of how famous it is. No need to show it to the users, just keep it in the
database."*

**The point:** in Tashkent a place is found by its **orientir** (Russian *ориентир*; in Uzbek
*mo‘ljal*): the well-known thing next to it. Addresses are given that way ("mo‘ljal: Alay
bozori"), and a taxi driver asks for one before the street. Someone new to Tashkent, from abroad
or from a region, doesn't know them yet, so they can't say where they're going or follow where
they're told. The game can teach them: a new section on O‘rganish **next to the metro, built
like it**, with places pinned on the map, quizzes, and **3–4 or more pictures** of each, so the
place is known by sight. What counts as one: famous and seen by everyone (tall buildings,
bazaars, big squares and crossings, places on the main roads, old and historical ones).

Three more parts of it:
- **By district** (*tuman*): a player starts with their own district (where they live), then
  where they work, then where they want to go.
- **A fame score** for each place, kept in the database, never shown: the most famous are
  learned first, and the score can set a quiz's level.
- **In the street round** (Tashkent): rounds that land near famous places.

**To think about when it's planned:**
- Where the list comes from: OpenStreetMap (landmarks, bazaars, malls, squares), Wikipedia and
  Wikidata, the *mo‘ljal*s that Tashkent's adverts and delivery addresses use most, and the
  owner's own eye as the final check. Start with the best-known ~100, then go deeper district by
  district.
- How the fame score is set: e.g. how often a place is used as a *mo‘ljal*, its Wikipedia pages
  and their views, and the owner's word; one simple scale.
- The pictures are the same question as the metro's (idea 2): where they come from and under
  what licence. One answer for both.
- It meets idea 1 (teaching): a place's card with its pictures and a line about it is a lesson
  before the quiz.
- The districts and their borders are already in the game; a place sits in its district, as a
  metro station sits on its line.
- In the street round: rounds placed at panoramas near a famous place, and maybe the reveal
  naming the nearest famous place (*"you were by Chorsu"*). Each round still spends the
  Yandex key.

**Which places, added (the owner, 2026-12-15, by voice):** *"Some universities, not ones that
just came out, because not all people may know them. Try to get the older and well-known ones.
This is important. For famous places take bazaars too: we always go to the market, pretty much
all of us go to a big market, it's a very common thing here. And popular places people like to
go: some parks and stuff. Things that are typical for the ages between 15 and 40."*

So the list also holds: **the old, well-known universities** (not the new ones), **the big
bazaars** (everyone goes to one), and **the popular parks and places people go out to**. The
measure is what a person of **15 to 40** in Tashkent knows and goes to.

## 6. From A to B by bus, between famous places (the owner, 2026-12-15)

Said by voice and typed by Gboard, so a few words below are best guesses, marked [ ].

*"I want to add something to the buses [part]. There will be given two points, point A and
point B, from famous places, so they know those places. They will be given options of buses,
maybe, I'm not sure. Basically they need to find buses that connect those two points."*

*"In this I want you to be a little bit nice. Don't be like a strict, bad math teacher; be like
a nice, understandable English teacher. Sometimes people walk: walking one or two bus stops is
okay, sometimes they do. So we shouldn't [mark those as wrong]. We need to keep it 'fair
enough'."*

*"Keep them, and if a player chooses them, it's not as green as the main answers, but it's not
red, wrong."*

*"Keep it in comments too, so CC will understand when we add new buses and famous places."*

**The point:** today the buses quiz shows a route and asks "which bus is it?". This one is the
question a person really has: *I'm at Chorsu and need to get to Alay bozori: which bus?* The
two ends are famous places from idea 5, so the player knows where they are; the answer is a
bus that links them.

**Marked like a kind teacher, not a strict one.** Three kinds of answer:
- **Green, right:** the bus stops at (or next to) both places.
- **"Fair enough", a soft colour, not green and not red:** the bus gets you there if you
  walk **one or two stops** at either end. People do that; it isn't wrong.
- **Red, wrong:** the bus doesn't go there, or the walk is longer than that.

**Written down in the code, for later:** the rule (what is green, what is "fair enough", how
far a walk counts) is kept as a plain comment next to where it is worked out, so whoever adds a
new bus or a new famous place later knows how the answers come out.

**To think about when it's planned:**
- **The answers are worked out from the data, never typed in by hand:** each bus's stops and
  line, each place's point. Then a new bus or a new place gives new right answers by itself,
  and the comment says how.
- **How far is "one or two stops":** Tashkent's stops are a few hundred metres apart, so about
  up to a kilometre on foot, or simply counted in stops. One number, set by playing.
- **How the player answers.** The owner's lean (2026-12-16), not final: the player **picks one
  bus**, sees right or wrong, and then is shown **the other buses that would also be right**.
  Settled when it's built, in a lab page where the owner tries the ways and picks (the owner:
  *"lab also looks good"*).
- **One bus only, for now** (the owner, 2026-12-16: *"for now one bus is enough, later maybe"*):
  a question is only a pair of places that one bus links. Trips with a change (ride one bus,
  get off, take a second) come later, if ever, once one bus has been tried.
- **The 23 buses we have** link only some pairs of places, so the quiz asks only pairs that at
  least one of our buses links. More buses make more questions (already waiting:
  "More buses" in [P1111](../plans/P1111.md)'s later list).
- **The stops:** the walk is counted in stops, so every bus needs all its stops, not only the
  main ones; check the four lines we drew ourselves (131, 116, 67, 115).
- **Needs idea 5 first:** the famous places with their points on the map.
- **The metro's "from A to B: where do I change?"** (below) is the same kind of question; one
  design for both.

## Smaller ideas waiting since P1209

| What | Why it waits |
|---|---|
| Typing station names from memory (Metro Memory) | Strong, but slow on a phone in Uzbek; after release, if players ask |
| From A to B: where do I change? | A route planner is a new kind of question; Kesishmalar teaches the basics |
| New lines (Mingo‘rik – Janubiy vokzal, "New Tashkent") | Added when they open |
| The taste review's open points from P1111 6.1, and the 31 Uzbek country names | As the owner plays |
| The taste review's points not taken on 2026-12-10 ([reviews/20261210-p1209.md](../reviews/20261210-p1209.md)) | The owner liked the metro as it is; on the owner's word |
