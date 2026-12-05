# Changelog

Releases before 0.7.0 are described on the GitHub Releases page and in the git history.

## 0.43.2 — 2026-12-05

### New
- **Regulation Set M-D** (2 Dec 2026 – 3 Mar 2027) is in and live: 24 more Pokémon (Heatran, Latias, Latios, the Regis, Cobalion, Terrakion, Virizion, Dondozo, Tatsugiri, Battle Bond Greninja and others), Mega Latias, Mega Latios, Mega Heatran (Water Compaction) and Mega Tatsugiri (Special Order), and eight items: Choice Band, Choice Specs, Assault Vest, Weakness Policy, Mirror Herb, Adrenaline Orb, Toxic Orb and Flame Orb. Nothing was removed.

### Changed
- **Ranked Seasons M-8 and M-9** are known to the regulation banner: M-9 runs on Reg M-D and the ladder resets on 6 Jan 2027, 01:59 UTC.
- **Meta tab:** Reg M-D starts from Reg M-C's usage for what is still allowed, until its own data arrives.

### Fixed
- **Data scripts in a folder with spaces in its path** can download their sources again.

## 0.43.1 — 2026-11-11

### Fixed
- **A team shared by another account stays view-only after a reload.** Its shared marker was dropped on load for account owners, so it became editable and was treated as your own.
- **Edit team, reload, Save still offers “Update”.** The link between the build and the saved team now survives a reload, so Save no longer makes a second copy.
- **“Copy to <regulation>” no longer loses the copy.** It was attached to the builder's hidden scratch draft, so the new variation never showed in Saved teams. It now joins the saved team you were editing.
- **No more “2 EVs unallocated” on a normal max spread.** The standard 252/252/4 spread no longer carries a permanent warning.
- **The threat report under Trick Room** now uses your worst case for a Mega Pokémon, as the report promises.
- **Variation labels no longer repeat** after deleting one, and a variation whose parent is itself a variation is tidied up on load, sync and import. Editing an empty slot no longer marks the team as edited.
- **Sync tells you what went wrong.** A refusal from the server (not a friend, account disabled, …) is shown as it is instead of “Your sign-in has expired”; labelling teams while a sync runs is no longer lost; shared folders no longer vanish when a friend's shared data is large; sharing by `@username` answers the same for unknown and non-friend names.
- **A Showdown import with notes stays open** so you can read them. A failed Pokédex or Pokénav load shows Retry. The desktop update banner can be brought back after dismissing it. The Nature picker keeps focus, fits a phone and closes only when you mean it to. Escape while renaming a saved team no longer closes the dialog. Several small buttons now meet the 44 pt touch size.
- **Worker:** the last admin can't be removed by two simultaneous requests, a repeat “Bring my teams from before” changes nothing, IPv6 addresses are limited by their /64, and `/api/session/renew` no longer ends on a JSON page when accounts are on.

### Changed
- **Stop sharing, Leave and Unlink ask first**, as the UI guide says.
- **Tooling:** the data scripts work on Windows, a crash in the weekly data audit no longer opens a false “data differs” issue, the iPhone-size tests also run for service-worker and Worker changes, deploys pin the wrangler version, and unused code and duplicated helpers were removed.

## 0.43.0 — 2026-11-05

### New
- **Save team suggests your other teams' names.** Under the name field, *Add to one of your teams* lists your saved teams (all of them while the name is empty or still *Untitled Team*, otherwise those containing what you typed). One tap fills the name and Save then asks whether to add the build as a variation or overwrite it, so a variation no longer needs the exact name remembered.

### Fixed
- **A saved team no longer appears twice in Saved teams.** The builder works on a scratch draft named *Untitled Team*; it was listed next to the team you had just saved. The open draft (and any empty unnamed team) is now left out of the list; a build that was left behind with Pokémon in it is still shown so nothing is lost.

## 0.42.0 — 2026-11-05

### New
- **Saved teams show which device made and last edited them.** With sync on and teams from two or more devices, each saved team (and variation) has a chip such as *Made on Phone · edited on Desktop* with a phone / tablet / computer icon, a **Show** filter (*All teams / Made on … / Edited on …*, remembered on the device), and a *New from Desktop* mark on teams that arrived through sync until you open them. A device is recognised by a stable id, so renaming it updates its labels. Settings → Sync has **Label unlabelled teams as this device** for teams from before this version; it asks first, doesn't count as an edit and causes no conflict copies (docs/SYNC.md).

### Changed
- **Sync flushes unsent edits when the app goes to the background.** On a phone the 5-second wait before an edit is sent never runs if iOS freezes the app first. Now, when the app is hidden (or the page is closed) with unsent changes, it sends them at once with a keepalive request (the newest documents first, up to 60 KB; the rest on the next run). A saved "unsent edits" flag means an app that was killed before sending still pushes on its next start.
- **Sync no longer hangs on a request that never answers.** Requests give up after 20 seconds (retried after 10 s, 30 s, 2 min), and a run that is still going after that is abandoned when the app comes back to the front, so "Sync now", foregrounding and the 3-minute tick start a fresh one. An abandoned run can't apply old results or save an older cursor.
- **Sync diagnostics** (Settings → Sync) now show the unsent changes, the unsent-edits flag, the app version and the last background push; *Copy diagnostics* includes them (docs/SYNC.md says how to read it).

### Fixed
- **An edit made on a device whose clock ran behind could be lost.** An edit is now always stamped after the version it was made on, so it can't look older than what it edits. A delete only beats an edit when it is more than 2 minutes later (it was 5 seconds), and an edit that survives a delete is restamped so the server accepts it.
- **A per-element overflow check.** A new end-to-end check looks at every element's box on phone-sized screens, not just the page width, so a button or chip running off the edge of a card is caught (docs/UI.md, *No overflow on phones*). Also fixed: the match log list and statistics filters, panel headers with several buttons, and tab bars at 320 px.

## 0.41.1 — 2026-11-05

### New
- **Threat report: Tailwind and All hits.** The report has *Your Tailwind* and *Their Tailwind* toggles, and an *All hits* toggle that counts every hit of multi-hit moves (Population Bomb, Triple Axel…) instead of the usual expected number. Under Trick Room it now says a Pokémon "moves before" another instead of "outspeeds".
- **Damage Calc: number of hits.** A multi-hit move has a hits chooser (1–5 where the move allows it), shows the hit count of the result, and counts Population Bomb and Triple Axel hits by accuracy, with Wide Lens, Skill Link and Loaded Dice.

## 0.41.0 — 2026-11-04

### New
- **Reverse search: start from an idea.** The empty screen now offers one-tap starting points instead of a bare prompt: Pokémon that one-shot the most-used Pokémon of the live meta, Pokémon that survive their strongest hits, and users of Fake Out, Trick Room, Tailwind or Wide Guard (only moves legal in the chosen regulation). A tap fills in the conditions; change anything afterwards.
- **Outline strength and brightness.** Settings → Appearance has two sliders: how strong the Sticker outlines are (10–100, default 65) and the overall brightness (70–110, default 100). Both are remembered on this device.

## 0.40.2 — 2026-11-05

### New
- **OHKO report: filter by move, see every Pokémon, edit an opponent's build.** Analyse → OHKO can be narrowed to one move, lists the full Pokémon list under *Details*, and lets you change an opponent's build (item, spread, moves) to see how the knock-outs change.

