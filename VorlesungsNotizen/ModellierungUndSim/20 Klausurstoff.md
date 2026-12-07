Gesamtes Kapitel 8 sehr wichtig

8.4.4.2 Forward Algorithm for Computation of State Transition Matrix

``` python
Initialize P with all 0
for all i in X do:
	for all j in Y do:
		P_{i, f(i,j)} = P_{i,f(i,j)} + y[j]
return P
```

8.5 Komplementäre Wartezeitdarstellung
Gut um die Wahrscheinlichkeit der hohen Wartezeiten darzustellen, da diese meist von großer Relevanz sind.
Zusätzlich wird das Diagram `logarithmisch skaliert`

![](ComplementaryDistribution.png)

> [!Example] Klausurfrage
> Warum wird diese Darstellung verwendet? Und Wie erhält man sie?
> 
> $1-P(x)$ um die Wahrscheinlichkeiten zu erhalten ein noch größeres $X$ zu erhalten + Log Skalierung da die Werte meist extrem klein sind und sonst unleserlich sind.

Was bedeutet die `Erlang Wahrscheinlichkeit` 

Markovketten sind Ähnlich wenn mittlere Verweilzeit gleich und mit selber Wahrscheinlichkeit in Nachbarzustände Übergehen.
Tatsächliche Konstruktion um Diskrete Chain in Continuous zu Überführen ist nicht relevant.

Geburts-Sterbe Prozesse Zeichnen und Stationäre Zustandsverteilung für einfache Beispiele berechnen (Nicht die Generelle Formel, sondern händisch ausrechnen)

Erlang-B-Formel erklären können.
Blockierwahrscheinlichkeit = Wahrscheinlichkeit in einem Zustand zu sein der blockiert.

Was ist PASTA
Und wie berechnet man die Blockierwahrscheinlichkeit wenn die PASTA Eigenschaft nicht gegeben ist.

9.16 Überblick ist wichtig
Fokus nicht auf einzelne konkrete Formeln, eher auf Berechenbarkeit: was kann betrachtet / berechnet werden.
Welche Metriken sind in den Systemen sinnvoll / verwandt?
