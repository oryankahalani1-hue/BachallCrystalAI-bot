# Bachallon Crystal AI — Fabric 1.21.11

This is a **starter source project**, not a finished combat AI or a compiled JAR.

## Current feature
- Press **F8** in-game to toggle the local practice-mode flag.
- Shows an on-screen message when toggled.

## Build
1. Install a Java 21 JDK and Gradle 8.14 or newer.
2. Open a terminal in this folder.
3. Run `gradle build`.
4. The mod JAR, if the configured dependency versions resolve successfully, will be in `build/libs/`.
5. Put the JAR in your Fabric 1.21.11 `mods` folder with Fabric API installed.

## Important
The current project does **not** yet implement autonomous crystal placement, crystal breaking, target selection, or combat movement. Those require a separate, tested AI implementation. This scaffold only provides the F8 toggle and client entrypoint.
