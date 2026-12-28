# Ladeplaner

Fahrzeug beladen, Lastverteilung prüfen, Ladung sichern (Niederzurren, Diagonalzurren, Kopfschlinge nach VDI 2700 / DIN EN 12195-1) und im 3D-Fahrtest ansehen.

Prototyp für Schulungszwecke, ohne Gewähr. © 2026 David Bünger

## Quellen der Zurrpunkte

Normwerte sind Mindestwerte. Für ein echtes Fahrzeug gilt immer das Schild an der Ladefläche.

| Fahrzeug | Zurrkraft je Punkt | Quelle |
|---|---|---|
| Pritsche bis 3,5 t | 400 daN | DIN 75410-1, zitiert nach BG ETEM „Ladungssicherung“ (226 DP); Mercedes-Benz Betriebsanleitung Sprinter |
| über 3,5 t bis 7,5 t | 800 daN | DIN EN 12640, zitiert nach 226 DP, Kap. 5.11 |
| über 7,5 t bis 12 t | 1.000 daN | wie oben |
| über 12 t | 2.000 daN | wie oben |
| Kögel, 13 Paar Zurrbügel | 2.500 daN | [Ausstattungsliste Kögel 3-Achs-Sattelanhänger](https://www.es-ge.de/wp-content/uploads/wpallimport/uploads/33503.pdf) |
| Krone Multi Lock, Raster 100 mm | 2.000 daN, max. 8.000 daN je Meter | [Krone](https://www.krone-trailer.com/produkte/ladungssicherung/krone-multi-safe-system), [Betriebsanleitung Profi Liner](https://www.manualslib.de/manual/739042/Krone-Profi-Liner.html?page=141) |
| Schwarzmüller Plateauaufbau, 11 Paar | Zurrkraft nicht genannt, Normwert 1.000 daN | [Schwarzmüller](https://schwarzmueller.com/de/fahrzeuge/aufbau-fahrzeuge/plateauaufbauten/plateauaufbau-mittlere-baureihe/?pdf=1) |
| Kofferaufbau | keine genormten Zurrpunkte | 226 DP, Kap. 5.4 |

Aufbau Code XL: Stirnwand 50 %, Seitenwand 40 %, Rückwand 30 % der Nutzlast ([Schmitz Cargobull, Broschüre Ladungssicherung 2021](https://www.cargobull.com/de/-/media/project/scb-sites/scb-global-site/media-center-de/broschuere_ladungssicherung_de_2021.pdf)). Bedingungen (μ ab 0,3, Luft seitlich höchstens 8 cm, hinten höchstens 15 cm, Prüfung bis 3/4 der Höhe) nach [Zollverwaltung Luxemburg, Ladungssicherung 2025](https://douanes.public.lu/dam-assets/publications/brochures/arrimage-des-charges/ladungssicherung-ausgabe-2025.pdf). Maßgebend ist das Zertifikat des Fahrzeugs.

Mindestabstände nach DIN EN 12640: erster Zurrpunkt höchstens 50 cm von der Stirnwand, danach höchstens 120 cm. Die genaue Lage ist gleichmäßig verteilt angenommen. Leergewichte und Achsmaße sind typische Beispielwerte, keine Herstellerangaben für ein bestimmtes Fahrzeug.
