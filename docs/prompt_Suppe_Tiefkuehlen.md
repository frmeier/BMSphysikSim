Verwendeter Prompt zur Erzeugung der Simulation Suppe_Tiefkuehlen.html
=======================================================================

```
Die zweite Simulation dreht sich um ein Beispiel aus dem Buch. Der Text lautet:
> Welche Energie muss ein Tiefkühler einer Suppe von 25°C mit einer Masse von 700g
entziehen, damit diese eine Temperatur von –18°C erreicht? Wir gehen davon aus,
dass die Suppe vor allem aus Wasser besteht.
Ich stelle mir hierzu ein Tupperwaregefäss vor, das mit der Suppe (Menge wieder wählbar, Start: die 700 g aus der Aufabe, Temperatur ebenso) gefüllt ist. Wieder zur Vereinfachung alles homogen gerechnet. In der Grafik sieht man dann wieder den Temperaturverlauf. Bedienung analog zu den bisherigen Simulationen.
```

Claude hat ohne Rückfragen gebaut und folgende Entscheidungen getroffen:

- **x-Achse:** entzogene Wärme Q (wie im Wärme-Temperatur-Diagramm des Buchs), dazu ein Zähler für die Zeit t = Q / P. Ab 20 kJ wird die Achse in kJ beschriftet.
- **Abschnitte:** Unter der Achse erscheinen wie im Buch Klammern für Q₁ (flüssig abkühlen), Q₂ (gefrieren) und Q₃ (Eis abkühlen), im Diagramm die Bereichsnamen «flüssig», «flüssig + fest», «fest».
- **Regler:** Masse 100–1500 g (Start 700 g), Anfangstemperatur 0–100 °C (Start 25 °C), Endtemperatur des Tiefkühlers −30 bis −1 °C (Start −18 °C), Kühlleistung 10–500 W (Start 100 W).
- **Zeitraffer:** «automatisch» (Durchlauf ca. 15 s); bei 100 W dauert das Buchbeispiel real 55,6 min.
- **Tabelle:** Q₁ = m·c_W·(T₀ − 0 °C), Q₂ = m·L_f, Q₃ = m·c_Eis·(0 °C − T_E) mit den bisher entzogenen Werten; das Ergebnis erscheint erst am Ende (oder mit «Vorhersage»), damit die Schüler zuerst selbst rechnen können.
- **Darstellung:** Tupperware-Dose im Tiefkühlfach, Farbe der Suppe nach Temperatur wie in den anderen Simulationen. Beim Gefrieren wächst eine Eisschicht vom Rand nach innen (nur zur Veranschaulichung; gerechnet wird homogen).
- **Stoffwerte:** c_W = 4180 J/(kg·K), c_Eis = 2100 J/(kg·K), L_f = 334 kJ/kg.

Ergebnis für das Buchbeispiel: Q = 73 150 J + 233 800 J + 26 460 J = 333 410 J ≈ 333 kJ.
