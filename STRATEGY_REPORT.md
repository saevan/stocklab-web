# StockLab – Strategy and Bot Report

Date: 30 November 2026. All numbers come from computer simulations of the digital StockLab rules
(the same code the game uses), with the team's rule decisions and the table card limits.

## 1. How we studied the game

1. **Chances:** for each sector and price, we simulated holding 1 share until the end of the game, 2,000 times,
   with all Economy Cards (including Resesi, Merger, Tax Amnesty, World Oil Regulation, and Buyback).
2. **Grid search for the bot:** a bot was given settings (how much to bid, how much risk to take, when to sell,
   how much each action card is worth, and whether to count cards and think until the end of the game).
   Every setting combination played many 4-player games against other bots on the same shuffled decks.

| Stage | What was tested | Games |
|---|---|---|
| 1 | 864 setting combinations, 160 games each, against the standard bot | about 138,000 |
| 2 | Best 6 combinations × 12 bidding styles, 1,200 games each | about 86,000 |
| 3 | One setting changed at a time around the winner, 2,400 games each | about 74,000 |
| 4 | 7 final combinations, 2,400 games each | about 17,000 |
| Check | 5 × 5 level matrix, 400 games per cell | 10,000 |

## 2. Chances: what usually happens

"Crash next round" and "Split next round" are for the coming Economy phase.
"Before the end" and "Value" assume you buy in round 1 and hold until the end (6 Economy phases).
Value includes dividends.

### Keuangan (price track 1-3-4-5-6-7-9)

| Price | Crash next round | Split next round | Crash before the end (from round 1) | Split before the end (from round 1) | Value of 1 share held from round 1 |
|---|---|---|---|---|---|
| 1 | 27% | 0% | 47% | 3% | 3.5 |
| 3 | 11% | 0% | 30% | 6% | 4.7 |
| 4 | 3% | 0% | 16% | 9% | 6.2 |
| 5 (start) | 0% | 0% | 11% | 13% | 6.6 |
| 6 | 0% | 3% | 7% | 20% | 7.4 |
| 7 | 0% | 12% | 5% | 31% | 8.6 |
| 9 | 0% | 29% | 5% | 52% | 9.6 |

### Konsumer (price track 1-2-3-4-5-6-7-8)

| Price | Crash next round | Split next round | Crash before the end (from round 1) | Split before the end (from round 1) | Value of 1 share held from round 1 |
|---|---|---|---|---|---|
| 1 | 25% | 0% | 47% | 3% | 3.3 |
| 2 | 11% | 0% | 29% | 4% | 4.6 |
| 3 | 2% | 0% | 15% | 6% | 5.6 |
| 4 | 0% | 0% | 8% | 9% | 6.3 |
| 5 (start) | 0% | 0% | 4% | 12% | 6.9 |
| 6 | 0% | 4% | 3% | 20% | 7.5 |
| 7 | 0% | 12% | 2% | 34% | 8.6 |
| 8 | 0% | 30% | 2% | 51% | 9.8 |

### Agrikultur (price track 1-2-4-5-6-8-9)

| Price | Crash next round | Split next round | Crash before the end (from round 1) | Split before the end (from round 1) | Value of 1 share held from round 1 |
|---|---|---|---|---|---|
| 1 | 27% | 0% | 47% | 4% | 3.4 |
| 2 | 11% | 0% | 31% | 7% | 4.8 |
| 4 | 3% | 0% | 17% | 8% | 6.0 |
| 5 (start) | 0% | 0% | 10% | 13% | 6.8 |
| 6 | 0% | 3% | 7% | 20% | 7.5 |
| 8 | 0% | 12% | 5% | 35% | 8.7 |
| 9 | 0% | 27% | 6% | 51% | 9.8 |

### Tambang (price track 2-3-5-6-8-9)

| Price | Crash next round | Split next round | Crash before the end (from round 1) | Split before the end (from round 1) | Value of 1 share held from round 1 |
|---|---|---|---|---|---|
| 2 | 25% | 0% | 45% | 7% | 4.0 |
| 3 | 10% | 0% | 30% | 9% | 5.4 |
| 5 (start) | 3% | 0% | 17% | 17% | 6.8 |
| 6 | 0% | 2% | 13% | 24% | 7.5 |
| 8 | 0% | 11% | 12% | 37% | 8.7 |
| 9 | 0% | 32% | 10% | 58% | 10.0 |

**What this means:**

- **The lowest step is dangerous:** about **1 in 4** chance of a crash in the next round, in every sector.
  One step higher drops to about 1 in 10.
