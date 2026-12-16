# Shafaq Geo — brief for Claude

Shafaq Geo is the owner's own game: you land on a street in Uzbekistan, look around, and
guess on the map where you are. Alone, or live with friends. Mostly played on phones.

**Players read its name as "GeoShafaq"**, one word, "Geo" first (the owner, 2026-11-13). The
folders, the repos and these files still say "Shafaq Geo"; in the game itself the name is
GeoShafaq.

P1111 (November–December 2026) finishes it as **four tabs round the map of Uzbekistan**: O‘yin
(play, alone or a duel with a stranger), Do‘stlar (rooms and duels with friends), O‘rganish
(learn the regions, districts, mahallas, the world, Tashkent's buses) and Profil. What
"finished" is: [P1111.md](plans/P1111.md). **P1111 is done** (the owner's "LGTM", 2026-12-09).
**This is v1.0** (the owner, 2026-12-10, [decision 0046](decisions/0046-v1-0.md)):
[P1209](plans/P1209.md)'s metro on O‘rganish and the owner's review fixes are in `main`, tagged
`v1.0`. Its wide-map try is not; it waits on its branch for the owner's word. **Next is release**
([before-launch.md](product/before-launch.md)).

> The owner's general rules are in `~/131/github.com/abdullayevsherlock/_abdullayevsh_claude/`. Where they
> differ from this brief (git, keys, Docker), **this brief wins in this project**.

## The owner here: a CEO who tests the product

- **A pet project with real hopes.** Today fewer than 10 people play, all friends. The hope
  is a product thousands use (`PLAN.md` aims at 10 000 online).
- **The owner does not read code here.** They are the CEO and the designer: they open the
  game in the browser, on the laptop and on the phone, play it, and decide "is this what I
  wanted?". That is the test that counts.
- **So work is done when it runs:** up in the local Docker and played by you in the browser
  (phone size, light and dark). Then report in product words: what changed, the link, what
  to try. No code tours.
- **Don't get stuck.** Nothing under "Full access" needs a question. Ask about the product,
  not about permission.

More: [owner.md](product/owner.md).

## Full access

The owner, 2026-10-24: *"You have all access to Git, like databases, Docker, containers,
code, secrets, API keys, everything."* *"Privacy is no matters here … What matters is making
the product."* *"When I say git push, you need to push to main branch, simple."* There are no
real secrets here: no players' data yet, only development keys.

| Area | Without asking, Claude may | Details |
|---|---|---|
| Code | read and change everything under `~/131/github.com/hakim-134/` | [access.md §1](work/access.md#1-code) |
| Git | read-only git any time; on **"push"**, commit and push `main`; queued tasks on their own branches, pushed ([decision 0037](decisions/0037-queued-tasks-on-branches.md)) | [access.md §2](work/access.md#2-git) |
| Keys | read and use every key and password of this project, and show them in chat. They only stay out of git | [access.md §3](work/access.md#3-secrets-and-keys) |
| Docker | build, run, recreate and remove Shafaq's own containers and images | [local.md](work/local.md) |
| Databases | in the shared `postgres`: create, migrate, fill, reset and drop the `shafaq_*` databases; in the shared `redis`: database 1 | [local.md §2](work/local.md#2-the-shared-postgres-and-redis) |
| The rest | install packages and tools, search the web, test the game in Chrome | [access.md §5](work/access.md#5-everything-else) |

Still the owner's call, asked in one line: spending money; the live server once it exists;
the owner's other projects on this laptop ([access.md §6](work/access.md#6-still-the-owners-call)).

## The owner's words

| The owner says | Claude does |
|---|---|
| **"push"** (also `p2r`, "git push") | commit the uncommitted work in the repos here and push `main`; on a queued task's branch, merge it into `main` ([access.md §2](work/access.md#2-git)); P1209's wide-map try is pushed on its branch, never merged until the owner says it stays ([decision 0043](decisions/0043-p1209-the-last-plan.md)) |
| **"docker up"** (also "update docker") | rebuild and restart the two local containers from the current code, play it once, give the links ([local.md §3](work/local.md#3-docker-up)) |
| **"steve jobs"** | the taste review of what runs now, in a fresh agent ([skills/steve-jobs](skills/steve-jobs/SKILL.md)) |
| **`+w/b&as`** (added to a task; only then) | with before & after screenshots: photograph the game before the first edit; the task ends with one page of what was asked and every change, before next to after ([skills/before-after](skills/before-after/SKILL.md)) |
| **"do P1209 1.2"** (or "do P1111 3.2", "do P1028 2.1", "do 3.2") | that task from [P1209.md](plans/P1209.md) (or [P1111.md](plans/P1111.md), [P1028.md](plans/P1028.md), or `PLAN.md`); tick it there and update [roadmap.md](roadmap.md). A P1111 or P1209 task is done the way [P1111 §4](plans/P1111.md#4-how-each-session-works) says |
| **`schtodo 01:00`** (also `now`, `weekend`, `off`, `status`, `log`; or "add X to schtodo") | the scheduled to-do: queued tasks run while the owner is away, one per run, each on its own branch made from the last one's, pushed; the owner reviews them later ([decision 0037](decisions/0037-queued-tasks-on-branches.md)). The queue and its settings: [schtodo.md](schtodo.md); the rules: `_abdullayevsh_claude/skills/schtodo/SKILL.md` |

## Who plays

People of Uzbekistan, most of them Muslims: honest, simple, sincere people who want to grow
and keep away from what is wrong. The game is **not religious** and never mentions religion,
but it stays **decent and clean**: no gambling, nothing vulgar, no tricks.
More: [players.md](product/players.md).

## Why it exists

**The owner wanted to learn geography, found GeoGuessr, and wanted to play it in their own
country.** Google barely covers Uzbekistan; Yandex covers it widely. The owner, 2026-11-11:
*"I knew I'm not alone … who doesn't know his country well enough, just lives, goes to work …
But life is more than that. You should be curious about your country."*

- **For all Uzbeks**, *"a lot of people, not just my friends"* ([players.md](product/players.md)).
- **Show, don't type.** *"I'm a really visual person. I want to represent and show things."*
  Shapes on a map are remembered; lists of names are not. So our map of borders is the heart
  of every screen, and a place's face is its **place-in-parent** picture: the parent's whole
  shape with the place filled in ([P1111 §5](plans/P1111.md#5-the-three-building-blocks)).
- **Useful in life.** Where Buxoro is, which district is which, where bus 67 goes. Uzbekistan
  goes deep (*"it's our nation, it's our place"*); the world gets the basics.
- **Tashkent first**, the city the owner lives in: real main streets they can later drive or
  take the bus to. Not yards, villages or the outskirts.
- **Rivalry between people who know each other.** Friends first, strangers for rating second.

The owner's own words, whole: [P1111-owner-words.md](plans/P1111-owner-words.md). New ideas should
serve these. **Until release, nothing new is added** (decisions [0043](decisions/0043-p1209-the-last-plan.md),
[0046](decisions/0046-v1-0.md)); a new idea goes to [ideas.md](product/ideas.md), as a note, until the owner truly wants it. Small things found by playing are done as they come.

## What the owner cares about

- **Its own game, not a copy.** It grew out of BeloGuessr (a Belarus game). The first
  version felt "copied and low-effort"; the owner wants it done "our own way".
  Keep the credit to BeloGuessr, but nothing else Belarus-shaped.
- **Feels like a game, not a form.** Clear, quick, fun. The owner's own example: a red glow
  at the screen edges when time runs low, "like low health in a game".
- **One thing at a time** (Steve Jobs's way): one screen, one job, one main button. Fewer
  things, each one right; when a new thing replaces an old one, the old one goes.
- **Easy to understand.** A friend should be able to play without being told how.
- **Made for friends.** Sharing a room, a result or a picture should be one tap.
- **Uzbek first**, then English and Russian.
- **He chooses by trying, not by reading.** For a question of taste (a look, a layout), give
  him a page where he switches the options himself and picks; one finished design to say yes or
  no to is the slow way (2026-11-13).
- **One map, one behaviour.** A map never leads to another page with another map: a tap zooms
  in, in place, and what is round the map stays where it is.
  **One map for the whole game** (2026-12-01): the same plain map on every tab, places drawn as
  they are (no rings, no hatching, no stars); Tashkent city is reached through Toshkent viloyati.

Look and feel: [design.md](product/design.md). The owner chose the look in a look lab, Turquoise tile
with M PLUS Rounded ([decision 0024](decisions/0024-look-chosen-in-a-lab.md)); since 2026-11-20
it is on every screen, and every place is shown by its face, place-in-parent, never by a sign
or a banner ([decision 0025](decisions/0025-place-faces.md)). The tokens and the kit are in
`geo-shafaq/src/app.css`, its header listing every class.

## How to work here

- The owner builds **both** the game pages and the server here. Frontend work is real work.
- Short, plain answers. One recommendation, not a list of options.
- **If an idea is hard, say so and offer the closest thing you can do.** Don't drop it,
  don't force it.
- Keep it simple while it is still "just an idea". No extra machinery.
- Try every change the way players use it: on a phone, in light and dark.
- **P1111 sessions have one lead and many hands** (the owner asks for Fable; Opus led
  sessions 12–15, as Fable needs paid credits on this account): the lead
  decides, briefs and checks by playing; Codex builds; Opus agents only for taste or what
  Codex didn't crack; Sonnet agents do the plain work ([P1111 §4](plans/P1111.md#4-how-each-session-works)).
- **Codex is the default subagent; save Claude tokens, then time** (the owner, 2026-11-23/24;
  decisions [0026](decisions/0026-codex-and-lean-sessions.md), [0028](decisions/0028-codex-default-subagent.md)):
  - **Codex** (OpenAI's plugin, on the owner's ChatGPT Plus, plentiful) does all the code
    work a brief can carry: builds, fixes, tests, digging, a review of every task; slices in
    parallel in the background. Always `gpt-6.2-astra`; effort `medium` if easy, `high` if
    typical, `xhigh` if a little harder or more. Claude leads, designs, plays the game,
    reviews taste and writes this knowledge base. How: [codex.md](work/codex.md).
  - **Codex's context is `AGENTS.md`** in `geo-shafaq` and `api-geo-shafaq` (its `CLAUDE.md`):
    a brief carries only the task. When a rule Codex could break changes, change both files.
  - **Claude's own final review, not Codex's**, just before the report: the whole change
    against what the owner asked ([codex.md](work/codex.md#after-codex)).
  - **The steve-jobs review: one full round, then one re-check of its musts**, on the touched
    journeys. More only on the owner's "steve jobs".
  - **Screenshots are read by agents**, not in the lead's session.
  - **`+w/b&as` only on the owner's word.** Claude never adds it.
  - **Knowledge goes into this knowledge base, not a long chat:** write a finished task down
    first, then a new session can start small. Read big files in parts.

## Domains

| What | Address |
|---|---|
| The game | `geo.shafaq.uz` |
| The server (the game API) | `api.geo.shafaq.uz` |

These are the current domains. They may change later, or may not; the owner hasn't
decided. So keep them easy to change: don't spread them around, and mention them when a
change would make a later rename harder.

## A few firm rules

- **Keys never go into git.** The repos are public; bots that scrape GitHub would burn the
  free Yandex quota and the game would stop. Keys live in gitignored files
  ([access.md §3](work/access.md#3-secrets-and-keys)).
- **Players see Yandex only** (the owner, 2026-10-26): Yandex panoramas *and Yandex's map*
  ([decision 0012](decisions/0012-yandex-map.md)); no provider choice, no test panoramas, no
  other map or provider anywhere in the game. The server stays multi-provider: `PROVIDERS`
  is what players get, `TEST_PROVIDERS` (`demo`) plays only in games that ask for it
  ([local.md §1](work/local.md#1-what-runs)).
- The free Yandex key allows ~100 panorama views a day. Claude tests on `demo` through the
  hidden switch ([local.md §1](work/local.md#1-what-runs)); real Yandex rounds only when checking
  Yandex itself.
- **The mahalla borders (Tashkent city and Qibray) are the state cadastre's data**, from an
  open set that republishes it, used without the agency's yes
  ([decision 0023](decisions/0023-kadastr-borders.md)). Everything that exists because of them
  carries a `KADASTR:` comment, every row its source, and the file stays out of git, so it
  can all come out in one go.
- One long-lived branch, `main` ([decision 0002](decisions/0002-deploy-branches.md)); a queued task
  runs on its own branch, made from the task before's, and is merged on the owner's "push"
  ([decision 0037](decisions/0037-queued-tasks-on-branches.md)).
- No database or cache containers of our own: the shared `postgres` and `redis` only
  ([decision 0010](decisions/0010-local-docker.md)).
- How the code works is in each code repo's `README.md`, not here.

## Where things are

| What | Where |
|---|---|
| Code | `~/131/github.com/hakim-134/geo-shafaq` (the game), `api-geo-shafaq` (the server) |
| How the owner works; what a report looks like | [owner.md](product/owner.md) |
| What Claude may do; keys; git | [access.md](work/access.md) |
| The game on this laptop (Docker) | [local.md](work/local.md) |
| Who plays | [players.md](product/players.md) |
| Look and feel | [design.md](product/design.md) |
| What's next | [roadmap.md](roadmap.md) |
| **The last order (2026-12-09), done as v1.0 on 2026-12-10: the metro, and a try of the wide map (not in v1.0); next, release** | [P1209.md](plans/P1209.md); one prompt per session: [P1209-prompts.md](plans/P1209-prompts.md) |
| The order before it (2026-11-11, done 2026-12-09): the finished game, four tabs, in 15 sessions | [P1111.md](plans/P1111.md); its prompts: [P1111-prompts.md](plans/P1111-prompts.md) |
| Tasks queued to run while the owner is away (`schtodo`): the queue, what's in progress | [schtodo.md](schtodo.md) |
| The owner's review rounds: what they said after playing, and the tasks made from it (`YYYYMMDD-<topic>.md`, e.g. `20261208-p1111-sess12_15.md`) | [reviews/](reviews/) |
| What the owner wants, in their own words (2026-11-10/11) | [P1111-owner-words.md](plans/P1111-owner-words.md) |
| What was checked before building: the three model games, the data for mahallas, buses, the world and the metro | [research/](research/) |
| The order before those (2026-10-28); its open stages (launch among them) wait for P1209 | [P1028.md](plans/P1028.md) |
| The full plan (from prototype to product) | [PLAN.md](product/PLAN.md) |
| Ideas for later, in the owner's words (notes, not plans): teaching, not only quizzes; metro stations in pictures; play from the keyboard; more languages for foreigners (verdict: English is enough for now); famous places, the *orientir*s of Tashkent, by district; from A to B by bus, between famous places, marked kindly | [ideas.md](product/ideas.md) |
| What the owner buys before launch | [before-launch.md](product/before-launch.md) |
| Putting it on the server | [deploy.md](work/deploy.md) |
| The taste review ("steve jobs"): play it like a stranger, hand exact fixes | [skills/steve-jobs](skills/steve-jobs/SKILL.md), [decision 0014](decisions/0014-taste-review.md) |
| What goes to Codex, and how; its context (`AGENTS.md` in both code repos) | [codex.md](work/codex.md) |
| Before & after pictures of a task (`+w/b&as`, only on the owner's word) | [skills/before-after](skills/before-after/SKILL.md) |
| In-game UI: HUD over the panorama, map, overlays | [skills/game-ui-frontend](skills/game-ui-frontend/SKILL.md) |
| HUD clarity; game feel (guess, line, score); aesthetic direction | [game-ui-design](skills/game-ui-design/SKILL.md); [game-designer](skills/game-designer/SKILL.md), [playfulness-fun](skills/playfulness-fun/SKILL.md); [frontend-design](skills/frontend-design/SKILL.md) |
| Why things are the way they are | [decisions/](decisions/README.md) |

If something here is no longer true, fix it in the same change.
