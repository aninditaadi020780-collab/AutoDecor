# Decor Studio (Geode mod)

Layered per-object decoration for the Geometry Dash editor. Targets Geode v5.x / GD 2.2081.

## Build
1. Install the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli) and SDK, then `geode sdk install`.
2. Set `GEODE_SDK` to the SDK path.
3. In this folder: `geode build`. The `.geode` file is placed in your Geode mods folder with `geode install`.

## Before publishing
- Change `id` and `developer` in `mod.json` (id format: `developer.mod-name`, lowercase).
- Make sure `geode` in `mod.json` is not newer than your installed SDK (`geode sdk version`).
