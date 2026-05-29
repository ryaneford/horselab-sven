# Svenscape from the Horse Lab

Sven Co-op dedicated server config for running the full Half-Life 1 campaign
plus Opposing Force and Blue Shift — back-to-back, no voting, old-school chaos.

The experiment is ongoing. Management accepts no liability for dismemberment,
reanimation, or whatever is happening on Xen.

---

## What's included

| File | Purpose |
|------|---------|
| `svencoop/mapcycle.txt` | Full HL1 → Opposing Force → Blue Shift campaign order |
| `svencoop/motd.txt` | Server welcome message |
| `svencoop/userconfig.cfg` | Voting disabled (`mp_voteallow 0`) |
| `svencoop/mapvote.cfg` | Cleared — no maps in the vote list |

---

## Setup: AMP (CubeCoders)

### 1. Create the instance

In AMP, create a new instance using the **Sven Co-op** template. Configure:

| Setting | Value |
|---------|-------|
| Initial Map | `hl_c01_a1` |
| Max Players | `12` (or whatever you want) |
| Install Opposing Force Support | ✅ |
| Install Blue Shift Support | ✅ |
| mp_timelimit | `0` |
| mp_voteallow | `0` |

Run **Update/Install** and let it finish. AMP will download the Sven Co-op
dedicated server and run the Opposing Force and Blue Shift install scripts
automatically.

### 2. Copy config files

After the install completes, drop the files from `svencoop/` into the instance's
`svencoop/` directory. In a standard AMP install that's at:

```
/home/amp/.ampdata/instances/<InstanceName>/sven-co-op/276060/svencoop/
```

```bash
cp svencoop/mapcycle.txt   /path/to/instance/sven-co-op/276060/svencoop/
cp svencoop/motd.txt       /path/to/instance/sven-co-op/276060/svencoop/
cp svencoop/userconfig.cfg /path/to/instance/sven-co-op/276060/svencoop/
cp svencoop/mapvote.cfg    /path/to/instance/sven-co-op/276060/svencoop/
```

Fix ownership if you copied as root:

```bash
chown -R amp:amp /home/amp/.ampdata/instances/<InstanceName>/
```

### 3. Start the server

Start the instance from AMP. It will launch on `hl_c01_a1` with voting disabled.

---

## Setup: Old School (Manual / SteamCMD)

### 1. Install SteamCMD

```bash
sudo apt install steamcmd
```

Or download manually from https://developer.valvesoftware.com/wiki/SteamCMD

### 2. Download Sven Co-op dedicated server

```bash
steamcmd +force_install_dir ./sven-co-op +login anonymous \
         +app_update 276060 validate +quit
```

### 3. Download the DLC source data

Opposing Force and Blue Shift require a Steam account that owns the games.

```bash
# Create target directory
mkdir -p ./sven-co-op/Half-Life

# Download Opposing Force (AppID 50) into Half-Life/
steamcmd +force_install_dir ./sven-co-op/Half-Life +login YOUR_STEAM_USERNAME \
         +app_update 50 +quit

# Download Blue Shift (AppID 130) into Half-Life/
steamcmd +force_install_dir ./sven-co-op/Half-Life +login YOUR_STEAM_USERNAME \
         +app_update 130 +quit
```

### 4. Run the DLC install scripts

The Sven Co-op install includes scripts that copy and patch maps from the
downloaded game data into the server.

```bash
cd ./sven-co-op/276060/svencoop

# Install Opposing Force support (~80MB, patches entity data into maps)
bash Install_OpFor_Support.sh

# Install Blue Shift support
bash Install_bshift_Support.sh
```

Both scripts must be run from inside the `svencoop/` directory. They will find
the downloaded Half-Life data at `../../Half-Life/gearbox` and `../../Half-Life/bshift`.

### 5. Copy config files

```bash
cp svencoop/mapcycle.txt   ./sven-co-op/276060/svencoop/
cp svencoop/motd.txt       ./sven-co-op/276060/svencoop/
cp svencoop/userconfig.cfg ./sven-co-op/276060/svencoop/
cp svencoop/mapvote.cfg    ./sven-co-op/276060/svencoop/
```

### 6. Start the server

```bash
cd ./sven-co-op/276060
./svends_i686 -console -game svencoop -port 27015 -nobreakpad \
    +ip 0.0.0.0 +hostname "Your Server Name" \
    +maxplayers 12 +map hl_c01_a1 \
    +servercfgfile server.cfg +log on
```

For a persistent server, wrap this in a `screen` or `tmux` session, or write
a systemd service unit.

---

## How it works

- **Map progression** is handled automatically. Each map's `.cfg` file contains
  a `changelevel` command pointing to the next map. Players completing a section
  will transition to the next one without any server admin involvement.

- **Campaign order** in the mapcycle is:
  1. Half-Life (`hl_c01_a1` → `hl_c18`)
  2. Opposing Force (`of0a0` → `of6a5`)
  3. Blue Shift (`ba_tram1` → `ba_outro`)

  The mapcycle is only used if a map ends without a natural `changelevel`
  (e.g. the Nihilanth ending). It loops back to HL1 afterward.

- **Voting is disabled** via `mp_voteallow 0` in `userconfig.cfg`, which runs
  after `server.cfg` on every map load and cannot be overridden.

- **No time limits** — individual map `.cfg` files set their own `mp_timelimit`
  appropriate to each section. The server default is `0`.

---

## Notes

- `hl_c00` (Black Mesa Inbound tram ride) is intentionally skipped as the start
  map. It's a non-interactive intro sequence. The first playable chapter is
  `hl_c01_a1` (Anomalous Materials).

- The Opposing Force install script requires `unzip` and the `ripent` binary
  (included with the Sven Co-op dedicated server download).

- Tested on Sven Co-op 5.26, Debian 13, 64-bit.

---

horselab.ca
