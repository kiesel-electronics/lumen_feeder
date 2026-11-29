# Migration der FreeCAD Modelle nach SolidCraft

Die `.sc`-Dateien spiegeln die Ordnerstruktur unter `src`. Die Baugruppen verwenden relative Verweise auf die SolidCraft-Einzelteile. Die vorhandene axiale Ausrichtung von `frame-8` ist übernommen. Die weiteren Rahmen sind ebenfalls in ihren lokalen Konstruktionsachsen aufgebaut.

Die nachgebauten Skizzen und Modellierungsfeatures stehen in der SolidCraft-Timeline. Viele Profilkoordinaten sind auf die FreeCAD-Nennmaße fixiert. Einige Taschen und Aufpolsterungen bis zu einer Fläche verwenden die gespeicherte Endtiefe. Die FreeCAD-Tabellenformeln für andere Varianten wurden nur dort übernommen, wo sie im jeweiligen Modell als SolidCraft-Parameter hinterlegt sind. In der Quelle unterdrückte Schritte sind bei der aktiven Geometrie ausgelassen.

## Eingebettete Geometrie in Einzelteilen

- Die vier Stirnräder enthalten die aus FreeCAD übernommenen Evolventenprofile. Achsbohrungen, Lagersitze, Nuten und weitere Bearbeitungen stehen als SolidCraft-Features in der Timeline.
- `peel-worm-gear` enthält das Schneckenprofil und den Schneidkörper der Einlauffase. Die D-Aufnahme und die Durchgangsbohrung sind native Schnitte.
- `drive-motor-bracket` verwendet eingebettete Schneidkörper für die flachen Übergangsrundungen.
- `frame-16` und `frame-24` verwenden einen eingebetteten Schneidkörper für `Chamfer001`.
- `frame-8-ijm` verwendet eingebettete Werkzeuge für `Draft001`, `Fillet022` und `Fillet023`. Der geschlossene Körper weicht im Volumen um rund 2,67 mm³ vom FreeCAD-Körper ab.
- `pick-window-16` verwendet einen eingebetteten Schneidkörper für `Chamfer001`.
- `release-lever-2u` verwendet eingebettete Schneidkörper für `Chamfer001` und `Chamfer002`.
- `hex-shaft-collar` verwendet das Gewindewerkzeug der FreeCAD-Bohrung als eingebetteten Schneidkörper.
- `right-angle-n20` verwendet einen eingebetteten Schneidkörper für eine Rundung. Ein zusätzlicher nativer Schnitt bildet die Wellenlänge des gespeicherten FreeCAD-Körpers ab.
- `n20-motor` und `feeder-compression-spring` liegen in FreeCAD als einzelne fertige Körper vor. Deren Geometrie ist eingebettet.
- `feeder-mobo-ott` hat ein natives Platinenprofil mit Bohrungen und einstellbarer Dicke. Die Bauteilgeometrie und die Kupferflächen sind aus der KiCad-basierten FreeCAD-Quelle eingebettet.

## Besondere Quellenfälle

- `frame-12.FCStd` lag im Arbeitsbaum als Git-LFS-Zeiger vor. Der Nachbau verwendet das aus dem Repo-Remote geladene Objekt mit der im Zeiger angegebenen SHA-256-Prüfsumme.
- Der gespeicherte FreeCAD-Körper von `dt-spring-pick-window` ist ab dem ersten Federarm geometrisch ungültig. Der SolidCraft-Nachbau enthält einen geschlossenen Körper aus den ursprünglichen Profilen mit denselben Außenmaßen. Die Volumen- und Flächenwerte der beiden Körper weichen ab. Die TechDraw-Zeichnung bleibt in der FreeCAD-Datei.
- In `asm-8mm`, `asm-12mm` und `asm-8mm-IJM` ist das detaillierte N20-Motormodell als eingebettetes Netz in der ursprünglichen Einbaulage abgelegt. Die dort in FreeCAD referenzierten Hebelfedern stammen aus dem letzten Git-Stand vor ihrer Entfernung.
- Der Motorhalterdeckel in `asm-16mm` und `asm-24mm` sowie der IJM-spezifische Deckel in `asm-8mm-IJM` stammen aus der Git-Historie. Die Schrauben sind aus den in den Baugruppen gespeicherten Fastener-Körpern übernommen.
- `asm-24mm` enthält `frame-24` und einen gekennzeichneten Platzhalter für den zusätzlichen, nicht auflösbaren Quellverweis auf `FDM/frame-2u.FCStd`.

## Prüfung im Zielordner

Für alle 37 FreeCAD-Dateien gibt es genau eine `.sc`-Datei am entsprechenden relativen Pfad, darunter fünf Baugruppen. SolidCraft hat alle Dateien direkt im Zielordner ohne Featurefehler geladen. Die relativen Baugruppenverweise wurden auf Existenz und übereinstimmende Dateiprüfsummen geprüft.

31 Dateien enthalten eine eingebettete Vorschau. Die Platine und die fünf Baugruppen wurden jeweils mit SolidCraft geöffnet und geprüft. Bei diesen sechs Dateien hat SolidCraft keine separate Vorschau in die Datei geschrieben.
