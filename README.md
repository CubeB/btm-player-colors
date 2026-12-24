# btm-player-colors

True player colours for [btm](https://github.com/ozgb/btm), the Total Annihilation reimplementation: any red, green and
blue, beyond the game's ten.

- `mod/`: the client mod. 13 named colours and a custom one, for each of the ten player slots.
- `engine/player-colors.patch`: the change to btm that the mod needs. **The mod doesn't work on a btm without it.**
- [IMPLEMENTATION.md](IMPLEMENTATION.md): how it works and why it is built that way.

The colours show on units, buildings, debris, the panel logos and the minimap. Only your own screen changes: the match is the same,
and other players see what they have set.

## Build and play

The patch applies to btm commit `795d4cf`. You need your own copy of Total Annihilation 3.1c, and the tools that btm's
`playtest/README.md` lists.

    git clone https://github.com/ozgb/btm && cd btm
    git checkout 795d4cf50c2dec59cfbab8156bddffb37d65f7ac
    git apply ../btm-player-colors/engine/player-colors.patch
    sh playtest/build-modules.sh
    (cd playtest && cargo build --release --features mods)
    python3 -I tools/mod_store.py STORE mods/player-colors     # prints the mod's digest, D

    btm-playtest --game DIR --mod-store STORE --client-mod D --client-setting D:player1=volt

F10 in a match opens the mod menu, where the colours can be changed as you play. `mod/README.md` lists them.

## In your own mod

    Draw.playerColor(player, red, green, blue)   -- player 0 to 9, each part 0 to 255
    Draw.playerColor(player)                     -- the game's colour again

## Licence

MIT. The patch changes btm, which is MIT too, copyright Oscar Bailey (`LICENSE`).
