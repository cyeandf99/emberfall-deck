# Emberfall Deck

An original roguelike deckbuilder in a single static file (`game/index.html`,
inline CSS/JS, no libraries, no network requests). Desktop Chrome, offline.

## How to play

- **Climb the map**: click a glowing room. Branching paths of Battles, Elites
  (relic reward), Rests (heal or upgrade a card), and Shops (buy/remove cards
  with gold) all end at the boss, **the Pyre Sovereign**, on floor 7.
- **Combat**: each turn you draw 5 cards and have 3 Energy. Click a card (or
  press `1`–`5`) to play it; attacks ask you to click a target when two foes
  stand. Every enemy shows its **intent** (attack damage / defend / buff /
  debuff) above its head — plan Block, Vulnerable, Weak and Burn around it.
  `E` or Space (or the END TURN button) ends your turn; `D` views your deck.
  The draw pile (DECK) and discard pile are shown bottom-left/right; clicking
  either inspects it. Discard reshuffles into the deck when it runs out.
- **Draft**: after every victory pick 1 of 3 new cards (or skip). Build toward
  Strength, Plated, Burn, card draw, or big rare finishers.
- Win by killing the boss; lose when your HP hits 0. Restart from either end
  screen. Sound (WebAudio) starts after your first click.

## Run / verify

- Play locally: `node serve.ts` then open http://localhost:8080
  (or just open `game/index.html` in Chrome).
- Hand in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
  writes `out/dossier.json` plus copies of `game/` and `screenshots/`.
- Screenshots in `screenshots/` are real renders of the game via the
  deterministic `?shot=battle|map|reward|start` states (see `shots.json`).

MIT licensed; see `LICENSE`. `main.ts`, `serve.ts` and `vendor/makefun-game.ts`
are the unmodified make.fun kit starter files.
