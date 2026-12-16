Verwendeter Prompt zur Erzeugung der Simulation Dampf_Einleiten.html
=====================================================================

```
Gerne hätte ich jetzt noch zwei weitere Wärmetransfersimulationen. Zuerst mal die folgende: In Restaurants werden manchmal Heissgetränke durch Einleiten von Dampf zubereitet. Beispielsweise kann so Milch erhitzt werden. Dazu gerne eine Simulation. Ich stelle sie mir wie folgt vor:

* Auf der linken Seite ein Gefäss mit kalter Flüssigkeit. Mit den Reglern kann man wiederum die Menge und die Temperatur einstellen, wie bei der bisherigen. Zudem erlaube in einem editierbaren Feld die spezifische Wärmekapazität zu ändern (kein Regler), Vorseinstellung Wasser 4182 J/(kg*K).
* Dann führt ein Rohr senkrecht in das Gefass und aus ihm tritt bei Start der Simulation Wasserdampf von exakt 100°C aus. Die Rate kann eingestellt werden.
* Die Grafik rechts zeigt den Temeraturverlauf: Die Temperatur der Flüssigkeit steigt an, die Temperatur des Wsserdampfs bleibt natürlich konstant 100°C.
* Die Menge an kondensiertem Wasser wird auch angezeigt. Entweder als zweite y-Achse, oder in einer zweiten Grafik darunter. Der Massstab der x-Achse müsste derselbe sein wie bei der obigen. Unterbreite mir einen Vorschlag was besser zu realisieren ist (Optik, Platz)
* Im Bild links verändert sich die Farbe der Flüssigkeit wieder analog wie bei der bereits vorhandenen Simulation.
* Falls mit vertretbarem Aufwand möglich: Während Wasserdamps einströmt, steigen Gasblasen auf und werden dabei immer kleiner, um die Zehrung durch Kondensation anzuzeigen. Je wärmer die Flüssigkeit geworden ist, desto höher steigen die Blasen. Erst wenn die Flüssigkeit kurz vor 100°C ist, steigen die Blasen bis ganz an die Oberfläche

Bevor Du loslegst gib mir einen Plan, wie Du das machen willst. Stelle Fragen, falls etwas unklar ist oder Du etwas entscheiden musst. Erzeuge wieder ein in sich geschlossenes HTML. Erzeuge einen PR in https://github.com/frmeier/BMSphysikSim. Trage auch gleich im README.md einen Link zu einer direkt im Browser lauffähigen Version.
```

Antwort von Claude mit Plan und Fragen:

