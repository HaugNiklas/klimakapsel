# Klimakapsel: Zusammenfassung

Dec 16, 2026 · @Niklas

## Kurzüberblick

Die Klimakapsel (auch Klima-Bubble) ist eine Hülle fürs Bett mit Zeltstäben als Gestänge, die aus einem umgebauten Luftentfeuchter entsteht. Sie ist eine von drei Ideen im Teamprojekt „Leben in Krisenzeiten“ und startet zunächst nur in Einzelbett-Größe.

## Projektrahmen

Das Team entwickelt ein Produkt zum Thema Leben in Zeiten von Krisen (Krieg, Hungersnot, Corona, KI und weitere Krisen der letzten 10 Jahre), am liebsten physisch. Dafür bleiben 6 Wochen ab Mitte November 2026, und das Produkt soll es möglichst noch nicht auf dem Markt geben.

Der Auswahlprozess lief in drei Schritten:

1. Engere Auswahl: Schockanruf-Wächter fürs Festnetz, „Tage-autark“-Vorratsregal, Temperaturmesser/Hitze-Vorwarner für Oma, aufblasbare Klima-Bubble fürs Bett.
2. Das Vorratsregal schied aus. Drei Ideen blieben: Schockanruf-Wächter, Hitze-Vorwarner und die Klima-Bubble als umgebauter Luftentfeuchter.
3. Das Team ging die Ideen am Montagabend auf Discord mit einer Checkliste durch (Prototyp, Bauweise, Kosten, Machbarkeit in 6 Wochen). Die Vorstellung ist am Mittwoch.

## Produktidee und Stand Dezember 2026

Die Klimakapsel startet nur als Einzelbett-Version, eine Variante für zwei Betten oder ein Doppelbett ist erst später vorgesehen.

| Thema | Stand |
| --- | --- |
| Bauweise | Hülle mit Zeltstäben als Gestänge, Technik aus einem umgebauten Luftentfeuchter |
| Größe | Zunächst Einzelbett, später evtl. Doppelbett |
| Zielmarkt | Zunächst Europa |
| Preis | Noch nicht festgelegt |
| Vertrieb | Offen: eigener Onlineshop, Amazon und Marktplätze, Elektro- und Baumärkte, evtl. Matratzenläden |

## Technik (Ideen)

Diese Punkte sind Ideen aus früheren Gesprächen, noch nicht gegen Daten geprüft. Technik und Hülle werden später mit Daten überarbeitet.

- **Kühlgerät:** Ein gebrauchter 10-Liter-Kompressor-Luftentfeuchter, umgebaut. Er ist technisch schon eine Mini-Klimaanlage und leitet die Luft nacheinander über eine kalte Spule (Verdampfer) und eine warme Spule (Kondensator).
- **Umbau:** Trennwand zwischen den Spulen, zweiter Lufteinlass, zweiter Lüfter. So entstehen zwei getrennte Luftwege: kalt per Schlauch in die Hülle, warm per Schlauch zum Fenster.
- **Kreislauf unangetastet:** Kompressor, Leitungen und Kältemittel (R290) werden nicht angefasst.
- **Steuerung:** ESP32 mit Temperatursensoren innen und außen, optional mit CO₂-Sensor.
- **Nachtluft-Modus:** Ist es draußen kühl genug, läuft nur ein Lüfter mit Außenluft und der Kompressor bleibt aus.
- **Frischluft:** Die Hülle ist nie luftdicht, am Kopfende gibt es einen Luftauslass, damit kein CO₂-Stau entsteht.
- **Kondenswasser:** Tank oder Ablaufschlauch für den Prototyp. Als Ausblick: das Wasser auf der warmen Spule verdunsten lassen.
- **Schutz und Lautstärke:** 3 Minuten Pause zwischen Kompressorstarts, Lüfter der Hülle mindestens 20 %, Gerät ans Fußende mit langem Schlauch.
- **Offene Hardware-Fragen:** Wie kommt die Außenluft in die Hülle? Welcher Lüfter bläst sie auf? Ist der Gassensor ein CO₂- oder ein MQ-Sensor? Wie wird der Fensteranschluss gelöst?

