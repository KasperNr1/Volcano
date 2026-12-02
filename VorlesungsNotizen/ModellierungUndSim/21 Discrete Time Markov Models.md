---
course: "[[Modellierung und Simulation 2]]"
lecture: "1"
source: https://unitc-my.sharepoint.com/shared?listurl=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments&viewid=3358c52f%2D6e2f%2D4262%2D8b28%2D02df5774ec33&ga=1&id=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FSkript%2FKapitel%5F8%2Epdf&parent=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FSkript
date: 2026-11-23
tags:
  - lecture
---

# DTMC
Eine Discrete Time Markov Kette beschreibt ein Modell bei dem diskrete Zustände zu diskreten Zeitpunkten eingenommen werden.
Es gibt dabei von jedem Zustand konstante Übergangswahrscheinlichkeiten zu jedem anderen Zustand.
Die [Verteilungsfunktion](Zufallsvariablen.md#Definition%20Verteilungsfunktion) über die Zustandsänderungen ist also alleine durch den Zustand gegeben.
Dabei können [Übergangswahrscheinlichkeiten](#Zustandsübergangswahrscheinlichkeiten) $0$ oder $1$ sein, wenn Übergänge sicher oder unmöglich sind. 
Es gibt auch Übergänge von einem Zustand zu sich selbst.

![](VorlesungsNotizen/ModellierungUndSim/attachments/MarkovChain.png)


## Sojourn Zeit
Beschreibt die Zeit die das System in einem Zeitpunkt $j$ verbringt.

Die Wahrscheinlichkeit für $k$ Schritte in einem Zustand zu verweilen ist gegeben durch:
$$
P(k\text{-steps}) = p_{jj}^{k-1} \cdot (1 - p_{jj})
$$
Und wird durch eine [Verschobenene geometrische Verteilung](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Geometrische%20Verteilung) beschrieben.

## Zustandsübergangswahrscheinlichkeiten
Die Übergangswahrscheinlichkeiten lassen sich als [Matrix](Matrizen.md#Definition) beschreiben.
$$
P = \left(\begin{array}{}p_{00} & p_{0m} \\ p_{n0} & p_{nm} \end{array}\right)
$$
Beschreibt dabei durch $p_{nm}$ die Wahrscheinlichkeit von einem Ausgangszustand $n$ in den neuen Zustand $m$ überzugehen.
Entsprechend sind die Summen aller Werte einer Reihe immer $1$.

Der [Vektor](01%20Vectorspaces.md#Vectorspace) $x_i$ beschreibt dabei die Wahrscheinlichkeit zum Zeitpunkt $i$ in einem bestimmten Zustand zu sein. Es gilt
$$
x_{i + 1} = x_{i} \cdot P
$$

Beispielsweise sei der Zustandsraum gegeben durch zwei Zustände und folgende Übergangsmatrix
$$
P = \left(\begin{array}{}0.3 & 0.7 \\ 0.9 & 0.1 \end{array}\right)
$$
Startzustand sei Zustand $1$, also der Zustandsvektor $x_0 = \left(\begin{array}{}1 \\ 0 \end{array}\right)^T$ 

$$
x_1 = \left(\begin{array}{}0.3 \\ 0.7 \end{array}\right)^T \quad x_2= \left(\begin{array}{}0.72 \\ 0.28 \end{array}\right)^T \quad x_3= \left(\begin{array}{}0.468 \\ 0.532 \end{array}\right)^T \quad \dots \quad x_n = \left(\begin{array}{}0.5626 \\ 0.4374\end{array}\right)^T
$$

In diesem Fall konvergiert die Zustandsverteilung für $n \to \infty$. Der Resultierende Wert wird auch als [Cesaro Limit](#Cesaro%20Limit) bezeichnet

## Cesaro Limit
Beschreibt den Mittelwert einer Wahrscheinlichkeitsverteilung.
$$
x_s = \lim_{n \to \infty}\left(\dfrac{1}{n+1} \sum_{i=0}^{n} x_i \right)
$$
Der Wert wird auch als `stationäre Wahrscheinlichkeitsverteilung` oder `stationary state distribution` bezeichnet.

$x_s$ entspricht dem linksseitigen [Eigenvektor](04%20Eigenvalues%20and%20Determinant.md#Eigenvalues) der Matrix $P$ und es gilt $x_s = x_s \cdot P$ 

## k-Transition Probability
Beschreibt die Wahrscheinlichkeit, dass ein System nach $k$ Schritten von Zustand $i$ in Zustand $j$ übergeht.
Die entsprechende [Übergangsmatrix](#Zustandsübergangswahrscheinlichkeiten) hat die Eigenschaft
$$
x_{i+k} = x_i \cdot P^k
$$

## Matrix Powering
Durch das sukzessive quadrieren der [Übergangsmatrix](#Zustandsübergangswahrscheinlichkeiten) kann der Grenzwert $P^\infty = \left(\begin{array}{}x_s \\ x_s\end{array}\right)$ der Verteilung schnell berechnet werden.

Für das obige Beispiel $P = \left(\begin{array}{}0.3 & 0.7 \\ 0.9 & 0.1 \end{array}\right)$ ergibt sich:
$$
P^2 = \left(\begin{array}{}0.72 & 0.28 \\ 0.36 & 0.64 \end{array}\right) \quad P^4 = \left(\begin{array}{}0.6192 & 0.3808 \\ 0.4896 & 0.5104 \end{array}\right) \quad P^{32} = \left(\begin{array}{}0.5625 & 0.4375 \\ 0.5625 & 0.4375 \end{array}\right)
$$

Somit ist die Durchschnittliche Wahrscheinlichkeit den Zustand $1$ zu beobachten bei $0.5625$ und $0.4375$ für Zustand $2$.

> [!NOTE] Mehrfache Reihen
> Dass bei diesem Verfahren alle Reihen zu identischen Werten konvergieren ist eine inhärente Eigenschaft von Markov Ketten.
> 


# Semi Markov Processes
Verwendet eine diskrete Menge an Zuständen, jedoch ist in dieser Variante die Zeit zwischen Zustandsänderungen nicht mehr konstant.
Es kann somit nicht für jeden Zeitschritt $x_i$ ausgesagt werden, dass sich das System seit dem letzten Zeitschritt verändert hat.

Die Zeit zwischen Veränderungen kann dabei einer beliebigen, auch [steigen Verteilungen](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Verteilungen) folgen.

Die Eigenschaft der `Gedächtnislosigkeit` ist nicht mehr gegeben, da ein Zustandswechsel zu manchen Zeiten unwahrscheinlicher sein kann als zu anderen.

Auch die [Sojourn Zeit](#Sojourn%20Zeit) ist nicht mehr zwingend geometrisch verteilt.































