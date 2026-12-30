# Changelog

All notable changes to Sundial are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/), and Sundial uses
[Semantic Versioning](https://semver.org/).

This is the changelog of Sundial from 1.3 on. Notes for 1.2 and older are on the
[releases page](https://github.com/Remezzo/Umamusume-Sundial/releases). The latest version is also
summed up at [sundial.moe/whats-new](https://sundial.moe/whats-new/).

---

## [1.4.2] — 2026-12-29

### New
- **Sparks: always reroll.** A new choice in the Sparks box: reroll every banked career once and keep the better set.
- **Sparks: set how stars count.** Every star adds the spark's weight (the default, as before), having the spark counts most and stars add a little, or only having it counts. You can also ask for at least a number of the sparks you list: a first set with fewer is rerolled.
- **The log shows both spark sets.** Every spark of the first and the second set, with each set's score, so you can check the pick and tune your weights.
- **Select parents sorts by affinity.** A Best affinity order, and each card shows her affinity.
- **The log names every skill bought.** At the end of a career: each skill with its price, and the skill points before and after.
- **Pick the last skills lists ◎ skills too.** The ◎ version is on offer even when she has neither step yet. Its price includes the ○.

### Changed
- **Faster start.** The first start unpacks Sundial's files several at a time, and every start skips a wait of about two seconds.
- **Independent Training no longer waits for the money to borrow.** When an account can't afford a borrowed parent, it starts with its own parents.
- **Never buy blocks only what you mean.** Ticking Sprint no longer blocks skills that also work at Mile. The same goes for running styles and surfaces.
- **Upgraded sparks are protected.** A spark you upgraded in Factor Research shows its new stars, and Sundial never deletes or transfers that uma.
- **The schedule survives an update.** If you stop Sundial to update it, the schedule starts it again afterwards.
- **Game updates reach Sundial sooner.** New sparks and the characters' own race versions are read from your installed game, without waiting for a Sundial update.
- Naming a preset asks inside Sundial instead of in a browser pop-up.
- The Looping preview names the next uma instead of showing her card number.

### Fixed
- **Matikanetannhauser can start Independent Training again.** The game refused every start because of a race that should not have been sent, also from a saved race schedule.
- **Races the game does not allow are left out.** Sweep Tosho, Matikanetannhauser, Daitaku Helios and Yamanin Zephyr each have a turn on which they can't race (for Sweep Tosho it is the Takarazuka Kinen in her second year). A race there made the game refuse the start until Sundial found it. The race schedule marks the turn. Trackblazer has no such turns.
- **Train now starts the next career right after banking one.** The game used to refuse every try, because the start still carried the TP and Monies from before the bank.
- **Train each once moves on** when the game refuses a trainee, instead of trying her on every visit.
- A normal skill is no longer offered again after its gold version is bought, and the log no longer calls it missing.
- If Sundial is closed right after a spark reroll, the next run still compares both sets and keeps the better one.
- A spark reroll no longer drinks TP bottles that can't cover it, for example when your drink limit leaves too few.
- TP bottles count against your drink limit even when the carat refill after them fails.
- A kind of skill you switched off stays off when Sundial buys beyond your list. Before, unlisted ○ and ◎ skills could still be bought.
- Grand Masters' own skills count as scenario skills: they follow the "Scenario skills" switch and are not suggested for other scenarios.
- **The time left on a career is right from the first day**, whatever your time zone, and stays right when the clocks change.
- **The daily reset is right in winter too.** The game's day starts at 15:00 UTC all year; Sundial waited for 11:00 US Eastern, an hour too long since the clocks changed. Dailies start on time again, and the page shows the hour on your own clock.
- **Trainee vouchers are redeemed the way the game does it**, quoting the game's own clock instead of this PC's, so a PC clock that is off no longer matters.
- **Trainer profile shows your real title and parent**, also when you set them in the game. Sundial never deletes or transfers a parent your profile shows.
- **"Made in the last N hours" means that, wherever you are.** The veterans' times were read in your own time zone, so in the US the "Recent" delete rule also offered umas up to five hours older. Statistics and "Trained in the last 24 hours" are right too.
- The Dailies tab says when the Champions Meeting or the transfer event ended in an error.
- The spark of Creeping Pressure has its own name again: it was listed as Pressure, another skill's spark.
- A setting that could not be saved goes back to what it was, and Skill focus always shows the open account's own choice.
- The Pool loop no longer shows options Sundial does not have.
- Emptying the URL of an extra webhook in Settings > Webhooks removes it. Before, nothing happened and messages kept going to the old address.

## [1.4.1] — 2026-12-22

### New
- **Champions Meeting.** On each account's Events tab (its switch is in Dailies too), off by default. Pick Graded or Open once per meeting (it locks after joining), and let Sundial pick the team or choose three of your trained characters with a running style each. Each slot opens the same window as Select parents, with her fit for the course on every card; characters another slot holds, or above the Open League's limit, are shown greyed with the reason. Sundial enters, races and collects once per meeting, using tickets, and carats only if you allow it. Characters it entered are never deleted.
- **Champions Meeting results.** Under the team: today's entries and how each was paid, wins, entries and league, then four tiles for today's entries (click one to open that match) and earlier days as rows (open a day for its entries), each with your three umas' places in all five races, the team result, rewards, and the trainers you raced in each race. A trainer's name opens their umas.gg profile. Results stay on this PC and are never in a diagnostics bundle or a log export.
- **Champions Meeting replays.** Each race's replay is saved from now on, without any Trainer ID. View a race in umas.gg's race viewer inside Sundial, download it as a file race viewers open, or save a whole match at once. Replays stay on this PC (the newest 60 matches per account) and are never in a diagnostics bundle or a log export.
- **Sparks can be rerolled when a career is banked.** A new Sparks box on the Training tab: list the sparks you want (colour, name, stars, weight, must-have), and when Independent Training banks a career Sundial uses the game's one reroll if the first set falls short, and keeps the better set. Off by default. It can keep the next career's TP, refills TP only from drinks and free carats as your Restore TP setting allows, and stops at your drink limit.
- **Skill focus: Debuffer.** The Skills window has one Focus choice: Normal, Debuffs first or Debuffs only. Debuffs first buys every red debuff skill her skill points cover, then follows your Skills to buy; Debuffs only buys nothing else. Your never-buy list still wins.
- **Export your veterans.** The Veterans page has Export veterans (JSON), in the format community veterans sites accept, and Export CSV, the list as shown. The JSON file includes your trainer ID, as those sites expect. Exports use the box Sundial last read and never contact the game.
- **Run Team Trials now.** The Team Trials card on each account's Dailies tab has Battles to run (1 to 999) and a Run Team Trials button: Sundial plays that many battles on that account straight away, against the opponent you chose, and Stop ends it. Refill RP with picks Carrot Jelly only (the default), Carrot Jelly then carats, or carats only; only free carats are ever used, and Sundial asks before it spends any. Both refills work: Carrot Jelly tops RP up to what the battles left need (a Carrot Jelly for five or more, otherwise Minis), and free carats refill 10 carats a RP. Jelly then carats uses the jelly first.
- **What's new is a button.** The top bar's What's new button opens these notes; its dot lights up when there is a new release you haven't opened.
- **Pick the last skills yourself.** In the Skills window, At the end > Last skills: "Let me pick the last skills" (off by default). When an Independent Training session ends with skills to buy, Sundial waits with a Pick your skills panel: every skill on offer, what each costs after hints, and Sundial's own picks ticked already. Buy and finish buys exactly what you tick; Let Sundial choose buys as usual. Skills on your never-buy list are shown but cannot be bought. If you don't pick within 10 minutes (you can change it, or 0 to wait), or you press Stop, Sundial buys as usual. While it waits, a small card in the bottom-right corner of every page opens the panel. Settings > Webhooks > Pings can ping Discord when picks are waiting (on unless you switch it off; it is sent as a Needs attention post).
- **Select aces for the Champions Meeting.** Each team slot has a Select Ace button, and Select aces picks all three in one window. Every card shows her skills and aptitudes, and one slot can still be changed on its own.
- **Aces are kept when Sundial picks.** Each account keeps its own three aces. Switching the team to Auto no longer forgets them, and switching back to My picks brings them back. Your aces are never deleted.
- **See who Auto would enter.** With the team on Auto, the Champions Meeting card shows the three umas Sundial would pick for this course now, with their fit, and Keep these as my aces makes them your picks. A Last entered line names the team of the newest entry.
- **Run Champions Meeting now.** The Champions Meeting card on the Events tab has a Run Champions Meeting button with an Entries to use chooser, so you can enter without a whole visit. It waits if that account is already busy.
- **The league asks before it is final.** Choosing Graded or Open, Run now, or turning the Champions Meeting on in Dailies asks you to confirm first, because the game locks the league once you join.
- **Transfer event.** Off by default. A Transfer event switch in each account's Dailies (and on its Events tab) fills the running transfer event's requests with spare veterans on that account's dailies runs: the veterans the game accepts for each request, cheapest first, never more than it takes. It never sends a locked or favourite veteran, one in a Room Match, or one Sundial uses (parents, the Team Trials team, Champions Meeting aces, Looping, aging's own veterans), and it sends nothing when an account file can't be read. The Events card shows each open request, what it pays per veteran, who the next run would send (and when the veterans were last read) and the last run. A transfer can't be undone, so turning it on asks first.
- **Fleet Setup does the new chores.** Its Dailies & extras panel can switch the Champions Meeting and the Transfer event on or off for many accounts at once, set the Champions Meeting league, and "CM: every entry daily": all four entries each day, the paid ones with tickets and free carats only. Each account keeps its own aces, and a league is still locked once that account joins.
- **Race for fans fills every free turn again.** The two-races-in-a-row limit is gone by default. A new "Max 3 races in a row" switch under Races to run brings a limit back: at most three races in a row, and a fourth or later only when it is a G1.

### Looping
- **A preset for each uma.** In the Pool loop and Every uma once, each uma can train with her own preset (its skills and races): pick it under her tile or in the Preset per uma list. Run default keeps your account's settings; Auto picks the preset that fits her best running style.
- **Every uma once picks by affinity.** The next uma is the one that matches the parents she would get best. Two outfits of the same character no longer train back to back unless nothing else can start, and the preview shows the next uma's affinity.
- **The pool plan shows the whole round.** The Pool loop's plan lists every uma's next career, not only the next one: who trains in turn and with which two parents, worked out by the loop's own rules as if each career before hers leaves a veteran. With Keep a fixed veteran on, she is shown in every career she will stand in.
- **Looping can tidy its own veterans.** Two Delete conditions, both off by default: keep only the better of two loop veterans of the same uma, and drop a new veteran that lost the previous one's white sparks. Locked, favourite, team and in-use veterans are never touched. A finished career is banked before the next start is built, so the newest veteran can be a parent straight away.
- **A running style for each uma.** Each Pool loop tile has a Style choice under its Preset. Default keeps the Training tab's pick; otherwise she runs the style you set, and Auto picks among presets for that style. The uma list has a Style column.
- **A deck for each uma.** Each Pool loop tile (and the Deck, preset and style per uma list) has a Deck choice: Run default keeps the deck the start uses today, or pick one of the account's saved decks for her careers. If that deck is gone, or can't start her (two cards of one character, or her own card in it), she trains with the usual deck and the log says why.
- **Bigger pools you can reorder.** A pool holds 3 to 10 umas, set with a stepper. Drag a tile by its portrait (or press Alt+Left/Right) to change the order; her outfits move with her. The pool row scrolls sideways when it is wider than the window.

### Looks
- **Easier to read.** Dim text, the Statistics stat colours and disabled buttons have more contrast; text sizes, weights, corners and control heights follow one scale; the status rail and the Training tiles fit narrower windows, and the five Training tiles sit on one row.
- **Tidier screens.** On the Veterans page, Auto-delete and Delete conditions sit side by side, and Keep-or-cull scoring has two even cards. The Daily free pull's cards are spaced out a little more.
- **Long menus can be searched.** A menu with nine or more choices opens with a Type to search box at the top; typing narrows the list, and its scrollbar is easy to see.
- **Spark hover panels are back.** Rest the mouse on a parent in Select parents or a veteran in the Veterans list to see its whole line. A Hover previews tick switches them for both places.
- **Settings has a Schedule tab again.** It opens the same Schedule panel as the Training tab.
- **Clearer status.** The header pill says OFFLINE RUN when Sundial runs without the game and BLOCKED when it may not contact it, never a green LIVE. Consistent dashes and apostrophes, sentence-case labels, and zero errors no longer look like an alert.

### Fixes
- **Fleet Setup's lists open where they fit.** The Scenario list in the Career panel was cut off after Grand Concert; every list in a dialog or panel now opens where it has room.
- **Deleting ticked veterans says why.** When every ticked veteran is protected, the review says so instead of "Delete 0 of 0".
- **A Champions Meeting entry is never deleted the same visit.** A veteran the Champions Meeting just entered is kept by every delete later in that visit.
- **Name suggestions fit under the field.** Typing a spark name in the Sparks box or Add factor in Select parents shows a short list right under the field instead of a menu as tall as the window. Arrow keys and Enter pick a name.
- **No box inside a box.** Dropdowns drawn with an input style (such as the Pull history filter) show one box.
- **Toasts read top to bottom.** A notice's detail sits under its title instead of beside it.
- **Looping menus open in full.** The Keep a fixed veteran menu was cut off by its box.
- **View on umas.gg opens the race.** umas.gg's race viewer showed only its drop box; it now loads the race straight away.
- **Champions Meeting entries that were out of date.** When the game says the team or entry is out of date (213), Sundial reads the meeting again and decides once more instead of stopping. Free coins from joining are counted.
- **The running-style menu opens in full.** It was cut off inside the team card.
- **Fleet Setup's account list keeps five rows and its scroll.** Scrolling the page while the list was scrolled no longer jumps back up, and the list no longer shrinks to a row and a half.
- **Yes/no questions stay in the page.** Every question that asked through the browser's own pop-up (reset, clear, delete, decline) now uses Sundial's dialog; Cancel or Esc does nothing.
- **The Transfer event card is easier to read.** Each request is a tile that says Filled, Would send N of M, Nothing to send or Held; the last run counts each veteran once ("9 x name") instead of repeating it, and an account whose requests are all filled says so.
- **The Sparks box is tidier.** One flat panel: the two switches side by side, Good enough as one sentence, the wanted sparks first with a colour dot and stars, then one Add bar.
- **Pulled today shows framed icons.** Trainees on the Events tab's Pulled today card use the game's framed icon, as everywhere else.
- **Picking a gold skill with its white spends only what you picked.** With Pick the last skills yourself, ticking both no longer counts the white as unsold and spends the points you kept.
- **Stop is checked right before a transfer.** Pressing Stop while a transfer request's list loads now sends nothing.
- **Transfers leave the open career's parents alone.** A veteran who is a parent in the career open on the account is no longer picked, also when that career was started by hand in the game. The game refused such a transfer, and the rest of the step stopped with it.
- **Changing your mind counts.** A delete condition switched off while Sundial reads the veterans keeps both of them.
- **Renamed and deleted presets stay that way.** An edit saved a moment before no longer brings the old name back.
- **Champions Meeting results survive a locked file.** If another program holds the results file, Sundial keeps it instead of starting over.
- **The league question is never skipped.** Run dailies reads the Champions Meeting first, so it always asks before a league becomes final.
- **What you typed stays when something is refused.** Club invites, follows, sales and card picks clear only once Sundial has taken them.
- **Clearer answers.** Steam sign-out says so if the saved sign-in could not be removed, only one Steam sign-in runs at a time, and a lost answer is no longer reported as nothing spent or as deleted.

---

## [1.4.0] — 2026-12-13

- **The Schedule box is just the schedule; the trainee queue is gone.** On the Training tab the box reads "Schedule" (when Sundial runs, the same for every account) and opens straight on the week, breaks and what a window runs. Settings no longer has a Schedule tab; old links open the box. The per-account trainee queue (Rotation) is removed: Looping picks who trains. A saved queue stays in your settings but never runs (an account whose queue was on says so once when the loop starts), and its guest parents and pinned parents stay protected.
- **Statistics looks like Icarus's.** Grades show the game's badge, the Run history filters sit on one line, and the panels drop their boxes. Career stats gains Careers / day and a per-account table, Sessions shows the current session, and the Hall of fame marks the live month. Numbers a veteran doesn't record (career length, skills learned) are left blank.
- **Click a trainee in Statistics to see her veteran.** In Run history, the Leaderboard, Records, Hall of fame and Sessions, a trainee's name or portrait opens that career's veteran, the same card as on the Veterans page. A veteran no longer in the box shows what the career's record holds, and says so.
- **Trainees match Icarus.** The account's Trainees tab is laid out as Icarus's: Raise Potential Level, Star up all and View on umas.gg in its header, an All stars filter, smaller tiles with the pieces held ("54p"), the star groups as plain headings, and an Upgrades panel beside them. A new **Friendship** view lists each trainee's Bond level, her careers and her place in the queue (filled in at each account's next sign-in). umas.gg panels now line up with the panels around them.
- **Raise Potential Level opens a dialog, as in Icarus.** The plan, with its cost, is shown in a window first; Confirm asks once more with the total before anything is sent, and Esc or a click outside closes it. Friendship cards show when each trainee last ran, from the careers history.
- **Account Activity and Events match Icarus.** Recent activity is one line a row with its time in full (dates no longer run into the text) and lists finished careers with the trainee, grade, fans and score; Events shows today's free pull, event roulette and half-cost TP as three cards. The Champion's Meeting tab, which only said "Coming soon", is gone.
- **A developer build opens settings a public build saved.** Running a developer build on settings the public build had saved showed no accounts; it now reads them.
- **Account aging keeps going after the first career.** An aging account with Training switched off stopped
  after its first career: the scheduler never planned the next one, and the account card showed it idle. Aging
  now builds the deck first, then runs its careers, and the card says so ("Aging · deck first").
- **A blocked connection says what it is.** When the game's network refuses this PC's connection (HTTP 403, often
  a region or VPN block), Sundial no longer calls it "a brief network blip"; it says the connection is refused and
  what to check about your VPN.
- **One race per goal, as the game itself does it.** A goal any one of several races meets (for example one of
  Tenno Sho (Autumn), QE II Cup, Mile CS or Arima Kinen) used to put every one of those races in the career, often
  several big races in a row. Now only the race the game itself picks for the goal is entered; it reads
  "Goal · 1 of 4" in the race schedule, and the other slots are free for your own races.
- **The race schedule shows each trainee's goals as the game sets them.** Goals such as "Top 3 in 2 G1 races", which name no race, are listed
  in the year's goal strip. A trainee's own version of a race (and the newest trainees' Make Debut) is shown with
  its name, date and fan requirement.
- **The parent loop.** A new Looping box on the Training page: run every uma once, keep a fixed veteran, or loop a
  pool of veterans, with a read-only preview. Veterans the loop still needs are tagged and never deleted.
- **Veterans:** keep by the game's own rating (the Keep rating card), choose whether parents of other veterans are
  kept, Lock / Locked per row and Lock selected (sent on the account's visit), rank badges for all of the game's
  ranks, sorting in umas.gg's order, and umas.gg's Parent Search card.
- **Trainees tab** on each account: Potential Level and Star up, queued for the account's visit.
- **Skills:** the price is now the game's own (Fast Learner, and a gold skill's bundled white at its hint price).
  New opt-in **Aim for rank** switches spend leftover skill points for the most rank. Rank gates are read by
  skill id from the game's data.
- **Select parents:** every parent is the Veterans section's own card - click one open for its lineage, stats and
  aptitudes, tick its box to pick it - with bigger icons for the picks and no hover panels; a Simple / Advanced
  switch (Advanced is the Veterans filter panel), and a parent borrowed on umas.gg lands straight in the open picker.
- **The running career is shown** on the Training setup strip (deck and parents, read-only), beside your saved
  setup.
- **Clubs and profile:** club join requests can be checked; the Trainer Profile tab follows changes by itself and
  shows the parent's epithet and the account's title.
- **The Trainer Profile is in every build.** An account's Trainer Profile tab (main uma, parent, support card and
  bio, Randomize) is no longer a developer build's only, and the main uma can be chosen like the other three.
- **Up to 30 accounts.** The public build runs up to 30 accounts (was 18).
- **Fleet Setup in every build.** Automation > Fleet Setup, one setup written onto every account you pick
  (trainee, deck, friend card, parents, career options, Team Trials and clubs, the Dailies switches), is no longer
  a developer build's only. Preview shows each account's changes before Apply writes them, and Keep leaves a
  setting as the account has it.
- **Looks and pickers.** Uma icons show the whole square art everywhere (Statistics, Sessions, team rows, the
  Racing Uma slot), never cropped to a circle. Each scenario has its own colour on every scenario mark. Support
  Cards sit in two columns on a wide window. Skill sparks suggest from a short list you can move through with the
  arrow keys, and dropdown menus are as wide as their words. Fleet Setup's Trainee & deck slots are four tiles,
  and its friend card picker shows the card portraits Select a borrow card uses.
- **Career webhooks show the trainee's square icon** in the corner, in place of the card art.
- **Help** is brought up to date for this build.
- **Support cards:** uncap and level up all support cards; a card's limit breaks go in one request.
- **Events:** every unlocked event story episode is read; Run event now; the cards the last free pull drew are kept
  and shown; a refused story episode is tried once a game day, not every visit.
- **Training options, tidier.** Six cards instead of nine: Fan farming is part of Races to run, Delay banking and
  the blocking-career switch share an Independent Training card, and the umas.gg panel is gone from there.
- **Brighter greys.** The page, panels and cards use the slightly brighter neutral greys Icarus and Overseer
  now share; sections inside a dialog sit a step brighter so they read as separate panels.
- **Statistics, laid out as Overseer's History page.** Six cards (Career stats, Sessions, Leaderboard, Records,
  Hall of fame, Visits) each open a panel, above a Run history of every finished career: its trainee,
  scenario, grade, score, fans and five stats, filtered by range, scenario and name, with a CSV download. A career
  that is later deleted stays in the history. Trends look and work as Icarus's: two charts with a metric each,
  the five figures, grades and trainees in range. The dashboard's History and Trends tabs moved here.
