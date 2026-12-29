# Our Cubby games

One feed for all of our games on the Cubby handheld. Add this address once per player, under **Game feeds**:

    https://benjaminjones655.github.io/cubby-games/feed.json

## Games

- [Arrow the Archer](https://github.com/Benjaminjones655/arrow-the-archer)
- [Biscuit Builds Big](https://github.com/Benjaminjones655/biscuit-builds-big)
- [Season Quest](https://github.com/Benjaminjones655/season-quest)

## Add a game

1. Publish the game from its own repository first, and check that it works.
2. Copy its listing from its own `feed.json` into the list in this `feed.json`.
3. Push. The game appears in the Store of every player who has this feed.

New versions of a game need no change here. Never change a game's `id`, its `manifest_url` or this feed's address: installed copies and their saves are tied to them.
