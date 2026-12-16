# ASE-Farm

Allows explicitly whitelisted carried dinos to attack and harvest while preventing creature damage.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `AttackIntervalSeconds`: Base seconds between farming attacks, before HarvestSpeedMultiplier and the server's harvest rate (below) are applied.
- `HarvestSpeedMultiplier`: How fast a whitelisted carried dino auto-attacks while /farm is active. Applied ON TOP OF the server's own current HarvestAmountMultiplier, which is read live every tick (so it automatically follows weekend rates or...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/Farm/` and run `plugins.load Farm` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
