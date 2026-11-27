# Install

Jar only. No password, no extractor.

## Before you start

- Java Edition 1.21.x
- Fabric Loader 0.16 or newer
- Fabric API
- Java 21

## Steps

1. Open `%appdata%\.minecraft\mods` (create it if missing)
2. Drop the release jar in
3. Drop Fabric API in as well
4. Choose the Fabric profile in the launcher

Forge profiles will not see it.

## Defaults

| Module | Default |
|---|---|
| ESP | on |
| Fullbright | on |
| Xray | off |
| Killaura | off |
| Fly | off |

Keys: `R` `F` `X` `Z` `G`, rebindable under `Options → Controls`.

## Symptoms

| Symptom | Fix |
|---|---|
| Missing from the mod list | Fabric profile, Java 21 |
| Crash on launch | Fabric API missing |
| Key does nothing | bind conflict |

## Uninstall

Delete the jar from `mods`.
