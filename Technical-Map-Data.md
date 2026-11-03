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
| `dyn_targets.lua` | transit facilities, zone crossings and fishing spots |

In total there are 157 files (55.2 MB). A "continent" in this layout is one folder with one `index.lua`. Eastern Kingdoms is native map 0 and Kalimdor is native map 1. The Deeprun Tram (native map 369) and Zephras Isle (native map 2991) have maps of their own and are therefore continents with a single zone each.

Zone folders are named after the English zone name without spaces or punctuation (`TheBarrens`, `UnGoroCrater`, `Shendralas`). The folder name is not always identical to the display name: Stormwind City is the folder `Stormwind`, Elwynn Forest is `Elwynn`. The authoritative link between folder and zone is the field `dir` in the continent index. All three zone files are always present; a zone without transit points and fishing spots has a `dyn_targets.lua` with an empty or short target list.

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
  fingerprint="9894897A...03871DF",
  seams={{a=180000040,bz=1421,bl=45301,bt=204,cost=2.5,id=18001,bref="link",
          bp={1418.5,493.5,34.7}}, ...}}, ...}}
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
| `cost` | Length in yards of the connection (median 1.3 yd on land and 6.0 yd across water). |
| `water` | `true` when the seam is a swimming connection. Treat it with the swimming cost factor. |
| `a`, `b` | Global waypoint ID of that end, when the end is a waypoint. |
| `az`, `al`, `at` | When end a lies on a link instead of at a waypoint: the zone ID, the link number (counted from 0 in the order of section 5) and the position `t` (1 to 255; the end lies `t/256` of the way from the link's start waypoint to its end waypoint). |
| `bz`, `bl`, `bt` | The same for end b. |
| `aref` | Present when end a is an existing part of the network and not a GATEWAY waypoint: `"node"` or `"link"`. `bref` is the same for end b. |
| `ap`, `bp` | The position `{x,y,z}` of the end. It is given for every end that carries `aref` or `bref`. |

Exactly one end of every seam is a dedicated waypoint with the GATEWAY code (it has neither `aref` nor `ap`). It lists the seam ID in its `seams` extra (section 5). The other end is either an ordinary waypoint of the neighbouring zone (`"node"`) or a point on one of its links (`"link"`). This holds for all 3,318 seams: 1,364 ends are waypoints and 1,954 ends are link points.

**Seams are stored once.** Every border crossing is stored exactly once, in the `seams` list of the zone with the smaller zone ID of the pair, with that zone as end a. Which of the two ends is the GATEWAY waypoint varies: for 1,654 seams it is end a, for the other 1,664 it is end b.

**Seams are symmetric in use.** A seam can be walked in both directions. To find every seam of a zone, a consumer has to look at the seam lists of all zones of the continent, not just at the list of the zone itself. Example: the 29 seams between Elwynn Forest (37) and Stormwind City (84) are all kept in the entry of zone 37; the entry of zone 84 holds none.

**A worked example.** Seam 18001 joins Tirisfal Glades and Silverpine Forest. End a is the GATEWAY waypoint 180000040, which is waypoint 40 of zone 18, at (1420.2, 495.0, 35.7). End b is a point on link 45301 of zone 1421 at t = 204 of 256 between the link's two waypoints, at (1418.5, 493.5, 34.7). The connection is 2.5 yd long. In the `navdata.lua` of Tirisfal Glades, waypoint 40 carries the GATEWAY code (64), and its extra reads `seams={31,18004,9,18001,3,18003,...}`: the pairs are (waypoint delta, seam ID), so 31 + 9 = 40 carries seam 18001. A router that wants to cross creates a temporary waypoint on link 45301 at t/256, connects it to waypoint 180000040 with the seam cost, and also connects it to both ends of the link (subject to the link's direction).

The pair Teldrassil (57) and Darnassus (1457) shows both variants in the index entry of zone 57 (shortened):

```lua
{a=570008759,bz=1457,bl=3701,bt=228,cost=1.5,id=57001,bref="link",bp={9932.3,1998.2,1342.9}},
{b=14570002028,az=57,al=15601,at=83,cost=1.5,id=1457001,aref="link",ap={9932.2,2001.6,1343.7}},
```

In seam 57001 the GATEWAY waypoint belongs to Teldrassil (zone 57, end a); in seam 1457001 it belongs to Darnassus (zone 1457, end b), so the ID starts with 1457.

**How a consumer should treat seams.** The index is data to check, not to trust blindly. The demo addon verifies that the GATEWAY end has the GATEWAY code and lists the seam ID, that a node end lies within 0.06 yd of the stated position, and that a link end exists, has `t` in 1 to 255 and lies at the stated position. A seam that fails a check is ignored (fail closed). In the data of this repository all 3,318 seams pass these checks.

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
| OPEN (0) | 179,932 | Open terrain: wide, free land that is not otherwise special. Links tend to be long. |
| FINE (1) | 639,295 | Everything else that can be walked: buildings, bridges, stairs, caves, jetties, tree houses, narrow passages. Links are short and the route is precise. |
| WATER (2) | 41,606 | Water that is at least 1.5 yd deep, where the player swims. |

