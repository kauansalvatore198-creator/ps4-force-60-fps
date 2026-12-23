# Force 60 FPS (GoldHEN plugin)

Force any game to run at 60 FPS by hooking `sceVideoOutSetFlipRate`
and always passing flip rate `0` (60 FPS).

This is a modification of the **Force 30 FPS** plugin by
[illusion](https://github.com/illusion0001) from the
[GoldHEN Plugins Repository](https://github.com/GoldHEN/GoldHEN_Plugins_Repository),
which passes flip rate `1` (30 FPS). Flip rates: `0` = 60 FPS,
`1` = 30 FPS, `2` = 20 FPS.

## Install

1. Load GoldHEN 2.3 or newer on your PS4 and enable plugin loading
   in the Plugins menu.
2. Copy `force_60_fps.prx` to `/data/GoldHEN/plugins/` on the console.
3. Add it to `/data/GoldHEN/plugins.ini` under the title ID of
   the game you want it loaded for (recommended, so it only
   applies to that game). Example for Minecraft Dungeons
   (`CUSA18797`):

   ```ini
   [CUSA18797]
   /data/GoldHEN/plugins/force_60_fps.prx=true
   ```

   Note the `=true` at the end of the line — that is the format
   GoldHEN expects. Replace `CUSA18797` with the title ID of
   your game (it varies by region).

## Notes / disclaimer

- Not every game can actually reach 60 FPS; this only changes the
  flip rate the game requests. Games locked internally to 30 FPS,
  or limited by CPU/GPU load, will not magically run at 60.
- Some games tie physics, animations or timers to the frame rate,
  so forcing 60 FPS can speed things up or break behavior.
- Provided **as is**, use at your own risk. This is homebrew for
  consoles running GoldHEN.

## Tested games

Tested by the author on a **PS4 Fat** (base model, not Slim or
Pro), so results on a PS4 Pro may be better:

| Game | Result | Recommended? |
| --- | --- | --- |
| Minecraft Dungeons | Locked 60 FPS, even on the final level at the highest difficulty (platinum save) | Yes |
| Stray | Around 35-45 FPS | No |
| Shadow of the Colossus | Around 40 FPS | No |

Results will vary by game: heavier titles simply cannot reach
60 FPS on the PS4 hardware, so forcing the flip rate only makes
the frame rate unstable.

## Build from source

The source in `plugin_src/force_60_fps/` follows the layout of the
GoldHEN Plugins Repository. Drop the `force_60_fps` folder into
`plugin_src/` of a checkout of that repository, copy the upstream
`force_30_fps/Makefile` into it (see the note in
`plugin_src/force_60_fps/Makefile`), then build with `make` from the
repository root.

Requirements: LLVM 10+, OpenOrbis SDK (`OO_PS4_TOOLCHAIN`) and the
GoldHEN Plugin SDK (`GOLDHEN_SDK`).

The prebuilt `force_60_fps.prx` (attached to GitHub Releases) is
the upstream Force 30 FPS build with the flip-rate value changed
from `1` to `0` and the plugin name/description strings updated
from 30 to 60 FPS. Rebuilding from the included source is
recommended for a release.

SHA-256 (`force_60_fps.prx`):

```
4d9f1d29e2814d37ecda555ceefd333fecc3213dd9f88d03c3152a91cd7fbf62
```

## Credits

- Original plugin: **illusion** (illusion0001)
- GoldHEN and the Plugins Repository: SiSTR0 and contributors
- 60 FPS modification: [kauansalvatore198-creator](https://github.com/kauansalvatore198-creator)

## License

GPL-3.0, the same license as the original GoldHEN Plugins
Repository. See the `LICENSE` file for the full text.
