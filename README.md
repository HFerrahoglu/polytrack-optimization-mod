# Optimization Mod for PolyTrack

A [PolyModLoader](https://polymodloader.com) mod that makes heavy tracks much lighter on the graphics card. For PolyTrack 0.6.3.

GPU time per frame (lower is better) on Intel UHD graphics, 1920×1200, lowest settings, measured under PolyModLoader:

| Track | Original | With the mod |
|---|---|---|
| Out of Bounds | 15.1 ms | 3.3 ms |
| The CrossFades | 13.1 ms | 2.7 ms |
| Zenith | 10.5 ms | 2.8 ms |

The game is capped at your monitor's refresh rate, so if you already have a stable 60 FPS on a 60 Hz monitor, the number will not go up.

## Install

1. In PolyModLoader, open **Mods** and press **Add**.
2. Paste the mod's URL and leave the version on `latest`:

   ```
   https://cdn.polymodloader.com/gh/HFerrahoglu/polytrack-optimization-mod/main
   ```

3. Select the mod, press **Load**, then **Apply**.

Do not combine it with the older `app.asar` version of this mod; use one or the other.

## What it does

- **Track rendering:** the whole track is drawn as one mesh. Parts outside the view and faces pointing away are skipped, and distant parts use simpler models.
- **Smooth car motion:** the car advances evenly from frame to frame instead of stopping and jumping. The shown car is about 5 ms behind the newest simulated state; turn it off in the settings if you prefer.
- **Settings > Performance:** graphics presets, FPS limit, background FPS limit, FPS counter, view distance and distant detail.

Physics, times and recordings are not touched.

## Other mods

If another mod already changed a piece of the game that this mod also changes, only that feature stays off, and the browser console says which one. If the main loop was changed, the mod does not load and says so.

## Problems

- Something looks wrong: set **Distant detail** to **Full**. If that does not help, turn **Track rendering optimization** off and load the track again.
- When reporting a problem, please include your graphics card, your browser or the app version, the track name and your other mods.

## Credits

Mesh simplification by [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT licence, included in the mod file). PolyTrack is made by Kodub; this is an unofficial fan-made mod.
