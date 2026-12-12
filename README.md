# world-cup-fantasy

**A private fantasy league for the 2026 World Cup: live snake draft, lock-on-play lineups, an all-play-all group stage, and guillotine playoffs where the lowest score gets the chop every round.**

![Dashboard](docs/dashboard.png)

> This repo is a showcase: architecture, screenshots and design notes. The source is private.
> National teams and player names are real. Every manager, fantasy team name and email is made up, and the
> results, stats and ratings in the screenshots come from a simulated tournament.

## The problem

The official World Cup fantasy games are built for millions of strangers: budget caps, shared player
ownership, nothing at stake between friends. I wanted the format a group of friends actually argues about:
a real draft where each player belongs to one team, weekly head-to-head stakes, waivers, and a knockout phase
that gets more brutal as the real tournament does. Doing that over a spreadsheet for a month and 104 matches
wasn't going to work.

## What it does

- **Live snake draft.** 12 managers, 15 rounds, unique ownership, a server-side pick clock with autopick and
  queues, and a board that updates in real time.
- **Lock-on-play lineups.** Each player locks at his own match's kickoff, not the whole matchday. Formation
  rules are enforced, and a benched starter who already played forfeits his points.
- **Scoring from the match feed.** A position-balanced model across 33 categories (match rating, goals,
  assists, passing, duels, saves, clean sheets, cards) computed per player per match and re-run whenever the
  feed corrects a stat.
- **Group stage: all-play-all.** Every matchday, your score is compared with every other team, so one unlucky
  pairing can't sink you. Seeds come out of that record.
- **Guillotine playoffs.** Rosters shrink to 7 starters and 2 bench, and the lowest scores in each knockout
  round are eliminated live as the real matches finish. "The Cut" shows the ladder and the cut line; the
  theater runs the ceremony.
- **FAAB waivers.** One $100 budget for the whole tournament, blind bids processed in a daily batch with a
  rolling waiver order, plus instant free-agent pickups when the window allows.
- **Quiniela.** A separate pick'em pool on every real match, with a leaderboard.
- **Commissioner console.** Roster and lineup overrides, stat corrections, and the group-to-playoff
  transition, each with a reason and an audit trail.

## How it works

```mermaid
flowchart TD
    FEED[Match data feed<br/>fixtures · lineups · stats · ratings · events] --> W
    subgraph W[Worker, always on]
      direction LR
      ING[Ingestion scheduler] --> SC[Scoring engine] --> RC[Recompute<br/>periods · standings · cuts]
      DC[Draft clock + autopick]
    end
    W <--> DB[(Postgres<br/>row-level security)]
    CRON[Scheduled jobs<br/>FAAB batch · period close] --> DB
    WEB[Next.js app<br/>pages + API routes] <--> DB
    DB -. realtime .-> WEB
    AUTH[Magic-link sign-in<br/>invite allowlist] --> WEB
```

**The database enforces the rules.** Unique player ownership is a partial unique index, the lineup lock is
a trigger, FAAB limits are check constraints, and row-level security means a manager can only read what the
app would show him. A bug in the UI can't break the league.

**Dirty flags, not cron guesses.** When the feed corrects a stat, that line is marked dirty; the next sweep
rescores just that player-match, then the affected manager-periods, then standings. Periods freeze a few
hours after their last match so results stop moving.

**Shared types everywhere.** Scoring rules, lock logic, feed shapes and the API contract import from one
shared package, so the worker and the app can't drift apart.

**Boring and reliable.** Twelve friends, one month: every choice is the well-trodden default. Two vendors,
one repo, one build.

## Screenshots

| | |
|---|---|
| ![The Cut](docs/the-cut.png) | ![Theater](docs/theater.png) |
| The Cut: live ladder for the round, the cut line, and you against the field | The theater: who's on the block this round and how far you are from the blade |
| ![Lineup](docs/lineup.png) | ![Draft room](docs/draft-room.png) |
| Set lineup: formation, lock-on-play per player, bench swaps | The draft board after 180 picks, with your squad by position |
| ![Match center](docs/match-center.png) | ![Pick'em](docs/pick-em.png) |
| Match center: both XIs on the pitch with ratings and fantasy points | Quiniela: the knockout bracket and everyone's picks once a match locks |
| ![Waivers](docs/waivers.png) | |
| Waivers: free agents, FAAB left, and the rolling waiver order | |

## Stack

| Layer | Tools |
|---|---|
| App | Next.js (App Router), React, Tailwind, TypeScript; installable PWA with push notifications |
| Data | Postgres with Prisma, row-level security, realtime subscriptions, magic-link auth |
| Worker | Node service: feed ingestion, draft clock, scoring and recompute; scheduled FAAB and period-close jobs |
| Packages | pnpm monorepo: scoring, draft, lineup, FAAB, recompute, feed, auth, notify, shared types |
| Quality | Vitest unit and integration tests, Playwright layout checks, Sentry, CI on every push |

## What I learned

- **Put invariants in the database.** Triggers and constraints caught mistakes no test thought of, and the
  commissioner tools could never bypass them by accident.
- **Write the spec before the code.** A locked scoring model and a decision log made every later change a
  one-line diff instead of an argument.
- **Make the stakes visible.** The cut line and the ceremony did more for engagement than any stat page.
  People checked the app during matches because elimination was live.
