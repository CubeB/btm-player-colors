# Implementation

## The problem

btm draws as the original does: each pixel of a frame is an index into one palette of 256 colours, and the window turns
indices into colours at the very end. A player's colour isn't a colour in this at all. It is a number from 0 to 9 that picks one
of ten painted versions of each team texture.

So a mod had two limits: no function changed the version a unit is drawn with, and nothing could show a colour outside the palette. Data files alone don't get past
the second one: a new texture still uses the palette, and a changed palette entry recolours everything else that uses it.

## The idea

A pixel remembers whose colour it is, and is given its true colour only when the frame is shown.

    Lua: Draw.playerColor(0, 212, 255, 30)
      -> core          keeps the colour by the player's colour number, and sends it with the frame
      -> rasteriser    pixel = palette index + owner
      -> window        owner 0: the game's palette. Owner n: the palette made for colour n

Lighting, shading, blending and transparency go on working on the index as before.

## The parts

**Script function (`core`).** `Draw.playerColor` stores a colour for the mod that called it. The latest call wins between mods. It ends when
the mod is switched off or restarted, or the match ends. No command, record or hash changes, so it can't put players out of sync.

**Rasteriser (`host`).** While a colour is replaced, a pixel is 16 bits: the index in the low byte, and in the high byte 0 or the owner plus 1.
Otherwise it is the 8-bit index alone, as in btm without the patch. The drawing code is written once, for either kind of pixel, and the compiler makes
both versions. The game changes to the wide one when the first colour is replaced, and back when the last is given up.

- A replaced colour is always drawn from the *blue* version of a texture. Some versions, black above all, have too few shades to
  recolour.
- Not every cell of a team texture is team colour: some have outlines or logo backgrounds. A cell that is the same in most of the ten versions
  is left alone.
- Shading keeps a pixel's owner, a blend keeps that of the pixel drawn on top, and fog removes it.

**Palettes.** Each replaced colour gets 256 entries of its own: every palette entry becomes the shade of the new colour that is as bright, compared with the
main blue of the player's logo. That blue becomes exactly the colour asked for, darker entries go towards black, and lighter ones towards
white.

**Window (`host-window`).** The palette texture has 11 rows in place of one, and a second byte of each pixel picks the row. A frame with no replaced colour
takes the old path.

## What went wrong on the way

- **Buildings stayed blue.** The main building texture, `32XGouraud`, has three versions that are a row taller than the others, and the
  first version of the code skipped textures whose versions differ in size. It now lines them up by row and column.
- **Shards kept the old colour**, as they are drawn as pictures and not as models, by another path.
- **The megamap mod kept the old colour**, as it remembered `Draw.color`. That answer can now change in a match, so it asks again.
- **A player that left lost the colour** when the settings changed.
- **Everyone paid for it.** The first version always used 16-bit pixels, which made drawing 15 to 20% slower even with no mod. That is why there are
  two kinds of pixel now.

## Checks

- With no mod, 20 frames of a test battle (10 at 1024x768, 10 at 2560x1440) are byte for byte those of btm without the patch.
- With two colours turned on and off twice in one match, the frames with them off are byte for byte those of btm without the patch too.
- Tests cover the script function, the choice of cells, the palette and the window. The suites of `host` and `playtest`, the library
  tests of `host-window` and the client mod tests of `core` pass on Windows.
- Not run here: the latest version in a real window (only without one, and by tests), Linux and macOS builds, `host-window`'s Linux-only
  smoke program, the rest of `core`'s tests, btm's oracle kit, and a match over a network.

## Cost and limits

- With no colour replaced, no slowdown was measured. While one is, drawing takes about 25 to 35% longer. Drawing time of 250 frames of a small battle,
  with no window, on one machine:

  | | btm without the patch | No colour replaced | Two replaced |
  | --- | --- | --- | --- |
  | 1024x768 | 396 ms | 400 ms | 487 ms |
  | 2560x1440 | 1010 ms | 1003 ms | 1367 ms |

- A colour changed while the match is paused should reach the minimap's dots only when it goes on (from reading the code, not tried).
- The menus, the lobby and the screens after a match show the game's ten colours.
- What a script draws itself, such as the megamap's dots, uses the nearest colour of the palette.
- There are still at most ten players, and two that share a colour number share the replacement.
- A client mod changes one screen. To show everyone the same colours, a mod of the match's set can call the same function, with synced settings.
  This hasn't been tried in a match.
