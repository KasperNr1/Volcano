---
course: "[[Modellierung und Simulation 1]]"
lecture: "1"
source: https://unitc-my.sharepoint.com/personal/iinme01_cloud_uni-tuebingen_de/_layouts/15/stream.aspx?id=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FVideos%2FMuS%5F1%2D1%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E54e6bacd%2D1a3f%2D4f46%2Dbbc0%2D24b2f0a32a91
date: 2026-10-18
tags:
  - lecture
---
# Verteilungen
## Exponentialverteilung
Beschreibt oft die Länge von zufälligen Zeitintervallen (Wie die Dauer zwischen zwei Anrufen) in Abhängigkeit von der erwarteten Anzahl $\lambda$ pro Zeiteinheit. Der Mittelwert $\mu$ der Verteilung ist dabei der Kehrwert $\frac{1}{\mu} = \lambda$.
$$
\text{Exp}(\lambda) = f_\lambda(x) = \left\{ \begin{array}{ll} \lambda e ^{-\lambda x} & x \geq 0 \\ 0 & x <0\end{array}\right.
$$

### Visualisierung
Durch die exponentiell abnehmende Wahrscheinlichkeit größerer Werte ergibt sich folgende [Dichtefunktion](Zufallsvariablen.md#Definition%20Diskrete%20ZV). Dabei ist $f(0) =\lambda$ und somit auch einzelne Werte über $1$ möglich. Durch die Normierungseigenschaft verläuft der Rest der Kurve deutlich flacher.

![](https://thumb.wikimedia.org/wikipedia/commons/thumb/a/af/ExpDichteF.svg/960px-ExpDichteF.svg.png?utm_source=de.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail)

Die [Verteilungsfunktion](Zufallsvariablen.md#Definition%20Verteilungsfunktion) verläuft entsprechend
![](https://thumb.wikimedia.org/wikipedia/commons/thumb/b/ba/ExpVerteilungF.svg/960px-ExpVerteilungF.svg.png?utm_source=de.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail)

### Rechenregeln
Seien beispielsweise 2 Telefonate mit exponentialverteilter Dauer und Parameter $\mu$ gegeben.

Wie hoch ist die Wahrscheinlichkeit, für ein einzelnes der Telefonate `höchstens` $t$ Sekunden zu dauern?

Diese Frage kann durch die Definition der Verteilungsfunktion leicht beantwortet werden.
$$
P(X \leq t) = F(t) = 1 - e^{-\mu t}
$$
---
Wie Hoch ist die Wahrscheinlichkeit, dass `der kürzere` von beiden Anrufen `höchstens` $t$ Sekunden dauert?

Die Aussage lässt sich durch das Gegenereignis formulieren und ist identisch zur Wahrscheinlichkeit, dass nicht beide Anrufe länger als $t$ Sekunden andauern.
Die Verteilung des Gegenereignisses wird auch als `Komplementäre Verteilung` $F^C(t)$ bezeichnet.
$$
F^C(t) = 1 - F(t) = 1 - (1 - e^{-\mu t}) = e^{-\mu t}
$$
Also gilt für das Ergebnis:
$$
P(\min(A_1, A_2) \leq t) = 1 - P(A_1 > t) \cdot P(A_2 > t)
$$
Da $P(A > t) = P^C(A \leq t)$ gilt, kann der Ausdruck beschrieben werden durch:
$$
1 - F^C(A_1 \leq t) \cdot F^C(A_2 \leq t) = 1 - (e^{-\mu t})^2 = 1 - e^{-2\mu t}
$$

---
Wie hoch ist die Wahrscheinlichkeit, dass das `längere` der beiden Telefonate `höchstens` $t$ Sekunden andauert?

Da in diesem Fall beide Telefonate unabhängig sind, ist die Kombination in der beide Anrufe kürzer als $t$ sind, leicht zu berechnen.
$$
P(\max(A_1, A_2) \leq t) = P(A_1 \leq t) \cdot P(A_2 \leq t) = \left(1 - e^{-\mu t}\right)^2
$$

## Geometrische Verteilung
Anzahl Fehlversuche bis ein Erfolg eintritt

> [!Info] Verschobene Geometrische Verteilung
> Ist nur um 1 verschoben, somit wird die Anzahl der Versuche bis zum Erfolg, inklusive des Erfolgsversuch beschrieben.


#  Summe zweier Zufallsvariablen
Convolution, auf deutsch auch "Faltung” genannt ist eine wichtige Art um zwei Funktionen $f$ und $g$ zu einer neuen Funktion $f * g$ zu kombinieren.

> [!Info]- Notation
> Der Stern $*$ ist dabei ein Operator der speziell für Convolutions verwendet wird


Dabei kann beispielsweise eine Verteilung dargestellt werden, die die Summe zweier [Zufallsvariablen](Zufallsvariablen.md#Definition%20Zufallsvariable) beschreibt.

Die Dichtefunktion der Summe $X$ von $X_1$ und $X_2$ kann dargestellt werden als:
$$
P(X=i) = x(i) = \sum_j x_1(j) \cdot x_2(i-j) = (x_1 * x_2)(i)
$$
Für stetige Werte wird die Summe entsprechen durch ein [Integral](Integrale%20&%20Rotationskörper.md) ersetzt.
$$
a(t) = \int_{-\infty}^{\infty} a_1(\tau) \cdot a_2(t-\tau) = (a_1 * a_2)(t)
$$

# Differenz zweier Zufallsvariablen
Die Verteilung der Differenz zweier Zufallsvariablen berechnet sich sehr änlich zur [Summe zweier Zufallsvariablen](#Summe%20zweier%20Zufallsvariablen), jedoch ist der Aufbau nicht identisch zur Convolution.
Die Verteilung von $X = X_1 -X_2$ berechnet sich:
$$
P(X=i) = x(i) = \sum_j x_1(i+j) \cdot x_2(j)
$$

> [!Question] Unterschied Faltung
> Der Term könnte auch mit $x_2(j-i)$ dargestellt werden, wodurch der Unterschied leichter sichtbarer wäre.

Der Fall mit stetigen Werten ist analog aufgebaut.

# Rechenbeispiel Krankenhaus
Die Zeit $A$ zwischen zwei Notfällen und die Zeit $B$ um einen Notfall zu behandeln seien verteilt mit folgenden Wahrscheinlichkeiten:

| A   | P(A) | B   | P(B) |
| --- | ---- | --- | ---- |
| 1   | 0,3  | 0,5 | 0,5  |
| 2   | 0,3  | 1,5 | 0,3  |
| 3   | 0,4  | 2,5 | 0,2  |

Wie Hoch ist nun die Wahrscheinlichkeit dass ein neuer Patient eintrifft, bevor der letzte behandelt wurde?
$$
P(A<B) = \sum_i P(A=i) \cdot P(B>i)) = 0.3 \cdot \underbrace{(0.3+0.2)}_\text{B > 1 = A[0]} + 0.3 \cdot \underbrace{0.2}_\text{B > 2} + 0.4 \cdot 0 = 0.21
$$

# Statistische Kenngrößen
## Erwartungswert
Sei $A$ eine Zufallsvariable mit der Verteilungsdichtefunktion $a(t)$
Der Erwartungswert der Zufallsvariable entspricht dem mit den Wahrscheinlichkeitswerten gewichteten Mittelwert der Zufallsvariablen.
$$
E[A] = \int_{-\infty}^{\infty} t \cdot a(t) \; dt
$$
## Momente
### Gewöhnliche Momente
Der [Erwartungswert](#Erwartungswert) wird auch als `erstes Moment` der Zufallsvariablen bezeichnet.

Die Definition lässt sich zum $k$-ten `gewöhnlichen Moment` verallgemeinern, indem der Exponent der Werte erhöht wird.
Es ergibt sich
$$
m_k = E[A^k] = \int_{-\infty}^{\infty} t^k \cdot a(t) \; dt
$$
### Zentrale Momente
Ähnlich zu den [Gewöhnliche Momenten](#Gewöhnliche%20Momente) sind auch die `zentralen Momente` definiert.
Unterschied ist dass hier jeweils der Erwartungswert der Differenz der Zufallsvariable zu ihrem Mittelwert berechnet wird.

$$
\mu_k = E[(A-m_1)^k] = \int_{-\infty}^{\infty} (t-m_1)^k \cdot a(t) \; dt
$$

> [!Warning] Mittelwert als Zentrales Moment
> Der Mittelwert ist nicht identisch zum ersten zentralen Moment.
> Das 1-te Zentrale Moment ist stets $0$. Der Mittelwert hingegen ist das erste [Gewöhnliche Moment](#Gewöhnliche%20Momente).
> $$
> \mu_1 = E[(X - \mu)^1] = E[X - \mu] = E[X] - E[\mu] = \mu - \mu = 0
> $$
> 
> Das $0$-te Zentrale Moment ist ebenfalls trivial und stets $1$.

#### Varianz
Das $2$-te [Zentrale Moment](#Zentrale%20Momente) hat den Name `Varianz`.
Sie kann aufgrund der [Skalierungseigenschaften](#Skalierungseigenschaften) wie folgt aus dem ersten und dem zweiten [Gewöhnlichen Moment](#Gewöhnliche%20Momente) einer Variable berechnet werden.
$$
\begin{align}
\text{VAR}[A] = \mu_2 &= E[(A - m_1)^2] \\
&= E[A^2 - 2m_1\cdot A + m_1^2] \\
&= E[A^2] - E[2m_1] \cdot E[A] + E[m_1^2] \\
&= E[A^2] - 2 \cdot E[m_1] \cdot E[A] + E[m_1^2] \\
&= m_2 - 2 \cdot m_1 \cdot m_1 + m_1^2 \\
&= m_2 - m_1^2
\end{align}
$$

#### Standardabweichung
Ist definiert als die Quadratwurzel der [Varianz](#Varianz) und wird meißt mit dem Symbol $\sigma$ notiert.
$$
\sigma_A = \sqrt{\text{VAR}[A]}
$$

## Variationskoeffizient
Beschreibt das Verhältnis aus [Standardabweichung](#Standardabweichung) und [Erwartungswert](#Erwartungswert).
Die Größe ist dimensionslos und beschreibt die Schwankung der Zufallsgröße.
$$
c_{\text{var}}[A] = c_A = \frac{\sigma_A}{m_1} = \frac{\sqrt{\text{VAR}[A]}}{E[A]}
$$
Um Division durch $0$ zu vermeiden, muss die Variable positiv sein. Das Verhältnis der beiden Kenngrößen ändert sich nicht, wenn zur Berechnung des Koeffizienten eine konstante Verschiebegröße zu allen Werten addiert wird.

## Schiefe
$$
\upupsilon_A = \frac{E\left[\left(A-E\left[A\right]\right)^3\right]}{\sigma^{3}_{A}}
$$
Bei einer symmetrischen Verteilung ist $\upupsilon_A=0$.
Für negative Werte $\upupsilon_A<0$ ist die Verteilung Linksschief, bei positiven $\upupsilon_A>0$ Rechtsschief.

![](Skewness.png)

Die blaue Linie zeigt eine symmetrische [Normalverteilung](Normalverteilung.md), die Rote jeweils eine Schiefe Verteilung.

## Skalierungseigenschaften
Seien $A$ und $B$ Zufallsvariablen und $b$ ein [Skalar](11%20Deep%20Learning.md#Tensoren).
Dann gilt für die davon Abgeleitete Zufallsvariable $C$:
- $C = b\cdot A$ 
	- $E[C] = b \cdot E[A]$
	- $\text{VAR}[C] = b^2 \text{VAR}[A]$

- $C = A + B$
	- $E[C] = E[A] + E[B]$
	  (Gilt Immer)
	- $\text{VAR}[C] = \text{VAR}[A] + \text{VAR}[B]$ 
	  (Gilt nur falls $A$ und $B$ [unabhängig](Stochastisch%20unabhängige%20Zufallsvariablen.md#Definition%20Stochastische%20Unabhängigkeit) sind)


## p-Quantil
Das p-Quantil ($t_p$ oder $Q_p$) beschreibt die Grenze, bei der genau der Anteil $p$ der Verteilung unterhalb dieser Grenze liegt.
![](Quartile.png)

Das Quartil ist also ein [Infimum](09%20Basics%20of%20Calculus.md#Minima%20and%20Maxima) und wird auch als Invers der Verteilung bezeichnet.
$$
t_p = \inf_{t \in \mathbb{R}} (A(t) \geq p) := A^{-1}(p) \qquad \text{für p} \; (0 < p < 1)
$$

> [!NOTE] Umkehrung
> Eine Echte Umkehrung ist nur bei kontinuierlichen Zufallsvariablen möglich, da nur hier die Funktion $A(t)$ [Bijektiv](Gruppen%20Ringe%20und%20Körper.md#Bijektiv) ist.

Eine Anwendung von Quantilen ist die Bewertung von Systemen bezüglich Ausreißender Werte.
So kann definiert sein dass das System einen Grenzwert $G$ einhält, wenn $99,9\%$ aller Werte kleiner sind als $G$.
Somit muss $t_{0,999} < G$ gelten.

### Besondere Quantile
Das $0,5$ Quantil heißt `Median`.
Es beschreibt den Wert, bei dem $50\%$ aller Zufallswerte größer und exakt $50\%$ der Werte kleiner sind als diese Grenze.
Der Median kann in machen Verteilungen aussagekräftiger sein als der [Mittelwert](#Erwartungswert), da er nicht durch einzelne Ausreißer verfälscht wird.

Das $0,25$ und $0,75$ Quantil wird `unteres` $Q_1$ oder `oberes Quartil` $Q_3$ genannt

Die `interquartile Range` auch `IQR` ist eine besondere Metrik die sich aus den Quartilen berechnet. Sie gibt an, wie breit die mittleren $50\%$ einer Verteilung gestreut sind.
$$
\text{IQR} = Q_3 - Q_1
$$
Beispielsweise bei [Boxplots](05%20Konfidenzintervalle%20und%20Darstellung.md#Boxplots) wird diese Range verwendet um Ausreißer von einer breiten Streuung zu unterscheiden.

## Modus
Der Modus ist der Wert einer Verteilung, mit der höchsten Eintrittswahrscheinlichkeit.
Bei der [Normalverteilung](Normalverteilung.md#Die%20Gauß’sche%20Normalverteilung) fallen Modus und [Erwartungswert](#Erwartungswert) auf den Mittelpunkt, da die Verteilung [symmetrisch](#Schiefe) ist.

Beispielsweise an einem Glücksspiel lässt sich der Unterschied gut darstellen
$$
\begin{array}{rl}
99\% & 0 \\
1\% & 100
\end{array}
$$
Mit einer Wahrscheinlichkeit von $99\%$ gewinnt man $0$, somit ist $0$ der häufigste Wert und damit der Modus der Verteilung.

Der Erwartungswert ist $0.01 * 100 = 1$, also ein Wert der so nie eintreten kann. 

# Statistische Größen von Stichproben
Wenn Stichproben vorhanden sind lassen sich die [Statistischen Kenngrößen](#Statistische%20Kenngrößen) mit den bisherigen Methoden nicht berechnen, da diese eine Verteilung voraussetzen.

## Allgemeine Empirische Momente
Für zeitdiskrete Prozesse gilt:
$$
\overline{X^k}(n) = \frac{1}{n} \sum_{0 \leq i < n} X_i^k
$$

Und Für Zeitkontinuierliche:
$$
\overline{X^k}(T) = \frac{1}{T} \int_{0}^T X(t)^k \; dt
$$

## Empirischer Mittelwert
Entspricht dem [ersten allgemeinen empirischen Moment](#Allgemeine%20Empirische%20Momente)
$$
\overline{X} = \overline{X^1}
$$

## Empirische Varianz
Für diskrete Prozesse
$$
S^2(n) = \frac{1}{n-1} \cdot \sum_{0 \leq i < n} \left(X_i - \overline{X}\right)^2 = \frac{1}{n-1} \cdot \left(\overline{X^2} - \overline{X^1}\right)^2
$$

> [!Danger] Vorfaktor
> Der Faktor $\dfrac{1}{n-1}$ ist wichtig. Wählt man $\dfrac1n$ werden die Ergebnisse zu klein.
> 
> ![](Varianztreue.png)
> 
> Das liegt daran, dass ein bekannter Mittelwert aus $n$ Werten den Wert $x_n$ festnagelt. Es können also nur die ersten $n-1$ Werte beliebig gewählt werden, um einen gegebenen Mittelwert einzuhalten.

Und für zeitkontinuierliche Prozesse
$$
S^2(T) = \frac{1}{T} \cdot \int_{0}^T \left(X(t) - \overline{X}\right)^2 = \overline{X^2} - \overline{X^1}^2
$$

## Empirische Schiefe
$$
\hat{\nu} = \frac{\overline{\left(X - \overline{X}\right)^3}}{\left(S^2\right)^{\frac{3}{2}}} 
= \frac{n}{(n-1) \cdot (n-2)} \cdot \sum_{i=0}^n \left(\frac{(X_i - \overline{X})}{\sqrt{S^2}}\right)^3
$$
[Siehe Wikipedia](https://de.wikipedia.org/wiki/Schiefe_(Statistik)) 

# Messobjekte in Simulationen
Um auch bei langen Simulationen die Momente effizient zu berechnen werden nicht alle einzelnen Werte gespeichert.
Es wird lediglich die Zahl der Werte $n$ und die Summe der Potenzierten Werte $\sum x_i^k$ für jedes Moment gehalten.

Auch für Zeitkontinuierliche Messwerte sollen Kenngrößen effizient ermittelt werden können. Etwa wie die im Beispiel gezeigte Warteschlangenlänge zu jedem Zeitpunkt.
![](TimeContinuousQueueLength.png)

Dabei wird jeder Zeitpunkt $t$ notiert zu dem sich der Zustand verändert, zusammen mit dem Zustand $X_t$.

Initialisiert wird die Messung mit dem Startzeitpunkt $t_\text{start} = t_0$ und dem letzten gemessenen Zeitpunkt $t_\text{stop} = t_0$.
$X_\text{last} = X_0$.

Zu jeder Zustandsänderung bei Zeitpunkt $t_i$ wird die Summe und die letzen Werte aktualisiert.
$$
\Sigma^k = \Sigma^k + (X_\text{last})^k \cdot (t_i - t_\text{last})
$$
$$
X_\text{last} = X_i \qquad t_\text{last} = t_i
$$

Zum Ende der Simulation im Zeitpunkt $t$ wird schließlich die Endzeit festgestellt und erst danach ein letzter Wert zur Summe addiert.
$$
t_\text{stop} = t
$$
$$
\Sigma^k = \Sigma^k + (X_\text{last})^k \cdot (t_\text{stop} - t_\text{last})
$$

Nun können mit diesen Summen die [Momente](#Momente) bestimmt werden.
$$
\overline{X^k} = \frac{\Sigma^k}{t_\text{stop} - t_\text{last}}
$$


> [!Question] Und was ist mit stetigen Werten bei zeitkontinuierlichen Prozessen?
> Falls die Systemzustände ebenfalls stetig sind, so werden sie in diskrete Intervalle aufgeteilt.
> Die Zahl der verwendeten Intervalle bestimmt dabei die Präzision der Aussagen.
> 
> Anschließend kann wie beschrieben über die nun diskreten Zugehörigkeiten zu den Intervallen gerechnet werden




















