- **Skills are picked for each trainee by default.** "Pick my list for each trainee" is now on for every account that
  never set it, so each career buys a list made for the trainee it raises. Switch it off, or edit the buy list, to
  go back to your own list.
- **The status rail, as Icarus has it.** One column with no tabs: Start / Visit all, Right now (with the Fleet bar),
  umas.gg in its own panel, Needs attention and Next - in the pop-out window too. Today's totals and Clubs & friends are on
  the Dashboard, the full log on Logs.
  The rail's tabs, Customise and its Hide / Pop out footer are gone: the two buttons at the top right, beside Discord,
  pop the rail out into its own window and hide or show it. The connection state (Live, Polling, Stale) is shown in
  the pill beside the Sundial logo, at one width, so the top bar's buttons no longer move when it changes.
- **Fixes:**
  - Replacing a refused sign-in device no longer marks the game version as bad when the new device opens a blank account (expected before the Data Link).
  - A device the game refuses again within 30 minutes of the last replacement is kept and tried again, instead of
    setting up another new one each visit.
  - The umas.gg panel on the status rail no longer shows a scrollbar that cut off its right edge.
  - Game maintenance no longer costs a saved sign-in. During maintenance (or a busy server, a restriction or a timed-out session) Sundial keeps the device it signs in from and tries it again later, instead of setting up a new one each time.
  - A refused borrowed parent falls back to your own parents for a saved (recorded) setup too.
  - Two quick Looping changes are both kept (the second used to undo the first).
  - The trainee picked on the Training tab is used even when the account has an older recorded setup; the
    recording only runs when no trainee is picked.
  - Dailies at the start of a schedule window that run past the window's end no longer start a career; a window
    start that keeps failing waits 5 minutes after the third try.
  - A closed Legend Race entry is tried again in 30 minutes, at most 3 times a day.
  - Newer trainees' Make Debut race comes from their own route, so their careers start (e.g. Mr. C.B.).
  - A cleared favourite mark no longer protects a veteran, and team members are never sent.
  - An unopenable config.json is left where it is, never set aside.
  - An open shop sale the account can't afford is no longer a warning.
  - The empty Borrowed list says why and offers Refresh roster.
