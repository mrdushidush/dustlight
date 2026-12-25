- **Tested on one PC** (NVIDIA RTX 5060 Ti, Windows 11, 3440×1440). Other graphics cards
  should work (the renderer is plain DirectX 11, and its HD picture passes the same checks
  on Microsoft's software renderer), but haven't been tried yet. Please report problems with your
  `debug.log` (the game writes it in its folder, fresh at each start).
- **Linux, through Wine:** a player runs Fallout 1 through Et Tu this way (the Steam
  versions, Intel HD Graphics 4000). With engine 0.9.4 and older, each letter of the HD text
  can show in its own color there. 0.9.5 should fix that, though it hasn't been confirmed on
  such a system yet; if it still happens, `ui_text=0` under `[hd]` in `fallout2.cfg` avoids it.
- **The 4x pack hasn't been seen on a real 4K screen yet.** It passes the same checks in a
  3440×1920 window on the test PC.
- **Tested with the Epic Games version of Fallout 2, in English, French and German.** The GOG
  and Steam versions haven't been tried yet; any art of theirs that differs is shown in the
  original resolution.
- **Interface pieces with translated text** (about 90 buttons and labels in the German and
  French versions) are shown in the original resolution; all other art is the same in
  every language and is HD.
- **Without the High Resolution Patch's files** (`f2_res.dat`) in your game folder, the
  interface bar is narrower, with black on both sides. The game itself runs the same.
- **Art changed by mods** is shown in the original resolution.
- **Total conversions** such as Fallout: Sonora and Fallout of Nevada haven't been tested
  with Dustlight yet; the Restoration Project and Fallout Et Tu have.
- **Fallout 1 (through Et Tu)** was tested with the Epic Games version of Fallout 1 in
  English. Et Tu's fix that keeps a lit flare in your hand always giving light doesn't work:
  it needs an sfall feature that Fallout 2 CE doesn't have yet (the same happens with CE's
  own exe).
- **Movies** play as in the original.
- **Windows may warn** that the exe is from an unknown publisher (it isn't signed).
