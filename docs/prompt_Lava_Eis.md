Verwendeter Prompt zur Erzeugung der Simulation Lava_Eis.html
=============================================================

```
Ich hätte jetzt gerne eine Variante der Simulation "Mischung_Wasser_Eis.html", und zwar eine von Minecraft inspirierte Variante: Wir starten mit Eiswürfeln vorgegebener Temperatur und Lava, ebenfalls eine vorgegebene Temperatur. Dann die Mischung rechnen, wie gehabt. Die Darstellung soll die Lava zeigen, darauf die Eiswürfel. Kannst Du mir so etwas machen? Bevor Du beginnst, stelle mir alle offenen Fragen. Das Ergebnis bitte gleich wieder ins Repo.
```

Fragen von Claude (gekürzt):

> 1. Zielgruppe: BMS-Klassen oder jüngere Kinder?
> 2. Wasserdampf: bleibt der Dampf im abgeschlossenen System und erwärmt sich weiter (c_Dampf ≈ 2000 J/(kg·K)), oder entweicht er?
> 3. Soll die Lava erstarren können, mit eigener Erstarrungswärme? (Erstarrte Lava als «Obsidian» gezeichnet.)
> 4. Stoffwerte der Lava: aus dem Buch oder Literaturwerte?
> 5. Bereiche: Eis 0–1000 g, −50 bis 0 °C; Lava 0–1000 g, 1000–1200 °C; Startwerte so, dass alles verdampft und die Lava nicht ganz erstarrt.
> 6. Temperaturachse −50 bis 1200 °C linear, mit Checkbox «Zoom −50 bis 150 °C»?
> 7. Darstellung im Pixelstil, angelehnt an Minecraft, ohne Originaltexturen?
> 8. Sonst wie gehabt (Thermometer, Tabelle, Statuszeile, Vorhersage, Regler gesperrt, Leertaste)?
> 9. Name `Lava_Eis.html`, README unter Thermodynamik, Prompt in docs/?

Antworten meinerseits:

```
A 1: Eher für Kinder. Die Frage kam von meinem Sohn. Die Texte dürfen aber schon gehaltvoll sein, also nichts übervereinfachen
B 2: Kannst Du das mit einem geschlossenen Gefäss machen? Dann über einen Toggle als offenes Gefäss, mit der dazugehörigen Veränderung der Physik?
B 3: Ja, gerne. Bitte zeige den Punkt deutlich an, wann die Lava erstarrt ist.
B 4: Nimm Literaturwerte, gib an, woher Du sie genommen hast (z.B. in einem Erklär-Pop-Up)
C 5: Passt
D 6: Passt
E 7: Das ist gut, passt
E 8: Sehr gut, passt
F 9: Du darfst gerne den Minecraft-Bezug kurz erwähnen
```

Umsetzung (Notizen von Claude):

- Stoffwerte Lava: c_flüssig = 1450 J/(kg·K) und L = 500 kJ/kg (Lesher & Spera, Encyclopedia of Volcanoes 2015), c_fest = 1000 J/(kg·K) (gerundet aus Messwerten für Basaltglas, 820–1270 J/(kg·K) zwischen 40 und 1000 °C), Erstarrungstemperatur 1000 °C (USGS Volcano Watch). Quellen mit Links im Erklärfenster.
- Geschlossenes Gefäss: Dampf bleibt drin, Druck vereinfacht konstant (Normaldruck). Offenes Gefäss: Dampf entweicht, Wasser höchstens 100 °C; ist alles verdampft, endet der Wärmefluss.
- Startwerte 1000 g Lava bei 1150 °C, 100 g Eis bei −10 °C, 1000 W: geschlossen T_M = 1000 °C mit 53 % erstarrter Lava (Q = 483 kJ); offen ist nach 303 kJ alles Wasser verdampft.
- Der Punkt «Lava ganz erstarrt» ist im Diagramm mit Marke, senkrechter Linie und Q-Wert markiert, in der Szene erscheint eine Meldung.
