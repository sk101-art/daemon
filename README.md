<div align="center">

<img src="src/app/icon.svg" width="84" alt="Daemon Hour logo"/>

# Daemon Hour

### The live event console that ran a 200+ participant hackathon game, in real time

Teams bid in auctions, spin for power-ups and race through bingo while a physics-driven sand clock counts down<br/>each team's own deadline. Organisers drive every round from one control deck.

[![Live site](https://img.shields.io/badge/▶_live_site-daemon--hour.vercel.app-6B4BFF?style=for-the-badge)](https://daemon-hour.vercel.app)
![Participants](https://img.shields.io/badge/used_live_by-200%2B_participants-0E0B2B?style=for-the-badge)

![Next.js](https://img.shields.io/badge/Next.js-15-000?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-Realtime_+_Auth-3ECF8E?logo=supabase&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-deployed-000?logo=vercel)

<img src="docs/screenshots/login.jpg" alt="Daemon Hour team login (live)" width="100%"/>

<sub>The live team login: an instrument-panel card with a real-time sand clock, from the <a href="https://daemon-hour.vercel.app">deployed site</a>.</sub>

</div>

---

## What it is

**Daemon Hour** is the game layer of a hackathon run by the **Mobile App Development Club, NHCE**. Every team builds against the clock, and the clock can be bought, won or lost:

- **Auction:** organisers put lots on the block; teams bid points; the winner's points drop on their screen within about a second.
- **Spin:** a wheel of power-ups and penalties that move a team's personal deadline (± minutes).
- **Bingo:** organisers stamp squares as teams hit milestones; full lines and columns earn bonuses.
- **Rapid Fire:** a timed quiz whose question order is tied to team number, so adding a team mid-round changes nobody's paper.
- **Help button:** a team taps *Need help* and a red strip lights up on the organiser console.

It was used live by **200+ participants in 25 teams** at the event.

---

## By the numbers

<table>
<tr>
<td align="center" width="25%"><h2>200+</h2><b>participants, live</b><br/><sub>25 teams across one event day</sub></td>
<td align="center" width="25%"><h2>1,000</h2><b>phones designed for</b><br/><sub>load plan for simultaneous sign-in and live updates</sub></td>
<td align="center" width="25%"><h2>~1 s</h2><b>organiser → team latency</b><br/><sub>auction sale shows on the team's phone</sub></td>
<td align="center" width="25%"><h2>~150 B</h2><b>per change-check</b><br/><sub>each team polls only its own data, every 6 s</sub></td>
</tr>
<tr>
<td align="center"><h2>9</h2><b>realtime tables</b><br/><sub>transactions, purchases, stages, power-ups, bingo, …</sub></td>
<td align="center"><h2>5</h2><b>game rounds</b><br/><sub>auction · spin · bingo · rapid fire · loadout</sub></td>
<td align="center"><h2>10 s</h2><b>instant rollback</b><br/><sub>Vercel redeploy of the previous build</sub></td>
<td align="center"><h2>60 fps</h2><b>physics sand clock</b><br/><sub>grains fall, land and roll; no React re-renders</sub></td>
</tr>
</table>

---

## How it handles a room full of phones

Running a live game for hundreds of people on one campus Wi-Fi breaks naive apps. Daemon Hour was engineered for it, with a written [event-day runbook](EVENT_DAY.md):

| Risk on the day | How it's handled |
| :--- | :--- |
| Everyone signs in at once from **one campus IP** | Auth rate limit raised to 300 sign-ins / 5 min; a "sign in now" moment staged during the welcome |
| A hidden second sign-in rush when 1-hour tokens all expire together | Session length set to **8 h**, so no renewals during the event |
| 1,000 screens reloading at once | Screens refresh only when **their** team or the event changes, spread over seconds; teammates share one load |
| Free-plan data limits | Each change-check asks only for its own team (~150 bytes), every 6 s, and **pauses when the tab is hidden** |
| Phone batteries over a 6-hour event | Sand clocks draw at 15–30 fps on weak phones and stop when off-screen |
| A bad deploy mid-event | **Deploy freeze** once doors open; one-click **instant rollback** in about 10 s; full backup before each round |
| A team added or removed mid-quiz | Question shuffle is seeded by team number, so nobody's paper changes |

---

## Use-case scenarios

**An organiser sells an auction lot.** They open the auction for a team, put a lot on the block and sell it. The team's points drop on their phone within about a second. Closing the round freezes it into a read-only record of the points and deadline at that moment.

**A team buys time.** A spin lands on "+10 min". The team's personal countdown moves on every teammate's phone, and the sand clock re-flows to match.

**Something goes wrong.** A team taps *Need help*; a red strip appears on the organiser console until someone marks it done. If a round was mis-scored, an admin resets that team (PIN-protected) from a backup.

**Different roles see different things.** Team leads see their countdown, points, paddle number and rank, with round tabs that unlock only when an organiser opens them. Venue admins run their own room. Super-admins control the clock, the event and staff.

<p align="center">
  <img src="docs/screenshots/login-mobile.jpg" alt="Daemon Hour on a phone (live)" width="32%"/>
  &nbsp;
  <img src="docs/screenshots/splash.jpg" alt="Daemon Hour launch animation" width="64%"/>
</p>

---

## Architecture

```mermaid
flowchart LR
  subgraph Phones["Team phones (200+)"]
    T[Team dashboard<br/>countdown · points · rounds]
  end
  subgraph Deck["Organiser control deck"]
    A[Auction · Spin · Bingo<br/>Rapid Fire · Clock & Event · Staff]
  end
  A -->|writes| DB[(Supabase Postgres<br/>9 realtime tables<br/>row-level security)]
  DB -->|realtime + per-team change-checks| T
  T -->|help request| DB --> A
  DB --> L[(activity log<br/>+ round records)]
```

- **Next.js 15 (App Router) + React 19** on Vercel.
- **Supabase:** Postgres with row-level security, Auth (team access codes for players, email for organisers), Realtime on 9 tables. The service-role key stays server-side only.
- **Idempotent migrations:** `supabase/ALL_IN_ONE.sql` is safe on any database state and prints a health report.
- **Sand-clock engine** (`src/lib/sand-engine.ts`): an imperative SVG + `requestAnimationFrame` physics loop. Grains leave the neck at a fixed rate, fall under gravity and roll down the cone, changing colour from amber to violet as they fall.

## Run it

```bash
git clone https://github.com/sk101-art/daemon && cd daemon
npm install
cp .env.example .env.local   # Supabase URL, anon key, server-only service-role key
npm run dev                  # http://localhost:3000
```

Database setup and deployment: [DEPLOY.md](DEPLOY.md) · Event-day checklist: [EVENT_DAY.md](EVENT_DAY.md)

---

<div align="center">
<sub>Built for the Mobile App Development Club, NHCE · by <a href="https://github.com/sk101-art">Sujay K</a></sub>
</div>