- **The highest step is exciting:** about **1 in 4 to 1 in 3** chance of a split in the next round.
- **Holding healthy shares usually pays:** a share bought at price 5 in round 1 is worth about **6.6–6.9 coins**
  at the end on average, because a split doubles your shares while a crash only takes what you have.
- **Konsumer is the calmest sector** (crash before the end from price 5: about 4%), and **Tambang is the
  wildest** (about 17% crash and 17% split from price 5).

## 3. Strategy findings from the grid search

| Finding | Evidence |
|---|---|
| **Bidding is the most important skill.** Bidding too little is the biggest mistake. | Bots that bid little lost about 23 coins per game against the table average. Bold bidders gained about 8. |
| **There is a sweet spot.** Bid boldly, but not wildly. | Bidding boldness 1.3 was best. At 2.5 the bot lost again (−2.8 coins). Always bidding about 2 coins as a base added +2.2 coins. |
| **Never bid more than about 60% of your coins** in one round. | A 60% limit beat both 30% and 100%. |
| **Watch the other players' bids.** Bid just above what they have been bidding. | This raised the top bot from 38% to 63% wins against weak tables, without hurting it against strong tables. |
| **Counting Economy Cards helps.** | +0.9 coins per game on average. |
| **Thinking until the end of the game helps.** | +1.3 coins per game on average. |
| **Do not overvalue Rumor or Quickbuy.** | Valuing Rumor 4× higher cost about 8 coins. Taking Quickbuy too eagerly cost up to 13. |
| **Akuisisi is underrated.** | Valuing it higher added a little (+0.4). |
| **Info Bursa is useful, but not magic.** | Counting it as worth about 1.5–2 coins was best. Valuing it higher did not help. |

## 4. The 5 bot levels

| Level | Name | How it plays |
|---|---|---|
| 1 | Sangat Mudah | Often makes careless moves (1 in 4), bids very little, almost never sells in time. |
| 2 | Mudah | Sometimes careless, bids shyly, sells late. |
| 3 | Sedang | The original bot: looks one round ahead, average bidding. |
| 4 | Sulit | Thinks until the end of the game, bids boldly, watches opponents' bids. |
| 5 | Sangat Sulit | Everything in level 4, plus counts Economy Cards and uses the best settings from the grid search. |

**Check matrix:** how often 1 bot (row) wins at a table with 3 bots of one level (column). A fair share is 25%.

| | vs L1 | vs L2 | vs L3 | vs L4 | vs L5 |
|---|---|---|---|---|---|
| L1 | 24% | 13% | 5% | 2% | 2% |
| L2 | 45% | 23% | 6% | 5% | 4% |
| L3 | 62% | 54% | 23% | 6% | 5% |
| L4 | 69% | 53% | 38% | 25% | 0% |
| L5 | 63% | 49% | 43% | 25% | 27% |

Reading down a column, a higher level wins more often against the same table. The one exception is L4 vs L5
against Level 1 tables (69% vs 63%); with 400 games per cell, that difference is close to random noise.

## 5. Gamification design (short)

Goal: players learn good investing habits and enjoy getting better. Following the MDA and Octalysis frameworks,
we used mostly "white hat" drivers (progress, meaning, feedback) and avoided pressure.

- **Used:** XP and 7 investor ranks, 14 badges that each teach one lesson, 3 open missions at a time,
  a Level 1–5 challenge path (Karier Investor), a "Rapor Investor" with a personal tip after each game,
  and personal best scores.
- **Avoided on purpose:** login streaks (loss aversion), random rewards and mystery boxes,
  global leaderboards (demotivating for players at the bottom), and confetti for buying or selling.
  Confetti appears only when a game ends.
- XP rewards habits such as diversification, using information, and selling before a crash,
  not only winning.

## 6. Limits

- The chances assume that cards are dealt fairly from the full Economy deck. Real games also depend on what
  other players do, such as Rumor and selling.
- Bot strength was measured against bots, not people. Human players may find different levels hard.
- In 3 of 3,600 simulated table deals, the cards left in the deck could not meet the colour/action limit.
  The game then uses the remaining cards so it never gets stuck.

## 7. Grid search 2 (2026-12-04, minimum bid 1)

Method: 500 random play styles (simple bots without search), 120 games each against level 2 and level 1 tables;
then the best 31 styles, 600 games each (400 vs level 2, 200 vs level 1). Fair win rate 25%.

What mattered most (stage 1 averages over 500 styles, margin = coins ahead of the table average):

