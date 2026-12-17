# Mr. Oobi – Minecraft Forge 1.20.1 mob mod

Adds **Mr. Oobi**, a peaceful square-headed, one-eyed mob with a blue body, hood and big hands.

- Spawns in plains, sunflower plains, meadows and forests (see `data/mroobi/forge/biome_modifier/`)
- Spawn egg in the creative Spawn Eggs tab, or `/summon mroobi:mr_oobi`
- Flees when hurt, follows players holding a cookie, right-click with a cookie to heal him

## Building
1. Download the Forge 1.20.1 MDK (47.2.0) from files.minecraftforge.net and copy its
   `gradlew`, `gradlew.bat` and `gradle/` folder into this directory (Java 17 required).
2. Run `./gradlew build`. The jar appears in `build/libs/`.
3. Put the jar in your `mods` folder, or test with `./gradlew runClient`.
