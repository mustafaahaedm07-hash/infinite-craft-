Power Steel mod project
Target: Minecraft 1.21.1 / Fabric Loader 0.20.1 / Java 21

Commands (requires permission level 2):
 /meteor yellow stone
 /meteor red stone
 /meteor green stone
 /meteor black stone
 /meteor blue stone

This is the first source prototype. It registers five custom stone items and meteor commands.
The first prototype announces random coordinates and drops the matching stone at that location with a particle marker. It is not yet the complete original Skript conversion: power effects, kill progression/stealing, true falling meteor entity/impact and final textures still need implementation and in-game testing.

Build with Gradle 8.10+:
 gradle build
Output: build/libs/PowerSteel-1.0.0.jar
