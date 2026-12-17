---
course: "[[Modellierung und Simulation 1]]"
lecture: "3"
source: https://unitc-my.sharepoint.com/personal/iinme01_cloud_uni-tuebingen_de/_layouts/15/stream.aspx?id=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FVideos%2FMuS%5F2%2D2%5F3%2D1%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Ecef3d3f5%2Dbca8%2D44b1%2D8285%2D7598df10acfb
date: 2026-11-01
tags:
  - lecture
---
# Erzeugen von Zufallszahlen
Um Zahlen nach einer bestimmten Zufallsverteilung zu erzeugen gibt es unterschiedliche Vorgehensweisen.
Manche Funktionen lassen sich per [Inversion](#Inversion) direkt bestimmen, für solche bei denen dieses Vorgehen nicht möglich ist werden Strategien wie die [Accept Reject Methode](#Accept%20Reject%20Methode) angewandt.

Grundlegende Idee ist jedoch, dass ein Computersystem eine Möglichkeit bereitstellt $U(0,1)$ gleichverteilte Zahlen zu erzeugen, die dann in die jeweilige Zielverteilung umgeformt werden.

# Inversion
Es wird eine Zufallszahl $z_1 \sim U(0,1)$ realisiert.
Diese Zahl wird mittels der [Verteilungsfunktion](Zufallsvariablen.md#Definition%20Verteilungsfunktion) kann der zugehörige Wert $x_1$ gefunden werden, sodass gilt
$$
z_i = F(x_i) \qquad x_i = F^{-1}(z_i)
$$
![](InversionMethod.png)

Diese Methode lässt sich nicht generell anwenden, da sie die [Invertierbarkeit](09%20Basics%20of%20Calculus.md#Inverse%20Functions) der Verteilungsfunktion voraussetzt und nicht jede Funktion invertierbar ist.

Für [Exponentialverteilung](#Exponentialverteilung) gilt:
$$
z_i = F(x_i) = 1-e^{-\lambda \cdot x_i} \quad \to \quad x_i = -\frac{1}{\lambda}\ln(1 - z_i)
$$

Für [Erlang Verteilung](#Erlang%20Verteilung) gibt es kein solches Invers.
Ihre Werte können jedoch ausgewürfelt werden, indem mehrere exponentiell verteilte Werte bestimmt und addiert werden.


> [!INFO] Approximationen
> Manche Funktionen lassen sich nicht auf leichtem Wege bauen.
> Eventuell ist es jedoch ausreichend präzise, die Funktion durch eine Ähnliche zu ersetzen, die leicht invertierbar ist und somit kleinere Abweichungen in Kauf zu nehmen.


> [!Warning] Nicht immer Machbar
> Für manche Funktionen ist eine Inversion nicht möglich, oder selbst die Approximation nicht (in sinnvoller Zeit) berechenbar. 

# Accept Reject Methode
Ist ein indirekter Ansatz der sich immer anwenden lässt.

Es werden Stichprobenwerte $Y$ generiert, die in einem zweiten Schritt akzeptiert oder verworfen werden.

Für die Verteilungsdichtefunktion $f(x)$ muss eine Majorante $t(x)$ gefunden werden. Dabei soll $t(x)$ leicht integrierbar sein.
$$
c = \int t(x) \; dx \geq \int f(x) \; dx = 1
$$
Das Integral dieser Majorante ist mindestens $1$. Somit muss sie normiert werden um eine Dichtefunktion zu erhalten
$$
r(x) = \frac{1}{c} \cdot t(x)
$$
Diese Funktion ist somit ebenfalls leicht integrierbar und liefert die Verteilungsfunktion 
$$
R(x) = \int r(x) \; dx
$$

Es wird ein $Y$ gemäß der Verteilungsfunktion $R(x)$ generiert.
Generiere eine weitere Zufallszahl $U \sim U(0,1)$.

$Y$ wird als ein Wert der zu erstellenden Verteilung akzeptiert, falls 
$$
U \leq \frac{f(Y)}{t(Y)}
$$
Andernfalls wird dieser Wert für $Y$ verworfen und ein nächster gewählt.


![](AcceptRejectMethod.png)
In der Grafik lässt sich erkennen, dass der Reject-Bereich mit dem Abstand zwischen der Majorante und der grundlegenden Funktion steigt.
Ein möglichst kleiner Abstand zwischen den beiden Funktionen führt somit zu deutlich weniger abgelehnten Werten und ist somit schneller in der Berechnung.


> [!Tip] Intuition
> Die beliebig gewählte Majorante bestimmt welche Werte für $Y$ häufiger `vorgeschlagen` werden.
> Falls $r(x)$ an einer Stelle mit sehr hoher Wahrscheinlichkeit einen Wert liefert, der in der Zielfunktion sehr selten ist, so ist der Reject Bereich groß und die Werte werden meist verworfen.
> 
> Falls die Zielfunktion ebenfalls sehr gering ist, so kommt der Wert nur selten als Vorschlag, wird aber schnell akzeptiert da der Reject-Bereich im Verhältnis sehr klein ist.
> 
> Wenn beide Funktionen einem Wert eine große Wahrscheinlichkeit zuordnen, so ist ebenfalls der Accept Bereich groß.
> 
> Eine Situation, bei der $r(x)$ die Häufigkeit eines Wertes unterschätzt ist ausgeschlossen, da es sich per Definition um eine Majorante handelt die mindestens die echten Häufigkeiten als Werte verwendet.



## Beispiel Accept-Reject
Erzeugung einer Zufallsvariable gemäß der $\text{beta}(3,4)$ Verteilungsfunktion.
$$
f(x) = \left\{\begin{array}{cl} 
60x^3(1-x)^2 & 0 \leq x \leq 1 \\ 
0 & \text{sonst}\end{array} \right.
$$
![](AcceptRejectExample.png)
Da sich diese Funktion nur schwer invertieren lässt bietet sich die Accept-Reject Methode an.

Da die Funktion ein Maximum an der Stelle $(0.6 ; 2.0736)$ hat kann als Majorante die Funktion $t(x) = \left\{\begin{array}{cl}2.0736 & 0 \leq x \leq 1 \\ 0 & \text{sonst}\end{array} \right.$ verwendet werden.
Aus dieser Majorante resultiert die Dichtefunktion $r(x) = \left\{\begin{array}{cl}1 & 0 \leq x \leq 1 \\ 0 & \text{sonst}\end{array} \right.$ die somit einer normalen Gleichverteilung entspricht.

Für die Entscheidung werden nun die beiden Zufallszahlen $Y \sim U(0,1)$ und $U \sim U(0,1)$ gewählt.

Es wird geprüft, ob $U \leq \dfrac{f(Y)}{c(Y)}$ gilt. In diesem Fall also $U \leq \dfrac{60Y^3(1-Y)^2}{2.0736}$ da die Majorante mindestens den Wert von $f(x)$ hat, ist diese Verhältnis zwischen $0$ und $1$ 


# Kontinuierliche Verteilungsfunktionen
## Gleichverteilung

Alle möglichen Werte haben die exakt selbe Wahrscheinlichkeit.

![](uniform.png)

- Dichtefunktion $f(x) = \dfrac{1}{b-a}, X\in[a,b]$
- Verteilungsfunktion $F(x) = \dfrac{(x-a)}{(b-a)}$ 
- Range $[a,b]$
- Erwartungswert $E[X] = \dfrac{a+b}{2}$
- Varianz $VAR[X] = \dfrac{(b-a)^2}{12}$
- [Mode](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Modus): nicht definiert
- Erzeugung durch [Inversion](#Inversion) $U \sim U(0,1), X = a + (b-a)U$

## Exponentialverteilung

Beschreibt die Abstände zwischen benachbarten, [gleichverteilten](#Gleichverteilung) zufällig gewählten Werten.

![](exponential.png)

- Dichtefunktion $f(x) = \lambda \cdot e^{-\lambda \cdot x}$ für $x \geq 0$ 
- Verteilungsfunktion $F(x) = 1 - e^{\lambda \cdot x}$
- Range $[0, \infty)$ 
- $E[X] = \dfrac{1}{\lambda}$
- $VAR[X] = \dfrac{1}{\lambda^2}$
- [Variationskoeffizient](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Variationskoeffizient) $c_{\text{var}} = 1$
- Mode: $0$
- Erzeugung durch [Inversion](#Inversion): $U \sim U(0,1), X = -\dfrac{\ln(U)}{\lambda}$ 
- Exponentiell verteilte Zwischenankunftszeiten ergeben einen Poisson-Prozess

## Definition Rate
Beschreibt die Wahrscheinlichkeit, dass ein Ergebnis innerhalb eines Intervalls $dt$ eintritt: $P(A \leq dt)$ 
$$
\lim_{dt \to 0} \frac{P(A\leq dt)}{dt} = \lambda
$$
Die Rate der [exponentiellen Verteilungsfunktion](#Exponentialverteilung) erfüllt diese Definition (Stichwort Taylorreihe)
$$
\lim_{dt \to 0} \frac{1 - e^{-\lambda \cdot dt}}{dt} = \lim_{dt \to 0} \frac{1 - \left(1 - \frac{\lambda \cdot dt}{1!} + \frac{\left(\lambda \cdot dt\right)^2}{2!} - \dots \right)}{dt} = \lambda
$$



## Erlang Verteilung
Die Erlang-k Verteilung beschreibt die Summe von $k$ [exponentiell](#Exponentialverteilung) verteilten Zufallsvariablen.

![](erlang_k.png)

- Dichtefunktion $f(x) = \left\{ \begin{array}{}\dfrac{\left(\lambda x\right)^{k-1}}{\left(k-1\right)!}\cdot \lambda \cdot e^{-\lambda x} & x \geq 0 \\ 0 & x < 0 \end{array}\right.$
- Verteilungsfunktion $F(x) = \left\{\begin{array}{} 1-e^{-\lambda x } \cdot \sum_{0\leq i < k} \frac{\left(\lambda x\right)^i}{i!} & x \geq 0 \\ 0 & x < 0\end{array}\right.$
- Range $[0, \infty)$
- $E[X] = \frac{k}{\lambda}$
- $VAR[X] = \frac{k}{\lambda^2}$
- $c_\text{var} = \frac{1}{\sqrt{k}}$ 
- Mode $\frac{k-1}{\lambda}$
- Erzeugung durch [Inversion](#Inversion)
  $U_i \sim U(0,1), X = \sum_{0 \leq i < k} - \frac{1}{\lambda} \cdot \ln(U_i) = - \frac{1}{\lambda} \ln \left(\prod_{0\leq i < k} U_i \right)$


> [!Tip] Intuition
> Währen die Erlang-K Verteilung als Summe von mehreren Zufallsvariablen durch ein “In Reihe Schalten” gedacht werden kann existiert auch die “Parallelschaltung”.
> In der [Hyperexponentialverteilung](#Hyperexponentialverteilung) wird für jeden generierten Wert zufällig eine [Exponentialverteilung](#Exponentialverteilung) ausgewählt, die diesen Ausgabewert alleine bestimmt.

## Hyperexponentialverteilung
Die Zufallsvariable $X \sim H(\lambda_i, p_i, 0\leq i < k)$ ist hier eine Kombination von $k$ einzelnen exponentialverteilten Zufallsvariablen.

![](hyperexponential.png)

Dabei wird die exponentialverteilte Zufallsvariable $i$ mit einer Wahrscheinlichkeit von $p_i$ als Ausgabe der Hyperexponentialverteilung ausgewählt. 
![](Pasted%20image%2020261101102959.png)

Die Kenngrößen sind somit die mit $p$ gewichteten Mittelwerte der Kenngrößen aus den Exponentialverteilungen.
- Verteilungsdichtefunktion $f(x) = \sum_{0 \leq i < k} p_i \cdot \lambda_i \cdot e^{-\lambda_i \cdot x}$ 
- Verteilungsfunktion $F(x) = 1 - \sum_{0 \leq i < k} p_i \cdot e^{\lambda_i  \cdot x}$ 
- Range $[0, \infty)$
- $E[X] = \sum_{0 \leq i < k} \frac{p_i}{\lambda_i}$ 
- [Variationskoeffizient](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Variationskoeffizient) sehr komplex, nachschlagen.
- Erzeugung durch Komposition
	1. Erzeuge Zufallszahlen $U_1, U_2$ 
	2. Bestimmen der zu verwendenden Exponentialverteilung
	   $i = \min\left(m : \sum_{0 \leq j < m} p_j \geq U_1\right)$
	3. Verwende $U_2$ zur Erzeugung von $X \sim \exp(\lambda_i)$ 
  $X = \left\{ \begin{array}{}X_0 \sim \exp(\lambda_0) & \text{with probaility } p_0 \\ \vdots & \vdots \\ X_{k-1} \sim \exp(\lambda_{k-1}) & \text{with probaility } p_{k-1} \end{array}\right.$

## Vergleich
  ![](ComparisonOfContinousDistributions.png)

Alle Funktionen besitzen einen Wertebereich von $[0,\infty)$ und konvergiergen für $\lim_{x \to \infty}$ gegen $0$. 
Ebenfalls ist der Mittelwert aller gezeichneten Funktionen exakt $1$.

## Normalverteilung
Siehe Artikel zu [Normalverteilung](Normalverteilung.md)

- Verteilungsfunktion $f(x) = \frac{1}{\sqrt{2 \cdot \pi \cdot \sigma^2}}\cdot e^{-\left(\frac{\left(x - \mu\right)^2}{2 \sigma}\right)}$ 
- Range $(-\infty, \infty)$ 
- $E[X] =\mu$
- $VAR[X] = \sigma^2$
- Erzeugung durch [Accept Reject Methode](03%20Verteilungsfunktionen.md#Accept%20Reject%20Methode)
  1. Bestimmung von $U_1, U_2$, wobei die beiden Variablen [stochastisch unabhängig](Bedingte%20Wahrscheinlichtkeit.md#Stochastische%20Unabhängigkeit) sein müssen.
  2. $V_i = 2U_i -1$ 
  3. $W = V_1^2 + V_2^2$
  4. Falls $W \leq 1$ 
	  - Accept
	  - $Y = \sqrt{\dfrac{-2 \ln W}{W}}$ 
	  - Man erhält zwei normalverteilte Werte $X_1 = V_1 \cdot Y$ und $X_2 = V_2 \cdot Y$
  5. Sonst Reject
	  - Man erhält keinen neuen Wert und versucht in einer nächsten Iteration erneut.
