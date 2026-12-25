# {name} changelog

## {version}

A new engine only: the art packs stay as they are (0.9.2-beta for Fallout 2, 0.9.4-beta for
Fallout 1).

- HD text: on some systems every letter showed in its own color (seen on Linux through
  Wine, with Intel HD Graphics 4000). The text now gets its color in a simpler way that
  should work there too; it hasn't been confirmed on such a system yet.
- Less video memory on smaller graphics cards: the HD art now takes a quarter of the card's
  own video memory, from 256 MB up to 1 GB (1 GB as before on cards with 4 GB or more).
  `[hd] vram_budget_mb` in `fallout2.cfg` sets it by hand.
- From Fallout 2 Community Edition: game speed keys as in sfall, Ctrl+Numpad 0 to 3 for
  50%, 100%, 200% and 300% (`[speed]` in `fallout2.cfg`); in a companion's loot screen you
  can reload their weapon, give them drugs and drop their items; after loading a save, a chem
  no longer raises your stats past its usual two doses; no crosshair cursor while sneaking;
  a possible crash after changing maps (with an item outlined under the mouse); after loading
  a save during combat, the combat lights on the interface bar no longer stay on; in combat,
  characters no longer pick a melee weapon that needs ammo they don't have (a power fist
  without cells, for example).

## 0.9.4-beta

A new engine only for Fallout 2: the 0.9.2-beta art packs stay as they are.

- Fallout 1: the engine also plays Fallout 1 through the Fallout Et Tu mod, with its own
  art pack (a separate download; see the README).
- In combat, when a move can't reach the hex under the mouse (not enough AP, or someone
  stands there), a marker shows where your character will stop and how many AP the walk
  costs. `[qol] move_landing_marker=0` in `fallout2.cfg` turns it off.
- In the barter screen the up and down arrows are greyed out when there is nothing more to
  scroll, also in HD.
- Fixes from Fallout 2 Community Edition, among them: used Geiger counters and Stealth Boys
  can be sold again; items stack again after a long play session; Golgotha and the whale
  encounter load properly from the world map; with perk carryover, a level that offers no
  perk no longer blocks every later perk; your character no longer shows the wrong weapon
  after loading a save; no black box on quick-load; the save/load screen and text and file
  dialogs no longer run at a choppy 24 frames a second; and sfall fixes that mods such as
  Fallout Et Tu rely on.

## 0.9.3-beta

A new engine only: the 0.9.2-beta art packs stay as they are.

- The black shadows painted into the original art under buildings, scenery and cars are now
  drawn very faint. They always fell to the lower right and stayed black while the sun moved;
  the new light's own shadows take their place. `[hd_light] painted_shadows=1` brings them
  back (0 removes them). Characters and creatures keep theirs, and with `quality=low` (no
  sun) they all stay as painted.
- Tent doorways, roof edges and the tops of black walls that the original art makes
  see-through with a checkerboard of pixels are now evenly half see-through, without the dot
  grid and the dark beads along its edge. `[hd_light] checker_alpha=1` brings the
  checkerboard back.

## 0.9.2-beta

New world art and a new engine: install both. (The 0.9.0-beta art packs also work with this
engine, without the floor and roof fixes below.)

- Floors and roofs: no more straight lines along some tile joins (roads in Broken Hills and
  New Reno, for example), and ribbed and corrugated metal roofs show their single tiles much
  less. Built ground (roads, pavement, bricks) is cleaner; sand and dirt keep their grain.
- The sun moves through the day: in the morning and evening shadows are longer and turn;
  at noon they fall as before. `[hd_light] sun_path=0` keeps the noon sun all day.
- Trees, cacti, bushes, rocks and barrels look a little rounder in the sun.
  `[hd_light] round_body=0` turns it off.
- The game writes `debug.log` in its folder at every start, so a bug report can include it
  without any setup. `[debug] mode=none` in `fallout2.cfg` turns it off.
- No more faint dashed lines along some floor tiles' edges (seen on the Den's roads, for
  example): the edges of HD floor tiles now keep to the colors of the original pixels around
  them. `[hd] edge_clamp=0` brings back 0.9.0's look.
- `[hd_light] field_max` set to 1 or less now limits the light where many lamps overlap, as
  intended; it used to switch the limit off.

## 0.9.0-beta

The first public version, a beta: so far it has only been tested on one PC.

- HD art for the whole of Fallout 2 at 2x, 3x or 4x: floors, walls, scenery, items, every
  critter and animation, talking heads, the interface and the fonts. Characters and creatures
  use no AI: they're the original pixels, enlarged. The rest is AI-upscaled and, for the world,
  mixed back with the original pixels.
- New lighting: colored light, soft shadows, bounced light, darker nights, and glow on
  fires, screens and the glowing goo.
- A little film grain and vignette on the map.
- Ctrl+F8 switches HD and original art, Ctrl+F7 new and original light, live in the game.
- Starts in borderless fullscreen at the desktop resolution, with the scale of the
  installed art pack.
