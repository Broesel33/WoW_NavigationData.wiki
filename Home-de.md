[English](Home) | [Deutsch](Home-de)

# World of Warcraft – Navigationsdaten

Navigationsdaten für Fußwege in World of Warcraft, gemacht für Addons, die blinde Spielerinnen und Spieler führen.

**Inhalt:** [Überblick](#1-überblick) · [Was wir haben](#2-was-wir-haben) · [Lücken](#3-lücken) · [Kennzahlen](#4-kennzahlen) · [Demo-Routen](#5-demo-routen) · [Demo-Addon](#6-demo-addon) · [Technische Seiten](#7-technische-seiten)

## 1. Überblick

Dieses Repository stellt aktuelle Navigationsdaten für World of Warcraft bereit. Ein Addon, das die Daten liest, kann die Frage „Wie komme ich zu Fuß von hier zum Gastwirt?“ mit einer kurzen Liste von Wegpunkten beantworten. Jeder Wegpunkt ist vom vorigen aus geradeaus zu Fuß erreichbar.

### Was sind Navigationsdaten?

Die Navigationsdaten bestehen aus zwei Ebenen:

- **Physische Ebene** (`navdata.lua`): das Wegpunktnetz eines Gebiets.
- **Logische Ebene** (`logical_targets.lua` und `dyn_targets.lua`): die Orte, zu denen ein Spieler laufen möchte.

Jede Ebene ist eine Sammlung von Koordinaten (X/Y/Z). Ein physischer Wegpunkt steht für einen eindeutigen, besuchbaren Ort in der Welt, und eine Verbindung zwischen zwei Wegpunkten ist eine zugesicherte begehbare Linie. X und Y sind immer gesetzt; Z ist bei allen physischen Wegpunkten gesetzt und bei den logischen Zielen, wo es verfügbar ist.

- Die physische Ebene sichert eine Abdeckung von mindestens 95 % des begehbaren Bodens jedes Gebiets zu: Von mindestens 95 % der Positionen auf begehbarem Gelände gibt es eine Route zum Netz.
- Die logische Ebene enthält alle bekannten Spawns von NPCs, Monstern, Objekten, Kräutern und Erzen im selben Koordinatensystem, sodass ein Addon sie an die physische Ebene anbinden kann.
- Die dynamischen Ziele beschreiben alle bekannten Portale, Schiffs- und Zeppelinanleger, Aufzüge, Dungeon-Eingänge und die Übergänge zwischen benachbarten Gebieten. Dazu enthalten sie Angelplätze: Orte zum Stehen und Angeln an den Gewässern von 45 Gebieten.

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
| Östliche Königreiche | 0 | 26 | 3 | 376.799 | 59.585 |
| Kalimdor | 1 | 23 | 3 | 456.500 | 48.563 |
| Insel Zephras (eigene Karte, Elementarebene) | 2991 | 1 | 0 | 26.569 | 33.633 |
| Tiefenbahn (Transitgebiet) | 369 | 1 | 0 | 965 | 12 |
| **Summe** |  | **51** | **6** | **860.833** | **141.793** |

### Was die Daten enthalten

- **Physisches Wegpunktnetz.** Ein dünnes Netz aus Wegpunkten und geraden Verbindungen (860.833 Wegpunkte, 2.131.928 Verbindungen) sowie ein Raster aus Anschlusszellen, das jede Position eines Gebiets an das Netz bindet. Offenes Gelände, feines Gelände (Gebäude, Treppen, Höhlen, Brücken) und Wasser werden unterschieden.
- **Kataloge der Orte** (141.793 Ziele): NPCs (27.606: Questgeber, Händler, Lehrer, Flugmeister, Gastwirte, Bankiers, Auktionatoren und mehr), Kreaturen (62.367 Monster und 18.390 weitere Kreaturen) sowie Spielobjekte (33.374: Truhen, Kräuter- und Erzadern, Ambosse, Schmieden und mehr) und 56 Briefkästen. Jedes Ziel hat eine Position, einen englischen und einen deutschen Namen und, wo bekannt, eine Höhe.
- **Transit und Übergänge** (235 dynamische Ziele): Dungeon-Eingänge, Portale, Aufzüge, Schiffs- und Zeppelinanleger, die Haltestellen der Tiefenbahn, der Tauchpunkt der Ruinen von Blackfathom und 140 empfohlene Übergänge zwischen benachbarten Gebieten.
- **Angelplätze** (788 dynamische Ziele in 45 Gebieten): Orte zum Stehen und Angeln, zwei bis vier je Gewässer, am Ufer, auf einem Steg oder im flachen Wasser, mit der Richtung zum Wasser. Gebiete ohne Angelplätze sind die Tiefenbahn, Eisenschmiede, Unterstadt, Ödland, die Verwüsteten Lande und Teufelswald.
- **Nähte zwischen Gebieten** (3.318 Nähte zwischen 63 Paaren benachbarter Gebiete): kurze begehbare Verbindungsstellen, über die eine Route eine Gebietsgrenze überschreitet, zu Land und durchs Wasser.
- **Fraktionsposten.** In 41 Gebieten sind die Posten und Hauptstädte von Allianz und Horde im Netz markiert, damit ein Routenplaner Spieler aus feindlichen Siedlungen heraushalten kann.

### Gebiete nach Kontinent

**Östliche Königreiche** (26 Gebiete)

| Gebiet | Level | Wegpunkte | Ziele |
| --- | --- | ---: | ---: |
| Alteracgebirge | 30–40 | 16.700 | 2.176 |
| Arathihochland | 30–40 | 13.292 | 2.931 |
| Brennende Steppe | 50–59 | 10.132 | 1.172 |
| Dun Morogh | 1–10 | 20.405 | 4.362 |
| Dämmerwald | 18–30 | 13.662 | 2.828 |
| Eisenschmiede | Stadt | 1.676 | 752 |
| Flusslande | 36–44 | 28.762 | 485 |
| Gebirgspass der Totenwinde | 55–60 | 4.783 | 147 |
| Hinterland | 40–50 | 19.420 | 2.471 |
| Loch Modan | 10–20 | 21.291 | 1.918 |
| Ödland | 35–45 | 7.280 | 1.329 |
| Östliche Pestländer | 54–60 | 26.987 | 2.545 |
| Rotkammgebirge | 15–25 | 11.011 | 2.436 |
| Schlingendorntal | 30–45 | 29.719 | 5.011 |
| Sengende Schlucht | 43–50 | 6.721 | 1.439 |
| Silberwald | 10–20 | 18.396 | 2.279 |
| Sturmwind | Stadt | 6.477 | 1.107 |
| Sumpfland | 20–30 | 24.905 | 3.955 |
| Sümpfe des Elends | 35–45 | 10.274 | 1.513 |
| Tirisfal | 1–10 | 18.457 | 6.667 |
| Unterstadt | Stadt | 2.957 | 1.011 |
| Verwüstete Lande | 47–55 | 7.513 | 1.341 |
| Vorgebirge von Hillsbrad | 20–30 | 11.775 | 2.207 |
| Wald von Elwynn | 1–10 | 14.378 | 2.960 |
| Westfall | 10–20 | 8.795 | 2.827 |
| Westliche Pestländer | 51–58 | 21.031 | 1.716 |
| **Summe (26)** |  | **376.799** | **59.585** |

**Kalimdor** (23 Gebiete)

| Gebiet | Level | Wegpunkte | Ziele |
| --- | --- | ---: | ---: |
| Azshara | 45–55 | 35.423 | 2.352 |
| Berg Hyjal | 55–60 | 12.042 | 164 |
| Brachland | 10–35 | 47.775 | 6.706 |
| Darnassus | Stadt | 5.070 | 301 |
| Desolace | 30–40 | 20.483 | 2.171 |
| Donnerfels | Stadt | 3.122 | 386 |
| Dunkelküste | 10–20 | 16.851 | 2.820 |
| Durotar | 1–10 | 19.439 | 4.802 |
| Eschental | 19–30 | 53.517 | 3.698 |
| Feralas | 41–60 | 36.850 | 2.630 |
| Krater von Un'Goro | 48–55 | 15.578 | 1.661 |
| Marschen von Dustwallow | 35–45 | 21.491 | 1.808 |
| Mondlichtung | 1–60 | 4.973 | 196 |
| Mulgore | 1–10 | 12.975 | 2.877 |
| Orgrimmar | Stadt | 2.864 | 1.045 |
| Shen'dralas | nicht bestätigt | 3.868 | 90 |
| Silithus | 55–60 | 16.151 | 1.984 |
| Steinkrallengebirge | 15–25 | 17.840 | 1.963 |
| Tanaris | 40–50 | 30.676 | 2.836 |
| Tausend Nadeln | 25–35 | 13.691 | 2.152 |
| Teldrassil | 1–10 | 17.909 | 3.016 |
| Teufelswald | 47–54 | 18.921 | 1.220 |
| Winterspring | 55–60 | 28.991 | 1.685 |
| **Summe (23)** |  | **456.500** | **48.563** |

**Elementarebene und Transitgebiet**

| Gebiet | Level | Wegpunkte | Ziele |
| --- | --- | ---: | ---: |
| Insel Zephras | 1–12 | 26.569 | 33.633 |
| Tiefenbahn | Transit | 965 | 12 |

Die Levelbereiche sind die empfohlenen Bereiche der Gebiete in WoW Forever und dienen der Orientierung, nicht als Zutrittsgrenze. Die Ziele zählen ohne die Transitziele der dynamischen Kataloge.

## 3. Lücken

Die bekannten Lücken, offen benannt:

- **Nur zu Fuß.** Schiffe, Zeppeline, Skyboote, die Tiefenbahn und Flugrouten sind nicht Teil einer Route. Ihre Anleger und Wartepunkte sind Ziele, sodass ein Spieler zum Anleger geführt wird und das Fahrzeug selbst besteigt. In ein Portal oder einen Auslöser zu laufen und mit einem Aufzug zu fahren zählt als Gehen.
- **Keine Innenräume von Dungeons, Schlachtzügen und Schlachtfeldern.** Es gibt 20 Dungeon-Eingangsziele für 15 Dungeons; das Innere gibt es nicht. Einige Eingänge fehlen: Für die Höhlen des Wehklagens, Razorfen Downs und Zul'Farrak gibt es zum Beispiel kein Eingangsziel.
- **Die Ruinen von Gilneas sind nicht enthalten.** Das Gebiet hat im Spielclient kein Gelände.
- **Manche Orte sind nicht erreichbar.** Dalaran im Alteracgebirge ist erreichbar, aber drei Personen in der Stadt (Conjurer Weinhaus, Fuzz und Archmage Ansirem Runeweaver) sind nicht erreichbar. Einige Orte im Shatterspear Vale (Dunkelküste) liegen in einem abgeschlossenen Teil des Wassers und sind nicht erreichbar. Nicht erreichbare Ziele stehen nicht in den Katalogen.
- **Wasser ist zweidimensional.** Ein Gewässer hat eine Oberfläche; es gibt keine Tauchrouten in überflutete Höhlen. Die einzige Ausnahme ist der Tauchübergang an den Ruinen von Blackfathom an der Dunkelküste, ein Punktepaar, das wie ein Portal funktioniert („Hier tauchen“ / „Hier auftauchen“).
- **Manche Ziele sind ungefähr.** 47.880 der 141.793 Ziele (33,8 %) tragen die Markierung „ungefähr“: Ihre Position liegt außerhalb jeder Anschlusszelle und wird an die nächste angebunden. Das Addon sagt dann „ungefähr“ und nennt die Entfernung.
- **Etagen sind nicht immer eindeutig.** 4.776 Ziele haben keine bekannte Höhe und liegen über mehreren Etagen; die Daten nennen die möglichen Etagenhöhen, und der Spieler muss wählen. Der Spielclient meldet in der offenen Welt keine brauchbare Spielerhöhe, deshalb können übereinanderliegende Etagen (Treppen, Türme, mehrstöckige Gebäude) am Routenstart mehrdeutig sein.
- **Kreaturenpositionen sind Spawnpunkte,** und Kreaturen bewegen sich. Kreaturen ohne bekannte Rolle haben die Kategorie `npc_or_mob`. 3.074 von 12.271 Namenseinträgen haben keinen eigenen deutschen Namen und fallen auf den englischen zurück.
- **Keine Gefahrenerkennung.** Ziele und Wegpunkte tragen keine Angaben zu feindlichen Kreaturen oder deren Stufen.
- **Fraktionsposten sind markiert, nicht verboten.** 41 von 51 Gebieten tragen die Markierung, die übrigen 10 Gebiete sind neutral. Die Markierung ist nur Datenmaterial; feindliche Siedlungen zu meiden ist Aufgabe des Nutzers der Daten (das Demo-Addon meidet sie, wenn es geht, und warnt, wenn eine Route hindurchführen muss).

## 4. Kennzahlen

Alle Zahlen sind aus den Dateien im Ordner `Forever` dieses Repositorys gezählt.

| Kennzahl | Wert |
| --- | --- |
| Gebiete mit Navigation | 51 (26 Östliche Königreiche, 23 Kalimdor, 1 Insel Zephras, 1 Tiefenbahn) |
| Wegpunkte | 860.833 (179.932 offenes Gelände, 639.295 feines Gelände, 41.606 Wasser) |
| Verbindungen | 2.131.928 (1.169.211 in feinem Gelände, 202.457 auf Straßen, 54.767 schwimmend) |
| Richtung der Verbindungen | 99,82 % in beide Richtungen (2.128.026), 2.338 und 1.564 Einbahnverbindungen |
| Verbindungen je Wegpunkt | 2,48 |
| Anschlusszellen | 925.375 (672.145 offen, 144.906 fein, 108.324 Wasser) |
| Nähte zwischen Gebieten | 3.318 (1.533 durchs Wasser), 63 Gebietspaare |
| Logische Ziele | 141.793 in 12.271 Namenseinträgen |
| – nach Art | 62.367 Monster, 33.374 Spielobjekte, 27.606 NPCs, 18.390 Kreaturen, 56 Briefkästen |
| – nach Rolle (ein Ziel kann mehrere Rollen tragen) | 3.463 Questgeber, 1.727 Händler, 877 Lehrer, 87 Gastwirte, 61 Flugmeister, 44 Stallmeister, 28 Auktionatoren, 46 Bankiers, 84 Geistheiler, 56 Briefkästen |
| – Objekte | 14.502 Truhen, 13.572 Kräuter- und Erzadern, 203 Ambosse, 79 Schmieden, 252 Interaktionsobjekte, 220 Questgegenstände |
| Dynamische Ziele | 235 ohne Angelplätze: 140 Gebietsübergänge und 95 Transit-Einrichtungen |
| – Transit-Einrichtungen | 20 Dungeon-Eingänge, 34 Aufzugsplattformen, 15 Schiffsanleger, 10 Zeppelinanleger, 8 Tiefenbahn-Ziele, 6 Portale, 2 Tauchpunkte |
| Angelplätze | 788 in 45 Gebieten (779 am Ufer, 9 auf Steg, Kai oder Brücke) |
| Transit-Verbindungen (Aktionen) | 52: 38 Aufzug, 8 Tiefenbahn, 4 Portal, 1 Tauchen, 1 Auftauchen |
| Größtes Gebiet nach Wegpunkten | Ashenvale: 53.517 Wegpunkte, 100.941 Verbindungen |
| Größte Datei | The Barrens, `navdata.lua`: 2,59 MB |
| Meiste Ziele in einem Gebiet | Zephras Isle: 33.633 |
| Kleinstes Gebiet | Deeprun Tram: 965 Wegpunkte |
| Fraktionsmarkierung | 41 Gebiete; 46.251 Wegpunkte in Allianz-Orten, 27.468 in Horde-Orten |
| Abdeckung des begehbaren Bodens | in jedem Gebiet mindestens 95 %; zwischen 95,6 % (Orgrimmar) und 99,4 % (Mulgore) |
| Erreichbare Zielgruppen | in jedem Gebiet mindestens 95 %; niedrigster Wert 95,0 % (Undercity), 23 Gebiete bei 99 % oder mehr, 7 Gebiete bei 100 % |
| Ziele, die am Hauptnetz anliegen | 141.709 von 141.793 (99,94 %); gezählt mit dem Zielauflöser des Demo-Addons: Das Ziel bindet an einen Wegpunkt im zusammenhängenden Hauptteil seines Gebiets an |
| Datenumfang | 157 Dateien, 55,2 MB, 331.796 Zeilen Lua |
| – nach Dateiart | `navdata.lua` 45,0 MB, `logical_targets.lua` 9,3 MB, `dyn_targets.lua` 1,20 MB, 4 Indexdateien |

Eine Zielgruppe sind alle Spawns einer Kreatur oder eines Objekts (zum Beispiel alle Eber eines Gebiets); ein erreichbares Mitglied genügt, damit die Gruppe als erreichbar zählt. Abdeckung und Zielerreichbarkeit sind am ganzen Gebiet gemessen; sie beschreiben diese Ausgabe der Daten und sind keine Garantie für jede einzelne Position der Spielwelt.

## 5. Demo-Routen

Die folgenden Routen wurden mit der Routensuche des Demo-Addons gemessen (dieselbe Suche, die das Addon im Spiel verwendet), auf den Daten im Ordner `Forever`. Start und Ziel sind echte Katalogeinträge: Eine Route beginnt an der Position des ersten NPCs und endet an der Position des zweiten Ziels. Es galten die Standardeinstellungen: Komfortstufe 60, feindliche Posten werden gemieden, bei Allianz-Routen ein Allianz-Spieler und bei Horde-Routen ein Horde-Spieler.

| Nr. | Route | Gebiete | Länge (yd) | Luftlinie (yd) | Wegpunkte | Straße | Art / Hinweise |
| ---: | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | Gastwirtin Allison → Newton Burnside (Bankier) | Sturmwind | 127 | 91 | 13 | 0 % | Stadt; 82 % FEIN |
| 2 | Gastwirt Norman → Randolph Montague (Bankier) | Unterstadt | 172 | 39 | 15 | 0 % | Stadt, mehrere Ebenen; 62 % FEIN |
| 3 | Gastwirtin Saelienne → Auktionator Golothas | Darnassus | 385 | 296 | 12 | 23 % | Stadt |
| 4 | Gastwirt Farley → Llane Beshere (Kriegerlehrer) | Wald von Elwynn | 860 | 589 | 28 | 78 % | Gebäude-Innenraum (Abtei) |
| 5 | Gastwirt Farley → Koboldminenarbeiter | Wald von Elwynn | 827 | 353 | 32 | 50 % | Höhle (Mine) |
| 6 | Gastwirtin Heather → Dungeon-Eingang: Die Todesminen | Westfall | 1.381 | 754 | 67 | 22 % | Höhle (Mineneingang); 51 % FEIN |
| 7 | Gastwirt Firebrew → Gastwirt Belm | Eisenschmiede → Dun Morogh | 1.131 | 828 | 43 | 20 % | Stadt ins offene Gelände |
| 8 | Gastwirtin Renee → Gastwirt Norman | Tirisfal → Unterstadt | 1.126 | 634 | 66 | 46 % | Zonenwechsel, unterirdische Stadt; 1 Aufzug |
| 9 | Gastwirt Keldamyr → Gastwirtin Saelienne | Teldrassil → Darnassus | 1.798 | 1.284 | 51 | 64 % | Zonenwechsel, Stadt |
| 10 | Coriella Calmbreeze (Gastwirtin) → Donaal Downbreeze (Gastwirt) | Insel Zephras | 2.161 | 1.477 | 61 | 29 % | Insel |
| 11 | Gastwirtin Shaussiy → Dungeon-Eingang: Tiefschwarze Grotte | Dunkelküste | 2.714 | 2.171 | 63 | 14 % | Küste, Tauchgang in überflutete Ruinen; 1 Tauchübergang |
| 12 | Gastwirt Grosk → Gastwirt Boorand Plainswind | Durotar → Brachland | 2.758 | 2.174 | 47 | 49 % | offenes Gelände, Zonenwechsel |
| 13 | Gastwirt Norman → Gastwirt Bates | Unterstadt → Tirisfal → Silberwald | 2.828 | 1.806 | 73 | 59 % | 3 Gebiete |
| 14 | Gastwirtin Allison → Gastwirtin Heather | Sturmwind → Wald von Elwynn → Westfall | 2.875 | 1.852 | 53 | 37 % | 3 Gebiete |
| 15 | Gastwirt Hearthstove → Gastwirtin Brianna | Loch Modan → Ödland → Flusslande → Rotkammgebirge | 5.380 | 3.932 | 113 | 43 % | 4 Gebiete |
| 16 | Gastwirtin Gryshka → Gastwirtin Pala | Orgrimmar → Durotar → Brachland → Mulgore → Donnerfels | 8.384 | 5.354 | 124 | 49 % | 5 Gebiete; 1 Aufzug |

So ist die Tabelle zu lesen:

- **Länge** ist die Gehstrecke entlang der angesagten Wegpunkte, vom ersten Wegpunkt bis zur Zielposition. **Luftlinie** ist der waagerechte Abstand zwischen Start und Ziel.
- **Wegpunkte** ist die Zahl der Wegpunkte, die das Addon ansagt, einschließlich des ersten Wegpunkts und des Endpunkts am Ziel. Routen mit einem Aufzug oder einem Tauchübergang werden in zwei Abschnitten angesagt; die Zahl ist die Summe beider Abschnitte.
- **Straße** ist der Anteil der Routenlänge auf Verbindungen, die als Straße markiert sind. Städte und Höhlen enthalten wenige oder keine Straßenverbindungen.
- **FEIN** ist der Anteil der Länge in feinem Gelände (Gebäude, Treppen, Höhlen, enge Durchgänge), wo die Wegpunkte dichter liegen und die Route genauer ist.
- Route 8 und Route 16 enthalten je einen Aufzug, Route 11 einen Tauchübergang; alle anderen Routen bestehen nur aus Gehen.

## 6. Demo-Addon

Der Ordner `DemoAddon/WowVisionNavigation` enthält ein funktionierendes Referenz-Addon, das zeigt, wie die Daten gelesen und in hörbare Routenführung übersetzt werden können. Es liest nur den Spielzustand und steuert den Charakter nie.

**Voraussetzungen**

- WoW-Forever-Client (Interface 16001).
- Die Navigationsdaten im Ordner `maps` des Addons.
- Optionale Partner-Addons: **WowVision** (zugängliches Zielfenster und Drehen mit der Taste I; ohne WowVision nutzt das Demo-Addon ein eigenes Ausweichfenster und dreht den Charakter mit der Kamera) und **Questie** (Questziele für `/vn q`, wenn die Questdaten des Spiels keine liefern).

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
| `/vn komfort [0-300]` | wie viel länger eine Route sein darf, um auf Straßen zu bleiben (Standard 60) |
| `/vn posten [an\|aus]` | Posten und Hauptstädte der gegnerischen Fraktion meiden (Standard an) |
| `/vn sprache [de\|en\|auto]` | Textsprache; das Addon spricht auf einem deutschen Client Deutsch und sonst Englisch |
| `/vn hilfe` | listet alle Befehle |

Das Addon spricht Deutsch und Englisch. Alle Befehle, Einstellungen und die Interna beschreibt die Seite [Technisches Demo-Addon](Technical-Demo-Addon-de).

## 7. Technische Seiten

- [Technische Kartendaten](Technical-Map-Data-de): Ordneraufbau, Koordinaten, Dateiformate von `index.lua`, `navdata.lua`, `logical_targets.lua` und `dyn_targets.lua`, Gebietsübergänge, Nutzung der Daten im eigenen Addon, Zusicherungen, Versionen und Einschränkungen.
- [Technisches Demo-Addon](Technical-Demo-Addon-de): Dateien, Datenfluss, Routensuche, Führung, Ziele, Transit, Lokalisierung, Töne, Befehle und Einstellungen des Demo-Addons.
