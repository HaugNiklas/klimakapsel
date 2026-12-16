# Wärmelast: Wie viel muss die Klimakapsel kühlen?

Stand: 16.12.2026 · Arbeitsstand, wird Schritt für Schritt ergänzt.

Ziel dieser Datei: Schritt für Schritt herausfinden, wie viele Watt das Gerät in der Kapsel abführen muss. Gerechnet wird nur mit Werten, die wir festgelegt oder recherchiert haben. Alles, was noch nicht feststeht, ist als **Platzhalter** markiert.

## 1. Die Wärmequellen

Das Gerät muss so viel Wärme abführen, wie in die Kapsel hineinkommt oder darin entsteht.

| Nr. | Wärmequelle | Was passiert | Status |
| --- | --- | --- | --- |
| 1 | Mensch | Ein schlafender Mensch gibt Wärme ab, teils als Feuchtigkeit (Atem, Schweiß) | offen |
| 2 | Hülle (Wände und Dach) | Warme Zimmerluft drückt Wärme durch die Hülle | begonnen (Abschnitt 7) |
| 3 | Strahlung | Eine heiße Dachschräge strahlt auf die Hülle | offen |
| 4 | Matratze und Boden | Wärme von unten | offen |
| 5 | Frischluft über Überdruck | Luft für CO₂-Austausch muss mitgekühlt werden | begonnen (Abschnitt 5) |
| 6 | Technik in der Kapsel | Lüfter und Undichtigkeiten bringen Wärme mit | offen |

Grundregel für alle Luftrechnungen: **Um 1 m³ Luft um 1 °C abzukühlen, braucht man 0,34 Wh.**

## 2. Warum Frischluft trotz Überdruck?

Ein schlafender Mensch atmet ständig CO₂ und Feuchtigkeit aus. Die Kapsel hat nur etwa 1,3 m³ Luft (siehe Abschnitt 6), deshalb steigt das CO₂ ohne Austausch schnell an.

Überdruck bestimmt die **Richtung** des Luftaustauschs, nicht die **Menge**:

| | Ohne Überdruck | Mit leichtem Überdruck |
| --- | --- | --- |
| Wo kommt Luft rein? | Unkontrolliert (Reißverschluss, Matratzenspalt, Nähte) | Nur über das Gerät |
| Wo geht Luft raus? | Irgendwo | Durch Undichtigkeiten und den Auslass am Kopfende |
| Folge | Warme Zimmerluft schleicht ungekühlt herein | Alles, was hereinkommt, ist schon gekühlt |

Entscheidung: **Leichter Überdruck ist gewollt.** Die zusätzliche Luft für den Überdruck muss aber im Gerät heruntergekühlt werden. Die Wärme fällt dann am Verdampfer an statt in der Kapsel.

## 3. Auslegungsfall: Wie heiß wird es?

### Recherche: draußen nachts

| Wert | Zahl | Sicherheit |
| --- | --- | --- |
| Tropennacht (Definition) | Tiefstwert bleibt über 20 °C | sicher |
| Tropennächte pro Jahr heute | An den meisten Stationen im Schnitt unter 1, in heißen Jahren an warmen Orten über 10 | gut (DWD) |
| Bisheriger Rekord wärmste Nacht | 26,2 °C bis 27,2 °C (2003 und 2019, Pfalz), Quellen widersprechen sich | mittel |
| Neuer Rekord 28.06.2026 | 29,4 °C in Kubschütz (Sachsen), vorläufig | mittel |
| Erwärmung Deutschland | bis 2050 +0,5 bis +2 °C, bis 2100 +2 bis +4 °C | gut (DWD) |
| Tropennächte Ende des Jahrhunderts | Hohe Emissionen: bis zu 30 pro Jahr im Rheintal und in Großstädten. Neuere UBA-Simulation: etwa 5 | unsicher |

Hinweis: Der Tiefstwert wird erst gegen Morgen erreicht. Abends beim Zubettgehen ist es deutlich wärmer. Das sollte mit echten DWD-Stundenwerten geprüft werden.

### Recherche: Zimmer nachts

