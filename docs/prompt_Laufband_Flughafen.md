Verwendeter Prompt zur Erzeugung der Simulation Laufband_Flughafen.html
========================================================================

```
Ich hätte gerne eine weitere Physiksimulation erzeugt. Diesmal geht es um Kinematik, Addition unabhängiger Bewegungen in einer Dimension. Ich denke dabei an ein Laufband wie an einem Flughafen. Eine Person (stilisiert als Strichmännchen) steht oder geht auf dem fahrenden Laufband. Zwei Regler erlauben es, die Geschwindigkeit des Laufbandes v_L und der Person v_P einzustellen. Wenn v_P=0, dann steht das Strichmännchen, wenn v_P≠0, dann läuft es in einer simplen Animation. Dargestellt ist eine Seitenansicht des Laufbandes. Wenn die Person am Ende angekommen ist, erscheint sie auf der anderen Seite erneut. In einem weiteren Bereich wird die Vektoraddition dargestellt, also v_res = v_L+v_P. Der Pfeil von v_L hat die Farbe des Laufbandes, derjenige von v_P die Farbe der Person. Das Laufband besteht aus Segmenten, so dass die Bewegung sofort in der Animation erkennbar ist. Das Laufband ist mit einer Skala in m versehen. Dargestellt werden ca. 10 m Länge.
Eine mögliche Darstellung lade ich gleich als Skizze nach. Bitte frei damit umgehen, so dass die Darstellung möglichst verständlich wird.
Bitte mache einen Vorschlag bevor Du loslegst. Der Stil soll ähnlich zu den bereits vorhandenen Simulationen in https://github.com/frmeier/BMSphysikSim sein. Wiederum als PR in das Repo, inklusive der dazugehörigen Doku.
```

Dazu diese Skizze:

![Skizze: Laufband mit Strichmännchen, Regler für v_L (−3 … +3 m/s, blau) und v_P (−5 … +5 m/s, grün), Vektoraddition mit v_res in Rot](img/skizze_Laufband_Flughafen.jpg)

Claude hat zuerst einen Vorschlag gemacht und ihn nach der Skizze angepasst. Rückfragen und Antworten:

- **Stoppuhr und Sekundenmarken als Option?** Ja, beides.
- **Dateiname `Laufband_Flughafen.html`?** Ja.

Umgesetzt wurde:

- **Farben wie in der Skizze:** Laufband und v_L blau, Person und v_P grün, v_res rot. Die Regler-Karten haben einen blauen bzw. grünen Rahmen.
- **Laufband:** Schleife um zwei Umlenkrollen, Segmente von ca. 0,5 m, oberes und unteres Trum laufen gegenläufig. Die Rollen drehen sich mit, ein Pfeil zeigt die Drehrichtung.
- **Skala:** 0 bis 10 m, fest am Gehäuse zwischen den Trums, also im Bodensystem. Würde sie auf dem Band mitlaufen, taugte sie nicht als Bezug.
- **Person:** Strichmännchen, das bei v_P = 0 steht und sonst geht bzw. bei grossem |v_P| rennt. Die Schrittfrequenz hängt von |v_P| ab, bei v_P < 0 dreht es sich um. Am Ende der Skala erscheint es auf der anderen Seite wieder. Ist v_res negativ, beginnt es beim Start rechts.
- **Regler:** v_L von −3,0 bis +3,0 m/s (Start +1,0 m/s), v_P von −5,0 bis +5,0 m/s (Start +1,5 m/s), Schritte 0,1 m/s, je ein Knopf «0». Die Regler lassen sich auch während der Bewegung verstellen.
- **Vektoraddition:** Zahlengerade von −8 bis +8 m/s mit gemeinsamem Massstab. v_L beginnt bei 0, v_P setzt an der Spitze von v_L an (leicht versetzt gezeichnet, damit sich Pfeile in Gegenrichtung nicht verdecken), darunter v_res ab 0. Dazu die Gleichung mit Zahlen. Ein Nullvektor erscheint als Punkt mit «= 0».
- **Stoppuhr:** misst automatisch die Zeit für einen ganzen Durchgang über 10 m und rechnet 10 m / t aus. Wurde ein Regler während des Durchgangs verstellt, steht ein Hinweis dabei.
- **Sekundenmarken:** Jede Sekunde wird die Position der Person zweimal markiert: rote Dreiecke am Gehäuse (Bodensystem, bleiben stehen, Abstand v_res · 1 s) und grüne Ringe auf dem Band (fahren mit, Abstand v_P · 1 s). Bei einem neuen Durchgang werden sie gelöscht.
- **Zeitlupe:** 1×, ½×, ¼×, weil bei v_res = 8 m/s die 10 m in gut einer Sekunde vorbei sind. Leertaste für Start/Pause.

Beispiel: v_L = 1,0 m/s, v_P = 1,5 m/s ergibt v_res = 2,5 m/s; die Stoppuhr zeigt 10 m in 4,00 s. Mit v_P = −1,0 m/s tritt die Person auf der Stelle (v_res = 0).
