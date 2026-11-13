[English](Home) | [Deutsch](Home-de)

# World of Warcraft – Navigationsdaten

Navigationsdaten für Fußwege in World of Warcraft, gemacht für Addons, die blinde Spielerinnen und Spieler führen.

**Inhalt:** [Überblick](#1-überblick) · [Was wir haben](#2-was-wir-haben) · [Lücken](#3-lücken) · [Kennzahlen](#4-kennzahlen) · [Demo-Routen](#5-demo-routen) · [Demo-Addon](#6-demo-addon) · [Technische Seiten](#7-technische-seiten)

## 1. Überblick

Dieses Repository stellt aktuelle Navigationsdaten für World of Warcraft bereit. Ein Addon, das die Daten liest, kann die Frage „Wie komme ich zu Fuß von hier zum Gastwirt?“ mit einer kurzen Liste von Wegpunkten beantworten. Jeder Wegpunkt ist vom vorigen aus geradeaus zu Fuß erreichbar.

### Was sind Navigationsdaten?

Die Navigationsdaten bestehen aus zwei Ebenen:

- **Physische Ebene** (`navdata.lua`): das Wegpunktnetz eines Gebiets.
- **Logische Ebene** (`logical_targets.lua` und `dyn_targets.lua`): die Orte, zu denen ein Spieler laufen möchte. Jedes Ziel, das ein Spieler erreichen kann, hat an seinem Zugangspunkt einen eigenen Wegpunkt, sodass eine Route zu ihm genau auf diesem Wegpunkt endet.

Jede Ebene ist eine Sammlung von Koordinaten (X/Y/Z). Ein physischer Wegpunkt steht für einen eindeutigen, besuchbaren Ort in der Welt, und eine Verbindung zwischen zwei Wegpunkten ist eine zugesicherte begehbare Linie. X und Y sind immer gesetzt; Z ist bei allen physischen Wegpunkten gesetzt und bei den logischen Zielen, wo es verfügbar ist.

- Die physische Ebene sichert eine Abdeckung von mindestens 95 % des begehbaren Bodens jedes Gebiets zu: Von mindestens 95 % der Positionen auf begehbarem Gelände gibt es eine Route zum Netz.
- Die logische Ebene enthält alle bekannten Spawns von NPCs, Monstern, Objekten, Kräutern und Erzen im selben Koordinatensystem, sodass ein Addon sie an die physische Ebene anbinden kann.
- Die dynamischen Ziele beschreiben alle bekannten Portale, Schiffs- und Zeppelinanleger (jeweils mit dem Punkt an Bord), Aufzüge, Dungeon-Eingänge und die Übergänge zwischen benachbarten Gebieten. Dazu enthalten sie Angelplätze (Orte zum Stehen und Angeln an den Gewässern von 45 Gebieten) und die Zentralpunkte von Höhlen, Minen und Tunneln.

### Wofür ist das gut?

Die Navigationsdaten werden von Addons für die Gemeinschaft blinder Spieler verwendet, damit so viel wie möglich selbstständig gespielt werden kann. Derzeit nutzt WowVision die Daten.

### Unterstützte Version

Derzeit wird die folgende WoW-Version unterstützt:

- WoW Forever (Client-Serie 1.60.1)

Die Daten werden aktuell gehalten. Andere Spielversionen und Erweiterungen sind nicht abgedeckt.

### Einschränkungen

Dungeons sind nicht enthalten, nur die Dungeon-Eingänge. Routen führen immer zu Fuß; siehe [Lücken](#3-lücken).

### Fehler und Probleme

Fehler, Probleme und Auffälligkeiten bitte gern melden (GitHub-Issues dieses Repositorys).

## 2. Was wir haben

Die Daten decken **51 Gebiete mit Fußnavigation auf 4 Karten** ab: 26 Gebiete der Östlichen Königreiche, 23 Gebiete von Kalimdor, die Insel Zephras auf der Elementarebene und die Tiefenbahn als Transitgebiet. 6 der Gebiete sind Städte (Sturmwind, Eisenschmiede, Unterstadt, Darnassus, Orgrimmar, Donnerfels).

| Karte | Kartenkennung | Gebiete | Davon Städte | Wegpunkte | Ziele |
| --- | ---: | ---: | ---: | ---: | ---: |
| Östliche Königreiche | 0 | 26 | 3 | 627.626 | 63.134 |
| Kalimdor | 1 | 23 | 3 | 726.886 | 53.193 |
| Insel Zephras (eigene Karte, Elementarebene) | 2991 | 1 | 0 | 38.340 | 8.369 |
| Tiefenbahn (Transitgebiet) | 369 | 1 | 0 | 32 | 3 |
| **Summe** |  | **51** | **6** | **1.392.884** | **124.699** |

### Was die Daten enthalten

- **Physisches Wegpunktnetz.** Ein Netz aus Wegpunkten und geraden Verbindungen (1.392.884 Wegpunkte, 12.744.868 Verbindungen) sowie ein Raster aus Anschlusszellen, das eine Position eines Gebiets an das Netz bindet. Offenes Gelände, feines Gelände (Gebäude, Treppen, Höhlen, Brücken) und Wasser werden unterschieden. Der Meeresgrund unter tiefem Wasser gehört nicht zum Landnetz.
- **Kataloge der Orte** (124.699 Ziele): NPCs (14.612: Questgeber, Händler, Lehrer, Flugmeister, Gastwirte, Bankiers, Auktionatoren und mehr), Kreaturen (45.649 Monster und 18.539 weitere Kreaturen), Spielobjekte (45.691: Truhen, Kräuter- und Erzadern, Ambosse, Schmieden und mehr), 56 Briefkästen, 147 Questerkundungsgebiete und 5 Dungeon-Eingänge mit ungefährer Position. Jedes Ziel hat eine Position, einen englischen und einen deutschen Namen und, wo bekannt, eine Höhe. 99,8 % der Ziele haben einen eigenen Wegpunkt.
- **Transit und Übergänge** (277 dynamische Ziele): Dungeon-Eingänge, Portale, Aufzüge, Schiffs- und Zeppelinanleger mit ihren Punkten an Bord, die Punkte der Tiefenbahn, die Tauchpunkte an den Ruinen von Blackfathom und am Versunkenen Tempel, die Portale und die Windbrücke der Insel Zephras sowie 140 empfohlene Übergänge zwischen benachbarten Gebieten.
- **Angelplätze** (793 dynamische Ziele in 45 Gebieten): Orte zum Stehen und Angeln, zwei bis vier je Gewässer, am Ufer, auf einem Steg oder im flachen Wasser, mit der Richtung zum Wasser. Gebiete ohne Angelplätze sind die Tiefenbahn, Eisenschmiede, Unterstadt, Ödland, die Verwüsteten Lande und Teufelswald.
- **Höhlen-Zentralpunkte** (39 dynamische Ziele in 16 Gebieten): der Mittelpunkt einer benannten Höhle, Mine oder eines Tunnels; eine Höhle mit mehreren großen Kammern hat einen Punkt je Kammer.
- **Nähte zwischen Gebieten** (3.042 Nähte zwischen 64 Paaren benachbarter Gebiete): kurze begehbare Verbindungsstellen, über die eine Route eine Gebietsgrenze überschreitet, zu Land und durchs Wasser.
- **Fraktionsposten.** In 41 Gebieten sind die Posten und Hauptstädte von Allianz und Horde im Netz markiert, damit ein Routenplaner Spieler aus feindlichen Siedlungen heraushalten kann.

### Gebiete nach Kontinent

**Östliche Königreiche** (26 Gebiete)

| Gebiet | Level | Wegpunkte | Ziele |
| --- | --- | ---: | ---: |
| Alteracgebirge | 30–40 | 25.618 | 2.787 |
| Arathihochland | 30–40 | 21.739 | 3.211 |
| Brennende Steppe | 50–59 | 18.059 | 1.277 |
| Dun Morogh | 1–10 | 35.143 | 3.193 |
| Dämmerwald | 18–30 | 28.973 | 3.179 |
| Eisenschmiede | Stadt | 2.717 | 686 |
| Flusslande | 36–44 | 44.066 | 707 |
| Gebirgspass der Totenwinde | 55–60 | 5.737 | 146 |
| Hinterland | 40–50 | 30.605 | 2.706 |
| Loch Modan | 10–20 | 27.091 | 2.246 |
| Ödland | 35–45 | 12.307 | 1.373 |
| Östliche Pestländer | 54–60 | 50.767 | 2.962 |
| Rotkammgebirge | 15–25 | 18.548 | 2.977 |
| Schlingendorntal | 30–45 | 47.611 | 5.414 |
| Sengende Schlucht | 43–50 | 11.852 | 1.625 |
| Silberwald | 10–20 | 29.228 | 3.246 |
| Sturmwind | Stadt | 9.896 | 1.187 |
| Sumpfland | 20–30 | 36.013 | 3.829 |
| Sümpfe des Elends | 35–45 | 18.437 | 1.772 |
| Tirisfal | 1–10 | 37.191 | 5.053 |
| Unterstadt | Stadt | 4.312 | 822 |
| Verwüstete Lande | 47–55 | 12.503 | 1.399 |
| Vorgebirge von Hillsbrad | 20–30 | 21.955 | 2.578 |
| Wald von Elwynn | 1–10 | 28.075 | 3.929 |
| Westfall | 10–20 | 16.536 | 3.033 |
| Westliche Pestländer | 51–58 | 32.647 | 1.797 |
| **Summe (26)** |  | **627.626** | **63.134** |

**Kalimdor** (23 Gebiete)

| Gebiet | Level | Wegpunkte | Ziele |
| --- | --- | ---: | ---: |
| Azshara | 45–55 | 47.237 | 2.909 |
| Berg Hyjal | 55–60 | 20.128 | 152 |
| Brachland | 10–35 | 79.399 | 6.960 |
| Darnassus | Stadt | 7.057 | 467 |
| Desolace | 30–40 | 33.534 | 2.631 |
| Donnerfels | Stadt | 4.396 | 458 |
| Dunkelküste | 10–20 | 32.452 | 3.030 |
| Durotar | 1–10 | 30.470 | 3.968 |
| Eschental | 19–30 | 84.442 | 4.214 |
| Feralas | 41–60 | 59.332 | 3.004 |
| Krater von Un'Goro | 48–55 | 24.499 | 1.769 |
| Marschen von Dustwallow | 35–45 | 37.248 | 2.124 |
| Mondlichtung | 1–60 | 7.293 | 258 |
| Mulgore | 1–10 | 21.963 | 3.600 |
| Orgrimmar | Stadt | 4.560 | 935 |
| Shen'dralas | nicht bestätigt | 6.855 | 149 |
| Silithus | 55–60 | 26.152 | 2.166 |
| Steinkrallengebirge | 15–25 | 30.628 | 2.332 |
| Tanaris | 40–50 | 41.339 | 3.119 |
| Tausend Nadeln | 25–35 | 22.244 | 2.531 |
| Teldrassil | 1–10 | 26.867 | 2.759 |
| Teufelswald | 47–54 | 29.466 | 1.601 |
| Winterspring | 55–60 | 49.325 | 2.057 |
| **Summe (23)** |  | **726.886** | **53.193** |

**Elementarebene und Transitgebiet**

| Gebiet | Level | Wegpunkte | Ziele |
| --- | --- | ---: | ---: |
| Insel Zephras | 1–12 | 38.340 | 8.369 |
| Tiefenbahn | Transit | 32 | 3 |

Die Levelbereiche sind die empfohlenen Bereiche der Gebiete in WoW Forever und dienen der Orientierung, nicht als Zutrittsgrenze. Die Ziele zählen ohne die Transitziele der dynamischen Kataloge.

## 3. Lücken

Die bekannten Lücken, offen benannt:

- **Nur zu Fuß.** Schiffe, Zeppeline, Skyboote, die Tiefenbahn und Flugrouten sind nicht Teil einer Route. Ein Anleger ist ein Ziel, und jeder Anleger hat ein zweites Ziel, den Punkt an Bord auf dem Deck des Fahrzeugs; ein Spieler wird also zum Anleger und weiter zum Punkt an Bord geführt und besteigt das Fahrzeug selbst. Portale, Aufzüge und Teleports können Teil der Route zu einem Anleger sein. In ein Portal oder einen Auslöser zu laufen, ein Portal auf der Insel Zephras anzuklicken, auf die Windbrücke zu warten und mit einem Aufzug zu fahren zählt als Gehen.
- **Keine Innenräume von Dungeons, Schlachtzügen und Schlachtfeldern.** Es gibt 25 Dungeon-Eingangsziele für 17 Dungeons; das Innere gibt es nicht. Einige Eingänge sind nur ungefähr: Für Zul'Farrak und vier weitere Eingänge steht im Katalog eine ungefähre Position.
- **Die Ruinen von Gilneas sind nicht enthalten.** Das Gebiet hat im Spielclient kein Gelände.
- **Manche Orte sind nicht erreichbar.** Dalaran im Alteracgebirge ist erreichbar, aber drei Personen in der Stadt (Conjurer Weinhaus, Fuzz und Archmage Ansirem Runeweaver) sind nicht erreichbar. Einige Orte im Shatterspear Vale (Dunkelküste) liegen in einem abgeschlossenen Teil des Wassers und sind nicht erreichbar. Nicht erreichbare Ziele stehen nicht in den Katalogen, mit einer Ausnahme: Questziele werden nie entfernt, und einige davon liegen dort, wo es keinen begehbaren Boden gibt.
- **Wasser ist zweidimensional.** Ein Gewässer hat eine Oberfläche; es gibt keine Tauchrouten in überflutete Höhlen, und der Meeresgrund unter tiefem Wasser gehört nicht zum Landnetz. Die einzige Ausnahme ist der Tauchübergang an den Ruinen von Blackfathom an der Dunkelküste, ein Punktepaar, das wie ein Portal funktioniert („Hier tauchen“ / „Hier auftauchen“). Am Versunkenen Tempel in den Sümpfen des Elends ist ein Punkt „Hier tauchen“ nur ein Ziel.
- **Manche Positionen auf der Insel Zephras sind Schätzungen.** Die Portale und die Windbrücke der Insel Zephras haben geschätzte Positionen (als ungefähr markiert); der Spieler klickt die Portale an und wartet an der Windbrücke auf ihr Signal.
- **Manche Ziele sind ungefähr.** 132 der 124.699 Ziele (0,1 %) tragen die Markierung „ungefähr“: Sie haben keinen eigenen Wegpunkt, die Route führt zum nächsten Wegpunkt innerhalb von 30 yd, und der Rest ist eine ungeprüfte Gerade. Das Addon sagt dann „ungefähr“ und nennt die Entfernung.
- **Etagen sind nicht immer eindeutig.** 2.367 Ziele haben keine bekannte Höhe und liegen über mehreren Etagen; die Daten nennen die möglichen Etagenhöhen. Das Demo-Addon fragt den Spieler nur dort, wo es eine Wahl gibt. Der Spielclient meldet in der offenen Welt keine brauchbare Spielerhöhe, deshalb können übereinanderliegende Etagen (Treppen, Türme, mehrstöckige Gebäude) am Routenstart mehrdeutig sein.
- **Kreaturenpositionen sind Spawnpunkte,** und Kreaturen bewegen sich. Kreaturen ohne bekannte Rolle haben die Kategorie `npc_or_mob`. 3.131 von 13.013 Namenseinträgen haben keinen eigenen deutschen Namen und fallen auf den englischen zurück.
- **Keine Gefahrenerkennung.** Ziele und Wegpunkte tragen keine Angaben zu feindlichen Kreaturen oder deren Stufen.
- **Fraktionsposten sind markiert, nicht verboten.** 41 von 51 Gebieten tragen die Markierung, die übrigen 10 Gebiete sind neutral. Die Markierung ist nur Datenmaterial; feindliche Siedlungen zu meiden ist Aufgabe des Nutzers der Daten (das Demo-Addon meidet sie, wenn es geht, und warnt, wenn eine Route hindurchführen muss).

## 4. Kennzahlen

Alle Zahlen sind aus den Dateien im Ordner `Forever` dieses Repositorys gezählt.

| Kennzahl | Wert |
| --- | --- |
| Gebiete mit Navigation | 51 (26 Östliche Königreiche, 23 Kalimdor, 1 Insel Zephras, 1 Tiefenbahn) |
| Wegpunkte | 1.392.884 (14.228 offenes Gelände, 1.331.456 feines Gelände, 47.200 Wasser) |
| Verbindungen | 12.744.868 (8.953.500 in feinem Gelände, 545.344 auf Straßen, 64.698 schwimmend) |
| Richtung der Verbindungen | 99,99 % in beide Richtungen (12.743.228), 1.019 und 621 Einbahnverbindungen |
| Verbindungen je Wegpunkt | 9,15 |
| Anschlusszellen | 900.638 (641.176 offen, 151.142 fein, 108.320 Wasser) |
| Nähte zwischen Gebieten | 3.042 (1.443 durchs Wasser), 64 Gebietspaare |
| Logische Ziele | 124.699 in 13.013 Namenseinträgen |
| – nach Art | 45.649 Monster, 18.539 Kreaturen, 14.612 NPCs, 12.057 Spielobjekte, 19.020 Kräuteradern, 14.614 Erzadern, 56 Briefkästen, 147 Questerkundungsgebiete, 5 Dungeon-Eingänge |
| – nach Rolle (ein Ziel kann mehrere Rollen tragen) | 2.880 Questgeber, 1.356 Händler, 627 Lehrer, 73 Gastwirte, 61 Flugmeister, 44 Stallmeister, 30 Auktionatoren, 43 Bankiers, 84 Geistheiler, 56 Briefkästen |
| – Objekte | 7.121 Truhen, 33.634 Kräuter- und Erzadern, 203 Ambosse, 79 Schmieden, 271 Interaktionsobjekte, 238 Questgegenstände |
| Ziele mit eigenem Wegpunkt | 124.419 von 124.699 (99,8 %), gefunden über ihre Koordinaten (117.884) oder über ihre Knotennummer (6.535); 132 Ziele (0,1 %) tragen die Markierung „ungefähr“ |
| Dynamische Ziele | 277 ohne Angelplätze und Höhlen-Zentralpunkte: 140 Gebietsübergänge und 137 Transit-Einrichtungen |
| – Transit-Einrichtungen | 25 Dungeon-Eingänge, 34 Aufzugsplattformen, 26 Anleger (16 Schiff, 10 Zeppelin) mit 26 Punkten an Bord, 10 Tiefenbahn-Ziele, 11 Portalziele, 2 Windbrücken-Punkte, 3 Tauchpunkte |
| Angelplätze | 793 in 45 Gebieten (785 am Ufer, 8 auf Steg, Kai oder Brücke) |
| Höhlen-Zentralpunkte | 39 in 16 Gebieten |
| Transit-Verbindungen (Aktionen) | 52: 38 Aufzug, 4 Tiefenbahn, 7 Portal, 1 Windbrücke, 1 Tauchen, 1 Auftauchen |
| Größtes Gebiet nach Wegpunkten | Ashenvale: 84.442 Wegpunkte, 723.322 Verbindungen |
| Größte Datei | The Barrens, `navdata.lua`: 7,05 MB (Grenze je Gebietsdatei: 7,5 MB) |
| Meiste Ziele in einem Gebiet | Zephras Isle: 8.369 |
| Kleinstes Gebiet | Deeprun Tram: 32 Wegpunkte |
| Fraktionsmarkierung | 41 Gebiete; 71.172 Wegpunkte in Allianz-Orten, 45.952 in Horde-Orten |
| Abdeckung des begehbaren Bodens | in jedem Gebiet mindestens 95 %; zwischen 97,9 % (Darnassus) und 99,7 % (Mulgore) in den 50 Gebieten mit Messung |
| Erreichbare Zielgruppen | in jedem Gebiet mindestens 95 %; niedrigster Wert 98,8 % (Dunkelküste), 48 Gebiete bei 99 % oder mehr, 35 Gebiete bei 100 % (50 Gebiete mit Messung) |
| Datenumfang | 157 Dateien, 126,5 MB, 572.559 Zeilen Lua |
| – nach Dateiart | `navdata.lua` 117,1 MB, `logical_targets.lua` 7,83 MB, `dyn_targets.lua` 1,26 MB, 4 Indexdateien 0,32 MB |

Eine Zielgruppe sind alle Spawns einer Kreatur oder eines Objekts (zum Beispiel alle Eber eines Gebiets); ein erreichbares Mitglied genügt, damit die Gruppe als erreichbar zählt. Abdeckung und Zielerreichbarkeit sind am ganzen Gebiet gemessen (nicht für die Tiefenbahn); sie beschreiben diese Ausgabe der Daten und sind keine Garantie für jede einzelne Position der Spielwelt.

## 5. Demo-Routen

Die folgenden Routen wurden mit der Routensuche des Demo-Addons gemessen (dieselbe Suche, die das Addon im Spiel verwendet), auf den Daten im Ordner `Forever`. Start und Ziel sind echte Katalogeinträge: Eine Route beginnt an der Position des ersten NPCs und endet an der Position des zweiten Ziels. Es galten die Standardeinstellungen: Komfortstufe 60, feindliche Posten werden gemieden, bei Allianz-Routen ein Allianz-Spieler und bei Horde-Routen ein Horde-Spieler.

| Nr. | Route | Gebiete | Länge (yd) | Luftlinie (yd) | Wegpunkte | Straße | Art / Hinweise |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | Gastwirtin Allison → Newton Burnside (Bankier) | Sturmwind | 90 | 91 | 6 | 0 % | Stadt; 60 % FEIN |
| 2 | Gastwirt Norman → Randolph Montague (Bankier) | Unterstadt | 34 | 39 | 4 | 0 % | Stadt, mehrere Ebenen; 21 % FEIN |
| 3 | Gastwirtin Saelienne → Auktionator Golothas | Darnassus | 374 | 296 | 10 | 91 % | Stadt |
| 4 | Gastwirt Farley → Llane Beshere (Kriegerlehrer) | Wald von Elwynn | 777 | 589 | 22 | 63 % | Gebäude-Innenraum (Abtei) |
| 5 | Gastwirt Farley → Koboldminenarbeiter | Wald von Elwynn | 696 | 288 | 31 | 6 % | Höhle (Mine) |
| 6 | Gastwirtin Heather → Dungeon-Eingang: Die Todesminen | Westfall | 1.363 | 754 | 53 | 23 % | Höhle (Mineneingang); 47 % FEIN |
| 7 | Gastwirt Firebrew → Gastwirt Belm | Eisenschmiede → Dun Morogh | 1.121 | 828 | 32 | 32 % | Stadt ins offene Gelände; 22 % FEIN |
| 8 | Gastwirtin Renee → Gastwirt Norman | Tirisfal → Unterstadt | 939 | 634 | 44 | 48 % | Zonenwechsel, unterirdische Stadt; 1 Aufzug |
| 9 | Gastwirt Keldamyr → Gastwirtin Saelienne | Teldrassil → Darnassus | 1.698 | 1.284 | 48 | 68 % | Zonenwechsel, Stadt |
| 10 | Coriella Calmbreeze (Gastwirtin) → Donaal Downbreeze (Gastwirt) | Insel Zephras | 2.411 | 1.525 | 43 | 76 % | Insel |
| 11 | Gastwirtin Shaussiy → Dungeon-Eingang: Tiefschwarze Grotte | Dunkelküste | 2.547 | 2.171 | 49 | 18 % | Küste, Tauchgang in überflutete Ruinen; 1 Tauchübergang |
| 12 | Gastwirt Grosk → Gastwirt Boorand Plainswind | Durotar → Brachland | 2.703 | 2.174 | 41 | 50 % | offenes Gelände, Zonenwechsel |
| 13 | Gastwirt Norman → Gastwirt Bates | Unterstadt → Tirisfal → Silberwald | 2.843 | 1.806 | 65 | 83 % | 3 Gebiete; 1 Aufzug |
| 14 | Gastwirtin Allison → Gastwirtin Heather | Sturmwind → Wald von Elwynn → Westfall | 2.583 | 1.852 | 46 | 21 % | 3 Gebiete |
| 15 | Gastwirt Hearthstove → Gastwirtin Brianna | Loch Modan → Ödland → Flusslande → Rotkammgebirge | 5.196 | 3.932 | 89 | 42 % | 4 Gebiete |
| 16 | Gastwirtin Gryshka → Gastwirtin Pala | Orgrimmar → Durotar → Brachland → Mulgore → Donnerfels | 8.194 | 5.354 | 113 | 55 % | 5 Gebiete; 1 Aufzug |

So ist die Tabelle zu lesen:

- **Länge** ist die Gehstrecke entlang der angesagten Wegpunkte, vom ersten Wegpunkt bis zur Zielposition. **Luftlinie** ist der waagerechte Abstand zwischen Start und Ziel.
- **Wegpunkte** ist die Zahl der Wegpunkte, die das Addon ansagt, einschließlich des ersten Wegpunkts und des Endpunkts am Ziel. Routen mit einem Aufzug oder einem Tauchübergang werden in zwei Abschnitten angesagt; die Zahl ist die Summe beider Abschnitte.
- **Straße** ist der Anteil der Routenlänge auf Verbindungen, die als Straße markiert sind. Städte und Höhlen enthalten wenige oder keine Straßenverbindungen.
- **FEIN** ist der Anteil der Länge in feinem Gelände (Gebäude, Treppen, Höhlen, enge Durchgänge), wo die Wegpunkte dichter liegen und die Route genauer ist.
- Route 8, 13 und 16 enthalten je einen Aufzug, Route 11 einen Tauchübergang; alle anderen Routen bestehen nur aus Gehen.

## 6. Demo-Addon

Der Ordner `DemoAddon/WowVisionNavigation` enthält ein funktionierendes Referenz-Addon, das zeigt, wie die Daten gelesen und in hörbare Routenführung übersetzt werden können. Es liest nur den Spielzustand und steuert den Charakter nie.

**Voraussetzungen**

- WoW-Forever-Client (Interface 16001).
- Die Navigationsdaten im Ordner `maps` des Addons.
- Optionales Partner-Addon: **WowVision** (zugängliches Zielfenster und Drehen mit der Taste I; ohne WowVision nutzt das Demo-Addon ein eigenes Ausweichfenster und dreht den Charakter mit der Kamera).

**Installation in drei Schritten**

1. Den Addon-Ordner `WowVisionNavigation` aus `DemoAddon` in den Ordner `AddOns` der WoW-Installation kopieren.
2. Die gewünschten Navigationsdaten in den Ordner `maps` des Addons kopieren und dabei den Aufbau beibehalten: `Forever/EasternKingdoms` wird zu `WowVisionNavigation/maps/EasternKingdoms`, ebenso `Kalimdor`, `ZephrasIsle` und `DeeprunTram`. Die `.toc`-Datei listet jede Datei unter `maps` auf.
3. Das Spiel starten und die Zielliste mit `/vn` öffnen.

**Wie es funktioniert, in einfachen Worten**

1. **Ziel wählen.** `/vn` öffnet ein Suchfenster. Man tippt einen Teil eines Namens, einer Kategorie oder eines Gebiets, drückt die Eingabetaste, geht mit den Pfeiltasten durch die Treffer (jede Auswahl steht zusätzlich im Chat, für Screenreader) und startet die Route mit der Eingabetaste. Die Liste zeigt die nächsten Treffer zuerst.
2. **Route berechnen.** Das Addon findet das Wegpunktnetz unter der Spielerposition, bindet das Ziel an das Netz an und sucht den besten Weg, wenn nötig über Gebietsgrenzen hinweg. Danach sagt es, wie viele Wegpunkte die Route hat.
3. **Akustische Führung.** Ein Richtungston zeigt auf den nächsten Wegpunkt: Seine Stereoposition zeigt die Richtung, der Klang ändert sich mit der Entfernung, und er wiederholt sich schneller, je genauer man zum Wegpunkt schaut. Ein Klick markiert, dass man ausgerichtet ist, ein Klack, dass man die Ausrichtung verlassen hat. Kurze Signale melden, dass ein Wegpunkt erreicht, das Ziel erreicht oder die Route neu berechnet wurde. Die Taste I dreht den Charakter ungefähr zum aktuellen Wegpunkt.
4. **Ankunft.** Ein Wegpunkt gilt als erreicht, wenn man innerhalb seines Ankunftsradius steht, seine Torlinie überschritten oder in offenem Gelände die Winkelhalbierende an einer Biegung überschritten hat. Dann wird der nächste Wegpunkt angesagt.

**Ausgewählte Befehle** (deutsche und englische Wörter funktionieren gleichermaßen)

| Befehl | Bedeutung |
| --- | --- |
| `/vn` | öffnet die Zielliste für Routen |
| `/vn direkt` | freie Orientierung zu genau einem Ziel, ohne Route |
| `/vn hier` | setzt einen Startpunkt (der NPC oder Ort, an dem man steht) |
| `/vn status` | zeigt den Stand der Navigation |
| `/vn stop` | beendet die Navigation |
| `/vn neu` | berechnet die Route von der aktuellen Position neu |
| `/vn prev`, `/vn next` | einen Wegpunkt zurück bzw. vor |
| `/vn ebene <Nummer>` | wählt eine Etage, wenn das Ziel mehrdeutig ist |
| `/vn stockwerk [an\|aus]` | höhenbewusste Ankunft: nennt das Stockwerk eines Ziels mit zweiter Ebene und wartet auf die richtige Ebene (Standard aus) |
| `/vn komfort [0-300]` | wie viel länger eine Route sein darf, um auf Straßen zu bleiben (Standard 60) |
| `/vn posten [an\|aus]` | Posten und Hauptstädte der gegnerischen Fraktion meiden (Standard an) |
| `/vn sprache [de\|en\|auto]` | Textsprache; das Addon spricht auf einem deutschen Client Deutsch und sonst Englisch |
| `/vn hilfe` | listet alle Befehle |

Das Addon spricht Deutsch und Englisch. Alle Befehle, Einstellungen und die Interna beschreibt die Seite [Technisches Demo-Addon](Technical-Demo-Addon-de).

## 7. Technische Seiten

- [Technische Kartendaten](Technical-Map-Data-de): Ordneraufbau, Koordinaten, Dateiformate von `index.lua`, `navdata.lua`, `logical_targets.lua` und `dyn_targets.lua`, Gebietsübergänge, Nutzung der Daten im eigenen Addon, Zusicherungen, Versionen und Einschränkungen.
- [Technisches Demo-Addon](Technical-Demo-Addon-de): Dateien, Datenfluss, Routensuche, Führung, Ziele, Transit, Lokalisierung, Töne, Befehle und Einstellungen des Demo-Addons.
