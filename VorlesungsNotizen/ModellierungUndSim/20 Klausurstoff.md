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