- **Updates:** Roll back checks the kept build before swapping it in. The game-data refresh refuses an old or
  redirected master.mdb.
- **Game data** brought up to date from the game's own files.

## [1.3.8] — 2026-12-02

- **Grand Masters, proven live.** Grand Masters careers started, collected and banked across every training
  account on the day it opened. Account aging now trains Grand Masters too (it kept to Grand Concert before).
- **A deck the game never starts is fixed for the career.** Two cards of one character in the deck - a group card
  such as Heirs to the Throne counts for each of its members - made every start refused, and the account sat on
  "can't start with this setup". The weaker card is now swapped for the account's best other card, for that
  career only. Aging accounts too.
- **Sign-in never gets stuck and never strands you on a blank account.** A device the game refuses is replaced
  and your account Data Linked straight onto the new one - only when one of your switched-on accounts has its
  Trainer ID and Data Link password saved; otherwise the device is kept and Setup says what is missing.
- **No needless sign-in waits.** A failed sign-in is tried again 5 minutes later (it could wait up to an hour), and
  saving the fixed details tries it at once. A Data Link the game refuses for several accounts in a row is
  treated as a lock on the game's side, so no account is blamed for a wrong password.
- **A wrong password is never retried endlessly.** It is tried a few more times, minutes apart, then the account is
  skipped so the game has nothing to flag. Saving the right password brings it back at once.
