# Gran Turismo 3 A-Spec Vita

<img src="shot1.png"></img><br>

Port of Gran Turismo 3 A-Spec for PSVita based off [GT3 Revisited](https://github.com/matt-pulsipher/GT3-revisited), an open-source reimplementation of the PS2 game's engine.

## Features

- 960x544 internal resolution.
- Uncapped framerate up to 60 FPS, with an optional 30 FPS lock (Defaults off).
- Support for MSAA (up to 4x, defaults to 2x).
- The whole game: GT Mode, Arcade, licences, time trials and the Replay Theater with its Analyzer.
- Physics, AI and race rules ported from the original routine by routine.
- Rear-view mirror, car reflections and road sheen rendered as on PS2.
- Optional on-screen FPS counter.

## Special Controls

- Backing out of GT3's title screen opens the GT3 Revisited home menu, where Settings (display, controls, sound) can be found.
- Select changes the camera view during races.

## How to Install

- Install `libshacccg.suprx`, if you don't have it already, by following [this guide](https://samilops2.gitbook.io/vita-troubleshooting-guide/shader-compiler/extract-libshacccg.suprx).
- Install [CapUnlocker](https://github.com/GrapheneCt/CapUnlocker/tree/master).
- Install the vpk from the Release tab.
- Place the iso file of `Gran Turismo 3 A-Spec (SCUS-97102 NTSC-U, or the PBPX-95503 bundle disc)` for PS2 named as `gt3.iso` in `ux0:data/gt3r`.
- (Optional) Install [GameOS](https://github.com/shoui520/PSP2-GameOS) for increased mods support.

## Changelog

### v.1.4

- Fixed a bug in mipmaps handling resulting in a few textures (eg: trees) occasionally corrupting at long distances.
- Optimized the video decoder: videos should now have less stuttering issues.
- Optimized the audio decoder: this will greatly reduce load on the 4th core and resolve any audio crackling issue.
- Optimized reflections calculations: now CPU usage is significantly lower for those effects (particularly noticeable in rainy stages).
- Reduced memory usage for car mods, allowing for more complex mods to be used.
- Added support for GameOS: now if GameOS is installed, you'll be able to launch the game in GameOS mode that will ensure an extra 64MB of available memory for more complex mods support.

### v.1.3

- Updated GT3-Revisited core to v.0.9.5.
- Reduced overall VRAM usage of the game by approximately 10-15 MBs (Which are now available for more complex mods).
- Reduced car models loading times.
- Reduced memory spikes during loadings (those could've lead to std:bad_alloc or crashes).
- Fixed a bug causing MSAA to not be properly working on certain circumstances.
- Fixed a threads leak resulting in a small but constant memory growth.
- Fixed a bug that could've caused first frame after a stage loaded to show some incorrect textures.

### v.1.2

- Updated GT3-Revisited core to v.0.9.4.
- Fixed filesystem resolution preventing certain mods and custom audio tracks to work properly.
- Fixed a bug that could've potentially lead to replays failing to save.
- Fixed incorrect models loading on certain mods.
- Further optimized the renderer, reducing GPU workload for an amount that can give up to 5% of performance improvements.
- Fixed an out of memory issue preventing to access the IB-3 license.

### v.1.1

- Updated GT3-Revisited core to v.0.9.2.
- Fixed a bug causing ghost presses in some menus.
- Disabled rear touchpad, now pressing it won't trigger anymore the touch overlay.
- Fixed a bug causing audio/video desync on the opening FMV.
- Fixed a bug causing gamma correction to cause pitch black renderer.

### v.1.0

- Initial release.

## Credits

- Matthew Pulsipher and everyone involved in [GT3 Revisited](https://github.com/matt-pulsipher/GT3-revisited)
- VICEMAJU and Nevak for testing the game.
- But and robin994 for the Livearea assets.
- shoui520 for [GameOS](https://github.com/shoui520/PSP2-GameOS).
