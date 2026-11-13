[English](Technical-Demo-Addon) | [Deutsch](Technical-Demo-Addon-de)

# Technical Demo Addon

This page describes the demo addon `DemoAddon/WowVisionNavigation`: its files, how data flows through it, how it searches and guides routes, how it handles targets and transit, its sounds, its commands and settings, and its limits. Everything here is read from the code of the addon. For the data formats see [Technical Map Data](Technical-Map-Data); for an overview see the [Home](Home) page.

**Contents:** [1 Files](#1-files-and-toc) · [2 Data flow](#2-data-flow) · [3 Zone loading](#3-zone-loading-and-decoding) · [4 Binding and route search](#4-binding-and-route-search) · [5 Guidance](#5-guidance) · [6 Targets](#6-targets) · [7 Transit](#7-transit) · [8 Localization](#8-localization) · [9 Sounds](#9-sounds) · [10 Commands](#10-commands) · [11 Settings](#11-settings-and-saved-variables) · [12 Limits](#12-limits)

## 1. Files and .toc

The addon reads the game state only and never controls the character (movement and interaction are never started by the addon; the only action on the character is the optional alignment with the I key, which turns the camera and hands its facing to the character).

`WowVisionNavigation.toc` declares `## Interface: 50504, 16001` (a client ignores the entry that does not match it; the data describes WoW Forever, interface 16001), `## SavedVariables: WowVisionNavigationDB` and one optional dependency on a partner addon. The `.toc` lists the Lua files in this order and then every data file under `maps/` (157 lines: the four continent indexes and the three files of each of the 51 zones):

| File | Lines | Task |
| --- | ---: | --- |
| `Localization.lua` | 1,050 | All player-facing texts in German and English, command aliases, spoken names of dynamic targets. |
| `TargetCatalog.lua` | 611 | The catalogues of the zones of the active continent: validation of the compact logical catalogues (`ValidateCatalog`, `ExpandCatalog`) including the node numbers `n` and `navFingerprint`, turning rows into one table per target on demand (`Materialize`), scanning the compact rows for the search (`Scan`, `Nearest`), providers. It refuses any other format of a logical catalogue. |
| `TargetResolver.lua` | 450 | Binds a target to its fixed node or, without one, to the attachment cells: exact, approximate or ambiguous (height bands, floors). Asks for a floor only where the player has a choice. |
| `TargetProviders.lua` | 56 | Live targets: the own corpse and group members. |
| `TargetSelection.lua` | 112 | The choice of a target: descriptions, floor selection, the commands `radius`, `tolerance`, `level`, `corpse`, `group`. |
| `NavNetwork.lua` | 2,041 | Decoder, graph over the zones, seams, attachment cells, A* search, faction avoidance, the fixed node of a target by its coordinates (`TargetNodeAt`). |
| `Guidance.lua` | 226 | Arrival at a waypoint, gate line, angle bisector, height along a link, height hint, floor-aware arrival, local re-entry. Pure functions on the network. |
| `WowVisionNavigation.lua` | 4,947 | The game integration: zone detection and loading, the live guidance loop, sounds, blockage handling, the target list windows, quest navigation, the `/vn` commands, events. |
| `ActionNavigation.lua` | 297 | Directed transit actions (portals, elevators, tram entrances, dive points, Wind Bridge): phases and confirmation; the arrival of a teleport without a height. |
| `DockNavigation.lua` | 354 | Docks and their points on board (the dock model without a waiting circle), waiting points of elevator platforms. |
| `FishingNavigation.lua` | 125 | Fishing spots: the water point in front of the standing point (orientation only), the arrival text and the direction tone. |
| `TransitActivation.lua` | 52 | Walk-in triggers: the point to walk from and the capture radius. |
| `Sounds/` | – | The audio cues (section 9): 2,280 files. |

The folder `DemoAddon/tests/` holds the tests of the addon (Lua 5.1 through the Python package lupa, with stubs of the game API, no game needed); `run_all.py` runs them one after the other (`--fast` leaves out the test with real zone data).

## 2. Data flow

```
index.lua  --> zone table + seam table   (at login)
navdata.lua --> raw tables WVN7[zoneId]  (at login, kept compact)
                     |
                     |  decode on demand (start zone, target zone, zones entered by a seam)
                     v
              decoded zone: x y z, area, radius, links with lengths and directions,
              extras (gates, branches, seams, actions), attachment cells
                     |
   player position --+-- bind start  (cell -> attachment, link point -> temporary waypoint)
   target (catalogue)+-- bind target (fixed node, else resolver: exact / approximate / ambiguous)
                     |
                     v
              A* over the union of all decoded zones (links, seams, allowed actions)
                     |
                     v
              route = list of waypoints  --> steering targets (branch points merged)
                     |
                     v
              guidance loop every 0.25 s: direction beacon, click/clack, arrival rules,
              blockage detection, announcements
```

## 3. Zone loading and decoding

**At login** (`ADDON_LOADED`) the addon reads the continent indexes into a table of zones and a table of seams, collects the world boxes of all UiMap IDs and sets up its settings. All data files are already in memory because the `.toc` lists them; the zone data stays compact.

**Finding the zone of the player** (`WowVisionNavigationZoneLoader`): the loader asks the client for the native map ID of the player (`UnitPosition`, and `GetInstanceInfo` inside instances) and walks up the parent maps of the best map for the player (at most 16 steps) until it finds a UiMap ID that is listed in the `uiMaps` of a zone. An instance such as the Deeprun Tram is found by its native map ID. Areas without a zone map of their own are resolved through the child map at the player's position. If the API does not answer yet, the loader retries up to 12 times at intervals of 0.5 s. It reacts to `PLAYER_ENTERING_WORLD`, `ZONE_CHANGED_NEW_AREA`, `ZONE_CHANGED` and `ZONE_CHANGED_INDOORS`; `PLAYER_DEAD` ends a running navigation.

**Activating a continent.** When the player enters a zone of another continent, the loader decodes the zone, prepares the target catalogues of all zones of that continent (validated, not expanded) and says that the zone data is activated. A move between two zones of the same continent keeps the running route (one graph). After activation it decodes the zones that share a seam with the current zone in the background, one per frame (`preload = false` in the settings switches this off). Decoded zones stay in memory.

**Decoding a zone** (`NavNetwork.LoadZone`) turns the raw tables into running sums for x, y and z (divided by 10), the code dictionary lookups (bits, area, arrival radius, `noExit`), the link table from `lo`, `lt` and `lf` (with the length of each link computed from the coordinates, and the adjacency in the allowed directions), the extras (gate half widths, branch pairs, seam IDs, capture records, actions, faction ranges) and the cell tables (origin, size, height band, attachments with mask). It checks that all field lengths agree with the header and refuses a broken zone. A world-aligned spatial index per cell class is created for the lookups.

## 4. Binding and route search

**Zones for a point.** `ZonesForPoint(x, y)` returns the zones whose world boxes contain the point, restricted to the native map the player is on. These zones are decoded on demand.

**Finding a cell.** `FindCell(x, y, z, options)` looks, for FINE cells first and then OPEN cells (a swimming player: WATER cells only), at the cells that contain the position and fit the height (band of the cell plus or minus 3 yd). If the height is known, the nearest band middle wins. If it is not known, a cell attached to a waypoint of the running route wins; then the band nearest to the last known height; otherwise the position is ambiguous, unless all bands are at most 2 yd apart. Without a cell, the nearest cell within 3 yd (start) or 30 yd (target) is taken.

**Choosing the attachment.** `ChooseAttachment` prefers the attachments whose 4 x 4 field mask has the bit of the field of the position set (nearest first), then those of the eight neighbouring fields, then all attachments of the cell. A link-point attachment becomes a virtual waypoint (IDs from 10^12) that is joined to both ends of its link, subject to the link's direction. `StartBindings` also offers the other attachments of the cell and of neighbouring cells when no route is found from the first one. A swimming start binds to water attachments only and otherwise to the nearest water exit within 100 yd.

**Comparing the checked attachments.** `CertifiedBindings` lists, for a point inside its cell, the attachments whose field mask has the bit of the field of the point set (the field-mask choice first, then the others by distance). For a point outside the cell (an approach) or without such an attachment the list holds only the choice. Attachments of neighbouring cells and attachments without the bit are never part of the list, because the walk to them is not proven. `Route` takes these lists as `startPool` and `targetPool` and searches from all start attachments at once: the walk from the player to an attachment is its initial cost, the walk from a target attachment to the target point is added at the end. The cheapest pair wins; with equal cost the order of the list decides. The result names the pair (`startBinding`, `targetBinding`). Faction avoidance opens the outposts of all candidates; the announcement refers to the chosen pair.

**A target's own node.** A logical target is bound to its fixed node first (`NavNetwork.TargetNodeAt`): the node whose x and y lie within 0.05 yd of the target and whose height fits (within the height tolerance; a water node holds everything under its surface) or, where the row carries `n` and the navdata of the zone has the fingerprint of the catalogue, the node `n`. The route ends exactly on that node. Without a node, the nearest waypoints within the search radius at the height of the target are tried (the last straight is unchecked: "approximate"), and only if none of them has a route do the attachment cells decide as described in section 6.

**Same link.** If the start and the target are link-point attachments of the same link, the route is the piece of that link between them: two waypoints, or one if the two points coincide. This applies when the direction of the link allows the piece and no edge penalty lies on the link; otherwise the search runs as usual.

**The search.** `NavNetwork.Route` runs A* over the union of all decoded zones. Neighbouring zones are decoded when the search enters them through a seam or an action.

| Edge | Cost |
| --- | --- |
| Link, in its allowed direction | `(length + HOP_COST) * factor`, with `HOP_COST` = 15 yd (the waypoint the player has to steer to; partial links to seam points, seams and actions carry none). Factor 1 for plain links, 1.5 for FINE links, `1.5 * (1 + p/100)` for swimming links. |
| Seam, in both directions | the cost of the seam record; water seams times `(1 + p/100)` |
| Action | the cost of the action, if allowed: walking actions (walk-in portals and triggers, clicked portals, the dive and surface actions, the Wind Bridge, elevators) are allowed; boarding a vehicle is not (`WalkingAction`). An action bound to a faction is used only for a player of that faction. |
| Blocked edge | plus 1000 yd on the edge between the last two waypoints when the player recalculates with `/vn new` (see section 5) |

`p` is the comfort level (default 60, range 0 to 300, `/vn comfort`). Every route is searched in two passes: (a) with the costs above, and (b) with the road factor `1 / (1 + p/100)` on road links. Pass (b) wins when its geometric length is at most `1 + p/100` times the length of pass (a); with `p = 0` there is no pass (b). The straight-line distance is the heuristic as long as no cheap teleporting action is loaded. The result has the waypoint path, the edges (links with flags, seams, actions, partial links), the geometric length and the pass used.

**Faction avoidance.** With a known player faction (`UnitFactionGroup`) the search first treats the waypoints marked as hostile in `W.factions` as blocked (connected hostile waypoints form one group). A group that holds the start or the target is open. If no route exists without a hostile waypoint, the route leads through and the addon warns; a route never fails because of an outpost. `/vn outposts on|off` switches the avoidance.

**After the search.** `SteeringTargets` removes a BRANCH waypoint that the route merely walks through over both halves of its split link. If the route contains an action, the route to the action waypoint is guided first; after the action has been confirmed and the arrival is proven, the addon continues from the arrival waypoint. For a target without a fixed node the end point is appended as a virtual point at the exact target position; a target with a fixed node, a dock and a walk-in trigger end on their node. The announcement "Route to '...' started (N waypoints)" counts the steering targets including this end point.

## 5. Guidance

The guidance loop runs every 0.25 s (`OnUpdate` with an accumulator). It reads the player position (the map API, converted to world coordinates through the world boxes; inside instances the native position), the facing, and for swimming the swimming state.

**Arrival** (`Guidance.Reached`). A waypoint counts as reached when one of three rules holds:

1. **Radius:** the horizontal distance is at most the arrival radius of the waypoint (from the data; the setting `/vn arrival <yards>` can raise it, 0 = off, 10 at most).
2. **Gate line:** for a GATE waypoint with a stored half width, the movement of the player crossed the line through the waypoint that is perpendicular to the incoming link, twice the half width long, in link direction.
3. **Angle bisector:** in OPEN terrain, the player has crossed the bisector at the waypoint (normal `u + v`, with `u` the incoming and `v` the outgoing direction; it lapses for a U-turn) and still stands in the attachment cell of the next waypoint (field bit set).

The end point at the target position counts as reached within 1.5 yd. For a walk-in trigger the point to walk from (`activationPreX/Y`, within 1.5 yd) is announced first, then the capture radius of the trigger (at most 1.5 yd).

**Height.** The game does not report a usable player height in the open world, so the addon works with the horizontal distance and keeps a route state: the height along the current link is interpolated linearly between its end points, the most recently steered waypoints (layer of the route state) decide among stacked cells, and the last known height chooses a band before the player is asked (`/vn level`). A fall or a measured deviation above 4 yd marks the height as uncertain. In water there is no height.

**Height hint and floor-aware arrival.** When a route starts, and again in the arrival text, the addon compares the height of the target with the height of the last waypoint of the route; if the target lies more than the height tolerance (default 3 yd, `/vn tolerance`) above or below, it adds "Target is above, about N yards." or "Target is below, about N yards." (always on). The optional floor-aware arrival (`/vn floor on|off`, default off) works where a second walkable level lies directly above or below the target (height bands of the cells at the target's X/Y): the arrival then names the floor of the target (downstairs, upstairs, on a middle level) and is not counted while the estimated height clearly points to the other level; the addon says so.

**Local re-entry** (`Guidance.Reenter`). If the player stands in an attachment cell whose attachment is a later point of the running route, with the field bit of the player set and the point closer than the current waypoint, the route continues there (no recalculation). The sound `rerouted` plays.

**Blockage handling.** If the player tries to walk but does not move (less than 1 yd in 0.5 s), a short notification sound of the game plays (at most every 0.5 s). If the player moves without getting closer to the waypoint (less than 2 yd of approach within 10 s although at least 5 yd were walked), the same handling starts. After 1.5 s of continuous blockage, once per episode, the addon writes an entry to `blockageTelemetry` (position, edge, distance, facing, speed) and tries, in this order: the local re-entry (above) and, at a door, the fallback by one waypoint (below). Otherwise it only keeps the telemetry. A new route is never calculated automatically: `/vn new` recalculates from the current position and puts a penalty of 1000 yd on the edge between the last two waypoints for the rest of the route.

**Final approach to a door.** Within 5 yd of a GATE waypoint, where the angular width of the passage is smaller than the finest bearing step (11.25 degrees), the beacon is replaced by three clearly separated cues at 0.3 s intervals: target on the left, target on the right, you look away (more than 75 degrees off). The click remains the fourth cue. `/vn finalapproach on|off` switches it (default on).

**Fallback at doors.** If the player drifts sideways from the line to a GATE waypoint farther than the arrival tolerance of the previous waypoint, the addon steps back by exactly one waypoint (once per waypoint within 20 s). `/vn fallback on|off` switches it (default on).

## 6. Targets

**Catalogue.** The logical catalogues of the zones of the active continent are validated when the continent is activated and kept in their compact form. Rows are turned into tables only when needed. A table has `id`, `kind`, `entry`, `nameEn`, `nameDe`, `category`, `searchAliases`, `nativeMapId`, `x`, `y`, `z`, `zStatus`, `availability`, `levels`, `radius`, `approx`, `targetNode` (the number `n`) and `navFingerprint`. The dynamic catalogues are used as rows as they are. A target must not contain graph bindings (the catalogue refuses fields such as `nodeId`).

**Search window** (`/vn`). The window opens without a list. Typing only changes the text; Enter searches and announces the first hit; further Enter starts the route for the marked hit; arrow keys, Home and End move through the list; Escape closes. The search text is matched against the name in both languages, the search aliases, the localised category names and the zone name (localised and English), so "Zephras" finds every target of Zephras Isle. At most 1,000 hits are returned, nearest first; if the limit cuts the list the addon says how many were shown. Every selection is written to the chat for screen readers. If WowVision is installed, the same search runs in a WowVision window (`wowVisionNavigationTargets`) with its own navigation and speech.

**Modes of the window.** `/vn` starts a route, `/vn here` sets a start point instead (only targets within 200 yd), `/vn direct` starts a free orientation to exactly one target without a route.

**Resolver** (`TargetResolver:Resolve`). A target of a catalogue that carries `navFingerprint` is bound to its fixed node first (section 4); only a target without a node falls through to the stages below. A target is bound in up to three stages, and a stage counts only if one of its candidates can be routed: (1) cells that contain the point and fit the height (tolerance 3 yd); (2) cells within the radius (30 yd) that fit the height: an approximate attachment; (3) with a known height, the same with twice the tolerance. `/vn radius` and `/vn tolerance` change the two values. Candidates are grouped into height bands (a band is at most the tolerance high). If several bands remain and the height is unknown or fits no band, the result is ambiguous and the player chooses with `/vn level <number>`; a target with a list `l` of floor heights offers its floors in the same way. The question is asked only where the player has a choice: when at least two of the offered floors can be reached from the start; with one reachable floor the route goes there without a question, and with none the addon says that there is no route from here. A water cell fits every height below its surface. The result is `exact`, `approximate` (with the distance and, if known, the vertical difference), `ambiguous` or `unroutable` (no point, no path, wrong map). When the best attachment has no route from the start, the other attachments of the cell are tried. If the cell has several checked attachments, the search chooses the cheapest pair together with the start, and the target attachment of that pair is the end point of the route.

**Providers.** `/vn corpse` makes the map position of the own corpse a target (converted through the world boxes, height unknown). `/vn group <unit>` makes a group member a target (`party1` to `party4`, `raid1` to `raid40` or `target`); the position expires after 30 s, and `/vn new` asks the client again.

**Fishing spots and cave centres.** A fishing spot (`FishingNavigation`) is an ordinary target on its own node. On arrival the addon says where the water lies (ahead, to the left, behind you, ...), the cast range and that key I turns to the water. The water point (the standing point plus the direction times the preview distance) is orientation only: never a list entry and never a walking target. Key I turns to it, and a direction tone sounds from the water until the player leaves the place (the disc around the standing point whose radius is the larger of the arrival radius and the maximum cast range). A cave centre point is an ordinary target with the category cave ("Central point: <area>"; searchable with "cave" or "Zentralpunkt").

**Quest areas.** `/vn q` guides to the area of the selected quest: first the quest area of the game's own map data, and as an explicit fallback the quest data of an optional partner addon (an extra argument of the command); `/vn qselect <number>` selects a quest, `/vn qprobe` records a diagnostic probe of the quest APIs. The guidance goes to the area, not to a single mob or turn-in NPC.

## 7. Transit

**Actions** (`ActionNavigation`). A route that contains a walking action is guided to the action waypoint first. Then the action runs through phases: approach (walk to the start point), waiting, then `activating` (walk-in actions) or `boarding` (elevator), `travelling`, `disembarking` and `complete`. `/vn continue` confirms a phase; `/vn action` shows the state. The addon observes the player position (inside the source volume, then inside the arrival volume on the destination map) and the native map; the action is cancelled on death, reload, an unexpected map or a lost position, and after the time limit of the action (30 s for walk-in actions, a vehicle cycle for rides; none for the Wind Bridge, where the player waits for its signal as long as it takes). Only actions with `conditions.status = "unconditional"` may be traversed. A dive transition uses its own texts ("Dive here", "Surface here"), because the player dives and surfaces personally. A clicked portal (the portals of Zephras Isle) uses its own texts: the player clicks the portal object. After the arrival the addon continues the route from the arrival waypoint.

**Teleports without a height.** The client reports no usable player height, so the arrival of a teleport (a trigger that is walked into, a clicked portal, or any action that ends on another native map) is recognised in the plane: the player stands on the map of the destination inside the arrival volume of the action (or within the arrival radius of the exit waypoint) and was seen in the source volume before, or the map has changed. The action then completes by itself and the route goes on, without a confirmation (`/vn continue`) and without a time limit.

**Docks** (`DockNavigation`). A boat or zeppelin dock is an ordinary target on its own node: no waiting circle, no boarding straight. The route to it is on foot (portals, elevators and teleports may be parts of it) and ends exactly on the dock node; the arrival is the normal one. The addon announces the dock and names the vehicle and then guides the player on, by an ordinary route, to the point on board ("On the ship to ...", "On the zeppelin to ..."), which lies on the deck of the vessel and is joined to the dock by one checked link. At the point on board the addon sets the context of the dock again, so that for the counterpart dock of the same route a passive stop can be set; there is no automatic vehicle detection and no ride beacon at the counterpart dock. An elevator platform (`interactionMode = "manual_wait"`) keeps the waiting circle: the route ends at its waiting point, the addon announces that the waiting area is reached and names the vehicle.

**Walk-in triggers** (`TransitActivation`). Entrances of dungeons, portals and tram entrances are targets with `activationMode = "walk_into_trigger"`. The addon accepts them as certified only if the capture record in the navdata equals the target (position to 0.1 yd and all listed keys). It announces the point to walk from, then the capture area. The route to the trigger ends on its node at the pre-point, and the activation begins there.

## 8. Localization

All player-facing texts live in two tables (English and German) in `Localization.lua`; code refers to them by key. The language is decided at every call: the saved choice (`/vn lang de|en`) wins; otherwise a client that reports German (the locale, the text locale or the game locale) gets German, every other client gets English. A missing German text falls back to English. Target names are data (`nameDe`, `nameEn`). The spoken names of dynamic targets are formed from `nameKey`, the place name (`nameAreaId` or `nameMapId`, looked up with the client, `nameParam` as the fallback) and the template of the language; categories and node types are localised by key.

Command words: every German word has an English alias and both work on every client (section 10). Chat output carries the prefix `[WowVision Navigation]`.

## 9. Sounds

The addon plays sound files from the `Sounds` folder on the Master channel.

| Sound | When |
| --- | --- |
| Beacon tone (`beacon6;<angle>;<level>.mp3`, subfolder `nav6`) | continuously towards the current waypoint |
| `click.mp3` / `clack.mp3` (subfolder `clickclack`) | the player enters or leaves the aligned direction |
| `waypoint_reached.ogg` | a waypoint was reached |
| `target_reached.ogg` | the target (or a dock, or the point on board) was reached |
| direction tone from the water point | after the arrival at a fishing spot, until the player leaves the place |
| `rerouted.ogg` | the route was changed (re-entry, fallback, recalculation) |
| a short notification sound of the game | the player tries to walk but does not move (obstacle) |

**The beacon tone.** The file name carries the direction and the distance: the angle between the facing and the waypoint in steps of 5 degrees from -180 to 180 (73 values), and a distance level from 0 to 30 (one level per 6 yd, 30 for 180 yd and more); the stereo position in the file carries the direction. The tone repeats every 0.3 s when the player faces the waypoint and slows to 0.7 s at 18 degrees off or more. 2,263 beacon files and 2 click/clack files exist.

**Click and clack.** The aligned zone is plus or minus 8 degrees; at a GATE waypoint it is narrowed to the angular width of the passage (`atan(half width / distance)`, but at least 2.5 degrees). A click sounds when the player enters the zone, a clack when he leaves it. For a free orientation and for the end point the zone is plus or minus 6 degrees when entering and plus or minus 10 degrees when leaving.

**Direction files.** The folder also holds 12 direction files (`dir_front`, `dir_left`, ... with `_fine` variants); the current guidance code does not play them.

## 10. Commands

`/vn` and `/wowvisionnavigation` are the same command. German and English command words both work; the table shows the English word with the German alias.

| Command | German | Meaning |
| --- | --- | --- |
| `/vn` | | open the target list for routes |
| `/vn help` | `hilfe` | list the commands |
| `/vn direct` | `direkt` | free orientation to exactly one target (no route) |
| `/vn here` | `hier` | set a start point (the NPC or place where you stand) |
| `/vn status` | | state of the navigation, final approach, fallback, height-aware arrival |
| `/vn stop` | `stopp` | end the navigation |
| `/vn prev`, `/vn next` | | one waypoint back or forward |
| `/vn new` | `neu` | recalculate the route from the current position |
| `/vn level <n>` | `ebene` | choose a height band or floor when the target is ambiguous |
| `/vn radius <yd>` | | attachment radius for targets (default 30) |
| `/vn tolerance <yd>` | `toleranz` | height tolerance for targets (default 3) |
| `/vn corpse` | `leiche` | the own corpse is the target |
| `/vn group [unit]` | `gruppe` | a group member is the target (default `party1`) |
| `/vn comfort [0-300]` | `komfort` | comfort level in percent (default 60) |
| `/vn arrival [yd]` | `ankunft` | minimum arrival radius at waypoints (0 = off, at most 10) |
| `/vn outposts [on\|off]` | `posten` | avoid outposts and capitals of the opposing faction |
| `/vn lang [de\|en\|auto]` | `sprache` | text language; without a value it shows what the client reports |
| `/vn finalapproach [on\|off]` | `endanflug` | forced guidance in front of doors (no value toggles) |
| `/vn fallback [on\|off]` | `rueckfall` | one waypoint back when drifting sideways in front of doors |
| `/vn showauto [on\|off]` | | show automatic waypoints ("Auto: ...") in the lists |
| `/vn action` | `aktion` | state of the running transit action |
| `/vn continue` | `weiter` | confirm the current phase of a transit action |
| `/vn floor [on\|off]` | `stockwerk` | height-aware arrival: names the floor of a target with a second level and waits for the right level (default off; no value toggles) |
| `/vn q` | | guide to the area of the selected quest (an extra argument asks for the quest data of the optional partner addon) |
| `/vn qselect <n>`, `/vn qprobe` | | select a quest; record a diagnostic probe |
| `/vn log [text]`, `/vn logshow`, `/vn logclear` | | diagnostic log of position and state |

The retired commands `/vn autonew` and `/vn fine` only print a message that they were removed: a route is never redirected automatically, and the bearing resolution is fixed.

**Key I.** The I key (set at load, not saved) turns the character roughly towards the current waypoint. With WowVision installed the turn is made through WowVision; without it the addon turns the camera in short pulses and hands the facing to the character, correcting small residual angles in a closed loop. No movement or interaction function is used.

## 11. Settings and saved variables

The addon saves its settings in `WowVisionNavigationDB` (the `.toc` declares it as SavedVariables).

| Key | Set by | Meaning |
| --- | --- | --- |
| `language` | `/vn lang` | `"de"` or `"en"`; absent = follow the client |
| `comfort` | `/vn comfort` | comfort level 0 to 300 |
| `arrivalMin` | `/vn arrival` | minimum arrival radius in yd |
| `outposts` | `/vn outposts` | `false` = do not avoid hostile outposts |
| `showauto` | `/vn showauto` | show automatic waypoints in the lists |
| `finalApproach` | `/vn finalapproach` | `false` = off |
| `heightAwareArrival` | `/vn floor` | `true` = floor-aware arrival on (default off) |
| `chokeFallback` | `/vn fallback` | `false` = off |
| `fineBearing` | – | legacy switch of the bearing resolution (default true) |
| `targetRadius`, `targetTolerance` | `/vn radius`, `/vn tolerance` | attachment radius and height tolerance of the resolver |
| `preload` | – | `false` = do not decode neighbouring zones in the background |
| `log`, `questProbes` | `/vn log`, `/vn qprobe` | diagnostic entries |
| `blockageTelemetry` | automatic | position, edge and kind of each blockage |
| `targetNodeNote` | automatic | a note when the catalogue of a zone belongs to another navdata (its node numbers are not used; nothing is said to the player) |
| `lastError` | automatic | the last error of a command or of the update loop, so that it can be read without a visual error window |

Waypoint and seam IDs are never saved; a saved route would break at the next data update.

## 12. Limits

- **Position.** The addon reads the position through the map API and converts it with the world boxes of the index (indoors it probes all known maps of the zone). It uses the horizontal distance only.
- **Height.** There is no live height. Floors are resolved from the route state, the last known height or a player choice; a start on stacked floors without any of these is reported as ambiguous.
- **Routes are on foot.** Vehicles are never part of a route; docks and their points on board are targets. Flight paths are not modelled.
- **Doors and narrow passages** are the hardest places: the click tolerance, the final approach and the fallback exist for them.
- **Hostile outposts** are avoided on a best-effort basis; when no way around exists, the route leads through and warns.
- **No danger detection.** The addon does not know about enemy creatures or levels.
- **Targets can be approximate** (the few targets without a waypoint of their own, 0.1 % of the catalogue targets); the addon says so and gives the distance.
- **Memory.** Decoded zones stay in memory; the memory grows with the zones visited and their neighbours, not with the whole continent.
- **Code limits.** The main file is at the limit of 200 simultaneously visible local variables of the game's Lua; this is why some functions are global.