| Wert | Zahl | Sicherheit |
| --- | --- | --- |
| DWD-Hitzewarnung (Südwesten) | Wird auch bei mindestens 25 °C nachts innen ausgelöst | gut |
| Dachgeschoss gegenüber darunter | bis zu 5 °C wärmer (Stuttgart) | mittel |
| Dachwohnungen im Sommer | 32 bis 34 °C, nachts selten unter 25 °C | schwach (Blog) |
| Wohnungen in der Hitzewelle 2026 | Stuttgart: drei von vier überhitzt, Baden-Württemberg: knapp zwei von drei | mittel (Herstellerdaten) |

### Abgeleitete Auslegungsfälle (Vorschläge, keine Messwerte)

| Fall | Zimmer nachts | Draußen nachts |
| --- | --- | --- |
| 1 Typisch heute | ca. 28 °C | ca. 20 bis 22 °C |
| **2 Extrem heute** | **ca. 30 bis 32 °C** | **ca. 25 bis 27 °C** |
| 3 Zukunft (ca. 2050) | Fall 2 plus 1 bis 2 °C | Fall 2 plus 1 bis 2 °C |

Entscheidung: **Gerechnet wird mit dem Extremfall, obere Grenze: Zimmer 32 °C, draußen 27 °C.**

## 4. Zieltemperatur in der Kapsel

### Recherche: Temperatur und Schlaf

| Quelle | Ergebnis | Belastbarkeit |
| --- | --- | --- |
| Baniassadi u. a. 2023 (50 Menschen ab 65, ca. 11.000 Nächte zu Hause) | Am besten geschlafen bei 20 bis 25 °C. Von 25 auf 30 °C sinkt die Schlafeffizienz um 5 bis 10 % | gut, aber nur ältere Menschen, große Unterschiede zwischen Personen |
| Okamoto-Mizuno und Mizuno 2012 (Übersichtsarbeit) | Ohne Decke liegt der neutrale Punkt bei etwa 29 °C. Feuchte Hitze belastet den Schlaf zusätzlich | gut, gilt aber fast nackt ohne Decke |
| Dieselbe Arbeit, Bettklima | Unter der Decke bei gutem Schlaf etwa 32 bis 34 °C und 40 bis 60 % Luftfeuchte | gut |
| Ratgeber (Barmer, Utopia) | 16 bis 19 °C empfohlen | schwach, allgemeine Empfehlung |

### Entscheidung

25 °C ist die obere Grenze des guten Bereichs und fühlte sich zu warm an. Ein niedrigeres Ziel kostet mehr Leistung, und zwar mehr, als es zuerst aussah: Die Wärme durch die Hülle wächst mit dem Temperaturunterschied (bei 25 °C sind es 7 °C, bei 22 °C 10 °C zum Zimmer). Dazu kommen etwa 50 % mehr Luft durch die Kapsel (mehr Geräusch, mehr Luftzug).

**Auslegung: 22 °C im Extremfall.** Reicht die Leistung später nicht, wird bewusst auf 23 oder 24 °C hochgegangen. Im Normalbetrieb soll die Temperatur einstellbar sein.

## 5. Luftführung: Varianten

Woher saugt das Gerät die Luft für die kalte Seite?

| Variante | Beschreibung |
| --- | --- |
| a1 | Alles aus dem Zimmer |
| a2 | Alles über einen Schlauch von draußen |
| c1 | Mischung: überwiegend Umluft aus der Kapsel plus etwas Zimmerluft |
| c2 | Mischung: überwiegend Umluft aus der Kapsel plus etwas Außenluft (Schlauch, Klappe steuert der ESP32) |

Der Außenschlauch macht den Aufbau komplexer. Beide Wege (mit und ohne Außenschlauch) werden deshalb durchgerechnet.

### Rechnung Extremfall (32 °C Zimmer, 27 °C draußen)

Platzhalter: Kalte Luft aus dem Gerät **16 °C**, Wärme in der Kapsel **150 W**, Frischluft **20 m³/h**.

**Ziel 25 °C:** Jeder Kubikmeter nimmt 0,34 × (25 − 16) = 3,06 Wh mit. Für 150 W braucht man 150 ÷ 3,06 ≈ 49 m³/h.

| Variante | Rechnung | Kühlleistung |
| --- | --- | --- |
| a1 Alles aus dem Zimmer | 49 × 0,34 × (32 − 16) | ca. 267 W |
| c1 Mischung mit Zimmerluft | 29 × 0,34 × 9 + 20 × 0,34 × 16 | ca. 198 W |
| a2 Alles von draußen | 49 × 0,34 × (27 − 16) | ca. 183 W |
| c2 Mischung mit Außenluft | 29 × 0,34 × 9 + 20 × 0,34 × 11 | ca. 164 W |

