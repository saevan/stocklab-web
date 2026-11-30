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
