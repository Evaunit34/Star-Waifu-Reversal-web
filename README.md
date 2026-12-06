# Star Waifu Reversal

A parody hot-seat card game for 2 to 4 players. It's the classic "ditch your hand" card game flipped around: collect 15 waifus of any colors. A deadpan cyber orb (the Universal Arbiter) mocks every decision you make.

**Test build.** All card art and numbers are placeholders. Expect rough edges.

## Play
- Open `index.html` in any modern browser. It's one self-contained file with no install and no internet needed.
- Or host it free with GitHub Pages: Settings > Pages > Deploy from branch > `main` / root. The game will be at `https://<your-name>.github.io/<repo-name>/`.

## Features
- 2 to 4 players on one device (pass the screen), with CPU opponents
- Negative cards, blocks, deck inverses, optional wild cards
- Optional TP strategy: +1 TP per draw. Spend it to steal a card (3 TP, 4 per game), block a color (5 TP, 1 round cooldown) or buy an extra draw (5 TP)
- 3D table view on desktop, 2D on phones
- Parody achievements, including literal participation trophies
- Online rooms through a relay server (optional, see below)
- Options for sound, animation, UI scale, color-blind friendly high contrast and more

## Online play
Online rooms use a small relay server in `server/` (Node 18+, no dependencies):
```
node server/relay.js
```
Then in the game: Multiplayer > Server > paste the address (`ws://127.0.0.1:8787` locally) > Save. For a public server, put it behind TLS so you get a `wss://` address (browsers on https pages require it). See `server/README.md` for hosting, settings and limits. Without a server address, the game still works offline with CPU players.

## Status
Work in progress and free to try. Feedback is welcome in the issues tab.

## License
All rights reserved for now. Add a license here before accepting contributions.