## Energie (Ideen)

Alle Zahlen sind Schätzungen aus früheren Gesprächen (Datenblätter vergleichbarer 10-Liter-Entfeuchter), noch nicht gemessen.

| Größe | Wert (Schätzung) |
| --- | --- |
| Stromverbrauch Kompressorbetrieb | ca. 210 bis 250 W, im Schnitt ca. 230 W |
| Stromverbrauch nur Lüfter (Nachtluft-Modus) | ca. 10 bis 30 W |
| Kälteleistung des Entfeuchters | ca. 300 W |
| Wärmelast in der Hülle | ca. 150 bis 250 W (Mensch ca. 75 W, Wände, Frischluft) |
| Gekühltes Volumen | ca. 3 m³ statt ca. 40 m³ für ein ganzes Zimmer |

Rechenbeispiel bei 35 ct/kWh und 8 Stunden pro Nacht (Annahme):

| Betrieb | Verbrauch pro Nacht | Kosten pro Nacht |
| --- | --- | --- |
| Kompressor, 230 W | ca. 1,84 kWh | ca. 0,64 € |
| Nur Lüfter, 20 W | ca. 0,16 kWh | ca. 0,06 € |

Das Sparargument ist der Nachtluft-Modus: Er schaltet selbst auf Außenluft um, sobald es draußen kühl genug ist. Ein normales Klimagerät regelt nach der Raumtemperatur und läuft deshalb länger. Die angenommenen Laufzeiten des Vergleichsgeräts (55, 80 und 100 %) sind Annahmen und bei Nachfragen angreifbar.

## Isolierung

Die Hülle isoliert am besten mit mehreren dünnen Schichten, die Luft einschließen und Wärmestrahlung reflektieren. Status: offen. Die Bauweise mit Zeltstäben steht, die Isolierung ist noch nicht entschieden. Die Schichten unten sind Ideen aus der Konzeptphase (ursprünglich für eine aufblasbare Hülle gedacht) und nicht am Prototyp getestet.

| Schicht (außen nach innen) | Material | Zweck |
| --- | --- | --- |
| Außenhaut | Metallisierte Folie (aluminiumbeschichtetes PET) | Reflektiert die Strahlungswärme der heißen Dachschräge |
| Luftkammer | Doppelwand oder Luftpolsterfolie | Ruhende Luft dämmt; ob und wie das mit Zeltstäben geht, ist offen |
| Dämmlage | Schaumfolie (z. B. XPE, 3 bis 5 mm) oder Vlies | Zusätzliche Dämmung, wenn das Gewicht keine Rolle spielt |
| Innenseite | Glatt und abwischbar | Kondenswasser lässt sich entfernen |

Die typischen Schwachstellen:

- **Einstieg und Reißverschluss:** Hier geht am meisten Kälte verloren. Eine überlappende Klappe ist besser als nur ein Reißverschluss.
- **Übergang zur Matratze:** Einen Schürzenrand unter die Matratze klemmen oder mit Dichtband abdichten, sonst läuft die Kaltluft unten heraus.
- **Kältebrücken:** Schlauchdurchführungen und Nähte mitisolieren.

Die Kapsel darf nicht komplett luftdicht sein. Wer darin schläft, braucht Frischluft und einen kontrollierten Abfluss, sonst steigen CO₂ und Feuchte und die kalte Innenwand beschlägt.

Für den Prototyp genügt ein Test mit zwei Thermometern (innen und außen) über eine Nacht, um zu sehen, welche Schicht wirklich etwas bringt.

## Offene Punkte

- [ ] Preis festlegen
- [ ] Vertriebskanal wählen (Onlineshop, Marktplätze, Elektro- und Baumärkte, Matratzenläden)
- [ ] Isolierung festlegen (offen, Bauweise mit Zeltstäben), danach am Prototyp testen (zwei Thermometer, eine Nacht)
- [ ] Frischluft und Belüftung der Hülle klären
- [ ] Entscheiden, ob und wann eine Doppelbett-Version folgt
