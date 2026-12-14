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
Anwendungsbeispiele

Erlang-B-Formel erklären können.
Blockierwahrscheinlichkeit = Wahrscheinlichkeit in einem Zustand zu sein der blockiert.

Formeln Offered Load, relative Load, utilization

Was ist PASTA
Und wie berechnet man die Blockierwahrscheinlichkeit wenn die PASTA Eigenschaft nicht gegeben ist.

Telefon-Beispiel reproduzieren, inklusive der Grafik zur Dimensionierung und Economy of Scale effekten

Theorem von Little
Ohne Beweis, nur Anwendung

9.16 Überblick ist wichtig
Fokus nicht auf einzelne konkrete Formeln, eher auf Berechenbarkeit: was kann betrachtet / berechnet werden.
Welche Metriken sind in den Systemen sinnvoll / verwandt?

## Online Stunde
Pareto Verteilung

Aufbau von Diskrete Time Simulations beschreiben, Komponenten Nennen und Erklären

Was ist eine Pivot Tabelle und wozu verwendet man sie

Übertragung diskrete und kontinuierliche Markov Chains, was lässt sich abbilden und welche Unterschiede blieben

Existenz der Approzimationsformel aus 9.12
Formel selbst nicht.

Konzepte zu Blockierungsbehandlung aus 9.15

Gamma Verteilung
Besondere Eigenschaften, welche Anderen Verteilungen kann man durch die Gamma-Verteilung erzeugen


Beta-Verteilungen 
- Leben zwischen 0 und 1
- VDF an den Grenze ist beliebig (fest oder unendlich)
- $\alpha_1 = \alpha_2$ -> Symmetrie

Weibull-Verteilung
- Verteilungsfunktion als einzige Formel auswendig
- Exponentialverteilung als Speziealfall mit $\alpha = 1$ und $\beta = \frac{1}{\lambda}$ 
- Inversion auflösen

Kann man eine Normalverteilung zu gegebenen Variationskoeffizient und Mittelwert finden?
- Jein, mathematisch möglich, aber VarKof. ist nur bei nicht-negativen Werten sinnvoll und somit für die Normalverteilung nicht einsetzbar.

10.2.7 Tief verstehen, besonders die Übertragbarkeit der Anwendungsbeispiele

Pareto Verteilung
- Anwendbar wenn linien im Doppel-Logarithmischen Plot gerade sind
- Mittelwert ist unendlich für k < 1
- Varianz ist unendlich für k<2 

Skalierungseigenschaften beim Addieren von N Variablen wenn N selbst eine Zufallsvariable ist.