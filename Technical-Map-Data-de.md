[English](Technical-Map-Data) | [Deutsch](Technical-Map-Data-de)

# Technische Kartendaten

Diese Seite beschreibt die Dateien im Ordner `Forever` des Repositorys: Ordneraufbau, Koordinaten und Kennungen, das Format der vier Dateiarten, wie Gebiete verbunden sind und wie ein Addon die Daten nutzen kann. Alle Beispiele stammen aus den echten Dateien (lange Zahlenlisten sind mit `...` gekürzt). Zurück zur [Startseite](Home-de); die Nutzerseite beschreibt [Technisches Demo-Addon](Technical-Demo-Addon-de).

**Inhalt:** [1 Ordneraufbau](#1-ordneraufbau) · [2 Koordinaten, Einheiten, Kennungen](#2-koordinaten-einheiten-und-kennungen) · [3 Laden](#3-wie-die-dateien-geladen-werden) · [4 index.lua](#4-indexlua--kontinentindex-und-nähte) · [5 navdata.lua](#5-navdatalua--das-wegpunktnetz) · [6 logical_targets.lua](#6-logical_targetslua--npcs-kreaturen-und-objekte) · [7 dyn_targets.lua](#7-dyn_targetslua--transit-gebietsübergänge-und-angelplätze) · [8 Gebietsübergänge](#8-gebietsübergänge-allgemein) · [9 Nutzung](#9-nutzung-der-daten-laden-binden-routen-führen) · [10 Zusicherungen](#10-qualitätszusicherungen) · [11 Versionen](#11-versionen-und-austausch-der-daten) · [12 Einschränkungen](#12-einschränkungen)

## 1. Ordneraufbau

```
Forever/
  DeeprunTram/      index.lua  und ein Gebietsordner (Tiefenbahn)
  EasternKingdoms/  index.lua  und 26 Gebietsordner
  Kalimdor/         index.lua  und 23 Gebietsordner
  ZephrasIsle/      index.lua  und ein Gebietsordner (Insel Zephras)
```

Jeder Gebietsordner, zum Beispiel `Forever/Kalimdor/Teldrassil/`, enthält dieselben drei Dateien:

| Datei | Inhalt |
| --- | --- |
| `navdata.lua` | das Wegpunktnetz: Wegpunkte, Verbindungen, Anschlusszellen, Extras |
| `logical_targets.lua` | NPCs, Kreaturen und Spielobjekte (kompaktes Format 2) |
| `dyn_targets.lua` | Transit-Einrichtungen, Gebietsübergänge, Angelplätze und Höhlen-Zentralpunkte |

Insgesamt sind es 157 Dateien (126,5 MB). Ein „Kontinent“ ist in diesem Aufbau ein Ordner mit einer `index.lua`. Die Östlichen Königreiche sind die native Karte 0, Kalimdor ist die native Karte 1. Die Tiefenbahn (native Karte 369) und die Insel Zephras (native Karte 2991) haben eigene Karten und sind deshalb Kontinente mit je einem einzigen Gebiet.

Gebietsordner heißen nach dem englischen Gebietsnamen ohne Leer- und Satzzeichen (`TheBarrens`, `UnGoroCrater`, `Shendralas`). Der Ordnername ist nicht immer gleich dem Anzeigenamen: Sturmwind (Stormwind City) liegt im Ordner `Stormwind`, der Wald von Elwynn (Elwynn Forest) in `Elwynn`. Maßgeblich für die Zuordnung von Ordner und Gebiet ist das Feld `dir` im Kontinentindex. Alle drei Gebietsdateien sind immer vorhanden; ein Gebiet ohne Transitpunkte, Angelplätze und Höhlen-Zentralpunkte hat eine `dyn_targets.lua` mit kurzer Zielliste.

Die Gebiets-ID (die Zahl, die die Daten verwenden) und der Ordner jedes Gebiets:

```
EasternKingdoms (native Karte 0)
   27 DunMorogh          1416 AlteracMountains    1417 ArathiHighlands     1418 Badlands
   18 TirisfalGlades     1419 BlastedLands        1428 BurningSteppes      1430 DeadwindPass
   37 Elwynn             1431 Duskwood            1423 EasternPlaguelands  1424 HillsbradFoothills
   84 Stormwind          1432 LochModan           1427 SearingGorge        1421 SilverpineForest
   49 RedridgeMountains  1434 StranglethornVale   1435 SwampofSorrows      1425 TheHinterlands
   52 Westfall           1422 WesternPlaguelands  1437 Wetlands            2548 Riverglades
   87 Ironforge          1458 Undercity

Kalimdor (native Karte 1)
    1 Durotar            1413 TheBarrens          1439 Darkshore           1440 Ashenvale
    7 Mulgore            1441 ThousandNeedles     1442 StonetalonMountains 1443 Desolace
   57 Teldrassil         1444 Feralas             1445 DustwallowMarsh     1446 Tanaris
 1447 Azshara            1448 Felwood             1449 UnGoroCrater        1450 Moonglade
 1451 Silithus           1452 Winterspring        1454 Orgrimmar           1456 ThunderBluff
 1457 Darnassus          2482 MountHyjal          2652 Shendralas

DeeprunTram (native Karte 369)       499 DeeprunTram
ZephrasIsle (native Karte 2991)     2521 ZephrasIsle
```

## 2. Koordinaten, Einheiten und Kennungen

**Einheiten.** Alle Längen sind in Yards. Alle Koordinaten sind Weltkoordinaten des Spielclients; es gibt nirgends in den Dateien ein gebietslokales oder kartenbezogenes Koordinatensystem.

**Achsen.** `x` wächst nach Norden, `y` wächst nach Westen, `z` ist die Höhe. Jede Koordinate ist ein Tripel (x, y, z). Positionen sind nur zusammen mit der nativen Karten-ID der Datei sinnvoll, aus der sie stammen: 0 für die Östlichen Königreiche, 1 für Kalimdor, 369 für die Tiefenbahn und 2991 für die Insel Zephras.

**Genauigkeit.** Wegpunktkoordinaten sind mit einer Auflösung von 0,1 Yard gespeichert (als ganze Zahlen, siehe Abschnitt 5). Ziele tragen bis zu drei Nachkommastellen.

**Normierte Kartenpositionen.** Die Weltkarte des Spiels meldet Positionen als Anteile (nx, ny) von 0 bis 1; nx wächst von links nach rechts, ny von oben nach unten. Der Index nennt das Weltrechteck jeder Karte (`worldBoxes`, Abschnitt 4), und die Umrechnung lautet:

```
x = xmax - ny * (xmax - xmin)        -- Karte von oben nach unten läuft entlang der Nordachse
y = ymax - nx * (ymax - ymin)        -- Karte von links nach rechts läuft entlang der Westachse
```

**Kennungen.**

| Name | Bedeutung |
| --- | --- |
| `mapId` / `nativeMapId` | Native Karte der Welt: 0, 1, 369 oder 2991. |
| `zoneId` | Ein Gebiet des Datensatzes. Es ist die UiMap-ID der Gebietskarte (84 für Sturmwind, 1416 für das Alteracgebirge) und immer einer der Schlüssel von `uiMaps` des Gebiets im Index. Die Dateien sind danach benannt und geschlüsselt. |
| `uiMaps` | Alle UiMap-IDs, die zu einem Gebiet gehören (die Gebietskarte selbst und bei manchen Gebieten weitere Karten). Jede hat ein eigenes Weltrechteck. |
| `nameAreaId` | Soweit vorhanden die AreaTable-ID eines Ortes; der Client macht daraus einen lokalisierten Ortsnamen (Abschnitt 7). |
| `entry` | Numerische Vorlagen-ID einer Kreatur oder eines Objekts. |
| Wegpunkt-ID | Index des Wegpunkts in seiner Gebietsdatei, ab 0 in Dateireihenfolge gezählt („lokale ID“). Die globale ID, die der Index und die Aktionen verwenden, ist `zoneId * 10.000.000 + lokale ID`. Beispiel: Wegpunkt 40 von Tirisfal (Gebiet 18) ist 180000040; Wegpunkt 18748 des Silberwalds (Gebiet 1421) ist 14210018748. |
| virtuelle IDs | Ein Routenplaner legt meist zusätzlich vorübergehende virtuelle Punkte an (Start, Ziel, Punkte auf einer Verbindung). Das Demo-Addon nummeriert sie ab 10^12. Sie werden nie in einer Datei gespeichert. |
| Naht-ID | `1000 * (Gebiets-ID des Gebiets, dem das GATEWAY-Ende gehört) + laufende Nummer`, zum Beispiel 18001 oder 1457003 (Abschnitt 4). |

Wegpunkt- und Naht-IDs sind nur für eine Ausgabe eines Gebiets stabil. Wird ein Gebiet aktualisiert, ändern sich seine Wegpunktnummern. IDs niemals über Datenaktualisierungen hinweg speichern (zum Beispiel in gespeicherten Variablen); stattdessen Koordinaten speichern. Alle Lua-Dateien sind UTF-8.

## 3. Wie die Dateien geladen werden

Jede `.lua`-Datei ist einfaches Lua, das nur globale Tabellen zuweist. Außer den Zuweisungen gibt es keinen Code, nur die `table.concat`-Aufrufe, die lange Zeichenketten zusammenfügen, und kleine Hüllfunktionen. Es gibt keine externe Abhängigkeit und kein Kompressionsformat. Die Dateien sind dafür gedacht, in der `.toc`-Datei eines Addons aufgelistet und beim Spielstart alle auf einmal geladen zu werden; das Demo-Addon tut das. Die Gebietsdaten bleiben kompakt (lange Zeichenketten und Zahlenlisten), bis ein Gebiet dekodiert wird, was ein Nutzer der Daten bei Bedarf tun sollte (Abschnitt 9).

```
maps/<Kontinent>/index.lua                   WVN7Index["<Kontinent>"] = { mapId, zones }
maps/<Kontinent>/<Gebiet>/navdata.lua          WVN7[zoneId]        = W    (Rohtabellen, Abschnitt 5)
maps/<Kontinent>/<Gebiet>/logical_targets.lua  WVN7Logical[zoneId] = { ..., classes = {...}, targets = {...} }
maps/<Kontinent>/<Gebiet>/dyn_targets.lua      WVN7Dyn[zoneId]     = { ..., targets = {...} }
```

Jede Datei legt ihre globale Tabelle an, wenn sie noch nicht existiert (`WVN7 = WVN7 or {}`), die Ladereihenfolge der Dateien spielt also keine Rolle. Ein Gebiet lässt sich ohne seine Nachbarn laden, aber eine Route über eine Gebietsgrenze braucht die Nähte des Index und die Navdaten beider Gebiete.

## 4. index.lua – Kontinentindex und Nähte

Der Index eines Kontinents listet seine Gebiete auf und enthält die Nähte, die Verbindungen zwischen benachbarten Gebieten. Ein gekürzter Eintrag (Tirisfal):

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

**Felder eines Gebietseintrags**

| Feld | Bedeutung |
| --- | --- |
| `name`, `dir`, `zoneId` | Englischer Anzeigename, Ordnername, Gebiets-ID (der Schlüssel des Eintrags). |
| `base` | `zoneId * 10.000.000`, der Versatz der globalen Wegpunkt-IDs des Gebiets. |
| `nativeMapId` | Die native Karte, auf der das Gebiet liegt. Gleich der `mapId` des Kontinents. |
| `instance` | `true` für die Tiefenbahn (eine eigene Karte, die über einen Auslöser betreten wird), `false` für alle Gebiete der offenen Welt, auch die Insel Zephras. |
| `uiMaps` | Die Menge der UiMap-IDs des Gebiets. |
| `worldBoxes` | Für jede UiMap-ID das Rechteck `{xmin,xmax,ymin,ymax}` in Weltkoordinaten, das die Karte abdeckt. Dient dazu, die Kartenposition des Spielers in Weltkoordinaten umzurechnen (Abschnitt 2) und die Kandidatengebiete eines Punkts zu finden. Rechtecke benachbarter Gebiete überlappen, und auch Rechtecke verschiedener nativer Karten überlappen (Kontinent und Insel); Kandidaten daher auf die native Karte beschränken, auf der man sich befindet. |
| `nativeWorldBox` | Nur die Tiefenbahn: das Rechteck `{xmin,xmax,ymin,ymax}` des Netzes der Instanz. Als Plausibilitätsprüfung für Spielerpositionen nutzen; die in `uiMaps` genannten Karten decken nur einen Teil des Tunnels ab. |
| `files` | Die drei Dateien des Gebiets. |
| `fingerprint` | 64 Hex-Zeichen, die diese Ausgabe des Gebiets kennzeichnen. Derselbe Wert steht im Kopf der `navdata.lua` des Gebiets; so kann ein Nutzer prüfen, dass Index und Gebietsdatei zusammengehören (sie stimmen bei allen 51 Gebieten überein). |
| `seams` | Die Nahtdatensätze, die der Eintrag dieses Gebiets enthält (siehe unten). Viele Einträge enthalten keine. |

**Was eine Naht ist.** Eine Naht ist eine kurze Verbindung zwischen zwei Wegpunktpositionen auf beiden Seiten einer Gebietsgrenze. Über die Grenze zu gehen heißt, die Naht entlangzugehen. Ein Nahtdatensatz hat diese Felder:

| Feld | Bedeutung |
| --- | --- |
| `id` | Die Naht-ID: `1000 * (Gebiets-ID des Gebiets, dem das GATEWAY-Ende gehört) + laufende Nummer`. Alle IDs sind im Datensatz eindeutig. |
| `cost` | Länge der Verbindung in Yards (Median 0,7 yd an Land und 6,0 yd durchs Wasser). |
| `water` | `true`, wenn die Naht eine Schwimmverbindung ist. Mit dem Schwimmkostenfaktor behandeln. |
| `a`, `b` | Globale Wegpunkt-ID dieses Endes, wenn das Ende ein Wegpunkt ist. |
| `az`, `al`, `at` | Wenn Ende a auf einer Verbindung statt an einem Wegpunkt liegt: die Gebiets-ID, die Verbindungsnummer (ab 0 in der Reihenfolge von Abschnitt 5 gezählt) und die Position `t` (1 bis 255; das Ende liegt `t/256` des Wegs vom Startwegpunkt zum Endwegpunkt der Verbindung entfernt). |
| `bz`, `bl`, `bt` | Dasselbe für Ende b. |
| `aref` | Vorhanden, wenn Ende a ein bestehender Teil des Netzes und kein GATEWAY-Wegpunkt ist: `"node"` oder `"link"`. `bref` entsprechend für Ende b. |
| `ap`, `bp` | Die Position `{x,y,z}` des Endes. Sie steht bei jedem Ende, das `aref` oder `bref` trägt. |

Genau ein Ende jeder Naht ist ein eigener Wegpunkt mit dem GATEWAY-Code (er hat weder `aref` noch `ap`). Er nennt die Naht-ID in seinem Extra `seams` (Abschnitt 5). Das andere Ende ist entweder ein gewöhnlicher Wegpunkt des Nachbargebiets (`"node"`) oder ein Punkt auf einer seiner Verbindungen (`"link"`). Das gilt für alle 3.042 Nähte: 1.046 Enden sind Wegpunkte und 1.996 Enden sind Verbindungspunkte.

**Nähte werden einmal gespeichert.** Jeder Grenzübergang ist genau einmal gespeichert, in der Liste `seams` des Gebiets mit der kleineren Gebiets-ID des Paares, wobei dieses Gebiet Ende a ist. Welches der beiden Enden der GATEWAY-Wegpunkt ist, wechselt: Bei 1.457 Nähten ist es Ende a, bei den übrigen 1.585 Ende b.

**Nähte gelten in beide Richtungen.** Eine Naht lässt sich in beide Richtungen begehen. Um alle Nähte eines Gebiets zu finden, muss ein Nutzer die Nahtlisten aller Gebiete des Kontinents ansehen, nicht nur die Liste des Gebiets selbst. Beispiel: Die 25 Nähte zwischen dem Wald von Elwynn (37) und Sturmwind (84) stehen alle im Eintrag von Gebiet 37; der Eintrag von Gebiet 84 enthält keine.

**Ein durchgerechnetes Beispiel.** Naht 18001 verbindet Tirisfal und den Silberwald. Ende a ist der GATEWAY-Wegpunkt 180001578, das ist Wegpunkt 1578 von Gebiet 18, bei (1612,0; 1971,3; 178,6). Ende b ist ein Punkt auf Verbindung 267148 von Gebiet 1421 bei t = 110 von 256 zwischen den beiden Wegpunkten der Verbindung (dort 28940 und 28944), bei (1612,0; 1971,3; 178,4). Die Verbindung ist 0,2 yd lang. In der `navdata.lua` von Tirisfal trägt Wegpunkt 1578 den GATEWAY-Code (64), und sein Extra lautet `seams={37,18005,20,18007,5,18008,...,691,18001,...}`: Die Paare sind (Wegpunktdifferenz, Naht-ID), die laufende Summe der Differenzen ist vor dem Paar `691, 18001` gleich 887, also trägt 887 + 691 = 1578 die Naht 18001. Ein Routenplaner, der hinüberwill, legt einen vorübergehenden Wegpunkt auf Verbindung 267148 bei t/256 an, verbindet ihn mit den Nahtkosten mit Wegpunkt 180001578 und verbindet ihn außerdem mit beiden Enden der Verbindung (soweit die Richtung der Verbindung es erlaubt).

Das Paar Teldrassil (57) und Darnassus (1457) zeigt beide Varianten im Indexeintrag von Gebiet 57 (gekürzt):

```lua
{a=570013248,bz=1457,bl=19726,bt=170,cost=0.1,id=57001,bref="link",bp={9981.9,1988.0,1328.2}},
{b=14570002731,az=57,al=106811,at=74,cost=0.9,id=1457001,aref="link",ap={9932.9,2001.8,1343.6}},
```

Bei Naht 57001 gehört der GATEWAY-Wegpunkt zu Teldrassil (Gebiet 57, Ende a); bei Naht 1457001 gehört er zu Darnassus (Gebiet 1457, Ende b), deshalb beginnt die ID mit 1457.

**Wie ein Nutzer Nähte behandeln sollte.** Der Index ist Datenmaterial zum Prüfen, nicht zum blinden Vertrauen. Das Demo-Addon prüft, dass das GATEWAY-Ende den GATEWAY-Code trägt und die Naht-ID nennt, dass ein Wegpunkt-Ende innerhalb von 0,06 yd der angegebenen Position liegt und dass ein Verbindungs-Ende existiert, `t` zwischen 1 und 255 hat und an der angegebenen Position liegt. Eine Naht, die eine Prüfung nicht besteht, wird ignoriert (im Zweifel geschlossen). Die Nähte dieses Datensatzes bestehen diese Prüfungen.

## 5. navdata.lua – das Wegpunktnetz

**Was die Datei enthält**

- Wegpunkte mit einer Position, einem Flächentyp, einer Menge von Codes (wofür der Wegpunkt da ist) und einem Ankunftsradius. Jeder Wegpunkt ist ein mögliches Steuerziel für den Spieler.
- Verbindungen zwischen Wegpunkten. Eine Verbindung ist eine gerade Linie, eine geprüfte begehbare Strecke, und hat eine Flaggenmenge und eine Richtung.
- Anschlusszellen: ein an der Welt ausgerichtetes Raster je Gebiet, das jede Position an das Netz bindet.
- Extras: halbe Torbreiten, Abzweigpunkte, Naht-IDs, Erfassungsdatensätze der Transit-Einrichtungen und die Aktionen (Transitverbindungen).
- Optional die Fraktionsmarkierung `W.factions`.

Verbindungskosten sind nicht gespeichert. Die Länge einer Verbindung wird beim Dekodieren des Gebiets aus den Koordinaten berechnet.

**Flächentypen der Wegpunkte**

| Fläche | Anzahl | Bedeutung |
| --- | ---: | --- |
| OPEN (0) | 14.228 | Offenes Gelände: weites, freies Land, das sonst nichts Besonderes ist. Verbindungen sind tendenziell lang. |
| FINE (1) | 1.331.456 | Alles andere, was begehbar ist: Gebäude, Brücken, Treppen, Höhlen, Stege, Baumhäuser, enge Durchgänge. Verbindungen sind kurz, die Route ist genau. |
| WATER (2) | 47.200 | Wasser, das mindestens 1,5 yd tief ist und in dem der Spieler schwimmt. |

**Wegpunktcodes** (Bits; ein Wegpunkt kann mehrere tragen)

| Bitwert | Name | Anzahl | Bedeutung |
| ---: | --- | ---: | --- |
| 1 | CORNER | 909.953 | Eine Biegung einer Route. |
| 2 | GATE | 168.203 | Eine Tür, ein Brückenkopf, ein Höhleneingang oder der Fuß einer Treppe: ein Ort, an dem offenes und feines Gelände aufeinandertreffen. Jeder GATE-Wegpunkt hat eine gespeicherte halbe Breite. |
| 4 | ROAD | 21.562 | Kreuzung, Ende oder Biegung einer Straße. |
| 8 | EXIT | 8.457 | Ein Ort, um das Wasser zu verlassen, mit einer gerichteten Ausstiegsverbindung. |
| 16 | LAYER | 731 | Fuß oder Kopf einer Treppe, Ende einer Rampe, Etagenwechsel. |
| 32 | ACTION | 99 | Transit, Portal, Einsteigen, Auslöser. Kommt immer mit einem Extra-Datensatz. |
| 64 | GATEWAY | 2.922 | Ein Ende einer Naht zu einem Nachbargebiet. |
| 128 | TARGET | 124.370 | Der Zugangspunkt eines Ziels: der Wegpunkt des Ziels selbst, der feste Knoten aus Abschnitt 6 (ein Wegpunkt kann dieses Bit zusammen mit anderen tragen). |
| 256 | COVERAGE | 153.451 | Ein Wegpunkt, der nur dazu da ist, offene Flächen abzudecken. |
| 512 | BRANCH | 4.499 | Der Punkt, an dem ein Abzweig mitten in einer Verbindung ansetzt; die Verbindung ist dort geteilt. |

**Verbindungsflaggen** (Bits) und Richtung

| Flagge | Bedeutung |
| ---: | --- |
| 1 | road: Die Verbindung verläuft auf einer Straße (545.344 Verbindungen) |
| 2 | water exit: Die Verbindung führt vom Wasser an Land (4.211) |
| 4 | fine: eine Verbindung in feinem Gelände (8.953.500) |
| 8 | swimming: eine Verbindung durchs Wasser (64.698) |

Jede Verbindung hat außerdem eine Richtung: 0 in beide Richtungen, 1 nur von ihrem ersten zu ihrem zweiten Wegpunkt, 2 nur in die Gegenrichtung. 99,99 % der Verbindungen sind zweiseitig (12.743.228); 1.019 laufen nur vorwärts und 621 nur rückwärts.

**Dateiaufbau.** Eine `navdata.lua` besteht aus einem Kopf, einer Registrierungszeile, der optionalen Fraktionszeile und je einem Block pro Feld. Der Anfang der Darnassus-Datei (das Codewörterbuch ist gekürzt):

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

Jedes Feld steht in einer eigenen Funktion, damit keine einzelne Lua-Funktion die Grenze für die Zahl der Konstanten überschreitet. Zahlenlisten sind als `{a,b,c,...}` geschrieben; Zeichenfelder entweder als eine Zeichenkette oder als `table.concat({"...","...",...})` aus Teilstücken von höchstens 60.000 Zeichen. Die Felder sind `x y z c s lo lt lf e` (Wegpunkte, Verbindungen, Extras) und `cx cy cz ch cc cl an ar aq` (Zellen).

| Kopfwert | Bedeutung |
| --- | --- |
| `version` | Die Formatversion. Immer 7. |
| `zoneId`, `mapId` | Die Gebiets-ID und ihre native Karte. |
| `prototype` | Immer 0. |
| `nodeCount`, `linkCount`, `cellCount` | Anzahl der Wegpunkte, Verbindungen und Zellen. Ein Dekodierer prüft damit die Feldlängen. |
| `fingerprint` | Siehe Abschnitt 4. |
| `codes` | Das Codewörterbuch dieses Gebiets (siehe unten), höchstens 92 Einträge (das größte Wörterbuch hat 80 Einträge). |
| `radii` | Die im Gebiet verwendeten Ankunftsradien in Einheiten von 0,1 yd. Vorkommende Werte sind 5, 6, 10, 12, 20, 25, 40 und 50 (0,5 bis 5 yd); ein Gebiet nutzt höchstens 8 davon. |

**Kodierung.** Zeichenfelder verwenden ein Alphabet aus 92 druckbaren ASCII-Zeichen: 0x21 bis 0x7E ohne das Anführungszeichen (0x22) und den Rückwärtsschrägstrich (0x5C). Der Wert eines Zeichens ist seine Position in diesem Alphabet (`!` = 0, `#` = 1, `$` = 2, `%` = 3, `&` = 4, `'` = 5, `(` = 6, ...). Eine Zahl, die mehr als ein Zeichen braucht, wird als Ziffern zur Basis 92 geschrieben, die höchste Stelle zuerst.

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

**Wegpunkte,** in Dateireihenfolge (die Reihenfolge ist räumlich zusammenhängend, was die Differenzen klein hält, und hat sonst keine Bedeutung). Wegpunkt i ist das i-te Element jedes Wegpunktfelds.

| Feld | Bedeutung |
| --- | --- |
| `x`, `y`, `z` | Position als ganze Zahlen in 0,1 yd. Jeder Wert ist die Differenz zum vorigen Wegpunkt (der erste ist absolut); die Position ist also die laufende Summe geteilt durch 10. |
| `c` | Ein Zeichen pro Wegpunkt: ein Index in das Codewörterbuch `codes`. |
| `s` | Ein Zeichen pro Wegpunkt: der Ebenenindex. In den ausgelieferten Dateien überall 0. |
| `lo` | Ein Zeichen pro Wegpunkt: die Zahl der Verbindungen, die an diesem Wegpunkt beginnen. |
| `lt`, `lf` | Je Verbindung (siehe unten). |
| `e` | Extras, dünn besetzt (siehe unten). |

```lua
local x, sum = {}, 0
for i = 1, #W.x do sum = sum + W.x[i]; x[i] = sum / 10 end   -- ebenso für y und z
```

**Das Codewörterbuch.** Ein Wörterbucheintrag ist eine Zahl aus vier Teilen:

```
value = bits + 1024 * area + 4096 * radiusClass + 1048576 * noExit
```

`bits` ist die Summe der Codebits von oben; `area` ist 0 OPEN, 1 FINE oder 2 WATER; `radiusClass` ist ein Index in `radii` und ergibt den Ankunftsradius des Wegpunkts (die Entfernung, ab der der Spieler den Wegpunkt als erreicht gilt); `noExit` ist 1 bei einem Wasserwegpunkt, dessen Gewässer keinen geprüften Ausstieg hat (2.872 Wegpunkte). Ein Routenplaner sollte einen solchen Wegpunkt nicht als alternativen Start anbieten.

**Verbindungen** (komprimierte dünne Zeilen). Verbindungen sind einmal je Paar gespeichert, vom Wegpunkt mit dem niedrigeren Index u zu dem mit dem höheren Index v (u < v), nach u geordnet. Die Nummer einer Verbindung ist ihre Position in der Liste `lt`, ab 0 gezählt.

| Feld | Bedeutung |
| --- | --- |
| `lo` | Wie viele Verbindungen an jedem Wegpunkt beginnen. Liest man `lt` von oben, beginnen die ersten `lo[0]` Verbindungen an Wegpunkt 0, die nächsten `lo[1]` an Wegpunkt 1 und so weiter. |
| `lt` | Je Verbindung: v - u (eine positive Zahl). Die Verbindung beginnt also bei u und endet bei u + lt. |
| `lf` | Ein Zeichen pro Verbindung: `Richtung * 16 + Flaggen`. |

```lua
local k = 0
for u = 0, n - 1 do
  for _ = 1, value(W.lo, u + 1) do
    k = k + 1
    local v = u + W.lt[k]
    local code = value(W.lf, k)
    local direction, flags = math.floor(code / 16), code % 16
    -- Verbindung k-1 (ab 0) verbindet Wegpunkt u und v
  end
end
```

**Zellen** (das Anschlussraster), in einer zweiten Feldliste, die nach der Zellnummer indiziert ist:

| Feld | Bedeutung |
| --- | --- |
| `cx`, `cy` | Der Ursprung der Zelle in Einheiten von 8 yd, als Differenzen zur vorigen Zelle. Der Ursprung ist die Ecke mit dem kleinsten x und y; mit 8 multipliziert ergibt er Yards. |
| `cz`, `ch` | Das senkrechte Band der Zelle: `cz` ist die Mitte in 0,1 yd (Differenz zur vorigen Zelle), `ch` die halbe Höhe des Bandes in 0,1 yd. |
| `cc` | Die Zellklasse, ein Zeichen: 0 = OPEN (Quadrat von 16 yd), 1 = FINE (Quadrat von 8 yd), 2 = WATER (Quadrat von 32 yd). |
| `cl` | Die Ebene der Zelle, ein Zeichen. In den ausgelieferten Dateien immer 0. |
| `an` | Ein Zeichen pro Zelle: wie viele Anschlüsse die Zelle hat (in den ausgelieferten Dateien bis zu 6). |
| `ar` | Eine Zahl pro Anschluss: eine laufende Summe von Differenzen, nie zwischen Zellen zurückgesetzt. Ein Wert von 0 oder mehr ist ein Wegpunkt (seine lokale ID). Ein negativer Wert v kodiert einen Punkt auf einer Verbindung: Mit n = -v ist die Verbindung `floor(n / 256)` (ab 0 gezählt) und der Punkt liegt bei `t = n mod 256` von 256 entlang der Verbindung, von ihrem Startwegpunkt u zu ihrem Endwegpunkt v. |
| `aq` | Drei Zeichen pro Anschluss: eine 16-Bit-Maske als drei Ziffern zur Basis 92. Die Zelle ist in ein Raster aus 4 x 4 Feldern geteilt; Bit `4*fy + fx` gehört zum Feld mit `fx = floor((x - cellX) / (size / 4))` und `fy = floor((y - cellY) / (size / 4))`. Ein gesetztes Bit sagt, dass der Anschluss von einer Position in diesem Feld direkt erreichbar ist. |

Fast jede Zelle hat mindestens einen Anschluss (4.694 der 900.638 Zellen haben keinen). Anzahl der Zellen in den ausgelieferten Dateien: 641.176 OPEN, 151.142 FINE, 108.320 WATER.

**Extras** (Feld `e`). Eine Tabelle mit diesen optionalen Schlüsseln:

| Schlüssel | Bedeutung |
| --- | --- |
| `gates` | Die halbe Breite des Durchgangs an einem GATE-Wegpunkt. Paare `{idDelta, halfWidth}`: die Wegpunkt-ID als laufende Summe von Differenzen, die halbe Breite in 0,1 yd. |
| `branches` | Für einen BRANCH-Wegpunkt die beiden Nachbarn, die zu den beiden Hälften derselben geteilten Verbindung gehören. Tripel `{idDelta, Nachbar1 - id, Nachbar2 - id}`. Eine Route, die geradewegs durch beide Hälften läuft, muss dort nicht abbiegen. |
| `seams` | Die Nähte, die an einem GATEWAY-Wegpunkt enden. Paare `{idDelta, seamId}`; ein Wegpunkt mit mehreren Nähten wiederholt sich mit Differenz 0. Die Naht selbst steht im Index. |
| `captures` | Eine Liste von Datensätzen für die Transit-Einrichtungen des Gebiets (unten). |
| `actions` | Eine Liste gerichteter Transitverbindungen (unten). |

Die Schlüssel kommen so vor: `gates` und `branches` in 51 Gebieten, `seams` in 49 Gebieten, `captures` in 26 Gebieten, `actions` in 12 Gebieten.

**Aktionen** (`e.actions`). Jede Aktion ist eine gerichtete Verbindung von einem Wegpunkt dieses Gebiets zu einem Wegpunkt desselben oder eines anderen Gebiets. In den Daten gibt es 52: 38 Aufzug, 4 Tiefenbahn, 7 Portal, 1 Windbrücke (`wind_bridge`), 1 Tauchen und 1 Auftauchen.

| Feld | Bedeutung |
| --- | --- |
| `id`, `kind` | Eine Kennung und die Art: `"tram"`, `"lift"` (Aufzug), `"portal"`, `"dive"` oder `"surface"` (die beiden Richtungen des Tauchübergangs) oder `"wind_bridge"` (die Windbrücke der Insel Zephras). |
| `from` | Lokale Wegpunkt-ID des Starts (ein ACTION-Wegpunkt). |
| `to`, `toZone`, `toMapId` | Globale Wegpunkt-ID des Ziels, sein Gebiet und seine native Karte. |
| `cost` | Die Kosten der Aktion in Yards; eine Suche behandelt sie wie die Länge einer Verbindung. |
| `activation` | `{mode, proof, verified}`. `mode` ist `"walk_into_volume"` (der Spieler löst die Aktion durch Hineingehen in ein Volumen aus: die meisten Portale und die Tiefenbahn-Eingänge), `"board"` (der Spieler besteigt eine bewegte Plattform: die Aufzüge), `"click"` (der Spieler bedient ein Portalobjekt, das kein Auslöser ist: die drei Portale der Insel Zephras), `"wait_for_signal"` (der Spieler wartet am Start auf das Signal der Windbrücke und tritt dann in die Windströmung), `"dive"` oder `"surface"`. |
| `arrival` | Wie die Ankunft erkannt wird: `"transport_stop_volume"` (38 Aktionen), `"same_map_distinct_volume"` (10) oder `"native_map_volume"` (4). |
| `sourceVolume`, `arrivalVolume` | Volumen, in dem die Aktion beginnt, und Volumen, in dem der Reisende ankommt: eine Kugel `{type="sphere",radius,x,y,z}` oder ein ausgerichteter Quader `{type="oriented_box",half_x,half_y,half_z,yaw_radians,x,y,z}`. |
| `conditions` | `{status="unconditional", proof=...}`. Alle Aktionen in den Daten sind bedingungslos. |
| `timing` | `{timeout_seconds}`: die Zeitgrenze der Aktion. Bei Fahrten ist es ein voller Umlauf des Fahrzeugs, bei Hineingehen-Aktionen 30 Sekunden. Die Windbrücke hat stattdessen `{no_time_limit=true}`: Das Warten auf das Signal ist nicht begrenzt. |
| `faction` | An den beiden Ankunftsvarianten des Valanaar-Portals: `"alliance"` oder `"horde"`. Eine Aktion mit Fraktion ist nur für Spieler dieser Fraktion gedacht. |
| `approximate` | `true` an den vier Aktionen der Insel Zephras: Ihre Positionen sind Schätzungen. |

Eine Portal-Aktion aus Teldrassil (die Nachweistexte sind durch `...` ersetzt):

```lua
{["activation"]={["mode"]="walk_into_volume",["proof"]="...",["verified"]=true},
 ["arrival"]={["mode"]="same_map_distinct_volume",["proof"]="..."},
 ["arrivalVolume"]={["radius"]=10.0,["type"]="sphere",["x"]=9945.13,["y"]=2616.89,["z"]=1316.46},
 ["conditions"]={["proof"]="...",["status"]="unconditional"},
 ["cost"]=6.2,["from"]=943,["id"]="portal:areatrigger:542",["kind"]="portal",
 ["sourceVolume"]={["radius"]=10.0,["type"]="sphere",["x"]=8799.41,["y"]=969.787,["z"]=30.2409},
 ["timing"]={["timeout_seconds"]=30.0},["to"]=14570003947,["toMapId"]=1,["toZone"]=1457}
```

**Erfassungsdatensätze** (`e.captures`). Ein Datensatz für jede Transit-Einrichtung, die an einen ACTION-Wegpunkt gebunden ist (alle Einrichtungen außer den Dungeon-Eingängen); er beschreibt, wo und wie der Spieler steht. `"waiting"`-Datensätze von Aufzugsplattformen tragen `x, y, z`, `waitingRadius` (höchstens 2 yd), `interactionMode` (`"manual_wait"`) und `boardingHintStatus`. Die `"waiting"`- und `"onboard"`-Datensätze von Anlegern tragen nur die Rolle, die native Karte und `x, y, z`. `"entrance"`- und `"exit"`-Datensätze für Hineingehen-Auslöser tragen `activationMode` (`"walk_into_trigger"`), den Punkt, von dem aus hineinzugehen ist (`activationPreX/Y/Z`), und `activationCaptureRadius`. Die Datensätze des Gebiets wiederholen die Einrichtungsdaten der passenden Einträge in `dyn_targets.lua` (Abschnitt 7).

**Fraktionsmarkierung** (`W.factions`). Direkt nach der Registrierungszeile kann ein Gebiet eine zusätzliche Anweisung tragen. Sie markiert die Wegpunkte, die zu einem Posten oder einer Hauptstadt einer Fraktion gehören, damit ein Routenplaner einen Spieler der anderen Fraktion aus feindlichen Siedlungen heraushalten kann:

- `horde`: die Wegpunkte von Horde-Posten und -Städten (feindlich für Allianz-Spieler)
- `alliance`: die Wegpunkte von Allianz-Posten und -Städten (feindlich für Horde-Spieler)

Jede Liste enthält Wegpunktnummernbereiche als Paare `{gap, length - 1, gap, length - 1, ...}`. Wegpunktnummern sind 0-basiert, die Bereiche steigen auf: Der erste Bereich beginnt bei seiner Lücke (`gap`), jeder weitere beginnt bei (Ende des vorigen Bereichs + 1 + Lücke) und deckt `length` Wegpunkte ab. Beispiel: `horde={12,3,40,7}` markiert die Wegpunkte 12 bis 15 und 56 bis 63. Wegpunkte in keinem Bereich sind neutral (Booty Bay, Ratchet, Gadgetzan und das offene Land). Ein Gebiet ohne `W.factions` ist neutral (10 Gebiete), und eine Hauptstadt ist ein Bereich über alle ihre Wegpunkte: Darnassus hat `alliance={0,5069}`, also alle 5070 Wegpunkte. Die Tiefenbahn zählt als Allianz. Die Anweisung gehört nicht zum Fingerabdruck; ein Nutzer, der sie nicht kennt, kann sie ignorieren.

**Ein durchgerechnetes Beispiel: der Anfang des Gebiets Darnassus**

Die ersten Zahlen von `W.x` sind 97510, -150, -13; die von `W.y` sind 23965, 195, 385; die von `W.z` sind 13137, 0, 0.

```
Wegpunkt 0 = ( 9751.0, 2396.5, 1313.7)     97510 / 10, 23965 / 10, 13137 / 10
Wegpunkt 1 = ( 9736.0, 2416.0, 1313.7)     (97510-150) / 10, (23965+195) / 10, (13137+0) / 10
Wegpunkt 2 = ( 9734.7, 2454.5, 1313.7)
```

`W.c` beginnt mit `05-+++)+`. Das Zeichen `0` hat den Wert 14; das Wörterbuch beginnt `1025, 9217, 1026, 9218, ...`, und Eintrag 14 (ab 0 gezählt) ist 6152 = 8 + 1024 * 2 + 4096 * 1. Wegpunkt 0 trägt also den Code EXIT (8), liegt im WATER (Fläche 2) und hat Radiusklasse 1, das ist 6 in `radii`, also ein Ankunftsradius von 0,6 yd. Wegpunkt 1 hat das Zeichen `5` = 19 und den Code 1054976 = 256 + 1024 * 2 + 4096 * 1 + 1048576 * 1: COVERAGE, WATER, 0,6 yd und kein geprüfter Ausstieg (`noExit`).

`W.lo` beginnt mit `&!'#$###`: die Werte sind 4, 0, 5, 1, 2, 1, 1, 1, also hat Wegpunkt 0 vier Verbindungen und an Wegpunkt 1 beginnt keine. `W.lt` beginnt mit 52, 53, 73, 2398, 1: Verbindung 0 verbindet Wegpunkt 0 und Wegpunkt 52, Verbindung 1 verbindet 0 und 53, Verbindung 2 verbindet 0 und 73, Verbindung 3 verbindet 0 und 2398. `W.lf` beginnt mit `***,`: `*` hat den Wert 8, also Richtung 0 (beidseitig) mit Flagge 8 (Schwimmen); `,` hat den Wert 10 = Flaggen 2 + 8 (Wasserausstieg, Schwimmen).

Die ersten beiden Zellen: `cx = 1190, -6` (die zweite Zelle: 1184), `cy = 296, 4` (300), `cz = 13506, 434` (13940), `ch = 1, 11`, `cc = "!!"` (beide 0) und `an = "!$"` (0 und 2 Anschlüsse). Die erste Zelle hat keinen Anschluss. Die zweite Zelle hat ihren Ursprung bei (1184 * 8, 300 * 8) = (9472, 2400) yd, die mittlere Höhe 1394,0 yd bei einer halben Höhe von 1,1 yd (Band 1392,9 bis 1395,1), Klasse 0 heißt OPEN, ein Quadrat von 16 yd, und sie hat zwei Anschlüsse. Die ersten Werte von `W.ar` sind 93 und 10: Die Anschlüsse sind Wegpunkt 93 und Wegpunkt 93 + 10 = 103. Die ersten drei Zeichen von `W.aq` sind `%s2`, also (3 * 92 + 80) * 92 + 16 = 32768 = 0x8000; der erste Anschluss bedient damit nur Feld 15 (das vierte Feld der vierten Zeile) des 4 x 4-Rasters. Der erste Verbindungsanschluss dieser Datei ist der siebte: Die laufende Summe von `ar` erreicht dort -33888, das zu Verbindung 132 bei t = 96 von 256 dekodiert.

## 6. logical_targets.lua – NPCs, Kreaturen und Objekte

Die Datei definiert den Katalog der Ziele eines Gebiets in einer kompakten Form (Format 2), die die Konstanten der Datei einmal im Kopf und das, was Ziele einer Art gemeinsam haben, einmal je Klasse hält, sodass ein Ziel selbst nur eine kurze Zeile ist. Der Anfang des Darnassus-Katalogs (Hashwerte gekürzt):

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

**Kopffelder**

| Feld | Bedeutung |
| --- | --- |
| `format` | 2: die hier beschriebene kompakte Form, die einzige Form der logischen Kataloge. Ein Nutzer sollte eine Datei mit einer anderen Formatnummer ablehnen. |
| `schema` | Die Version des Zielvertrags. Derzeit 1. |
| `layer` | `"logical"` (der dynamische Katalog sagt `"dyn"`). |
| `zoneId` | Die Gebiets-ID. |
| `coordinateSpace` | `"world"`: Positionen sind in Weltkoordinaten (Abschnitt 2). Das gilt für jedes Ziel der Datei. |
| `nativeMapId` | Die native Karte des Gebiets (0, 1, 369 oder 2991). Das gilt für jedes Ziel. |
| `availability` | Die Standardverfügbarkeit einer Klasse (`"static"`), siehe unten. |
| `navFingerprint` | Vorhanden, wenn Zeilen Knotennummern tragen (Feld `n` unten): der Fingerabdruck der `navdata.lua`, zu der die Nummern gehören (der Wert des Fingerabdrucks in ihrem Kopf). Ein Nutzer verwendet `n` nur, wenn das geladene Gebiet diesen Fingerabdruck hat. |
| `payloadSha256`, `sourceSha256` | Hashwerte, die den Inhalt der Datei kennzeichnen. Ein Nutzer kann sie ignorieren. |

Alle 51 Dateien tragen `format=2`, `schema=1`, `layer="logical"`, `coordinateSpace="world"` und `availability="static"`.

**classes: was die Ziele einer Population gemeinsam haben.** Eine Klasse ist eine Liste; die Position sagt, was ein Wert ist.

| Position | Name | Bedeutung |
| --- | --- | --- |
| [1] | kind | `"npc"`, `"mob"`, `"creature"`, `"gameobject"`, `"herb"`, `"mining"`, `"mailbox"`, `"search_area"` oder `"transit_facility"` (die Arten in den Daten; ein Nutzer sollte zusätzlich `"live"` akzeptieren, das nicht vorkommt). npc, mob und creature sind Spawns einer Kreatur (ein NPC, ein Monster, eine Kreatur ohne bekannte Rolle); gameobject, herb, mining und mailbox sind Spawns eines Spielobjekts (herb: ein Kräuterknoten, mining: eine Erzader). `search_area` ist die Position eines Questziels ohne Kreatur oder Objekt (Kategorie `quest_explore`; der Name ist der Text des Ziels; die Position ist die Mitte des Gebiets). `transit_facility` ist ein Dungeon-Eingang, der nur eine ungefähre Position hat (Kategorie `dungeon`; die genauen Eingänge stehen in `dyn_targets.lua`, Abschnitt 7). Zwei Ziele mit derselben Artgruppe und demselben `entry` sind dieselbe Population. Die 124.699 Ziele sind 45.649 mob-, 18.539 creature-, 14.612 npc-, 12.057 gameobject-, 19.020 herb-, 14.614 mining-, 56 mailbox-, 147 search_area- und 5 transit_facility-Ziele. |
| [2] | category | Ein englischer Kategorieschlüssel oder eine Liste von Schlüsseln. Die verwendeten stehen unten. Im Nutzer lokalisieren. |
| [3] | entry | Die Vorlagen-ID der Kreatur oder des Objekts. Mehrere Ziele mit demselben `entry` sind verschiedene Spawns derselben Art (zum Beispiel alle Eber eines Gebiets); eine Liste, die Namen zeigt, sollte sie meist zu einer Zeile zusammenfassen. |
| [4] | nameEn | Der englische Name. |
| [5] | nameDe | Der deutsche Name; fehlt, wenn kein eigener deutscher Name bekannt ist oder der Name in beiden Sprachen gleich ist (3.131 von 13.013 Klassen). |
| `a` | availability | Die Verfügbarkeit, wenn sie nicht der Standard des Kopfes ist: `"possible_spawn"` für eine Platzierung, die zu keinem Zeitpunkt besetzt sein muss (zufällige oder gepoolte Spawns, eine einzelne unbestätigte Beobachtung). 67.112 Ziele sind `possible_spawn`. |

**Verwendete Kategorien** (ein Ziel zählt einmal je Schlüssel, den es trägt): `npc_or_mob` (74.689), `herb` (19.020), `ore` (14.614), `chest` (7.121), `quest_giver` (2.880), `object` (2.600), `object_type_25` (1.444), `vendor` (1.356), `trainer` (627), `interaction_object` (271), `quest_item` (238), `quest_explore` (147), `anvil` (203), `spirit_healer` (84), `forge` (79), `innkeeper` (73), `flight_master` (61), `mailbox` (56), `stable_master` (44), `banker` (43), `auctioneer` (30), `object_type_11` (19), `dungeon` (5) und `object_type_29` (2). `herb` ist die Kategorie der Art `herb`, `ore` die der Art `mining`. Allgemeine Schlüssel haben die Form `object_type_N`.

**targets: eine Zeile pro Ziel**

| Position | Bedeutung |
| --- | --- |
| [1] id | Eindeutige ID innerhalb des Gebiets, zum Beispiel `"creature_1079"` oder `"gameobject_18807"`. IDs haben weitere Formen; eine ID als undurchsichtige Zeichenkette behandeln. |
| [2] class | Der Index (ab 1) in `classes`. |
| [3] x, [4] y | Weltposition in Yards. |
| [5] z | Die Höhe. Ist die Höhe nicht bekannt, fehlt `z` (nie 0; 0 ist eine Höhe). Ein Nutzer behandelt „kein z“ als Höhe unbekannt. |
| `l` | Steht anstelle von `z`, wenn ein Ziel ohne bekannte Höhe über mehreren begehbaren Etagen liegt: eine Liste der Etagenhöhen, die niedrigste zuerst (2.367 Ziele). Der Nutzer muss herausfinden, welche Etage gemeint ist. Das Demo-Addon fragt den Spieler nur dort, wo er eine Wahl hat: wenn mindestens zwei der Etagen vom Start aus erreichbar sind; bei einer erreichbaren Etage geht die Route ohne Frage dorthin, und eine bekannte Höhe innerhalb einer Etage entscheidet ohne Frage. |
| `p` | `true` für ein ungefähres Ziel: Es hat keinen eigenen Wegpunkt (132 Ziele, 0,1 %). |
| `n` | Der feste Knoten des Ziels (siehe unten): die Nummer eines Wegpunkts in der `navdata.lua` des Gebiets (Gebietsbasis + `n` ist die globale Wegpunkt-ID); bei einem Ziel mit Etagen (`l`) eine Liste so lang wie `l`, mit `false` für eine Etage ohne Knoten. Nur dort vorhanden, wo sich der Knoten nicht über die Koordinaten finden lässt (6.535 Ziele). |

Ein Ziel trägt keinen Abstand zum Netz. Die Daten sagen, wo das Ziel ist, und sie nennen den Knoten des Ziels (unten); wo der Spieler das Netz betritt, um ein Ziel ohne Knoten zu erreichen, wird entschieden, wenn das Addon es bindet (Abschnitt 9). Das Feld `r` (Radius eines Flächenziels) gehört zum Format, kommt in den ausgelieferten Dateien aber nicht vor. Das Feld `s` (Suchbegriffe) kommt nur in den Klassen der 5 Dungeon-Eingänge der Art `transit_facility` vor, die außerdem `nk`, `nm` und `np` tragen (der gesprochene Name wie in Abschnitt 7).

**Der feste Knoten eines Ziels.** Jedes Ziel mit einer Position, die der Spieler erreichen kann, hat an seinem Zugangspunkt (dem erreichbaren Boden, der dem Ziel innerhalb von 5 yd und der Höhentoleranz am nächsten liegt) einen eigenen Wegpunkt, der wie jeder andere Wegpunkt angebunden ist (er trägt den Code TARGET). Ein Nutzer findet ihn über die Koordinaten: der Wegpunkt, dessen x und y jeweils höchstens 0,05 yd vom Ziel abweichen (die Hälfte der Auflösung von 0,1 yd der Wegpunktkoordinaten; mit Toleranz vergleichen, nie auf Gleichheit), und von diesen der mit dem kleinsten Höhenunterschied innerhalb der Höhentoleranz (ein WATER-Wegpunkt enthält alles unter seiner Oberfläche, bei ihm zählt also nur die obere Grenze). Wo die Koordinaten ihn nicht finden (der Zugangspunkt ist verschoben, weil das Ziel in einer Wand, im Fels oder im Wasser steht), trägt die Zeile `n`, und der Kopf trägt `navFingerprint`. In den Daten werden 117.884 Ziele über ihre Koordinaten gefunden und 6.535 über `n`. Ein Ziel ohne Knoten (`p = true`) wird wie ein ungefähres Ziel gebunden: Die Route führt zum nächsten Wegpunkt innerhalb des Suchradius in der Höhe des Ziels, der Rest ist eine ungeprüfte Gerade, und der Nutzer sollte „ungefähr“ sagen; wo kein solcher Wegpunkt eine Route hat, ist die Bindung über Zellen (unten) der Ausweichweg.

**Populationen und die Erreichbarkeitsregel.** Eine Gruppe von Spawns derselben Art gilt als erreichbar, wenn mindestens einer ihrer Spawns erreichbar ist. Spawns, die das Netz nicht erreicht, stehen nicht im Katalog, mit einer Ausnahme: Die Ziele von Questzielen werden nie entfernt. Jedes andere Ziel in der Datei ist daher über das Netz erreichbar (die letzte Strecke kann noch ungefähr sein, siehe oben).

**Ein Ziel an das Netz anbinden.** Hat ein Ziel einen festen Knoten, routet der Nutzer zu diesem Knoten, und die Route endet auf ihm; die Ankunft ist die normale Ankunft an einem Wegpunkt. Für jedes andere Ziel: Ein Nutzer findet die Anschlusszelle über der Zielposition, deren Höhenband zum `z` des Ziels passt (mit Toleranz), nimmt einen ihrer Anschlüsse (Wegpunkt oder Verbindungspunkt) als Ziel und routet dorthin. Eine WATER-Zelle enthält die Höhe der Oberfläche, und alles darunter ist unter Wasser, bei einer Wasserzelle zählt also nur die obere Grenze des Bandes (plus Toleranz). Enthält keine Zelle die Position, wird die nächste Zelle innerhalb eines Radius genommen und das Ziel als ungefähre Position gemeldet. Das Demo-Addon verwendet diese Standardwerte: ein Suchradius von 30 yd um ein Ziel, eine Höhentoleranz von 3 yd (6 yd als zweiter Versuch) und 3 yd um die Startposition.

## 7. dyn_targets.lua – Transit, Gebietsübergänge und Angelplätze

Der dynamische Katalog ist eine Liste von Zeilen: eine Kopftabelle mit `layer = "dyn"` (und ohne Feld `format`), dann `DynTargets.targets` mit einer Tabelle benannter Felder je Ziel, dann `WVN7Dyn[zoneId] = DynTargets`. Der Kopf trägt `schema`, `layer`, `zoneId`, `coordinateSpace`, Hashfelder und `navFingerprint` (der Fingerabdruck der `navdata.lua` derselben Ausgabe). Jede Zeile hat die Felder `id`, `kind`, `type`, `category`, `nameEn`, `nameDe`, `searchAliases`, `nativeMapId`, `coordinateSpace`, `x`, `y`, `z`, `zStatus` und `availability`; die Zeilen der Transit-Einrichtungen und Gebietsübergänge haben außerdem `entry` und `positionBasis`. Das Feld `source` ist ein Verwaltungsdatensatz, den ein Nutzer ignorieren sollte. Alle Zeilen haben `availability="static"` und eine bekannte Höhe. Eine Zeile kann `n` tragen, die Nummer ihres festen Knotens (unten). Es gibt vier Arten:

| Art | Anzahl | Bedeutung |
| --- | ---: | --- |
| `transit_facility` | 137 | Eine Einrichtung, um woanders hinzukommen (mit einer `facilityKind`, unten). |
| `zone_transition` | 140 | Ein Übergang in ein Nachbargebiet. |
| `fishing_spot` | 793 | Ein Platz zum Stehen und Angeln (unten). |
| `cave_center` | 39 | Der Zentralpunkt einer Höhle, Mine oder eines Tunnels (unten). |

Die Anzahlen der ersten beiden Arten und der `facilityKind`- und `positionBasis`-Werte unten enthalten die Angelplätze und die Höhlen-Zentralpunkte nicht.

| facilityKind | Anzahl | Bedeutung |
| --- | ---: | --- |
| `dungeon` | 25 | Ein Instanzeingang (17 verschiedene Dungeons, manche mit einem Flügel im Namen). Rolle `"entrance"`. Die Position ist der Ort, an dem ein Spieler erscheint, wenn er die Instanz verlässt (`positionBasis` `"teleport_exit_arrival"`). Ein Dungeon ohne eine solche Zeile hat einen ungefähren Eingang in `logical_targets.lua` (Abschnitt 6). Ein Dungeon-Eingang gehört zu dem Gebiet, auf dessen Boden er steht, nicht unbedingt zu dem Gebiet, dessen Kartenteil den Punkt enthält. |
| `boat` | 32 | Ein Schiffsanleger (16, Rolle `"waiting"`) und sein Punkt an Bord (16, Rolle `"onboard"`); siehe „Anleger“ unten. |
| `zeppelin` | 20 | Ein Zeppelin- oder Skyboot-Anleger (10, Rolle `"waiting"`) und sein Punkt an Bord (10, Rolle `"onboard"`). |
| `lift` | 34 | Eine Aufzugsplattform. Rolle `"waiting"` (obere und untere Station sind getrennte Ziele). |
| `tram` | 2 | Die beiden Hineingehen-Eingänge (Rolle `"entrance"`) in Sturmwind und Eisenschmiede, die in den Tunnel der Tiefenbahn führen. Der Tunnel hat acht weitere benannte Punkte ohne `facilityKind` (unten). |
| `portal` | 11 | Ein Portal. Acht haben die Rolle `"entrance"`: sechs betritt man durch Hineingehen (der Magierturm in Sturmwind, Rut'theran und Darnassus, das Fenster zum Geschmolzenen Kern und das Portal nach Naxxramas), und zwei sind die Portale der Insel Zephras, die angeklickt werden (nach Rohashi Spires und nach Valanaar, `actionKind` `"portal"`, `actionMode` `"click"`, `positionBasis` `"project_transition"`). Drei haben die Rolle `"exit"`: die Ankunft in Rohashi Spires und die beiden Ankünfte im Valanaar-Heiligtum, eine je Fraktion. |
| `wind_bridge` | 2 | Die Windbrücke der Insel Zephras: ihr Wartepunkt (Rolle `"entrance"`, `actionKind` `"wind_bridge"`, `actionMode` `"wait_for_signal"`) und ihre Landung (Rolle `"exit"`). `positionBasis` `"project_transition"`. |
| `dive` | 3 | Die Tauchpunkte: an den Ruinen von Blackfathom an der Dunkelküste „Hier tauchen“ (Rolle `"entrance"`) und „Hier auftauchen“ (Rolle `"exit"`), mit `actionKind` `"dive"` oder `"surface"` und `positionBasis` `"project_dive_transition"`; am Versunkenen Tempel in den Sümpfen des Elends eine Zeile „Hier tauchen“. |

Die acht benannten Punkte der Tiefenbahn (keine `facilityKind`; Kategorien `transit` und `tram`) sind die beiden Durchgänge nach Sturmwind und nach Eisenschmiede, die beiden „Rettungs“-Punkte, die beiden Stege und die beiden Punkte „in“ der Bahn an den Enden. Sie tragen keinen `nameKey`. Es gibt keine Wartebereiche und keine Fahrten.

**Gemeinsame Transitfelder**

| Feld | Bedeutung |
| --- | --- |
| `facilityKind`, `facilityRole` | Wie oben. Die Rolle ist `"entrance"`, `"exit"`, `"waiting"` oder `"onboard"`. |
| `sourceKey`, `transportRouteId`, `transportStopId` | Stabile Kennungen einer Einrichtung, einer Fahrzeugroute und einer Haltestelle. |
| `haltAxis` | Die Halteachse `{x,y,z}` des Fahrzeugs; der Wartepunkt liegt auf ihr. |
| `lift` | Zeitverhalten eines Aufzugs: `periodSeconds`, `dwellSeconds`, `stop`, `stops`, `offset`. |
| `interactionMode` | `"manual_wait"` für die Aufzüge: Der Spieler wartet an einem Wartepunkt (`waitingRadius`, höchstens 2 yd) und besteigt die Plattform selbst. Anleger tragen keinen `interactionMode`. |
| `activationMode` | `"walk_into_trigger"` für Ein- und Ausgänge: Der Spieler geht in ein Auslösevolumen. `activationPreX/Y/Z` ist ein Punkt, von dem aus hineinzugehen ist, `activationCaptureRadius` die Toleranz, `volume` beschreibt den Auslöser (Kugel oder ausgerichteter Quader). |
| `teleport` | Das Ziel eines Hineingehen-Auslösers: `{mapId, x, y, z, sameMap, ...}`. `teleports` (ein Ziel je Fraktion, jedes mit einem Feld `faction`) kommt nur am Eingang des Valanaar-Portals vor. |
| `actionKind`, `actionMode` | Die Art der passenden Aktion in der `navdata.lua` (`"portal"`, `"wind_bridge"`, `"dive"`, `"surface"`) und, wo der Spieler nicht einfach hineingeht, wie sie ausgelöst wird: `"click"` (ein Portalobjekt bedienen) oder `"wait_for_signal"` (an der Windbrücke auf ihr Signal warten, ohne Zeitgrenze). Vorhanden an den Tauchpunkten und an den Übergängen der Insel Zephras. |
| `faction`, `approximate`, `decision` | `faction` ist `"alliance"` oder `"horde"` an den beiden Ankunftszeilen des Valanaar-Portals. `approximate` ist `true` an den sieben Übergangszeilen der Insel Zephras: Ihre Positionen sind Schätzungen. `decision` ist eine Notiz an diesen Zeilen. |
| `dockId`, `boardingPointId`, `boardingProof` | Anleger: siehe „Anleger“ unten. |
| `n` | Die Nummer des festen Knotens der Zeile in der `navdata.lua` des Gebiets (Gebietsbasis + `n` ist die globale Wegpunkt-ID), nur dort, wo die Koordinaten den Knoten nicht finden (24 Zeilen). |
| `destinationEn`, `destinationMapId` | Der Ort, zu dem ein Fahrzeug fährt. |
| `positionBasis` | Wofür die Position steht; die Werte in den Daten sind bei Transit-Einrichtungen `halt_axis` (60), `vessel_deck` (26), `teleport_exit_arrival` (25), `trigger_volume_centre` (8), `project_transition` (7) und `project_dive_transition` (3), bei Gebietsübergängen `seam_route_majority` (114) und `gateway_centre_of_reachable` (26). |
| `waitpointProofId`, `approachProofId` | Namen der Datensätze, die dieses Ziel mit seinem Erfassungsdatensatz in der `navdata.lua` verbinden (siehe unten). |

**Anleger** (Schiffe und Zeppeline). Ein Anleger ist ein gewöhnlicher dynamischer Punkt auf einem eigenen Knoten: `facilityRole` `"waiting"`, kein `interactionMode`, kein `waitingRadius` und keine Einstiegsrichtung. `transportRouteId` und `transportStopId` nennen die Linie und die Haltestelle. `boardingPointId` nennt die zweite Zeile des Anlegers, den Punkt an Bord: `facilityRole` `"onboard"`, `dockId` (die `id` des Anlegers), dieselbe Linie, Haltestelle und dasselbe Ziel, `positionBasis` `"vessel_deck"`, `nameKey` `"on_ship"` („Am Schiff nach <Ort>“, „On the ship to <place>“) oder `"on_zeppelin"` und `boardingProof` (eine ID, die Länge und die Stufe der Verbindung und die Prüfungen, die sie bestanden hat). Der Punkt an Bord steht auf dem Deck des Fahrzeugs in seiner Halteposition und ist mit dem Anlegerknoten durch genau eine Verbindung (beide Richtungen, FINE) verbunden, die gegen die Geometrie des Gebiets und des Fahrzeugs geprüft wurde: Kollision in beide Richtungen, Boden unter jeder Probe, Abstand zu Wänden und zum Deckrand, eine Stufe von höchstens 1,5 yd. Die Route führt zu Fuß zum Anleger (Portale, Aufzüge und Teleports können Teil dieser Route sein); der Nutzer führt den Spieler dann zum Punkt an Bord. Das Besteigen des Fahrzeugs selbst ist nie Teil einer Route. Die Aufzüge behalten den Wartekreis.

Ein Schiffsanleger (gekürzt; der Datensatz `source` und die lange ID sind weggelassen):

```lua
{["boardingPointId"]="facility:transport:...:onboard",["category"]={"transit","boat"},
 ["destinationEn"]="Stormwind",["facilityKind"]="boat",["facilityRole"]="waiting",
 ["haltAxis"]={["x"]=6548.28,["y"]=942.239,["z"]=0.0},["id"]="facility:transport:...:waiting",
 ["kind"]="transit_facility",["nameAreaId"]=1519,["nameDe"]="Anleger Auberdine – Schiff Stormwind",
 ["nameEn"]="Dock Auberdine – boat Stormwind",["nameKey"]="dock_ship",["nameParam"]="Stormwind City",
 ["nativeMapId"]=1,["positionBasis"]="halt_axis",["transportRouteId"]="TaxiPath:11616",
 ["transportStopId"]="TaxiPathNode:177206",["x"]=6542.6,["y"]=919.7,["z"]=6.0,["zStatus"]="known"}
```

Sein Punkt an Bord (gekürzt):

```lua
{["boardingProof"]={["checks"]={"collision_both_ways","floor_every_sample","wall_clearance","rim_clearance","step"},
   ["id"]="vessel_link:facility:transport:...:waiting",["length"]=16.65,["step"]=0.1,["stepLimit"]=1.5},
 ["destinationEn"]="Stormwind",["dockId"]="facility:transport:...:waiting",["facilityKind"]="boat",
 ["facilityRole"]="onboard",["id"]="facility:transport:...:onboard",["kind"]="transit_facility",
 ["nameDe"]="Am Schiff nach Stormwind",["nameEn"]="On the ship to Stormwind",["nameKey"]="on_ship",
 ["nameParam"]="Stormwind City",["positionBasis"]="vessel_deck",["transportRouteId"]="TaxiPath:11616",
 ["transportStopId"]="TaxiPathNode:177206",["x"]=6546.0,["y"]=936.0,["z"]=6.1,["zStatus"]="known"}
```

Ein Portal zum Hineingehen (gekürzt):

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

**Wie ein dynamisches Ziel an das Netz gebunden ist.** Die physische Verbindung steht in den Navdaten des Gebiets: Die Einrichtung ist ein ACTION-Wegpunkt, der Erfassungsdatensatz im Extra `captures` wiederholt die Schlüsselwerte des Ziels (Position, Nachweis-IDs, Modus, Radien), und wo das Ziel der Verbindung Teil der Daten ist, gibt es eine Aktion (die Transitverbindung) für Portale, Aufzüge, Tiefenbahn-Eingänge, die Tauchpunkte und die Windbrücke. Der Erfassungsdatensatz ist die Bescheinigung, dass die Position ein echter Wartepunkt oder Auslöser ist. Das Demo-Addon akzeptiert ein Transitziel nur dann als bescheinigte Interaktion, wenn der Erfassungsdatensatz in den Navdaten dem Ziel entspricht (Position auf 0,1 yd und alle aufgeführten Schlüssel).

**Der feste Knoten einer Zeile.** Wie bei den logischen Zielen (Abschnitt 6) hat eine Zeile des dyn-Katalogs einen festen Knoten des Netzes: Ein Anleger, sein Punkt an Bord, eine Aufzugsstation, ein Höhlen-Zentralpunkt, ein Dungeon-Eingang an seiner Teleport-Ankunft und ein Angelplatz stehen genau auf einem Wegpunkt, den der Nutzer über die Koordinaten findet (x und y innerhalb von 0,05 yd, der kleinste Höhenunterschied innerhalb der Höhentoleranz). Ein Hineingehen-Auslöser steht auf seinem Erfassungspunkt innerhalb des Volumens; sein Knoten ist der ACTION-Wegpunkt an seinem Vorpunkt (`activationPre`), und die Zeile trägt `n`. Wo der Knoten nicht an den Koordinaten liegt, trägt die Zeile ebenfalls `n`. Die Route zu einer solchen Zeile endet genau auf ihrem Knoten, und die Ankunft ist die normale Ankunft an einem Wegpunkt. Eine Zeile ohne Knoten (zum Beispiel ein Gebietsübergang, der keine Naht ist) wird wie ein Ziel ohne Knoten über die Position gebunden (Abschnitt 6).

**Lokalisierte Namen (`nameKey`).** Jedes dynamische Ziel außer den acht benannten Punkten der Tiefenbahn trägt einen `nameKey` und meist einen Parameter, damit der Nutzer den Namen in der Sprache des Spielers sprechen kann: Der Schlüssel wählt eine Textvorlage, und der Ort kommt vom Client.

| nameKey | Anzahl | Bedeutung |
| --- | ---: | --- |
| `dungeon_entrance` | 25 | Dungeon-Eingang (Parameter: der Dungeon) |
| `portal` | 6 | Portal (Parameter: das Ziel) |
| `dock_ship` | 16 | Schiffsanleger (Parameter: das Ziel) |
| `dock_zeppelin` | 10 | Zeppelin- oder Skyboot-Anleger (Parameter: das Ziel) |
| `on_ship`, `on_zeppelin` | 16 + 10 | Punkt an Bord eines Anlegers (Parameter: das Ziel) |
| `elevator` | 34 | Aufzug |
| `tram_entrance` | 2 | Tiefenbahn-Eingang |
| `cave_center` | 39 | Zentralpunkt einer Höhle (der Gebietsname kommt vom Client) |
| `dive_entry`, `dive_exit` | 2 + 1 | „Hier tauchen“ / „Hier auftauchen“ |
| `rohashi_portal`, `rohashi_arrival` | 1 + 1 | Portal nach Rohashi Spires und die Ankunft dort |
| `valanaar_portal` | 1 | Portal nach Valanaar |
| `valanaar_arrival_alliance`, `valanaar_arrival_horde` | 1 + 1 | Ankunft der Allianz / der Horde im Valanaar-Heiligtum |
| `wind_bridge_wait`, `wind_bridge_landing` | 1 + 1 | Wartepunkt der Windbrücke und ihre Landung |
| `zone_transition` | 140 | Übergang in ein Nachbargebiet (Parameter: der Nachbar) |
| `fishing_spot_shore` | 785 | Angelplatz am Ufer (Parameter: das Gebiet des Wurfpunkts) |
| `fishing_spot_structure` | 8 | Angelplatz auf einem Steg, Kai oder einer Brücke über tiefem Wasser (Parameter: das Gebiet des Wurfpunkts) |

`nameAreaId` (eine AreaTable-ID) oder `nameMapId` (eine Karten-ID) nennt den Ort; `nameParam` ist der englische Name als Ausweichwert. `nameSuffix = {key, value}` kommt dazu, wenn zwei Ziele eines Gebiets gleich gesprochen würden: `key` ist `"lower"` oder `"upper"` für zwei Etagen, `"z"` mit einer Höhe oder `"number"` mit einer laufenden Nummer. Das Demo-Addon hat die Textvorlagen in seiner `Localization.lua`. `nameEn` und `nameDe` enthalten fertige Texte; die fertigen Namen der `zone_transition`-Ziele lauten in beiden Sprachen „Übergang <Gebiet>“, den gesprochenen Text daher aus `nameKey` und `nameParam` bilden.

**Gebietsübergänge (`kind = "zone_transition"`).** Ein solches Ziel ist der empfohlene Ort, an dem ein Spieler von einem Gebiet in ein Nachbargebiet geht: eine Position `(x, y, z)` an einem Übergang. Es nennt den Nachbarn mit `nameParam` und `nameAreaId`. Ist der Übergang eine Naht (114 der 140 Ziele), ist `seamId` die ID dieser Naht im Index. Die Position markiert den Ort, an dem die meisten Routen zwischen den beiden Gebieten hindurchführen (`positionBasis` `"seam_route_majority"`, 114 Ziele), oder die Mitte der erreichbaren Gateways (`"gateway_centre_of_reachable"`, 26 Ziele). Die Zusatzfelder `gateways`, `gatewayCount`, `reachableGateways`, `roadShare`, `seamPairs`, `seamRoutes`, `seamTied`, `chosenGateway` und `gatewayDistance` beschreiben den Übergang genauer; ein Nutzer braucht sie nicht.

**Angelplätze (`kind = "fishing_spot"`).** Ein Angelplatz ist ein Platz zum Stehen und Angeln. Die Daten enthalten 793 Plätze in 45 Gebieten; die Tiefenbahn, Eisenschmiede, Unterstadt, Ödland, die Verwüsteten Lande und Teufelswald haben keine. Jedes befischbare Gewässer hat zwei bis vier Plätze, mindestens 40 yd voneinander entfernt, damit zwei Plätze nie ins selbe Wasser werfen. Die Position `(x, y, z)` ist der Standpunkt: fester Boden am Ufer oder auf einem Steg, Kai oder einer Brücke. Waten im flachen Wasser ist erlaubt, Schwimmen nicht. In Richtung des Wassers ist die ganze Strecke von `fishingCastMin` bis `fishingCastMax` Yards vom Standpunkt (10 und 20 yd, die Wurfweite) Wasser. Ein Angelplatz hat keinen Erfassungsdatensatz; sein Standpunkt ist ein Wegpunkt, den ein Nutzer über die Koordinaten findet wie den Knoten jedes anderen Ziels.

Die Zeile enthält den Wasserpunkt nicht. Ein Nutzer rechnet ihn als Standpunkt plus `(fishingDirX, fishingDirY)` mal `fishingPreviewDistance` (15 yd, die Mitte der Wurfweite). Der Wasserpunkt dient nur der Orientierung und ist nie ein Laufziel: WowVision dreht den Spieler mit der Taste I zu ihm, und nach der Ankunft ertönt ein Richtungston vom Wasser her.

| Feld | Bedeutung |
| --- | --- |
| `kind`, `type`, `category` | `"fishing_spot"`, `"fishing_spot"` und `{"fishing_spot"}`. |
| `id` | `fishing_spot:<x>:<y>`: der auf ganze Yards gerundete Standpunkt. |
| `fishingDirX`, `fishingDirY` | Ein Einheitsvektor in der Weltebene vom Standpunkt zum Wasser (vier Dezimalen). |
| `fishingPreviewDistance` | Der Abstand vom Standpunkt zum Wasserpunkt, 15 yd. |
| `fishingCastMin`, `fishingCastMax` | Die Wurfweite, 10 und 20 yd. |
| `nameKey`, `nameAreaId`, `nameParam` | `fishing_spot_shore` oder `fishing_spot_structure` (ein Standpunkt auf Steg, Kai oder Brücke über tiefem Wasser); das Gebiet des Wurfpunkts als AreaTable-ID, damit der Nutzer seinen Namen in der Sprache des Spielers spricht; der englische Gebietsname als Ausweichwert (der Gebietsname, wenn das Gebiet keinen hat). |
| `nameSuffix` | `{key = "number", value = n}`, wenn mehrere Plätze eines Gebiets gleich gesprochen würden. Die Nummern laufen von Norden nach Süden. |
| `nameEn`, `nameDe` | Fertige Texte ohne die Nummer: „Fishing spot on the shore: <Gebiet>“ oder „Fishing spot on pier or quay: <Gebiet>“, auf Deutsch „Angelplatz am Ufer: <Gebiet>“ oder „Angelplatz auf Steg oder Kai: <Gebiet>“. |
| `searchAliases` | `"Angelplatz"`, `"Angeln"`, `"fishing"`, `"fishing spot"`. |

Ein Angelplatz (gekürzt; der Datensatz `source` ist weggelassen):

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

**Höhlen-Zentralpunkte (`kind = "cave_center"`).** Ein Höhlen-Zentralpunkt ist ein Wegpunkt des Netzes in der Mitte einer benannten Höhle, Mine oder eines Tunnels (nie eines Gebäudes). Die Daten enthalten 39 Punkte in 16 Gebieten; eine Höhle mit zwei oder mehr großen Kammern hat einen Punkt je Kammer. Der Punkt steht auf dem Boden der Höhle, abseits von Wänden und Kanten, und gehört zum Hauptnetz. Wie ein Angelplatz hat er keinen Erfassungsdatensatz; der Nutzer bindet ihn über seinen Knoten.

| Feld | Bedeutung |
| --- | --- |
| `id` | `cave_center:<Gebiet>` oder `cave_center:<Gebiet>:<n>` bei mehreren Punkten einer Höhle (die Nummern laufen von Norden nach Süden); `<Gebiet>` ist die AreaTable-ID der Höhle. |
| `kind`, `type`, `category` | `"cave_center"`, `"cave_center"` und `{"cave"}`. |
| `nameKey`, `nameAreaId`, `nameParam` | `"cave_center"`; die AreaTable-ID der Höhle, damit der Nutzer ihren Namen in der Sprache des Spielers spricht; der englische Gebietsname als Ausweichwert. |
| `nameEn`, `nameDe` | „Central point: <Gebiet>“ und auf Deutsch „Zentralpunkt: <Gebiet>“ (der deutsche Text enthält den englischen Gebietsnamen; `nameKey` und `nameAreaId` sprechen). |
| `nameSuffix` | `"lower"` oder `"upper"` für zwei Etagen, sonst eine laufende Nummer, wenn mehrere Punkte gleich gesprochen würden. |
| `searchAliases` | `"Zentralpunkt"`, `"Höhle"`, `"central point"`, `"cave"`. |

## 8. Gebietsübergänge allgemein

Gebietspaare, die zu Fuß aneinandergrenzen, haben Nähte; ein Paar ohne begehbaren Übergang hat keine. Brennende Steppe und Flusslande zum Beispiel treffen an einer Steilstufe ohne Fußweg zusammen, und der Weg zwischen ihnen führt durch das Rotkammgebirge.

| Art | Beschreibung |
| --- | --- |
| Nähte zu Fuß | Die große Mehrheit. Eine Grenze wird von vielen Nähten überquert, entlang ihrer Länge verteilt, sodass eine Route überall dort hinübergehen kann, wo die Grenze begehbar ist (zum Beispiel hunderte Nähte zwischen Durotar und Brachland). |
| Wassernähte | Wo eine Grenze einen See oder das Meer kreuzt, ist die Naht eine Schwimmverbindung (`water = true`). Es sind 1.443 der 3.042 Nähte. Eine Suche multipliziert ihre Kosten mit dem Schwimmfaktor. |
| Durchgänge | Städte und Tunnel sind eigene Gebiete, die durch Nähte mit ihrer Umgebung verbunden sind: Sturmwind mit dem Wald von Elwynn, die Unterstadt mit Tirisfal, Orgrimmar mit Durotar und Brachland, Eisenschmiede mit Dun Morogh (2 Nähte). Teufelswald ist durch den Tunnel von Timbermaw Hold mit Mondlichtung und mit Winterspring verbunden (je 2 Nähte). |
| Portale | Ein Portal, das in ein Nachbargebiet führt, wie das zwischen Rut'theran in Teldrassil und Darnassus, ist zusätzlich zu den Nähten zwischen den Gebieten als Aktion mit ihrem Ziel im anderen Gebiet gespeichert. |
| Tiefenbahn | Die Tiefenbahn ist eine eigene Karte (native Karte 369) mit einem begehbaren Tunnel von etwa 2.500 yd. Sie hat keine Nähte. Sie ist mit Sturmwind und Eisenschmiede durch Hineingehen-Aktionen verbunden: Der Auslöser in Sturmwind (2173) oder in Eisenschmiede (2175) führt in den Tunnel, und die Auslöser an den beiden Tunnelenden (2171 am Sturmwinder Ende, 2166 am Ende bei Eisenschmiede) führen wieder hinaus. Die Bahn selbst ist nicht abgebildet: Es gibt keine Fahrt-Aktionen und keine Wartebereiche. Eine Route zwischen Sturmwind und Eisenschmiede durch den Korridor führt zu Fuß durch den Tunnel. Das Netz des Tunnels ist klein (32 Wegpunkte, 31 Verbindungen), und seine acht benannten Punkte (Abschnitt 7) sind die Ziele. |
| Tauchübergang | Die Ruinen von Blackfathom an der Dunkelküste sind durch ein Aktionspaar (`"dive"` und `"surface"`) zwischen den Punkten „Hier tauchen“ und „Hier auftauchen“ mit der Küste verbunden. |
| Insel Zephras | Die Insel Zephras (native Karte 2991) hat keine Nähte und keine Verbindung zu Fuß zu einem anderen Gebiet. Innerhalb des Gebiets sind der Vorsprung der Rohashi Spires und die Ritualplattform durch drei Übergänge (alle mit geschätzten Positionen) mit der Hauptinsel verbunden: ein Portal, das angeklickt wird, von der Hauptinsel zum Vorsprung; die Windbrücke vom Vorsprung zur Ritualplattform, an der der Spieler am Wartepunkt auf das Signal der Brücke wartet und dann in die Windströmung tritt, ohne Zeitgrenze; und ein angeklicktes Portal von der Plattform ins Valanaar-Heiligtum auf der Hauptinsel, mit einer Ankunft je Fraktion (jede nur für Spieler dieser Fraktion). Alle vier Aktionen führen vom Gebiet ins selbe Gebiet. |
| Fahrzeuge | Schiffe, Zeppeline und Skyboote sind nicht Teil von Routen. Ihre Anleger und die Punkte an Bord sind Ziele (Abschnitt 7, „Anleger“). Die Insel Zephras hat zwei Anleger (Zeppelin- oder Skyboot-Verbindungen nach Dalaran im Alteracgebirge und nach Donnerfels). Flugrouten kommen in den Daten nicht vor. |

## 9. Nutzung der Daten: laden, binden, routen, führen

Im Folgenden steht das Verfahren, dem das Demo-Addon folgt. Es ist ein gutes Vorbild für andere Umsetzungen.

1. **Laden.** Alle Dateien beim Start laden (das Demo listet sie in seiner `.toc`). Die Rohtabellen behalten und die Kontinentindizes in eine Gebietstabelle und eine Nahttabelle einlesen. Einen logischen Katalog in seiner kompakten Form halten (kleine Arrays). Eine Tabelle je Ziel nur für die Ziele anlegen, die gebraucht werden (die Treffer einer Suche, ein einzelnes Ziel nach ID): Für jede Zeile liefert die Klasse Art, Kategorien, `entry`, Namen und Verfügbarkeit, und der Kopf liefert die native Karte, den Koordinatenraum und die Standardverfügbarkeit.
2. **Orten.** Das Gebiet des Spielers finden. Das Demo fragt den Client nach der aktuellen Karte des Spielers und steigt die übergeordneten Karten hinauf, bis es eine UiMap-ID findet, die in den `uiMaps` eines Gebiets steht; eine Instanz wie die Tiefenbahn wird über ihre native Karten-ID gefunden. Die Weltrechtecke rechnen eine Position auf der Weltkarte in Weltkoordinaten um und wählen Kandidatengebiete für einen Weltpunkt. Ist das Gebiet nicht verfügbar, sollte der Nutzer das sagen.
3. **Bei Bedarf dekodieren.** Ein Gebiet erst dekodieren, wenn eine Route es braucht: das Gebiet des Starts, das Gebiet des Ziels und jedes Gebiet, das die Suche über eine Naht betritt. Dekodieren heißt: die laufenden Summen von x, y und z (geteilt durch 10), die Nachschläge im Codewörterbuch, die Verbindungstabelle aus `lo`, `lt` und `lf` (mit der aus den Koordinaten berechneten Länge jeder Verbindung), die Extras und die Zelltabellen (Ursprünge, Bänder, Anschlüsse). Ein Gebiet wird einmal dekodiert und dann behalten.
4. **Den Start binden.** Die Zellen über der Spielerposition (x, y) finden, deren Höhenband die Spielerhöhe mit einer Toleranz von 3 yd enthält. FINE-Zellen (8 yd) werden vor OPEN-Zellen (16 yd) versucht; ein schwimmender Spieler nutzt nur WATER-Zellen (32 yd). Enthält keine Zelle den Punkt, die nächste Zelle innerhalb von 3 yd nehmen. Unter den Anschlüssen der Zelle diejenigen bevorzugen, bei denen das Bit des Feldes des Spielers in der Feldmaske gesetzt ist (nächster zuerst), dann die der Nachbarfelder, dann alle. Ein Anschluss ist ein Wegpunkt oder ein Punkt auf einer Verbindung; ein Punkt auf einer Verbindung wird ein vorübergehender Wegpunkt, der mit beiden Enden der Verbindung verbunden wird. Ist die Höhe unbekannt und liegen an der Position mehrere Etagen übereinander, ist die Wahl mehrdeutig; das Demo-Addon nutzt dann seine laufende Route, die zuletzt bekannte Höhe oder fragt den Spieler.
5. **Das Ziel binden.** Zuerst der feste Knoten (Abschnitte 6 und 7): der Wegpunkt an den Koordinaten des Ziels oder, wo die Zeile `n` trägt und das `navFingerprint` des Kopfes dem Fingerabdruck des geladenen Gebiets entspricht, der Wegpunkt `n`. Die Route endet dann genau auf diesem Knoten. Ein Ziel ohne Knoten: der nächste Wegpunkt innerhalb des Suchradius in der Höhe des Ziels, der Rest eine ungeprüfte Gerade („ungefähr“ sagen). Wo das keine Route findet, wie in Abschnitt 6 beschrieben: die Zelle über (oder nächst) dem Ziel, dann ein Anschluss der Zelle. Die anderen Anschlüsse der Zelle werden der Reihe nach versucht, wenn keine Route den ersten erreicht.
6. **Routen.** Eine A*-Suche über die Vereinigung aller dekodierten Gebiete, vom Startanschluss zum Zielanschluss. Die Kanten sind:
   - **Verbindungen,** in ihrer erlaubten Richtung; Kosten = `(Länge + 15 yd) * Faktor`. Die 15 yd sind ein Sprungkostenaufschlag: Sie zählen den Wegpunkt, den der Spieler ansteuern muss (Teilverbindungen zu Nahtpunkten, Nähte und Aktionen tragen ihn nicht). Der Faktor ist 1 für gewöhnliche Verbindungen, 1,5 für FINE-Verbindungen und `1,5 * (1 + p/100)` für Schwimmverbindungen, wobei `p` eine Komforteinstellung des Spielers ist (Standard 60). Straßenverbindungen erhalten in einem zweiten Durchlauf den verminderten Faktor `1 / (1 + p/100)`, und das Ergebnis dieses Durchlaufs wird verwendet, wenn seine geometrische Länge höchstens `1 + p/100` mal so groß ist wie die des einfachen Durchlaufs.
   - **Nähte,** wie in Abschnitt 4 beschrieben, mit ihren Kosten (bei Wassernähten mal dem Schwimmfaktor), in beide Richtungen.
   - **Aktionen** (Transitverbindungen), wenn der Nutzer sie zulässt. Das Demo-Addon erlaubt jede Aktion außer dem Besteigen eines Fahrzeugs: Hineingehen-Portale und -Auslöser, angeklickte Portale, die Tauch- und Auftauch-Aktionen, die Windbrücke und Aufzüge. Eine Aktion mit `faction` wird nur für einen Spieler dieser Fraktion verwendet. Portale, Aufzüge und Teleports sind auch Teil der Route zu einem Anleger (Teldrassil: Dolanaar, das Portal nach Darnassus, der Anleger bei Rut'theran); nur die Fahrt des Fahrzeugs ist es nie.
   - Eine Route ist die Liste der Wegpunkte, die die Suche durchläuft, mit den vorübergehenden Punkten an ihren Enden. Das Demo-Addon überspringt einen BRANCH-Wegpunkt, der nur durchlaufen wird.
7. **Führen.** Für jeden Wegpunkt, zu dem der Spieler gehen soll, Richtung und Entfernung ansagen. Der Wegpunkt gilt als erreicht, wenn der Spieler innerhalb seines Ankunftsradius ist (aus den Daten, optional durch eine Einstellung erhöht), oder die Torlinie des Wegpunkts überschritten hat (eine Linie senkrecht zur eintreffenden Verbindung, doppelt so lang wie die halbe Breite), oder in OPEN-Gelände die Winkelhalbierende am Wegpunkt überschritten hat und in der Anschlusszelle des nächsten steht. Ein Spieler, der die Route verlässt und die Anschlusszelle eines späteren Wegpunkts betritt, kann dort fortfahren. Die Route zu einem festen Knoten endet genau auf ihm, und die Ankunft ist die normale. An einem Anleger führt das Demo-Addon den Spieler dann weiter zum Punkt an Bord; am Wegpunkt eines Auslösers beginnt die Aktivierung (Hineingehen in das Auslösevolumen) auf diesem Knoten.
8. **Neue Gebiete und Karten.** Eine Route, die eine Naht überquert, geht einfach im nächsten Gebiet weiter. Nach einer Transitaktion auf eine andere Karte (die Tiefenbahn, ein Portal) werden die Gebiete der neuen Karte dekodiert, und das Routen geht dort weiter. Der Client meldet keine brauchbare Spielerhöhe, deshalb wird die Ankunft eines Teleports in der Ebene erkannt: Der Spieler steht auf der Karte des Ziels im Ankunftsvolumen der Aktion (oder innerhalb des Ankunftsradius des Ausgangswegpunkts) und wurde vorher im Startvolumen gesehen, oder die Karte hat gewechselt; die Aktion schließt dann von selbst ab, und die Route geht weiter, ohne Bestätigung und ohne Zeitgrenze.

## 10. Qualitätszusicherungen

Das sind Eigenschaften dieser Ausgabe der Daten:

- **Begehbare Verbindungen.** Jede Verbindung ist eine geprüfte gerade begehbare Linie. Jeder Anschluss einer Zelle ist von den Feldern, die seine Maske nennt, direkt erreichbar.
- **Abdeckung.** Je Gebiet lassen sich mindestens 95 % der getesteten Positionen auf begehbarem Boden mit einer Route an das Netz anbinden; in den 50 Gebieten mit einer Messung liegen die Werte zwischen 97,9 % (Darnassus) und 99,7 % (Mulgore).
- **Zielerreichbarkeit.** In den 50 Gebieten mit einer Messung sind mindestens 95 % der Zielgruppen über das Netz erreichbar (der niedrigste Wert ist 98,8 % an der Dunkelküste; 48 Gebiete liegen bei 99 % oder mehr und 35 Gebiete bei 100 %). Eine Zielgruppe sind alle Spawns einer Kreatur oder eines Objekts; ein erreichbares Mitglied genügt. Nicht erreichbare Ziele stehen nicht in den Katalogen, außer den Zielen von Questzielen, die nie entfernt werden. Die Ruinen von Blackfathom an der Dunkelküste werden über den Tauchübergang erreicht, der Vorsprung der Rohashi Spires und die Ritualplattform der Insel Zephras über deren Übergänge. Einige Gruppen im Shatterspear Vale bleiben unerreichbar (ein abgeschlossener Teil des Wassernetzes).
- **Nähte.** Alle 3.042 Nähte zeigen auf vorhandene Wegpunkte oder Verbindungen, und jedes GATEWAY-Ende nennt seine Naht-ID.
- **Größe.** Keine Navigationsdatei eines Gebiets überschreitet 7,5 MB (die größten sind The Barrens mit etwa 7,05 MB, Ashenvale mit etwa 6,2 MB und Feralas mit etwa 4,9 MB).

Diese Zahlen beschreiben diese Ausgabe der Daten. Sie sind keine Garantie für jede Position der Spielwelt.

## 11. Versionen und Austausch der Daten

**Formatversion.** Das Format der `navdata.lua` heißt „Schema 7“: `version=7` im Kopf jeder Datei. Die Zielkataloge tragen `schema=1`; ein logischer Katalog trägt zusätzlich `format=2`, die kompakte Form aus Abschnitt 6 (der dynamische Katalog hat kein Feld `format`). Die Versionsnummer ist die Verträglichkeitsmarke: Eine Umsetzung, die Version 7 erwartet, sollte Dateien mit einer anderen Nummer ablehnen, und eine, die Format 2 liest, sollte ein ihr unbekanntes Format ablehnen. Diese Seite beschreibt Version 7.

**Die Dateien nicht von Hand ändern.** Die Dateien verweisen über Wegpunktnummern, Verbindungsnummern und Naht-IDs aufeinander, und der Fingerabdruck im Index muss dem in der Gebietsdatei entsprechen. Eine Änderung von Hand würde mehr zerstören, als sie repariert.

**Was die Aktualisierung eines Gebiets ändert.**

- Eine neue Ausgabe eines Gebiets nummeriert seine Wegpunkte, Verbindungen und Zellen neu und gibt ihm einen neuen Fingerabdruck. Der Index und die Gebietsdateien derselben Ausgabe gehören zusammen; sie nicht mit Dateien einer anderen Ausgabe mischen.
- Die Nahtdatensätze der Paare, die das Gebiet enthalten, werden ebenfalls ersetzt.
- Die Zielkataloge enthalten keine Wegpunktnummern, sie können also aufgefrischt werden, ohne die `navdata.lua` anzufassen.

Bei der Aktualisierung der eigenen Kopie der Daten den ganzen Ordner `Forever` ersetzen, oder mindestens den Index des Kontinents zusammen mit den Dateien jedes geänderten Gebiets.

## 12. Einschränkungen

- **Routen sind nur zu Fuß.** Schiffe, Zeppeline, Skyboote, die Tiefenbahn und Flugrouten sind nicht Teil von Routen. Ihre Anleger und die Punkte an Bord sind Ziele.
- **Die Fraktionsmarkierung ist nur Datenmaterial.** 41 Gebiete tragen `W.factions`; die Markierung verbietet nichts. Ein Nutzer, der sie ignoriert, kann einen Spieler durch Posten und Hauptstädte der gegnerischen Fraktion führen.
- **Keine Vermeidung gefährlicher Gebiete.** Ziele und Wegpunkte tragen keine Angaben zu feindlichen Kreaturen oder deren Stufen (das Feld `l` eines Ziels ist eine Liste von Etagenhöhen).
- **Wasser ist zweidimensional.** Ein Gewässer hat eine Oberfläche, und es gibt keine Tauchrouten in überflutete Höhlen. Der Meeresgrund unter tiefem Wasser gehört nicht zum Landnetz. Die einzige Ausnahme ist der Tauchübergang an den Ruinen von Blackfathom an der Dunkelküste.
- **Keine Innenräume von Dungeons und Schlachtzügen.** Die Tiefenbahn ist die einzige Instanzkarte. Dungeon-Eingänge gibt es für 17 Dungeons; für Zul'Farrak und vier weitere Eingänge gibt es nur eine ungefähre Position (Abschnitt 6).
- **Die Ruinen von Gilneas sind nicht enthalten:** Der Client hat kein Gelände für sie.
- **Manche Orte sind nicht erreichbar:** drei Personen in Dalaran im Alteracgebirge (Conjurer Weinhaus, Fuzz und Archmage Ansirem Runeweaver) stehen nicht im Katalog. Die Stadt selbst ist erreichbar. Questziele werden nie aus dem Katalog entfernt, und einige davon liegen dort, wo es keinen begehbaren Boden gibt.
- **Geschätzte Übergänge.** Die Positionen der Portale und der Windbrücke der Insel Zephras sind Schätzungen (`approximate = true`). Der Spieler muss dort handeln: das Portal anklicken oder an der Windbrücke auf ihr Signal warten.
- **Manche Ziele sind nur ungefähr.** Ein Ziel ohne eigenen Wegpunkt (132 Ziele) wird an den nächsten Wegpunkt angebunden (im Demo-Addon bis zu 30 yd entfernt) und als ungefähr gemeldet. Ein Ziel ohne bekannte Höhe über mehreren Etagen kann eine Etagenwahl brauchen.
- **Kreaturendaten.** Kreaturen tragen meist keine Rolle (Kategorie `npc_or_mob`), und ihr deutscher Name fällt auf den englischen zurück, wenn keiner bekannt ist. Kreaturenpositionen sind Spawnpunkte; Kreaturen bewegen sich.
- **Die Spielerhöhe.** Ein Nutzer kann sich nicht darauf verlassen, dass das Spiel die Höhe des Spielers in der offenen Welt meldet; übereinanderliegende Etagen (Treppen, Türme, mehrstöckige Gebäude) können daher mehrdeutig sein.
- **Namen der Gebietsübergänge.** Die fertigen `nameEn` und `nameDe` der `zone_transition`-Ziele lauten in beiden Sprachen „Übergang <Gebiet>“ (Abschnitt 7).
