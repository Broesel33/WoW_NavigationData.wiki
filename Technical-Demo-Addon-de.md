[English](Technical-Demo-Addon) | [Deutsch](Technical-Demo-Addon-de)

# Technisches Demo-Addon

Diese Seite beschreibt das Demo-Addon `DemoAddon/WowVisionNavigation`: seine Dateien, den Datenfluss, wie es Routen sucht und führt, wie es Ziele und Transit behandelt, seine Töne, seine Befehle und Einstellungen und seine Grenzen. Alles hier ist dem Code des Addons entnommen. Die Datenformate stehen auf [Technische Kartendaten](Technical-Map-Data-de); einen Überblick gibt die [Startseite](Home-de).

**Inhalt:** [1 Dateien](#1-dateien-und-toc) · [2 Datenfluss](#2-datenfluss) · [3 Gebiete laden](#3-gebiete-laden-und-dekodieren) · [4 Binden und Routensuche](#4-binden-und-routensuche) · [5 Führung](#5-führung) · [6 Ziele](#6-ziele) · [7 Transit](#7-transit) · [8 Lokalisierung](#8-lokalisierung) · [9 Töne](#9-töne) · [10 Befehle](#10-befehle) · [11 Einstellungen](#11-einstellungen-und-gespeicherte-variablen) · [12 Grenzen](#12-grenzen)

## 1. Dateien und .toc

Das Addon liest nur den Spielzustand und steuert den Charakter nie (Bewegung und Interaktion werden vom Addon nie ausgelöst; die einzige Wirkung auf den Charakter ist die optionale Ausrichtung mit der Taste I, die die Kamera dreht und ihre Blickrichtung an den Charakter übergibt).

`WowVisionNavigation.toc` deklariert `## Interface: 50504, 16001` (ein Client ignoriert den Eintrag, der nicht zu ihm passt; die Daten beschreiben WoW Forever, Interface 16001), `## SavedVariables: WowVisionNavigationDB` und eine optionale Abhängigkeit von einem Partner-Addon. Die `.toc` listet die Lua-Dateien in dieser Reihenfolge und danach jede Datendatei unter `maps/` auf (157 Zeilen: die vier Kontinentindizes und die drei Dateien jedes der 51 Gebiete):

| Datei | Zeilen | Aufgabe |
| --- | ---: | --- |
| `Localization.lua` | 1.050 | Alle Spielertexte auf Deutsch und Englisch, Befehlsaliase, gesprochene Namen dynamischer Ziele. |
| `TargetCatalog.lua` | 611 | Die Kataloge der Gebiete des aktiven Kontinents: Prüfung der kompakten logischen Kataloge (`ValidateCatalog`, `ExpandCatalog`) einschließlich der Knotennummern `n` und `navFingerprint`, Umwandlung von Zeilen in eine Tabelle je Ziel bei Bedarf (`Materialize`), Durchsuchen der kompakten Zeilen für die Suche (`Scan`, `Nearest`), Provider. Es lehnt jedes andere Format eines logischen Katalogs ab. |
| `TargetResolver.lua` | 450 | Bindet ein Ziel an seinen festen Knoten oder, ohne einen, an die Anschlusszellen: exakt, ungefähr oder mehrdeutig (Höhenbänder, Etagen). Fragt nach einer Etage nur dort, wo der Spieler eine Wahl hat. |
| `TargetProviders.lua` | 56 | Live-Ziele: die eigene Leiche und Gruppenmitglieder. |
| `TargetSelection.lua` | 112 | Die Wahl eines Ziels: Beschreibungen, Etagenwahl, die Befehle `radius`, `tolerance`, `level`, `corpse`, `group`. |
| `NavNetwork.lua` | 2.041 | Dekodierer, Graph über die Gebiete, Nähte, Anschlusszellen, A*-Suche, Fraktionsvermeidung, der feste Knoten eines Ziels über seine Koordinaten (`TargetNodeAt`). |
| `Guidance.lua` | 226 | Ankunft an einem Wegpunkt, Torlinie, Winkelhalbierende, Höhe entlang einer Verbindung, Höhenhinweis, höhenbewusste Ankunft, lokaler Wiedereintritt. Reine Funktionen auf dem Netz. |
| `WowVisionNavigation.lua` | 4.947 | Die Spielanbindung: Gebietserkennung und -laden, die Live-Führungsschleife, Töne, Behandlung von Blockaden, die Zielfenster, Questnavigation, die `/vn`-Befehle, Ereignisse. |
| `ActionNavigation.lua` | 297 | Gerichtete Transitaktionen (Portale, Aufzüge, Tiefenbahn-Eingänge, Tauchpunkte, Windbrücke): Phasen und Bestätigung; die Ankunft eines Teleports ohne Höhe. |
| `DockNavigation.lua` | 354 | Anleger und ihre Punkte an Bord (das Anlegermodell ohne Wartekreis), Wartepunkte von Aufzugsplattformen. |
| `FishingNavigation.lua` | 125 | Angelplätze: der Wasserpunkt vor dem Standpunkt (nur zur Orientierung), der Ankunftstext und der Richtungston. |
| `TransitActivation.lua` | 52 | Hineingehen-Auslöser: der Punkt, von dem aus hineinzugehen ist, und der Erfassungsradius. |
| `Sounds/` | – | Die Hinweistöne (Abschnitt 9): 2.280 Dateien. |

Der Ordner `DemoAddon/tests/` enthält die Tests des Addons (Lua 5.1 über das Python-Paket lupa, mit Attrappen der Spielschnittstelle, ohne Spiel); `run_all.py` führt sie nacheinander aus (`--fast` lässt den Test mit echten Gebietsdaten aus).

## 2. Datenfluss

```
index.lua  --> Gebietstabelle + Nahttabelle   (beim Anmelden)
navdata.lua --> Rohtabellen WVN7[zoneId]      (beim Anmelden, kompakt gehalten)
                     |
                     |  bei Bedarf dekodieren (Startgebiet, Zielgebiet, über Nähte betretene Gebiete)
                     v
              dekodiertes Gebiet: x y z, Fläche, Radius, Verbindungen mit Längen und Richtungen,
              Extras (Tore, Abzweige, Nähte, Aktionen), Anschlusszellen
                     |
   Spielerposition --+-- Start binden  (Zelle -> Anschluss, Verbindungspunkt -> vorübergehender Wegpunkt)
   Ziel (Katalog)  --+-- Ziel binden   (fester Knoten, sonst Auflöser: exakt / ungefähr / mehrdeutig)
                     |
                     v
              A* über die Vereinigung aller dekodierten Gebiete (Verbindungen, Nähte, erlaubte Aktionen)
                     |
                     v
              Route = Liste von Wegpunkten  --> Steuerziele (Abzweigpunkte zusammengefasst)
                     |
                     v
              Führungsschleife alle 0,25 s: Richtungston, Klick/Klack, Ankunftsregeln,
              Blockadeerkennung, Ansagen
```

## 3. Gebiete laden und dekodieren

**Beim Anmelden** (`ADDON_LOADED`) liest das Addon die Kontinentindizes in eine Gebietstabelle und eine Nahttabelle, sammelt die Weltrechtecke aller UiMap-IDs und richtet seine Einstellungen ein. Alle Datendateien sind bereits im Speicher, weil die `.toc` sie auflistet; die Gebietsdaten bleiben kompakt.

**Das Gebiet des Spielers finden** (`WowVisionNavigationZoneLoader`): Der Lader fragt den Client nach der nativen Karten-ID des Spielers (`UnitPosition`, in Instanzen auch `GetInstanceInfo`) und steigt die übergeordneten Karten der besten Karte des Spielers hinauf (höchstens 16 Schritte), bis er eine UiMap-ID findet, die in den `uiMaps` eines Gebiets steht. Eine Instanz wie die Tiefenbahn wird über ihre native Karten-ID gefunden. Gebiete ohne eigene Gebietskarte werden über die Unterkarte an der Spielerposition aufgelöst. Antwortet die Schnittstelle noch nicht, versucht der Lader es bis zu 12 Mal im Abstand von 0,5 s erneut. Er reagiert auf `PLAYER_ENTERING_WORLD`, `ZONE_CHANGED_NEW_AREA`, `ZONE_CHANGED` und `ZONE_CHANGED_INDOORS`; `PLAYER_DEAD` beendet eine laufende Navigation.

**Einen Kontinent aktivieren.** Betritt der Spieler ein Gebiet eines anderen Kontinents, dekodiert der Lader das Gebiet, bereitet die Zielkataloge aller Gebiete vor dieses Kontinents (geprüft, nicht ausgeklappt) und sagt, dass die Gebietsdaten aktiviert sind. Ein Wechsel zwischen zwei Gebieten desselben Kontinents behält die laufende Route (ein Graph). Nach der Aktivierung dekodiert er im Hintergrund die Gebiete, die eine Naht mit dem aktuellen Gebiet teilen, eines je Bild (`preload = false` in den Einstellungen schaltet das ab). Dekodierte Gebiete bleiben im Speicher.

**Ein Gebiet dekodieren** (`NavNetwork.LoadZone`) macht aus den Rohtabellen die laufenden Summen für x, y und z (geteilt durch 10), die Nachschläge im Codewörterbuch (Bits, Fläche, Ankunftsradius, `noExit`), die Verbindungstabelle aus `lo`, `lt` und `lf` (mit der aus den Koordinaten berechneten Länge jeder Verbindung und der Nachbarschaft in den erlaubten Richtungen), die Extras (halbe Torbreiten, Abzweigpaare, Naht-IDs, Erfassungsdatensätze, Aktionen, Fraktionsbereiche) und die Zelltabellen (Ursprung, Größe, Höhenband, Anschlüsse mit Maske). Es prüft, dass alle Feldlängen zum Kopf passen, und lehnt ein fehlerhaftes Gebiet ab. Für die Nachschläge wird je Zellklasse ein an der Welt ausgerichteter Ortsindex angelegt.

## 4. Binden und Routensuche

**Gebiete zu einem Punkt.** `ZonesForPoint(x, y)` liefert die Gebiete, deren Weltrechtecke den Punkt enthalten, beschränkt auf die native Karte, auf der der Spieler ist. Diese Gebiete werden bei Bedarf dekodiert.

**Eine Zelle finden.** `FindCell(x, y, z, options)` betrachtet, zuerst FINE-Zellen und dann OPEN-Zellen (ein schwimmender Spieler: nur WATER-Zellen), die Zellen, die die Position enthalten und zur Höhe passen (Band der Zelle plus/minus 3 yd). Ist die Höhe bekannt, gewinnt die nächste Bandmitte. Ist sie nicht bekannt, gewinnt eine Zelle, die an einen Wegpunkt der laufenden Route angebunden ist; dann das Band, das der zuletzt bekannten Höhe am nächsten liegt; sonst ist die Position mehrdeutig, außer wenn alle Bänder höchstens 2 yd auseinanderliegen. Ohne Zelle wird die nächste Zelle innerhalb von 3 yd (Start) oder 30 yd (Ziel) genommen.

**Den Anschluss wählen.** `ChooseAttachment` bevorzugt die Anschlüsse, bei denen das Bit des Feldes der Position in der 4 x 4-Feldmaske gesetzt ist (nächster zuerst), dann die der acht Nachbarfelder, dann alle Anschlüsse der Zelle. Ein Verbindungspunkt-Anschluss wird ein virtueller Wegpunkt (IDs ab 10^12), der mit beiden Enden seiner Verbindung verbunden wird, soweit die Richtung der Verbindung es erlaubt. `StartBindings` bietet außerdem die anderen Anschlüsse der Zelle und der Nachbarzellen an, wenn vom ersten aus keine Route gefunden wird. Ein schwimmender Start bindet nur an Wasseranschlüsse und sonst an den nächsten Wasserausstieg innerhalb von 100 yd.

**Die geprüften Anschlüsse vergleichen.** `CertifiedBindings` listet für einen Punkt innerhalb seiner Zelle die Anschlüsse, bei denen das Bit des Feldes des Punktes in der Feldmaske gesetzt ist (zuerst die Wahl der Feldmaske, dann die übrigen nach Abstand). Für einen Punkt außerhalb der Zelle (eine Annäherung) oder ohne einen solchen Anschluss enthält die Liste nur die Wahl. Anschlüsse von Nachbarzellen und Anschlüsse ohne das Bit gehören nie dazu, weil der Weg zu ihnen nicht belegt ist. `Route` nimmt diese Listen als `startPool` und `targetPool` und sucht von allen Startanschlüssen gleichzeitig: Der Weg vom Spieler zum Anschluss ist seine Anfangskosten, der Weg vom Zielanschluss zum Zielpunkt kommt am Ende hinzu. Das billigste Paar gewinnt; bei gleichen Kosten entscheidet die Reihenfolge der Liste. Das Ergebnis nennt das Paar (`startBinding`, `targetBinding`). Die Meidung feindlicher Posten öffnet die Posten aller Kandidaten; die Ansage bezieht sich auf das gewählte Paar.

**Der eigene Knoten eines Ziels.** Ein logisches Ziel wird zuerst an seinen festen Knoten gebunden (`NavNetwork.TargetNodeAt`): den Knoten, dessen x und y innerhalb von 0,05 yd um das Ziel liegen und dessen Höhe passt (innerhalb der Höhentoleranz; ein Wasserknoten enthält alles unter seiner Oberfläche) oder, wo die Zeile `n` trägt und die Navdaten des Gebiets den Fingerabdruck des Katalogs haben, den Knoten `n`. Die Route endet genau auf diesem Knoten. Ohne Knoten werden die nächsten Wegpunkte innerhalb des Suchradius in der Höhe des Ziels versucht (die letzte Gerade ist ungeprüft: „ungefähr“), und nur wenn keiner von ihnen eine Route hat, entscheiden die Anschlusszellen wie in Abschnitt 6 beschrieben.

**Derselbe Link.** Sind Start und Ziel Linkpunkt-Anschlüsse desselben Links, ist die Route das Stück dieses Links zwischen ihnen: zwei Wegpunkte, bei zusammenfallenden Punkten einer. Das gilt, wenn die Richtung des Links das Stück erlaubt und auf dem Link keine Kantenstrafe liegt; sonst läuft die Suche wie gewohnt.

**Die Suche.** `NavNetwork.Route` führt A* über die Vereinigung aller dekodierten Gebiete aus. Nachbargebiete werden dekodiert, wenn die Suche sie über eine Naht oder eine Aktion betritt.

| Kante | Kosten |
| --- | --- |
| Verbindung, in ihrer erlaubten Richtung | `(Länge + HOP_COST) * Faktor`, mit `HOP_COST` = 15 yd (der Wegpunkt, den der Spieler ansteuern muss; Teilverbindungen zu Nahtpunkten, Nähte und Aktionen tragen ihn nicht). Faktor 1 für gewöhnliche Verbindungen, 1,5 für FINE-Verbindungen, `1,5 * (1 + p/100)` für Schwimmverbindungen. |
| Naht, in beide Richtungen | die Kosten des Nahtdatensatzes; Wassernähte mal `(1 + p/100)` |
| Aktion | die Kosten der Aktion, wenn erlaubt: Gehen-Aktionen (Hineingehen-Portale und -Auslöser, angeklickte Portale, die Tauch- und Auftauch-Aktionen, die Windbrücke, Aufzüge) sind erlaubt; ein Fahrzeug zu besteigen nicht (`WalkingAction`). Eine Aktion mit Fraktion wird nur für einen Spieler dieser Fraktion verwendet. |
| Gesperrte Kante | plus 1000 yd auf der Kante zwischen den letzten beiden Wegpunkten, wenn der Spieler mit `/vn new` neu berechnet (siehe Abschnitt 5) |

`p` ist die Komfortstufe (Standard 60, Bereich 0 bis 300, `/vn comfort`). Jede Route wird in zwei Durchläufen gesucht: (a) mit den obigen Kosten und (b) mit dem Straßenfaktor `1 / (1 + p/100)` auf Straßenverbindungen. Durchlauf (b) gewinnt, wenn seine geometrische Länge höchstens das `1 + p/100`-fache der Länge von Durchlauf (a) beträgt; bei `p = 0` gibt es keinen Durchlauf (b). Als Schätzfunktion dient die Luftlinie, solange keine billige Teleportaktion geladen ist. Das Ergebnis enthält den Wegpunktpfad, die Kanten (Verbindungen mit Flaggen, Nähte, Aktionen, Teilverbindungen), die geometrische Länge und den verwendeten Durchlauf.

**Fraktionsvermeidung.** Bei bekannter Spielerfraktion (`UnitFactionGroup`) behandelt die Suche zuerst die in `W.factions` als feindlich markierten Wegpunkte als gesperrt (zusammenhängende feindliche Wegpunkte bilden eine Gruppe). Eine Gruppe, die Start oder Ziel enthält, ist offen. Gibt es ohne feindlichen Wegpunkt keine Route, führt die Route hindurch und das Addon warnt; eine Route scheitert nie an einem Posten. `/vn outposts on|off` schaltet die Vermeidung um.

**Nach der Suche.** `SteeringTargets` entfernt einen BRANCH-Wegpunkt, den die Route nur über beide Hälften seiner geteilten Verbindung durchläuft. Enthält die Route eine Aktion, wird zuerst die Route bis zum Aktionswegpunkt geführt; nachdem die Aktion bestätigt und die Ankunft nachgewiesen ist, geht das Addon vom Ankunftswegpunkt aus weiter. Bei einem Ziel ohne festen Knoten wird der Endpunkt als virtueller Punkt an der genauen Zielposition angehängt; ein Ziel mit festem Knoten, ein Anleger und ein Hineingehen-Auslöser enden auf ihrem Knoten. Die Ansage „Route zu '...' gestartet (N Wegpunkte)“ zählt die Steuerziele einschließlich dieses Endpunkts.

## 5. Führung

Die Führungsschleife läuft alle 0,25 s (`OnUpdate` mit einem Sammler). Sie liest die Spielerposition (die Kartenschnittstelle, über die Weltrechtecke in Weltkoordinaten umgerechnet; in Instanzen die native Position), die Blickrichtung und für das Schwimmen den Schwimmzustand.

**Ankunft** (`Guidance.Reached`). Ein Wegpunkt gilt als erreicht, wenn eine von drei Regeln zutrifft:

1. **Radius:** Der waagerechte Abstand beträgt höchstens den Ankunftsradius des Wegpunkts (aus den Daten; die Einstellung `/vn arrival <Yards>` kann ihn erhöhen, 0 = aus, höchstens 10).
2. **Torlinie:** Bei einem GATE-Wegpunkt mit gespeicherter halber Breite hat die Bewegung des Spielers die Linie durch den Wegpunkt überschritten, die senkrecht zur eintreffenden Verbindung steht und doppelt so lang ist wie die halbe Breite, in Richtung der Verbindung.
3. **Winkelhalbierende:** In OPEN-Gelände hat der Spieler die Winkelhalbierende am Wegpunkt überschritten (Normale `u + v`, mit `u` der eintreffenden und `v` der ausgehenden Richtung; sie entfällt bei einer Kehrtwende) und steht noch in der Anschlusszelle des nächsten Wegpunkts (Feldbit gesetzt).

Der Endpunkt an der Zielposition gilt innerhalb von 1,5 yd als erreicht. Bei einem Hineingehen-Auslöser wird zuerst der Punkt, von dem aus hineinzugehen ist (`activationPreX/Y`, innerhalb von 1,5 yd), angesagt, dann der Erfassungsradius des Auslösers (höchstens 1,5 yd).

**Höhe.** Das Spiel meldet in der offenen Welt keine brauchbare Spielerhöhe, deshalb arbeitet das Addon mit dem waagerechten Abstand und führt einen Routenzustand: Die Höhe entlang der aktuellen Verbindung wird linear zwischen ihren Endpunkten interpoliert, die zuletzt angesteuerten Wegpunkte (Ebene des Routenzustands) entscheiden unter übereinanderliegenden Zellen, und die zuletzt bekannte Höhe wählt ein Band, bevor der Spieler gefragt wird (`/vn level`). Ein Sturz oder eine gemessene Abweichung über 4 yd markiert die Höhe als unsicher. Im Wasser gibt es keine Höhe.

**Höhenhinweis und höhenbewusste Ankunft.** Beim Start einer Route und noch einmal im Ankunftstext vergleicht das Addon die Höhe des Ziels mit der Höhe des letzten Wegpunkts der Route; liegt das Ziel mehr als die Höhentoleranz (Standard 3 yd, `/vn tolerance`) darüber oder darunter, fügt es „Ziel liegt erhöht, etwa N Yards.“ oder „Ziel liegt tiefer, etwa N Yards.“ hinzu (immer an). Die optionale höhenbewusste Ankunft (`/vn stockwerk an|aus`, Standard aus) greift dort, wo eine zweite begehbare Ebene direkt über oder unter dem Ziel liegt (Höhenbänder der Zellen an X/Y des Ziels): Die Ankunft nennt dann das Stockwerk des Ziels (unten, oben, auf einer mittleren Ebene) und zählt nicht, solange die geschätzte Höhe eindeutig auf die andere Ebene zeigt; das Addon sagt das.

**Lokaler Wiedereintritt** (`Guidance.Reenter`). Steht der Spieler in einer Anschlusszelle, deren Anschluss ein späterer Punkt der laufenden Route ist, mit gesetztem Feldbit des Spielers und einem Punkt, der näher ist als der aktuelle Wegpunkt, setzt die Route dort fort (keine Neuberechnung). Der Ton `rerouted` erklingt.

**Behandlung von Blockaden.** Versucht der Spieler zu gehen, bewegt sich aber nicht (weniger als 1 yd in 0,5 s), erklingt ein kurzer Hinweiston des Spiels (höchstens alle 0,5 s). Bewegt sich der Spieler, ohne dem Wegpunkt näherzukommen (weniger als 2 yd Annäherung in 10 s, obwohl mindestens 5 yd gegangen wurden), beginnt dieselbe Behandlung. Nach 1,5 s ununterbrochener Blockade schreibt das Addon einmal je Episode einen Eintrag in `blockageTelemetry` (Position, Kante, Abstand, Blickrichtung, Geschwindigkeit) und versucht in dieser Reihenfolge: den lokalen Wiedereintritt (oben) und, an einer Tür, den Rückfall um einen Wegpunkt (unten). Sonst behält es nur die Telemetrie. Eine neue Route wird nie automatisch berechnet: `/vn new` berechnet von der aktuellen Position neu und legt für den Rest der Route einen Aufschlag von 1000 yd auf die Kante zwischen den letzten beiden Wegpunkten.

**Endanflug an einer Tür.** Innerhalb von 5 yd vor einem GATE-Wegpunkt, wo die Winkelbreite des Durchgangs kleiner ist als die feinste Peilstufe (11,25 Grad), wird der Richtungston durch drei klar getrennte Signale im Abstand von 0,3 s ersetzt: Ziel links, Ziel rechts, du schaust weg (mehr als 75 Grad daneben). Der Klick bleibt das vierte Signal. `/vn finalapproach on|off` schaltet das um (Standard an).

**Rückfall an Türen.** Driftet der Spieler seitlich von der Linie zu einem GATE-Wegpunkt weiter ab als die Ankunftstoleranz des vorigen Wegpunkts, geht das Addon um genau einen Wegpunkt zurück (je Wegpunkt einmal innerhalb von 20 s). `/vn fallback on|off` schaltet das um (Standard an).

## 6. Ziele

**Katalog.** Die logischen Kataloge der Gebiete des aktiven Kontinents werden bei der Aktivierung des Kontinents geprüft und in kompakter Form gehalten. Zeilen werden nur bei Bedarf zu Tabellen. Eine Tabelle hat `id`, `kind`, `entry`, `nameEn`, `nameDe`, `category`, `searchAliases`, `nativeMapId`, `x`, `y`, `z`, `zStatus`, `availability`, `levels`, `radius`, `approx`, `targetNode` (die Nummer `n`) und `navFingerprint`. Die dynamischen Kataloge werden als Zeilen so verwendet, wie sie sind. Ein Ziel darf keine Graphbindungen enthalten (der Katalog lehnt Felder wie `nodeId` ab).

**Suchfenster** (`/vn`). Das Fenster öffnet sich ohne Liste. Tippen ändert nur den Text; die Eingabetaste sucht und sagt den ersten Treffer an; jede weitere Eingabetaste startet die Route zum markierten Treffer; Pfeiltasten, Pos1 und Ende bewegen sich durch die Liste; Escape schließt. Der Suchtext wird mit dem Namen in beiden Sprachen, den Suchbegriffen, den lokalisierten Kategorienamen und dem Gebietsnamen (lokalisiert und englisch) verglichen, sodass „Zephras“ jedes Ziel der Insel Zephras findet. Es kommen höchstens 1.000 Treffer zurück, die nächsten zuerst; schneidet die Grenze die Liste ab, sagt das Addon, wie viele gezeigt wurden. Jede Auswahl wird für Screenreader in den Chat geschrieben. Ist WowVision installiert, läuft dieselbe Suche in einem WowVision-Fenster (`wowVisionNavigationTargets`) mit dessen eigener Navigation und Sprachausgabe.

**Modi des Fensters.** `/vn` startet eine Route, `/vn here` setzt stattdessen einen Startpunkt (nur Ziele innerhalb von 200 yd), `/vn direct` startet eine freie Orientierung zu genau einem Ziel ohne Route.

**Auflöser** (`TargetResolver:Resolve`). Ein Ziel eines Katalogs mit `navFingerprint` wird zuerst an seinen festen Knoten gebunden (Abschnitt 4); nur ein Ziel ohne Knoten fällt in die folgenden Stufen. Ein Ziel wird in bis zu drei Stufen gebunden, und eine Stufe zählt nur, wenn einer ihrer Kandidaten geroutet werden kann: (1) Zellen, die den Punkt enthalten und zur Höhe passen (Toleranz 3 yd); (2) Zellen innerhalb des Radius (30 yd), die zur Höhe passen: ein ungefährer Anschluss; (3) bei bekannter Höhe dasselbe mit doppelter Toleranz. `/vn radius` und `/vn tolerance` ändern die beiden Werte. Kandidaten werden zu Höhenbändern gruppiert (ein Band ist höchstens so hoch wie die Toleranz). Bleiben mehrere Bänder übrig und ist die Höhe unbekannt oder passt zu keinem Band, ist das Ergebnis mehrdeutig, und der Spieler wählt mit `/vn level <Nummer>`; ein Ziel mit einer Liste `l` von Etagenhöhen bietet seine Etagen auf dieselbe Weise an. Die Frage wird nur gestellt, wo der Spieler eine Wahl hat: wenn mindestens zwei der angebotenen Etagen vom Start aus erreichbar sind; bei einer erreichbaren Etage geht die Route ohne Frage dorthin, bei keiner sagt das Addon, dass es von hier keine Route gibt. Eine Wasserzelle passt zu jeder Höhe unterhalb ihrer Oberfläche. Das Ergebnis ist `exact`, `approximate` (mit dem Abstand und, wenn bekannt, dem senkrechten Unterschied), `ambiguous` oder `unroutable` (kein Punkt, kein Weg, falsche Karte). Hat der beste Anschluss keine Route vom Start, werden die anderen Anschlüsse der Zelle versucht. Hat die Zelle mehrere geprüfte Anschlüsse, wählt die Suche mit dem Start zusammen das billigste Paar, und dessen Zielanschluss ist der Endpunkt der Route.

**Provider.** `/vn corpse` macht die Kartenposition der eigenen Leiche zum Ziel (über die Weltrechtecke umgerechnet, Höhe unbekannt). `/vn group <Einheit>` macht ein Gruppenmitglied zum Ziel (`party1` bis `party4`, `raid1` bis `raid40` oder `target`); die Position verfällt nach 30 s, und `/vn new` fragt den Client erneut.

**Angelplätze und Höhlen-Zentralpunkte.** Ein Angelplatz (`FishingNavigation`) ist ein gewöhnliches Ziel auf einem eigenen Knoten. Bei der Ankunft sagt das Addon, wo das Wasser liegt (vorn, links, hinter dir, ...), die Wurfweite und dass die Taste I zum Wasser dreht. Der Wasserpunkt (der Standpunkt plus die Richtung mal die Vorschau-Entfernung) dient nur der Orientierung: nie ein Listeneintrag und nie ein Laufziel. Die Taste I dreht zu ihm, und ein Richtungston erklingt vom Wasser her, bis der Spieler den Platz verlässt (die Scheibe um den Standpunkt, deren Radius der größere von Ankunftsradius und größter Wurfweite ist). Ein Höhlen-Zentralpunkt ist ein gewöhnliches Ziel mit der Kategorie Höhle („Zentralpunkt: <Gebiet>“; suchbar mit „Höhle“ oder „cave“).

**Questgebiete.** `/vn q` führt zum Gebiet der ausgewählten Quest: zuerst das Questgebiet der eigenen Kartendaten des Spiels, als ausdrücklicher Ausweichweg die Questdaten eines optionalen Partner-Addons (ein zusätzliches Argument des Befehls); `/vn qselect <Nummer>` wählt eine Quest, `/vn qprobe` zeichnet eine Diagnosesonde der Quest-Schnittstellen auf. Die Führung geht zum Gebiet, nicht zu einem einzelnen Monster oder Abgabe-NPC.

## 7. Transit

**Aktionen** (`ActionNavigation`). Eine Route, die eine Gehen-Aktion enthält, wird zuerst bis zum Aktionswegpunkt geführt. Dann durchläuft die Aktion Phasen: Annäherung (zum Startpunkt gehen), Warten, dann `activating` (Hineingehen-Aktionen) oder `boarding` (Aufzug), `travelling`, `disembarking` und `complete`. `/vn continue` bestätigt eine Phase; `/vn action` zeigt den Zustand. Das Addon beobachtet die Spielerposition (im Startvolumen, dann im Ankunftsvolumen auf der Zielkarte) und die native Karte; die Aktion wird bei Tod, Neuladen, unerwarteter Karte oder verlorener Position abgebrochen, ebenso nach der Zeitgrenze der Aktion (30 s bei Hineingehen-Aktionen, ein Fahrzeugumlauf bei Fahrten; keine bei der Windbrücke, an der der Spieler so lange auf ihr Signal wartet, wie es dauert). Nur Aktionen mit `conditions.status = "unconditional"` dürfen durchlaufen werden. Ein Tauchübergang nutzt eigene Texte („Hier tauchen“, „Hier auftauchen“), weil der Spieler selbst taucht und auftaucht. Ein angeklicktes Portal (die Portale der Insel Zephras) nutzt eigene Texte: Der Spieler klickt das Portalobjekt an. Nach der Ankunft setzt das Addon die Route vom Ankunftswegpunkt aus fort.

**Teleports ohne Höhe.** Der Client meldet keine brauchbare Spielerhöhe, deshalb wird die Ankunft eines Teleports (ein Auslöser, in den man hineingeht, ein angeklicktes Portal oder jede Aktion, die auf einer anderen nativen Karte endet) in der Ebene erkannt: Der Spieler steht auf der Karte des Ziels im Ankunftsvolumen der Aktion (oder innerhalb des Ankunftsradius des Ausgangswegpunkts) und wurde vorher im Startvolumen gesehen, oder die Karte hat gewechselt. Die Aktion schließt dann von selbst ab, und die Route geht weiter, ohne Bestätigung (`/vn continue`) und ohne Zeitgrenze.

**Anleger** (`DockNavigation`). Ein Schiffs- oder Zeppelinanleger ist ein gewöhnliches Ziel auf einem eigenen Knoten: kein Wartekreis, keine Einstiegsgerade. Die Route dorthin führt zu Fuß (Portale, Aufzüge und Teleports können Teil von ihr sein) und endet genau auf dem Anlegerknoten; die Ankunft ist die normale. Das Addon sagt den Anleger an, nennt das Fahrzeug und führt den Spieler dann mit einer gewöhnlichen Route weiter zum Punkt an Bord („Am Schiff nach ...“, „Am Zeppelin nach ...“), der auf dem Deck des Fahrzeugs liegt und durch eine geprüfte Verbindung mit dem Anleger verbunden ist. Am Punkt an Bord setzt das Addon den Kontext des Anlegers erneut, sodass für den Gegenanleger derselben Route ein passiver Halt gesetzt werden kann; es gibt keine automatische Fahrzeugerkennung und keinen Fahrt-Richtungston am Gegenanleger. Eine Aufzugsplattform (`interactionMode = "manual_wait"`) behält den Wartekreis: Die Route endet an ihrem Wartepunkt, das Addon sagt an, dass der Wartebereich erreicht ist, und nennt das Fahrzeug.

**Hineingehen-Auslöser** (`TransitActivation`). Eingänge von Dungeons, Portale und Tiefenbahn-Eingänge sind Ziele mit `activationMode = "walk_into_trigger"`. Das Addon akzeptiert sie nur dann als bescheinigt, wenn der Erfassungsdatensatz in den Navdaten dem Ziel entspricht (Position auf 0,1 yd und alle aufgeführten Schlüssel). Es sagt den Punkt an, von dem aus hineinzugehen ist, dann den Erfassungsbereich. Die Route zum Auslöser endet auf seinem Knoten am Vorpunkt, und dort beginnt die Aktivierung.

## 8. Lokalisierung

Alle Spielertexte stehen in zwei Tabellen (Englisch und Deutsch) in `Localization.lua`; der Code verweist über Schlüssel auf sie. Die Sprache wird bei jedem Aufruf entschieden: Die gespeicherte Wahl (`/vn lang de|en`) gewinnt; sonst bekommt ein Client, der Deutsch meldet (das Gebietsschema, das Textgebietsschema oder das Spielgebietsschema), Deutsch, jeder andere Client Englisch. Fehlt ein deutscher Text, fällt er auf Englisch zurück. Zielnamen sind Daten (`nameDe`, `nameEn`). Die gesprochenen Namen dynamischer Ziele werden aus `nameKey`, dem Ortsnamen (`nameAreaId` oder `nameMapId`, vom Client nachgeschlagen, `nameParam` als Ausweichwert) und der Vorlage der Sprache gebildet; Kategorien und Knotentypen werden über Schlüssel lokalisiert.

Befehlswörter: Jedes deutsche Wort hat einen englischen Alias, und beide funktionieren auf jedem Client (Abschnitt 10). Die Chatausgabe trägt das Präfix `[WowVision Navigation]`.

## 9. Töne

Das Addon spielt Tondateien aus dem Ordner `Sounds` auf dem Kanal „Master“.

| Ton | Wann |
| --- | --- |
| Richtungston (`beacon6;<Winkel>;<Stufe>.mp3`, Unterordner `nav6`) | fortlaufend zum aktuellen Wegpunkt |
| `click.mp3` / `clack.mp3` (Unterordner `clickclack`) | der Spieler betritt oder verlässt die ausgerichtete Richtung |
| `waypoint_reached.ogg` | ein Wegpunkt wurde erreicht |
| `target_reached.ogg` | das Ziel (oder ein Anleger oder der Punkt an Bord) wurde erreicht |
| Richtungston vom Wasserpunkt | nach der Ankunft an einem Angelplatz, bis der Spieler den Platz verlässt |
| `rerouted.ogg` | die Route wurde geändert (Wiedereintritt, Rückfall, Neuberechnung) |
| ein kurzer Hinweiston des Spiels | der Spieler versucht zu gehen, bewegt sich aber nicht (Hindernis) |

**Der Richtungston.** Der Dateiname trägt Richtung und Entfernung: den Winkel zwischen Blickrichtung und Wegpunkt in Schritten von 5 Grad von -180 bis 180 (73 Werte) und eine Entfernungsstufe von 0 bis 30 (eine Stufe je 6 yd, 30 für 180 yd und mehr); die Stereoposition in der Datei trägt die Richtung. Der Ton wiederholt sich alle 0,3 s, wenn der Spieler zum Wegpunkt schaut, und verlangsamt sich bei 18 Grad Abweichung oder mehr auf 0,7 s. Es gibt 2.263 Richtungston-Dateien und 2 Klick/Klack-Dateien.

**Klick und Klack.** Die ausgerichtete Zone beträgt plus/minus 8 Grad; an einem GATE-Wegpunkt wird sie auf die Winkelbreite des Durchgangs verengt (`atan(halbe Breite / Entfernung)`, aber mindestens 2,5 Grad). Ein Klick erklingt, wenn der Spieler die Zone betritt, ein Klack, wenn er sie verlässt. Bei einer freien Orientierung und am Endpunkt beträgt die Zone beim Betreten plus/minus 6 Grad und beim Verlassen plus/minus 10 Grad.

**Richtungsdateien.** Der Ordner enthält außerdem 12 Richtungsdateien (`dir_front`, `dir_left`, ... mit `_fine`-Varianten); der aktuelle Führungscode spielt sie nicht ab.

## 10. Befehle

`/vn` und `/wowvisionnavigation` sind derselbe Befehl. Deutsche und englische Befehlswörter funktionieren beide; die Tabelle zeigt das englische Wort mit dem deutschen Alias.

| Befehl | Deutsch | Bedeutung |
| --- | --- | --- |
| `/vn` | | öffnet die Zielliste für Routen |
| `/vn help` | `hilfe` | listet die Befehle |
| `/vn direct` | `direkt` | freie Orientierung zu genau einem Ziel (keine Route) |
| `/vn here` | `hier` | setzt einen Startpunkt (der NPC oder Ort, an dem man steht) |
| `/vn status` | | Zustand der Navigation, des Endanflugs, des Rückfalls, der höhenbewussten Ankunft |
| `/vn stop` | `stopp` | beendet die Navigation |
| `/vn prev`, `/vn next` | | einen Wegpunkt zurück bzw. vor |
| `/vn new` | `neu` | berechnet die Route von der aktuellen Position neu |
| `/vn level <n>` | `ebene` | wählt ein Höhenband oder eine Etage, wenn das Ziel mehrdeutig ist |
| `/vn radius <yd>` | | Anschlussradius für Ziele (Standard 30) |
| `/vn tolerance <yd>` | `toleranz` | Höhentoleranz für Ziele (Standard 3) |
| `/vn corpse` | `leiche` | die eigene Leiche ist das Ziel |
| `/vn group [Einheit]` | `gruppe` | ein Gruppenmitglied ist das Ziel (Standard `party1`) |
| `/vn comfort [0-300]` | `komfort` | Komfortstufe in Prozent (Standard 60) |
| `/vn arrival [yd]` | `ankunft` | Mindest-Ankunftsradius an Wegpunkten (0 = aus, höchstens 10) |
| `/vn outposts [on\|off]` | `posten` | Posten und Hauptstädte der gegnerischen Fraktion meiden |
| `/vn lang [de\|en\|auto]` | `sprache` | Textsprache; ohne Wert zeigt der Befehl, was der Client meldet |
| `/vn finalapproach [on\|off]` | `endanflug` | Zwangsführung vor Türen (ohne Wert wird umgeschaltet) |
| `/vn fallback [on\|off]` | `rueckfall` | einen Wegpunkt zurück bei seitlichem Abdriften vor Türen |
| `/vn showauto [on\|off]` | | automatische Wegpunkte („Auto: ...“) in den Listen anzeigen |
| `/vn action` | `aktion` | Zustand der laufenden Transitaktion |
| `/vn continue` | `weiter` | bestätigt die aktuelle Phase einer Transitaktion |
| `/vn floor [on\|off]` | `stockwerk` | höhenbewusste Ankunft: nennt das Stockwerk eines Ziels mit zweiter Ebene und wartet auf die richtige Ebene (Standard aus; ohne Wert wird umgeschaltet) |
| `/vn q` | | führt zum Gebiet der ausgewählten Quest (ein zusätzliches Argument fragt die Questdaten des optionalen Partner-Addons ab) |
| `/vn qselect <n>`, `/vn qprobe` | | wählt eine Quest; zeichnet eine Diagnosesonde auf |
| `/vn log [Text]`, `/vn logshow`, `/vn logclear` | | Diagnoseprotokoll von Position und Zustand |

Die stillgelegten Befehle `/vn autonew` und `/vn fine` geben nur eine Meldung aus, dass sie entfernt wurden: Eine Route wird nie automatisch umgeleitet, und die Peilauflösung ist fest.

**Taste I.** Die Taste I (beim Laden gesetzt, nicht gespeichert) dreht den Charakter ungefähr zum aktuellen Wegpunkt. Ist WowVision installiert, geschieht das Drehen über WowVision; ohne WowVision dreht das Addon die Kamera in kurzen Impulsen und übergibt die Blickrichtung an den Charakter, wobei es kleine Restwinkel in einer geschlossenen Schleife korrigiert. Es wird keine Bewegungs- oder Interaktionsfunktion verwendet.

## 11. Einstellungen und gespeicherte Variablen

Das Addon speichert seine Einstellungen in `WowVisionNavigationDB` (die `.toc` deklariert sie als SavedVariables).

| Schlüssel | Gesetzt durch | Bedeutung |
| --- | --- | --- |
| `language` | `/vn lang` | `"de"` oder `"en"`; fehlt = dem Client folgen |
| `comfort` | `/vn comfort` | Komfortstufe 0 bis 300 |
| `arrivalMin` | `/vn arrival` | Mindest-Ankunftsradius in yd |
| `outposts` | `/vn outposts` | `false` = feindliche Posten nicht meiden |
| `showauto` | `/vn showauto` | automatische Wegpunkte in den Listen anzeigen |
| `finalApproach` | `/vn finalapproach` | `false` = aus |
| `heightAwareArrival` | `/vn floor` | `true` = höhenbewusste Ankunft an (Standard aus) |
| `chokeFallback` | `/vn fallback` | `false` = aus |
| `fineBearing` | – | alter Schalter der Peilauflösung (Standard true) |
| `targetRadius`, `targetTolerance` | `/vn radius`, `/vn tolerance` | Anschlussradius und Höhentoleranz des Auflösers |
| `preload` | – | `false` = Nachbargebiete nicht im Hintergrund dekodieren |
| `log`, `questProbes` | `/vn log`, `/vn qprobe` | Diagnoseeinträge |
| `blockageTelemetry` | automatisch | Position, Kante und Art jeder Blockade |
| `targetNodeNote` | automatisch | ein Vermerk, wenn der Katalog eines Gebiets zu anderen Navdaten gehört (seine Knotennummern werden nicht verwendet; dem Spieler wird nichts gesagt) |
| `lastError` | automatisch | der letzte Fehler eines Befehls oder der Aktualisierungsschleife, damit er ohne visuelles Fehlerfenster gelesen werden kann |

Wegpunkt- und Naht-IDs werden nie gespeichert; eine gespeicherte Route würde bei der nächsten Datenaktualisierung brechen.

## 12. Grenzen

- **Position.** Das Addon liest die Position über die Kartenschnittstelle und rechnet sie mit den Weltrechtecken des Index um (in Gebäuden probiert es alle bekannten Karten des Gebiets). Es nutzt nur den waagerechten Abstand.
- **Höhe.** Es gibt keine Live-Höhe. Etagen werden aus dem Routenzustand, der zuletzt bekannten Höhe oder einer Spielerwahl aufgelöst; ein Start auf übereinanderliegenden Etagen ohne eines davon wird als mehrdeutig gemeldet.
- **Routen sind nur zu Fuß.** Fahrzeuge sind nie Teil einer Route; Anleger und ihre Punkte an Bord sind Ziele. Flugrouten sind nicht modelliert.
- **Türen und enge Durchgänge** sind die schwierigsten Stellen: Klicktoleranz, Endanflug und Rückfall existieren für sie.
- **Feindliche Posten** werden nach bestem Bemühen gemieden; gibt es keinen Weg außen herum, führt die Route hindurch und warnt.
- **Keine Gefahrenerkennung.** Das Addon kennt keine feindlichen Kreaturen oder Stufen.
- **Ziele können ungefähr sein** (die wenigen Ziele ohne eigenen Wegpunkt, 0,1 % der Katalogziele); das Addon sagt es und nennt den Abstand.
- **Speicher.** Dekodierte Gebiete bleiben im Speicher; der Speicherbedarf wächst mit den besuchten Gebieten und ihren Nachbarn, nicht mit dem ganzen Kontinent.
- **Codegrenzen.** Die Hauptdatei steht an der Grenze von 200 gleichzeitig sichtbaren lokalen Variablen des Lua des Spiels; deshalb sind einige Funktionen global.