**Waypoint codes** (bits; one waypoint can carry several)

| Bit value | Name | Count | Meaning |
| ---: | --- | ---: | --- |
| 1 | CORNER | 449,775 | A bend of a route. |
| 2 | GATE | 181,105 | A door, bridge head, cave mouth or foot of a staircase: a place where open and fine terrain meet. Every GATE waypoint has a stored half width. |
| 4 | ROAD | 19,861 | Junction, end or bend of a road. |
| 8 | EXIT | 8,105 | A place to leave the water, with a directed exit link. |
| 16 | LAYER | 924 | A stairs foot or head, end of a ramp, change of floor. |
| 32 | ACTION | 71 | Transit, portal, boarding, trigger. Always comes with an extra record. |
| 64 | GATEWAY | 3,092 | One end of a seam to a neighbouring zone. |
| 128 | TARGET | 57,832 | The access point of a target; always the end of a short branch. |
| 256 | COVERAGE | 137,102 | A waypoint that only exists to cover open areas. |
| 512 | BRANCH | 4,635 | The point where a branch attaches in the middle of a link; the link is split there. |

**Link flags** (bits) and direction

| Flag | Meaning |
| ---: | --- |
| 1 | road: the link runs on a road (202,457 links) |
| 2 | water exit: the link leads from water to land (4,034) |
| 4 | fine: a link in fine terrain (1,169,211) |
| 8 | swimming: a link through water (54,767) |

Every link also has a direction: 0 both ways, 1 only from its first to its second waypoint, 2 only the opposite way. 99.82 % of the links are two-way (2,128,026); 2,338 run only forward and 1,564 only backward.

**File structure.** A `navdata.lua` file consists of a header, a registration line, the optional faction line and one block per field. The beginning of the Darnassus file (the code dictionary is shortened):

```lua
local W = {version=7,zoneId=1457,mapId=1,prototype=0,nodeCount=5070,linkCount=11543,
  cellCount=4076,fingerprint="AE5C3C10...ABE1D7E93",codes={
1025,9217,9218,1026,9472,6145,1280,1,14337,8193,16385,1028,256,14344,...
},radii={
5,6,10,12,20,25,40,50
}}
WVN7 = WVN7 or {}
WVN7[1457] = W
W.factions = {alliance={0,5069}}
;(function() W.x = {
97510,-150,-13,8,2,2,16,-1,-5,3,-101,-3,6,-34,122,...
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
| `codes` | The code dictionary of this zone (see below), at most 92 entries (the largest dictionary has 87 entries). |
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

`bits` is the sum of the code bits above; `area` is 0 OPEN, 1 FINE or 2 WATER; `radiusClass` is an index into `radii` and gives the arrival radius of the waypoint (the distance at which the player counts as having reached it); `noExit` is 1 on a water waypoint whose body of water has no checked exit (3,574 waypoints). A router should not offer such a waypoint as an alternative start.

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

Cells are listed only where an attachment exists. The number of cells in the shipped files: 672,145 OPEN, 144,906 FINE, 108,324 WATER.

**Extras** (field `e`). A table with these optional keys:

| Key | Meaning |
| --- | --- |
| `gates` | The half width of the passage at a GATE waypoint. Pairs `{idDelta, halfWidth}`: the waypoint ID as a running sum of deltas, the half width in 0.1 yd. |
| `branches` | For a BRANCH waypoint, the two neighbours that belong to the two halves of the same split link. Triples `{idDelta, neighbour1 - id, neighbour2 - id}`. A route that walks straight through both halves does not need to turn there. |
| `seams` | The seams that end at a GATEWAY waypoint. Pairs `{idDelta, seamId}`; a waypoint with several seams repeats with delta 0. The seam itself is in the index. |
| `captures` | A list of records for the transit facilities of the zone (below). |
| `actions` | A list of directed transit links (below). |

The keys occur as follows: `gates` and `branches` in 51 zones, `seams` in 49 zones, `captures` in 26 zones, `actions` in 11 zones.

**Actions** (`e.actions`). Each action is a directed link from a waypoint of this zone to a waypoint of the same or another zone. There are 52 in the data: 38 lift, 8 tram, 4 portal, 1 dive and 1 surface.

| Field | Meaning |
| --- | --- |
| `id`, `kind` | An identifier, and the kind: `"tram"`, `"lift"` (elevator), `"portal"`, `"dive"` or `"surface"` (the two directions of the dive transition). |
| `from` | Local waypoint ID of the start (an ACTION waypoint). |
| `to`, `toZone`, `toMapId` | Global waypoint ID of the destination, its zone and its native map. |
| `cost` | The cost of the action in yards; a search uses it like the length of a link. |
| `activation` | `{mode, proof, verified}`. `mode` is `"walk_into_volume"` (the player triggers the action by walking into a volume: portals, the tram entrances), `"board"` (the player boards a moving platform: elevators and the tram), `"dive"` or `"surface"`. |
| `arrival` | How the arrival is recognised: `"transport_stop_volume"` (42 actions), `"same_map_distinct_volume"` (6) or `"native_map_volume"` (4). |
| `sourceVolume`, `arrivalVolume` | Volume where the action starts and where the traveller arrives: a sphere `{type="sphere",radius,x,y,z}` or an oriented box `{type="oriented_box",half_x,half_y,half_z,yaw_radians,x,y,z}`. |
| `conditions` | `{status="unconditional", proof=...}`. All actions in the data are unconditional. |
| `timing` | `{timeout_seconds}`: the time limit of the action. For rides it is a full cycle of the vehicle, for walk-in actions 30 seconds. |

A portal action of Teldrassil (the proof texts are replaced by `...`):

```lua
{["activation"]={["mode"]="walk_into_volume",["proof"]="...",["verified"]=true},
 ["arrival"]={["mode"]="same_map_distinct_volume",["proof"]="..."},
 ["arrivalVolume"]={["radius"]=10.0,["type"]="sphere",["x"]=9945.13,["y"]=2616.89,["z"]=1316.46},
 ["conditions"]={["proof"]="...",["status"]="unconditional"},
 ["cost"]=19.7,["from"]=770,["id"]="portal:areatrigger:542",["kind"]="portal",
 ["sourceVolume"]={["radius"]=10.0,["type"]="sphere",["x"]=8799.41,["y"]=969.787,["z"]=30.2409},
 ["timing"]={["timeout_seconds"]=30.0},["to"]=14570002918,["toMapId"]=1,["toZone"]=1457}
