Sammlung von Physiksimulationen für den Einsatz im Physikunterricht an einer BMS
=================================================================================

Dieses Repository enthält eine Auswahl von Simulationen, die ich mit Claude.ai von Anthropic erstellt habe. Eventuell sind sie für andere auch nützlich.

Die Simulationen sind in HTML und JavaScript verfasst, alles in einer Datei. Ein Klick auf den Namen öffnet die Simulation direkt im Browser. Alternativ kann man die HTML-Datei herunterladen und lokal öffnen, eine Internetverbindung ist dafür nicht nötig.

Inhalt
------

* [Simulationen](#simulationen)
  * [Thermodynamik](#thermodynamik): [Mischung Eis-Wasser](https://frmeier.github.io/BMSphysikSim/Mischung_Wasser_Eis.html) · [Erhitzen mit Dampf](https://frmeier.github.io/BMSphysikSim/Dampf_Einleiten.html) · [Suppe tiefkühlen](https://frmeier.github.io/BMSphysikSim/Suppe_Tiefkuehlen.html) · [Eis auf Lava](https://frmeier.github.io/BMSphysikSim/Lava_Eis.html)
  * [Kinematik](#kinematik): [Laufband am Flughafen](https://frmeier.github.io/BMSphysikSim/Laufband_Flughafen.html) · [Aufschlag beim Tennis](https://frmeier.github.io/BMSphysikSim/Tennis_Aufschlag.html)
  * [Schwingungen und Wellen](#schwingungen-und-wellen): [Huygenssches Prinzip in einer Wellenwanne](https://frmeier.github.io/BMSphysikSim/Huygens_Wellenwanne.html) · [Schall um die Hausecke](https://frmeier.github.io/BMSphysikSim/Schall_um_die_Ecke.html)
* [Dokumentation](#dokumentation)
* [Hintergrund](#hintergrund)
* [Lizenz](#lizenz)

Simulationen
------------

### Thermodynamik

* [Mischung Eis-Wasser](https://frmeier.github.io/BMSphysikSim/Mischung_Wasser_Eis.html) ([Quelltext](Mischung_Wasser_Eis.html))

  Simuliert die Mischung von Eis in Wasser. Stark idealisiert: Der Wärmestrom ist konstant. Während eine Simulation läuft, wird die Situation stilisiert dargestellt und in einem Wärme-Temperatur-Diagramm die Temperaturen der beiden Phasen angezeigt, immer als homogen angenommen. Sobald aus dem Eis flüssiges Wasser entsteht wird dieses als eine Blase angezeigt. Als Erweiterung kann ein Wasserwert für das Gefäss eingestellt werden.

* [Erhitzen mit Dampf](https://frmeier.github.io/BMSphysikSim/Dampf_Einleiten.html) ([Quelltext](Dampf_Einleiten.html))

  Wasserdampf von 100 °C wird in eine kalte Flüssigkeit eingeleitet, wie beim Aufschäumen von Milch an der Kaffeemaschine. Menge, Anfangstemperatur und spezifische Wärmekapazität der Flüssigkeit sowie die Dampfrate sind einstellbar. Der Dampf kondensiert vollständig, solange die Flüssigkeit unter 100 °C ist. Zwei Diagramme mit gemeinsamer Zeitachse zeigen die Temperatur und die Masse des Kondensats, eine Energiebilanz trennt Kondensationswärme und Abkühlung des Kondensats. Aufsteigende Dampfblasen kondensieren umso später, je wärmer die Flüssigkeit ist. Optional stoppt die Simulation bei einer Zieltemperatur oder läuft über 100 °C hinaus weiter, dann entweicht der Dampf ungenutzt.

* [Suppe tiefkühlen](https://frmeier.github.io/BMSphysikSim/Suppe_Tiefkuehlen.html) ([Quelltext](Suppe_Tiefkuehlen.html))

  Zum Beispiel aus dem Buch: Welche Energie muss ein Tiefkühler einer Suppe (700 g, 25 °C, vor allem Wasser) entziehen, damit sie −18 °C erreicht? Masse, Anfangstemperatur, Endtemperatur und Kühlleistung sind einstellbar. Das Wärme-Temperatur-Diagramm zeigt die drei Abschnitte Q₁ (flüssige Suppe abkühlen), Q₂ (gefrieren) und Q₃ (Eis abkühlen) wie im Buch, eine Tabelle die zugehörigen Formeln und Werte. Die Temperatur wird als homogen angenommen, die Kühlleistung als konstant.

* [Eis auf Lava](https://frmeier.github.io/BMSphysikSim/Lava_Eis.html) ([Quelltext](Lava_Eis.html))

  Von Minecraft inspirierte Variante der Mischung Eis-Wasser, entstanden aus der Frage eines Kindes: Eiswürfel liegen auf heisser Lava. Masse und Temperatur von Lava und Eis sowie die Leistung sind einstellbar. Auf der Seite des Wassers schmilzt das Eis, das Wasser siedet und verdampft; auf der Seite der Lava erstarrt diese bei 1000 °C zu Gestein (im Spiel: Obsidian). Drei Gefässe stehen zur Wahl: offen (der Dampf entweicht), mit Deckel bei Normaldruck (der Dampf bleibt drin und erwärmt sich weiter) und Dampfkochtopf mit einstellbarem Volumen. Im Dampfkochtopf steigen Druck und Siedetemperatur (Wasserdampftafeln nach IAPWS, vorab mit CoolProp berechnet), ein zweites Diagramm zeigt den Druck, und bei 16 bar birst der Topf. Das Wärme-Temperatur-Diagramm markiert den Punkt, an dem die Lava ganz erstarrt ist, und lässt sich auf den Bereich des Wassers zoomen. Ein Erklärfenster nennt die Stoffwerte der Lava mit Quellen. Pixelgrafik frei gezeichnet.


### Kinematik

* [Laufband am Flughafen](https://frmeier.github.io/BMSphysikSim/Laufband_Flughafen.html) ([Quelltext](Laufband_Flughafen.html))

  Kinematik: Addition von Geschwindigkeiten in einer Dimension. Eine Person (Strichmännchen) steht oder geht auf einem fahrenden Laufband, Seitenansicht mit einer Skala von 10 m im Bodensystem. Die Geschwindigkeit des Bandes v_L (gegenüber dem Boden) und der Person v_P (gegenüber dem Band) sind einstellbar, auch negativ. Die Vektoraddition v_res = v_L + v_P wird mit Pfeilen in den Farben von Band und Person dargestellt. Optional misst eine Stoppuhr die Zeit für 10 m, und Sekundenmarken zeigen die Position der Person gegenüber dem Boden und gegenüber dem Band.

* [Aufschlag beim Tennis](https://frmeier.github.io/BMSphysikSim/Tennis_Aufschlag.html) ([Quelltext](Tennis_Aufschlag.html))

  Horizontaler Wurf zur Buchaufgabe «Aufschlag beim Tennis»: Eine Spielerin (Strichmännchen) schlägt den Ball auf der Höhe h₀ = 2,20 m horizontal auf, Seitenansicht des Platzes mit Netz und Servicelinie, in z-Richtung dreifach überhöht (umschaltbar auf massstäblich). Die Abschlaggeschwindigkeit v₀ steht zu Beginn auf 0 m/s, sodass der Ball zuerst nur senkrecht fällt. Man trägt einen selbst berechneten Wert ein, danach erscheint ein Regler für eigene Szenarien. Die Flugbahn bleibt als Spur mit Stroboskop-Punkten (0,05 s) stehen, die Simulation meldet Netz, gültig oder Aus. Im Panel «Deine Resultate» trägt man die Lösungen der Teilaufgaben a) bis d) ein. Jedes richtige Resultat schaltet die passende Messung in der Simulation frei (Flugzeit, Höhe beim Netz, Auftreffwinkel, Geschwindigkeitsvektor). Weiterführend lässt sich h₀ ändern.

  Diese Animation habe ich passend zu einer Übungsausfgabe aus Mäder/Kamber, _Physik für die Berufsmaturität_, 4. Auflage 2025, hep Verlag Bern, erstellt. Ich nutze sie um die Ergebnisse zu besprechen, daher folgt die volle Funktionalität erst dann, wenn die Ergebnisse der Rechenaufgaben erfasst worden sind.

### Schwingungen und Wellen

* [Huygenssches Prinzip in einer Wellenwanne](https://frmeier.github.io/BMSphysikSim/Huygens_Wellenwanne.html) ([Quelltext](Huygens_Wellenwanne.html))

  Eine einfache Simulation einer Wellenwanne. Links ist ein Wellengenerator, der ebene Wellen nach rechts aussendet. Als Option kann ein Spalt mit variabler Breite eingefügt werden, so dass man die Erzeugung der Kreiswellen erkennen kann. Auch ein Doppelspalt ist möglich. Die Situation ist stark vereinfacht, um das Prinzip zu verdeutlichen.

* [Schall um die Hausecke](https://frmeier.github.io/BMSphysikSim/Schall_um_die_Ecke.html) ([Quelltext](Schall_um_die_Ecke.html))

  Beugung von Schall an einer Hausecke, Draufsicht auf ein Haus (Rechteck) mit einem Auto als Lärmquelle. Zwei getrennte Simulationen mit einem tiefen (50 Hz, λ ≈ 7 m) und einem hohen Ton (500 Hz, λ ≈ 70 cm) laufen gleichzeitig, wahlweise nebeneinander oder zum Umschalten. Angezeigt wird entweder die gemittelte Lautstärke als Farbkarte in dB oder ein Momentbild der Wellen. Ein verschiebbares Mikrofon zeigt die Pegel beider Töne. Ein synthetisches Verkehrsgeräusch aus Brummen und Zischen wird so gewichtet abgespielt, wie die beiden Töne am Mikrofon ankommen. Hinter dem Haus klingt es dadurch hörbar dumpf. Die Frequenzen lassen sich optional ändern (gekoppelt im Verhältnis 1:10 oder unabhängig), die Hauswand kann reflektierend oder schallschluckend sein. Die Simulation lässt sich anhalten und hält nach zwei Minuten ohne Bedienung automatisch an. Ein als weiterführend markiertes Pop-up erklärt die Rolle des Umwegs im Vergleich zur Wellenlänge und vergleicht mit einer Faustformel für Lärmschutzwände.

  Diese Simulation ist als Ergänzung zur Abbildung 17.13 «Schallquelle und Schallausbreitung» in Mäder/Kamber, _Physik für die Berufsmaturität_, 4. Auflage 2025, hep Verlag Bern, entstanden.

Dokumentation
-------------

Da das alles mit Claude.ai entstanden ist, habe ich im Ordner `docs/` die benutzten Prompts inklusive der Antworten von Claude eingefügt. 


Hintergrund
-----------

Das sind für mich kleine Experimente in der Nutzung von LLM zur Erzeugung von Unterrichtsmaterialien. Ich setze diese bei mir ein, teilweise im Unterricht oder in Hausaufgaben, wo die Schülerinnen und Schüler diese HTML-Seiten erhalten und damit Aufgaben lösen bzw. Sachverhalte sich aneignen sollen.

Feedback ist erwünscht: frank.meierATedu.zh.ch (AT durch '@' ersetzen)


Lizenz
------

MIT-Lizenz, siehe [LICENSE](LICENSE). Die Simulationen dürfen frei verwendet, angepasst und weitergegeben werden.
