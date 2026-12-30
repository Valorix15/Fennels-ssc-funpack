# Fennel's SSC Custom Funpack

Minecraft 1.20.1 · Forge 47.4.32 · pack version 1.0.0

This repository is a [packwiz](https://packwiz.infra.link/) pack. Prism Launcher clients and the dedicated server pull the latest files on launch/start.

Pack URL:

```
https://raw.githubusercontent.com/Valorix15/Fennels-ssc-funpack/main/pack.toml
```

## Players (Prism Launcher)

1. Download `packwiz-installer-bootstrap.jar` from [packwiz-installer-bootstrap releases](https://github.com/packwiz/packwiz-installer-bootstrap/releases).
2. Put that jar in the Prism instance's `minecraft/` folder (the folder that also holds `mods`, `config`, and `options.txt`).
3. Open **Edit instance → Settings → Custom commands**.
4. Enable custom commands and set **Pre-launch command** to:

```
"$INST_JAVA" -jar packwiz-installer-bootstrap.jar https://raw.githubusercontent.com/Valorix15/Fennels-ssc-funpack/main/pack.toml
```

5. Launch the instance. The installer updates mods, configs, resource packs, and the TaCZ gunpack before the game starts.

The instance still needs Minecraft 1.20.1 and Forge 47.4.32 installed.

## Server (BisectHosting)

BisectHosting runs the server from `/home/container`.

1. Upload `packwiz-installer-bootstrap.jar` to `/home/container`.
2. Before the Forge server starts, run:

```
cd /home/container
java -jar packwiz-installer-bootstrap.jar -g -s server https://raw.githubusercontent.com/Valorix15/Fennels-ssc-funpack/main/pack.toml
```

`-g` turns off the installer GUI. `-s server` installs server and shared files only.

On BisectHosting, put that installer command in the startup flow so it runs on every boot, then start the existing Forge server command. If the panel uses a single startup command, run the installer first and start Forge only after it finishes. The working directory should stay `/home/container`.

## Updating the pack (owner)

1. Change pack files, or run `packwiz update` / `packwiz update --all` to bump mods.
2. Bump `version` in `pack.toml`.
3. Run `packwiz refresh`.
4. Commit and push to `main`.

Players and the server pick up the new files the next time the installer runs.

## Manual CurseForge downloads

Two CurseForge projects disallow third-party distribution. packwiz-installer cannot download them automatically:

- **Create x Hexerei** (`create_x_hexerei-1.0.0-mc1.20.1-forge.jar`)  
  https://www.curseforge.com/minecraft/mc-mods/create-x-hexerei/files/10335239
- **High Altitude No Chunks** (`high_altitude_no_chunks-1.0.0-mc1.20.1-forge.jar`)  
  https://www.curseforge.com/minecraft/mc-mods/high-altitude-no-chunks-lag-free-high-speed-flight/files/10058859

Download those jars once and place them in `mods/` on each client and on the server. After the files are present with the correct hashes, later installer runs can continue.
