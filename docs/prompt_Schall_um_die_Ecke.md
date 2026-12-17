Für die Erstellung verwendete Prompts
=====================================

Diese Simulation ist aus einer Diskussion entstanden. Zuerst ging es um die Physik hinter einer Abbildung im Lehrbuch, danach um die Idee für die Simulation und erst am Schluss um die Umsetzung.

Prompt 1: Diskussion der Abbildung im Buch
------------------------------------------

Dem Prompt war die Abbildung 17.13 «Schallquelle und Schallausbreitung» aus Mäder/Kamber, _Physik für die Berufsmaturität_, beigefügt (hier aus urheberrechtlichen Gründen nicht abgebildet). Sie zeigt ein Auto als Lärmquelle, Kreiswellen und ein Haus, hinter dem der gebeugte Schall ankommt.

```
Ich komme mit einem weiteren Wunsch, der allerdings zuerst eine Diskussion benötigt. Im Buch (Mäder/Kamber, Physik für die Berufsmaturität) gibt es die beigefügte Abbildung. Dazu der folgende Text:
> Abb. 17.13 zeigt ein Haus und ein Auto als Lärmquelle. Der Schall macht einen Umweg, 
> er wird gebeugt und so um das Hindernis herumgelenkt. Besonders deutlich ist das für tiefe 
> Frequenzen mit grossen Wellenlängen. Schallwellen mit hohen Frequenzen haben kurze 
> Wellenlängen und sind nur hörbar, wenn die Schallquelle direkt sichtbar ist.
Nun, die Erklärung ist etwas salopp, würde ich sagen. Hat sie überhaupt mit der Beugung um eine Hausecke zu tun oder ist es nur die Dämpfung in der Luft?
```

Antwort von Claude:

> Kurz gesagt: Ja, das ist wirklich Beugung, und die Luftdämpfung spielt bei dieser Situation praktisch keine Rolle. Der Buchtext stimmt in der Tendenz, übertreibt aber am Schluss.
>
> **Warum es nicht die Luftdämpfung ist**
>
> - **Die Strecke ist zu kurz.** Die Absorption in der Luft wächst zwar stark mit der Frequenz. Sie macht aber nur rund 0.5 dB pro 100 m bei 1 kHz und etwa 5–10 dB pro 100 m bei 8 kHz aus. Auf den 20–50 m zwischen Strasse und Haus bleibt das bei wenigen dB, und das nur bei den höchsten Frequenzen.
> - **Sie erklärt den Unterschied nicht.** Die Luftdämpfung wirkt auf dem direkten Weg genauso wie auf dem Weg um die Ecke. Sie kann also nicht erklären, warum es vor dem Haus anders klingt als dahinter. Wichtig wird sie erst über grosse Distanzen, zum Beispiel beim fernen Donner, der nur noch grollt.
>
> **Was die Beugung an der Kante quantitativ liefert**
>
> Für eine scharfe Kante (Hausecke, Dachkante, Lärmschutzwand) gibt es die bekannte empirische Formel von Maekawa. Sie hängt an der Fresnel-Zahl N = 2δ/λ, wobei δ der Umweg über die Kante gegenüber der direkten Linie ist. Die zusätzliche Dämpfung im Schatten beträgt etwa ΔL ≈ 10·lg(3 + 20·N) dB.
>
> Für einen typischen Umweg von δ = 1 m:
>
> | Frequenz | λ | N | Dämpfung im Schatten |
> |---|---|---|---|
> | 125 Hz | 2.7 m | 0.7 | ≈ 12 dB |
> | 500 Hz | 0.69 m | 2.9 | ≈ 18 dB |
> | 2 kHz | 0.17 m | 12 | ≈ 24 dB |
> | 8 kHz | 4 cm | 47 | ≈ 30 dB |
>
> Zwischen Bass und Höhen liegen also gut 15 dB. Dahinter klingt der Verkehr deshalb hörbar „dumpf“. Für grosse N wächst die Dämpfung um etwa 3 dB pro Oktave. Physikalisch passt das schön zu Huygens: Die Kante wirkt wie eine sekundäre Linienquelle. Die Intensität dieser Kantenwelle im Schatten ist ungefähr proportional zu λ.
>
> **Wo der Buchtext zu weit geht**
>
> Der Satz „nur hörbar, wenn die Schallquelle direkt sichtbar ist“ stimmt so nicht:
>
> - **Hohe Frequenzen werden auch gebeugt.** Sie kommen nur 15–20 dB leiser an, verschwinden aber nicht.
> - **In der Praxis füllen andere Wege den Schatten zusätzlich auf.** Dazu gehören Reflexionen an anderen Fassaden und am Boden sowie die Streuung an Turbulenzen und Temperaturschichten. Deshalb erreichen auch gute Lärmschutzwände selten mehr als 20–25 dB.
> - **Die Abbildung ist eigentlich in Ordnung.** Sie zeigt sinngemäss die Kante als Ausgangspunkt der gebeugten Welle. Was fehlt, ist der quantitative Gedanke: Es geht nicht um „hörbar oder nicht“, sondern um das Verhältnis von Umweg zu Wellenlänge.
>
> Für die Schülerinnen und Schüler könnte man es etwa so formulieren: Hinter dem Hindernis kommen tiefe Töne viel besser an als hohe. Entscheidend ist, wie gross der Umweg im Vergleich zur Wellenlänge ist. Deshalb hört man hinter dem Haus vor allem das Brummen und kaum das Zischen der Reifen.
>
> Jetzt bin ich gespannt auf Deinen Wunsch. Eine Variante der Wellenwanne mit Hausecke und einstellbarer Frequenz würde den Schattenbereich jedenfalls sehr anschaulich zeigen.

