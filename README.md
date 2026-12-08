# StockLab (digital)

Web version of **StockLab™ by MoneyLab** (game design/mechanic by Nata Chen), made with the team's permission.
The card art and the StockLab name belong to MoneyLab.

**Play:** https://saevan.github.io/stocklab-web/

- 3–5 players, about 20–45 minutes, age 12+
- Modes: solo with bots, pass-and-play on one device, or online with a 4-letter room code
- Works on phone and PC browsers. Progress is saved only in the browser you play on.

Online play sends game messages through free public MQTT relay servers (broker.emqx.io and broker.hivemq.com),
so it also works on mobile data. Anyone who knows a room code could read that room's game data, so use nicknames.
The host's device runs the game, so the game pauses if the host closes the page.

This is a temporary test version.
