<div align="center">

<img src="logo.png" alt="Sundial" width="120" />

# Sundial

### Independent Training that never stops. On every account. Forever.

**Sundial runs the game's own Independent Training on a perpetual loop, career after career and parent after parent, across up to thirty accounts, unattended, for as long as you leave it on.** It starts the career, lets it run, spends every skill point it can, rerolls the sparks if you want better ones, banks the trained uma into your inheritance pool and starts the next one. It also clears your dailies, claims your rewards, enters the Champions Meeting, runs your clubs and keeps your follow list tidy. No game client, no window to babysit: it talks to the game's servers directly, so your PC stays free and your bench keeps growing.

[![Website](https://img.shields.io/badge/Website-sundial.moe-D4A017?style=for-the-badge)](https://sundial.moe/)
&nbsp;
[![Download](https://img.shields.io/badge/Download-Sundial_1.4.2-1f7a4d?style=for-the-badge)](https://sundial.moe/download/)
&nbsp;
[![Discord](https://img.shields.io/badge/Discord-Join_the_Icarus_hub-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/wpbd3hTBDc)

![Platform](https://img.shields.io/badge/platform-Windows_10_%7C_11-0078D6)
![Version](https://img.shields.io/github/v/release/Remezzo/Umamusume-Sundial?label=release&color=D4A017)
![Price](https://img.shields.io/badge/price-free-1f7a4d)
![Signed updates](https://img.shields.io/badge/updates-Ed25519_signed-1f7a4d)
![License](https://img.shields.io/badge/license-Proprietary-c02626)

**[sundial.moe](https://sundial.moe/)** · [Try the dashboard in your browser](https://sundial.moe/#try) · [Setup guide](https://sundial.moe/setup/) · [What's new](https://sundial.moe/whats-new/) · [Changelog](CHANGELOG.md) · [FAQ](https://sundial.moe/faq/)

<img src="screenshots/accounts.webp" alt="Sundial's Accounts page: one card per account with its career, dailies and next step" width="100%" />

<sub>Sundial 1.4.2 with made-up accounts and example numbers.</sub>

</div>

> [!TIP]
> <a href="https://umas.gg/"><img src="suite/umas.png" alt="umas.gg" width="92" height="92" align="left" hspace="14" /></a>
>
> **Meet [umas.gg](https://umas.gg/), our community site for Global players.**<br />
> See how your club ranks, look up trainer profiles, follow Team Trials, find your next parents and plan with the calculators. It has its own page inside Sundial too.
>
> [![Visit umas.gg](https://img.shields.io/badge/Visit-umas.gg-B884E0?style=for-the-badge)](https://umas.gg/)

---

## Independent Training is the whole point

Every strong uma you train is only as good as the **parents** she inherits from: their factors, their aptitudes, their sparks. The most reliable way to build a deep bench of great parents is **Independent Training**, the game's own idle career mode: run a career, bank the trained uma into your inheritance pool, and you have another parent to breed from. Run it again. And again. The deeper and better your pool, the stronger every future uma starts.

The catch: one career takes about **50 minutes**, and by hand you babysit every one. Start it, wait, buy the skills, collect it, then do the whole dance again, **one account at a time.** Across a roster it stops being a game and becomes a second job.

**Sundial turns that grind into a loop that runs itself:** a parent factory that never clocks out.

---

## The Independent Training engine

This is the heart of Sundial. Point it at your accounts and it runs this cycle, **on every account, forever:**

```
   ┌─────────────────────────────────────────────────────────────────┐
   │                                                                 ▼
   │   START a career  ──►  the game runs it (~50 min)  ──►  hold 2–5 min (humanized)
   │        ▲               racing the schedule you set              │
   │        │                                                        ▼
   │        │                                          BUY skills, your list first
   │        │                                                        │
   │        │                                                        ▼
   │        │                                          REROLL sparks (if you ask it to)
   │        │                                                        │
   │        │                                                        ▼
   └────────┴──────────────  a new trained parent  ◄──────────  BANK it
```

What that means in practice:

- **It banks a fresh parent, career after career.** Sundial opens a career, lets the game's servers run it, waits a human-looking moment once it finishes, then buys the skills, banks the trained uma and starts the next career on the same visit.
- **It spends your skill points your way.** Your skills-to-buy list gets the budget first, in your order. A list entry marked ○ buys the ○, never the ◎ upgrade, and gold skills are bought with their prerequisites. What your list can't use goes to the best remaining skills for that uma. Prefer to choose? **Pick the last skills yourself**, with every price in front of you. The log names every skill bought and what it cost.
- **It gives your sparks a second chance.** List the sparks you want, and Sundial uses the game's one reroll when the first set falls short, or on every career if you like, and keeps the better set. The log shows both.
- **It breeds on purpose.** **Looping** makes each career's result a parent of the next: a pool of 3 to 10 umas in turn, every uma once, your latest two veterans or your best by score. Each uma in the pool can have her own deck, preset and running style.
- **It runs the races you schedule, and farms fans on its own.** Draw your race plan or use a preset's. **Race for fans** fills the free turns with the best races that suit her, around your picks and her objectives, with an optional limit of three in a row.
- **It builds the setup on its own.** Leave the deck, trainee or parents empty and Sundial picks a valid start from what the account owns. It can also recommend a deck from your cards.
- **It never deletes a parent you're using.** Your chosen parents, team, loop and aces, locked and favourite umas are fenced off from the delete queue and from auto-delete, which stays off until you turn it on.
- **It stops when you tell it to.** Set a number of careers, a fan total or a number of TP drinks per account, and Independent Training switches itself off when the first one is met.
- **It overlaps your whole roster.** While one account's career runs on the game's servers, Sundial banks another's and starts a third. Ten accounts don't take ten times as long.
- **One bad account doesn't stop the rest.** Out of TP, a full veteran box, a career you left half-played in the game: that account waits with a plain reason, and the others keep looping.
- **It keeps up with the game.** New characters, new sparks and new game versions are read from your installed game, without waiting for a Sundial update.
- **It works in every scenario on Global:** URA Finale, Unity Cup, Grand Concert, Trackblazer and Grand Masters.

**That's the sell: set it up once, press Start, and your inheritance pool builds itself.**

---

## And it handles everything else, too

The training loop is the star, but a real account needs its dailies done, its rewards claimed and its club looked after. Sundial does all of it in the same rounds:

| | |
|---|---|
| **Up to 30 accounts, fully isolated** | Each account is its own world: deck, parents, scenario, skills, races, dailies. Nothing leaks between them. |
| **Fleet Setup** | Write one setup onto every account you pick, in one go. Anything you leave on Keep stays as it was. |
| **Every daily, once each** | Team Trials, Daily Races, Legend Races, the present box, missions, the shop and every banner's free pulls. Reset-aware, done once per game day. Never a paid pull. |
| **Champions Meeting** | Pick Graded or Open, let Sundial pick the team or choose your three aces, and it enters, races and collects. Tickets and free carats only if you allow them. Every result is kept, and replays are saved on your PC. The Finals are yours to play. |
| **Team Trials, handled** | Auto-select the strongest team, choose the opponent, wait for a full RP bar or race as it returns, or run a set number of battles right now. |
| **Events** | Event missions, roulette spins, story episodes, and the transfer event, which only ever sends spare veterans. |
| **Veterans manager** | Search by any spark on her, her parents or her grandparents, compare four side by side, keep by the game's own rating, and clear the rest safely. Export the list as JSON or CSV. |
| **Trainees and support cards** | Raise Potential Level and stars, limit break and level up cards, with the exact cost shown first. |
| **Inventory** | See every item an account holds, sell what you don't need for Monies, and redeem trainee vouchers. |
| **Clubs, run for you** | Found a club, edit it, invite and remove members, accept invites, donate to members' requests and keep your own request open, by hand or automatically within the game's daily limits. |
| **Your follow list, managed** | Follow trainers by ID, see last logins, and clear out inactive ones in one run, with mutuals protected. |
| **Trainer profile** | Change the main uma, parent, support card and bio that other players see. |
| **New accounts, brought up** | Import accounts from Fortuna, and let **account aging** build a deck and run a fresh account's first careers. |
| **A week you draw yourself** | Give each day its own run windows and breaks. Sundial starts and stops on their edges, and Stop inside a window means stopped until the next one. |
| **Visits only when there's a reason** | No mindless polling. Sundial signs in when a career finishes, RP fills or the reset passes, and stays silent otherwise. |
| **Paced like a person, always** | Per-account speed, jitter on every action, a 2–5 minute hold before each bank and a natural pause before dailies. There is no off switch, by design. |
| **Presets** | Skills and races in one click for Front Runner, Pace Chaser, Late Surger and End Closer. Save your own, import and export them. |
| **umas.gg built in** | Open your decks, profile and club on [umas.gg](https://umas.gg/), or have a parent rated, without leaving the dashboard. |
| **Statistics** | Careers, fans, sessions, records, a leaderboard and a monthly hall of fame. Click any trainee to open her veteran. |
| **Discord webhooks** | Career posts with the trainee, deck, sparks, skills, stats, grade and fans, plus pings for the things you care about. |
| **Open it from anywhere, on your terms** | **Settings › Running › Remote access** lets the dashboard answer at a hostname you choose, for a tunnel you run yourself. Everything else is refused. |
| **Looks after itself** | Signed updates it checks for on its own, **Roll back** to the version before, a health check, and help for every error code in plain words. |

---

## Quick start

> **Download → unzip → double-click → sign in with Steam → press Start.** No Python, no Node, no setup.

1. **Get Sundial** from **[sundial.moe/download](https://sundial.moe/download/)** or from [this page's releases](https://github.com/Remezzo/Umamusume-Sundial/releases/latest). It is the same signed file in both places. Unzip it into a folder of its own.
2. **Double-click `Sundial.exe`.** The first time, Windows may say *Windows protected your PC*: choose **More info**, then **Run anyway**. A console window opens. That window *is* the bot, and closing it stops everything. The dashboard opens at **`http://127.0.0.1:8780`**.
3. **Sign in with Steam, once**, with the Steam account that owns Umamusume (Global). Approve it in the Steam app or enter the Steam Guard code. Sundial keeps an encrypted session, so it signs in unattended from then on.
4. **Add your accounts** under **Accounts › Add account**: a label, the Trainer ID and the account's Data Link password. Several at once? **Add several** takes one per line.
5. **Press Visit now** on the account, so its decks, veterans and friends are loaded. Then pick a preset if you like, and **turn on Independent Training**.
6. **Press Start** and watch the careers bank and the fan totals climb.

Closing the browser tab changes nothing: reopen `127.0.0.1:8780` any time. Your accounts, settings and statistics live *beside* the exe, so an update keeps everything. The full walkthrough is at **[sundial.moe/setup](https://sundial.moe/setup/)**.

**Requirements:** Windows 10 or 11 (64-bit) and a Steam account that owns Umamusume: Pretty Derby. That's it.

**Already on Sundial 1.2 or older?** Press Update when it offers this version, or drop the new `Sundial.exe` over the old one. Your accounts, settings and statistics carry over.

---

## Built to be trusted

Sundial is engineered as a finished product, not a script dump:

- **One native program.** Rebuilt in Rust as a single `Sundial.exe`, with nothing else to install.
- **Signed and checked at startup.** A build whose files were changed after it was made refuses to run.
- **Signed updates.** The updater trusts one pinned Ed25519 key and checks both the manifest's signature and the download's hash before it swaps anything. It looks at [sundial.moe](https://sundial.moe/) first and at this repository if the site can't be reached.
- **Your credentials stay on your machine.** Data Link passwords and your Steam session are encrypted with Windows DPAPI, bound to your user and PC. They are used only to sign in to the game and Steam, and are never shown by the dashboard or written to a log.
- **Local-only by default.** The dashboard answers only its own pages on your PC. Remote access exists only if you switch it on, for the addresses you list.
- **Honest about what it's doing.** A career shows as running only once the game has confirmed the start, and every refusal names its real cause.
- **Hard limits that don't bend.** At most 30 accounts and the shipped human-scale delays, sealed into the build.

---

## FAQ

**How many parents can it produce?**
As many as your accounts can train. A fresh parent lands in your inheritance pool at the end of every career, about every 50 minutes per account while it has TP, for as long as you leave it running.

**Is this safe for my account?**
Automating the game is against Cygames' Terms of Service and carries real, inherent account risk. Sundial's always-on, human-shaped pacing is designed to make its activity look natural, but **nothing makes automation undetectable.** Use it in moderation, at your own risk.

**Does it need me to leave the game open?**
No. Sundial talks to the game's servers directly, so the game client stays closed. The game and Sundial share one device seat, so playing an account yourself while the loop runs will sign the other out: press Stop first if you want to play.

**Does it work with the Japanese game?**
No. Sundial is for Umamusume: Pretty Derby Global, on Steam.

**A career won't start, or a picker looks empty.**
An empty picker just means that account hasn't been visited yet: open the account and press **Visit now**.

A start refusal is always **named**, on the account and in the log. The most common cause is a **career you left half-played in the game**: the game allows one career at a time. Finish or quit it in the game, or turn on *Delete a career that blocks training* and let Sundial clear it. Other named causes: out of TP, a full veteran box, an event that has ended, or a support card the game won't allow with that trainee. The loop tries again on its own.

**Can I open the dashboard from my phone?**
Yes, through a tunnel you run yourself (Cloudflare Tunnel, Tailscale): add its hostname under **Settings › Running › Remote access**. Sundial has no password of its own, so protect the tunnel first, for example with Cloudflare Access.

**Where do my accounts and settings live?**
In folders right next to `Sundial.exe`. Back up that folder and you've backed up everything.

**Windows Defender flagged Sundial.**
Sundial unpacks a few helper files once, into `%LOCALAPPDATA%\Icarus\Sundial`, and reuses that folder. If Defender objects, exclude that one folder. Sundial is signed with its own certificate rather than one bought from a public authority, so Windows may call it an unknown publisher on first run. Only run a copy from [sundial.moe](https://sundial.moe/), this repository or the Icarus Discord.

More answers at **[sundial.moe/faq](https://sundial.moe/faq/)**.

---

## Screenshots

The real dashboard, from version 1.4.2. The account names, IDs and numbers are made up. You can also **[click through it at sundial.moe](https://sundial.moe/#try)**.

<table>
<tr>
<td width="50%" align="center" valign="top"><b>Dashboard</b><br /><br /><img src="screenshots/dashboard.webp" alt="The Dashboard: what Sundial is doing now, this session and recent activity" /></td>
<td width="50%" align="center" valign="top"><b>Fleet Setup</b><br /><br /><img src="screenshots/fleet.webp" alt="Fleet Setup: one setup written onto every account you pick" /></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><b>Clubs</b><br /><br /><img src="screenshots/clubs.webp" alt="The Clubs tab: members, donations and requests" /></td>
<td width="50%" align="center" valign="top"><b>Support Cards</b><br /><br /><img src="screenshots/support-cards.webp" alt="The Support Cards tab: every card, with its level and limit breaks" /></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><b>Statistics</b><br /><br /><img src="screenshots/statistics.webp" alt="Statistics: every finished career" /></td>
<td width="50%" align="center" valign="top"><b>Training</b><br /><br /><img src="screenshots/training.webp" alt="The Training tab: deck, friend card, trainee, parents and projected aptitudes" /></td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center" valign="top"><b>Race schedule</b><br /><br /><img src="screenshots/races.webp" alt="The race schedule, turn by turn" /></td>
<td width="50%" align="center" valign="top"><b>Looping</b><br /><br /><img src="screenshots/looping.webp" alt="The pool loop with four umas" /></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><b>Skills to buy</b><br /><br /><img src="screenshots/skills.webp" alt="The buy list in order, with a never-buy list" /></td>
<td width="50%" align="center" valign="top"><b>Spark rerolls</b><br /><br /><img src="screenshots/sparks.webp" alt="The spark wish list" /></td>
</tr>
</table>

---

## The Icarus Suite

Six tools for Umamusume: Pretty Derby, made to go together. Pick the ones you need.

<table>
<tr>
<td width="33%" align="center" valign="top">
<a href="https://umas.gg/"><img src="suite/umas.png" alt="umas.gg" width="96" height="96" /></a>
<h3>umas.gg</h3>
<b>The community site</b><br /><br />
Global's club rankings, trainer profiles, Team Trials, parent search and calculators, on the web.<br /><br />
<a href="https://umas.gg/">Website</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://icarus-uma.com/"><img src="suite/icarus.png" alt="Icarus" width="96" height="96" /></a>
<h3>Icarus</h3>
<b>The headless career bot</b><br /><br />
Plays the game for you through its own protocol, with the game off. Training, dailies and your whole account, automated.<br /><br />
<a href="https://icarus-uma.com/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Icarus">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://sundial.moe/"><img src="suite/sundial.png" alt="Sundial" width="96" height="96" /></a>
<h3>Sundial</h3>
<b>The Independent Training loop</b><br /><br />
Runs the game's own Independent Training on a loop, career after career, on up to 30 Global accounts, and does your dailies too.<br /><br />
<a href="https://sundial.moe/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Sundial">GitHub</a> (you are here)
</td>
</tr>
<tr>
<td width="33%" align="center" valign="top">
<a href="https://uma-x.net/"><img src="suite/umamusumex.png" alt="UmamusumeX" width="96" height="96" /></a>
<h3>UmamusumeX</h3>
<b>The private server</b><br /><br />
Your own private server for Global and Japan, both in English. Every scenario, any banner, every rule yours to change.<br /><br />
<a href="https://uma-x.net/">Website</a> · <a href="https://github.com/Remezzo/UmamusumeX">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://fortunareroller.com/"><img src="suite/fortuna.png" alt="Fortuna" width="96" height="96" /></a>
<h3>Fortuna</h3>
<b>The account reroller</b><br /><br />
A fully headless account reroller for Global. Mints accounts and spends every carat on your banner, with the game closed.<br /><br />
<a href="https://fortunareroller.com/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Fortuna">GitHub</a>
</td>
<td width="33%" align="center" valign="top">
<a href="https://overseer.moe/"><img src="suite/overseer.png" alt="Overseer" width="96" height="96" /></a>
<h3>Overseer</h3>
<b>The in-game companion</b><br /><br />
Skip what you've seen, play in your language, and weigh every turn with a live advisor. Global and JP.<br /><br />
<a href="https://overseer.moe/">Website</a> · <a href="https://github.com/Remezzo/Umamusume-Overseer">GitHub</a>
</td>
</tr>
</table>

<div align="center">

**One Discord for all of them: releases, help and news.**

[![Discord](https://img.shields.io/badge/Discord-Join_the_Icarus_hub-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/wpbd3hTBDc)

</div>

---

## Disclaimer & license

Sundial is an independent, unofficial tool. It is **not affiliated with, endorsed by, or sponsored by Cygames, Inc.** "Umamusume: Pretty Derby" and all related names and marks are the property of their respective owners.

Sundial is **proprietary software**: see [LICENSE](LICENSE). You may download and run the official build for personal use; you may **not** copy, modify, redistribute, or reuse it or its code. All rights reserved © 2026 Remezzo / Icarus.
