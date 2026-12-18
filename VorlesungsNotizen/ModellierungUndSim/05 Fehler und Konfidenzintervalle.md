---
course: "[[Modellierung und Simulation 1]]"
lecture: "5"
source: https://unitc-my.sharepoint.com/personal/iinme01_cloud_uni-tuebingen_de/_layouts/15/stream.aspx?id=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FVideos%2FMuS%5F3%2D3%5F4%2D1%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Eb5beceeb%2D6de2%2D479e%2D950f%2Dfe232a44970b
date: 2026-11-08
tags:
  - lecture
---
# Zentraler Grenzwertsatz
Seien $X_1, \dots, X_n$ IID beliebig verteilte Zufallsvariablen mit [Mittelwert](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirischer%20Mittelwert) $E[X]$ und [Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Varianz) $\text{VAR}[X]>0$ 

Der Mittelwert von diesen $n$ Zufallsvariablen ist für ausreichen große $n$ [normalverteilt](Normalverteilung.md#Die%20Gauß'sche%20Normalverteilung) mit Mittelwert $E[X]$ und Varianz $\dfrac{\text{VAR}[X]}{n}$.


# Konfidenzintervalle für Mittelwerte
Betrachtet wird der [Empirischer Mittelwert](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirischer%20Mittelwert) $\overline{X}(n)$ und die [Empirische Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirische%20Varianz) $S^2(n)$ aus einer Stichprobe mit $n$ Elementen.

Es gilt $\text{VAR}[X] \approx S^2(n)$ und somit für den transformierten Stichprobenmittelwert
$$
Z_n \approx \frac{\overline{X}(n) - E[X]}{\sqrt{\dfrac{S^2(n)}{n}}}
$$
Für hinreichend große $n$ gilt für den transformierten Stichprobenmittelwert:
$$
P(-z_{1-\frac{\alpha}{2}} \leq z_n \leq z_{1-\frac{\alpha}{2}}) \approx 1-\alpha
$$
![](ConfidenceInterval.png)

Wobei mit $z_{1-\frac{\alpha}{2}}$ das $1-\frac{\alpha}{2}$-[Quantil](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#p-Quantil) der [Standardnormalverteilung](Normalverteilung.md#Die%20Standardnormalverteilung) gemeint ist.

Somit kann ausgesagt werden dass der transformierte Mittelwert $Z_n$ mit einer statistischen Sicherheit von $1-\alpha$ im eingezeichneten Intervall liegt.

In der Regel ist die Problemstellung jedoch umgekehrt.
Es soll aus einer vorliegenden Stichprobe eine Aussage über $E[X]$ getroffen werden.

Durch Einsetzen der Definition für $Z_n$ und Umformung der obigen Gleichung ergibt sich der [Erwartungswert](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Erwartungswert) durch die folgenden beiden Terme beschränken.
$$
l(n, \alpha) = \overline{X}(n) - z_{1-\frac{\alpha}{2}} \cdot \sqrt{\frac{S^2(n)}{n}}
$$
Als Lower Bound $l(n, \alpha)$ und mit dem symmetrischen upper Bound $u(n, \alpha)$
$$
u(n, \alpha) = \overline{X}(n) + z_{1-\frac{\alpha}{2}} \cdot \sqrt{\frac{S^2(n)}{n}}
$$

Das [Intervall](Intervalle%20und%20Mengen.md#Intervalle) $[l(n,\alpha), u(n,\alpha)]$ wird `Konfidenzintervall` oder `Vertrauensintervall` genannt.
Die Wahrscheinlichkeit dass der echte Erwartungswert in diesem Intervall liegt, beträgt $1-\alpha$.
Diese Wahrscheinlichkeit wird auch `Konfidenzniveau` und $\alpha$ als `Signifikanzniveau` bezeichnet.

Der Wurzelterm $\sqrt{\frac{S^2(n)}{n}}$ wird `Standardfehler` (eng. `standard error`) genannt.

## Sonderfall bei kleinem Stichprobenumfang
Für kleine Stichprobenumfänge mit $n$ Elementen nimmt man das $1-\frac{\alpha}{2}$-Quantil $t_{n-1, 1-\alpha/2}$ der [Student-t Verteilung](08%20Unüberwachtes%20Lernen.md#^3ea6b8)  mit $n-1$ Freiheitsgraden zur Berechnung des Konfidenzintervalls.

Ihre [Verteilungsdichtefunktion](Zufallsvariablen.md#Definition%20Diskrete%20ZV) lautet:
$$
f_{n-1}(t) = \frac{1}{\sqrt{\left(n-1\right) \cdot \pi}} \cdot \frac{\Gamma\left(\frac{n}{2}\right)}{\Gamma\left(\frac{n-1}{2}\right)} \cdot \left(1 + \frac{t^2}{n-1} \right)^{-\dfrac{n}{2}}
$$

Die Student-t Verteilung konvergiert für $n \to \infty$ gegen die [Standardnormalverteilung](Normalverteilung.md#Die%20Standardnormalverteilung).
Sie ist generell flacher und hat eine größere [Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Varianz).

Falls die Zufallsvariablen $X_1, \dots, X_n$ normalverteilt sind, ist das Konfidenzintervall exakt.

Je [schiefer](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Schiefe) die Verteilung der Stichprobenwerte ist, desto kleiner ist der Prozentsatz der Konfidenzintervalle, die den wahren Wert $E[X]$ tatsächlich beinhalten.

Das Konfidenzintervall wird auch als `Student-t-Vertrauensintervall` bezeichnet.


# Konfidenzintervalle für Wahrscheinlichkeiten
Für ein Merkmal $A$  soll die Eintrittswahrscheinlichkeit $\hat{p}$ simulativ ermittelt werden.
Wenn bei $n$ Versuchen $k$ das Merkmal aufweisen, so ist die empirische Wahrscheinlichkeit 
$$
\hat p = \frac{k}{n}
$$
Wie [hier gezeigt](#Konfidenzintervalle%20für%20Mittelwerte) kann man die Konfidenzintervalle zu der gesuchten Wahrscheinlichkeit berechnen indem man Konfidenzintervalle zum empirischen Mittelwert von $n$ [Bernoulli Versuchen](04%20Diskrete%20Verteilungen.md#Bernoulli%20Verteilung) mit Hilfe der [empirischen Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirische%20Varianz) bestimmt.

Ziel im folgenden ist es, die Wahrscheinlichkeit zu bestimmen, ohne dabei die [empirische Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirische%20Varianz) bestimmen zu müssen.
Idee ist die Annahme, dass die Anzahl der Elemente mit dem gesuchten Merkmal [Binomialverteilt](04%20Diskrete%20Verteilungen.md#Binomialverteilung) ist.
$$
Y = \hat p = \frac kn = \frac{\text{binom}(n,p)}{n}
$$
Der Erwartungswert $E[Y]$ ist dabei der gesuchte Parameter $p$ einer binomialverteilung.
$$
\text{VAR}[Y] = \frac{p \cdot (1-p)}{n}
$$
$Y$ ist für große $n$ annähernd normalverteilt.
$\hat p$ ist der Schätzwert für $p$.

Somit ist der normierte Schätzfehler approximativ [standardnormal-verteilt](Normalverteilung.md#Die%20Standardnormalverteilung)
$$
\dfrac{\hat p - p}{\sqrt{\dfrac{\hat p \cdot (1 - \hat p)}{n}}} \sim N(0,1)
$$

Das approximative Konfidenzintervall lässt sich analog zu den [Konfidenzintervallen für Mittelwerte](#Konfidenzintervalle%20für%20Mittelwerte) mit der statistischen Sicherheit $1-\alpha$ bestimmen.
$$
\left[\hat p - z_{1 - \alpha / 2} \cdot \sqrt{\dfrac{\hat p \cdot (1 - \hat p)}{n}}, \quad \hat p + z_{1 - \alpha / 2} \cdot \sqrt{\dfrac{\hat p \cdot (1 - \hat p)}{n}} \;\right]
$$

# Fehlerbalken
4.7
# Boxplots
# Achsenskalierung
## Darstellen von Exponentiellem Wachstum
## Darstellen von Logarithmischem Wachstum
## Darstellen von Polynomiellem Wachstum
## Darstellen von Linearem Wachstum
4.9


# Statistische Grundlage (Part 2)
## Kovarianz
$$
\text{Cov}[X,Y] = E\left[\left(X - E[X]\right)\right] \cdot E\left[\left(Y - E[Y]\right)\right] = E\left[X \cdot Y\right] - E[X] \cdot E[Y]
$$
Für [stochastisch unabhängige](Stochastisch%20unabhängige%20Zufallsvariablen.md#Definition%20Stochastische%20Unabhängigkeit) [Zufallsvariablen](Zufallsvariablen.md) ist die Kovarianzfunktion immer $=0$.
Das invers gilt nicht, es kann aus einem Wert von $0$ nicht auf unabhängigkeit geschlossen werden.


> [!NOTE]- Gegenbeispiel
> Sei $X$ eine diskrete ZV mit den gleichwahrscheinlichen Ergebnissen $-2, -1, 1, 2$. Sei $Y=X^2$. 
> $X$ und $Y$ sind offensichtlich nicht unabhängig, aber sie sind unkorreliert. 
> $$
> E[X] = 0 \qquad \frac{1}{4}(-2\cdot 4 - 1 \cdot 1 + 1 \cdot 1 + 2 \cdot 4) - 0 \cdot E[Y] = 0
> $$ 

## Korrelation
Die Korrelation ist mittels [Kovarianz](#Kovarianz) und [Varianz](Zufallsvariablen.md#Varianz) definiert.
$$
\text{Cor}[X,Y] = \frac{\text{Cov}[X,Y]}{\sqrt{\text{VAR}[X] \cdot \text{VAR}[Y]}}
$$
Die Funktion beschreibt, wie stark zwei Zufallsvariablen gleichzeitig von ihrem [Mittelwert](Folgen.md#Arithmetisches%20Mittel) abweichen.

Für die Spezialfälle $X = Y$ und $X = -Y$ gilt:
$$
Y = X \Rightarrow \text{Cor}[X,Y] = 1 \\
Y = -X \Rightarrow \text{Cor}[X,Y] = -1 \\
$$
Ein Positiver Wert drückt aus, dass gleichzeitige Abweichungen vom Mittelwert dazu tendieren, das selbe Vorzeichen zu haben.
Für negative Werte kann analog geschlossen werden, dass gleichzeitige Abweichung dazu neigen verschiedene Vorzeichen zu besitzen.

## Empirische Bestimmung der Kovarianz 
Im Zeitdiskreten Fall gilt:
$$
\overline{\text{Cov}}[X,Y] = \frac{1}{n-1} \sum_{0 \leq i < n} \left(X_i - \overline{X} \left(n\right)\right) \cdot \left(Y_i - \overline{Y}\left(n\right)\right)
$$

Für den Zeitkontinuierlichen Fall gilt analog:
$$
\overline{\text{Cov}}[X,Y] = \frac{1}{T} \int_0^T \left(X_i\left(t\right) - \overline{X} \right) \cdot \left(Y_i\left(t\right) - \overline{Y}\right) \, dt
$$
## Empirische Bestimmung der Korrelation
Die [empirische bestimmte Kovarianz](#Empirische%20Bestimmung%20der%20Kovarianz) wird durch die Varianz geteilt um den normierten Wert zu erhalten
$$
\overline{COR}[X,Y] = \frac{\overline{COV}[X,Y]}{\sqrt{S^2[X] \cdot S^2[Y]}}
$$

## Autokovarianz
Auch `Lag` genannt.
Diese Größe beschreibt wie sehr aufeinanderfolgende Werte der selben Zeitreihe variieren.
Sie berechnet sich als die [Kovarianz](#Kovarianz) der Zeitreihe selbst und einer um das lag verschobene Kopie.

Die Autokovarianz $C_i$ eines stochastischen Prozesses $X_i$ mit Abstand $j$ ist definiert als 
$$
	C_i = \overline{\text{COV}}[X,Y] \qquad \text{Mit} \; Y_i = X_{i+j}
$$

$$
\widehat{C}_j(n) = \frac{1}{n-j} \sum_{0 \leq i < n-j} \left[ X_i - \overline{X} \right]\left[X_{i+j} - \overline{X}\right]
$$
Eine ähnliche Definition mit einem anderen Vorfaktor exisitiert. Diese hat angenehmere analytische Eigenschaften.


> [!Tip] Verwendete Formel
> Für die Vorlesung MuS 1 wird die erste Definition mit dem Vorfaktor $\frac{1}{n-j}$ verwendet


$$
\widehat{C}_j(n) = \frac{1}{n} \sum_{0 \leq i < n-j} \left[ X_i - \overline{X} \right]\left[X_{i+j} - \overline{X}\right]
$$
Für den zeitkontinuierlichen Fall existiert eine analoge Definition
$$
\widehat{C}_u(T) = \frac{1}{T} \int_0^{T-u} \left[ X(t+u) - \overline{X} \right]\left[X(t) - \overline{X}\right] \, dt
$$
## Autokorrelation
Durch Normierung wird die [Autokovarianz](#Autokovarianz) zur Autokorrelation.
$$
p_j(n) = \frac{\widehat{C}_j(n)}{S^2(n)}
$$

> [!Warning] Genauigkeit der Kenngrößen
> Die [Autokovarianz](#Autokovarianz) und [Autokorrelation](#Autokorrelation) sind nicht erwartungstreu. Bei größer werdendem betrachteten Abständen, werden die Ergebnisse schlechter.
> 
> Generell ist die Berechnung dieser Kenngrößen nur sinnvoll, wenn $j << n$ also die Anzahl der Werte die Länge des Lags deutlich übersteigt.


# Auswertung von Simulationen
> [!Missing] Video 5_2-6_1
> [Link zum Video](https://unitc-my.sharepoint.com/personal/iinme01_cloud_uni-tuebingen_de/_layouts/15/stream.aspx?id=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FVideos%2FMuS%5F5%2D2%5F6%2D1%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Eedcf2b2c%2Dcd48%2D4748%2Dba61%2Dc991f353795b)
## Dauer von Simulationen: Benötigte Stichprobengröße

## Absoluter Fehler

## Relativer Fehler

# Terminierende Simulationen
# Nicht-Terminierende Simulationen
