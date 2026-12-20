# Word Rush for Syncd

A race to use all your letter tiles in your own crossword, for up to 8 players in a [Syncd](https://syncd.chat) room.
Click **Games** in a room and pick it, or paste `https://github.com/kyleboas/syncd-word-rush` into the room's link box.

Opened on its own at https://kyleboas.github.io/syncd-word-rush/ it plays solo.

How it plays: everyone takes tiles from one pile of 144 and builds their own connected crossword at the same time.
Use all your tiles and press **Draw**: everyone takes one more. **Dump** trades a tile (tap it first) for three new ones. When the
pile has fewer tiles than players, the first to use every tile presses **Done** and wins. Drag tiles, tap a tile then a
square, or click a square and type (click it again or press Space to switch across/down).

- `index.html`: the game
- `syncd-game.js`: talks to the Syncd room (the Syncd games API)
- `syncd-ui.css`: the Syncd UI kit (from ui.kyleboas.com/syncdchat)
- `words.txt`: the ENABLE word list (public domain), used to check words

No build step: GitHub Pages serves these files as they are.
