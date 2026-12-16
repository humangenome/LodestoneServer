# The live map page

Every Lodestone server draws its world on its own web port, game port + 5 (`27021` for a server on the default `27016`). The page runs inside the game process and needs nothing else installed. Open `http://<server ip>:<game port + 5>/` in a browser.

<p align="center">
  <img src="img/map-page.png" alt="The live map page: the whole world, two players' live positions, the teleporters, the area selector and the map controls" width="860">
</p>

## What's on it

- **The world**, one level at a time, drawn from the game's own art. What players mine and build shows up within about a minute.
- **Players**: every connected player marked where they stand, with their name, refreshed every few seconds. A player whose position has gone stale is shown as stale rather than drawn somewhere wrong.
- **Landmarks**: the teleporters, the world spawn and the beds of players who are online.
- **Fog of war**: an option under **Layers** that hides what players haven't discovered yet.
- **History**: the page's History button plays back how each level changed. The server only looks for changes while someone has the map open, and for 5 minutes after, so History has no frames from the hours nobody was looking.

## Configuration

`BepInEx\config\com.humangenome.lodestone.map.cfg`, written with defaults on the first start:

```ini
[Map]
Enable = true
# 0 = game port + 5
Port = 0
BindAddress = 0.0.0.0
# Empty = the page and its JSON are open to anyone with the address
AccessKey =
# Look for changed tiles this often
RescanSeconds = 60
# Read player positions this often
PlayerIntervalSeconds = 1

[Fog]
# Remember which tiles players have been near
Enable = true
RevealRadius = 14
# true = hide undiscovered tiles from everyone, for a map anyone can open
Force = false

[Timelapse]
Enable = true
# At most one frame this often, and only when this many tiles changed
MinMinutes = 60
MinChangedTiles = 25
MaxFrames = 240
MaxMegabytes = 200
```

Leave `Port` at `0`. It follows the gameplay port, so the two stay in step when you change one. A fixed number is used only if you set one on purpose.

With `AccessKey` set, every request must carry the key as an `X-Lodestone-Key` header or a `key` query parameter, and the page asks for it once.

## The API

Everything the page draws comes from these routes, so a Discord bot, a hosting panel or your own page can read them too.

| Route | Answers |
|---|---|
| `/` | the viewer, one self-contained page |
| `/api/map` | the levels the server knows, each with its size, revision and tile image URL |
| `/tiles/<levelId>.png?v=<revision>` | that level's map image |
| `/tiles/<levelId>-data.png?v=<revision>` | that level's tile grid as data, one pixel per tile |
| `/api/players` | every connected player with level and position |
| `/api/pois` | the teleporters, the world spawn and the beds of players who are online |
| `/api/timelapse` | the timelapse summary; `?level=<id>` for one level's frames |
| `/timelapse/<levelId>/<unixMs>.png` | a past frame |
| `/assets/tileset.png`, `/assets/tileset.json` | the terrain art the viewer draws close in |

`revision` only advances when the tiles changed, so a cached image stays valid until it is really stale. Positions are in world units, which are tile units, so nothing needs converting to place it on the map.

## What it costs the server

Very little. While someone has the map open, the server looks for changed tiles in slices of about a millisecond a frame. With nobody looking, it stops scanning after 5 minutes.