**Anderes Ziel, 150 W festgehalten (zu günstig gerechnet):**

| Ziel | Luft durch die Kapsel | c1 | c2 |
| --- | --- | --- | --- |
| 25 °C | 49 m³/h | ca. 198 W | ca. 164 W |
| 24 °C | 55 m³/h | ca. 204 W | ca. 170 W |
| 22 °C | 74 m³/h | ca. 218 W | ca. 184 W |

**Mit wachsender Hüllenlast** (Platzhalter: 75 W Mensch, 75 W Hülle bei 7 °C Unterschied): Bei 22 °C kommen durch die Hülle 75 × 10 ÷ 7 ≈ 107 W. Variante c1 liegt dann bei **ca. 250 W**.

### Erkenntnisse

1. Umluft aus der Kapsel lohnt sich immer: ca. 70 W weniger als reine Zimmerluft.
2. Im Extremfall bringt der Außenschlauch nur ca. 34 W, weil es auch draußen wärmer ist als in der Kapsel.
3. Seinen Nutzen hat der Außenschlauch in normalen Hitzenächten (draußen unter Kapseltemperatur, Nachtluft-Modus). Ob sich der Aufwand lohnt, klären wir über den Stromverbrauch einer Saison.
4. Bisher nur „trockene“ Wärme. Feuchtigkeit (Außenluft nachts oft feucht) ist ein eigener Schritt.

## 6. Geometrie der Kapsel

Entscheidungen:
- Matratze 80 × 200 cm
- Tunnelform, Querschnitt als halbes Oval
- Innenhöhe **1 m** (Sitzhöhe)
- Hülle **um die Matratze**, Befestigung mit Gummi wie ein Spannbettlaken

| Größe | Wert |
| --- | --- |
| Bogenlänge (quer über den Tunnel) | ca. 2,30 m |
| Tunnelfläche (2,30 m × 2 m) | ca. 4,60 m² |
| Kopf- und Fußende (je π × 0,4 × 1,0 ÷ 2) | ca. 1,26 m² zusammen |
| **Hüllfläche** | **ca. 5,9 m²** |
| Unten (Matratze) | 1,6 m² |
| **Luftvolumen** | **ca. 1,3 m³** |
| Breite in 60 cm Höhe | ca. 60 cm (reicht für die Schultern beim Sitzen) |

Die Bogenlänge stammt aus einer Näherungsformel für den Ellipsenumfang (Ramanujan), davon die Hälfte. Die seitliche Hülle an der Matratze wird nicht gerechnet, weil sie direkt an der Matratze anliegt.

**Korrektur zur Zusammenfassung:** Dort stand ca. 3 m³ Volumen. Tatsächlich sind es ca. 1,3 m³. Das ist gut für die Kühlung (kleinere Hülle), macht aber die Frischluft wichtiger (CO₂ steigt schneller).

### Hinweise zur Befestigung

1. Die Zeltstäbe ziehen die Hülle nach oben, an den Ecken kann der Gummi hochrutschen. Zusätzlich Gurte mit Klett quer unter der Matratze.
2. Matratzen (Schaum, Federkern) sind luftdurchlässig. Mit Überdruck kann gekühlte Luft durch die Matratze entweichen. Abhilfe: dünnes, luftdichtes Laken auf der Matratze.

## 7. Wärme durch die Hülle (begonnen)

> **Wärme = U-Wert × Fläche × Temperaturunterschied**

Der U-Wert gibt an, wie viele Watt pro m² und pro Grad Unterschied durchkommen. Je kleiner, desto besser.

Grobe Orientierung (5,9 m², 10 °C Unterschied), wird im nächsten Schritt genau gerechnet:

| Hülle | U-Wert (grob) | Wärme durch die Hülle |
| --- | --- | --- |
| Eine Lage Zeltstoff | ca. 4 | ca. 240 W |
| Mit ca. 1 cm Dämmung | ca. 2,5 | ca. 150 W |
| Mit ca. 2 cm Dämmung | ca. 1,3 | ca. 80 W |

**Wichtigste Erkenntnis bisher:** Eine einfache Zeltwand würde allein fast die ganze Leistung des Entfeuchters (Schätzung ca. 300 W) verbrauchen. Die Hülle ist der größte Hebel im Projekt.

