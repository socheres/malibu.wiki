## Skript für die Bestandsabfrage in Batch in Google Tabellen einbinden
1. die Anleitung auf [UB-Manheim/malibu](https://github.com/UB-Mannheim/malibu/wiki/Batch-Abfragen#einbinden-von-json-in-tabellenprogramme) bis zu Schritt 5 befolgen.
## Formeln in Google Tabellen hinzufügen
1. In der ersten Spalte "A" pro Zelle eine ISBN oder eine bibliographische Angabe mit ISBN eintragen.
2. Falls die ISBNs aus der Spalte "A" extrahiert werden soll, dann in die Zelle "B1" folgende Formel eintragen:
`=CONCATENATE(REGEXEXTRACT(A1; "\b(?:ISBN(?::? ?| ))?((?:97[89])?\d{9}[\dx])\b|\b(?:ISBN(?::? ?| ))?((?:97[89])?[0-9]+[- ][0-9]+[- ][0-9]+[- ][0-9]*[- ]*[xX0-9])\b"))`
- Durch Ziehen oder Doppelklick des Füllzeichens die Formel in Zelle "B1" auf ganze Spalte "B" anwenden. Bewegen Sie dafür den Cursor in die untere rechte Ecke der Zelle "B1" bis sich der Curser in ein Kreuz verwandelt.
3. Falls die ISBN mit dem Unterstützungstool für Fachreferatsarbeit [malibu](https://data.bib.uni-mannheim.de/malibu/isbn/suche.html?isbn=) verlinkt werden soll, dann in die Zelle "C1" folgende Formel eintragen:
`=HYPERLINK(CONCATENATE("http://data.bib.uni-mannheim.de/services/isbn/suche.html?isbn="; B1); B1)`
4. Für den automatischen Bestandsabgleich in die Zelle „D1“ folgende Formel eintragen:
`=ImportJSON("http://data.bib.uni-mannheim.de/malibu/isbn/swb.php?isbn="&B3&"&format=json"; "/bestand"; "noHeaders")`
  * Durch Ziehen oder Doppelklick des Füllzeichens die Formel in Zelle "D1" auf ganze Spalte "D" anwenden.
5. Für den Bestandsabgleich mit dem Tübinger Bestand sind noch folgende Schritte notwendig
+ Spalte "D" auswählen.
+ Klicken Sie auf "Format" > "Bedingte Formatierung" in der Menüleiste
+ "Formatierungsregeln" "Text enthält" auswählen und den Wert `,21` eingeben - Komma vor 21 nicht vergessen! - und auf "FERTIG" kliken.
+ Auf "Weitere Regel hinzufügen" klicken und "Formatierungsregeln" "Text beginnt mit" auswählen und den Wert `21` eingeben und auf "FERTIG" kliken und "Bedingte Formatierung" schließen.

## Beispiel 1. Bestandsabgleich mit dem Tübinger Bestand

https://docs.google.com/spreadsheets/d/1Z7EJo-RxU32EN0nrrn9sXwVxmrLrUyZQ3j8mdiwOluE/edit?usp=sharing

## Beispiel 2. Die Gesamtzahl der in Deutschland vorhandenen Exemplare ermitteln

https://docs.google.com/spreadsheets/d/1DpyAFni44JsbEHrlXATClVQtHwCoL9hWDgcMeaQuzzc/edit?usp=sharing



