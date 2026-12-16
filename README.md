# Taha Client (Minecraft 1.18.2 / Forge)

Client-side PvP utility mod with a black & purple ClickGUI.
Mod ID: `tahaclient` - Package: `com.taha.client` - Java 17 - Forge 1.18.2-40.2.21

> **Status:** the source in this repository was written and syntax-checked, but it has **not been compiled
> against Forge or run inside Minecraft** (the environment it was written in had no access to the Forge/Mojang
> servers). Please build it yourself using the steps below and report/fix any compile error you see.

## Build

1. Install **JDK 17** (e.g. Temurin 17) and make sure `java -version` shows 17.
2. Install **Gradle 7.4.2 - 7.6.x** (or copy `gradlew`, `gradlew.bat` and the `gradle/` folder from the official
   Forge 1.18.2 MDK from https://files.minecraftforge.net into this folder).
3. In this folder run:
   ```
   gradle wrapper --gradle-version 7.4.2     # only if you do not have gradlew yet
   ./gradlew build                           # Windows: gradlew.bat build
   ```
4. The mod is created at `build/libs/tahaclient-1.18.2-1.1.0.jar`.

Run in a dev environment: `./gradlew runClient`.

## Install

1. Install Minecraft Forge **1.18.2** (40.2.x or newer 40.x) with your launcher.
2. Put `tahaclient-1.18.2-1.1.0.jar` in `.minecraft/mods`.
3. Start the Forge 1.18.2 profile. The mod is client-only; servers do not need it.

## Controls

| Key | Action |
|---|---|
| Right Shift | Open / close the ClickGUI |
| C (hold) | Zoom |
(Both can be changed in Options > Controls > Taha Client.)

In the ClickGUI: click a module to see its settings, click its switch (or right-click it) to enable/disable.
**Edit HUD** lets you drag HUD elements and scroll over one to resize it. Edge/center snapping is included.

## Modules

HUD: FPS, CPS, Keystrokes (W/A/S/D/Space/LMB/RMB, animated), Armor HUD (durability), Coordinates.
Visual: Crosshair (size, thickness, gap, color, dot, outline), Zoom (factor, smoothness), Night Vision (client-side only).
Client: Appearance (theme, accent color, background dim, animation speed).

## Configuration

`.minecraft/config/tahaclient.json` - saved automatically ~1 s after a change, when closing menus, and at shutdown.
It stores module states, HUD positions, scales, colors and all settings. A corrupt file is renamed to
`tahaclient.json.corrupt` and defaults are used; the game does not crash.

## Notes / limitations

- Text uses Minecraft's built-in font (custom fonts would need extra font assets).
- Night Vision gives a hidden local-only Night Vision effect; it never touches the server and never replaces a real potion effect.
- Using client-side visual helpers may be restricted by some servers' rules; check before using on a server.
