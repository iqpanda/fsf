# Bedwars Levelhead (Fabric, Minecraft 26.3)

Prefixes every player's nametag with their Bedwars level, prestige-coloured, e.g. `[327✫] PlayerName`.
Only active while the sidebar scoreboard title contains "BED WARS". Client-side only.

## Build
Requires JDK 25.
1. Easiest: generate a fresh 26.3 project at https://fabricmc.net/develop/template (it includes the Gradle wrapper),
   then copy `src/` from this folder over the template's `src/` and delete the template's example mod/mixin files.
   Or use this folder directly and run `gradle wrapper --gradle-version 9.6.0` first.
2. `./gradlew build`
3. Jar is in `build/libs/` (use the one without `-sources`). Put it in `.minecraft/mods` together with Fabric API.

Versions in `gradle.properties` came from fabricmc.net at time of writing — bump them if newer ones exist.

## Use
1. Get an API key at https://developer.hypixel.net
2. In game: `/bwlevelhead apikey <key>`
3. `/bwlevelhead toggle`, `/bwlevelhead clear`

Lookups are queued and rate-limited (~1/sec), so levels appear over a few seconds. Nicked players show no level.