Prompt 2: Idee für die Simulation
---------------------------------

```
Du hast mich durschaut 😉 Ich würde gerne eine Simulation erörtern, die den Unterschied zwischen tiefen und hohen Frequenzen aufzeigt. Also diese Situation (stilisiert) mit unterschiedlichen Frequenzen. Das muss aber alles stufengerecht sein, d.h. wir können nicht mit der Fresnel-Zahl kommen (eventuell machen wir einen Link, der dann ein Pup-Up öffnet und die Grundlage erklärt, als klar weiterführend deklariert).
Hast Du eine Idee, wie das gemacht werden könnte? Z.B. dass man ein Wellenpaket aussendet, das ausbreiten lässt und mit der Intensität der Farbe in der Fläche die wahrgenommene Lautstärke anzeigt? Dann wählt man eine andere Frequenz und vergleicht das? Aber dann haben wir zwei Überlagerungen und man kann das nicht auseinanderhalten... Mir fehlt da die gute Idee.
```

Antwort von Claude:

> Gute Frage. Ich glaube, das Problem mit den zwei Überlagerungen verschwindet, wenn man zwei Dinge anders macht.
>
> **1. Dauerton statt Wellenpaket, dazu eine Lautstärkekarte.** Ein Wellenpaket läuft auseinander und ist schnell weg. Ob es „hinter dem Haus laut“ war, sieht man dann nur in einem kurzen Moment. Besser: Das Auto sendet einen Dauerton. Die Simulation mittelt die Intensität über einige Perioden und färbt die Fläche danach ein. Nach wenigen Sekunden steht ein ruhiges Bild, das man in Ruhe besprechen kann: hell heisst laut, dunkel heisst leise. Die Helligkeit würde ich logarithmisch abbilden (in dB), weil auch das Ohr so empfindet.
>
> **2. Beide Frequenzen gleichzeitig, aber getrennt rechnen.** Statt die Frequenzen zu überlagern, laufen zwei unabhängige Simulationen parallel: „tiefer Ton“ und „hoher Ton“. Für den Vergleich gibt es drei Möglichkeiten: nebeneinander, umschalten, und ein verschiebbares Messmikrofon mit zwei Pegelbalken.
>
> **Optionaler Zusatz: Hören statt nur sehen.** Mit der Web-Audio-Schnittstelle im Browser lässt sich ein künstliches Verkehrsgeräusch erzeugen, aus Brummen und Zischen. Die beiden Anteile werden mit den simulierten Pegeln am Ort des Mikrofons gewichtet. Schiebt man die Person hinter das Haus, klingt es hörbar dumpf.
>
> **Physikalische Eckdaten (Vorschlag):** Draufsicht auf eine Hausecke (2D) mit offener Umgebung, Szene etwa 30 m × 20 m, Haus etwa 10 m breit, Frequenzen zum Beispiel 50 Hz und 500 Hz mit c = 343 m/s. Das Momentbild bleibt als zweite Ansicht verfügbar. Im Pop-up „Für Interessierte“ steht der Gedanke „Umweg im Vergleich zur Wellenlänge“.
>
> **Ein Stolperstein:** Vor dem Haus wirft die Fassade Schall zurück. Das ergibt in der Lautstärkekarte Interferenzstreifen. Man könnte eine Option „Fassade schallschluckend“ anbieten.
>
> **Fragen an Dich:** Geometrie (Draufsicht mit Hausecke?), Dezibel bekannt?, nebeneinander oder umschalten?, Hör-Funktion?, zwei feste Frequenzen oder Regler?

Prompt 3: Entscheide und Umsetzung
----------------------------------

