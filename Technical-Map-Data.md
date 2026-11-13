[English](Technical-Map-Data) | [Deutsch](Technical-Map-Data-de)

# Technical Map Data

This page describes the files in the `Forever` folder of the repository: folder structure, coordinates and identifiers, the format of the four file kinds, how zones are joined, and how an addon can use the data. All examples are taken from the real files (long number lists are shortened with `...`). Back to the [Home](Home) page; the consumer side is described in [Technical Demo Addon](Technical-Demo-Addon).

**Contents:** [1 Folder layout](#1-folder-layout) · [2 Coordinates, units, identifiers](#2-coordinates-units-and-identifiers) · [3 Loading](#3-how-the-files-are-loaded) · [4 index.lua](#4-indexlua--continent-index-and-seams) · [5 navdata.lua](#5-navdatalua--the-waypoint-network) · [6 logical_targets.lua](#6-logical_targetslua--npcs-creatures-and-objects) · [7 dyn_targets.lua](#7-dyn_targetslua--transit-zone-crossings-and-fishing-spots) · [8 Zone crossings](#8-zone-crossings-in-general) · [9 Using the data](#9-using-the-data-load-bind-route-guide) · [10 Guarantees](#10-quality-guarantees) · [11 Versions](#11-versions-and-exchanging-data) · [12 Limitations](#12-limitations)

## 1. Folder layout

```
Forever/
  DeeprunTram/      index.lua  and one zone folder (Deeprun Tram)
  EasternKingdoms/  index.lua  and 26 zone folders
  Kalimdor/         index.lua  and 23 zone folders
  ZephrasIsle/      index.lua  and one zone folder (Zephras Isle)
```

Every zone folder, for example `Forever/Kalimdor/Teldrassil/`, holds the same three files:

| File | Content |
| --- | --- |
| `navdata.lua` | the waypoint network: waypoints, links, attachment cells, extras |
| `logical_targets.lua` | NPCs, creatures and game objects (compact format 2) |
| `dyn_targets.lua` | transit facilities, zone crossings, fishing spots and cave centre points |

In total there are 157 files (126.5 MB). A "continent" in this layout is one folder with one `index.lua`. Eastern Kingdoms is native map 0 and Kalimdor is native map 1. The Deeprun Tram (native map 369) and Zephras Isle (native map 2991) have maps of their own and are therefore continents with a single zone each.

Zone folders are named after the English zone name without spaces or punctuation (`TheBarrens`, `UnGoroCrater`, `Shendralas`). The folder name is not always identical to the display name: Stormwind City is the folder `Stormwind`, Elwynn Forest is `Elwynn`. The authoritative link between folder and zone is the field `dir` in the continent index. All three zone files are always present; a zone without transit points, fishing spots and cave centre points has a `dyn_targets.lua` with a short target list.

The zone ID (the number used by the data) and the folder of every zone:

```
EasternKingdoms (native map 0)
   27 DunMorogh          1416 AlteracMountains    1417 ArathiHighlands     1418 Badlands
   18 TirisfalGlades     1419 BlastedLands        1428 BurningSteppes      1430 DeadwindPass
   37 Elwynn             1431 Duskwood            1423 EasternPlaguelands  1424 HillsbradFoothills
   84 Stormwind          1432 LochModan           1427 SearingGorge        1421 SilverpineForest
   49 RedridgeMountains  1434 StranglethornVale   1435 SwampofSorrows      1425 TheHinterlands
   52 Westfall           1422 WesternPlaguelands  1437 Wetlands            2548 Riverglades
   87 Ironforge          1458 Undercity

Kalimdor (native map 1)
    1 Durotar            1413 TheBarrens          1439 Darkshore           1440 Ashenvale
    7 Mulgore            1441 ThousandNeedles     1442 StonetalonMountains 1443 Desolace
   57 Teldrassil         1444 Feralas             1445 DustwallowMarsh     1446 Tanaris
 1447 Azshara            1448 Felwood             1449 UnGoroCrater        1450 Moonglade
 1451 Silithus           1452 Winterspring        1454 Orgrimmar           1456 ThunderBluff
 1457 Darnassus          2482 MountHyjal          2652 Shendralas

DeeprunTram (native map 369)       499 DeeprunTram
ZephrasIsle (native map 2991)     2521 ZephrasIsle
```

## 2. Coordinates, units and identifiers

**Units.** All lengths are in yards. All coordinates are world coordinates of the game client; there is no zone-local or map-relative coordinate system anywhere in the files.

**Axes.** `x` grows to the north, `y` grows to the west, `z` is the height. Every coordinate is a triple (x, y, z). Positions are only meaningful together with the native map ID of the file they come from: 0 for Eastern Kingdoms, 1 for Kalimdor, 369 for the Deeprun Tram and 2991 for Zephras Isle.

**Precision.** Waypoint coordinates are stored with a resolution of 0.1 yard (as integers, see section 5). Targets carry up to three decimals.

**Normalised map positions.** The game's world map reports positions as fractions (nx, ny) from 0 to 1, with nx growing from left to right and ny from top to bottom. The index gives the world rectangle of each map (`worldBoxes`, section 4), and the conversion is:

```
x = xmax - ny * (xmax - xmin)        -- map top to bottom runs along the north axis
y = ymax - nx * (ymax - ymin)        -- map left to right runs along the west axis
```

**Identifiers.**

| Name | Meaning |
| --- | --- |
| `mapId` / `nativeMapId` | Native map of the world: 0, 1, 369 or 2991. |
| `zoneId` | One zone of the data set. It is the UiMap ID of the zone's map (84 for Stormwind City, 1416 for Alterac Mountains) and always one of the keys of the zone's `uiMaps` in the index. The files are keyed by it. |
| `uiMaps` | All UiMap IDs that belong to a zone (the zone map itself and, for some zones, further maps). Each has its own world box. |
| `nameAreaId` | Where present, the AreaTable ID of a place; the client turns it into a localised place name (section 7). |
| `entry` | Numeric template ID of a creature or object. |
| waypoint ID | Index of the waypoint inside its zone file, counted from 0 in file order ("local ID"). The global ID that the index and the actions use is `zoneId * 10,000,000 + local ID`. Example: waypoint 40 of Tirisfal Glades (zone 18) is 180000040; waypoint 18748 of Silverpine Forest (zone 1421) is 14210018748. |
| virtual IDs | A route searcher typically also creates temporary virtual points (start, target, points on a link). The demo addon numbers them from 10^12 upward. They are never stored in a file. |
| seam ID | `1000 * (zone ID of the zone that owns the GATEWAY end) + running number`, for example 18001 or 1457003 (section 4). |

Waypoint and seam IDs are stable only for one release of a zone. When a zone is updated, its waypoint numbers change. Never save them (for example in saved variables) across data updates; save coordinates instead. All Lua files are UTF-8.

## 3. How the files are loaded

Every `.lua` file is plain Lua that only assigns global tables. Besides the assignments there is no code except the `table.concat` calls that join long strings and small wrapper functions. There is no external dependency and no compression format. The files are meant to be listed in an addon's `.toc` file and loaded all at once when the game starts; the demo addon does this. The zone data stays compact (long strings and number lists) until a zone is decoded, which a consumer should do on demand (section 9).

```
maps/<Continent>/index.lua                   WVN7Index["<Continent>"] = { mapId, zones }
maps/<Continent>/<Zone>/navdata.lua          WVN7[zoneId]        = W    (raw tables, section 5)
maps/<Continent>/<Zone>/logical_targets.lua  WVN7Logical[zoneId] = { ..., classes = {...}, targets = {...} }
maps/<Continent>/<Zone>/dyn_targets.lua      WVN7Dyn[zoneId]     = { ..., targets = {...} }
```

Each file creates its global table when it does not exist yet (`WVN7 = WVN7 or {}`), so the load order of the files does not matter. A zone can be loaded without its neighbours, but a route that crosses a zone border needs the seams of the index and the navdata of both zones.

## 4. index.lua – continent index and seams

The index of a continent lists its zones and holds the seams, the connections between neighbouring zones. A shortened entry (Tirisfal Glades):

```lua
WVN7Index["EasternKingdoms"] = {mapId=0,zones={
[18]={name="Tirisfal Glades",dir="TirisfalGlades",zoneId=18,base=180000000,nativeMapId=0,
  instance=false,uiMaps={[1420]=true,[18]=true,[465]=true},
  worldBoxes={[1420]={xmin=825.0,xmax=3837.5,ymin=-1485.42,ymax=3033.33}, ...},
  files={"navdata.lua","logical_targets.lua","dyn_targets.lua"},
  fingerprint="37E114DA...299C1D0",
  seams={{a=180001578,bz=1421,bl=267148,bt=110,cost=0.2,id=18001,bref="link",
          bp={1612.0,1971.3,178.4}}, ...}}, ...}}
```

**Fields of a zone entry**

| Field | Meaning |
| --- | --- |
| `name`, `dir`, `zoneId` | English display name, folder name, zone ID (the key of the entry). |
| `base` | `zoneId * 10,000,000`, the offset of the global waypoint IDs of the zone. |
| `nativeMapId` | The native map the zone lives on. Equal to the `mapId` of the continent. |
| `instance` | `true` for the Deeprun Tram (a map of its own entered by a trigger), `false` for all open-world zones, including Zephras Isle. |
| `uiMaps` | The set of UiMap IDs of the zone. |
| `worldBoxes` | For each UiMap ID the rectangle `{xmin,xmax,ymin,ymax}` in world coordinates that the map covers. Used to turn the map position of the player into world coordinates (section 2) and to find the candidate zones of a point. Boxes of neighbouring zones overlap, and boxes of different native maps overlap too (continent and island), so restrict the candidates to the native map you are on. |
| `nativeWorldBox` | Only the Deeprun Tram: the box `{xmin,xmax,ymin,ymax}` of the network of the instance. Use it as a plausibility check on player positions; the maps listed in `uiMaps` cover only part of the tunnel. |
| `files` | The three files of the zone. |
| `fingerprint` | 64 hex characters identifying this release of the zone. The same value stands in the header of the zone's `navdata.lua`, which lets a consumer verify that an index and a zone file belong together (they match for all 51 zones). |
| `seams` | The seam records that this zone's entry holds (see below). Many entries hold none. |

**What a seam is.** A seam is a short connection between two waypoint positions on the two sides of a zone border. Walking across the border means walking along the seam. A seam record has these fields:

| Field | Meaning |
| --- | --- |
| `id` | The seam ID: `1000 * (zone ID of the zone that owns the GATEWAY end) + running number`. All IDs are unique in the data set. |
| `cost` | Length in yards of the connection (median 0.7 yd on land and 6.0 yd across water). |
| `water` | `true` when the seam is a swimming connection. Treat it with the swimming cost factor. |
| `a`, `b` | Global waypoint ID of that end, when the end is a waypoint. |
| `az`, `al`, `at` | When end a lies on a link instead of at a waypoint: the zone ID, the link number (counted from 0 in the order of section 5) and the position `t` (1 to 255; the end lies `t/256` of the way from the link's start waypoint to its end waypoint). |
| `bz`, `bl`, `bt` | The same for end b. |
| `aref` | Present when end a is an existing part of the network and not a GATEWAY waypoint: `"node"` or `"link"`. `bref` is the same for end b. |
| `ap`, `bp` | The position `{x,y,z}` of the end. It is given for every end that carries `aref` or `bref`. |

Exactly one end of every seam is a dedicated waypoint with the GATEWAY code (it has neither `aref` nor `ap`). It lists the seam ID in its `seams` extra (section 5). The other end is either an ordinary waypoint of the neighbouring zone (`"node"`) or a point on one of its links (`"link"`). This holds for all 3,042 seams: 1,046 ends are waypoints and 1,996 ends are link points.

**Seams are stored once.** Every border crossing is stored exactly once, in the `seams` list of the zone with the smaller zone ID of the pair, with that zone as end a. Which of the two ends is the GATEWAY waypoint varies: for 1,457 seams it is end a, for the other 1,585 it is end b.

**Seams are symmetric in use.** A seam can be walked in both directions. To find every seam of a zone, a consumer has to look at the seam lists of all zones of the continent, not just at the list of the zone itself. Example: the 25 seams between Elwynn Forest (37) and Stormwind City (84) are all kept in the entry of zone 37; the entry of zone 84 holds none.

**A worked example.** Seam 18001 joins Tirisfal Glades and Silverpine Forest. End a is the GATEWAY waypoint 180001578, which is waypoint 1578 of zone 18, at (1612.0, 1971.3, 178.6). End b is a point on link 267148 of zone 1421 at t = 110 of 256 between the link's two waypoints (28940 and 28944 there), at (1612.0, 1971.3, 178.4). The connection is 0.2 yd long. In the `navdata.lua` of Tirisfal Glades, waypoint 1578 carries the GATEWAY code (64), and its extra reads `seams={37,18005,20,18007,5,18008,...,691,18001,...}`: the pairs are (waypoint delta, seam ID), so the running sum of the deltas is 887 before the pair `691, 18001` and 887 + 691 = 1578 carries seam 18001. A router that wants to cross creates a temporary waypoint on link 267148 at t/256, connects it to waypoint 180001578 with the seam cost, and also connects it to both ends of the link (subject to the link's direction).

The pair Teldrassil (57) and Darnassus (1457) shows both variants in the index entry of zone 57 (shortened):

```lua
{a=570013248,bz=1457,bl=19726,bt=170,cost=0.1,id=57001,bref="link",bp={9981.9,1988.0,1328.2}},
{b=14570002731,az=57,al=106811,at=74,cost=0.9,id=1457001,aref="link",ap={9932.9,2001.8,1343.6}},
```

In seam 57001 the GATEWAY waypoint belongs to Teldrassil (zone 57, end a); in seam 1457001 it belongs to Darnassus (zone 1457, end b), so the ID starts with 1457.

**How a consumer should treat seams.** The index is data to check, not to trust blindly. The demo addon verifies that the GATEWAY end has the GATEWAY code and lists the seam ID, that a node end lies within 0.06 yd of the stated position, and that a link end exists, has `t` in 1 to 255 and lies at the stated position. A seam that fails a check is ignored (fail closed). The seams of this data set pass these checks.

## 5. navdata.lua – the waypoint network

**What the file contains**

- Waypoints with a position, an area type, a set of codes (what the waypoint is for) and an arrival radius. Each waypoint is a possible steering target for the player.
- Links between waypoints. A link is a straight line, is a checked walkable connection, and has a flag set and a direction.
- Attachment cells: a world-aligned grid per zone that ties any position to the network.
- Extras: gate half widths, branch points, seam IDs, capture records of transit facilities, and the actions (transit links).
- Optionally the faction marking `W.factions`.

Link costs are not stored. The length of a link is computed from the coordinates when the zone is decoded.

**Waypoint area types**

| Area | Count | Meaning |
| --- | ---: | --- |
| OPEN (0) | 14,228 | Open terrain: wide, free land that is not otherwise special. Links tend to be long. |
| FINE (1) | 1,331,456 | Everything else that can be walked: buildings, bridges, stairs, caves, jetties, tree houses, narrow passages. Links are short and the route is precise. |
| WATER (2) | 47,200 | Water that is at least 1.5 yd deep, where the player swims. |

**Waypoint codes** (bits; one waypoint can carry several)

| Bit value | Name | Count | Meaning |
| ---: | --- | ---: | --- |
| 1 | CORNER | 909,953 | A bend of a route. |
| 2 | GATE | 168,203 | A door, bridge head, cave mouth or foot of a staircase: a place where open and fine terrain meet. Every GATE waypoint has a stored half width. |
| 4 | ROAD | 21,562 | Junction, end or bend of a road. |
| 8 | EXIT | 8,457 | A place to leave the water, with a directed exit link. |
| 16 | LAYER | 731 | A stairs foot or head, end of a ramp, change of floor. |
| 32 | ACTION | 99 | Transit, portal, boarding, trigger. Always comes with an extra record. |
| 64 | GATEWAY | 2,922 | One end of a seam to a neighbouring zone. |
| 128 | TARGET | 124,370 | The access point of a target: the waypoint of the target itself, the fixed node of section 6 (a waypoint can carry this bit together with others). |
| 256 | COVERAGE | 153,451 | A waypoint that only exists to cover open areas. |
| 512 | BRANCH | 4,499 | The point where a branch attaches in the middle of a link; the link is split there. |

**Link flags** (bits) and direction

| Flag | Meaning |
| ---: | --- |
| 1 | road: the link runs on a road (545,344 links) |
| 2 | water exit: the link leads from water to land (4,211) |
| 4 | fine: a link in fine terrain (8,953,500) |
| 8 | swimming: a link through water (64,698) |

Every link also has a direction: 0 both ways, 1 only from its first to its second waypoint, 2 only the opposite way. 99.99 % of the links are two-way (12,743,228); 1,019 run only forward and 621 only backward.

**File structure.** A `navdata.lua` file consists of a header, a registration line, the optional faction line and one block per field. The beginning of the Darnassus file (the code dictionary is shortened):

```lua
local W = {version=7,zoneId=1457,mapId=1,prototype=0,nodeCount=7057,linkCount=64875,
  cellCount=4020,fingerprint="DF88A23F...64DF5E5",codes={
1025,9217,1026,9218,1280,1152,9472,6145,9344,14337,1028,14344,1032,9224,...
},radii={
5,6,10,12,20,25,40,50
}}
WVN7 = WVN7 or {}
WVN7[1457] = W
W.factions = {alliance={0,7056}}
;(function() W.x = {
97510,-150,-13,7,1,0,2,0,2,16,-1,-5,3,-101,-3,6,-34,122,...
} end)()
;(function() W.y = { ... } end)()
```

Each field sits in its own function, so that no single Lua function exceeds the limit on the number of constants. Number lists are written as `{a,b,c,...}`; character fields are written either as one string or as `table.concat({"...","...",...})` of string pieces of at most 60,000 characters. The fields are `x y z c s lo lt lf e` (waypoints, links, extras) and `cx cy cz ch cc cl an ar aq` (cells).

| Header value | Meaning |
| --- | --- |
| `version` | The format version. Always 7. |
| `zoneId`, `mapId` | The zone ID and its native map. |
| `prototype` | Always 0. |
| `nodeCount`, `linkCount`, `cellCount` | Number of waypoints, links and cells. A decoder uses them to validate the field lengths. |
| `fingerprint` | See section 4. |
| `codes` | The code dictionary of this zone (see below), at most 92 entries (the largest dictionary has 80 entries). |
| `radii` | The arrival radii used in the zone in units of 0.1 yd. The values used are 5, 6, 10, 12, 20, 25, 40 and 50 (0.5 to 5 yd); a zone uses at most 8 of them. |

**Encoding.** Character fields use an alphabet of 92 printable ASCII characters: 0x21 to 0x7E without the double quote (0x22) and the backslash (0x5C). The value of a character is its position in that alphabet (`!` = 0, `#` = 1, `$` = 2, `%` = 3, `&` = 4, `'` = 5, `(` = 6, ...). A number that needs more than one character is written as base-92 digits, most significant first.

```lua
local ALPHABET = {}
do
  local i = 0
  for b = 33, 126 do
    if b ~= 34 and b ~= 92 then ALPHABET[b] = i; i = i + 1 end
  end
end
local function value(str, i) return ALPHABET[str:byte(i)] end
```

**Waypoints**, in file order (the order is spatially coherent, which keeps the deltas small, and has no other meaning). Waypoint i is the i-th element of every per-waypoint field.

| Field | Meaning |
| --- | --- |
| `x`, `y`, `z` | Position as integers in 0.1 yd. Each value is the difference to the previous waypoint (the first one is absolute), so the position is the running sum divided by 10. |
| `c` | One character per waypoint: an index into the code dictionary `codes`. |
| `s` | One character per waypoint: the layer index. It is 0 everywhere in the shipped files. |
| `lo` | One character per waypoint: the number of links that start at this waypoint. |
| `lt`, `lf` | Per link (see below). |
| `e` | Extras, sparse (see below). |

```lua
local x, sum = {}, 0
for i = 1, #W.x do sum = sum + W.x[i]; x[i] = sum / 10 end   -- the same for y and z
```

**The code dictionary.** A dictionary entry is a number made of four parts:

```
value = bits + 1024 * area + 4096 * radiusClass + 1048576 * noExit
```

`bits` is the sum of the code bits above; `area` is 0 OPEN, 1 FINE or 2 WATER; `radiusClass` is an index into `radii` and gives the arrival radius of the waypoint (the distance at which the player counts as having reached it); `noExit` is 1 on a water waypoint whose body of water has no checked exit (2,872 waypoints). A router should not offer such a waypoint as an alternative start.

**Links** (compressed sparse rows). Links are stored once per pair, from the waypoint with the lower index u to the one with the higher index v (u < v), ordered by u. The number of a link is its position in the `lt` list, counted from 0.

| Field | Meaning |
| --- | --- |
| `lo` | How many links start at each waypoint. Reading `lt` from the top, the first `lo[0]` links start at waypoint 0, the next `lo[1]` at waypoint 1, and so on. |
| `lt` | For each link: v - u (a positive number). So the link starts at u and ends at u + lt. |
| `lf` | One character per link: `direction * 16 + flags`. |

```lua
local k = 0
for u = 0, n - 1 do
  for _ = 1, value(W.lo, u + 1) do
    k = k + 1
    local v = u + W.lt[k]
    local code = value(W.lf, k)
    local direction, flags = math.floor(code / 16), code % 16
    -- link k-1 (0-based) joins waypoint u and v
  end
end
```

**Cells** (the attachment grid), in a second list of fields indexed by cell number:

| Field | Meaning |
| --- | --- |
| `cx`, `cy` | The origin of the cell in units of 8 yd, as differences to the previous cell. The origin is the corner with the smallest x and y; multiply by 8 to get yards. |
| `cz`, `ch` | The vertical band of the cell: `cz` is the middle in 0.1 yd (difference to the previous cell), `ch` the half height of the band in 0.1 yd. |
| `cc` | The cell class, one character: 0 = OPEN (16 yd square), 1 = FINE (8 yd square), 2 = WATER (32 yd square). |
| `cl` | The layer of the cell, one character. Always 0 in the shipped files. |
| `an` | One character per cell: how many attachments the cell has (up to 6 in the shipped files). |
| `ar` | One number per attachment: a running sum of differences, never reset between cells. A value of 0 or more is a waypoint (its local ID). A negative value v encodes a point on a link: with n = -v, the link is `floor(n / 256)` (counted from 0) and the point lies at `t = n mod 256` of 256 along the link, from its start waypoint u to its end waypoint v. |
| `aq` | Three characters per attachment: a 16-bit mask as three base-92 digits. The cell is divided into a 4 x 4 raster of fields; bit `4*fy + fx` belongs to the field with `fx = floor((x - cellX) / (size / 4))` and `fy = floor((y - cellY) / (size / 4))`. A set bit says that from a position in that field the attachment can be reached directly. |

Almost every cell has at least one attachment (4,694 of the 900,638 cells have none). The number of cells in the shipped files: 641,176 OPEN, 151,142 FINE, 108,320 WATER.

**Extras** (field `e`). A table with these optional keys:

| Key | Meaning |
| --- | --- |
| `gates` | The half width of the passage at a GATE waypoint. Pairs `{idDelta, halfWidth}`: the waypoint ID as a running sum of deltas, the half width in 0.1 yd. |
| `branches` | For a BRANCH waypoint, the two neighbours that belong to the two halves of the same split link. Triples `{idDelta, neighbour1 - id, neighbour2 - id}`. A route that walks straight through both halves does not need to turn there. |
| `seams` | The seams that end at a GATEWAY waypoint. Pairs `{idDelta, seamId}`; a waypoint with several seams repeats with delta 0. The seam itself is in the index. |
| `captures` | A list of records for the transit facilities of the zone (below). |
| `actions` | A list of directed transit links (below). |

The keys occur as follows: `gates` and `branches` in 51 zones, `seams` in 49 zones, `captures` in 26 zones, `actions` in 12 zones.

**Actions** (`e.actions`). Each action is a directed link from a waypoint of this zone to a waypoint of the same or another zone. There are 52 in the data: 38 lift, 4 tram, 7 portal, 1 wind_bridge, 1 dive and 1 surface.

| Field | Meaning |
| --- | --- |
| `id`, `kind` | An identifier, and the kind: `"tram"`, `"lift"` (elevator), `"portal"`, `"dive"` or `"surface"` (the two directions of the dive transition) or `"wind_bridge"` (the Wind Bridge of Zephras Isle). |
| `from` | Local waypoint ID of the start (an ACTION waypoint). |
| `to`, `toZone`, `toMapId` | Global waypoint ID of the destination, its zone and its native map. |
| `cost` | The cost of the action in yards; a search uses it like the length of a link. |
| `activation` | `{mode, proof, verified}`. `mode` is `"walk_into_volume"` (the player triggers the action by walking into a volume: most portals and the tram entrances), `"board"` (the player boards a moving platform: the elevators), `"click"` (the player interacts with a portal object that is no trigger: the three portals of Zephras Isle), `"wait_for_signal"` (the player waits at the start until the signal of the Wind Bridge and then steps into the wind current), `"dive"` or `"surface"`. |
| `arrival` | How the arrival is recognised: `"transport_stop_volume"` (38 actions), `"same_map_distinct_volume"` (10) or `"native_map_volume"` (4). |
| `sourceVolume`, `arrivalVolume` | Volume where the action starts and where the traveller arrives: a sphere `{type="sphere",radius,x,y,z}` or an oriented box `{type="oriented_box",half_x,half_y,half_z,yaw_radians,x,y,z}`. |
| `conditions` | `{status="unconditional", proof=...}`. All actions in the data are unconditional. |
| `timing` | `{timeout_seconds}`: the time limit of the action. For rides it is a full cycle of the vehicle, for walk-in actions 30 seconds. The Wind Bridge has `{no_time_limit=true}` instead: the wait for the signal is not limited. |
| `faction` | On the two arrival variants of the Valanaar portal: `"alliance"` or `"horde"`. An action with a faction is meant for the players of that faction only. |
| `approximate` | `true` on the four actions of Zephras Isle: their positions are estimates. |

A portal action of Teldrassil (the proof texts are replaced by `...`):

```lua
{["activation"]={["mode"]="walk_into_volume",["proof"]="...",["verified"]=true},
 ["arrival"]={["mode"]="same_map_distinct_volume",["proof"]="..."},
 ["arrivalVolume"]={["radius"]=10.0,["type"]="sphere",["x"]=9945.13,["y"]=2616.89,["z"]=1316.46},
 ["conditions"]={["proof"]="...",["status"]="unconditional"},
 ["cost"]=6.2,["from"]=943,["id"]="portal:areatrigger:542",["kind"]="portal",
 ["sourceVolume"]={["radius"]=10.0,["type"]="sphere",["x"]=8799.41,["y"]=969.787,["z"]=30.2409},
 ["timing"]={["timeout_seconds"]=30.0},["to"]=14570003947,["toMapId"]=1,["toZone"]=1457}
```

**Capture records** (`e.captures`). One record for every transit facility that is tied to an ACTION waypoint (all facilities except the dungeon entrances), describing where and how the player stands. `"waiting"` records of elevator platforms carry `x, y, z`, `waitingRadius` (at most 2 yd), `interactionMode` (`"manual_wait"`) and `boardingHintStatus`. The `"waiting"` and `"onboard"` records of docks carry only the role, the native map and `x, y, z`. `"entrance"` and `"exit"` records for walk-in triggers carry `activationMode` (`"walk_into_trigger"`), the point to walk from (`activationPreX/Y/Z`) and `activationCaptureRadius`. The records of the zone repeat the facility data of the matching `dyn_targets.lua` entries (section 7).

**Faction marking** (`W.factions`). Right after the registration line a zone may carry one extra statement. It marks the waypoints that belong to an outpost or capital city of one faction, so that a router can keep a player of the other faction out of hostile towns:

- `horde`: the waypoints of Horde outposts and cities (hostile for Alliance players)
- `alliance`: the waypoints of Alliance outposts and cities (hostile for Horde players)

Each list holds waypoint number ranges as pairs `{gap, length - 1, gap, length - 1, ...}`. Waypoint numbers are 0-based and the ranges ascend: the first range starts at its gap, every further range starts at (end of the previous range + 1 + gap) and covers `length` waypoints. Example: `horde={12,3,40,7}` marks the waypoints 12 to 15 and 56 to 63. Waypoints in no range are neutral (Booty Bay, Ratchet, Gadgetzan and the open land). A zone without `W.factions` is neutral (10 zones), and a capital city is one range over all its waypoints: Darnassus has `alliance={0,5069}`, i.e. all 5070 waypoints. The Deeprun Tram counts as Alliance. The statement is not part of the fingerprint; a consumer that does not know it can ignore it.

**A worked example: decoding the beginning of the Darnassus zone**

The first numbers of `W.x` are 97510, -150, -13; those of `W.y` are 23965, 195, 385; those of `W.z` are 13137, 0, 0.

```
waypoint 0 = ( 9751.0, 2396.5, 1313.7)     97510 / 10, 23965 / 10, 13137 / 10
waypoint 1 = ( 9736.0, 2416.0, 1313.7)     (97510-150) / 10, (23965+195) / 10, (13137+0) / 10
waypoint 2 = ( 9734.7, 2454.5, 1313.7)
```

`W.c` begins `05-+++)+`. The character `0` has the value 14; the dictionary begins `1025, 9217, 1026, 9218, ...`, and entry 14 (counted from 0) is 6152 = 8 + 1024 * 2 + 4096 * 1. So waypoint 0 carries the code EXIT (8), lies in WATER (area 2) and has radius class 1, which is 6 in `radii`, i.e. an arrival radius of 0.6 yd. Waypoint 1 has the character `5` = 19 and the code 1054976 = 256 + 1024 * 2 + 4096 * 1 + 1048576 * 1: COVERAGE, WATER, 0.6 yd, and no verified exit (`noExit`).

`W.lo` begins `&!'#$###`: the values are 4, 0, 5, 1, 2, 1, 1, 1, so waypoint 0 has 4 links and waypoint 1 has none that start there. `W.lt` begins 52, 53, 73, 2398, 1: link 0 joins waypoint 0 and waypoint 52, link 1 joins 0 and 53, link 2 joins 0 and 73, link 3 joins 0 and 2398. `W.lf` begins `***,`: `*` has the value 8, i.e. direction 0 (both ways) with flag 8 (swimming); `,` has the value 10 = flags 2 + 8 (water exit, swimming).

The first two cells: `cx = 1190, -6` (the second cell: 1184), `cy = 296, 4` (300), `cz = 13506, 434` (13940), `ch = 1, 11`, `cc = "!!"` (both 0) and `an = "!$"` (0 and 2 attachments). The first cell has no attachment. The second cell has its origin at (1184 * 8, 300 * 8) = (9472, 2400) yd, the middle height 1394.0 yd with a half height of 1.1 yd (band 1392.9 to 1395.1), class 0 means OPEN, a 16 yd square, and it has two attachments. The first values of `W.ar` are 93 and 10: the attachments are waypoint 93 and waypoint 93 + 10 = 103. The first three characters of `W.aq` are `%s2`, i.e. (3 * 92 + 80) * 92 + 16 = 32768 = 0x8000, so the first attachment serves only field 15 (the fourth field of the fourth row) of the 4 x 4 raster. The first link attachment in this file is the seventh one: the running sum of `ar` reaches -33888 there, which decodes to link 132 at t = 96 of 256.

## 6. logical_targets.lua – NPCs, creatures and objects

The file defines the catalogue of the targets of one zone in a compact form (format 2) that keeps the constants of the file once in the header and what targets of one kind share once per class, so that a target itself is one short line. The beginning of the Darnassus catalogue (hash values shortened):

```lua
local LogicalTargets = {format=2,schema=1,layer="logical",zoneId=1457,coordinateSpace="world",
  nativeMapId=1,availability="static",sourceSha256="7D84...606F",
  navFingerprint="DF88...DF5E5",payloadSha256="EE92...F0FB"}
LogicalTargets.classes = {
{"npc","quest_giver",15351,"Alliance Brigadier General","Brigadegeneral der Allianz"},
{"creature","npc_or_mob",14602,"Swift Stormsaber","Schneller Sturmsäbler"},
{"npc","auctioneer",8723,"Auctioneer Golothas","Auktionator Golothas"},
{"npc","quest_giver",14378,"Huntress Skymane","Jägerin Skymane",a="possible_spawn"},
...
}
LogicalTargets.targets = {
{"creature_49852",1,9997.07,2324.49,1330.87},
{"creature_46180",2,10132.9,2527.95,1325.16},
{"creature_46190",3,9856.97,2343.12,1321.67},
{"creature_46223",12,9938.84,2521.53,1317.66,n=3797},
{"...",163,10062.38,2515.98,l={1314.867,1320.4}},
...
}
WVN7Logical = WVN7Logical or {}
WVN7Logical[1457] = LogicalTargets
```

**Header fields**

| Field | Meaning |
| --- | --- |
| `format` | 2: the compact form described here, the only form of logical catalogues. A consumer should refuse a file with another format number. |
| `schema` | The version of the target contract. Currently 1. |
| `layer` | `"logical"` (the dynamic catalogue says `"dyn"`). |
| `zoneId` | The zone ID. |
| `coordinateSpace` | `"world"`: positions are in world coordinates (section 2). It holds for every target of the file. |
| `nativeMapId` | The native map of the zone (0, 1, 369 or 2991). It holds for every target. |
| `availability` | The default availability of a class (`"static"`), see below. |
| `navFingerprint` | Present when rows carry node numbers (field `n` below): the fingerprint of the `navdata.lua` that the numbers belong to (the value of the fingerprint in its header). A consumer uses `n` only when the loaded zone has this fingerprint. |
| `payloadSha256`, `sourceSha256` | Hash values that identify the content of the file. A consumer can ignore them. |

All 51 files carry `format=2`, `schema=1`, `layer="logical"`, `coordinateSpace="world"` and `availability="static"`.

**classes: what the targets of one population share.** A class is a list; the position says what a value is.

| Position | Name | Meaning |
| --- | --- | --- |
| [1] | kind | `"npc"`, `"mob"`, `"creature"`, `"gameobject"`, `"herb"`, `"mining"`, `"mailbox"`, `"search_area"` or `"transit_facility"` (the kinds in the data; a consumer should also accept `"live"`, which does not occur). npc, mob and creature are spawns of a creature (an NPC, a mob, a creature without a known role); gameobject, herb, mining and mailbox are spawns of a game object (herb: a herb node, mining: an ore vein). `search_area` is the position of a quest objective that has no creature or object (category `quest_explore`; the name is the text of the objective; the position is the centre of the area). `transit_facility` is a dungeon entrance that has only an approximate position (category `dungeon`; the exact entrances are in `dyn_targets.lua`, section 7). Two targets with the same kind group and the same entry are the same population. The 124,699 targets are 45,649 mob, 18,539 creature, 14,612 npc, 12,057 gameobject, 19,020 herb, 14,614 mining, 56 mailbox, 147 search_area and 5 transit_facility targets. |
| [2] | category | One English category key, or a list of keys. The ones in use are listed below. Localise them in the consumer. |
| [3] | entry | The template ID of the creature or object. Several targets with the same entry are different spawns of the same kind (for example all the boars of a zone); a list that shows names should usually fold them into one line. |
| [4] | nameEn | The English name. |
| [5] | nameDe | The German name; absent when no separate German name is known or the name is the same in both languages (3,131 of 13,013 classes). |
| `a` | availability | The availability when it is not the default of the header: `"possible_spawn"` for a placement that need not be occupied at any moment (random or pooled spawns, a single unconfirmed observation). 67,112 targets are `possible_spawn`. |

**Categories in use** (a target counts once per key it carries): `npc_or_mob` (74,689), `herb` (19,020), `ore` (14,614), `chest` (7,121), `quest_giver` (2,880), `object` (2,600), `object_type_25` (1,444), `vendor` (1,356), `trainer` (627), `interaction_object` (271), `quest_item` (238), `quest_explore` (147), `anvil` (203), `spirit_healer` (84), `forge` (79), `innkeeper` (73), `flight_master` (61), `mailbox` (56), `stable_master` (44), `banker` (43), `auctioneer` (30), `object_type_11` (19), `dungeon` (5) and `object_type_29` (2). `herb` is the category of the kind `herb`, `ore` that of the kind `mining`. Generic keys have the form `object_type_N`.

**targets: one line per target**

| Position | Meaning |
| --- | --- |
| [1] id | Unique ID within the zone, for example `"creature_1079"` or `"gameobject_18807"`. IDs have further forms; treat an ID as an opaque string. |
| [2] class | The index (starting at 1) into `classes`. |
| [3] x, [4] y | World position in yards. |
| [5] z | The height. If the height is not known, `z` is absent (never 0; 0 is a height). A consumer treats "no z" as height unknown. |
| `l` | Present instead of `z` when a target without a known height lies over several walkable floors: a list of the floor heights, lowest first (2,367 targets). The consumer has to find out which floor is meant. The demo addon asks the player only where the player has a choice: when at least two of the floors can be reached from the start; with one reachable floor the route goes there without a question, and a known height inside one floor decides without a question. |
| `p` | `true` for an approximate target: it has no waypoint of its own (132 targets, 0.1 %). |
| `n` | The fixed node of the target (see below): the number of a waypoint in `navdata.lua` of the zone (zone base + `n` is the global waypoint ID); for a target with levels (`l`) a list as long as `l`, with `false` for a level that has no node. Present only where the node cannot be found by the coordinates (6,535 targets). |

A target carries no distance to the network. The data tells where the target is, and it tells the target's node (below); where the player enters the network to reach a target without a node is decided when the addon binds it (section 9). The field `r` (radius of an area target) is part of the format but does not occur in the shipped files. The field `s` (search aliases) occurs only in the classes of the 5 dungeon entrances of kind `transit_facility`, which also carry `nk`, `nm` and `np` (the spoken name as in section 7).

**The fixed node of a target.** Every target that has a position the player can reach has a waypoint of its own on its access point (the reachable ground nearest to the target within 5 yd and the height tolerance), linked like any other waypoint (it carries the TARGET code). A consumer finds it by the coordinates: the waypoint whose x and y each differ from the target's by at most 0.05 yd (half the 0.1 yd resolution of the waypoint coordinates; compare with a tolerance, never for equality), and of those the one with the smallest height difference within the height tolerance (a WATER waypoint holds everything under its surface, so for it only the upper bound counts). Where the coordinates do not find it (the access point is moved because the target stands in a wall or in rock, or in the water), the row carries `n`, and the header carries `navFingerprint`. In the data, 117,884 targets are found by their coordinates and 6,535 by `n`. A target without a node (`p = true`) is bound like an approximate target: the route leads to the nearest waypoint within the search radius at the height of the target, the rest is an unchecked straight line, and the consumer should say "approximate"; where no such waypoint has a route, the binding by cells (below) is the fallback.

**Populations and the reachability rule.** A group of spawns of the same kind counts as reachable when at least one of its spawns can be reached. Spawns that the network cannot reach are not in the catalogue, with one exception: the targets of quest objectives are never removed. Every other target in the file is therefore reachable through the network (the last stretch may still be approximate, see above).

**Attaching a target to the network.** Where a target has a fixed node, the consumer routes to that node and the route ends on it; the arrival is the normal arrival at a waypoint. For every other target: a consumer finds the attachment cell above the target's position whose height band fits the target's `z` (with a tolerance), takes one of its attachments (waypoint or link point) as the destination, and routes to it. A WATER cell holds the height of the surface and everything below it is under water, so for a water cell only the upper bound of the band (plus the tolerance) counts. If no cell contains the position, the nearest cell within a radius is taken and the target is reported as an approximate position. The demo addon uses these defaults: a search radius of 30 yd around a target, a height tolerance of 3 yd (6 yd as a second attempt) and 3 yd around the position of the start.

## 7. dyn_targets.lua – transit, zone crossings and fishing spots

The dynamic catalogue is a list of rows: a header table with `layer = "dyn"` (and no `format` field), then `DynTargets.targets` with one table of named fields per target, then `WVN7Dyn[zoneId] = DynTargets`. The header carries `schema`, `layer`, `zoneId`, `coordinateSpace`, hash fields and `navFingerprint` (the fingerprint of the `navdata.lua` of the same release). Every row has the fields `id`, `kind`, `type`, `category`, `nameEn`, `nameDe`, `searchAliases`, `nativeMapId`, `coordinateSpace`, `x`, `y`, `z`, `zStatus` and `availability`; the rows of transit facilities and zone transitions also have `entry` and `positionBasis`. The field `source` is a bookkeeping record that a consumer should ignore. All rows are `availability="static"` with a known height. A row may carry `n`, the number of its fixed node (below). There are four kinds:

| Kind | Count | Meaning |
| --- | ---: | --- |
| `transit_facility` | 137 | A facility to get somewhere else (with a `facilityKind`, below). |
| `zone_transition` | 140 | A crossing to a neighbouring zone. |
| `fishing_spot` | 793 | A place to stand and fish (below). |
| `cave_center` | 39 | The central point of a cave, mine or tunnel (below). |

The counts of the first two kinds and of the `facilityKind` and `positionBasis` values below do not include the fishing spots and the cave centre points.

| facilityKind | Count | Meaning |
| --- | ---: | --- |
| `dungeon` | 25 | An instance entrance (17 different dungeons, some with a wing in the name). Role `"entrance"`. The position is where a player appears when leaving the instance (`positionBasis` `"teleport_exit_arrival"`). A dungeon without such a row has an approximate entrance in `logical_targets.lua` (section 6). A dungeon entrance belongs to the zone on whose ground it stands, not necessarily to the zone whose map chunk holds the point. |
| `boat` | 32 | A boat dock (16, role `"waiting"`) and its point on board (16, role `"onboard"`); see "Docks" below. |
| `zeppelin` | 20 | A zeppelin or skyboat dock (10, role `"waiting"`) and its point on board (10, role `"onboard"`). |
| `lift` | 34 | An elevator platform. Role `"waiting"` (the upper and the lower station are separate targets). |
| `tram` | 2 | The two walk-in entrances (role `"entrance"`) in Stormwind City and in Ironforge that lead into the tunnel of the Deeprun Tram. The tunnel has eight further named points without a `facilityKind` (below). |
| `portal` | 11 | A portal. Eight have the role `"entrance"`: six are entered by walking into them (the Stormwind mage tower, Rut'theran Village and Darnassus, the Molten Core window and the Naxxramas portal), and two are the portals of Zephras Isle that are clicked (to Rohashi Spires and to Valanaar, `actionKind` `"portal"`, `actionMode` `"click"`, `positionBasis` `"project_transition"`). Three have the role `"exit"`: the arrival in Rohashi Spires and the two arrivals in Valanaar Sanctuary, one per faction. |
| `wind_bridge` | 2 | The Wind Bridge of Zephras Isle: its waiting point (role `"entrance"`, `actionKind` `"wind_bridge"`, `actionMode` `"wait_for_signal"`) and its landing (role `"exit"`). `positionBasis` `"project_transition"`. |
| `dive` | 3 | The dive points: at the Ruins of Blackfathom in Darkshore "Dive here" (role `"entrance"`) and "Surface here" (role `"exit"`), with `actionKind` `"dive"` or `"surface"` and `positionBasis` `"project_dive_transition"`; at the Sunken Temple in the Swamp of Sorrows a "Dive here" row. |

The eight named points of the Deeprun Tram (no `facilityKind`; categories `transit` and `tram`) are the two passages to Stormwind City and to Ironforge, the two "rescue" points, the two piers and the two points "on" the tram at the ends. They carry no `nameKey`. There are no waiting areas and no rides.

**Common transit fields**

| Field | Meaning |
| --- | --- |
| `facilityKind`, `facilityRole` | As above. The role is `"entrance"`, `"exit"`, `"waiting"` or `"onboard"`. |
| `sourceKey`, `transportRouteId`, `transportStopId` | Stable identifiers of a facility, a vehicle route and a stop. |
| `haltAxis` | The halt axis `{x,y,z}` of the vehicle; the waiting point lies on it. |
| `lift` | Timing of an elevator: `periodSeconds`, `dwellSeconds`, `stop`, `stops`, `offset`. |
| `interactionMode` | `"manual_wait"` for the elevators: the player waits at a waiting point (`waitingRadius`, at most 2 yd) and boards the platform personally. Docks carry no `interactionMode`. |
| `activationMode` | `"walk_into_trigger"` for entrances and exits: the player walks into a trigger volume. `activationPreX/Y/Z` is a point to walk in from, `activationCaptureRadius` is the tolerance, `volume` describes the trigger (sphere or oriented box). |
| `teleport` | The destination of a walk-in trigger: `{mapId, x, y, z, sameMap, ...}`. `teleports` (one destination per faction, each with a `faction` field) occurs only on the entrance of the Valanaar portal. |
| `actionKind`, `actionMode` | The kind of the matching action in `navdata.lua` (`"portal"`, `"wind_bridge"`, `"dive"`, `"surface"`) and, where the player does not just walk in, how it is activated: `"click"` (interact with a portal object) or `"wait_for_signal"` (wait at the Wind Bridge until its signal, no time limit). Present on the dive points and on the transitions of Zephras Isle. |
| `faction`, `approximate`, `decision` | `faction` is `"alliance"` or `"horde"` on the two arrival rows of the Valanaar portal. `approximate` is `true` on the seven transition rows of Zephras Isle: their positions are estimates. `decision` is a note on those rows. |
| `dockId`, `boardingPointId`, `boardingProof` | Docks: see "Docks" below. |
| `n` | The number of the fixed node of the row in `navdata.lua` of the zone (zone base + `n` is the global waypoint ID), only where the coordinates do not find the node (24 rows). |
| `destinationEn`, `destinationMapId` | The place a vehicle goes to. |
| `positionBasis` | What the position stands for; the values in the data are `halt_axis` (60), `vessel_deck` (26), `teleport_exit_arrival` (25), `trigger_volume_centre` (8), `project_transition` (7) and `project_dive_transition` (3) for transit facilities, and `seam_route_majority` (114) and `gateway_centre_of_reachable` (26) for zone transitions. |
| `waitpointProofId`, `approachProofId` | Names of the records that tie this target to its capture record in `navdata.lua` (see below). |

**Docks** (boats and zeppelins). A dock is an ordinary dynamic point on its own node: `facilityRole` `"waiting"`, no `interactionMode`, no `waitingRadius` and no boarding direction. `transportRouteId` and `transportStopId` name the line and the stop. `boardingPointId` names the second row of the dock, the point on board: `facilityRole` `"onboard"`, `dockId` (the `id` of the dock), the same line, stop and destination, `positionBasis` `"vessel_deck"`, `nameKey` `"on_ship"` ("On the ship to <place>", "Am Schiff nach <place>") or `"on_zeppelin"`, and `boardingProof` (an id, the length and the step of the link and the checks it passed). The point on board stands on the deck of the vessel in its halt pose and is joined to the dock node by exactly one link (both directions, FINE) that was checked against the geometry of the zone and the vessel: collision both ways, floor under every sample, clearance to walls and to the deck rim, a step of at most 1.5 yd. The route leads to the dock on foot (portals, elevators and teleports may be parts of that route); the consumer then guides the player to the point on board. Boarding the vehicle itself is never part of a route. The elevators keep the waiting circle.

A boat dock (shortened; the `source` record and the long id are left out):

```lua
{["boardingPointId"]="facility:transport:...:onboard",["category"]={"transit","boat"},
 ["destinationEn"]="Stormwind",["facilityKind"]="boat",["facilityRole"]="waiting",
 ["haltAxis"]={["x"]=6548.28,["y"]=942.239,["z"]=0.0},["id"]="facility:transport:...:waiting",
 ["kind"]="transit_facility",["nameAreaId"]=1519,["nameDe"]="Anleger Auberdine – Schiff Stormwind",
 ["nameEn"]="Dock Auberdine – boat Stormwind",["nameKey"]="dock_ship",["nameParam"]="Stormwind City",
 ["nativeMapId"]=1,["positionBasis"]="halt_axis",["transportRouteId"]="TaxiPath:11616",
 ["transportStopId"]="TaxiPathNode:177206",["x"]=6542.6,["y"]=919.7,["z"]=6.0,["zStatus"]="known"}
```

Its point on board (shortened):

```lua
{["boardingProof"]={["checks"]={"collision_both_ways","floor_every_sample","wall_clearance","rim_clearance","step"},
   ["id"]="vessel_link:facility:transport:...:waiting",["length"]=16.65,["step"]=0.1,["stepLimit"]=1.5},
 ["destinationEn"]="Stormwind",["dockId"]="facility:transport:...:waiting",["facilityKind"]="boat",
 ["facilityRole"]="onboard",["id"]="facility:transport:...:onboard",["kind"]="transit_facility",
 ["nameDe"]="Am Schiff nach Stormwind",["nameEn"]="On the ship to Stormwind",["nameKey"]="on_ship",
 ["nameParam"]="Stormwind City",["positionBasis"]="vessel_deck",["transportRouteId"]="TaxiPath:11616",
 ["transportStopId"]="TaxiPathNode:177206",["x"]=6546.0,["y"]=936.0,["z"]=6.1,["zStatus"]="known"}
```

A walk-in portal (shortened):

```lua
{["activationCaptureRadius"]=1.0,["activationMode"]="walk_into_trigger",["activationPreX"]=8788.4,
 ["activationPreY"]=969.7,["activationPreZ"]=30.2,["category"]={"transit","portal"},
 ["facilityKind"]="portal",["facilityRole"]="entrance",["id"]="facility:areatrigger:542:1:entrance",
 ["kind"]="transit_facility",["n"]=943,["nameAreaId"]=1657,["nameKey"]="portal",["nameParam"]="Darnassus",
 ["nativeMapId"]=1,["positionBasis"]="trigger_volume_centre",
 ["teleport"]={["mapId"]=1,["sameMap"]=true,["x"]=9945.13,["y"]=2616.89,["z"]=1316.46},
 ["volume"]={["radius"]=10.0,["type"]="sphere",["x"]=8799.41,["y"]=969.787,["z"]=30.2409},
 ["x"]=8789.84,["y"]=969.71,["z"]=30.2,["zStatus"]="known"}
```

**How a dyn target is tied to the network.** The physical connection is in the navdata of the zone: the facility is an ACTION waypoint, the capture record in the `captures` extra repeats the key values of the target (position, proof IDs, mode, radii), and, where the destination is part of the data, there is an action (the transit link) for portals, elevators, tram entrances, the dive points and the Wind Bridge. The capture record is the certificate that the position is a genuine waiting point or trigger. The demo addon accepts a transit target as a certified interaction only when the capture record in the navdata equals the target (position to 0.1 yd and all listed keys).

**The fixed node of a row.** As for the logical targets (section 6), a row of the dyn catalogue has a fixed node of the network: a dock, its point on board, an elevator station, a cave centre point, a dungeon entrance at its teleport arrival and a fishing spot stand exactly on a waypoint, which the consumer finds by the coordinates (x and y within 0.05 yd, the smallest height difference within the height tolerance). A walk-in trigger stands on its capture point inside the volume; its node is the ACTION waypoint at its pre-point (`activationPre`), and the row carries `n`. Where the node is not at the coordinates, the row carries `n` as well. The route to such a row ends exactly on its node and the arrival is the normal arrival at a waypoint. A row without a node (a zone transition that is no seam, for example) is bound by position like a target without a node (section 6).

**Localised names (`nameKey`).** Every dyn target except the eight named points of the Deeprun Tram carries a `nameKey` and usually a parameter, so that the consumer can speak the name in the player's language: the key picks a text template, and the place comes from the client.

| nameKey | Count | Meaning |
| --- | ---: | --- |
| `dungeon_entrance` | 25 | Dungeon entrance (parameter: the dungeon) |
| `portal` | 6 | Portal (parameter: the destination) |
| `dock_ship` | 16 | Boat dock (parameter: the destination) |
| `dock_zeppelin` | 10 | Zeppelin or skyboat dock (parameter: the destination) |
| `on_ship`, `on_zeppelin` | 16 + 10 | Point on board of a dock (parameter: the destination) |
| `elevator` | 34 | Elevator |
| `tram_entrance` | 2 | Tram entrance |
| `cave_center` | 39 | Central point of a cave (the area name comes from the client) |
| `dive_entry`, `dive_exit` | 2 + 1 | "Dive here" / "Surface here" |
| `rohashi_portal`, `rohashi_arrival` | 1 + 1 | Portal to Rohashi Spires, and the arrival there |
| `valanaar_portal` | 1 | Portal to Valanaar |
| `valanaar_arrival_alliance`, `valanaar_arrival_horde` | 1 + 1 | Alliance / Horde arrival in Valanaar Sanctuary |
| `wind_bridge_wait`, `wind_bridge_landing` | 1 + 1 | Wind Bridge waiting point, and its landing |
| `zone_transition` | 140 | Crossing to a neighbouring zone (parameter: the neighbour) |
| `fishing_spot_shore` | 785 | Fishing spot on the shore (parameter: the area of the cast point) |
| `fishing_spot_structure` | 8 | Fishing spot on a pier, quay or bridge over deep water (parameter: the area of the cast point) |

`nameAreaId` (an AreaTable ID) or `nameMapId` (a map ID) gives the place; `nameParam` is the English name as a fallback. `nameSuffix = {key, value}` is added when two targets of a zone would be spoken alike: `key` is `"lower"` or `"upper"` for two floors, `"z"` with a height, or `"number"` with a running number. The demo addon has the text templates in its `Localization.lua`. `nameEn` and `nameDe` hold ready-made texts; the ready-made names of `zone_transition` targets read "Übergang <zone>" in both languages (the German word for "transition"), so form the spoken text from `nameKey` and `nameParam` instead.

**Zone transitions (`kind = "zone_transition"`).** Such a target is the recommended place at which a player walks from one zone into a neighbour: a position `(x, y, z)` at a crossing. It names the neighbour by `nameParam` and `nameAreaId`. Where the crossing is a seam (114 of the 140 targets), `seamId` is the ID of that seam in the index. The position marks the place where most routes between the two zones cross (`positionBasis` `"seam_route_majority"`, 114 targets) or the centre of the reachable gateways (`"gateway_centre_of_reachable"`, 26 targets). The extra fields `gateways`, `gatewayCount`, `reachableGateways`, `roadShare`, `seamPairs`, `seamRoutes`, `seamTied`, `chosenGateway` and `gatewayDistance` describe the crossing in more detail; a consumer does not need them.

**Fishing spots (`kind = "fishing_spot"`).** A fishing spot is a place to stand and fish. The data holds 793 spots in 45 zones; the Deeprun Tram, Ironforge, Undercity, Badlands, Blasted Lands and Felwood have none. Every body of water that can be fished has two to four spots, at least 40 yd apart, so that two spots never cast into the same water. The position `(x, y, z)` is the standing point: solid ground on the shore, or on a pier, jetty, quay or bridge. Wading in shallow water is allowed, swimming is not. In the direction of the water, the whole stretch from `fishingCastMin` to `fishingCastMax` yards from the standing point (10 and 20 yd, the casting range) is water. A spot has no capture record; its standing point is a waypoint, which a consumer finds by the coordinates like the node of any other target.

The row does not hold the water point. A consumer computes it as the standing point plus `(fishingDirX, fishingDirY)` times `fishingPreviewDistance` (15 yd, the middle of the casting range). The water point is only for orientation and never a walking target: WowVision turns the player towards it with key I, and after the arrival a direction tone sounds from the water.

| Field | Meaning |
| --- | --- |
| `kind`, `type`, `category` | `"fishing_spot"`, `"fishing_spot"` and `{"fishing_spot"}`. |
| `id` | `fishing_spot:<x>:<y>`: the standing point rounded to whole yards. |
| `fishingDirX`, `fishingDirY` | A unit vector in the world plane from the standing point towards the water (four decimals). |
| `fishingPreviewDistance` | The distance from the standing point to the water point, 15 yd. |
| `fishingCastMin`, `fishingCastMax` | The casting range, 10 and 20 yd. |
| `nameKey`, `nameAreaId`, `nameParam` | `fishing_spot_shore` or `fishing_spot_structure` (a standing point on a pier, quay or bridge over deep water); the area of the cast point as an AreaTable ID, so that the consumer speaks its name in the player's language; the English area name as a fallback (the zone name if the area has none). |
| `nameSuffix` | `{key = "number", value = n}` when several spots of a zone would be spoken alike. The numbers run from north to south. |
| `nameEn`, `nameDe` | Ready-made texts without the number: "Fishing spot on the shore: <area>" or "Fishing spot on pier or quay: <area>", in German "Angelplatz am Ufer: <area>" or "Angelplatz auf Steg oder Kai: <area>". |
| `searchAliases` | `"Angelplatz"`, `"Angeln"`, `"fishing"`, `"fishing spot"`. |

A fishing spot (shortened; the `source` record is left out):

```lua
{["availability"]="static",["category"]={"fishing_spot"},["coordinateSpace"]="world",
 ["fishingCastMax"]=20.0,["fishingCastMin"]=10.0,["fishingDirX"]=-0.8192,["fishingDirY"]=0.5736,
 ["fishingPreviewDistance"]=15.0,["id"]="fishing_spot:7470:-2661",["kind"]="fishing_spot",
 ["nameAreaId"]=656,["nameDe"]="Angelplatz am Ufer: Lake Elune'ara",
 ["nameEn"]="Fishing spot on the shore: Lake Elune'ara",["nameKey"]="fishing_spot_shore",
 ["nameParam"]="Lake Elune'ara",["nameSuffix"]={["key"]="number",["value"]=3},["nativeMapId"]=1,
 ["searchAliases"]={"Angelplatz","Angeln","fishing","fishing spot"},["type"]="fishing_spot",
 ["x"]=7470.45,["y"]=-2660.55,["z"]=455.2,["zStatus"]="known"}
```

**Cave centre points (`kind = "cave_center"`).** A cave centre point is a waypoint of the network in the middle of a named cave, mine or tunnel (never of a building). The data holds 39 points in 16 zones; a cave with two or more large chambers has one point per chamber. The point stands on the ground of the cave, away from walls and edges, and is part of the main network. Like a fishing spot it has no capture record; the consumer binds it by its node.

| Field | Meaning |
| --- | --- |
| `id` | `cave_center:<area>`, or `cave_center:<area>:<n>` for several points of one cave (the numbers run from north to south); `<area>` is the AreaTable ID of the cave. |
| `kind`, `type`, `category` | `"cave_center"`, `"cave_center"` and `{"cave"}`. |
| `nameKey`, `nameAreaId`, `nameParam` | `"cave_center"`; the AreaTable ID of the cave, so that the consumer speaks its name in the player's language; the English area name as a fallback. |
| `nameEn`, `nameDe` | "Central point: <area>" and in German "Zentralpunkt: <area>" (the German text holds the English area name; speak `nameKey` and `nameAreaId` instead). |
| `nameSuffix` | `"lower"` or `"upper"` for two floors, otherwise a running number, when several points would be spoken alike. |
| `searchAliases` | `"Zentralpunkt"`, `"Höhle"`, `"central point"`, `"cave"`. |

## 8. Zone crossings in general

Pairs of zones that touch on foot have seams; a pair without a walkable crossing has none. Burning Steppes and Riverglades, for example, meet at a cliff step without a footpath, and the way between them leads through Redridge Mountains.

| Kind | Description |
| --- | --- |
| On-foot seams | The large majority. A border is crossed by many seams, spread along its length, so a route can cross wherever the border is walkable (for example hundreds of seams between Durotar and The Barrens). |
| Water seams | Where a border crosses a lake or the sea, the seam is a swimming connection (`water = true`). They are 1,443 of the 3,042 seams. A search multiplies their cost by the swimming factor. |
| Passages | Cities and tunnels are zones of their own, joined to their surroundings by seams: Stormwind City with Elwynn Forest, Undercity with Tirisfal Glades, Orgrimmar with Durotar and The Barrens, Ironforge with Dun Morogh (2 seams). Felwood is joined to Moonglade and to Winterspring through the Timbermaw Hold tunnel (2 seams each). |
| Portals | A portal that leads to a neighbouring zone, such as the one between Rut'theran Village in Teldrassil and Darnassus, is stored as an action with its destination in the other zone, in addition to the seams between the zones. |
| Deeprun Tram | The Deeprun Tram is a map of its own (native map 369) with a walkable tunnel of about 2,500 yd. It has no seams. It is joined to Stormwind and to Ironforge by walk-in actions: the trigger in Stormwind (2173) or in Ironforge (2175) leads into the tunnel, and the triggers at the two ends of the tunnel (2171 at the Stormwind end, 2166 at the Ironforge end) lead out again. The tram itself is not modelled: there are no ride actions and no waiting areas. A route between Stormwind and Ironforge through the corridor goes on foot through the tunnel. The network of the tunnel is small (32 waypoints, 31 links) and its eight named points (section 7) are the targets. |
| Dive transition | The Ruins of Blackfathom in Darkshore are joined to the coast by a pair of actions (`"dive"` and `"surface"`) between the points "Dive here" and "Surface here". |
| Zephras Isle | Zephras Isle (native map 2991) has no seams and no walking connection to another zone. Inside the zone, the ledge of the Rohashi Spires and the ritual platform are joined to the main island by three transitions (all with estimated positions): a portal that is clicked, from the main island to the ledge; the Wind Bridge from the ledge to the ritual platform, where the player waits at the waiting point until the bridge signal and then steps into the wind current, without a time limit; and a clicked portal from the platform to Valanaar Sanctuary on the main island, with one arrival per faction (each used only by the players of that faction). All four actions lead from the zone into the same zone. |
| Vehicles | Boats, zeppelins and skyboats are not part of routes. Their docks and the points on board are targets (section 7, "Docks"). Zephras Isle has two docks (zeppelin or skyboat connections to Dalaran in the Alterac Mountains and to Thunder Bluff). Flight paths do not appear in the data. |

## 9. Using the data: load, bind, route, guide

The following is the procedure that the demo addon follows. It is a good model for other implementations.

1. **Load.** Load all files at start-up (the demo lists them in its `.toc`). Keep the raw tables, and read the continent indexes into a table of zones and a table of seams. Keep a logical catalogue in its compact form (small arrays). Create one table per target only for the targets you need (the hits of a search, a single target by ID): for each row the class gives kind, categories, entry, names and availability, and the header gives the native map, the coordinate space and the default availability.
2. **Locate.** Find the zone of the player. The demo asks the client for the player's current map and walks up the parent maps until it finds a UiMap ID that is listed in the `uiMaps` of a zone; an instance such as the Deeprun Tram is found by its native map ID. The world boxes turn a position on the world map into world coordinates (section 2) and select candidate zones for a world point. If the zone is not available, the consumer should say so.
3. **Decode on demand.** Decode a zone only when a route needs it: the zone of the start, the zone of the target, and every zone that the search enters through a seam. Decoding means the running sums of x, y and z (divided by 10), the lookups in the code dictionary, the link table from `lo`, `lt` and `lf` (computing the length of each link from the coordinates), the extras and the cell tables (origins, bands, attachments). A zone is decoded once and then kept.
4. **Bind the start.** Find the cells above the player's position (x, y) whose height band contains the player's height with a tolerance of 3 yd. FINE cells (8 yd) are tried before OPEN cells (16 yd); a swimming player uses only WATER cells (32 yd). If no cell contains the point, take the nearest cell within 3 yd. Among the attachments of the cell, prefer those whose field mask has the bit of the player's field set (nearest first), then those of the neighbouring fields, then all. An attachment is a waypoint or a point on a link; a point on a link becomes a temporary waypoint that is joined to both ends of the link. If the height is not known and several floors are stacked at the position, the choice is ambiguous; the demo addon then uses its running route, the last known height, or asks the player.
5. **Bind the target.** First the fixed node (sections 6 and 7): the waypoint at the coordinates of the target or, where the row carries `n` and the header's `navFingerprint` equals the fingerprint of the loaded zone, the waypoint `n`. The route then ends exactly on that node. A target without a node: the nearest waypoint within the search radius at the height of the target, the rest an unchecked straight line (say "approximate"). Where that finds no route, as described in section 6: the cell above (or nearest to) the target, then an attachment of the cell. Other attachments of the cell are tried in order when no route reaches the first.
6. **Route.** One A* search over the union of all decoded zones, from the start attachment to the target attachment. The edges are:
   - **Links**, in their allowed direction; cost = `(length + 15 yd) * factor`. The 15 yd are a hop cost: they count the waypoint the player has to steer to (partial links to seam points, seams and actions carry none). The factor is 1 for plain links, 1.5 for FINE links and `1.5 * (1 + p/100)` for swimming links, where `p` is a comfort setting of the player (default 60). Road links get a reduced factor `1 / (1 + p/100)` in a second pass, and the result of that pass is used when its geometric length is at most `1 + p/100` times that of the plain pass.
   - **Seams**, as described in section 4, with their cost (times the swimming factor for water seams), in both directions.
   - **Actions** (transit links), if the consumer allows them. The demo addon allows every action except boarding a vehicle: walk-in portals and triggers, clicked portals, the dive and surface actions, the Wind Bridge and elevators. An action with a `faction` is used only for a player of that faction. Portals, elevators and teleports are parts of the route to a dock as well (Teldrassil: Dolanaar, the portal to Darnassus, the dock at Rut'theran Village); only the ride of the vehicle never is.
   - A route is the list of waypoints that the search passes, with the temporary points at its ends. The demo addon skips a BRANCH waypoint that is merely walked through.
7. **Guide.** For each waypoint the player should walk to, announce the direction and the distance. The waypoint counts as reached when the player is within its arrival radius (from the data, optionally raised by a setting), or has crossed the waypoint's gate line (a line perpendicular to the incoming link, twice the half width long), or, in OPEN terrain, has crossed the angle bisector at the waypoint and stands in the attachment cell of the next one. A player who leaves the route and enters the attachment cell of a later waypoint can continue there. The route to a fixed node ends exactly on it and the arrival is the normal one. At a dock the demo addon then guides the player on to the point on board; at the waypoint of a trigger the activation (walking into the trigger volume) begins on that node.
8. **New zones and maps.** A route that crosses a seam simply continues in the next zone. After a transit action to another map (the Deeprun Tram, a portal), the zones of the new map are decoded and routing continues there. The client reports no usable player height, so the arrival of a teleport is recognised in the plane: the player stands on the map of the destination inside the arrival volume of the action (or within the arrival radius of the exit waypoint) and was seen in the source volume before, or the map has changed; the action then completes by itself and the route continues, without a confirmation and without a time limit.

## 10. Quality guarantees

These are properties of this release of the data:

- **Walkable links.** Every link is a checked straight walkable line. Every attachment of a cell can be reached directly from the fields its mask names.
- **Coverage.** For each zone, at least 95 % of the tested positions on walkable ground can be attached to the network with a route; in the 50 zones with a measurement the values lie between 97.9 % (Darnassus) and 99.7 % (Mulgore).
- **Target reachability.** In the 50 zones with a measurement at least 95 % of the target groups are reachable through the network (the lowest value is 98.8 % in Darkshore; 48 zones are at 99 % or more and 35 zones at 100 %). A target group is all the spawns of one creature or object; one reachable member is enough. Targets that cannot be reached are not in the catalogues, except the targets of quest objectives, which are never removed. The Ruins of Blackfathom in Darkshore are reached by the dive transition, and the ledge of the Rohashi Spires and the ritual platform of Zephras Isle by its transitions. A few groups of Shatterspear Vale remain unreachable (an isolated part of the water network).
- **Seams.** All 3,042 seams point to existing waypoints or links, and every GATEWAY end lists its seam ID.
- **Size.** No navigation file of a zone exceeds 7.5 MB (the largest are The Barrens, about 7.05 MB, Ashenvale, about 6.2 MB, and Feralas, about 4.9 MB).

These figures describe this release of the data. They are not a guarantee for every position in the game world.

## 11. Versions and exchanging data

**Format version.** The format of `navdata.lua` is "Schema 7": `version=7` in every file header. The target catalogues carry `schema=1`; a logical catalogue also carries `format=2`, the compact form of section 6 (the dyn catalogue has no `format` field). The version number is the compatibility marker: an implementation that expects version 7 should refuse files with another number, and one that reads format 2 should refuse a format it does not know. This page describes version 7.

**Do not edit the files by hand.** The files refer to each other by waypoint numbers, link numbers and seam IDs, and the fingerprint in the index must match the one in the zone file. A manual change would break more than it fixes.

**What an update of a zone changes.**

- A new release of a zone renumbers its waypoints, links and cells and gives it a new fingerprint. The index and the zone files of the same release belong together; do not mix them with files of another release.
- The seam records of the pairs that include the zone are replaced as well.
- The target catalogues hold no waypoint numbers, so they can be refreshed without touching `navdata.lua`.

When you update your copy of the data, replace the whole `Forever` folder, or at least the index of the continent together with the files of every zone that changed.

## 12. Limitations

- **Routes are on foot only.** Boats, zeppelins, skyboats, the tram and flight paths are not part of routes. Their docks and the points on board are targets.
- **Faction marking is data only.** 41 zones carry `W.factions`; the marking does not forbid anything. A consumer that ignores it may lead a player through outposts and capital cities of the opposing faction.
- **No avoidance of dangerous areas.** Targets and waypoints carry no information about enemy creatures or their levels (the field `l` of a target is a list of floor heights).
- **Water is two-dimensional.** A body of water has one surface, and there are no diving routes into flooded caves. The seabed below deep water is not part of the land network. The one exception is the dive transition at the Ruins of Blackfathom in Darkshore.
- **No dungeon or raid interiors.** The Deeprun Tram is the only instance map. Dungeon entrances are included for 17 dungeons; Zul'Farrak and four further entrances have only an approximate position (section 6).
- **The Ruins of Gilneas are not included:** the client has no terrain for them.
- **Some places cannot be reached:** three people in Dalaran in the Alterac Mountains (Conjurer Weinhaus, Fuzz and Archmage Ansirem Runeweaver) are not in the catalogue. The city itself is reachable. Quest objectives are never removed from the catalogue, and a few of them lie where there is no walkable ground.
- **Estimated transitions.** The positions of the portals and the Wind Bridge of Zephras Isle are estimates (`approximate = true`). The player has to act at them: click the portal, or wait at the Wind Bridge for its signal.
- **Some targets are only approximate.** A target without a waypoint of its own (132 targets) is bound to the nearest waypoint (up to 30 yd away in the demo addon) and reported as approximate. A target without a known height over several floors can need a floor choice.
- **Creature data.** Creatures usually carry no role (category `npc_or_mob`), and their German name falls back to the English one when none is known. Creature positions are spawn points; creatures move.
- **The player height.** A consumer cannot rely on the game to report the player's height in the open world, so stacked floors (stairs, towers, multi-storey buildings) can be ambiguous.
- **Names of zone transitions.** The ready-made `nameEn` and `nameDe` of `zone_transition` targets read "Übergang <zone>" in both languages (section 7).
