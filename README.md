# 2048 (Dopame)

The classic 2048 sliding-tile game by Gabriele Cirulli, migrated to run as a Dopame app. The game code under `js/` and `style/` is unchanged from upstream; only the app entry (`index.html`) and the Dopame config (`acde.config.jsonc`) were adapted.

- Original project: https://github.com/gabrielecirulli/2048
- License: MIT, see `LICENSE.txt`. The original attribution is kept in the page footer.
- No system capabilities are used: the game only needs localStorage and keyboard input, which work as standard web APIs.

## Develop

- `bun install`
- `bun run check` / `bun run build`