> **Physik (Modell)**
>
> - Der ganze Dampf kondensiert sofort und vollständig in der Flüssigkeit, solange sie unter 100 °C ist.
> - Pro Sekunde erhält die Flüssigkeit die Kondensationswärme ṁ·L_v und zusätzlich die Wärme, die das Kondensat beim Abkühlen von 100 °C auf die Mischtemperatur abgibt: ṁ·c_W·(100 °C − T).
> - Das Kondensat mischt sich sofort, die Temperatur ist überall gleich. Wärmeverluste und Gefäss werden vernachlässigt.
> - Die Wärmekapazität der Mischung ist m·c + m_K·c_W. Die Flüssigkeit hat das frei wählbare c, das Kondensat ist Wasser.
>
> **Darstellung links (wie bei der Mischungssimulation)**
>
> - Ein Gefäss mit einem senkrechten Rohr von oben, die Öffnung kurz über dem Boden.
> - Die Farbe der Flüssigkeit hängt von der Temperatur ab, wieder mit derselben Farbskala.
> - Der Füllstand steigt sichtbar mit dem Kondensat.
> - Ein Thermometer und eine kleine Tabelle zeigen T, m_Flüssigkeit, m_Kondensat und die Gesamtmasse.
>
> **Blasen:** Die Blasen entstehen an der Rohröffnung, steigen auf und schrumpfen dabei bis auf null. Wie hoch sie kommen, hängt von der Unterkühlung 100 °C − T ab. Erst knapp vor 100 °C kommen sie bis an die Oberfläche. Wie viele Blasen entstehen, richtet sich nach der Dampfrate.
>
> **Diagramme:** Zwei Diagramme übereinander mit gemeinsamer x-Achse: oben das grössere Temperaturdiagramm (Flüssigkeit steigend, Dampf als horizontale Linie bei 100 °C), unten das kleinere Diagramm für die Masse des Kondensats. Gegenüber einer zweiten y-Achse spricht dafür: Zwei Skalen in einem Bild verwechseln Schüler leicht, gestapelt bleibt es auch auf dem Tablet hochkant lesbar.
>
> **Bedienung:** Start, Pause, Zurücksetzen, Leertaste und Zeitraffer wie bei der Mischungssimulation. Während eines Laufs sind die Regler gesperrt.
>
> **Fragen**
>
> 1. x-Achse: Zeit t in Sekunden oder zugeführte Wärme Q in J?
> 2. Bereiche: Flüssigkeit 50 bis 500 g bei 0 bis 90 °C, Dampfrate 0,1 bis 3 g/s?
> 3. Bei 100 °C automatisch stoppen oder weiterlaufen lassen?
> 4. Zieltemperatur (optional), z. B. 65 °C für Milch?
> 5. Stoffwerte: L_v = 2257 kJ/kg? Auswahl für c (Wasser / Milch)? Mischungssimulation auf 4182 angleichen?
> 6. Energie-Aufschlüsselung: Kondensationswärme und Abkühlung des Kondensats getrennt anzeigen?
> 7. Gefäss ideal, ohne Wasserwert?
> 8. Dateiname `Dampf_Einleiten.html`, Prompt in `docs/` festhalten?

Antworten meinerseits:

```
1. Ja, die Zeit ist hier die bessere Wahl
2. Ja, das passt. Prüfe kurz wie lange das dauert, damit wir in einem sinnvollen Bereich sind.
3. Ja, gerne stoppen. Wir können eine Fortsetzen-Option vorsehen. Dann sieht man, dass bei der Flüssigkeit nichts mehr passiert und der Dampf ungenutzt entweicht
4. Gute Idee. Das wäre vielleicht eine Alternative zu meinem Vorschlag bei 3: Zieltemperatur vorgegeben 100°C oder tiefer. Option: nicht stoppen. Damit wäre 3 abgedeckt.
5. Werte sind ok. Die 4182 J/(kg*K) sind die im Buch. Aber das ist eh zu genau, denn c ist ja während des Versuchs eigentlich auch nicht konstant. Nimm also die 4180 die wir bereits haben. Lieber einheitlich bleiben.
6. Oh ja, sehr gut
7. Einfach halten. Hier spielt der Wasserwert eine kleinere Rolle, da die Kondensationswärme so hoch ist. Das können wir also getrost weglassen
8. Name: gut. Den Prompt kannst Du gerne auch gleich festhalten.
```

Umsetzung (Notizen von Claude):

- Die Lösung ist analytisch: Mit m_K = ṁ·t gilt T(t) = (m·c·T₀ + ṁ·t·(L_v + c_W·100 °C)) / (m·c + m_K·c_W). Die Zeit bis 100 °C ist t₁₀₀ = m·c·(100 °C − T₀) / (ṁ·L_v).
- Laufzeiten: Bei 200 g, 5 °C und 1 g/s dauert es 35 s bis 100 °C (in Echtzeit gut zu zeigen). Im Extremfall (500 g, 0 °C, 0,1 g/s) sind es 926 s, bei 50 g, 90 °C und 3 g/s nur 0,3 s. Der Zeitraffer «automatisch» wählt deshalb den Faktor so, dass ein Durchlauf etwa 15 s dauert.
- Nach dem Stopp bei der Zieltemperatur führt «Weiter» bis 100 °C, ein weiteres «Weiter» lässt den Dampf ungenutzt entweichen.