## 8. Platzhalter, die noch ersetzt werden müssen

| Platzhalter | Wert | Wie ersetzen? |
| --- | --- | --- |
| Kalte Luft aus dem Gerät | 16 °C | Am Entfeuchter messen |
| Wärme in der Kapsel | 150 W | Abschnitte 1 bis 4 und 6 der Wärmequellen einzeln rechnen |
| Aufteilung Mensch / Hülle | 75 W / 75 W | Mensch recherchieren, Hülle rechnen |
| Frischluft | 20 m³/h | Über CO₂ rechnen |
| Kälteleistung Entfeuchter | ca. 300 W | Datenblatt, Messung, Anteil fürs Entfeuchten abziehen |

## 9. Nächste Fragen

1. Was für eine Matratze (Schaum, Federkern, Latex) und wie hoch?
2. Wie dick darf die Hülle werden? Faltbar wie ein Zelt oder fest auf dem Bett?

## Quellen

- [DWD: Erläuterungen Tropennächte](https://www.dwd.de/DE/leistungen/deutscherklimaatlas/erlaeuterungen/elemente/_functions/faqkarussel/tropennaechte.html)
- [DWD: Kernaussagen Klimaprojektionen](https://www.dwd.de/DE/klimaumwelt/klimawandel/gestern_heute_morgen/klimaprojektionen/_node_kernaussagen.html)
- [DWD: Klima unter der Lupe (Broschüre)](https://www.dwd.de/SharedDocs/broschueren/DE/presse/klima_unter_der_lupe_pdf.pdf?__blob=publicationFile&v=7)
- [DWD: Schlafraubende Sommernächte](https://www.dwd.de/DE/wetter/thema_des_tages/2017/7/18.html)
- [UBA: Neue Klimasimulation](https://www.umweltbundesamt.de/themen/neue-klimasimulation-heutige-extreme-koennten)
- [Springer: Klimawandel und Extremereignisse, Temperatur inklusive Hitzewellen](https://link.springer.com/chapter/10.1007/978-3-662-66696-8_6)
- [Springer: Thermische Belastung bei Hitzewellen, Freiburg](https://link.springer.com/article/10.1007/s00103-020-03181-0)
- [Wikipedia: Folgen der globalen Erwärmung in Deutschland](https://de.wikipedia.org/wiki/Folgen_der_globalen_Erw%C3%A4rmung_in_Deutschland)
- [Bluewin: 29,4 Grad, Rekord für wärmste Nacht](https://www.bluewin.ch/de/news/29-4-grad-gemessen-rekord-fuer-waermste-nacht-in-deutschland-li.3509154)
- [Volksstimme: Rekord für wärmste Nacht eingestellt](https://www.volksstimme.de/panorama/rekord-fur-warmste-nacht-in-deutschland-eingestellt-4273733)
- [Stuttgarter Zeitung: 130.000 Thermometer ausgewertet](https://www.stuttgarter-zeitung.de/lokales/stuttgart/130000-thermometer-ausgewertet-ueberhitzte-wohnung-in-stuttgart-die-regel-79254582.html)
- [Stuttgarter Zeitung: Hitze unterm Dach](https://www.stuttgarter-zeitung.de/lokales/stuttgart/hitze-unterm-dach-werden-dachgeschosswohnungen-im-sommer-unbewohnbar-79307032.html)
- [Medientanz: Dachwohnungen (Blog, schwache Quelle)](https://medientanz.de/dachwohnungen/)
- [Baniassadi u. a. 2023, PubMed](https://pubmed.ncbi.nlm.nih.gov/37474050/), [Volltext PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10529213/)
- [Okamoto-Mizuno und Mizuno 2012, Journal of Physiological Anthropology](https://jphysiolanthropol.biomedcentral.com/articles/10.1186/1880-6805-31-14)
- [Harding, Franks und Wisden 2019, Frontiers in Neuroscience](https://www.frontiersin.org/articles/10.3389/fnins.2019.00336/full)
- [Barmer: Temperatur im Schlafzimmer](https://www.barmer.de/gesundheit-verstehen/leben/schlaf/temperatur-schlafzimmer-1493404)
- [DIN 33402-2 (Körpermaße, kostenpflichtig)](https://webstore.ansi.org/standards/din/din334022020de)