```

**Capture records** (`e.captures`). One record for every transit facility that is tied to an ACTION waypoint (all facilities except the dungeon entrances), describing where and how the player stands. `"waiting"` records for docks and elevator platforms carry `x, y, z`, `waitingRadius` (at most 2 yd), `interactionMode` (`"manual_wait"`), `boardingHintStatus`, and for docks with a known orientation `boardingDirX`, `boardingDirY` and `boardingPreviewDistance`. `"entrance"` and `"exit"` records for walk-in triggers carry `activationMode` (`"walk_into_trigger"`), the point to walk from (`activationPreX/Y/Z`) and `activationCaptureRadius`. The records of the zone repeat the facility data of the matching `dyn_targets.lua` entries (section 7).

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

`W.c` begins `8?/*`. The character `8` has the value 22; the dictionary begins `1025, 9217, 9218, 1026, ...`, and entry 22 (counted from 0) is 6152 = 8 + 1024 * 2 + 4096 * 1. So waypoint 0 carries the code EXIT (8), lies in WATER (area 2) and has radius class 1, which is 6 in `radii`, i.e. an arrival radius of 0.6 yd. Waypoint 1 has the code 1054976 = 256 + 1024 * 2 + 4096 * 1 + 1048576 * 1: COVERAGE, WATER, 0.6 yd, and no verified exit (`noExit`).

`W.lo` begins `&!&###`: the values are 4, 0, 4, 1, 1, 1, so waypoint 0 has 4 links and waypoint 1 has none that start there. `W.lt` begins 46, 47, 66, 1714, 1: link 0 joins waypoint 0 and waypoint 46, link 1 joins 0 and 47, link 2 joins 0 and 66, link 3 joins 0 and 1714. `W.lf` begins `***,`: `*` has the value 8, i.e. direction 0 (both ways) with flag 8 (swimming); `,` has the value 10 = flags 2 + 8 (water exit, swimming).

The first cell: `cx = 1190`, `cy = 296`, `cz = 13513`, `ch = 12`, `cc = "!"` (0), `an = "#"` (1). Its origin is (1190 * 8, 296 * 8) = (9520, 2368) yd, the middle height is 1351.3 yd with a half height of 1.2 yd (band 1350.1 to 1352.5), class 0 means OPEN, a 16 yd square, and the cell has one attachment. The first value of `W.ar` is 627: the attachment is waypoint 627. The first three characters of `W.aq` are `%s2`, i.e. (3 * 92 + 80) * 92 + 16 = 32768 = 0x8000, so the attachment serves only field 15 (the fourth field of the fourth row) of the 4 x 4 raster. The first link attachment in this file is the fourth one: `ar` has a negative value there that decodes to link 131 at t = 228 of 256.

## 6. logical_targets.lua – NPCs, creatures and objects

The file defines the catalogue of the targets of one zone in a compact form (format 2) that keeps the constants of the file once in the header and what targets of one kind share once per class, so that a target itself is one short line. The beginning of the Darnassus catalogue (hash values shortened):

```lua
local LogicalTargets = {format=2,schema=1,layer="logical",zoneId=1457,coordinateSpace="world",
  nativeMapId=1,availability="static",sourceSha256="8F29...4C81",converterSha256="3986...3C56",
  payloadSha256="F8F0...6F55",dropped={"creature_46472","creature_46903","gameobject_49698"}}
LogicalTargets.classes = {
{"npc","quest_giver",15351,"Alliance Brigadier General","Brigadegeneral der Allianz"},
{"creature","npc_or_mob",14602,"Swift Stormsaber","Schneller Sturmsäbler"},
{"npc","auctioneer",8723,"Auctioneer Golothas","Auktionator Golothas"},
{"npc","quest_giver",14378,"Huntress Skymane","Jägerin Skymane",a="possible_spawn"},
...
}
LogicalTargets.targets = {
{"creature_49852",1,9997.07,2324.49,1330.87},
{"creature_46190",3,9856.97,2343.12,1321.67},
{"...",194,10099.08,2534.29,l={1290.426,1319.643}},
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
| `dropped` | The IDs of spawns that are not part of the catalogue because the network cannot reach them (see below). |
| `payloadSha256` and two further hash fields | Hash values that identify the content of the file. A consumer can ignore them. |

All 51 files carry `format=2`, `schema=1`, `layer="logical"`, `coordinateSpace="world"` and `availability="static"`.

**classes: what the targets of one population share.** A class is a list; the position says what a value is.

| Position | Name | Meaning |
| --- | --- | --- |
| [1] | kind | `"npc"`, `"mob"`, `"creature"`, `"gameobject"` or `"mailbox"` (the kinds in the data; a consumer should also accept `"herb"`, `"mining"`, `"search_area"` and `"live"`). npc, mob and creature are spawns of a creature (an NPC, a mob, a creature without a known role); gameobject and mailbox are spawns of a game object. Two targets with the same kind group and the same entry are the same population. |
| [2] | category | One English category key, or a list of keys. The ones in use are listed below. Localise them in the consumer. |
| [3] | entry | The template ID of the creature or object. Several targets with the same entry are different spawns of the same kind (for example all the boars of a zone); a list that shows names should usually fold them into one line. |
| [4] | nameEn | The English name. |
| [5] | nameDe | The German name; absent when no separate German name is known or the name is the same in both languages (3,074 of 12,271 classes). |
| `a` | availability | The availability when it is not the default of the header: `"possible_spawn"` for a placement that need not be occupied at any moment (random or pooled spawns, a single unconfirmed observation). 66,602 targets are `possible_spawn`. |

**Categories in use** (a target counts once per key it carries): `npc_or_mob` (103,232), `chest` (14,502), `herb_or_ore` (13,572), `quest_giver` (3,463), `object` (3,031), `vendor` (1,727), `object_type_25` (1,371), `trainer` (877), `interaction_object` (252), `quest_item` (220), `anvil` (203), `innkeeper` (87), `spirit_healer` (84), `forge` (79), `flight_master` (61), `mailbox` (56), `banker` (46), `stable_master` (44), `auctioneer` (28), `object_type_11` (27) and `object_type_29` (5). Generic keys have the form `object_type_N`.

**targets: one line per target**

| Position | Meaning |
| --- | --- |
| [1] id | Unique ID within the zone, for example `"creature_1079"` or `"gameobject_18807"`. IDs have further forms; treat an ID as an opaque string. |
| [2] class | The index (starting at 1) into `classes`. |
| [3] x, [4] y | World position in yards. |
| [5] z | The height. If the height is not known, `z` is absent (never 0; 0 is a height). A consumer treats "no z" as height unknown. |
| `l` | Present instead of `z` when a target without a known height lies over several walkable floors: a list of the floor heights, lowest first (4,776 targets). The consumer has to find out which floor is meant (the demo addon asks the player). |
| `p` | `true` for an approximate target: its position lies outside every attachment cell (47,880 targets, 33.8 %). |

A target carries no waypoint ID and no distance to the network. The data tells where the target is; where the player enters the network to reach it is decided when the addon binds it (section 9). The fields `r` (radius of an area target) and `s` (search aliases) are part of the format but do not occur in the shipped files.

**Populations and the reachability rule.** A group of spawns of the same kind counts as reachable when at least one of its spawns can be reached. Spawns that the network cannot reach are not in the catalogue, and the header field `dropped` lists their IDs. Every target in the file is therefore reachable through the network (the last stretch may still be approximate, see below).

**Attaching a target to the network.** Targets are not waypoints. A consumer finds the attachment cell above the target's position whose height band fits the target's `z` (with a tolerance), takes one of its attachments (waypoint or link point) as the destination, and routes to it. If no cell contains the position, the nearest cell within a radius is taken and the target is reported as an approximate position. The demo addon uses these defaults: a search radius of 30 yd around a target, a height tolerance of 3 yd (6 yd as a second attempt) and 3 yd around the position of the start.

## 7. dyn_targets.lua – transit, zone crossings and fishing spots

The dynamic catalogue is a list of rows: a header table with `layer = "dyn"` (and no `format` field), then `DynTargets.targets` with one table of named fields per target, then `WVN7Dyn[zoneId] = DynTargets`. The header carries `schema`, `layer`, `zoneId`, `coordinateSpace` and hash fields. Every row has the fields `id`, `kind`, `type`, `category`, `nameEn`, `nameDe`, `searchAliases`, `nativeMapId`, `coordinateSpace`, `x`, `y`, `z`, `zStatus`, `availability` and `entry`; the field `source` is a bookkeeping record that a consumer should ignore. All rows are `availability="static"` with a known height; the rows of fishing spots have no `entry`. There are three kinds:

| Kind | Count | Meaning |
| --- | ---: | --- |
| `transit_facility` | 95 | A facility to get somewhere else (with a `facilityKind`, below). |
| `zone_transition` | 140 | A crossing to a neighbouring zone. |
| `fishing_spot` | 788 | A place to stand and fish (below). |

The counts of the first two kinds and of the `facilityKind` and `positionBasis` values below do not include the fishing spots.

| facilityKind | Count | Meaning |
| --- | ---: | --- |
| `dungeon` | 20 | An instance entrance (15 different dungeons). Role `"entrance"`. The position is where a player appears when leaving the instance (`positionBasis` `"teleport_exit_arrival"`). |
| `boat` | 15 | A boat dock. Role `"waiting"`. |
| `zeppelin` | 10 | A zeppelin or skyboat dock. Role `"waiting"`. |
| `lift` | 34 | An elevator platform. Role `"waiting"` (the upper and the lower station are separate targets). |
| `tram` | 8 | The Deeprun Tram: the entrances in Stormwind and Ironforge (`"entrance"`), the two exits inside the tunnel (`"exit"`) and the four waiting areas of the tram (`"waiting"`). |
| `portal` | 6 | A portal that is entered by walking into it (the Stormwind mage tower, Rut'theran Village and Darnassus, the Molten Core window and the Naxxramas portal). Role `"entrance"`. |
| `dive` | 2 | The dive transition at the Ruins of Blackfathom: "Dive here" (`"entrance"`) and "Surface here" (`"exit"`), with `actionKind` `"dive"` or `"surface"`. |

**Common transit fields**

| Field | Meaning |
| --- | --- |
| `facilityKind`, `facilityRole` | As above. The role is `"entrance"`, `"exit"` or `"waiting"`. |
| `sourceKey`, `transportRouteId`, `transportStopId` | Stable identifiers of a facility, a vehicle route and a stop. |
| `haltAxis` | The halt axis `{x,y,z}` of the vehicle; the waiting point lies on it. |
| `lift` | Timing of an elevator: `periodSeconds`, `dwellSeconds`, `stop`, `stops`, `offset`. |
| `interactionMode` | `"manual_wait"` for docks and elevators: the player waits at a waiting point (`waitingRadius`, at most 2 yd) and boards the vehicle personally. |
| `activationMode` | `"walk_into_trigger"` for entrances and exits: the player walks into a trigger volume. `activationPreX/Y/Z` is a point to walk in from, `activationCaptureRadius` is the tolerance, `volume` describes the trigger (sphere or oriented box). |
| `teleport` | The destination of a walk-in trigger: `{mapId, x, y, z, sameMap, ...}`. |
| `boardingHintStatus`, `boardingDirX`, `boardingDirY`, `boardingPreviewDistance` | `"certified"` when a boarding orientation is known: `(boardingDirX, boardingDirY)` is a unit vector in the world plane, and the point that lies `boardingPreviewDistance` yards from the waiting point in that direction is the orientation point. `"unavailable"` otherwise. |
| `destinationEn`, `destinationMapId` | The place a vehicle goes to. |
| `positionBasis` | What the position stands for; the values in the data are `halt_axis` (63), `seam_route_majority` (112), `gateway_centre_of_reachable` (28), `teleport_exit_arrival` (20), `trigger_volume_centre` (10) and `project_dive_transition` (2). |
| `waitpointProofId`, `approachProofId` | Names of the records that tie this target to its capture record in `navdata.lua` (see below). |

A boat dock (shortened; the `source` record is left out):

```lua
{["boardingDirX"]=-0.730527,["boardingDirY"]=0.682884,["boardingHintStatus"]="certified",
 ["boardingPreviewDistance"]=6.3,["category"]={"transit","boat"},["destinationEn"]="Stormwind",
 ["facilityKind"]="boat",["facilityRole"]="waiting",["interactionMode"]="manual_wait",
 ["id"]="facility:transport:geometry_validated:TaxiPath%3A11616:TaxiPathNode%3A177206:1:waiting",
 ["kind"]="transit_facility",["nameAreaId"]=1519,["nameDe"]="Anleger Auberdine – Schiff Stormwind",
 ["nameEn"]="Dock Auberdine – boat Stormwind",["nameKey"]="dock_ship",["nameParam"]="Stormwind City",
 ["nativeMapId"]=1,["positionBasis"]="halt_axis",["transportRouteId"]="TaxiPath:11616",
 ["transportStopId"]="TaxiPathNode:177206",["waitingRadius"]=2.0,
 ["x"]=6548.6,["y"]=926.2,["z"]=6.1,["zStatus"]="known"}
```

A walk-in portal (shortened):

```lua
{["activationCaptureRadius"]=1.0,["activationMode"]="walk_into_trigger",["activationPreX"]=9958.2,
 ["activationPreY"]=2631.0,["activationPreZ"]=1317.7,["category"]={"transit","portal"},
 ["facilityKind"]="portal",["facilityRole"]="entrance",["id"]="facility:areatrigger:527:1:entrance",
 ["kind"]="transit_facility",["nameAreaId"]=702,["nameKey"]="portal",["nameParam"]="Rut'theran Village",
 ["nativeMapId"]=1,["positionBasis"]="trigger_volume_centre",
 ["teleport"]={["mapId"]=1,["sameMap"]=true,["x"]=8786.36,["y"]=967.445,["z"]=30.197},
 ["volume"]={["radius"]=10.0,["type"]="sphere",["x"]=9947.48,["y"]=2630.04,["z"]=1318.6},
 ["x"]=9957.23,["y"]=2630.91,["z"]=1317.74,["zStatus"]="known"}
```

**How a dyn target is tied to the network.** A dyn target itself holds no waypoint ID. The physical connection is in the navdata of the zone: the facility is an ACTION waypoint, the capture record in the `captures` extra repeats the key values of the target (position, proof IDs, mode, radii) and, where the destination is part of the data, there is an action (the transit link) for portals, elevators, tram entrances and the dive transition. A consumer binds the target by position like any other target; the capture record is the certificate that the position is a genuine waiting point or trigger. The demo addon accepts a transit target as a certified interaction only when the capture record in the navdata equals the target (position to 0.1 yd and all listed keys).

**Localised names (`nameKey`).** Every dyn target except two (the two tram exits) carries a `nameKey` and usually a parameter, so that the consumer can speak the name in the player's language: the key picks a text template, and the place comes from the client.

| nameKey | Count | Meaning |
| --- | ---: | --- |
| `dungeon_entrance` | 20 | Dungeon entrance (parameter: the dungeon) |
| `portal` | 6 | Portal (parameter: the destination) |
| `dock_ship` | 15 | Boat dock (parameter: the destination) |
| `dock_zeppelin` | 10 | Zeppelin or skyboat dock (parameter: the destination) |
| `elevator` | 34 | Elevator |
| `tram_entrance` | 2 | Tram entrance |
| `tram_dock` | 4 | Tram waiting area (parameter: the direction) |
| `dive_entry`, `dive_exit` | 1 + 1 | "Dive here" / "Surface here" |
| `zone_transition` | 140 | Crossing to a neighbouring zone (parameter: the neighbour) |
| `fishing_spot_shore` | 779 | Fishing spot on the shore (parameter: the area of the cast point) |
| `fishing_spot_structure` | 9 | Fishing spot on a pier, quay or bridge over deep water (parameter: the area of the cast point) |

`nameAreaId` (an AreaTable ID) or `nameMapId` (a map ID) gives the place; `nameParam` is the English name as a fallback. `nameSuffix = {key, value}` is added when two targets of a zone would be spoken alike: `key` is `"lower"` or `"upper"` for two floors, `"z"` with a height, or `"number"` with a running number. The demo addon has the text templates in its `Localization.lua`. `nameEn` and `nameDe` hold ready-made texts; the ready-made names of `zone_transition` targets read "Übergang <zone>" in both languages (the German word for "transition"), so form the spoken text from `nameKey` and `nameParam` instead.

**Zone transitions (`kind = "zone_transition"`).** Such a target is the recommended place at which a player walks from one zone into a neighbour: a position `(x, y, z)` at a crossing. It names the neighbour by `nameParam` and `nameAreaId`. Where the crossing is a seam (112 of the 140 targets), `seamId` is the ID of that seam in the index. The position marks the place where most routes between the two zones cross (`positionBasis` `"seam_route_majority"`, 112 targets) or the centre of the reachable gateways (`"gateway_centre_of_reachable"`, 28 targets). The extra fields `gateways`, `gatewayCount`, `reachableGateways`, `roadShare`, `seamPairs`, `seamRoutes`, `seamTied`, `chosenGateway` and `gatewayDistance` describe the crossing in more detail; a consumer does not need them.

**Fishing spots (`kind = "fishing_spot"`).** A fishing spot is a place to stand and fish. The data holds 788 spots in 45 zones; the Deeprun Tram, Ironforge, Undercity, Badlands, Blasted Lands and Felwood have none. Every body of water that can be fished has two to four spots, at least 40 yd apart, so that two spots never cast into the same water. The position `(x, y, z)` is the standing point: solid ground on the shore, or on a pier, jetty, quay or bridge. Wading in shallow water is allowed, swimming is not. In the direction of the water, the whole stretch from `fishingCastMin` to `fishingCastMax` yards from the standing point (10 and 20 yd, the casting range) is water. A spot has no waypoint ID and no capture record; a consumer binds the standing point by position like any other target.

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
 ["fishingCastMax"]=20.0,["fishingCastMin"]=10.0,["fishingDirX"]=0.9397,["fishingDirY"]=0.342,
 ["fishingPreviewDistance"]=15.0,["id"]="fishing_spot:10424:1635",["kind"]="fishing_spot",
 ["nameAreaId"]=266,["nameDe"]="Angelplatz am Ufer: Wellspring Lake",
 ["nameEn"]="Fishing spot on the shore: Wellspring Lake",["nameKey"]="fishing_spot_shore",
 ["nameParam"]="Wellspring Lake",["nameSuffix"]={["key"]="number",["value"]=3},["nativeMapId"]=1,
 ["searchAliases"]={"Angelplatz","Angeln","fishing","fishing spot"},["type"]="fishing_spot",
 ["x"]=10424.05,["y"]=1634.75,["z"]=1285.13,["zStatus"]="known"}
```

## 8. Zone crossings in general

Pairs of zones that touch on foot have seams; a pair without a walkable crossing has none. Burning Steppes and Riverglades, for example, meet at a cliff step without a footpath, and the way between them leads through Redridge Mountains.

| Kind | Description |
| --- | --- |
| On-foot seams | The large majority. A border is crossed by many seams, spread along its length, so a route can cross wherever the border is walkable (for example 446 seams between Durotar and The Barrens). |
| Water seams | Where a border crosses a lake or the sea, the seam is a swimming connection (`water = true`). They are 1,533 of the 3,318 seams. A search multiplies their cost by the swimming factor. |
| Passages | Cities and tunnels are zones of their own, joined to their surroundings by seams: Stormwind City with Elwynn Forest, Undercity with Tirisfal Glades, Orgrimmar with Durotar and The Barrens, Ironforge with Dun Morogh (2 seams). Felwood is joined to Moonglade and to Winterspring through the Timbermaw Hold tunnel (2 seams each). |
| Portals | A portal that leads to a neighbouring zone, such as the one between Rut'theran Village in Teldrassil and Darnassus, is stored as an action with its destination in the other zone, in addition to the seams between the zones. |
| Deeprun Tram | The Deeprun Tram is a map of its own (native map 369) with a walkable tunnel of about 2,500 yd. It has no seams. It is joined to Stormwind and to Ironforge by walk-in actions: the trigger in Stormwind (2173) or in Ironforge (2175) leads into the tunnel, and the triggers at the two ends of the tunnel (2171 at the Stormwind end, 2166 at the Ironforge end) lead out again. The tram itself has four ride actions (`"board"`), which a route on foot does not use, and four waiting areas, which are targets. A route between Stormwind and Ironforge through the corridor therefore goes on foot through the tunnel. A player who prefers the tram chooses its waiting area as the destination. |
| Dive transition | The Ruins of Blackfathom in Darkshore are joined to the coast by a pair of actions (`"dive"` and `"surface"`) between the points "Dive here" and "Surface here". |
| Vehicles | Boats, zeppelins and skyboats are not part of routes. Their docks are targets. Zephras Isle (native map 2991) has no seams and no on-foot connection; its two docks (zeppelin or skyboat connections to Dalaran in the Alterac Mountains and to Thunder Bluff) are targets. Flight paths do not appear in the data. |

## 9. Using the data: load, bind, route, guide

The following is the procedure that the demo addon follows. It is a good model for other implementations.

1. **Load.** Load all files at start-up (the demo lists them in its `.toc`). Keep the raw tables, and read the continent indexes into a table of zones and a table of seams. Keep a logical catalogue in its compact form (small arrays). Create one table per target only for the targets you need (the hits of a search, a single target by ID): for each row the class gives kind, categories, entry, names and availability, and the header gives the native map, the coordinate space and the default availability.
2. **Locate.** Find the zone of the player. The demo asks the client for the player's current map and walks up the parent maps until it finds a UiMap ID that is listed in the `uiMaps` of a zone; an instance such as the Deeprun Tram is found by its native map ID. The world boxes turn a position on the world map into world coordinates (section 2) and select candidate zones for a world point. If the zone is not available, the consumer should say so.
3. **Decode on demand.** Decode a zone only when a route needs it: the zone of the start, the zone of the target, and every zone that the search enters through a seam. Decoding means the running sums of x, y and z (divided by 10), the lookups in the code dictionary, the link table from `lo`, `lt` and `lf` (computing the length of each link from the coordinates), the extras and the cell tables (origins, bands, attachments). A zone is decoded once and then kept.
4. **Bind the start.** Find the cells above the player's position (x, y) whose height band contains the player's height with a tolerance of 3 yd. FINE cells (8 yd) are tried before OPEN cells (16 yd); a swimming player uses only WATER cells (32 yd). If no cell contains the point, take the nearest cell within 3 yd. Among the attachments of the cell, prefer those whose field mask has the bit of the player's field set (nearest first), then those of the neighbouring fields, then all. An attachment is a waypoint or a point on a link; a point on a link becomes a temporary waypoint that is joined to both ends of the link. If the height is not known and several floors are stacked at the position, the choice is ambiguous; the demo addon then uses its running route, the last known height, or asks the player.
5. **Bind the target.** As described in section 6: the cell above (or nearest to) the target, then an attachment of the cell. Other attachments of the cell are tried in order when no route reaches the first.
6. **Route.** One A* search over the union of all decoded zones, from the start attachment to the target attachment. The edges are:
   - **Links**, in their allowed direction; cost = `(length + 15 yd) * factor`. The 15 yd are a hop cost: they count the waypoint the player has to steer to (partial links to seam points, seams and actions carry none). The factor is 1 for plain links, 1.5 for FINE links and `1.5 * (1 + p/100)` for swimming links, where `p` is a comfort setting of the player (default 60). Road links get a reduced factor `1 / (1 + p/100)` in a second pass, and the result of that pass is used when its geometric length is at most `1 + p/100` times that of the plain pass.
   - **Seams**, as described in section 4, with their cost (times the swimming factor for water seams), in both directions.
   - **Actions** (transit links), if the consumer allows them. The demo addon allows walk-in actions and elevators and excludes boarding a vehicle.
   - A route is the list of waypoints that the search passes, with the temporary points at its ends. The demo addon skips a BRANCH waypoint that is merely walked through.
7. **Guide.** For each waypoint the player should walk to, announce the direction and the distance. The waypoint counts as reached when the player is within its arrival radius (from the data, optionally raised by a setting), or has crossed the waypoint's gate line (a line perpendicular to the incoming link, twice the half width long), or, in OPEN terrain, has crossed the angle bisector at the waypoint and stands in the attachment cell of the next one. A player who leaves the route and enters the attachment cell of a later waypoint can continue there.
8. **New zones and maps.** A route that crosses a seam simply continues in the next zone. After a transit action to another map (the Deeprun Tram, a portal), the zones of the new map are decoded and routing continues there.

## 10. Quality guarantees

These are properties of this release of the data:

- **Walkable links.** Every link is a checked straight walkable line. Every attachment of a cell can be reached directly from the fields its mask names.
- **Coverage.** For each zone, between 95.6 % (Orgrimmar) and 99.4 % (Mulgore) of the tested positions on walkable ground can be attached to the network with a route; in every zone it is at least 95 %.
- **Target reachability.** In all 51 zones at least 95 % of the target groups are reachable through the network (the lowest value is 95.0 % in Undercity; 7 zones are at 100 %). A target group is all the spawns of one creature or object; one reachable member is enough. Targets that cannot be reached are not in the catalogues. The Ruins of Blackfathom in Darkshore are reached by the dive transition. Seven groups of Shatterspear Vale remain unreachable (an isolated part of the water network).
- **Seams.** All 3,318 seams point to existing waypoints or links, and every GATEWAY end lists its seam ID.
- **Size.** No navigation file of a zone exceeds 3 MB (the largest is 2.59 MB).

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

- **Routes are on foot only.** Boats, zeppelins, skyboats, the tram and flight paths are not part of routes. Their docks are targets.
- **Faction marking is data only.** 41 zones carry `W.factions`; the marking does not forbid anything. A consumer that ignores it may lead a player through outposts and capital cities of the opposing faction.
- **No avoidance of dangerous areas.** Targets and waypoints carry no information about enemy creatures or their levels (the field `l` of a target is a list of floor heights).
- **Water is two-dimensional.** A body of water has one surface, and there are no diving routes into flooded caves. The one exception is the dive transition at the Ruins of Blackfathom in Darkshore.
- **No dungeon or raid interiors.** The Deeprun Tram is the only instance map. Dungeon entrances are included for 15 dungeons; entrances of some dungeons (for example Wailing Caverns, Razorfen Downs, Zul'Farrak) are missing.
- **The Ruins of Gilneas are not included:** the client has no terrain for them.
- **Some places cannot be reached:** three people in Dalaran in the Alterac Mountains (Conjurer Weinhaus, Fuzz and Archmage Ansirem Runeweaver) are not in the catalogue. The city itself is reachable.
- **Some targets are only approximate.** A target whose position lies outside every attachment cell is attached to the nearest cell (up to 30 yd away in the demo addon) and reported as approximate. A target without a known height over several floors needs a floor choice.
- **Creature data.** Creatures usually carry no role (category `npc_or_mob`), and their German name falls back to the English one when none is known. Creature positions are spawn points; creatures move.
- **The player height.** A consumer cannot rely on the game to report the player's height in the open world, so stacked floors (stairs, towers, multi-storey buildings) can be ambiguous.
- **Names of zone transitions.** The ready-made `nameEn` and `nameDe` of `zone_transition` targets read "Übergang <zone>" in both languages (section 7).