- **umas.gg confirms the game version** as a second source. The game installed on this PC always decides; when it
  can't be read, umas.gg's confirmed version is used, only ever to raise the version. A missing or wrong answer
  changes nothing.
- **Paced fan farming:** never three or more races in a row unless they are all G1s.
- **Free single pulls are drawn too,** beside the free 10-pulls, and counted in the totals. The switch reads
  **Free pulls**.
- **Auto-select for Fan Bonus:** a button beside Auto-select on an account's support deck picks the five cards
  with the most Fan Bonus (then limit break). It never pairs a group card with one of its members.
- **A refused borrowed parent** switches to your own parents within a few tries, and the game's own borrow count
  is read so the day's borrows are never over-counted.
- **Quieter logs:** a busy game (208) while buying skills, a Grand Masters start, and a finished free-pull banner
  no longer log warnings.
- Visit history and Top accounts by fans names open umas.gg.
- **Game data brought up to date** from the game's own files: Grand Masters' skills (Wisdom and Blessing of the Sun, Sea and Earth), the newest skills, support cards, career routes, items and the newest trainees' track and distance grades (used to pick the races she is suited for).
- **Release hardening** (the 1.3.8 audit):
  - Three or more accounts with a wrong password in a row are no longer read as a game-side lock every cycle:
    each is tried a few times, then skipped, as a single wrong password is.
  - A new device is only set up when an account that will really sign in (switched on, not skipped) can be
    Data Linked onto it.
  - The deck fix never swaps in a card of the trainee's own character.
  - The update check refuses an oversized or absurdly nested release feed, and a download stops at the signed
    size instead of filling the disk.
  - Updated TLS libraries (rustls, webpki roots) and URL parsing, SQLite (rusqlite 0.41), zip and the signing library.
  - "API error 1055" at sign-in now says what fixes it: Sundial replaces the refused device itself, and needs one
    switched-on account's Trainer ID and Data Link password saved to link your account back. Signing in to Steam
    again does not help with that error.
  - If the game also refuses the brand-new device straight away, Sundial waits 30 minutes before it sets up
    another, so it never makes a new game account every cycle.
  - **Export log** ends with the newest line (the game layer comes first, then Sundial's own logs, oldest first).
  - The update bar shows the version the signed release really installs, updates are only downloaded over https,
    and game-data tables without a signed time are not taken.
  - umas.gg's answer is only used when it says it is for Global, was confirmed in the last 6 hours, and is at most one
    version step ahead.
  - Paced fan farming is strict: a G1 the bot picked never makes three races in a row that are not all G1s.
  - A borrowed parent is no longer dropped after a "try again next cycle" (213) answer.
  - Auto-select and the deck check count a group card (Heirs to the Throne) for each of its members.
  - Remote access: the sign-in link only redirects within the dashboard, and its cookie is Secure over https.
  - Game responses are capped at 64 MiB, and debug output never prints sign-in secrets.

## [1.3.7] — 2026-11-29

- **Grand Masters** (Global ~2026-12-02) can be picked for Independent Training. Its career calls go to the
  scenario's own endpoints, a Grand Masters career blocking training is deleted there (when Auto-discard is on),
  and the objectives are the standard route until the game's data has one of its own. A career in a scenario
  Sundial doesn't know yet gets no career call at all: the log says to finish or delete it in the game. Not
  tested live yet. Account aging keeps to the four scenarios Sundial has seen live.
- **umas.gg inside Sundial.** A new **umas.gg** page (key 9), umas.gg's panels on the Dashboard, the right-hand rail,
  an account's Overview, Fan farming, Team Trials, Veterans and Clubs, and links from trainer and club names.
  **Borrow** and **Request to join** on umas.gg act for your account in Sundial, after one confirmation. Clubs gains
  **Find a club**, and Select parents a **From umas.gg** tab. Data from umas.gg.
- **A borrowed parent's copy is never treated as your veteran.** While a career with a borrowed parent runs, the
  game keeps a temporary copy of that parent (and its two grandparents). Sundial no longer offers it as a parent,
  never picks it for Team Trials or the Daily Race, and never sends it for deletion.
- **Each trainee runs her own version of a race,** so races the game refused for some trainees now start.
- **Not enough TP waits at most 30 minutes** before looking again, instead of up to 6 hours.
- **Turning on Restore TP ends an account's wait for TP** to regenerate: its next visit starts at once.
- **A start the game refuses (501) right after a career is banked** is tried again a minute later, instead of
  being reported as a dead sign-in.
- **Several copies of Sundial can run.** A second copy opens on the next free dashboard port and never closes the
  first. Copies started from the same folder share the same accounts, so give each copy its own folder.
- **A click in the console window no longer freezes Sundial.**
- **A saved sign-in from another PC or Windows user** reads as "not saved" instead of stopping Sundial.
- **A Steam sign-in that times out is explained in plain words** (approve Steam Guard straight away; check a VPN,
  firewall, antivirus or the hosts file).
- **Veterans:** the filter searches parents and grandparents, laid out like umas.gg's parent search. A borrowed
  Parent 2 carries a **Borrowed** tag. Stats are coloured in the spark card and in Compare.
- **You can see what it is doing, and on which account,** during Visit all too: the right-hand rail, the account's
  card, the status bar and a line in Logs each time it moves on. Pages stay quick with many accounts, and the
  account list no longer reorders under the pointer (a click always opens the card you clicked).
- **An account you pause mid-cycle is skipped** instead of being visited anyway.
- **Settings:** on/off choices (the Schedule included) are checkboxes. The Training tab says when the rotation
  trains a different trainee than the one picked. The mouse wheel no longer changes a number box. The sidebar can
  be minimised (the `[` key).

## [1.3.6] — 2026-11-27

- **Sign-in fix: no more "won't send another signup".** On 1.3.5, signing in to Steam in Setup could use up
  Sundial's one sign-in on a Steam account with no game account yet, and every Start after it stopped with that
  message. Updating fixes an affected PC by itself: press Start and Sundial signs in, keeps the Steam account's
  game account, and Data Links your first account onto it. Setup's Steam check no longer contacts the game.
- **Switching accounts never gets stuck.** The account a Steam account holds is always kept, so a Data Link that
  fails (a mistyped password, a dropped connection) is simply tried again on the next Start. Going back to an
  earlier version keeps working too.

## [1.3.5] — 2026-11-22

- **Half-cost TP events are read from the game's own data.** While one is on for the scenario Independent
  Training runs, the TP refill only tops up to the event's cost (15 TP), even after a start was refused for TP.
  Earlier it filled to 30 TP and could spend carats a half-cost start never needed. Accounts > Events lists the
  half-cost TP events running now.
- **Sign-in can't make blank accounts.** Sundial declares the installed game's version, or a newer one the game
  itself accepted, never an older one, and never 1.36.0 (the version the game answers with blank accounts). A
  Steam account is signed up at most once. If the Steam seat already holds a blank account, the rotation Data
  Links your first account onto it instead of stopping. Entering 1.36.0 in Settings is refused with a plain
  message.
- **Independent Training never waits hours.** A full veteran box is checked again after 5, 15 and then every 30
  minutes, and the status says how full the box is. After three refused starts Sundial checks again every 30
  minutes (it was every 6 hours), and the status names the game's last answer. A collect, a dropped connection or
  a closed game window no longer leaves a career stuck.
- **Legend Races:** the daily Legend races share one play a day, so Sundial no longer enters a second daily race
  the game would refuse. A race the game refuses after the entry is reset, never left half-entered.
- **Daily Races:** a race the game holds open ("Scheduled") is finished or reset.
- **Events:** "Spin all coins at once" spins every roulette coin on the visit, and turns the event missions on too.
- **TP refill** never spends Star Fruit or Handmade Chocolates.
- **Borrowed cards:** a pinned borrowed support card the game refuses is tested once without it, and set aside
  if it was the cause.
- **Game version** 1.35.5.
- **Logs:** a long log shared from Sundial is cleaned line by line instead of coming out as "<redacted>".
- **New cards:** a card the game's data on this PC doesn't have yet ("Unknown card #..." or "Uma ...") says why
  in its tooltip: open the game once so it downloads the new data, and Sundial picks the name up by itself.

## [1.3.4] — 2026-11-17

- **Edit a deck, or build a new one, from Select deck.** Every deck slot is listed: a saved deck has an Edit
  button, an empty slot a Build deck button, and + New deck under the list goes into the first empty slot. The
  editor shows the five picks and every support card you own, with search and a type filter, and refuses two
  cards of the same character. Saving uses the same save as Recommend's "Save as new deck".
- **A finished career's veteran shows at once.** Select parents, the rotation editor and the Veterans page now
  see the new veteran as soon as the career is banked, instead of a visit or more later.
- **A new account's first career starts on the visit that builds its deck.** Account aging filled deck 1,
  but the career start in the same visit still saw the deck as empty and stopped at "Training can't start
  with this setup" until the next visit.
- **Sundial starts on a PC without the Visual C++ Redistributable.** Earlier 1.3 builds could ask for
  `vcruntime140.dll` on such a PC; the runtime is now built into Sundial.exe.
- **After an update the browser shows the new dashboard.** Sundial now tells the browser to check the page
  and every script and stylesheet it loads each time, so from 1.3.4 on an update shows at once. Coming from
  1.3.3 or older, the browser may still hold the old page: reload once (Ctrl+F5 if it still looks old).

## [1.3.3] — 2026-11-16

- **Sign-in works again.** Since 12 November Sundial had been telling the game it was version 1.36.0,
  a version that does not exist yet (the game is 1.35.3). From 16 November the game treated that version
  differently: signing in handed out a new blank account ("the Steam seat holds a blank account") and every
  Data Link was refused with error 701, even with the right password. Sundial now declares the game's real
  version, and an install that picked up 1.36.0 fixes itself on update. When the game updates, Sundial now
  finds the new version by trying the smallest step first.
- **Sundial remembers the device each Steam account is signed in on.** After a Data Link, the next start
  continues on that device instead of signing in from a new one each time, as the game itself does.
- **Auto-delete can free up to 200 veterans each time** (was 50). Set it on the Veterans page or the
  account's Training settings.
- **Daily Races run all of today's plays at once** with the game's Multi Race when the tier is one the
  account has already cleared, using Daily Race Tickets only.
- **Club auto-donate gives to every open request in one go**, like the game's own donate button.
- **The gift box is emptied past the game's 100-a-press limit** (up to five presses a visit).
- **The TP refill never spends paid carats**, and it now uses every TP item the game has, including the
  event ones.
- **Roulette:** a "server busy" answer no longer stops the spins until the next sitting, and a missing game
  data file is now said plainly instead of silently skipping the roulette.
- **Remote access:** "Copy access link" gives `http://<host>:<port>` when Sundial is reached directly, and
  `https://<host>` only for a tunnel.
- **A network hiccup while Sundial checks for a game update can no longer make it declare a wrong game
  version.**
- **Sundial uses the exact game version from the installed game**, as Icarus does, when the game is
  installed on the same PC (Settings shows "read from the installed game").
- **The public build runs up to 18 accounts** (was 12).

## [1.3.2] — 2026-11-07

- **Game data from the 7 November update:** Daitaku Helios as a trainee, six new support cards and their
  hint skills, ten new skills and a new career route.
- **The TP refill buys TP after a half-cost TP event ends.** An account that had learned the 15 TP
  cost read its TP as enough, the 30 TP start was refused, and it waited hours for TP to regenerate.
  Any start refused for TP with the refill on now gets one retry about 2 minutes later that refills
  to the regular cost. The log no longer says "Turn on TP refill" to an account that has it on.
- **Auto-delete no longer runs on every visit.** After a clean-up, the next one waits until the box
  has grown by at least 20 veterans: at a point drawn between 40% and 80% of the box, or later when
  that point would come too soon.
- **No more "switch the account to a scenario" when a TP campaign ends.** The game answers an ended
  15 TP campaign with the same code as an ended scenario event, and the start search told users to
  change scenario before the next line tried the regular cost. It now only notes the answer.
- **Start checks the career again, as in 1.2.** Pressing Start lifts the waits 1.3 added (the game
  was busy, no max-limit-break friend card, a setup or game-data recheck, the time-budget hold, and
  the hour's hold after the game was opened somewhere else), so every account with Independent
  Training on tries its career straight away.
- **Long dailies no longer crowd out training.** The event roulette and free pulls made visits long
  enough that the start search had no time left and was put off, visit after visit, while only the
  dailies ran. Training now always gets at least 10 minutes once the dailies are done.
- **Auto-delete is off by default again, as in 1.2.** 1.3.1 switched it on for every account that
  had never touched it, and players lost veterans they never chose to delete. An account where you
  switched it on yourself keeps it on.
- **The Training settings are back at the top of the Training tab**, right under Scenario and
  Training type: When to stop, TP refill, borrowed parents, races, auto-delete, banking delay.
- **Auto-delete no longer touches parents you set.** The Training tab's parents, every rotation
  row's parents and your Team Trials team are protected, not only the career being started.
- **Stop after drinks** (Training tab > When to stop): Independent Training switches itself off
  once the TP refill has used that many Toughness drinks. Handy for half-TP events.
- **A guest parent per rotation row.** Each trainee in Schedule & Rotation can borrow her own
  friend's veteran as Parent 2, or none, or follow the Training tab.
- **Easier to read at a glance, as 1.2 was:**
  - a paused account is dimmed again, and an account with Independent Training off says
    "Dailies only" instead of "Waiting";
  - the Now and Next lines on account cards show two lines instead of one;
  - the short notes under each Training option ("Both = drinks first.", "0 = off.") stay on the
    page, and on a phone or tablet every note shows;
  - the status rail opens on a new All tab with every card stacked;
  - the Automation switch reads "Automation on" or "Paused";
  - the reason Run now isn't ready sits beside it again;
  - Steam sign-in is a button on the Accounts page again, not in a menu;
  - the sidebar keeps its labels on 1366 and 1440 px laptop screens;
  - auto-delete is titled "Auto-delete weak veterans" and says it works well before the box fills.
- **An account with Independent Training off says so.** The switch read "Enabled" whether it was on or off,
  and the card said "Ready to run" beside an off switch, so a new account sat collecting rewards for hours.
  The switch now reads On or Off, the card says "Off: switch it on to start careers", and the checklist
  names it. Daily automation's switch reads On or Off too.
- **The Catalogue is the Icarus Suite.** Sundial, UmamusumeX, Overseer, Fortuna and Icarus, each on a
  card in the umex.gg look, with its logo, one line on what it does and a link to its website.
- **The status rail looks like the rest of the dashboard**, as Icarus's does: its cards share the main
  panels' look, everything listed in them (what needs attention, what's next, today's counts, the live tail)
  sits on its own tile, the tabs and the Hide / Customise / Pop out bar are rounded button bars, and the
  status card turns green while Sundial is running.
- **Race banners are bigger in the race schedule**, beside the race name instead of squeezed under it, and
  19 dirt and local races that showed no banner now have one.
- **Each trainee runs in her own style.** Every Independent Training career used to start as a Front
  runner, whatever the uma. It now starts with her own running style from the game data, as the game
  itself does (Gold Ship as an End closer, Mihono Bourbon in front), and in a rotation each trainee
  uses hers. **Running style** (Training tab, beside Training type) shows it selected; pick another
  to make every trainee run that way, or "use hers" to go back. A recorded setup runs in the style
  it was recorded with, unless you pick one.
- **The Training tab follows Icarus's order:** Scenario, Training type and Running style, then the Preset
  with its Skills, Racing and Schedule & Rotation cards, then the option cards under a divider.

---

## [1.3.1] — 2026-11-01

- **The Daily Shop buys on a default install.** With the game-data path left empty the shop had no
  catalog, found nothing to map, and logged "already cleared". When nothing is bought, the log now
  says why.
- **Auto-delete is on by default and works ahead of the box.** Weak veterans are cleaned at a random
  point between 40% and 80% of the box, drawn anew each time, about 40 to 50 at a go. A full box is
  now the rare case. An account that turned it off stays off, and protected veterans are never touched.
- **Auto-resolve is on unless an account turned it off.** Accounts that never touched the setting
  stopped on blocks a working trainee would have cleared.
- **A shared log names none of your folders**, and its header no longer mentions Python.
- **The whole interface is the new one**, shared in look and layout with Icarus. There is no switch back
  to the old one. Account tabs follow Icarus's order, and the status rail has Customise instead of Expand.
- **master.mdb: "Use this" now holds.** You can choose any copy, older ones included, and Sundial stays
  on it until you press Back to automatic. Before, a newer copy took over again.

---

## [1.3] — 2026-10-28 · Rebuilt from the ground up, and a start that always stops when you say so

**1.3 is the same Sundial, rebuilt.** Every part of it — sign-in, Independent Training,
dailies, clubs and friends, the schedule, the updater, the dashboard's server — was
rewritten in Rust and checked, piece by piece, against what 1.2 does. Your accounts,
settings, statistics and logs carry straight over, the dashboard looks and works the
same, and every page keeps its place. What changes is underneath: one self-contained
`Sundial.exe` with no Python runtime inside it, and a program that is a good deal harder
to pick apart or tamper with.

The rebuild was also a line-by-line audit. Everything it turned up is fixed here — most
importantly **the start search that couldn't be stopped**: a trainee the game kept
refusing could hold an account for days, borrowing the same card over and over, and
Stop and Pause didn't reach it. Now they always do, a setup the game refuses outright is
set aside with the game's reason, and the account moves on.

Also here: the **character rotation**, **Roll back** for updates, the fix for the
**"Event Ended" starts** after a Training campaign, and Sundial now **ignores a hosts-file
redirect** of the game's address, which otherwise left the bot stuck "recovering".

### Highlights

- **One file, rebuilt in Rust.** Still just `Sundial.exe` — now with no Python runtime
  inside it. The dashboard, the game tables and the helper files it carries are
  encrypted inside the exe and checked on every start, and its hard limits check each
  other, so changing one on its own gets you nowhere.
- **Stop means stop, everywhere.** Stop and Pause end an Independent Training start
  search wherever it is running — the loop's visit or a run you started from the
  account's page — and a refused setup no longer comes back every few minutes.
- **Character rotation.** Queue trainees per account, each with its own deck, parents
  and preset, and decide what happens when the queue ends.
- **Roll back** an update from Settings with one button, and forward again.
- **The game's address can't be hijacked by the hosts file.** A hosts-file entry (left
  by another program) that pointed the game somewhere else made every request fail while
  the dashboard blamed "a brief network blip". Sundial now looks the game's address up
  without the hosts file, and if something on the PC is intercepting the connection, it
  says so.

### Added

- **Account aging.** A fresh reroll account can be put through a one-time onboarding: it picks
  and levels the best deck it can with what it already has (EXP, duplicate cards and Monies -
  never carats), runs one career with every trainee it owns (refilling TP from drinks and
  carats when it runs out), then picks its Team Trials team from those trainees, which
  lifts its team rank to E3 or above and unlocks clubs. Then it graduates and is never aged again. A trainee the game won't
  start is skipped, and the card names her and says why. Turn it on from an account's Overview
  (**Start aging**) or when importing from Fortuna. The account's card shows the stage; graduation is a feed line.
- **Fortuna accounts.** *Accounts > Fortuna accounts* lists the accounts a Fortuna on this PC
  has rerolled and brings the ones you tick in, optionally straight into aging. Sundial only
  reads Fortuna's list, never changes it, and never shows or logs a Data Link password.
  **Undo** takes the last import back out. Accounts added while the bot runs join the running
  cycle.
- **Event missions and the roulette.** Each visit can claim the event's missions and spin its
  roulette, in a few varied sittings a day, paced like a player watching the spins. The status
  says when it's spinning. It's on by default.
- **Free 10-pulls.** Each visit draws every banner's free 10-pulls, all of them: a banner that
  shows 6 left has 7, and Sundial keeps drawing while the game still shows one. It never makes a
  paid pull. Turn it off per account under *Dailies* (**Free 10-pulls**), or for one banner on
  the account's *Events* tab, which also shows what the last visit drew.
- **Schedule & Rotation**, a third card on every account's Training tab. Its
  **Schedule** tab is the week schedule from Settings. Its **Rotation** tab is that
  account's **character rotation**: queue trainees, set how many careers each runs, and
  drag to reorder.
  - Each row can pick its own **support deck**, **parents** and **preset**. Unset means
    the Training tab's choice.
  - When the queue ends, Sundial can **Loop**, **Stop** (the account's Independent
    Training switches off) or **Keep the last** trainee.
  - If a trainee can't start as set up, Sundial **fixes it for that career**:
    - parents of her own character are re-picked;
    - a deck or borrowed card that holds her character is swapped for another saved deck
      or an unpinned borrow.

    She is skipped only when she isn't owned, the game refused her today, or no fix
    works. While the rotation is on, its counts replace *Careers to run*.
- **Roll back** in Settings > Updates switches to the version this install ran before its
  last update. Every update already kept that build as `Sundial.exe.old`. The version
  running now is kept in its place, so the same button switches forward again, or you can
  update normally. Accounts, settings and statistics are untouched.
- **Clear** button inside the race schedule editor.
- The log export now includes the game layer's log (scrubbed), and a refused start lists
  the game's codes.
- **Accounts in "Needs attention" are links.** Click one — on the status rail, in its
  pop-out, or on the dashboard's fleet card — and that account opens. From the pop-out
  it brings the main window forward. "Sign into Steam" opens the Steam sign-in in
  Settings.
- **The game's answer to every refused start attempt is logged** (in the detailed log),
  and each search closes with a count of the codes the game gave, so a log export shows
  exactly why a trainee wouldn't start.

### Changed

- **A new look.** Sundial has a new logo, on the exe and in the browser tab.
- **Bigger cards on the Fortuna page.** Each account's row is taller, and its SSR cards are
  half again as large.
- **Sundial is written in Rust.** One self-contained `Sundial.exe` with no Python runtime
  inside it. The files it needs at run time are
  carried inside the exe, so an update — which swaps that one file — always brings
  everything with it.
- **A setup the game refuses outright is set aside.** When the game has refused a
  trainee's exact setup, Sundial remembers it — across restarts — and parks that account's
  Independent Training straight away next time, naming the game's reason, instead of
  searching again. Pressing **Start** yourself is what gives it another try; the boot
  auto-start and the schedule don't.
- **A search that runs out of time counts.** A visit whose start search ended on its time
  limit after the game had refused it now counts towards parking the account, as a
  refusal does, so a start that can't happen stops being retried.
- **Turning Independent Training off** for an account stops its start search and cancels
  a run started from its page.
- **Future scenarios get their objectives.** A scenario the game adds later now
  starts with the standard objective races, as the first three scenarios do, instead of
  none (which the game would refuse).
- **Discord webhooks on www., ptb. and canary. addresses** (`www.discord.com`,
  `www.discordapp.com`, `ptb.discordapp.com`, `canary.discordapp.com`) get proper Discord
  posts, not a plain message.
- **A file check that can't decide is no longer called "tampered".** When Windows can't
  say whether a file's signature is good, Sundial reports that the check could not decide
  — not evidence of tampering. A wrong signer is still flagged.
- **Team Trials on an account with no veterans** now says it doesn't have a different
  character for each of the 5 races yet, instead of "already the best (0 points)". A team
  slot left empty (shown to the game as no runner) is no longer counted as filled, so a
  team with a gap is never treated as complete.

### Fixed

- **Aging finishes.** A trainee the game never accepts is skipped instead of holding the
  account forever, and aging never trains a trainee twice. The Team Trials team and the last
  deck top-up wait until the last career has banked. Stop and Finish during a career let
  that career bank first. Aging runs the newest scenario Sundial knows, and an account
  already at the club rank graduates at once, with its deck and items left alone.
- **Fortuna 2.0.** Accounts from a Fortuna that keeps its Data Link passwords encrypted are
  read correctly instead of showing "No password". An account Fortuna hasn't finished, or
  whose password was saved on another PC or Windows user, says so.
- **"Today" on the dashboard** is the game day in every time zone, not only UTC.
- **No request flood after a restart.** A dashboard tab left open while Sundial restarts no
  longer re-reads every account non-stop.
- **Clearer daily-race messages.** Each "why nothing ran" line says what actually happened.
  A Daily Races refusal (code 102) is asked again a few times and stops when you press Stop.
- **A deleted account's name starts clean.** A new account with the same name no longer
  inherits the old one's aging or veterans.
- **When the game's reply is lost.** If a reply goes missing after the game has already
  acted (a network drop or a server error page), Sundial no longer treats that as "the game
  said no":
  - A Daily Race entry that went through is finished instead of being left half-entered.
  - Veterans that were deleted are counted.
  - A sale, voucher or donation says it may have gone through, so you can check before trying
    again.
- **No more endless borrowing.** When the game refuses a start with a borrowed parent at
  every TP cost and Agenda shape, Sundial no longer runs a long search with that parent,
  re-borrowing your support card over and over. It retries with your own parents in the same
  visit.
- **No TP bought during half-TP events.** An account that already has enough TP for a
  half-cost start no longer buys TP first. Sundial tries the cheaper start. It buys TP only if
  the game says there isn't enough, then tries again two minutes later.
- **Both kinds of Legend Race.** On a day with a limited Legend Race event, the permanent daily
  Legend Race runs too, and the other way round. Before, the first one done closed Legend Races
  for the day.
- **The newest game data, even with two copies.** If a PC has more than one copy of the game's
  data, Sundial now reads the newest by what it contains, not by file date or by which one is
  configured. New cards and banners no longer go missing.
- **Smaller fixes.** Copy diagnostics names the account on each attention line. Run logs no
  longer write many lines twice. A start that can't be built waits before it is tried again
  instead of retrying every cycle.
**Independent Training**

- **"Event Ended" (2509) on every start after an Independent Training campaign ended.**
  Sundial remembers the TP cost the game last accepted, and during the campaign that was
  15 TP. When the campaign ended, the game answered every 15-TP start with 2509, and
  Sundial stopped instead of trying the regular cost. It now drops the ended campaign's
  cost and tries the regular one.
- **Haru Urara could never start Independent Training.** Her route's group races are now
  sent the way the game expects them.
- **The account's card names the scenario a career is really running**, not the one the
  account is set to, and the trainee actually on it.
- **The next-action line says what an account is waiting for** instead of always offering to
  start Independent Training.
- **Aging's training waits for its deck**, and the deck step is paced so the game doesn't
  answer "busy".
- **A few trainees could never start Independent Training** — Daiwa Scarlet whenever your
  in-game Agenda or race schedule held Tokyo Yushun, and Narita Brian always. On a turn
  where a trainee's route offers two objective races, Sundial sometimes picked the one the
  game never runs in an Independent Training career, so every start was refused and the
  account searched endlessly. It now always picks the one the game requires, and says so
  when that overrides your Agenda or schedule.
- **Independent Training could never start when the game's published TP cost wasn't the
  real one** (for example, 45 published but 30 charged). Sundial now also tries the
  setup's own cost and the standard cost as a last resort, then remembers whichever the
  game accepts.
- **Not enough TP no longer parks the account.** When the game refused a start for lack of
  TP (1052), the account counted it as a refused start and, after three, parked for hours —
  whole fleets stopped overnight this way. Sundial now waits just as long as the TP needs to
  come back, without counting it against the account, and starts then.
- **A career was never started with an empty borrowed-card slot** — the game refuses
  those. If the borrow list can't be refreshed, Sundial keeps the card already chosen, and
  if the card you selected isn't being offered, it waits for the next visit instead.
- **Pause** now also stops an Independent Training start search that's in progress.
- **A start search that could never be stopped.** A trainee the game kept refusing could
  hold an account for days: the visit's search always ran out of time, which never
  counted against the setup, so it was never parked. A run started from the account's
  page ignored Stop altogether and retried every 5 to 60 minutes forever, holding the
  account's seat so nothing else could run, and each restart jumped straight back in.
  Stop and Pause now end it at once, and the account moves on.
- **The run started from an account's page went quiet** in its log after its first 200
  lines. Its log now streams to the end.
- **Event boost was never used by the rotation.** With an account's event boost switched
  on, the loop's own careers started unboosted during a story event; only careers
  started by hand were boosted. Rotation careers now get the boost too.
- **Time limit per visit.** The configured time each account gets per visit was never
  passed on to the start search, so a cut-short search always said 1200 seconds. It now
  uses — and names — your setting.
- **The skill buyer could pay twice for a white skill.** When a trainee's own white skill
  was also the first step of a gold skill on the list, the gold's purchase bought it and
  the next step sent it again — spending its points twice, or writing an owned skill off
  as refused.
- **Skills Sundial couldn't afford** were listed as "refused by the game" in the career
  report. A skill turned down only because the skill points ran out is no longer called
  refused.
- **A trainee could be passed over forever** when Sundial stamped a refusal without a
  date; that refusal now expires with the day as it should.
- **Another trainee's shop settings** could carry into the next career, so it was told
  the previous trainee's skill limits.
- **A half-filled parent plan** (one parent picked, the other empty) stopped the account
  starting at all.
- **When a parent veteran was gone**, the parents of every rotation row for that trainee
  were cleared; now only the rows whose pair contains that veteran are.
- **The career webhook could list the previous career's purchases** when a career bought
  nothing, and the career's "Sparks:" line never appeared in the log.
- **Trainee names carried a bogus "(Alt 2)"** — almost every name in the trainee list.
- **A "resource version changed" answer (214)** failed the call instead of retrying it
  under the new version.
- **A re-sync during a start search (213)** skipped the very attempt that was likely
  right, and could then teach every later start on that account a wrong value.

**Dailies, rewards and social**

- **Daily Races stopped on accounts after their first full day.** Sundial learned the
  3-race limit only by trying a 4th race. The game accepts that entry and then refuses
  it, and the half-entered race blocked Daily Races from the next day on. The limit now
  defaults to the game's 3.
- **A daily race whose result couldn't be read** was left half-entered, which blocked
  Daily Races until it was cleared.
- **Team Trials kept an incomplete team forever** when it out-scored every complete
  team — so Team Trials never ran. A full team now always replaces an incomplete one.
- **Team Trials automation never rested.** On a held battle it re-read the Team Trials
  page on every visit, and on an account with fewer than 5 characters it logged a
  failure on every visit. It now waits quietly for the daily reset; the buttons on the
  account's page work as before.
- **A Daily Race entry is never sent twice.** When the game answered "busy" to a race
  entry, Sundial entered again — on top of a race that had already landed. It now checks
  first: a race that went through is finished and counted.
- **"Daily Races: not available on this account" now says why:** not unlocked on that
  account yet, or already cleared or closed today — instead of guessing.
- **"Daily Races stuck at scheduled" now says why.** When the game refuses Daily Races'
  race list (code 102) or Sundial holds a mode for a few minutes after it opens, the
  account's Dailies tab shows "Last attempt today" with the reason in plain words — what
  the game said, when, and that Sundial asks again every visit — instead of leaving the
  mode at "scheduled" with nothing in the log. Sundial also asks the game once or twice
  more before giving up on the list (quietly, in the debug log). The underlying refusal
  is not fully understood yet: on some days the game keeps refusing until the 11:00 US
  Eastern reset, and racing once by hand in the game has cleared it.
- **A veteran list the game failed to send** was reported as "this account has no veterans
  yet". It now says the veterans couldn't be read and tries again next visit.
- **Legend Race:** a selected race that is no longer offered (an ended event) is skipped
  with a clear message instead of being entered and refused.
- **Team Trials** is no longer skipped as "a race with no runner" when the saved team just
  hadn't loaded — the team is read again first.
- **A race replay too short to read** now says to check for a Sundial update instead of
  reporting a misleading refusal.
- **A Team Trials team change is never sent twice.** A "server busy" answer used to
  re-send it, which could misreport ranks or refuse a held battle.
- **A refused "claim all"** of presents was counted as collected.
- **Claims ignored the game's network block.** While the game was holding requests back,
  reward claims were still sent, and a block they ran into didn't start the wait.
- **A sign-in fetched a new Steam ticket on every "please sign in again" (709)** — now
  once per sign-in, as intended.
- **The second Steam account's sign-in** retried with the first Steam account's ticket.

**Veterans**

- **Deleting veterans could skip every protection.** For an account whose saved name had
  a trailing space, the Veterans page found the account but read an empty roster — so
  favourites, locked veterans and the parents in use were not protected. They are now.
- **A veteran whose rank didn't load** showed as flagged for deletion.
- **Veteran deletes gave up when the game was busy.** A big delete that the game turned
  down as a whole was retried one veteran at a time with no pause, the game answered
  "servers busy" to many of them, and every one was reported as "it may be in use
  in-game" and left. Deletes are now paced; a "busy" answer is checked against the live
  list and retried (up to 3 times), a veteran the game already removed counts as deleted,
  and anything left over says why — busy, a data mismatch, or genuinely in use.

**Loop, schedule and settings**

- **One bad saved value could stall the whole fleet.** A hand-edited or damaged value —
  an account's Trainer ID that isn't a number, a counter in the rotation records, the
  per-account time budget — made every cycle fail, or reset lifetime totals to zero on
  the next save. Each is now read safely and the rest carries on.
- **"Bot stopped" was never sent when the loop ended by itself** (a run limit reached, or
  a rule that stops it), so the run time kept counting and webhooks never said it had
  stopped.
- **"Stopping — waiting…" could stick** after a Stop during a single run, and a loop that
  had already ended could still be paused.
- **A race schedule saved another way** skipped the rule of one race per career turn.
  Every save now applies it.
- **A rotation queue file edited by hand** no longer breaks every visit.
- **A damaged history line stopped Sundial from starting**, and a damaged statistics
  summary wasn't rebuilt.
- **A damaged dashboard port value** with an unusual digit in it crashed the start.
- **One bad notification setting turned all notifications off**, and one odd field in a
  career dropped its whole post.
- **The Webhooks page** couldn't load or save with a non-number timeout, and saving
  failed when one stored webhook was malformed.
- **One bad entry in the game's code list** blanked the explanation of every game error.
- **A hand-edited account list** with one bad Trainer ID failed the whole Accounts page.
- **An empty card list** was kept until restart instead of being read again.
- **A hand-edited schedule state file silently stopped the schedule** until it was fixed,
  and a damaged value in an account's saved state could make that account never due for
  a visit. Both are read safely now.
- **Maintenance is recognised** even when the game's code list file is missing or
  damaged, so Sundial waits instead of retrying through it.
- **A schedule file saved by Notepad or PowerShell** (with a byte-order mark) is read
  normally instead of being set aside and the schedule switched off.
- **The licence's online clock** read a server time given without a time zone as local
  time, several hours off.

**Sign-in, updates and security**

- **A web page could stop your bot.** A crafted link to the dashboard could trip its
  integrity check and stop the loop until a restart. Such a request is now simply not
  found.
- **A Steam sign-in that fails because Steam is redirected to this PC** (a hosts-file
  entry left by a Steam accelerator) now says so and names the lines to remove. A hosts
  file saved with a byte-order mark no longer hides the first such line.
- **Logs and log exports hide more secrets.** Some sign-in details could appear in the
  log or a log export unmasked — a Steam refresh token written as `refreshToken`, API-key
  headers, a session ticket, the rest of a cookie after its first part, login tokens and
  very short passwords. They're all masked now, and nothing that was masked before is
  shown.
- **A certificate failure on the game connection** now reads "Something on this PC is
  intercepting the connection to the game" instead of "a brief network blip".
- **A Steam sign-in that worked was thrown away** when Steam's output mentioned a rate
  limit, forcing another Steam login — exactly what feeds the rate limit. A successful
  sign-in is now kept.
- **A saved Steam session** could be cut off half-written by a crash.
- **The Steam helper** could be left running after an unexpected answer.
- **Roll back** was hidden when the note of the kept version was damaged; it is offered
  without the version now.
- **A damaged licence file** stopped the licence check even though the secure copy was
  intact.
- **The update check** could fail on an unexpected answer instead of reporting it.
- **An update could fail right after downloading** ("the process cannot access the file
  because it is being used by another process") when antivirus was still scanning the new
  `Sundial.exe`. Sundial now waits a moment and tries again, and if the file stays locked
  it says so plainly and asks you to try again in a minute.
- **A Steam sign-in that fails for an unknown reason now keeps your saved session**
  instead of asking for your password again - fewer Steam Guard codes and no extra hit on
  Steam's login limit. A session Steam says has expired (or one Steam answers with a
  Steam Guard request) still falls back to your password.
