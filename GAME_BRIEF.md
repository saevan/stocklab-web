# StockLab Digital – Game Brief (version 0.5)

Filled from section 12 of `GAME_PREPARATION_GUIDE.md`.
StockLab™ by MoneyLab, game design/mechanic by Nata Chen. This digital version is made with the team's permission.

```text
Working title: StockLab (digital)
Target: Web first, playable on phones and PCs
Game type: Turn-based stock-market card game (bidding, action draft, sell, economy)
2D or 3D: 2D
Target player: 12+, 3-5 players
Main feeling: Tension and satisfaction from good timing
One-sentence idea: Players invest in 4 stock sectors and a mutual fund to finish with the most coins, while economy cards cause crashes and splits.
Main action: Take an Action Card, then keep it as a share or activate it
Core loop: Bidding -> Action phase -> Sell phase -> Economy phase (6 rounds)
Typical session length: 20-45 minutes
Phone controls: Tap cards and big buttons; bottom sheets for choices
PC controls: Mouse, or Tab + Enter; arrow keys for bids; Esc = pause/menu
Portrait or landscape: Portrait first; wide screens get two columns
Win condition: After the last Economy Card, highest total (coins + shares + fund - 13 per debt)
Modes in v0.2: Solo vs bots, pass-and-play on one device, online room with code (+ bots)
Features saved for later: Accounts, ranking, chat, reconnect for a lost host, card art
Tool choice and reason: Plain HTML/CSS/JS. Online uses the Claude artifact "room" feature (live presence), no server needed.
First playtest question: Can a new player explain Trading Fee and Stock Crash after round 2?
```

## Rules used (from the Drive folder and the card count document)

- 15 starting coins, 6 rounds, 4 sectors in random order, Reksa Dana between the 2 middle sectors.
- Action deck 60: each stock sector has Rumor 3, Info Bursa 4, Akuisisi 2, Trading Fee 2, Quickbuy 1.
  Reksa Dana has Rumor 2, Akuisisi 2, Trading Fee 4, Quickbuy 4.
- Economy deck 36: Anjlok 5, Terjun 3, Crash 1, Naik 5, Melaju 3, Boom 1, Sideways 3, Dividen 5, and 1 each of
  Penerbitan Saham Baru, World Oil Regulation, Merger, Buyback, Tax Amnesty, Resesi, Pajak Jalan, Extra Fee,
  Stimulus Ekonomi, Restrukturisasi Ekonomi.
- Debt: borrow 10, pay 13 at the end, once per player.
- Table rule (team, 2026-11-30): when Action Cards are laid out, at most 3 cards of one colour and at most 3 of one action.
  Quickbuy at most 2 with 5 players, at most 1 with fewer players. Test: 3600 deals, rule never broken.

## Rule decisions

Price tracks are now read from the card pictures (fixed in v0.3):
Keuangan 1-3-4-5-6-7-9, Konsumer 1-2-3-4-5-6-7-8, Agrikultur 1-2-4-5-6-8-9, Tambang 2-3-5-6-8-9.

Confirmed by the team:
- Trading Fee without enough coins: the player automatically takes the Kartu Utang (+10, −13 at the end). If the debt card is already used, they pay what they have.
- Akuisisi: any stock sector, if the acquirer has the same number of shares or more.

- Tax Amnesty: the +1 bonus applies to rises in other sectors, including World Oil Regulation, but not Buyback.
- Merger: if the card on the right is a global card (Resesi, Stimulus, Pajak Jalan), the Merger sector gets nothing extra.

Known limit:
- Online: coins and Info Bursa are hidden on screen, but a technical player could read them in the browser tools.

## Look (v0.3)

- Online card-game table: opponents at the top, sector cards in the middle with a price token on the real number,
  Action Cards on the felt, your shares as a hand of cards at the bottom, Economy Cards flip in the Economy phase.
- All card pictures come from the Drive PDFs (`source/`), cut into `cards/*.webp` (48 files, about 0.8 MB).

## Hosting (v0.4)

- claude.ai artifact: https://claude.ai/artifact/5Ss6SGrRe2qE4V1AJJ8QEo (online rooms use the claude.ai room feature; friends need access).
- Temporary public web version: https://saevan.github.io/stocklab-web/ (repo saevan/stocklab-web, public).
  Online rooms there use free public MQTT relay servers (broker.emqx.io, broker.hivemq.com) over WebSocket.
  Tested 2026-11-30: a real 6-round game between two game copies through the relays finished and both screens matched.
- To update the web version: run `python build_web.py` here, then commit and push in `../stocklab-web`.

## v0.5 (2026-11-30)

- 5 bot levels (Sangat Mudah to Sangat Sulit), tuned by grid search. Details and chances: `STRATEGY_REPORT.md`.
- In-game animations (can be turned off in the menu).
- Gamification: XP, 7 investor ranks, 14 badges with lessons, 14 missions, Level 1-5 challenge path,
  end-of-game report. Saved per browser. No streaks or random rewards on purpose.

## v0.6 (2026-11-30)

