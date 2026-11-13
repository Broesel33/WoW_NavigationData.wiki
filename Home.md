[English](Home) | [Deutsch](Home-de)

# World of Warcraft – Navigation Data

Walking-navigation data for World of Warcraft, made for addons that guide blind players.

**Contents:** [Overview](#1-overview) · [What we have](#2-what-we-have) · [Gaps](#3-gaps) · [Key figures](#4-key-figures) · [Demo routes](#5-demo-routes) · [Demo addon](#6-demo-addon) · [Technical pages](#7-technical-pages)

## 1. Overview

This repository provides up-to-date navigation data for World of Warcraft. An addon that reads the data can answer the question "how do I walk from here to the innkeeper?" with a short list of waypoints, each of them reachable by walking straight from the previous one.

### What is navigation data?

The navigation data consists of two layers:

- **Physical layer** (`navdata.lua`): the waypoint network of a zone.
- **Logical layer** (`logical_targets.lua` and `dyn_targets.lua`): the places a player may want to walk to. Every target that a player can reach has a waypoint of its own on its access point, so that a route to it ends exactly on that waypoint.

Each layer is a collection of coordinates (X/Y/Z). A physical waypoint stands for a unique, visitable place in the world, and a link between two waypoints is a guaranteed walkable connection. X and Y are always set; Z is set for all physical waypoints and, where available, for logical targets.

- The physical layer guarantees a coverage of at least 95 % of the walkable ground of every zone: from at least 95 % of the positions on walkable terrain a route to the network exists.
- The logical layer holds all known spawns of NPCs, mobs, objects, herbs and ores in the same coordinate system, so that an addon can attach them to the physical layer.
- The dynamic targets describe all known portals, boat and zeppelin docks (each with the point on board), elevators, dungeon entrances and the crossings between neighbouring zones. They also hold fishing spots (places to stand and fish at the waters of 45 zones) and the central points of caves, mines and tunnels.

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
| Eastern Kingdoms | 0 | 26 | 3 | 627,626 | 63,134 |
| Kalimdor | 1 | 23 | 3 | 726,886 | 53,193 |
| Zephras Isle (own map, elemental plane) | 2991 | 1 | 0 | 38,340 | 8,369 |
| Deeprun Tram (transit area) | 369 | 1 | 0 | 32 | 3 |
| **Total** |  | **51** | **6** | **1,392,884** | **124,699** |

### What the data contains

- **Physical waypoint network.** A net of waypoints and straight links between them (1,392,884 waypoints, 12,744,868 links), plus a grid of attachment cells that ties a position of a zone to the network. Open terrain, fine terrain (buildings, stairs, caves, bridges) and water are distinguished. The seabed below deep water is not part of the land network.
- **Catalogues of places** (124,699 targets): NPCs (14,612: quest givers, vendors, trainers, flight masters, innkeepers, bankers, auctioneers, and more), creatures (45,649 mobs and 18,539 further creatures), game objects (45,691: chests, herb and ore veins, anvils, forges, and more), 56 mailboxes, 147 quest exploration areas and 5 dungeon entrances with an approximate position. Every target carries a position, an English and a German name and, where known, a height. 99.8 % of the targets have a waypoint of their own.
- **Transit and crossings** (277 dynamic targets): dungeon entrances, portals, elevators, boat and zeppelin docks with their points on board, the points of the Deeprun Tram, the dive points at the Ruins of Blackfathom and the Sunken Temple, the portals and the Wind Bridge of Zephras Isle, and 140 recommended crossings between neighbouring zones.
- **Fishing spots** (793 dynamic targets in 45 zones): places to stand and fish, two to four per body of water, on the shore, on a pier or in shallow water, with the direction to the water. The zones without fishing spots are the Deeprun Tram, Ironforge, Undercity, Badlands, Blasted Lands and Felwood.
- **Cave centre points** (39 dynamic targets in 16 zones): the central point of a named cave, mine or tunnel; a cave with several large chambers has one point per chamber.
- **Seams between zones** (3,042 seams between 64 pairs of neighbouring zones): short walkable joints that let a route continue across a zone border, on land and through water.
- **Faction outposts.** 41 zones mark the outposts and capital cities of the Alliance and the Horde in their network, so that a router can keep a player out of hostile towns.

### Zones by continent

**Eastern Kingdoms** (26 zones)

| Zone | Level | Waypoints | Targets |
| --- | --- | ---: | ---: |
| Alterac Mountains | 30–40 | 25,618 | 2,787 |
| Arathi Highlands | 30–40 | 21,739 | 3,211 |
| Badlands | 35–45 | 12,307 | 1,373 |
| Blasted Lands | 47–55 | 12,503 | 1,399 |
| Burning Steppes | 50–59 | 18,059 | 1,277 |
| Deadwind Pass | 55–60 | 5,737 | 146 |
| Dun Morogh | 1–10 | 35,143 | 3,193 |
| Duskwood | 18–30 | 28,973 | 3,179 |
| Eastern Plaguelands | 54–60 | 50,767 | 2,962 |
| Elwynn Forest | 1–10 | 28,075 | 3,929 |
| Hillsbrad Foothills | 20–30 | 21,955 | 2,578 |
| Ironforge | city | 2,717 | 686 |
| Loch Modan | 10–20 | 27,091 | 2,246 |
| Redridge Mountains | 15–25 | 18,548 | 2,977 |
| Riverglades | 36–44 | 44,066 | 707 |
| Searing Gorge | 43–50 | 11,852 | 1,625 |
| Silverpine Forest | 10–20 | 29,228 | 3,246 |
| Stormwind City | city | 9,896 | 1,187 |
| Stranglethorn Vale | 30–45 | 47,611 | 5,414 |
| Swamp of Sorrows | 35–45 | 18,437 | 1,772 |
| The Hinterlands | 40–50 | 30,605 | 2,706 |
| Tirisfal Glades | 1–10 | 37,191 | 5,053 |
| Undercity | city | 4,312 | 822 |
| Western Plaguelands | 51–58 | 32,647 | 1,797 |
| Westfall | 10–20 | 16,536 | 3,033 |
| Wetlands | 20–30 | 36,013 | 3,829 |
| **Total (26)** |  | **627,626** | **63,134** |

**Kalimdor** (23 zones)

| Zone | Level | Waypoints | Targets |
| --- | --- | ---: | ---: |
| Ashenvale | 19–30 | 84,442 | 4,214 |
| Azshara | 45–55 | 47,237 | 2,909 |
| Darkshore | 10–20 | 32,452 | 3,030 |
| Darnassus | city | 7,057 | 467 |
| Desolace | 30–40 | 33,534 | 2,631 |
| Durotar | 1–10 | 30,470 | 3,968 |
| Dustwallow Marsh | 35–45 | 37,248 | 2,124 |
| Felwood | 47–54 | 29,466 | 1,601 |
| Feralas | 41–60 | 59,332 | 3,004 |
| Moonglade | 1–60 | 7,293 | 258 |
| Mount Hyjal | 55–60 | 20,128 | 152 |
| Mulgore | 1–10 | 21,963 | 3,600 |
| Orgrimmar | city | 4,560 | 935 |
| Shen'dralas | not confirmed | 6,855 | 149 |
| Silithus | 55–60 | 26,152 | 2,166 |
| Stonetalon Mountains | 15–25 | 30,628 | 2,332 |
| Tanaris | 40–50 | 41,339 | 3,119 |
| Teldrassil | 1–10 | 26,867 | 2,759 |
| The Barrens | 10–35 | 79,399 | 6,960 |
| Thousand Needles | 25–35 | 22,244 | 2,531 |
| Thunder Bluff | city | 4,396 | 458 |
| Un'Goro Crater | 48–55 | 24,499 | 1,769 |
| Winterspring | 55–60 | 49,325 | 2,057 |
| **Total (23)** |  | **726,886** | **53,193** |

**Elemental plane and transit area**

| Zone | Level | Waypoints | Targets |
| --- | --- | ---: | ---: |
| Zephras Isle | 1–12 | 38,340 | 8,369 |
| Deeprun Tram | transit | 32 | 3 |

Level ranges are the recommended ranges of the zones in WoW Forever and serve as an orientation, not as an entry limit. Targets are counted without the transit targets of the dynamic catalogues.

## 3. Gaps

The known gaps, stated plainly:

- **On foot only.** Boats, zeppelins, skyboats, the Deeprun Tram and flight paths are not part of a route. A dock is a target, and every dock has a second target, the point on board on the deck of the vessel, so a player is guided to the dock and on to the point on board and takes the vehicle personally. Portals, elevators and teleports can be parts of the route to a dock. Walking into a portal or into a trigger, clicking a portal on Zephras Isle, waiting for the Wind Bridge and riding an elevator count as walking.
- **No dungeon, raid or battleground interiors.** There are 25 dungeon entrance targets for 17 dungeons; the insides do not exist. Some entrances are only approximate: Zul'Farrak and four further entrances have an approximate position in the catalogue.
- **Ruins of Gilneas are not included.** The area has no terrain in the game client.
- **Some places cannot be reached.** Dalaran in the Alterac Mountains is reachable, but three people in the city (Conjurer Weinhaus, Fuzz and Archmage Ansirem Runeweaver) cannot be reached. A few places in Shatterspear Vale (Darkshore) lie in an isolated part of the water and are not reachable. Targets that cannot be reached are not in the catalogues, with one exception: quest objectives are never removed, and a few of them lie where there is no walkable ground.
- **Water is two-dimensional.** A body of water has one surface; there are no diving routes into flooded caves, and the seabed below deep water is not part of the land network. The one exception is the dive transition at the Ruins of Blackfathom in Darkshore, a pair of points that work like a portal ("Dive here" / "Surface here"). At the Sunken Temple in the Swamp of Sorrows a "Dive here" point is a target only.
- **Some positions on Zephras Isle are estimates.** The portals and the Wind Bridge of Zephras Isle carry estimated positions (marked as approximate); the player clicks the portals and waits at the Wind Bridge for its signal.
- **Some targets are approximate.** 132 of the 124,699 targets (0.1 %) carry the approximate flag: they have no waypoint of their own, the route leads to the nearest waypoint within 30 yd, and the rest is an unchecked straight line. The addon then says "approximate" and gives the distance.
- **Floors are not always unique.** 2,367 targets have no known height and lie over several floors; the data lists the possible floor heights. The demo addon asks the player only where there is a choice. The game client does not report a usable player height in the open world, so stacked floors (stairs, towers, multi-storey buildings) can be ambiguous at the start of a route.
- **Creature positions are spawn points,** and creatures move. Creatures without a known role have the category `npc_or_mob`. 3,131 of 13,013 name entries have no separate German name and fall back to the English one.
- **No danger detection.** Targets and waypoints carry no information about enemy creatures or their levels.
- **Faction outposts are marked, not forbidden.** 41 of 51 zones carry the marking; the other 10 zones are neutral. The marking is data only; avoiding hostile towns is the job of the consumer (the demo addon avoids them when it can and warns when a route has to lead through one).

## 4. Key figures

All figures are counted from the files in the `Forever` folder of this repository.

| Figure | Value |
| --- | --- |
| Zones with navigation | 51 (26 Eastern Kingdoms, 23 Kalimdor, 1 Zephras Isle, 1 Deeprun Tram) |
| Waypoints | 1,392,884 (14,228 open terrain, 1,331,456 fine terrain, 47,200 water) |
| Links | 12,744,868 (8,953,500 in fine terrain, 545,344 on roads, 64,698 swimming) |
| Direction of links | 99.99 % two-way (12,743,228), 1,019 and 621 one-way |
| Links per waypoint | 9.15 |
| Attachment cells | 900,638 (641,176 open, 151,142 fine, 108,320 water) |
| Seams between zones | 3,042 (1,443 through water), 64 pairs of zones |
| Logical targets | 124,699 in 13,013 name entries |
| – by kind | 45,649 mobs, 18,539 creatures, 14,612 NPCs, 12,057 game objects, 19,020 herb veins, 14,614 ore veins, 56 mailboxes, 147 quest exploration areas, 5 dungeon entrances |
| – by role (a target can carry several roles) | 2,880 quest givers, 1,356 vendors, 627 trainers, 73 innkeepers, 61 flight masters, 44 stable masters, 30 auctioneers, 43 bankers, 84 spirit healers, 56 mailboxes |
| – objects | 7,121 chests, 33,634 herb and ore veins, 203 anvils, 79 forges, 271 interaction objects, 238 quest items |
| Targets with a waypoint of their own | 124,419 of 124,699 (99.8 %), found by their coordinates (117,884) or by their node number (6,535); 132 targets (0.1 %) carry the approximate flag |
| Dynamic targets | 277 without fishing spots and cave centre points: 140 zone crossings and 137 transit facilities |
| – transit facilities | 25 dungeon entrances, 34 elevator platforms, 26 docks (16 boat, 10 zeppelin) with 26 points on board, 10 tram targets, 11 portal targets, 2 Wind Bridge points, 3 dive points |
| Fishing spots | 793 in 45 zones (785 on the shore, 8 on a pier, quay or bridge) |
| Cave centre points | 39 in 16 zones |
| Transit links (actions) | 52: 38 elevator, 4 tram, 7 portal, 1 Wind Bridge, 1 dive, 1 surface |
| Largest zone by waypoints | Ashenvale: 84,442 waypoints, 723,322 links |
| Largest data file | The Barrens, `navdata.lua`: 7.05 MB (limit per zone file: 7.5 MB) |
| Most targets in a zone | Zephras Isle: 8,369 |
| Smallest zone | Deeprun Tram: 32 waypoints |
| Faction marking | 41 zones; 71,172 waypoints in Alliance places, 45,952 in Horde places |
| Coverage of walkable ground | at least 95 % in every zone; between 97.9 % (Darnassus) and 99.7 % (Mulgore) in the 50 zones with a measurement |
| Reachable target groups | at least 95 % in every zone; lowest 98.8 % (Darkshore), 48 zones at 99 % or more, 35 zones at 100 % (50 zones with a measurement) |
| Data size | 157 files, 126.5 MB, 572,559 lines of Lua |
| – by file kind | `navdata.lua` 117.1 MB, `logical_targets.lua` 7.83 MB, `dyn_targets.lua` 1.26 MB, 4 index files 0.32 MB |

A target group is all the spawns of one creature or object (for example all the boars of a zone); one reachable member is enough for the group to count as reachable. Coverage and target reachability are measured on the whole zone (not for the Deeprun Tram); they describe this release of the data and are not a guarantee for every single position in the game world.

## 5. Demo routes

The routes below were measured with the route search of the demo addon (the same search that the addon uses in the game) on the data of the `Forever` folder. Start and goal are real catalogue entries: a route starts at the position of the first NPC and ends at the position of the second target. Default settings were used: comfort level 60, hostile outposts avoided, an Alliance player for Alliance routes and a Horde player for Horde routes.

| # | Route | Zones | Length (yd) | Straight line (yd) | Waypoints | Road | Kind / notes |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | Innkeeper Allison → Newton Burnside (banker) | Stormwind City | 90 | 91 | 6 | 0 % | city; 60 % FINE |
| 2 | Innkeeper Norman → Randolph Montague (banker) | Undercity | 34 | 39 | 4 | 0 % | city, several levels; 21 % FINE |
| 3 | Innkeeper Saelienne → Auctioneer Golothas | Darnassus | 374 | 296 | 10 | 91 % | city |
| 4 | Innkeeper Farley → Llane Beshere (warrior trainer) | Elwynn Forest | 777 | 589 | 22 | 63 % | building interior (abbey) |
| 5 | Innkeeper Farley → Kobold Miner | Elwynn Forest | 696 | 288 | 31 | 6 % | cave (mine) |
| 6 | Innkeeper Heather → Dungeon entrance: Deadmines | Westfall | 1,363 | 754 | 53 | 23 % | cave (mine entrance); 47 % FINE |
| 7 | Innkeeper Firebrew → Innkeeper Belm | Ironforge → Dun Morogh | 1,121 | 828 | 32 | 32 % | city to open terrain; 22 % FINE |
| 8 | Innkeeper Renee → Innkeeper Norman | Tirisfal Glades → Undercity | 939 | 634 | 44 | 48 % | zone change, underground city; 1 elevator |
| 9 | Innkeeper Keldamyr → Innkeeper Saelienne | Teldrassil → Darnassus | 1,698 | 1,284 | 48 | 68 % | zone change, city |
| 10 | Coriella Calmbreeze (innkeeper) → Donaal Downbreeze (innkeeper) | Zephras Isle | 2,411 | 1,525 | 43 | 76 % | island |
| 11 | Innkeeper Shaussiy → Dungeon entrance: Blackfathom Deeps | Darkshore | 2,547 | 2,171 | 49 | 18 % | coast, dive into flooded ruins; 1 dive transition |
| 12 | Innkeeper Grosk → Innkeeper Boorand Plainswind | Durotar → The Barrens | 2,703 | 2,174 | 41 | 50 % | open terrain, zone change |
| 13 | Innkeeper Norman → Innkeeper Bates | Undercity → Tirisfal Glades → Silverpine Forest | 2,843 | 1,806 | 65 | 83 % | 3 zones; 1 elevator |
| 14 | Innkeeper Allison → Innkeeper Heather | Stormwind City → Elwynn Forest → Westfall | 2,583 | 1,852 | 46 | 21 % | 3 zones |
| 15 | Innkeeper Hearthstove → Innkeeper Brianna | Loch Modan → Badlands → Riverglades → Redridge Mountains | 5,196 | 3,932 | 89 | 42 % | 4 zones |
| 16 | Innkeeper Gryshka → Innkeeper Pala | Orgrimmar → Durotar → The Barrens → Mulgore → Thunder Bluff | 8,194 | 5,354 | 113 | 55 % | 5 zones; 1 elevator |

How to read the table:

- **Length** is the walking distance along the announced waypoints, from the first waypoint to the target position. **Straight line** is the horizontal distance between start and goal.
- **Waypoints** is the number of waypoints the addon announces, including the first waypoint and the end point at the target. Routes with an elevator or a dive transition are announced in two stages; the number is the sum of both stages.
- **Road** is the share of the route length that runs on links marked as road. Cities and caves contain few or no road links.
- **FINE** is the share of the length in fine terrain (buildings, stairs, caves, narrow passages), where waypoints are closer together and the route is more precise.
- Routes 8, 13 and 16 each contain one elevator, route 11 one dive transition; all other routes consist only of walking.

## 6. Demo addon

The folder `DemoAddon/WowVisionNavigation` holds a working reference addon that shows how the data can be read and turned into audible route guidance. It reads the game state only and never controls the character.

**Requirements**

- WoW Forever client (interface 16001).
- The navigation data in the `maps` folder of the addon.
- Optional partner addon: **WowVision** (accessible target list window and turning with the I key; without it the demo uses its own fallback list window and turns the character with the camera).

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
| `/vn floor [on\|off]` | height-aware arrival: names the floor of a target that has a second level and waits for the right level (default off) |
| `/vn comfort [0-300]` | how much longer a route may be to stay on roads (default 60) |
| `/vn outposts [on\|off]` | avoid outposts and capitals of the opposing faction (default on) |
| `/vn lang [de\|en\|auto]` | text language; the addon speaks German on a German client and English otherwise |
| `/vn help` | lists all commands |

The addon speaks German and English. All commands, settings and the internals are described on the page [Technical Demo Addon](Technical-Demo-Addon).

## 7. Technical pages

- [Technical Map Data](Technical-Map-Data): folder structure, coordinates, file formats of `index.lua`, `navdata.lua`, `logical_targets.lua` and `dyn_targets.lua`, zone crossings, how to use the data in your own addon, guarantees, versions and limitations.
- [Technical Demo Addon](Technical-Demo-Addon): files, data flow, route search, guidance, targets, transit, localization, sounds, commands and settings of the demo addon.
