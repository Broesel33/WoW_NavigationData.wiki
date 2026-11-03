[English](Home) | [Deutsch](Home-de)

# World of Warcraft – Navigation Data

Walking-navigation data for World of Warcraft, made for addons that guide blind players.

**Contents:** [Overview](#1-overview) · [What we have](#2-what-we-have) · [Gaps](#3-gaps) · [Key figures](#4-key-figures) · [Demo routes](#5-demo-routes) · [Demo addon](#6-demo-addon) · [Technical pages](#7-technical-pages)

## 1. Overview

This repository provides up-to-date navigation data for World of Warcraft. An addon that reads the data can answer the question "how do I walk from here to the innkeeper?" with a short list of waypoints, each of them reachable by walking straight from the previous one.

### What is navigation data?

The navigation data consists of two layers:

- **Physical layer** (`navdata.lua`): the waypoint network of a zone.
- **Logical layer** (`logical_targets.lua` and `dyn_targets.lua`): the places a player may want to walk to.

Each layer is a collection of coordinates (X/Y/Z). A physical waypoint stands for a unique, visitable place in the world, and a link between two waypoints is a guaranteed walkable connection. X and Y are always set; Z is set for all physical waypoints and, where available, for logical targets.

- The physical layer guarantees a coverage of at least 95 % of the walkable ground of every zone: from at least 95 % of the positions on walkable terrain a route to the network exists.
- The logical layer holds all known spawns of NPCs, mobs, objects, herbs and ores in the same coordinate system, so that an addon can attach them to the physical layer.
- The dynamic targets describe all known portals, boat and zeppelin docks, elevators, dungeon entrances and the crossings between neighbouring zones. They also hold fishing spots: places to stand and fish at the waters of 45 zones.

### What is it for?

The navigation data is used by addons for the blind community to allow as much self-playing as possible. Currently WowVision uses the data.

### Supported version

Currently the following WoW version is supported:

- WoW Forever (client series 1.60.1)

The data will be kept up to date. Other game versions and expansions are not covered.

### Restrictions

Dungeons are not included, only the dungeon entrances. Routes are always on foot; see [Gaps](#3-gaps).

### Bugs and issues

Please feel free to send me bugs, problems and issues you have found (GitHub issues of this repository).

## 2. What we have

The data covers **51 zones with walking navigation on 4 maps**: 26 zones of the Eastern Kingdoms, 23 zones of Kalimdor, the island Zephras Isle on the elemental plane and the Deeprun Tram as a transit area. 6 of the zones are cities (Stormwind City, Ironforge, Undercity, Darnassus, Orgrimmar, Thunder Bluff).

| Map | Native map ID | Zones | Of which cities | Waypoints | Targets |
| --- | ---: | ---: | ---: | ---: | ---: |
| Eastern Kingdoms | 0 | 26 | 3 | 376,799 | 59,585 |
| Kalimdor | 1 | 23 | 3 | 456,500 | 48,563 |
| Zephras Isle (own map, elemental plane) | 2991 | 1 | 0 | 26,569 | 33,633 |
| Deeprun Tram (transit area) | 369 | 1 | 0 | 965 | 12 |
| **Total** |  | **51** | **6** | **860,833** | **141,793** |

### What the data contains

- **Physical waypoint network.** A sparse net of waypoints and straight links between them (860,833 waypoints, 2,131,928 links), plus a grid of attachment cells that ties any position of a zone to the network. Open terrain, fine terrain (buildings, stairs, caves, bridges) and water are distinguished.
- **Catalogues of places** (141,793 targets): NPCs (27,606: quest givers, vendors, trainers, flight masters, innkeepers, bankers, auctioneers, and more), creatures (62,367 mobs and 18,390 further creatures), and game objects (33,374: chests, herb and ore veins, anvils, forges, and more) and 56 mailboxes. Every target carries a position, an English and a German name and, where known, a height.
- **Transit and crossings** (235 dynamic targets): dungeon entrances, portals, elevators, boat and zeppelin docks, the stops of the Deeprun Tram, the dive point of the Ruins of Blackfathom and 140 recommended crossings between neighbouring zones.
- **Fishing spots** (788 dynamic targets in 45 zones): places to stand and fish, two to four per body of water, on the shore, on a pier or in shallow water, with the direction to the water. The zones without fishing spots are the Deeprun Tram, Ironforge, Undercity, Badlands, Blasted Lands and Felwood.
- **Seams between zones** (3,318 seams between 63 pairs of neighbouring zones): short walkable joints that let a route continue across a zone border, on land and through water.
- **Faction outposts.** 41 zones mark the outposts and capital cities of the Alliance and the Horde in their network, so that a router can keep a player out of hostile towns.

### Zones by continent

**Eastern Kingdoms** (26 zones)

| Zone | Level | Waypoints | Targets |
| --- | --- | ---: | ---: |
| Alterac Mountains | 30–40 | 16,700 | 2,176 |
| Arathi Highlands | 30–40 | 13,292 | 2,931 |
| Badlands | 35–45 | 7,280 | 1,329 |
| Blasted Lands | 47–55 | 7,513 | 1,341 |
| Burning Steppes | 50–59 | 10,132 | 1,172 |
| Deadwind Pass | 55–60 | 4,783 | 147 |
| Dun Morogh | 1–10 | 20,405 | 4,362 |
| Duskwood | 18–30 | 13,662 | 2,828 |
| Eastern Plaguelands | 54–60 | 26,987 | 2,545 |
| Elwynn Forest | 1–10 | 14,378 | 2,960 |
| Hillsbrad Foothills | 20–30 | 11,775 | 2,207 |
| Ironforge | city | 1,676 | 752 |
| Loch Modan | 10–20 | 21,291 | 1,918 |
| Redridge Mountains | 15–25 | 11,011 | 2,436 |
| Riverglades | 36–44 | 28,762 | 485 |
| Searing Gorge | 43–50 | 6,721 | 1,439 |
| Silverpine Forest | 10–20 | 18,396 | 2,279 |
| Stormwind City | city | 6,477 | 1,107 |
| Stranglethorn Vale | 30–45 | 29,719 | 5,011 |
| Swamp of Sorrows | 35–45 | 10,274 | 1,513 |
| The Hinterlands | 40–50 | 19,420 | 2,471 |
| Tirisfal Glades | 1–10 | 18,457 | 6,667 |
| Undercity | city | 2,957 | 1,011 |
| Western Plaguelands | 51–58 | 21,031 | 1,716 |
| Westfall | 10–20 | 8,795 | 2,827 |
| Wetlands | 20–30 | 24,905 | 3,955 |
| **Total (26)** |  | **376,799** | **59,585** |

**Kalimdor** (23 zones)

| Zone | Level | Waypoints | Targets |
| --- | --- | ---: | ---: |
| Ashenvale | 19–30 | 53,517 | 3,698 |
| Azshara | 45–55 | 35,423 | 2,352 |
| Darkshore | 10–20 | 16,851 | 2,820 |
| Darnassus | city | 5,070 | 301 |
| Desolace | 30–40 | 20,483 | 2,171 |
| Durotar | 1–10 | 19,439 | 4,802 |
| Dustwallow Marsh | 35–45 | 21,491 | 1,808 |
| Felwood | 47–54 | 18,921 | 1,220 |
| Feralas | 41–60 | 36,850 | 2,630 |
| Moonglade | 1–60 | 4,973 | 196 |
| Mount Hyjal | 55–60 | 12,042 | 164 |
| Mulgore | 1–10 | 12,975 | 2,877 |
| Orgrimmar | city | 2,864 | 1,045 |
| Shen'dralas | not confirmed | 3,868 | 90 |
| Silithus | 55–60 | 16,151 | 1,984 |
| Stonetalon Mountains | 15–25 | 17,840 | 1,963 |
| Tanaris | 40–50 | 30,676 | 2,836 |
| Teldrassil | 1–10 | 17,909 | 3,016 |
| The Barrens | 10–35 | 47,775 | 6,706 |
| Thousand Needles | 25–35 | 13,691 | 2,152 |
| Thunder Bluff | city | 3,122 | 386 |
| Un'Goro Crater | 48–55 | 15,578 | 1,661 |
| Winterspring | 55–60 | 28,991 | 1,685 |
| **Total (23)** |  | **456,500** | **48,563** |

**Elemental plane and transit area**

| Zone | Level | Waypoints | Targets |
| --- | --- | ---: | ---: |
| Zephras Isle | 1–12 | 26,569 | 33,633 |
| Deeprun Tram | transit | 965 | 12 |

Level ranges are the recommended ranges of the zones in WoW Forever and serve as an orientation, not as an entry limit. Targets are counted without the transit targets of the dynamic catalogues.

## 3. Gaps

The known gaps, stated plainly:

- **On foot only.** Boats, zeppelins, skyboats, the Deeprun Tram and flight paths are not part of a route. Their docks and waiting points are targets, so a player can be guided to the dock and takes the vehicle personally. Walking into a portal or into a trigger and riding an elevator count as walking.
- **No dungeon, raid or battleground interiors.** There are 20 dungeon entrance targets for 15 dungeons; the insides do not exist. Some entrances are missing: there is, for example, no entrance target for Wailing Caverns, Razorfen Downs or Zul'Farrak.
- **Ruins of Gilneas are not included.** The area has no terrain in the game client.
- **Some places cannot be reached.** Dalaran in the Alterac Mountains is reachable, but three people in the city (Conjurer Weinhaus, Fuzz and Archmage Ansirem Runeweaver) cannot be reached. A few places in Shatterspear Vale (Darkshore) lie in an isolated part of the water and are not reachable. Targets that cannot be reached are not in the catalogues.
- **Water is two-dimensional.** A body of water has one surface; there are no diving routes into flooded caves. The one exception is the dive transition at the Ruins of Blackfathom in Darkshore, a pair of points that work like a portal ("Dive here" / "Surface here").
- **Some targets are approximate.** 47,880 of the 141,793 targets (33.8 %) carry the approximate flag: their position lies outside every attachment cell and is attached to the nearest one. The addon then says "approximate" and gives the distance.
- **Floors are not always unique.** 4,776 targets have no known height and lie over several floors; the data lists the possible floor heights, and the player has to choose. The game client does not report a usable player height in the open world, so stacked floors (stairs, towers, multi-storey buildings) can be ambiguous at the start of a route.
- **Creature positions are spawn points,** and creatures move. Creatures without a known role have the category `npc_or_mob`. 3,074 of 12,271 name entries have no separate German name and fall back to the English one.
- **No danger detection.** Targets and waypoints carry no information about enemy creatures or their levels.
- **Faction outposts are marked, not forbidden.** 41 of 51 zones carry the marking; the other 10 zones are neutral. The marking is data only; avoiding hostile towns is the job of the consumer (the demo addon avoids them when it can and warns when a route has to lead through one).

## 4. Key figures

All figures are counted from the files in the `Forever` folder of this repository.

| Figure | Value |
| --- | --- |
| Zones with navigation | 51 (26 Eastern Kingdoms, 23 Kalimdor, 1 Zephras Isle, 1 Deeprun Tram) |
| Waypoints | 860,833 (179,932 open terrain, 639,295 fine terrain, 41,606 water) |
| Links | 2,131,928 (1,169,211 in fine terrain, 202,457 on roads, 54,767 swimming) |
| Direction of links | 99.82 % two-way (2,128,026), 2,338 and 1,564 one-way |
| Links per waypoint | 2.48 |
| Attachment cells | 925,375 (672,145 open, 144,906 fine, 108,324 water) |
| Seams between zones | 3,318 (1,533 through water), 63 pairs of zones |
| Logical targets | 141,793 in 12,271 name entries |
| – by kind | 62,367 mobs, 33,374 game objects, 27,606 NPCs, 18,390 creatures, 56 mailboxes |
| – by role (a target can carry several roles) | 3,463 quest givers, 1,727 vendors, 877 trainers, 87 innkeepers, 61 flight masters, 44 stable masters, 28 auctioneers, 46 bankers, 84 spirit healers, 56 mailboxes |
| – objects | 14,502 chests, 13,572 herb and ore veins, 203 anvils, 79 forges, 252 interaction objects, 220 quest items |
| Dynamic targets | 235 without fishing spots: 140 zone crossings and 95 transit facilities |
| – transit facilities | 20 dungeon entrances, 34 elevator platforms, 15 boat docks, 10 zeppelin docks, 8 tram targets, 6 portals, 2 dive points |
| Fishing spots | 788 in 45 zones (779 on the shore, 9 on a pier, quay or bridge) |
| Transit links (actions) | 52: 38 elevator, 8 tram, 4 portal, 1 dive, 1 surface |
| Largest zone by waypoints | Ashenvale: 53,517 waypoints, 100,941 links |
| Largest data file | The Barrens, `navdata.lua`: 2.59 MB |
| Most targets in a zone | Zephras Isle: 33,633 |
| Smallest zone | Deeprun Tram: 965 waypoints |
| Faction marking | 41 zones; 46,251 waypoints in Alliance places, 27,468 in Horde places |
| Coverage of walkable ground | at least 95 % in every zone; between 95.6 % (Orgrimmar) and 99.4 % (Mulgore) |
| Reachable target groups | at least 95 % in every zone; lowest 95.0 % (Undercity), 23 zones at 99 % or more, 7 zones at 100 % |
| Targets that attach to the main network | 141,709 of 141,793 (99.94 %); counted with the target resolver of the demo addon: the target attaches to a waypoint in the main connected part of its zone |
| Data size | 157 files, 55.2 MB, 331,796 lines of Lua |
| – by file kind | `navdata.lua` 45.0 MB, `logical_targets.lua` 9.3 MB, `dyn_targets.lua` 1.20 MB, 4 index files |

A target group is all the spawns of one creature or object (for example all the boars of a zone); one reachable member is enough for the group to count as reachable. Coverage and target reachability are measured on the whole zone; they describe this release of the data and are not a guarantee for every single position in the game world.

## 5. Demo routes

The routes below were measured with the route search of the demo addon (the same search that the addon uses in the game) on the data of the `Forever` folder. Start and goal are real catalogue entries: a route starts at the position of the first NPC and ends at the position of the second target. Default settings were used: comfort level 60, hostile outposts avoided, an Alliance player for Alliance routes and a Horde player for Horde routes.

| # | Route | Zones | Length (yd) | Straight line (yd) | Waypoints | Road | Kind / notes |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | Innkeeper Allison → Newton Burnside (banker) | Stormwind City | 127 | 91 | 13 | 0 % | city; 82 % FINE |
| 2 | Innkeeper Norman → Randolph Montague (banker) | Undercity | 172 | 39 | 15 | 0 % | city, several levels; 62 % FINE |
| 3 | Innkeeper Saelienne → Auctioneer Golothas | Darnassus | 385 | 296 | 12 | 23 % | city |
| 4 | Innkeeper Farley → Llane Beshere (warrior trainer) | Elwynn Forest | 860 | 589 | 28 | 78 % | building interior (abbey) |
| 5 | Innkeeper Farley → Kobold Miner | Elwynn Forest | 827 | 353 | 32 | 50 % | cave (mine) |
| 6 | Innkeeper Heather → Dungeon entrance: Deadmines | Westfall | 1,381 | 754 | 67 | 22 % | cave (mine entrance); 51 % FINE |
| 7 | Innkeeper Firebrew → Innkeeper Belm | Ironforge → Dun Morogh | 1,131 | 828 | 43 | 20 % | city to open terrain |
| 8 | Innkeeper Renee → Innkeeper Norman | Tirisfal Glades → Undercity | 1,126 | 634 | 66 | 46 % | zone change, underground city; 1 elevator |
| 9 | Innkeeper Keldamyr → Innkeeper Saelienne | Teldrassil → Darnassus | 1,798 | 1,284 | 51 | 64 % | zone change, city |
| 10 | Coriella Calmbreeze (innkeeper) → Donaal Downbreeze (innkeeper) | Zephras Isle | 2,161 | 1,477 | 61 | 29 % | island |
| 11 | Innkeeper Shaussiy → Dungeon entrance: Blackfathom Deeps | Darkshore | 2,714 | 2,171 | 63 | 14 % | coast, dive into flooded ruins; 1 dive transition |
| 12 | Innkeeper Grosk → Innkeeper Boorand Plainswind | Durotar → The Barrens | 2,758 | 2,174 | 47 | 49 % | open terrain, zone change |
| 13 | Innkeeper Norman → Innkeeper Bates | Undercity → Tirisfal Glades → Silverpine Forest | 2,828 | 1,806 | 73 | 59 % | 3 zones |
| 14 | Innkeeper Allison → Innkeeper Heather | Stormwind City → Elwynn Forest → Westfall | 2,875 | 1,852 | 53 | 37 % | 3 zones |
| 15 | Innkeeper Hearthstove → Innkeeper Brianna | Loch Modan → Badlands → Riverglades → Redridge Mountains | 5,380 | 3,932 | 113 | 43 % | 4 zones |
| 16 | Innkeeper Gryshka → Innkeeper Pala | Orgrimmar → Durotar → The Barrens → Mulgore → Thunder Bluff | 8,384 | 5,354 | 124 | 49 % | 5 zones; 1 elevator |

How to read the table:

- **Length** is the walking distance along the announced waypoints, from the first waypoint to the target position. **Straight line** is the horizontal distance between start and goal.
- **Waypoints** is the number of waypoints the addon announces, including the first waypoint and the end point at the target. Routes with an elevator or a dive transition are announced in two stages; the number is the sum of both stages.
- **Road** is the share of the route length that runs on links marked as road. Cities and caves contain few or no road links.
- **FINE** is the share of the length in fine terrain (buildings, stairs, caves, narrow passages), where waypoints are closer together and the route is more precise.
- Routes 8 and 16 each contain one elevator, route 11 one dive transition; all other routes consist only of walking.

## 6. Demo addon

The folder `DemoAddon/WowVisionNavigation` holds a working reference addon that shows how the data can be read and turned into audible route guidance. It reads the game state only and never controls the character.

**Requirements**

- WoW Forever client (interface 16001).
- The navigation data in the `maps` folder of the addon.
- Optional partner addons: **WowVision** (accessible target list window and turning with the I key; without it the demo uses its own fallback list window and turns the character with the camera) and **Questie** (quest objectives for `/vn q` when the game's own quest data has none).

**Installation in three steps**

1. Copy the addon folder `WowVisionNavigation` from `DemoAddon` into the `AddOns` folder of your WoW installation.
2. Copy the navigation data you want to use into the `maps` folder of the addon, keeping the layout: `Forever/EasternKingdoms` becomes `WowVisionNavigation/maps/EasternKingdoms`, and likewise for `Kalimdor`, `ZephrasIsle` and `DeeprunTram`. The `.toc` file lists every file under `maps`.
3. Start the game and open the target list with `/vn`.

**How it works, in plain words**

1. **Choose a target.** `/vn` opens a search window. You type part of a name, a category or a zone, press Enter, browse the hits with the arrow keys (every selection is also written to the chat for screen readers) and press Enter to start the route. The list shows the nearest hits first.
2. **The route is calculated.** The addon finds the waypoint network under your position, attaches the target to it and searches the best way, across zone borders where necessary. It then tells you how many waypoints the route has.
3. **Acoustic guidance.** A beacon tone points to the next waypoint: its stereo position shows the direction, and it repeats faster the more exactly you face the waypoint and the closer you are. A click marks that you are aligned, a clack that you left the aligned direction. Short sounds tell you that a waypoint was reached, that the target was reached and that the route was recalculated. The I key turns your character roughly towards the current waypoint.
4. **Arrival.** A waypoint counts as reached when you are within its arrival radius, have crossed its door line, or have crossed the bisector at a bend of open terrain. Then the next waypoint is announced.

**Selected commands** (German words work as well as English words)

| Command | Meaning |
| --- | --- |
| `/vn` | opens the target list for routes |
| `/vn direct` | free orientation to exactly one target, without a route |
| `/vn here` | sets a start point (the NPC or place where you are standing) |
| `/vn status` | shows the state of the navigation |
| `/vn stop` | ends the navigation |
| `/vn new` | recalculates the route from the current position |
| `/vn prev`, `/vn next` | one waypoint back or forward |
| `/vn level <number>` | chooses a floor when the target is ambiguous |
| `/vn comfort [0-300]` | how much longer a route may be to stay on roads (default 60) |
| `/vn outposts [on\|off]` | avoid outposts and capitals of the opposing faction (default on) |
| `/vn lang [de\|en\|auto]` | text language; the addon speaks German on a German client and English otherwise |
| `/vn help` | lists all commands |

The addon speaks German and English. All commands, settings and the internals are described on the page [Technical Demo Addon](Technical-Demo-Addon).

## 7. Technical pages

- [Technical Map Data](Technical-Map-Data): folder structure, coordinates, file formats of `index.lua`, `navdata.lua`, `logical_targets.lua` and `dyn_targets.lua`, zone crossings, how to use the data in your own addon, guarantees, versions and limitations.
- [Technical Demo Addon](Technical-Demo-Addon): files, data flow, route search, guidance, targets, transit, localization, sounds, commands and settings of the demo addon.