```
Danke, das sind gut Vorschläge. Ich glaube, wir probieren das mal aus und können dann immer noch überarbeiten, sollte das nötig sein. Zu Deinen Fragen:

1. Genau, das Dach deuten wir gar nicht mehr an, sondern zeichnen einfach ein Rechteck.
2. Einige ja, denn ich habe auch Elektroniker, und die kennen im vierten Lehrjahr dB durchaus.
3. Machen wir mal beides.
4. Ja, wäre gut.
5. Zwei Regler, vorgewählt. Eventuell mit einer Checkbox erst aktivieren. Wollen wir die beiden Regler mit Faktor 10 koppeln? Bzw. eine weitere Checkbox um sie zu entkoppeln

Stolperstein: Option wäre gut, ich würde sie zu Beginn aktivieren, damit die vereinfachte Version als erstes läuft.
```

Antwort von Claude:

> Frank, die erste Version ist fertig: Schall_um_die_Ecke.html. Ich habe sie im Browser getestet, sie läuft ohne Fehler. Die Hör-Funktion konnte ich hier nicht mit Lautsprechern prüfen, sie braucht noch einen Test bei Dir.
>
> **Wie gewünscht umgesetzt**
>
> - **Szene:** Draufsicht, 24 m × 16 m. Das Haus ist ein 8 × 6 m grosses Rechteck, dazu kommen Auto und Strasse. Alle Ränder sind offen, es gibt also keine Reflexionen vom Bildrand.
> - **Zwei getrennte Simulationen:** Der tiefe Ton (50 Hz, λ = 6.9 m) und der hohe Ton (500 Hz, λ = 69 cm) laufen gleichzeitig.
> - **Anzeige nebeneinander oder zum Umschalten:** Beide Varianten sind wählbar. Dazu kommt die Wahl zwischen „Lautstärke“ (gemittelt, Farbskala in dB) und „Momentbild“ (laufende Wellen).
> - **Mikrofon:** Es lässt sich per Klick oder Ziehen verschieben. Zwei Pegelbalken zeigen die Lautstärke beider Töne, darunter steht ein Satz wie „Der tiefe Ton ist hier 6 dB lauter“. 0 dB entspricht 1 m neben dem Auto.
> - **λ-Balken:** In jeder Karte zeigt er die Wellenlänge direkt im Grössenvergleich zum Haus.
> - **Hören:** Ein Verkehrsgeräusch aus Brummen und Zischen wird so gewichtet, wie die beiden Töne am Mikrofon ankommen.
> - **Frequenzen:** Die Regler werden erst per Checkbox freigeschaltet. Gekoppelt gilt hoch = 10 × tief, die Kopplung lässt sich abschalten.
> - **Pop-up „Für Interessierte“:** Es ist als weiterführend markiert. Für die aktuelle Mikrofonposition zeigt es Umweg δ, δ/λ, die Faustformel und die Dämpfung in der Simulation.
>
> **Eine Abweichung von Deinem Wunsch: Die schallschluckende Hauswand ist vorerst ausgeschaltet.** Beim Testen hat sich gezeigt, dass die Option mehr verändert als nur die Interferenzstreifen. An einer schluckenden Wand wird streifend einfallender Schall zusätzlich abgeschwächt, und genau so erreicht der Schall die Hausecke. Mit der Option wird deshalb der Schatten auch beim tiefen Ton tief (17 statt 9 dB). Das passt schlecht zur Kernaussage.
>
> Mit reflektierender Wand stimmt die Simulation dagegen gut mit der Faustformel überein. An der voreingestellten Mikrofonposition ergibt das 9 dB (tief) und 14 dB (hoch) gegenüber 9 und 17 dB nach Formel. Die Streifen vor dem Haus bleiben dafür sichtbar.
>
> **Noch zu beachten**
>
> - **Tempo:** Es passt sich der Rechenleistung an. Auf Tablets laufen die Wellen langsamer, und bis das Lautstärkebild ruhig steht, dauert es dort entsprechend länger.
> - **Mikrofonposition:** Direkt hinter der Ecke (δ ≈ 0.9 m) beträgt der Unterschied zwischen tief und hoch nur etwa 5–6 dB. Weiter hinten im Schatten wird er deutlich grösser. Es lohnt sich also, mit dem Mikrofon richtig „um die Ecke“ zu gehen.

Prompt 4: Anhalten
------------------

```
Kannst Du noch einen Stopp-Knopf einbauen, so dass die Simulation gestoppt werden kann? Nach etwas Inaktivität gerne autoatisch aktivieren. PR ist noch nicht gemergt.
```

Antwort von Claude:

> Ein Knopf „Simulation anhalten / fortsetzen“ steht jetzt zuoberst in der Seitenleiste, die Leertaste macht dasselbe. Nach 2 Minuten ohne Bedienung hält die Simulation automatisch an, in den Karten erscheint dann „Automatisch angehalten“. Im angehaltenen Zustand rechnet der Browser nicht mehr, das Mikrofon lässt sich aber weiterhin verschieben und die Pegel werden aktualisiert. Ein Frequenzwechsel, das Umschalten der Hauswand oder „Neu starten“ setzen die Simulation automatisch fort.