- Animations for every action: shuffle and deal of the Action Cards, take, use, Info Bursa, Rumor, Akuisisi, sell, loan.
  Actions play one at a time; bots wait for the animation.

## v0.7 (2026-11-30): smarter bots

- Every level is about one step harder than in v0.5 (the user asked for this):
  Level 1 = old level 2, Level 2 = old level 3, Level 3 = old level 5 (value tables, card counting, bold bids).
- Search (levels 4–5): the bot tries every move it can make now (every card, keep or use, every Rumor/Info/Quickbuy/
  Trading Fee/Akuisisi choice) on a copy of the game, lets the rest of the round play out, and scores the position:
  its own expected total compared with the leader and the others. It plays safer when ahead and takes more risk when behind.
- Monte Carlo check: the best moves (and about 5 possible bids, and sell choices) are each played to the end of the
  game with re-shuffled hidden cards. Level 4: best 3 moves × 4 games. Level 5: best 4 moves × 16 games.
  It picks the move with the best average result.
  It never reads hidden cards or other players' bids: those are guessed again in every test game.
- Level 5 also reads the opponents: when it tests a move, every other player makes their most likely move from
  their own position (their shares, coins, Akuisisi targets, Rumor plans), so it can block or use their plans.
  Opponents' secret Info Bursa cards are removed first. In tests this gave no clear extra wins against level 3
  (84% vs 86% without it, 240 games each, within random noise), but it is kept because it never hurt.
