# mod-coordinates

Author: Tntdruid

Coordinates for addons such as AzerothQuest, also inside dungeons and raids.

The 3.3.5 client has no world map for most instances, so `GetPlayerMapPosition("player")` returns 0,0
there and a guide arrow has nothing to work with. The server always knows where the player is. This
module hands that position to the addon, along with where the bosses of the instance stand.

[AzerothQuest](https://github.com/Tntdruid/AzerothQuest) uses it for its dungeon arrow (`/aq dungeon`):
inside a dungeon or raid an arrow points at the next boss still alive, in encounter order, and follows the
walking path there (`PATH`) instead of the straight line through walls. Outdoors the planned route on its
world map follows the roads from stop to stop (`PATHMAP`) instead of straight lines over the mountains.

## Install

1. Clone the module into the `modules` folder of AzerothCore:
   ```bash
   cd azerothcore-wotlk/modules
   git clone https://github.com/Tntdruid/mod-coordinates.git
   ```
2. Re-run CMake and build the worldserver.
3. Copy `conf/mod_coordinates.conf.dist` to the server's `configs/modules/mod_coordinates.conf`.

No SQL is needed.

### Dungeon maps (optional)

The [WDM patch](https://github.com/Trimitor/WDM-patch) gives the 3.3.5 client maps for the classic and TBC
dungeons and raids. Point the module at the patch's map files and it also gives map coordinates and the floor
inside instances, the same numbers a client with the patch shows, so addons can put bosses on those maps:

1. Copy `WorldMapArea.dbc`, `DungeonMap.dbc` and `DungeonMapChunk.dbc` from the patch repository's
   `Stable/enUS/DBFilesClient` folder (any locale works; only numbers are read) to a folder on the server.
2. Set `Coordinates.DungeonMapDir` to that folder. The worldserver log says how many floors were loaded.

The floor comes from the building part (WMO group) at the position, which needs vmaps and a player near
it: the module never loads grids itself. Elsewhere the floor is guessed from the floors' outlines; `.coords`
says which. A boss's floor found this way is kept until the server restarts.

## Commands

| Command | Who | What |
| --- | --- | --- |
| `.coords` | players (or GMs, see config) | Map, zone and area, world x/y/z, zone map coordinates and a ready `waypoint(...)` line in AzerothQuest's guide format. Inside an instance it prints the entrance instead, and with dungeon maps loaded the dungeon map, floor and coordinates. |
| `.coords bosses` | players (or GMs) | The bosses of the current instance: done/open, position, distance and, with dungeon maps, map coordinates and floor. |
| `.coords export` | administrators, also from the console | Writes `coordinates_export.lua` with every dungeon and raid: entrances in zone map coordinates and bosses in world coordinates. |

## Addon protocol

The addon whispers to the player themself with the prefix `AQCOORD`; the module takes the message and
does not deliver it. Without the module the whisper just comes back, so the addon can check for `HELLO`.

```lua
SendAddonMessage("AQCOORD", "POS 250", "WHISPER", UnitName("player"))
```

| Addon sends | Server answers |
| --- | --- |
| `HELLO` | `HELLO <protocol> POS,WHERE,BOSSES,PATH,FIND,PATHMAP[,MAPS]` (MAPS: dungeon maps loaded) |
| `POS <ms>` | `POS` lines every `<ms>` (at least `Coordinates.MinInterval`) while in a dungeon or raid, only when the player moved or turned. `POS 0` stops. |
| `POS <ms> ALL` | The same, everywhere. |
| `WHERE` | One `POS` line now. |
| `BOSSES` | One `BOSS` line per encounter (with dungeon maps also a `BOSSMAP` line), then `BOSSEND`. |
| `PATH <x> <y> [z]` | The walking path from the player to that point, from the server's mmaps as its creatures find their way: one `PATHPT` line per corner, then `PATHEND`. Without a z the point is put on the ground near the player's height. |
| `PATHMAP <id>;<fromZone>;<fromMapX>;<fromMapY>;<toZone>;<toMapX>;<toMapY>` | The walking path between two points given as 0-100 coordinates on zone maps, as a guide names its places (`PATHMAP 2;-;-;-;Redridge Mountains;31.5;57.2`; `-` for the from point is the player). Answered on the zone maps too: `MAPPT` per corner, then `MAPEND`. Navmesh is there only for grids already loaded around players, and none is loaded for this: a path to a point further away ends at the last loaded grid on the way, `partial`. |
| `FIND <name>` | Where the creature or object of that name nearest the player stands on the player's map, from the server's spawns: `FOUND <x> <y> <z> <name>`, or `NOTFOUND <name>`. A guide names its destinations (a quest giver, an object); this places them inside an instance. |

```
POS <map> <zone> <area> <x> <y> <z> <facing> <instance 0/1> <mapX|-> <mapY|-> <worldMapAreaId|-> <floor|->
BOSS <encounterIndex> <state> <entry> <x|-> <y|-> <z|-> <name>
BOSSMAP <encounterIndex> <worldMapAreaId> <floor> <mapX> <mapY> <exact 0/1>
BOSSEND <map> <difficulty> <count>
PATHPT <index> <x> <y> <z>
PATHEND <count> <ok|partial|none>
MAPPT <id> <index> <mapX> <mapY> <zone>
MAPEND <id> <count> <ok|partial|none>
FOUND <x> <y> <z> <name>
NOTFOUND <name>
```

- `x y z` are world coordinates in yards, `facing` is in radians (the same as `GetPlayerFacing()`).
- `mapX mapY` are 0-100 map coordinates, otherwise `-`: the zone map, or inside an instance the dungeon map
  floor when dungeon maps are loaded. `worldMapAreaId` and `floor` are what `GetCurrentMapAreaID()` and
  `GetCurrentMapDungeonLevel()` give there (protocol 2; protocol 1 ended after `mapY`).
- `state` is 0 open, 1 done, 2 friendly to you: a boss of a faction friendly to the player, who cannot fight
  it (the Lost Dwarves in Uldaman for the Alliance), so its encounter never ends for them. Pass it by.
- `BOSSMAP` puts a boss on the dungeon map; `exact 0` means its floor is guessed from the outlines.
- A boss is found by its encounter's credit creature, or else by a spawn with the encounter's name (Valithria
  Dreamwalker, credited by a spell). It has no position (`-`) when it is summoned during the fight (Sindragosa)
  or is no single creature (Icecrown Gunship Battle).
- The stream is forgotten at logout; send `POS` again after login or `/reload`.

To point an arrow at a boss, use the world coordinates directly: the angle to the target is
`atan2(bossY - y, bossX - x)`, compared with `facing`. In WoW world coordinates +x is north and +y is west.

## License

GNU General Public License v2.0, the same as AzerothCore. See [LICENSE](LICENSE).
