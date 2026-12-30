# Rock N' Roll Racing (SNES): FPS Patch v4

A patch that makes races in **Rock N' Roll Racing (SNES, USA)** move smoothly. The original
updates the picture only every third frame (about 20 times a second). With this patch the track,
the cars and the objects on it move **every frame, at 60 fps**.

The game itself is unchanged: same speed, same physics, same rules.

## Features

- Smooth scrolling, cars, shadows and objects during races
- Works in two-player split screen too, in both halves
- If a moment is too busy, the game briefly shows the original picture instead of slowing down
- The title screen says **FPS PATCH**, so you can see that it is active

## How to patch

You need your own unmodified USA ROM, without a copier header. **No ROM is included here.**

1. Check that your ROM matches the checksums below. IPS does not check this for you.
2. Apply `rnr-racing-fps-patch-v4.ips` with an IPS patcher, such as Floating IPS (Flips),
   Lunar IPS or [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/).
3. Play the new file. It is 2 MB (the original is 1 MB).

| | Original ROM (USA) | Patched ROM |
| --- | --- | --- |
| Size | 1,048,576 bytes | 2,097,152 bytes |
| CRC32 | `7D06F473` | `D322348A` |
| SHA-1 | `66d864dd07f8eae86cf4e1f60f176b405a2ddbe9` | `27da53f19e73f087f69823f638b52186241435a2` |

If your ROM is 1,049,088 bytes, it has a 512-byte copier header that must be removed first.

## Good to know

- To fill in the frames between two updates, the picture is shown one game update later than in
  the original (3 frames, about 0.05 seconds).
- Only races are changed. Menus and the shop look as before.
- Tested in Mesen 2, and on MiSTer during development. Not yet tested on a real SNES, and a full
  championship has not been played through. Bug reports are welcome.
- Other versions of the game (Europe, Japan) are not supported.

## Legal

This is an unofficial fan project, not affiliated with or endorsed by the owners of
Rock N' Roll Racing. Please do not share patched ROMs.