## 0.40.1 — 2026-11-04

### Changed
- **Pokénav game data is no longer downloaded with the app.** The offline copy is about 9 MB smaller: a game's Pokénav Atlas is kept on the device the first time you open it, and works offline from then on. Games whose Pokénav you haven't opened yet aren't available offline until you have.

## 0.40.0 — 2026-11-04

### New
- **Item-boosted stats show as a green bar.** In Team overview, a Pokémon holding Choice Band, Choice Specs, Choice Scarf or Assault Vest shows the boosted stat in green, with a green bar running past the normal one in the Stats tab and in the Speed order (a Choice Scarf's Speed). Items that change no stat are unchanged.

## 0.39.3 — 2026-11-03

### Fixed
- **Saved teams layout on phones.** On an iPhone the list could slide sideways and clip names and buttons: a team's action row (Share, Overview, Edit team, duplicate, delete) didn't wrap, and confirming a delete widened it further. *Edit team* now has a full-width row of its own, the other actions are one row of small buttons, confirmations wrap, variation rows wrap too, dates are shorter, and no sheet can scroll sideways any more.
- **Signing back in on the installed iPhone app.** The Home Screen app can't keep a Cloudflare sign-in (iOS gives it cookies of its own, and the login sheet ended on a white page). Settings → Sync now has *Link this phone with a pairing code* (make the code in Safari or on a computer): a linked phone syncs without any Cloudflare cookie. When the session has expired and the phone isn't linked, the app says *Session expired: link this phone with a code, or sign in from Safari.*, never navigates to the login by itself, and opens from its cache as before.

## 0.39.2 — 2026-10-28

### Fixed
- **Signing in again no longer ends on a black screen.** After the Cloudflare Access login the browser returns through `/cdn-cgi/access/callback`; the app's offline copy answered that address itself, so the login never completed and the app opened at an address where none of its files exist. The offline copy now leaves everything under `/cdn-cgi/` (and `/api/`) to the network.
- **The offline copy never keeps a login redirect or a web page in place of a file.** An update that cannot download all of its files is dropped as a whole and the running version is left untouched; files stored from a bad answer by an older version are downloaded again.
- **A screen that stays blank explains itself.** If the app has drawn nothing after 8 seconds or its script fails to load, a plain message offers *Reload*, *Reset app cache* (never touches your teams or matches) and *Sign in again*.
- A phone that is already stuck needs a one-time manual step to receive this fix: see docs/SYNC.md → *A blank screen*.

## 0.39.1 — 2026-10-20

### Fixed
- **A crashing screen no longer blanks the app.** If a screen hits an error, or its file is gone because the app was updated while the tab was open, it now says so with *Try again* / *Reload*, and the header and navigation keep working. Your teams and matches are not touched.
- **You are told when teams or matches can't be saved.** A full or blocked browser store used to lose edits silently; the app now shows one notice suggesting a JSON backup.
- **Meta tab links** only open when they are plain web addresses.
- Server: answers can't be sniffed as another type, a server error answers in JSON, an oversized request is refused before it is read, and the pairing-code limit also covers IPv6 address rotation.
- Dependencies updated within their versions (clears the two dev-only audit findings); the site also sends `Strict-Transport-Security`.

## 0.39.0 — 2026-10-20

### Changed
- The go-live checklist (docs/ACCOUNTS_MANUAL_STEPS.md) is final: backups first, your account and your old teams, a test account and a friend, then `AUTH_MODE=accounts`, Access on Bypass, an optional rate-limit rule and the invites, with how to roll each step back.
- The server check in Settings → Sync keeps working once Cloudflare Access is on Bypass (it says nothing about any account), and `npm run admin -- list` shows whether each account has brought its old teams over.

## 0.38.0 — 2026-10-20

### New
- **Settings → Friends.** Add a friend by username (they see your request; the app answers the same whether or not the name exists), or make a friend code (`FR-XXXXX-XXXXX`, once, for 7 days) to send over any chat: whoever enters it is your friend at once. Accept or decline requests, cancel yours, remove a friend or block someone. A dot on More → Settings says when a request is waiting. `#friends` and *Friends* in the search open it.

### Changed
- **Sharing is between friends.** With an account, the Share dialog and *Share my matches* pick from your friends instead of asking for an e-mail. Removing or blocking a friend stops everything shared between you at once. People who already shared with each other before accounts are friends from the start.

## 0.37.0 — 2026-10-20

### Changed
- **Sync and sharing use your account.** Once you're logged in (Settings → Account), your devices sync as your account, whichever way you reach the app; the desktop app logs in with your username and password instead of a pairing code (a pairing link made before keeps working for now). Logging out keeps the teams on the device and turns sync off there.
- **Share with `@username`.** The Share dialog takes a friend's username (`@misty`) as well as an e-mail, and shared teams and match logs are labelled with their name. Someone whose account an admin disabled disappears from your shares until they are enabled again.
- A new account syncs only after *Bring my teams from before* is done or skipped, so the teams from before can always be brought over.

## 0.36.0 — 2026-10-20

### New
- **Settings → Account → Bring my teams from before.** Right after making an account (and in Settings → Account until you do it or skip it), the app offers to move everything you synced with your Cloudflare sign-in into the account: teams with their folders, the match log, what you shared and what was shared with you, and linked desktop apps. It says which e-mail and how much before you confirm. Nothing is copied twice, no conflict copies appear and every device keeps syncing. It works in the browser that is signed in with Cloudflare, for an account that has nothing of its own yet; *Skip* if you have nothing from before.
- A weekly encrypted backup of the sync database (a GitHub Action; it needs two secrets, see docs/ACCOUNTS_MANUAL_STEPS.md), and `npm run admin -- claim <email> <username> --backup <file>` / `unclaim <username>` for doing or undoing the same move from a terminal.

## 0.35.0 — 2026-10-20

### New
- **Settings → Account → Admin: invites and accounts.** Admins can make an invite (with a note for themselves and how long it stays valid, 1 hour to 30 days); the code is shown once, to copy and send. The list shows whether each invite is open, used (and by whom), expired or revoked, and an open one can be revoked. The accounts list shows everyone's role, devices and last visit; an admin can disable an account (it is signed out everywhere at once), enable it again, make or remove an admin (never the last one), and make a one-time password reset code (it asks for your own password first, works once for 24 hours, and the person enters it under *Forgot password?*).
- `npm run admin -- list | invite | reset | disable | enable | bootstrap` does the same from a terminal, for when nobody can get into the app (docs/ACCOUNTS.md).

## 0.34.0 — 2026-10-20

### New
- **Settings → Account: create an account and log in.** Once the server has accounts switched on, Settings → Account lets you create an account with an invite code, a username and a password, log in, and reset a forgotten password with your recovery code. The recovery code is shown once, with a copy button and an *I saved it* tick. Signed in, the same place shows your devices (sign any of them out), lets you change the password, make a new recovery code, log out, or log out everywhere. The app works exactly as before without an account, and sync still uses your Cloudflare sign-in for now.
- **Sign in again, without leaving the screen.** When a device's session ends (signed out from another device, or expired), the banner at the top says so and *Sign in again* opens a small login dialog right there.
- A one-time card, *Make an account to sync and share*, once accounts are on. *Not now* hides it for good.
- `#account` (and *Account* in the search, Ctrl/⌘ K) opens Settings → Account.

### Changed
- Your password never leaves the device: the app stretches it into a key (which takes a moment) and sends only that.

## 0.33.0 — 2026-10-20

### New
- **Own accounts, groundwork (not switched on yet).** The server can now create accounts with a username and password, invite-only, with long-lived device sessions and a recovery code. Nothing changes in the app until the owner turns it on; sign-in is still Cloudflare Access. docs/ACCOUNTS_PLAN.md has the whole plan and docs/ACCOUNTS_MANUAL_STEPS.md the checklist.

### Changed
- The site now asks search engines not to index it (`robots.txt` and an `X-Robots-Tag` header).

## 0.32.0 — 2026-10-19

### New
- **Sync → Sign in again, inside the installed app.** When your Cloudflare Access session expires, a banner at the top of the app says *Your sign-in has expired. Tap Sign in again.* with a **Sign in again** button (also in Settings → Sync). It opens the sign-in inside the app's own window and brings you back, so there is no more deleting and re-adding the home-screen app. The banner can be dismissed; the header's sync light turns red until you sign in.
- **Sync status light and “Sync problem” chip.** A small dot in the header (when sync is on): green = synced in the last 10 minutes, amber = older or offline, red = a problem. Other errors show a *Sync problem* chip that opens Settings → Sync. Settings → Sync says *Last synced 5 min ago*.
- **Sync diagnostics and server check.** Settings → Sync has a *Sync diagnostics* section (cursor, known documents, last attempt, last error with its HTTP status, what the last run received and sent) with *Copy diagnostics* (no tokens or e-mail addresses), and one line from the server's new health check: *Server ready*, *Database migration missing: 0004*, and so on.

### Changed
- **Sync keeps itself up to date.** Besides starting, focusing and editing, it now syncs when the connection comes back and every 3 minutes while the app is visible. After a network failure it retries after 10 s, 30 s and 2 min (not when the sign-in expired or sync isn't set up). A failed push never loses the pulled changes or your local edits.
- **Deploys apply the database migrations first.** `npm run deploy` runs `wrangler d1 migrations apply` before `wrangler deploy`; docs/SYNC.md and docs/IPHONE_APP.md say how to set it as the Workers Builds deploy command.

### Fixed
- **“Reload the page” did nothing after the sign-in expired.** The service worker answered every navigation, including /api/*, with the cached app, so a reload never reached Cloudflare Access. Navigations to /api/ now go to the network.

## 0.31.0 — 2026-10-18

### New
- **Build → what a move knocks out.** Every damaging move in the builder has a small crosshair button. It opens a list of what that move, on that Pokémon with its own item, nature and stat points, one-shots, one-shots on a high roll and two-shots, among the 60 most used Pokémon (each with its most-used set, a Mega Stone holder as the Mega). Champions only, no field conditions.
- **Pokédex → Learns a move of a type.** A small, folded row under the type filter keeps only the Pokémon that can learn a move of a type (for example the Mega Evolutions that learn a Fire move). It combines with the Pokémon type filter, the Mega list and the regulation picker.

## 0.30.0 — 2026-10-18

### New
- **Reverse search → Edit build.** Every answer has an *Edit build* button that opens the same compact editor the targets have (item, ability, nature, stat points, four moves). The search re-runs for that Pokémon and the card updates; if the new build no longer meets the conditions it stays, flagged, until you close the editor, then drops out. Builds are kept per species ("Custom build"), with *Reset to default* on the card and *Reset all* (both undoable). They are what *Add to team* and *Open in Calc* use, and what *Has to know a move* builds on. Giving a Pokémon its Mega Stone makes it a Mega-capable answer, tried as the Mega and as the base form.
- **Reverse search → Try Mega Stones.** Off by default. On, every Pokémon that can Mega Evolve and isn't holding its stone is also tried holding it, as a separate "with <Stone>" answer (for example Medicham-Mega for "one-shots Golisopod"). Off, the answers are exactly as before.

### Fixed
- **Reverse search → Golisopod still found nothing.** A target added before the meta data had finished loading kept the generic build (no item, so never Mega Golisopod) even after it loaded, so Fire attackers never showed up. Targets you haven't edited are now rebuilt from the most-used sets as soon as they arrive.

## 0.29.0 — 2026-10-17

### New
- **Season reset in the regulation banner.** Build shows the running ranked season and when the ladder resets, in your own timezone. The weekly regulation check keeps the season dates up to date.

## 0.28.0 — 2026-10-08

### New
- **Speed control check.** Analyse → Threats and Game day now say whether your team leans on Tailwind or Trick Room: how often you move first against the common Pokémon (or the six they showed) with the plan off and on, a warning when one Pokémon is the only setter, and a warning when a team with no speed control is mostly outsped (and when it looks built for a room it can't set).
- **Reverse search → Isn't one-shot by.** A new condition: no move of the target's can one-shot the Pokémon (every roll of its strongest move stays under 100%), with the worst hit shown. It gives the same answers as *Survives* one hit.

### Changed
- **Reverse search.** A target holding its Mega Stone is now calculated as the Mega, not as "worst of base and Mega", so Fire attackers show up for Golisopod (Bug/Steel once Mega Evolved). Each such condition has a *Form* switch (Mega / Base) to calculate against the base form without changing the item.
- **Analyse → Threats and OHKO.** The same fix: a most-used set holding its Mega Stone is calculated as the Mega (it was read as the worse of base and Mega, so Fire never counted against Golisopod). Each such threat has a Mega / Base switch; Teammate suggestions and benchmarks use the Mega too.
- **Bring planner and Game day.** Their Pokémon holding a Mega Stone are planned against as the Mega (types included), each with a Mega / Base switch.
- **Reverse search.** An answer holding its Mega Stone is tried as the Mega and as the base form separately, and the card says which form(s) meet the conditions (Open in Calc loads that form).

## 0.27.0 — 2026-10-06

### New
- **Keyboard shortcuts.** Press `g` then `b`, `c`, `a`, `d`, `n`, `m`, `g`, `e`, `r` or `f` to go to Build, Calc, Analyse, Pokédex, Pokénav, Match log, Game day, Meta, Reverse search or Regulation diff; `/` opens the search and `?` lists them (also in Settings → Keyboard shortcuts). They stay out of the way while you type in a field or have a dialog open.
- **Analyse → Threats.** The report remembers how many threats you chose and the field (weather, terrain, Trick Room) between visits, the table is a single Tab stop you move through with the arrow keys, and opening the calculator or optimiser from a cell offers a *Back to the Threat report* button. **Meta** remembers its tab and period too.
- **Undo for small deletes.** Deleting a logged match, removing a benchmark or an optimiser goal, and resetting Pokénav progress now offer Undo in a toast instead of asking first (or, for a match, doing nothing). An Undo toast stays when other messages arrive.

### Changed
- **Build.** On a phone the stat calculator is open by default (it's half of building a set); fold it and it stays folded.
- **Analyse.** The type matrices work from the keyboard and with a screen reader: every cell is a button with its full type name, and tapping it lists each member's multiplier. Game day's matchups use the same blue and orange as the Threat report and read out once in words.
- **Pinch zoom is back.** The page can be zoomed again, which people with low vision need; form fields stay 16 px so iPhones don't zoom into them on their own.
- **Colour palettes.** Every palette now darkens or lightens the green, amber, red and stat colours until they read on its surfaces; some palettes in the light theme were just under the contrast limit. A card inside a panel in the Sticker look no longer carries a second hard shadow.
- **Dialogs and menus.** Closing a dialog gives focus back to where you were (it used to fall to the top of the page), and smooth scrolling is skipped when your device asks for reduced motion.
- **Faster start.** The first load is about 13 KB smaller and the offline download about 0.6 MB smaller: the saved teams, import/export, save and settings dialogs load when first opened (and in the background when idle), and the Threat report no longer carries a second copy of the data.

### Fixed
- **Build.** The nature ＋/− buttons in the stat calculator were hard to read in the dark theme when active.
- **Pokénav.** The page scrolled sideways on a phone; the game chips and tabs are now full-size touch targets, as are the Pokédex type filters, the Calc *Load* buttons and the CRIT chip.
- **Settings → Sync.** When sync isn't set up on a deployment, the message now says which setting is missing (the database, or the Access settings) and which step in docs/SYNC.md fixes it.

## 0.26.0 — 2026-10-06

### New
- **Sticker look.** Panels, buttons, fields, chips, tabs, menus, sheets and the type-matrix cells now have thick outlines and a hard offset shadow that presses flat when you tap. It is the new default; Settings → Appearance → *Style* switches back to **Classic**.
- **Colour palette picker.** Settings → Appearance has six preset palettes and two sliders (hue and vividness). Every palette is adjusted to keep text readable (WCAG AA) in light and dark, and works with both styles.

### Changed
- **Explanations sit behind an info button.** The long help text on the type matrices, speed order, move coverage, Compare and the Threat and OHKO reports opens from a round info button in the panel header instead of always taking up space.

### Fixed
- **Desktop releases publish again.** The release pipeline created the release in the separate releases repository without telling GitHub which branch to tag, so every release since the move there failed. 0.24.0 and 0.25.0 therefore never reached the desktop app: this is the first release that carries them (the new Analyse tab, Settings → Navigation, search, Game day, the pairing code and everything else listed below).
- **A brand-new install no longer opens the What's new sheet.** The starter team was mistaken for a saved one, so a first launch looked like an update.

## 0.25.0 — 2026-10-06

### New
- **Link the desktop app to your phone with a pairing code.** On the phone or website open Settings → Sync → *Make a pairing code*, then paste the copied link (or type the server address and code) into the desktop app's Settings → Sync. The desktop app then syncs your teams, match log and shared teams like the web app, and you can unlink any desktop app from the phone. Codes are single-use and expire after 10 minutes; the desktop's device token can be revoked at any time.

### Setup (once, by hand: see docs/SYNC.md → *Linking the desktop app*)
- Apply the new D1 migrations (`0003`, `0004`) before the deploy, and add a Cloudflare Access **Bypass** application for exactly `/api/device/*`. Until then the web and phone sync work as before and linking answers with an error.

## 0.24.0 — 2026-10-05

### New
- **Analyse** (main bar, between Calc and Pokédex): Team overview, Speed tiers, the Threat report, the OHKO lists and Compare are now tabs of one view with a single team picker, so you can analyse any saved or shared team without opening it in the builder. `#analyse/speed`, `#analyse/ohko/to` and so on open a tab; every old link (`#speed`, `#threats`, `#ohko`, `#ohkod`, `#showcase`, `#compare`) still works. The two OHKO entries in the menu are one tab with its two lists.
- **Search everything** (Ctrl/⌘ + K, or the search button in the header): find any screen or Analyse tab, your saved teams, a Pokémon (its Pokédex page, or the Calc with it as the attacker), a Pokénav game or a setting.
- **What's new**: after an update a sheet lists what changed since the version you last saw, with a **Try it** link on the notes that name a screen. Settings → What's new shows it any time.

- **Automatic archetype tags.** The app now works out a team's archetype (Rain, Sun, Sand, Snow, Trick Room, Tailwind, Hyper Offense, Bulky Offense, Balance, Stall) from its Pokémon, with the reasons. The match form suggests one for an empty archetype field (one tap to use it); the match log's stats offer **Tag N untagged matches** with a preview and an Undo; saved teams and Team overview show archetype chips. A tag you wrote yourself is never changed.

- **Game day**: team preview to a logged match on one phone screen. Tap their six (a grid of the most used, a search, recent opponents), get the plan (bring four, lead two, why, the main risk, two more plans a tap away), a 6×6 grid of matchups and the speed order of all twelve with Tailwind and Trick Room toggles, note what they show during the game, then tap **Win** or **Loss**: the match is logged with what you brought and led, what they showed and brought, and the archetypes the app worked out, and the next game starts on the same team. Start it from the Match log's **Start a match**, More → Game day, Analyse or the search. The game in progress survives a reload.

- **Benchmarks, notes and a team sheet.** Goals you build a spread for (survive a move, outspeed a Pokémon, KO) can be kept as *benchmarks* on the Pokémon (a box in the Optimise dialog, or **Keep as benchmark** on a Speed tiers or Threat report row). Each shows ✓/✗ for the set as it is now in the editor and in Team overview's Stats tab; when the meta or a regulation change makes a held benchmark stop holding, Team check says so and the Regulation banner lists the ones that would break in the live regulation. Every Pokémon also has a 300-character **Notes** field, and each team has team notes and **matchup notes** (a plan per kind of opponent, with up to two leads). Team overview's new **Notes & sheet** tab edits them and gives a printable **team sheet** (Print, black on white in any theme; Copy as text) with the sets, notes, speed order, matchup notes, replica code and the Showdown export. Benchmarks and notes travel with share codes, backups and cloud sync.

- **Meta trends.** The Meta tab has a **Trends** tab (Rising, Falling, New in the top 20, Dropped out) comparing today's ranking with 7 days ago, 30 days ago or the season start, with text like “▲ 9 places in 7 days” (blue for gains, amber for losses, never colour alone); every Pokémon's card has a small trend line with its own period switch; and Analyse → Threats shows **Rising threats**, Pokémon climbing the ranking that beat several of your team. The history (`meta-history.json`, about 3 KB gzipped, loaded only when needed) is appended by the twice-daily meta job and was backfilled from every daily in-game snapshot since the season began. A change of source (in-game rank vs Smogon %) or of ranked season is shown as a break and never compared across.

- **Tournament teams.** Meta has a **Teams** tab with the top 8 of recent online VGC tournaments (events with 32+ players in the last 60 days, from Limitless open team sheets): six sprites, placing, event and date; filters for Pokémon (several), archetype, Mega and dates; sort by date or placing; and “Source: Limitless” with a link on every team. Open a team for its sets and **Import as a team** (saved in “Tournament teams”, source link in the notes), **Compare with mine**, **Plan vs this team** (the bring planner with their known sets) or **Practice in Game day** (their six pre-filled). Team sheets carry no spreads, so an imported team gets each Pokémon's most common meta spread (or an estimate from base stats) and every set says “Spread estimated”.

- **Choose your main tabs.** Settings → Navigation lets you pick what the bottom bar (phone, 2 to 4 tabs) and the top bar (desktop, 3 to 6) show; everything else is under More, and Reset restores the default. For **Pokémon Champions** the default bar no longer has Pokénav (it has no use there): Reverse search takes its place, and Pokénav stays one hash (`#atlas`), search or a chosen tab away.

- **Suggest a teammate.** With 1 to 5 Pokémon on a Champions team, **Suggest a teammate** (Team check in the builder, and Analyse → Overview) ranks the ten best Pokémon for the empty slots, each on its most-used set, with up to three reasons: what it resists of your shared weaknesses (abilities included), what it hits super-effectively that your team can't, how often it is paired with your members, a role your team lacks (speed control, Fake Out, Intimidate, redirection, Wide Guard), and which threat that beats several of yours it OHKOs or outspeeds and 2HKOs. **Add to team** (with Undo), **Open in Calc** and **Find in Reverse search** are on every card; “Include every legal Pokémon” widens it to Pokémon without usage data. The item and species clauses are respected, a second Mega Stone holder is allowed but marked, and the damage checks run on a shortlist in the background worker, so the list firms up as results arrive.

- **Pokénav data gaps (Generations 1 to 4), closed or explained.** Before → after, per game:
  - *Trainers with no location*: Diamond 296 → 268 (28 placed from Platinum's data for the same named trainer, marked unverified: Diamond's zone scripts are compiled bytecode), Platinum 245 → 244 (Cyrus in the Distortion World placed), Ruby 125 → 69 (the scripts name trainers by where they stand, and `constants/version.inc` says which entry that is: the Magma and Aqua hideouts' grunts, admins and leaders are placed), HeartGold 111 → 96 (the Elite Four, Lance and the Victory Road, Mt. Silver, Goldenrod Underground and Battle Frontier zones now count), FireRed 35 and Emerald 27 unchanged. Every one that has no map is now in an **Other trainers** list (Trainers page) with the reason: 204 of Platinum's are unused placeholder slots (185 “Mickey/Angelica” dummies and 19 `UNUSED`), 5 are the Battleground, 35 the Pokémon Center daily trainers' shared script.
  - *Wild-encounter places with no map* are listed without a pin: a **Roaming** entry in every game that has roaming Pokémon (Johto, Hoenn, Sinnoh, Kanto), Emerald's Terra Cave, Marine Cave, Navel Rock, Birth Island and Faraway Island, HeartGold's region-wide tables (`unknown-all-poliwag`, `-rattata`, `-bugs`), and the Pokémon Center / Poké Mart tables. Platinum's and Diamond's four sea routes (220, 223, 226, 230) point at their land route (one map in the game); the Battle Frontier gateway is attached to its gate map.
  - *Gold 439 and Crystal 473 trainers*: not a parsing gap. The other 56 (Gold) and 68 (Crystal) parties in `parties.asm` are referenced by no map or script of the decompilation (checked by searching it for each id), so they are unused leftovers; they are now in the file as unplaced Other trainers, so both show 495 of 495 and 541 of 541.
  - *Hidden items*: Platinum's 257-entry table has 27 slots no map uses (unused, not missing); HeartGold 213 → 232 found (every one of its 231 entries is on a zone); Red's and Yellow's missing one is on `UNUSED_MAP_6F`, a map the game never reaches.
  - Not done: NPC dialogue coverage (lower priority; Emerald 1027 of 1366 and FireRed 585 of 812 are unchanged).

- **Item icons.** Fairy Feather (and every other item that had a plain grey gem) now has a proper icon: Fairy Feather a pink feather, the new Mega Stones a gem in their Pokémon's type colour (gold-rimmed for Mega-Z), mails, badges, berries, boxes, tickets and the Game Corner coin their own look. 165 items that only had a placeholder because the old games spell them differently (Elixer, Blk Apricorn, Rm. 1 Key, X Defend, every TM and HM by move type…) now use the real artwork. These stylised icons stay until official art exists.

### Changed
- **The menu is reorganised.** More now holds Match log, Meta, a Tools group (Reverse search, Regulation diff) and Settings. On a phone the bottom bar is Build, Calc, Analyse, Pokédex and More, with Pokénav under More.
- **Desktop updates now come from a separate public releases repository** (`Mernhil/pokemon-team-builder-releases`), so the app's own repository can be made private. This is the transition release: it is published to both places, so apps installed before it find it where they always looked. Nothing changes in the app itself.
- **Fewer CI minutes:** documentation-only changes skip CI, and the iPhone WebKit tests run only on a pull request that changes the app.
- **Champions learnsets come from Showdown's current Champions data** (a newer pinned checkout) instead of the older @pkmn/mods release, for every Pokémon it covers (@pkmn/dex and @pkmn/mods are already at their latest versions).
- The single-file artifact build is gone (the app ships as the web app and the desktop app), and the regulation banner no longer says when the data was "checked".

### Fixed
- **Champions data audit** (`npm run data:audit`, also a weekly check against Showdown) found and fixed these gaps: the Squawkabilly colour formes (Blue, White, Yellow) were missing from Reg M-C, and 41 Pokémon had learnsets that lagged Showdown's current Champions data: about 70 moves were missing (Slash on Absol, Aegislash, Gallade, Skarmory and more; Megahorn on Gogoat; Wish on Indeedee; Sirfetch'd, Golisopod and Grapploct lacked a dozen each) and about 80 were wrongly listed (Toxic, Swagger and Double Team on Mr. Mime, Farfetch'd and Golisopod). 22 intentional differences are explained in `scripts/audit-allowlist.json` (for example the new Megas' abilities, which follow the announcements rather than Showdown's placeholders).

## 0.23.0 — 2026-10-05

### New
- **Team overview** (More → *Team overview*, or **Overview** on a team in Saved teams): pick a saved team (or the build in progress) and see all of it at a glance, read-only, like the in-game team screen. **Moves & More** shows each Pokémon's ability, item and moves, **Stats** its finished stats with their SP or EVs and the nature's raised and lowered stat, and **Team** the speed order and both type matrices. The six Pokémon sit two to a row, so the whole team fits one phone screen; *Show Megas* switches the cards to the Mega formes.
- **Reverse search: "Has to know a move".** Pick up to four moves every answer has to know, alone or on top of the other conditions, e.g. a Fake Out user that one-shots Sylveon. Only Pokémon that can learn the move in the format show up, and each is built to know it: if its usual set lacks the move, it goes in place of a status move first (then its last attack), and the result says what it replaced. The calculations use the build with the move in it.

## 0.22.0 — 2026-10-04

### New
- **Recommended items and way to use** (Champions): a light-bulb info button next to the held item's own lists the items people actually run on that Pokémon, with usage %. A **Recommended way to use** section under the Pokémon shows its most-used items (tap one to take it), ability, nature, spread and moves, and **Use the most-used build** applies them all in one go (Undo puts yours back).

### Fixed
- **Abilities now count in the type matrices and suggestions.** Rotom-Wash with Levitate was shown weak to Ground. The defensive matrix, Team check's *Most exposed to* and its suggestions now apply Levitate, Flash Fire, Water Absorb, Volt Absorb, Lightning Rod, Storm Drain, Sap Sipper, Motor Drive, Earth Eater, Well-Baked Body, Dry Skin, Thick Fat, Heatproof, Water Bubble, Fluffy, Purifying Salt and Wonder Guard (and a Mega Stone holder's Mega ability). The offensive matrices, the calculator's move coverage, Matchup builder, bring planner and Reverse search's *resists* condition apply the Pokémon's own abilities too: Pixilate, Aerilate, Refrigerate, Galvanize and Normalize, Scrappy and Mind's Eye, Tinted Lens, and Mold Breaker ignoring the target's ability. A Pokémon's Pokédex page lists what each of its abilities does to incoming types.

## 0.21.1 — 2026-10-04

### Fixed
- **Damage Calc:** the ability's info card now describes the Mega's ability while a Pokémon is Mega Evolved (Chandelure-Mega showed Flash Fire's description next to Infiltrator).

## 0.21.0 — 2026-10-04

### New
- **OHKO reports** (Team check links, and More → *OHKO’d by* / *Can OHKO*): for each of your Pokémon, which of the most-used Pokémon can OHKO it, and which of them it can OHKO. Guaranteed OHKOs come first, then ones that only happen on some damage rolls (switch those off with *Possible OHKOs*), each with the move, the damage, who moves first and its usage; tap a row to open it in the Damage Calc. Same engine and meta data as the Threat report; Champions only.
- **Edit team** in Saved teams: loads a saved team (or one of its variations) into the builder so you can change it; **Save** then offers to *Update* that team, or save the result as a separate one.

### Changed
- **Saved teams no longer change while you build.** Saving keeps a copy and leaves your build open as a separate draft, so trying a change after saving no longer alters the saved team. A saved team only changes when you Save over it from an Edit team session. Opening, duplicating, importing or adding a variation also loads a draft copy. A saved team that an older version left open is kept as it was, with a draft copy in the builder.
- **Reverse search and Optimise spread use the builder's stat sliders and nature picker** for the opposing Pokémon (with the nature +/− buttons and presets), instead of number boxes and a drop-down.

## 0.20.0 — 2026-10-04

### New
- **Move coverage in the Damage Calc:** a panel under Results shows, for each side, the best multiplier of the moves currently selected against all 18 types (×2, ×1, ½, 0), updating live as you change a move. It counts the types the move hits super-effectively, lists the ones that resist or block it, and outlines the opposing Pokémon's own types. Hover a type to see which moves reach that multiplier.

### Changed
- **Type filters show the type badges.** The Pokédex list's *Type* dropdown is now a row of type badges (tap one to filter, tap it again or *All types* to clear), the same control as the Moves tab's type filter.
- **Optimise spread is more granular.** When you add a goal, the other Pokémon's move now comes with one-tap suggestions (the moves people actually run on it, with usage %, or your own moves for *Knock out*) and the builder's full move search over its whole learnset. Only attacking moves can be added. A new section under the goal lets you edit the other Pokémon's item, ability, nature and spread (SP or EVs) before you add it, for Survive, Knock out and Outspeed goals.

## 0.19.0 — 2026-10-04

### New
- **Reverse search** (More → Reverse search): say what a Pokémon has to do and get every Pokémon that does it. Combine conditions: *one-shots* a Pokémon (guaranteed, or "possible OHKO counts"), *survives* it (one or two hits), *resists* its attacking types, *outspeeds* it (Trick Room aware). The opponent loads its most-used set, which you can edit, and weather, terrain and Trick Room can be set. Answers use the same engine as the Damage Calc, show the numbers behind them ("Armor Cannon 181–212% · takes up to 64% from Throat Chop") and have **Add to team** and **Open in Calc**. Pokémon with usage data are judged on their most-used set; the rest get a generic attacker build with no item, and every result says which one it used.
- **Mega Evolutions in the Champions Pokédex:** a **Mega Evolutions** mode lists the Megas of a regulation in Pokédex order, a Pokémon's Megas side by side (Charizard X then Y, Garchomp then Mega-Z), with the stone and the regulation each arrived in. A new **Regulation** picker browses the roster as it was in M-A, M-B or M-C. A Mega's page shows its Pokémon's moves, and **Add to team** adds that Pokémon holding the stone.
- **Pokédex Moves tab:** filter a Pokémon's moves by type.
- **Aegislash and Palafin forms:** the stats panel switches between Base and Blade (or Hero) with both sets of stats side by side. The Damage Calc now uses Blade stats when Aegislash attacks and Shield stats when it defends (Palafin stays in its base form unless you pick Hero), everywhere the calculator is used (Threat report, bring planner, optimiser, reverse search). A **Form** choice (Auto / Base / Blade or Hero) in the calculator and Advanced details overrides it.
- **The game's own Battle Data** is now the Meta tab's first source for the live regulation (ranked usage from the Champions Battle Data screen, via a community mirror). It publishes a usage *rank*, not a percentage, so the Meta tab, Threat report, Speed tiers and Team check show "#3" where there is no percentage. Smogon still covers ended regulations and is the fallback.
- **Type matrices:** the defensive matrix and Team check now read weak / resist / **immune**, so a Pokémon that takes no damage from a type (Aegislash and Fighting) is called out instead of counted as a resist. The offensive matrix separates resisted hits from moves with **no effect**.

### Changed
- **Teams are named when you save them.** The team-name box in the header is gone (edits already save into the open team, so it and the Save dialog were two ways to name a team and made same-named copies). Rename a team in Saved teams.
- **Save under a name that is taken** asks whether to add the build as a variation of that team (the default) or overwrite it.
- **Clear this team** on a saved or named team starts a fresh team and leaves the saved one as it was, with Undo. Before, it emptied the saved team.

### Fixed
- **Champions move pools:** evolutions now inherit their pre-evolutions' egg and level-up moves. Rillaboom was missing Fake Out (it is Grookey's egg move); 72 moves were missing across 43 Pokémon, including Pawmot's Fake Out, Cinderace's High Jump Kick and Sucker Punch, Persian-Alola's Parting Shot and Wigglytuff's Wish.
- **Meowstic's Megas** were listed as ordinary Pokémon in the Pokédex and the species picker; they are Megas now. Legends: Z-A was also missing Mega Meowstic, Tatsugiri and Magearna.

## 0.18.0 — 2026-10-03

### New
- **Playthrough / Nuzlocke tracker:** a **Run** page in Pokénav (next to Map, Items, Trainers and Progress) for every game, with several runs per game and a run switcher. Log what you meet in each place with one tap (caught, fainted, fled), gifts and trades by hand, keep your party, box and graveyard (with where and why a Pokémon died), and set your own rules: first encounter per area, dupes clause (it knows evolution lines), shiny clause, species clause, soft or hard level caps and your own notes. A summary at the top shows badges, how many are alive or dead and the **next level cap** ("Next cap: 26 (Fantina)"), and warns when a party member is over it. **Next boss** shows the next Gym leader, Elite Four member or Champion's team, how your party's types fare against it, **Calc vs boss** in the game's own format and **Load party into Builder**. On the map, places show whether their wild encounter is available, used or absent. Encounters-only games (Gen 5 onward) track encounters, the party and deaths, without caps or bosses.

## 0.17.0 — 2026-10-03

### New
- **Share teams with a friend:** with sync on, the share button on a saved team shares it and all its variations with one other person as *can view* or *can edit*. Their copy appears under **Shared with me** with your name on it; a view-only team opens read-only with **Make my own copy**, and with *can edit* they can change it and add variations (your own sync receives their changes). If you both change the same team, the older change is kept as a team of the editor's own, so nothing is lost. You can stop sharing any time and the other person can leave. Set a display name in Settings → Sync.
- **Share your match log** (view only): your friend's matches show up as a separate choice in the Match log and Meta tabs (*Mine / their name / Both of us*) and only count in your statistics when you pick *Both of us*.
- **Notices:** a toast tells you when the other person changed something you can see ("Ash updated “Rain M-C” 2 h ago.").
- **Compare teams** (More → Compare teams): two teams side by side (yours, shared, or two variations of one team) with both type matrices, speeds, top threats and a set-by-set diff of species, item, ability, nature, moves and spread. Variations of the same team are called out.

### Setup
- Needs the new D1 migration: run `npx wrangler d1 migrations apply pokemon-team-builder --remote` **before** deploying this version (docs/SYNC.md). Until it is applied, cloud sync answers with an error.

## 0.16.0 — 2026-10-03

### New
- **Speed tiers:** a ladder of the most-used Champions Pokémon's likely Speeds (from the published usage spreads, with Mega and Choice Scarf rows) with your team's Pokémon on the same scale and Speed ties called out. Toggle Tailwind, −1/+1/+2, paralysis and Choice Scarf for each side, plus weather, terrain and Trick Room (which flips the order). Tap a meta Pokémon for **Outspeed this**: the Stat Points and nature your selected Pokémon needs to beat it, with an undoable Apply. Under More → Speed tiers, and linked from Team check.

- **Threat report:** your whole team against the most-used Champions sets on one screen: your best move and its best move (OHKO / 2HKO / 3HKO+ with damage ranges), who moves first, and plain-language summaries of the worst threats. Change the field (Doubles/Singles, weather, terrain, Trick Room) or the number of threats and everything updates; tap a cell to open it in the Damage Calc. Under More → Threat report, with a "Top threats" line in Team check.

- **Stat Point optimiser:** an **Optimise** button in the stat calculator finds the cheapest spread for goals like "survive Garchomp's Earthquake", "outspeed Flutter Mane under Tailwind" and "2HKO Kingambit", then puts the leftover points where you say (one stat, or max HP and an even split). It can suggest a nature, tells you how short an unreachable goal falls and what could help, and applies with Undo. Works for Champions Stat Points and Gen 3–9 EVs. Also reachable from Speed tiers ("Optimise…") and the Threat report ("Survive this…").

- **Match log: brought, led and analytics:** record which Pokémon each side brought and led by tapping their sprites (doubles bring 4 / lead 2, singles 3 / 1), all optional. The stats now have filters (regulation, category, dates, team or variation) and show win rate by your lead, by the four you brought and by team variation, the record against each opponent Pokémon (on their team / brought / led), a nemesis list that links to the Damage Calc, Speed tiers and the Threat report, a weekly win-rate chart and an archetype-vs-archetype grid. Every rate shows a 95% range, and fewer than 5 games is greyed out without a percentage. The CSV export has the new columns.

- **Bring planner:** "Plan vs this team" suggests which four to bring and which two to lead against the opponent's six, with the three best plans, plain reasons and the main risk. Add their Pokémon as species, paste their team, load a logged match or use a saved enemy team; unknown sets use the most-used set, and what you know overrides it. Only one Mega per plan. "Use this plan" saves what you bring and lead onto the match. On a logged match and in the Matchup tab.

- **Regulation changes:** a new **Regulation diff** page (More → Regulation diff) compares two regulations: what was added or removed (Pokémon, Megas, items, moves, abilities), species changes as before → after, and unconfirmed entries. Saved teams show a badge when they're not in the live regulation and which of their Pokémon, items or moves aren't legal in it. The regulation banner now shows what moving a team to the live regulation breaks, changes or newly allows, and **Copy to <regulation>** makes a variation with the illegal parts removed and a checklist (the original is untouched). A next regulation with a start date counts down in the banner.

- **Cloud sync (web and phone app):** an opt-in way to keep your teams and match log the same across devices (Settings → Sync). It works offline and syncs when it can; if two devices change the same team, the older change is kept as a "Conflict copy" variation so nothing is lost. It needs a one-time setup on the Cloudflare side (docs/SYNC.md); until then the app behaves as before and Settings says sync isn't set up. The desktop app doesn't sync yet.

### Fixed
- Light theme: better contrast for the selected game in Pokénav, the map caption, the Losses archetype chip and the small-sample rows in the match stats; the saved-team picker in the match form now has a label.

### Tooling
- Browser smoke tests (Playwright, desktop and iPhone) and a CI workflow run on every pull request; a merged version bump now releases the desktop apps by itself.

## 0.15.0 — 2026-10-02

### New
- **Type matrix suggestions:** the Defensive and Offensive type matrices now call out your team's real problems, worst first — e.g. "Fire is a big problem for your team." When a single type would fix 2 or more problems at once, it's suggested directly, with small type badges — e.g. "A Water-type Pokémon would resist 3 of your weak types" next to Fire/Ice/Steel badges. The full problem list sits behind a collapsed disclosure of compact type-badge chips (coloured and ordered like the matrix cell they're from) so it doesn't crowd the matrix on a phone — except a high-severity problem, which stays visible without a tap.

### Changed
- **Move picker grouped by type:** STAB, Coverage and other attacking moves are now grouped by type (Normal, Fire, Water, …), strongest first within each type, instead of sorted by power across the whole list.
- **Nature picker is easier to spot** in the team editor (pill shape with an accent border and a leaf icon, instead of matching the Held Item / Ability boxes) and its Mint grid's column headers, which had been misaligned (e.g. Modest highlighting under "SpD" instead of "SpA"), are fixed and now colour-coded (green "raises" / red "lowers", with arrows).

## 0.12.0 — 2026-10-02

### New
- **Base + Mega damage calc:** picking a Mega Stone now shows Base and Mega results together by default (a Base / Mega / Both control replaces the old "Mega Evolved" toggle), since only one Pokémon per team can Mega and the stone holder may fight unevolved. Each move shows a labelled line per forme combo in play, and turn order shows both speeds.

### Changed
- **Phone zoom lock:** pinch and double-tap zoom are now disabled for a fixed, native-feeling viewport.
- **Desktop icons regenerate automatically** on `desktop:dev`/`desktop:build`, from `src-assets/logo-source.png`, instead of requiring a manual `npm run icons` step.

## 0.11.2 — 2026-10-02

### Fixed
- **Damage calc:** the Pokémon search now offers every species in the dataset, not only those legal in the team's regulation (Salamence, for instance, was missing on Reg M-A / M-B).
- **Stat sliders on phones:** the coloured line was invisible on iOS Safari (only the thumb showed); it is now drawn on the slider track, with a taller touch area.

## 0.11.1 — 2026-10-01

### New
- **The games' own map artwork** (from screenshots you supplied, in `src-assets/maps/`) for Omega Ruby / Alpha Sapphire (Hoenn), Let's Go (Kanto), Brilliant Diamond / Shining Pearl (Sinnoh), Black / White and Black 2 / White 2 (Unova), X / Y (Kalos) and Scarlet / Violet (Paldea), in Pokénav and the Pokédex Area page. Places are carried over from the existing map of the region and fitted to landmarks on the picture, so positions are approximate. Sun / Moon, Sword / Shield and Legends: Arceus keep the redrawn schematics (no usable image yet).

### Changed
- **Redrawn schematic maps** (Unova, Kalos, Alola, Galar, Hisui, Paldea, Lumiose and the DLC regions) in Pokénav and the Pokédex Area page: an organic coastline with shallow water, textured land, trails for routes, small icons for towns, cities, forests, mountains, caves, ruins, lakes and landmarks, proper place names (they showed raw ids before), and a compass. Still labelled schematic: no decompiled map exists for these games.

## 0.11.0 — 2026-10-01

### New
- **HeartGold / SoulSilver use their own Pokégear map** (Johto and Kanto on one screen, from the pokeheartgold decompilation) in Pokénav and the Pokédex Area page, instead of the Gold / Silver / Crystal map.
- The encounters-only Pokénav games now have a **map behind the list**: the game's own for Omega Ruby / Alpha Sapphire (Hoenn), Let's Go (Kanto) and Brilliant Diamond / Shining Pearl (Sinnoh), and the labelled schematic regions for Unova, Kalos, Alola, Galar (with Isle of Armor and Crown Tundra), Hisui, Paldea (with Kitakami and the Terarium) and Lumiose. Click a place on the map or in the list; filters make matches glow.

## 0.10.0 — 2026-10-01

### New
- **Pokénav for Generation 5 onward (encounters only):** Black / White, Black 2 / White 2, X / Y, Omega Ruby / Alpha Sapphire, Sun / Moon, Ultra Sun / Ultra Moon, Let's Go, Sword / Shield, Brilliant Diamond / Shining Pearl, Legends: Arceus, Scarlet / Violet and Legends: Z-A. A searchable list of the places with every wild, static, gift and trade Pokémon (search by place or by Pokémon) and a visited-places tracker. No map, items, NPCs, shops or trainer teams: no pinned source has them (`docs/atlas-sources.md`).
- A **Team** button on every trainer row opens the trainer's team in the Builder's own roster layout.
- Each game button has a colour icon, and the games are grouped by generation.

### Changed
- The Atlas tab is now called **Pokénav**.

## 0.9.2 — 2026-09-30

### New
- **Atlas tab** for Red / Blue / Yellow, Gold / Silver / Crystal, Ruby / Sapphire / Emerald, FireRed / LeafGreen, HeartGold / SoulSilver, Diamond / Pearl (map, trainers, gyms; its scripts are binary, so no items, NPCs or shops) and Platinum, from the pret decompilations. Platinum in detail: an interactive Sinnoh Town Map (whole-number pixel scale,
  the game's red city / blue landmark / teal special markers). Hover a place for a preview; click, tap or
  press Enter to open it; arrow keys move between places. Filters (has Gym / Mart / Pokémon Center, has
  item, Pokémon appears here, trainer uses move, free text) make matches glow.
- **Location details** in a side panel (bottom sheet on phones): Overview (Gym leader, badge, level cap,
  Poké Mart stock with prices and badge tiers, connections, obstacles), Items (visible, hidden, gift and
  TM spots with tile coordinates), NPCs (dialogue, gifts, trades), Wild Pokémon and Trainers.
- **All 927 Platinum trainers with full teams**, built from the pret/pokeplatinum decompilation: level,
  item, moves, ability, nature and IVs as the game computes them, rematch and starter-dependent
  versions, defensive and offensive matrices, **Load into Builder** and **Calc as attacker / defender**.
- Item database, trainer index (name, class, location, Pokémon, move) and a progress tracker saved on
  the device. The Pokédex Area page links each location to the Atlas.
- `npm run atlas` builds the data; `docs/data-gaps/platinum.md` reports coverage and what is unverified.

### Changed
- The item icon atlas now includes bag items and type-coloured TM/HM icons.
- Bundle budget: the largest lazy chunk may be 320 KB gzipped (a game's Atlas file is ~280 KB).

### Known limits
- Diamond / Pearl, HeartGold / SoulSilver and Generation 5 onward have no Atlas yet.
- Ruby / Sapphire, LeafGreen and Blue / Silver reuse their sibling's data; version-only differences are not applied (see each game's `docs/data-gaps` file).
- 245 trainer entries (unused / daily Pokémon Center trainers) and 15 hidden items sit on maps the
  Town Map does not show; story requirements for reaching areas are not listed.

## 0.7.0 — 2026-09-28

### New
- **Workbench layout.** The builder is one screen: team on the left, the Pokémon's set in the middle,
  a Team check (errors, the types you're most exposed to, common partners) on the right. Navigation
  is Build · Calc · Pokédex plus a More menu (Match log, Meta, Settings & credits); phones get a
  bottom tab bar and an add-Pokémon button.
- **Saved teams as sprite tiles** (six Pokémon on their type colours), readable at a glance on phones.
- **Meta tab** with real usage data: each Champions regulation's most-used Pokémon with their items,
  moves, abilities, spreads and teammates, from Smogon's monthly usage statistics, built into the app
  and refreshed weekly by a GitHub Action. It works offline, says how old the numbers are, and falls
  back to your own logged matches for a regulation without published stats.
- **Picker ordering.** Items, moves and species open in a useful order (staples, STAB, legal first)
  with relevance search, recents and favourites (star, or Alt+F), sticky group headers and an A–Z
  switch. Lists only show what the selected game has.
- **Real Sinnoh map.** Diamond/Pearl, Platinum and BDSP now show Platinum's own Town Map (rendered
  from the pret decompilation) instead of a schematic. Every Area map zooms (buttons, pinch,
  ctrl/⌘ + wheel, double-click) and pans; tapping a marked place highlights it in the list below.
- **iPhone app polish:** safe areas, launch screens, bottom-sheet pickers, 44 pt touch targets,
  16 px inputs (no zoom on focus), dynamic theme colour, keyboard-aware layout.
- Settings & credits dialog with theme, data notes and licences.

### Changed
- New colour system (light and dark) meeting WCAG AA contrast, checked by a test; reduced-motion
  respected everywhere; one set of shared buttons, fields, tabs, menus, notices and empty states.
- Map images are lossless WebP; `docs/MAP_COVERAGE.md` lists what each map places.
- Clearing a team can be undone from the toast.

### Fixed
- **Terastallization only in Scarlet/Violet.** Tera types no longer appear, save, export, import or
  reach the damage calculator in other games (Champions included). Existing saves are migrated; the
  pre-migration save is kept in the browser as a backup (`ptb:v1:backup-v2`).
- Mega Evolution only where the game has it (Champions, Gen 6–7, Let's Go, Legends: Z-A): no Mega
  stones or Mega formes elsewhere; Let's Go no longer lists stones for Megas it doesn't have.
- Z-Moves (Gen 7) and Dynamax (Gen 8) are flagged as not modelled by the calculator instead of
  being silently ignored.
- The Meta tab no longer depends on championsbattledata.com, which was unreliable.

### Under the hood
- Per-game capability flags (`src/domain/capabilities.ts`) drive every gimmick check.
- Versioned store migrations for teams (v3), matches (v2), calculator (v2) and Meta (v2), each
  tested against an old-shape save; saved teams, folders and variations are untouched.
- Bundle-size budget enforced by `npm run build`; pret sources pinned in `scripts/sources.ts`.
- Accessibility: axe-core reports 0 violations on every view (light/dark, desktop/phone);
  Lighthouse accessibility and best practices 100.