- Speed: value tables are cached per bot setting (this also fixed a bug where a weak bot could reuse a strong
  bot's tables), price-step moves are pre-computed. Thinking time is capped at about 1.2 seconds per move.
- Time limit: about 0.9 seconds of thinking per move on slow devices.

## v0.8 (2026-12-01)

- Every bot level moved up one more step (user request): 1 = old Mudah, 2 = old Sedang (value tables, card counting),
  3 = search + short Monte Carlo check, 4 = search + opponent reading + 16 test games per move,
  5 = level 4 + successive halving (5 best moves, 8 → 12 → 20 test games, worse half dropped each time).
  Level 4–5 guess each opponent's bidding style (shy / normal / bold) from their real past bids.
  5-level table (200 games, older level 5): points per game 3.79 / 3.52 / 3.37 / 2.38 / 1.94 (level 5 to 1).
  Level 5 vs 3× level 4: 28% (fair 25%, within noise): more test games give little extra once the test-game brain is the limit.
- Bug fixes:
  - Online lobby: the bot level menu closed by itself because the lobby redrew on every presence update. The lobby now
    waits while a menu is open and only resends lobby data when it changed.
  - Sell phase: players who used Info Bursa this round now sell last (bid order among themselves). A log line says so.
  - Dividends were always paid (checked in 400 games), but Pajak Jalan / Extra Fee could cancel them out, and
    Restrukturisasi cancels all other cards. The Economy screen now shows "DIBATALKAN" on cancelled cards and a coin
    summary per player (Dividen, Extra Fee, Pajak Jalan, Buyback).
  - Phone landscape: the card row no longer moves when prompts or results change; fixed-height heading and hand row;
    the page is locked so the browser bar cannot shift it (measured: 0 px movement during a full game).

## v0.9 (2026-12-05)

- Minimum bid 1 (Kartu Utang taken automatically at 0 coins; only 0 coins + debt already used bids 0).
- Levels 3–5 bid with the tuned formula blended with 25% agile bidding (reads each opponent's last 3 bids and coins).
  5-level table (200 games): 3.72 / 3.71 / 3.48 / 2.35 / 1.73 points per game (level 5 to 1).
- Grid searches 2 and 3 and the agile tests: STRATEGY_REPORT.md sections 7–9.

## v1.0 (2026-12-07): redesign (Hallmark + Impeccable)

- Rules, bots, online play and the MoneyLab card art are unchanged. Everything around them was redesigned.
- Look: Hallmark theme Hum (dealt 3/3): grained cream paper, card-stock buttons that press down, Chillax (Nunito on claude.ai),
  pear for the one primary action, mint for growth, coral for loud moments, blue for focus. Old colour names are remapped to Hum tokens.
- Home: one heading, one sentence, the main action (challenge or resume), an investor card, and the card fan.
- New meta game: "Perjalanan investor", 7 chapters (one lesson each, 2 goals each, read from real results in any order).
  A finished chapter unlocks a table cloth (8 cloths, cosmetic only). No streaks, timers or random rewards.
- Table: paper name plates, the current player pinned in pear (no glow), larger Action Cards on big screens, cloth background.
- Known cleanup: legacy colour literals (Hallmark gate 48) and spacing tokens (24a) remain under the Hum layer; the price-token
  slide still animates left/top. Backup of the old file: index.before-redesign.html.

## v1.1 (2026-12-07): card-game table

- PC: an oval table (wood rim, felt tinted by the chosen table cloth). The banker/referee sits behind the sector row;
  players sit only at the sides and the front (seats are fixed by seat number, not by turn order). 6 Economy Cards lie
  under each stock sector as a stack that counts down. Opponents' shares show as small cards with a ×n badge.
- Phone landscape: compact felt behind the boards and the play area.
- New step before round 1: every player draws a face-down order card (1..n). The numbers set the round-1 order, which
  breaks a tied bid. Bots draw at once; online, each player draws on their own device; the hidden numbers are never sent.

## Test results

- 400 bot-only games (v0.3 price tracks): no errors, all 18 economy card types used. About 0.5 crashes and 0.8 splits per game.
- Online test with a fake room (host + 1 friend + bots, also 5 players): the full game finished, both screens matched,
  the largest room message was 3.0 KB (limit 4 KB), and bid amounts stayed hidden until the reveal.
- PeerJS online path tested with a fake PeerJS (host + friend + bot): full game finished, screens matched.
- Phone layout checked in a 390 px frame (bidding, action, sell).
- Not tested yet: a real online game between two devices, and a real phone.

## Files

- `index.html` – the published version
- `stocklab-offline.html` – opens on a PC without the Claude page; keep the `cards` folder next to it (online play does not work in this file)
- `cards/` – card images used by the game
- `source/` – the original PDFs from Drive

## v1.2 — Table scene + mode choice (2026-12-08)
- Home: "Main sekarang" scrolls to "Mau main bagaimana?" with 3 big cards: Lawan bot / Bergantian di 1 HP / Main online. Picking one opens only that setup panel (`UI.mode`). "Lawan bot" sets seat 1 human, the rest bots (level 3 default).
- In-game (desktop ≥1100×700 and phone landscape): wooden plank table top, felt mat with stitched edge, original props (coffee cup, "Kabar Bursa" paper, calculator, coins) drawn as inline SVG — decoration only, `aria-hidden`.
- Opponents: big avatar tile, name tab, coin pill, card fan. Your hand: bigger, overlapping cards.
- Rules and MoneyLab card art unchanged. Look is original, not copied from any other card game.

## v1.3 — Game lobby, turn clock, laptop controls (2026-12-08)
- Lobby (home) is one game screen: profile + XP and Lencana at the top; big card tiles: Perjalanan Investor, Lawan Bot (level ‹ ›, quick start vs 3 bots), Main Bareng, Main Online, Tantangan Hari Ini (one goal per date, +50 XP once); bottom bar: Pengaturan, Misi, Rekor, Lencana, Koleksi, Cara main, table cloths. Setup panels open as a sheet. New sheets: missions, records, cloths, settings, journey.
- Turn clock (PREF.clock: 5 / 10 / 15 s / Bebas; default 10 since user feedback "5 detik terlalu cepat"; old saved 5 moved to 10 once via PREF.clockV=2): every human decision is timed. Activating an Action Card gives +5 s for its effect (10 s). Time up: current choice is sent (bid, sell), else default (random order card, best card to keep, effect auto-finished, no sale). Bid reveal moves on after 5 s, Economy after 8 s. Online: host decides (1.5 s grace); clock is sent in view() as clk {k,ms,d}. Paused/help sheets freeze the clock (offline). Pass-and-play bid: clock starts after "Saya X, lanjut".
- Laptop: keys 1–9 pick card, S keep, A activate, ←/→ bid or sell amount, Enter lock/sell/next, Space next, L log, F full screen, Esc pause; point at a card = big preview; full-screen button in the top bar.
- Desktop table: front seats join the side columns (more room in the middle); bidding box is compact.
- Tests: clocktest.js (human never acts: 12/12 games end, max wait 9 s), clock2.js (activation = 10 s).

## v1.5 (2026-12-08): 3D table and card skins
- 3D table view (default on screens at least 1100×600): the table tilts away from you, the Bankir stands behind it (original character), and the seats, banker tag and your own area stand up so they stay easy to read and click. Setting "Tampilan meja: 3D / 2D" in Pengaturan, the pause menu and the setup screen.
- The full table layout now starts at 600 px tall (was 700), so it works in laptop browsers; short screens use smaller cards and seats.
- Card skins for your own share cards (Biasa, Emas, Neon, Holo, Api), unlocked by XP, wins and badges. Looks only: no bonus or buff, the card picture never changes. Picker in Koleksi.
- Rules, MoneyLab card art and the 10-second turn clock are unchanged.

## v1.6 (2026-12-08): Heroes and a table that matches the design
- Six original heroes (Nadia, Rani, Dimas free; Sinta at 400 XP, Bimo at 5 badges, Laras at 800 XP). Looks only, no bonus.
- Pick your hero in "Hero & Koleksi". Bots get a hero by seat. Online players send their hero with their name, so everyone sees it.
- 3D table: side players are big hero figures, your shares lie on the felt, and the felt reaches your edge.
- Action Cards sit in two rows on tall screens. On short laptop screens (under 780 px) they stay in one row so the bid and sell boxes fit.
- Mixed 3D/2D view, as in the FirstPerson design board (user: full 3D felt odd to use, full 2D was dull). 3D: the tilted table and every card on it (sector boards, Economy piles, Action Cards, your shares), the room, the Bankir and the heroes. 2D (standing up, facing you): info/bid/sell boxes, your name card and buttons, and the card choice window.
