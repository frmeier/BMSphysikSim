Für die Erstellung verwendeter Prompt
=====================================

```yy
Kannst Du mir für den Physikunterricht eine animierte Visualisierung des Huygenschen Prinzips erstellen? Ich stelle mir das so vor:

HTML mit Javascript, eine einzige Datei
Eine mit Wasser gefüllte Wanne, in der Ebene Wellen erzeugt werden können. Darstellung von oben betrachtet, die Welle geht von links nach rechts. Rechts am Ende gibt es einen „idealen Wellenabsorber“, so dass keine Reflexionen entstehen.
Unten gibt es eine Seitenansicht, welche die Welle zeigt.
Anfangszustand: Nur der Wellengenerator ohne Spalt.
Man kann über einen Button den Wellegenerator ein- und ausschalten und über einen Regler die Frequenz einstellen.
Für die Simulation benutzt Du die Werte von Wasser. Die Grösse sinnvoll wählen, so dass bei etwa 1 Hz ca. 10-15 Wellen auf der ganzen Länge sichtbar sind.
In der Mitte kann nun ein Spalt aktiviert werden. Man sieht dann die dadurch erzeugte Kreiswelle
Der Spalt kann in der Breite verändert werden, bis er entweder ganz geschlossen oder komplett offen ist. Im letzteren Fall sieht man wieder nur die Ebene Welle
Der Spalt kann durch einen Doppelspalt mit wählbarem Abstand ersetzt werden. Dann wird ein Beugungsmuster erzeugt.

Kannst Du so etwas erstellen?
```

Antwort von Claude:

> Frank, die Wellenwanne ist fertig: Huygens_Wellenwanne.html. Es ist eine einzige Datei ohne externe Bibliotheken. Sie läuft offline in jedem Browser und auch auf Tablets.
> 
> Was Du bekommst:
> 
> - Wanne: 3.6 m × 2.4 m mit 1 cm Wassertiefe. Bei 1 Hz ist λ ≈ 31 cm, das gibt knapp 12 Wellen auf der ganzen Länge. Die Frequenz lässt sich von 0.5 bis 2.5 Hz einstellen.
> - Wasserwerte: λ und c kommen aus der Dispersionsrelation mit g, ρ und σ. Die aktuellen Werte werden laufend angezeigt.
> - Hindernis: Du kannst zwischen „kein Hindernis“, Einzelspalt und Doppelspalt wählen.
>     - Beim Einzelspalt reicht die Breite von „geschlossen“ bis „ganz offen“. Ganz offen ergibt wieder eine reine ebene Welle.
>     - Beim Doppelspalt stellst Du die Breite jedes Spalts und den Abstand der Spalte einzeln ein.
>     - Das Verhältnis zu λ wird direkt angezeigt, z. B. Spaltbreite/λ.
> - Seitenansicht: Sie zeigt das Profil entlang einer gelben Schnittlinie. Mit einem Klick oder Ziehen in der Draufsicht verschiebst Du die Linie, z. B. durch einen Spalt oder durch ein Maximum. Die Höhe ist überhöht dargestellt, der Faktor steht dabei.
> - Rechter Rand: Dort sitzt ein idealer Absorber. In meinen Tests blieb nach dem Durchlaufen der Wellen weniger als 0.01 % der Amplitude übrig.
> 
> Zusätzlich eingebaut (lässt sich alles einzeln ein- und ausschalten):
> 
> - Huygens-Elementarwellen: Gelbe Punkte in der Öffnung mit Kreisen für die Wellenberge. Sie liegen genau auf den simulierten Wellenbergen. Bei breitem Spalt sieht man schön, wie die Einhüllende der Kreise wieder eine ebene Front ergibt.
> - Maxima beim Doppelspalt: Die Richtungen nach sin α = m·λ/d werden als Linien eingezeichnet.
> - Seitenränder: absorbierend, oder als echte, reflektierende Wannenwand.
> - Weitere Regler: Tempo (Zeitlupe/Zeitraffer), Pause, Kontrast und „Wanne beruhigen“.
> - Tastatur: Leertaste schaltet den Generator ein und aus, P pausiert.
> 
> *Eine bewusste Vereinfachung:* Wellen, die das Hindernis nach links zurückwirft, laufen durch den Generator hindurch und werden dahinter geschluckt. In einer echten Wanne gäbe es dort stehende Wellen. So bleibt das Bild sauber, die leichte Welligkeit vor dem Spalt sieht man aber trotzdem. Das steht auch im aufklappbaren Feld „Physik und Modell“.
> 