| Setting | Bad | Good |
|---|---|---|
| Bid boldness (bidK) | 0.3: −10.6 coins | 1.3: −2.4 (best); 1.8 too bold: −4.2 |
| Base bid | 1 coin: −8.0 | 2–3 coins: −3.8 / −3.2 |
| Max bid share of coins | 40%: −7.0 | 80%: −3.4 |
| Caution about price swings (risk) | 0.6: −6.6 | 0: −3.5 |
| Quickbuy value | high (1.0): −8.2 | low (0.5): −3.0 |
| Info Bursa value, Akuisisi value, sell threshold | almost no effect | |

Stage 2 (600 games each): the best style made +4.5 coins and won 31–33%; the current level 2 brain made +3.6 and won 33%.
So the current simple brain is already close to the best a simple brain can do (about 1 coin per game left).
Two styles stood out:
- Bold and steady (base 2, boldness 1.3, max 80%, no risk caution, does not copy opponents' bids):
  36% wins against level 2 tables but only 26% against shy level 1 tables (it overpays against shy bidders).
- Adaptive (caps its bid near the opponents' recent top bid): 40–49% against level 1 tables, about 25–27% against level 2.

Lessons for players:
1. Bidding decides most games. Bid at least 2 when one card on the table is clearly better; never bid only the minimum every round.
2. Do not bid more than about 60–80% of your coins.
3. Watch the other players' past bids: against shy bidders, bid just above their usual top bid; against bold bidders, do not try to outbid them every round.
4. Do not overvalue Quickbuy; two average shares are often worth less than one good card plus a good turn order.
5. Do not sell too early just to avoid risk: on average, holding through normal price swings pays.

## 8. Grid search 3: the best way to play (2026-12-05, minimum bid 1)

Method: 600 random play styles including new choices (concentrate vs spread, Reksa Dana preference, taking the
Kartu Utang on purpose, bid size by round, using actions more, selling in the last round), 120 games each;
best 31 × 600 games; then the winner and 23 one-step changes around it × 1,200 games (800 vs level 2, 400 vs level 1).

Best style found (wins 38.6% overall, +6.1 coins; 46% against level 2 tables; the current level 2 brain: 30.9%, +2.7):
- Base bid 3 coins every round, plus about 1 coin for each coin the best card is worth more than an average card.
- Bid 1.5× bigger in rounds 1–2 and only half as much extra in the last round. Never more than 60% of your coins.
- Do not simply copy the opponents' recent top bid (against bold bidders this loses: 27.7% instead of 38.6%).
- Keep some caution about crashes (risk 0.3): both less (0.15) and more (0.45) were worse.
- Sell when the sale price beats the expected hold value by about 1 coin (selling more eagerly or later were both worse).
- Prefer an action card when it is about as good as keeping a share.

Most sensitive settings (one step away from the best): base bid 2 or 4 (26.7% each, versus 38.6%), copying opponents'
bids (27.7%), bidding 2× in early rounds (33.5%), boldness 0.8 (33.6%).
Choices that did not help: concentrating in one sector (strong concentration −2.6 coins), taking the Kartu Utang on purpose,
preferring Reksa Dana, selling everything in the last round.

Limit: this style is tuned against level 2-like opponents. Against shy bidders (level 1) it wins only 24%; there the
"copy the opponents' top bid +1" style wins about 38–40%. The best play still depends on who you play against.

## 9. Agile bidding (2026-12-05)

Agile bidder: guesses each opponent's bid from their last 3 bids (latest counts most) and their coins, values each
turn position from the cards on the table, and picks the bid with the best expected position value minus its cost.

Against fixed tables (1,200 games each, fair 25%):

| Bidder | vs level 2 tables | vs level 1 tables |
|---|---|---|
| Fixed formula (grid search 3 best) | 45.9% | 24.0% |
| Agile only (best cost setting) | 29.4% | 37.0% |
| Blend 25% agile | 47.6% | 29.0% |
| Blend 75% agile | 38.9% | 40.8% |

At a mixed table with all 5 levels (200 games, points per game, 1st = 5 ... 5th = 1):

| Level | Before (v0.8, min bid 1) | 75% agile + grid style | 25% agile + old bid style (kept) |
|---|---|---|---|
| 5 | 3.54 | 3.42 | 3.72 |
| 4 | 3.60 | 3.52 | 3.71 |
| 3 | 3.44 | 3.10 | 3.48 |
| 2 | 2.52 | 2.87 | 2.35 |
| 1 | 1.89 | 2.09 | 1.73 |

Lesson: a style tuned against one kind of table can fail at a mixed table. The kept version (levels 3–5: the old
tuned bid formula blended with 25% agile bidding) made the top levels stronger and widened the gap to levels 1–2.
