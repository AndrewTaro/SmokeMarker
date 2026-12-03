# Smoke Marker
This modification places the marker icon on the smoke puff on 3D world and minimap.

By pressing the Alt-key, it displays the distance to the smoke.
If the player is an observer, you can also check the time elapsed since the smoke point is created.

The mod is officially checked and approved by WG, thus is safe to use.

# Overview
![image](https://github.com/AndrewTaro/SmokeMarkerPublic/assets/36262823/96edce9c-2e76-47de-84ce-2fb0a54191d6)
![image](https://github.com/AndrewTaro/SmokeMarkerPublic/assets/36262823/f5930018-d83e-4137-8b38-6c91ded94f44)

# Install
1. Download a zip.
2. Unzip the archive and you should get `gui`, `PnFMods`, `ModSchemas`, `ForgeBlueprints` folders, and `PnFModsLoader.py`.
3. Move them to `(wows)/bin/(latest_number)/res_mods/`. So the path will look like `res_mods/PnFModsLoader.py`, etc.
4. Done!

> [!IMPORTANT]
> Updating from an older version? Delete `res_mods/gui/unbound2/PnFMods/SmokeMarker.unbound` first. The file moved to `gui/unbound2/@ttaro/smoke_marker.unbound`, and the old one left in place can break the mod.


# Requirements
You must install the following for this mod to work:
- [TTaro Mod Utils](https://github.com/AndrewTaro/TTaroModUtils): the settings of this mod live there.
- [ModForge](https://github.com/AndrewTaro/ModForge): mounts the mod into the battle UI. One copy serves every mod that uses it.
