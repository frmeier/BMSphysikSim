Verwendeter Prompt zur Erzeugung der Simulation Tennis_Aufschlag.html
=====================================================================

```
Im Buch habe ich die folgende Aufgabe, zu der ich auch gerne eine animierte Visualisierung hätte:
> Eine Spielerin schlägt den Ball horizontal auf einer Höhe von 2.20m auf und will ihn
> regelkonform ins Feld der Gegnerin spielen, am besten genau auf die Servicelinie. In
> der Platzmitte ist die Netzhöhe 91.5cm ab Boden, an den Seiten 106cm. Weitere Abmessungen des Tennisplatzes sind in Abb. 8.9 angegeben.
> a) Wie gross darf die Geschwindigkeit v_0 beim Aufschlag maximal sein?
> b) Wie hoch fliegt der Ball über das Netz?
> c) In welchem Winkel trifft der Ball am Boden auf?
> d) Welche absolute Geschwindigkeit besitzt der Ball unmittelbar vor dem Aufprall am Boden?
Dazu habe ich folgende Wünsche:

* Die Darstellung an der Skizze orientieren, dazu aber ein tennispielendes Strichmännchen zeichnen.
* Auf Knopfdruck kann der Ball gestartet werden, d.h. das Strichmännchen führt den Aufschlag durch, der Ball fliegt und hinterlässt eine Spur
* Da das zur Visualisierung einer Übung dient wird als Startwert für v_0 eine Geschwindigkeit von 0 m/s vorgegeben, so dass auf Knopfdruck erst einmal nur der Ball senkrecht runterfällt.
* Man soll mit einem selber berechneten Wert starten. Gerne ein editierbares Feld.
* Sobald ein Wert >0 m/s ein getragen ist, darf auch ein Regler erscheinen, mit dem man dann Szenarien durchspielen kann
* Weiterführend kann dann die Höhe des Aufschlags geändert werden.

Bitte auch wieder erst einen Vorschlag mit allfälligen Fragen unterbreiten.
```

Dazu kam die Abb. 8.9 aus dem Lehrbuch (Seitenansicht des Platzes mit Flugbahn, in z-Richtung um den Faktor 3 überhöht, Masse 2,2 m, 0,915 m, 6,40 m und 23,77 m). Die Abbildung ist urheberrechtlich geschützt und deshalb nicht im Repository.

Claude hat zuerst einen Vorschlag gemacht und dabei die Lösungen mit g = 9,81 m/s² nachgerechnet: v₀,max ≈ 27,3 m/s, Höhe beim Netz 1,27 m (≈ 0,36 m über der Netzkante), Auftreffwinkel ≈ −13,5°, |v| ≈ 28,1 m/s. Sie stimmen mit dem Buch überein. Rückfragen und Antworten:

- **Überhöhung ×3 wie im Buch?** Ja, unbedingt.
- **Resultate b) bis d) anzeigen?** Die korrekten Werte sollen erst sichtbar werden, wenn man sie selbst eingegeben hat.
- **Nach dem Aufprall?** Absprung andeuten, der Ball fliegt aus dem Bild und verschwindet. Die Spur folgt, aber ohne Stroboskop-Punkte.
- **Dateiname `Tennis_Aufschlag.html` im Abschnitt Kinematik?** Ja.
- **Nachtrag zum Winkel:** Den negativen Winkel angeben (Einheitskreis, im Gegenuhrzeigersinn ab der positiven x-Achse). Ein positives Ergebnis akzeptieren, aber auf die Vorzeichenkonvention hinweisen.

Umgesetzt wurde:

- **Szene:** Seitenansicht mit Grundlinie, Netz (0,915 m, Platzmitte), Servicelinie und gegnerischer Grundlinie sowie den Massen 6,40 m und 23,77 m. In z-Richtung dreifach überhöht, per Checkbox massstäblich. Die Bemassung h₀ passt sich an.
- **Spielerin:** Strichmännchen mit Schläger. Beim Aufschlag wirft es den Ball hoch, holt aus und trifft ihn im höchsten Punkt auf der Höhe h₀. Bei h₀ = 2,20 m steht es, bei grösserem h₀ springt es, bei kleinerem geht es in die Knie.
- **Bedienung:** Eingabefeld v₀ (Startwert 0, Komma oder Punkt). Sobald v₀ > 0 ist, erscheint ein Regler von 0 bis 40 m/s. Knöpfe Aufschlag und Spuren löschen, Leertaste für den Aufschlag. Zeitlupe 1×, ¼× (Standard) und 1/10×.
- **Spur:** Linie mit Stroboskop-Punkten alle 0,05 s bis zum Aufprall. Die letzten fünf Würfe bleiben blass stehen.
- **Ausgang des Wurfs:** Trifft der Ball das Netz, fällt er daran herunter. Sonst springt er angedeutet ab und verlässt das Bild. Die Meldung lautet «Ball im Netz», «gültig» oder «Aus».
- **Deine Resultate:** Eingabefelder für a) bis d), geprüft gegen die Aufgabe mit dem aktuellen h₀. Toleranz: 1 % bei a) und d), ±0,015 m bei b), ±0,3° bei c).
  - Bei b) gilt sowohl der Abstand zur Netzkante als auch die Höhe über dem Boden.
  - Bei c) ist −13,5° die Referenz. +13,5° gilt als richtig, mit gelbem Häkchen und einem Hinweis auf die Vorzeichenkonvention. Der Winkel zur Senkrechten wird mit einem Hinweis als falsch gewertet.
- **Freischalten:** Jedes richtige Resultat schaltet die passende Messung für alle folgenden Würfe frei:
  - a) Flugzeit und Auftreffpunkt
  - b) Bemassung der Höhe beim Netz
  - c) Winkelbogen mit α am Geschwindigkeitspfeil: ab der +x-Richtung im Uhrzeigersinn nach unten, mit Pfeilspitze, also negativ
  - d) Geschwindigkeitsvektor mit v_x, v_z und |v|
- **Hinweis zur Überhöhung:** Wegen der Überhöhung erscheinen Winkel steiler, als sie sind. Die Szene weist darauf hin.

Die Prüfung läuft im Browser. Wer den Quelltext liest, findet die Formeln, die Seite ist also kein sicherer Test, sondern eine Lernhilfe.
