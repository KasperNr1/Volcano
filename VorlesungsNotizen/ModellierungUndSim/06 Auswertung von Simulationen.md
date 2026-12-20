---
course: "[[Modellierung und Simulation 1]]"
lecture: "6"
source: https://unitc-my.sharepoint.com/personal/iinme01_cloud_uni-tuebingen_de/_layouts/15/stream.aspx?id=%2Fpersonal%2Fiinme01%5Fcloud%5Funi%2Dtuebingen%5Fde%2FDocuments%2FTeaching%2DGITs%2Fmodellierung%5Fund%5Fsimulation%2FOnline%2FVideos%2FMuS%5F5%2D2%5F6%2D1%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Eedcf2b2c%2Dcd48%2D4748%2Dba61%2Dc991f353795b
date: 2026-11-15
tags:
  - lecture
---
# Dauer von Simulationen: Benötigte Stichprobengröße
Die durch Simulation gewonnen Messwerte können verwendet werden um [Konfidenzintervalle für Mittelwerte](05%20Konfidenzintervalle%20und%20Darstellung.md#Konfidenzintervalle%20für%20Mittelwerte) zu berechnen die mit einem Konfidenzniveau von $1 - \alpha$ den echten Erwartungswert enthalten.

Für kleine Konfidenzintervalle benötigt man jedoch sehr viele Messwerte.
Im folgenden soll bestimmt werden, wie lange simuliert werden muss um eine hinreichend genaue Schätzung für den Mittelwert zu erhalten

Eine Herangehensweise ist die Kontrolle durch den [Absoluten Fehler](#Absoluter%20Fehler) bzw. den [Relativen Fehler](#Relativer%20Fehler) des Konfidenzintervalls.

## Absoluter Fehler
Sei $\overline{X}(n)$ der [geschätzte](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirischer%20Mittelwert) und $\mu$ der [tatsächliche Mittelwert](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Erwartungswert).
Der Absolute Fehler der Schätzung berechnet sich als Betrag der Differenz der beiden Werte
$$
\left| \overline{X}(n) - \mu \right|
$$
Mit einer Wahrscheinlichkeit von mindestens $\alpha -1$ gilt:
- Der Wahre Mittelwert liegt im Konfidenzintervall $\left[\overline{X}(n) - \delta(n,\alpha), \quad \overline{X}(n) + \delta(n,\alpha)\right]$ 
  Dabei ist $\delta(n,\alpha)$ das $(1- \alpha / 2)$-Quantil einer [Standardnormal-](Normalverteilung.md#Die%20Standardnormalverteilung) oder [Student-t](05%20Konfidenzintervalle%20und%20Darstellung.md#Sonderfall%20bei%20kleinem%20Stichprobenumfang)-Verteilung mit $n$ Freiheitsgraden, multipliziert mit dem [Standardfehler](05%20Konfidenzintervalle%20und%20Darstellung.md#Konfidenzintervalle%20für%20Mittelwerte) des empirisch bestimmten Mittelwerts.
- Der Absolute Fehler ist kleiner als die Halblänge des Konfidenzintervalls $\delta(n, \alpha)$

Es ist möglich, einen Schätzwert zu bestimmen der die Anzahl $m$ der Notwendigen Stichproben vorgibt, damit ein absoluter Fehler von höchstens $\delta^*$ mit dem Konfidenzniveau $1-\alpha$ nicht überschritten wird.

Dabei wird angenommen, dass bereits $n$ Stichproben vorliegen und sich die Varianz aller Stichproben nicht mehr stark verändern wird. Also dass $S^2(n) \approx S^2(m)$ gilt.
$$
n_\text{min} = \min_{m \geq n} \left( t_{m-1, 1-\alpha /2} \cdot \sqrt{\frac{S^2(n)}{m}} \leq \delta^* \right)
$$

## Relativer Fehler
Der Relative Fehler (auch `Prozentfehler`) entspricht dem normierten [Absoluten Fehler](#Absoluter%20Fehler).
$$
\gamma = \left| \frac{\overline{X} - \mu}{\mu} \right| 
$$

Mit einer Wahrscheinlichkeit von $1-\alpha$ gilt:
- $\left|\overline{X}(n) - \mu \right| \leq \delta(n, \alpha)$ 
- $\left|\overline{X}(n) - \delta(n, \alpha) \right| \leq \mu$ 
- Falls das Konfidenzintervall nicht die $0$ enthält, ist der maximale Relative Fehler
$$
\gamma_\text{max} = \frac{\delta(n, \alpha)}{\left|\overline{X}(n) - \delta(n, \alpha)\right|}
\geq
\frac{\left|\overline{X} (n) - \mu \right|}{\left| \mu \right|} = \gamma
$$

Um den maximalen relativen Fehler $\gamma_\text{max}$ iterativ zu bestimmen, kann folgender Algorithmus verwendet werden:
1. Messung eines neuen Werts für die Stichprobe und Inkrementieren von $n$
2. Neue Berechnung der [empirischen Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirische%20Varianz) $S^2(n)$ und der [Fehlermarge](05%20Konfidenzintervalle%20und%20Darstellung.md#Konfidenzintervalle%20für%20Mittelwerte) $\delta(n, \alpha)$ 
3. Wiederholen bis
   $$
   \frac{\delta(n, \alpha)}{\left|\overline{X}(n)\right| - \delta(n, \alpha)} \leq \gamma_\text{max}
   $$

Ähnlich wie beim [Absoluten Fehler](#Absoluter%20Fehler) kann auch hier eine Formel aufgestellt werden, mit der sich die Anzahl der notwendigen Stichproben abschätzen lässt um einen bestimmten relativen Fehler zu erreichen
$$
n_\text{min} = \min_{m \geq n} \left( \frac{t_{m-1, 1-\alpha /2} \cdot \sqrt{\dfrac{S^2(n)}{m}}}{\left|\overline{X}(n)\right|} 
\leq \frac{\gamma_{\text{max}}}{1+\gamma_{\text{max}}}
\right)
$$

# Terminierende Simulationen
Sind alle Systeme mit einem vorgegebenen, natürlichen Ende.
Beispielsweise könnte durch Annahmen über das Modell ein zeitliches Limit existieren (8-Stunden Tag)

Auch sind Simulationen denkbar, die beim Eintreten eines bestimmten Ereignisses oder Erreichen eines Zustands beendet sind.
![](RandomWalk.png)
Etwa für einen `Random Walk` das Erreichen des Wertes $20$.

Nach diesem Ende der Simulation können unterschiedlichste Metriken ausgewertet werden.
Häufig sind:
- Anzahl bedienter Kunden pro Tag
- First Passage Time (Zeit bis ein bestimmtes Ereignis eintritt)
- Größen die während der Simulation beobachtet werden (Länge der Warteschlange, Auslastung von Servern, $\dots$)

Für die Durchführung sollte ein sinnvoller Startzustand - bzw. eine Klasse von Zuständen - gewählt werden.
Dann kann mit mehreren Simulationsläufen ein Stichprobensatz $X_1, \dots, X_n$ generiert werden.

Die Unabhängigkeit dieser Stichproben ist durch die verschiedenen Zufallszahlen während den Läufen gewährleistet.

Um Konfidenzintervalle zu konstruieren kann nach einer festen Anzahl Läufe ein Signifikanzniveau gewählt und die Intervalle berechnet werden.
Alternativ kann ein gewünschter [maximaler Fehler](#Dauer%20von%20Simulationen%20Benötigte%20Stichprobengröße) definiert, und bis zu seinem Erreichen simuliert werden.

# Nicht-Terminierende Simulationen
In vielen Systemen gibt es keine Endzustände.
Beispielsweise das Langzeitverhalten von Fabrikanlagen oder Netzwerken.

In solchen Systemen können Aussagen über das Langzeitverhalten von Größen wie
- Serverbelegung
- Auslastung
- Durchsatz
- Wartezeiten
- Verlustwahrscheinlichkeiten
- etc.
getroffen werden.

Generell ist die Anfangsphase nicht relevant da sie Verhalten zeigt das im System untypisch ist.
Gesucht sind meist Beobachtungen zu Größen im `Eingeschwungenen` System (auch `steady state distribution`) 

Wenn eine Fabrik mit einem leeren Startzustand simuliert wird, so ist die Wartezeit der ersten Produkte untypisch gering.
Mit der Simulationszeit steigt die Wartezeit, bis diese einen typischen Wert erreicht und dort stabilisiert.

Generell sind in einem solchen nicht-terminierenden System aufeinanderfolgende Stichproben oftmals [positiv korelliert](05%20Konfidenzintervalle%20und%20Darstellung.md#Korrelation).
Die bisherige Stichprobentheorie verlangt jedoch [unabhängige](Stochastisch%20unabhängige%20Zufallsvariablen.md#Definition%20Stochastische%20Unabhängigkeit) Stichproben.

Die Wartezeiten an einer Maschine könnten wie folgt aussehen:
$$
0,0,1,1,1,2,2,2,3,4,5,5,4,5,6,6,6,5,5,5,4,2,2,2,1,0
$$
Diese Zeitreihe zeigt eine hohe [Autokorrelation](05%20Konfidenzintervalle%20und%20Darstellung.md#Autokorrelation)


# Transiente Phase 
Zu Beginn kann eine Simulation mit Werten initialisiert sein, die nicht dem normalen Zustand des Systems entsprechen. Beispielsweise mit einer leeren initialen Warteschlange. So haben frühe Kunden eine geringere durchschnittliche Wartezeit.

![](TransientSimulationPhase.png)

Nach einiger Zeit (Aufwärmzeit) stabilisiert sich das System und der Zustand ist nur noch schwach abhängig vom Startzustand.
Erst dann kann für manche Fragestellungen mit der Erhebung der tatsächlichen Ergebnisse begonnen werden.

> [!Question] Woran erkennt man das Ende der Aufwärmphase?
> Das Ende der Transienten Phase zu erkennen ist schwierig.
> 
> Generell sind die Histogramme für aufeinanderfolgende Ereignisse gleich oder sehr ählich. (Siehe obere Abbildung)
> Dabei ist die Länge der Transienten Phase ist sehr stark von den initialen Parametern des Systems abhängig.

## Naive Methode zur Erkennung
Paralleles Simulieren von $n$ Simulationen zur Erkennung von ähnlichen Histogrammen der Zufallsvariablen.
Das `statistische Gleichgewicht` ist erreicht, wenn sich das Histogramm von $Y_i$ nicht von dem seines Nachfolgers $Y_{i+1}$ unterscheidet.

Enormer Rechenaufwand macht diese Methode in der Praxis sehr unbeliebt.

## Graphisches Verfahren
Einfacher als die [Naive Methode zur Erkennung](#Naive%20Methode%20zur%20Erkennung) und schnellere Konvergenz. Dabei beschreibt die Konvergenz nicht das Ende der Transienten Phase sondern die Anzahl der Testläufe um dieses Ende zu bestimmen.

Dabei werden Messwerte aus $n$ parallelen Läufe bestimmt, wobei $X_i^j$ der Wert zum Zeitpunkt $i$ in Lauf $j$ ist.

Die Reihe der gemittelten Messreihen wird gebildet:
$$
\overline{X}_i = \frac{\sum_{j=1}^n X_i^j}{n}
$$
Es wird der Wert $i$ bestimmt, ab dem die Messreihe konvergiert.
Dieses $i$ beschreibt das Ende der initialen Phase.

Mit $l=i$ kann die "Richtige” Simulation berechnen.
Ihr Mittelwert liegt damit bei
$$
\overline{X}(m,l) = \frac{\sum_{j=l+1}^m X_i^j}{m-l}
$$


Bei Stark schwankenden Werten lässt sich das Einschwingen nur schwer erkennen.
![](MessyRawDateBeforeMovingAverage.png)

Es kann versucht werden, aus den Rohdaten einen gleitenden Durchschnitt zu bilden.
Dabei gilt für eine Reihe aus $n$ Datenpunkten dass der Gleitende Durchschnitt mit Fensterbreite $w$:
$$
\overline{X_i} = \frac{1}{2w + 1} \cdot \sum_{s=-w}^w X_{i + s}
$$
Es wird das [Arithmetische Mittel](Folgen.md#Arithmetisches%20Mittel) aus dem Wert $X_i$, sowie seinen $w$ Vorgängern und $w$ Nachfolgern gebildet.

Für die ersten und letzten $w$ Datenpunkte kann diese Formel nicht verwendet werden, da die Anzahl der Nachbarwerte nicht ausreicht.
Teilweise wird diese Verkleinerung des Datensatzes hingenommen, in manchen Anwendungsfällen wird die Fensterbreite durch das Minimum aus gewünschter Fensterbreite und verfügbaren Nachbarn bestimmt.
Für die Randfälle haben somit weniger Datenpunkte einen Einfluss auf den Average an dieser Stelle, aber die Menge der Datenpunkte bleibt nach der Transformation unverändert.

![](MessyRawDataAfterApplyingMovingAverage.png)


# Stichprobentheorie für korrelierte Zeitreihen
Ziel ist die Konstruktion von Konfidenzintervallen für den Mittelwert einer Zeitreihe $X_i$.

Die [Bisherigen Techniken](05%20Konfidenzintervalle%20und%20Darstellung.md) sind nicht anwendbar, da sie [Stochastisch Unabhängige](Stochastisch%20unabhängige%20Zufallsvariablen.md#Definition%20Stochastische%20Unabhängigkeit) Stichproben voraussetzen.
Die Werte einer Simulation sind in der Regel stark korrelliert.

Es sei eine Stichprobe $X_i$ mit $n$ Werten gegeben. 
Dann wird der Parameter $c$ definiert als
$$
c = 1 + 2 \cdot \sum_{0 < j < n} \frac{1-j}{n} \cdot \rho_j
$$
Dabei sind $\rho_i$ die [Korrelationskoeffizienten](05%20Konfidenzintervalle%20und%20Darstellung.md#Autokorrelation) der Zeitreihe $X_i$ und es gilt $0 < j < n$.
Bei positiv korellierten Zeitreihen gilt $c > 1$.

Bei korrelierten Stichproben schätzt die bisherige [Empirische Varianz](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirische%20Varianz) $S^2(n)$ die Varianz $\sigma^2$ einer Stichprobenmenge falsch.
$$
E[S^2(n)] = \text{VAR}[X] \cdot \frac{n-c}{n-1}
$$
Die Varianz wird also bei positiver Korrelation unterschätzt.

Auch die Varianz des Mittelwertes wird unterschätzt, sodass die davon abgeleiteten [Konfidenzintervalle für Mittelwerte](05%20Konfidenzintervalle%20und%20Darstellung.md#Konfidenzintervalle%20für%20Mittelwerte) zu klein wären.

Es gilt:
$$
\text{VAR}\left[\overline{X}(n)\right] = \frac{E\left[S^2(n)\right]}{n} \cdot \frac{n-1}{n-c} \cdot c
$$
Für unkorrelierte Stichproben gilt $c=1$, somit wird diese Gleichung vereinfacht zum [bekannten Term](05%20Konfidenzintervalle%20und%20Darstellung.md#Zentraler%20Grenzwertsatz) für die Varianz.

Der Faktor $\dfrac{n-1}{n-c} \cdot c$ wird als `Bias` bezeichnet.
Er beschreibt den multiplikativen Bias bezüglich der konventionell berechneten Varianz.


# Robuste Strategien für den Umgang mit korrelierten Zeitreihen
Während einzelne Werte stark korreliert sein können, sind es die Mittelwerte $\overline{X}(m)_j$ von $m$ aufeinanderfolgenden Gruppen i.d.R. nicht.

![](BatchMeans.png)

Der Mittelwert solcher gruppierten Mittelwerte ist identisch zum Mittelwert aller Einzelmessungen.

Die Unkorreliertheit dieser Reihe der Mittelwerte kann empirisch überprüft werden.
Für ausreichend große Intervalle $m$ kann [annähernd Unabhängigkeit](Stochastisch%20unabhängige%20Zufallsvariablen.md#Definition%20Stochastische%20Unabhängigkeit) angenommen werden.

Zwei vorrangige Verfahren zur Erzeugung dieser Mittelwertstichproben sind [Batch-Means](#Batch-Means) und [Replicate-Delete](#Replicate-Delete).

## Batch-Means
### Variante A: Stichproben liegen bereits vor
Es wird die [Transiente Phase](#Transiente%20Phase) entfernt und die Messwerte in $n$ gleich große Intervalle (`Batches`) der Größe $m$ eingeteilt. Dabei wird [Korrelation](05%20Konfidenzintervalle%20und%20Darstellung.md#Korrelation) zwischen benachbarten Mittelwerten vermieden.

Es wird ein Wert $k_\text{max}$ für das [Lag](05%20Konfidenzintervalle%20und%20Darstellung.md#Autokovarianz) bestimmt, sodass die [Autokorrelation](05%20Konfidenzintervalle%20und%20Darstellung.md#Autokorrelation) für Abstände $k > k_\text{max}$ praktisch verschwindet

> [!Info]- Was heißt ‘Praktisch Verschwinden’?
> In der Praxis gelten Werte zwischen $-0,1$ und $0,1$ als klein genug um ignoriert zu werden.

Der Wert $m$ sollte so gewählt sein, dass die Daten in mindestens $10$ Batches eingeteilt werden.
Dabei sollte jeder Batch eine Größe von $m \geq 10 \cdot k_\text{max}$ haben.

Dann können die [Konfidenzintervalle für Mittelwerte](05%20Konfidenzintervalle%20und%20Darstellung.md#Konfidenzintervalle%20für%20Mittelwerte) wie gewohnt aus den Mittelwerten der einzelnen Batches berechnet werden.

### Variante B: Stichproben liegen nicht vor
In dieser Variante müssen die Stichproben erst erzeugt werden. 
Ziel ist es, genug Stichproben zu sammeln um mit der gewünschten Sicherheit Aussagen über die [Fehler](#Absoluter%20Fehler) des Systems treffen zu können.
Gleichzeitig soll möglichst wenig Zeit in der Simulation verbracht werden, um keine Ressourcen zu verschwenden.

Es wird zu Beginn die [Transiente Phase](#Transiente%20Phase) bestimmt und ein geeigneter Wert für $m$ gewählt.
Anschließend wird simuliert, bis die Anzahl der Batches ausreicht um ein ausreichend kleines Konfidenzintervall zu liefern.
Die Mittelwertstichproben sollten dabei auf [Korrelation](05%20Konfidenzintervalle%20und%20Darstellung.md#Korrelation) überprüft werden, um Fehler durch zu kleine Batches auszuschließen.

## Replicate-Delete
Bei diesem Verfahren werden mehrere Simulationsläufe gestartet und in jedem einzeln die [Transiente Phase](#Transiente%20Phase) abgeschnitten.
![](ReplicateDelete.png)

Die übrigen Werte werden zu einem Mittelwert verrechnet aus dem dann mit den Werten der anderen Läufe die Konfidenzintervalle berechnet werden.

Vorteile dieser Methode sind die Einfachheit und Resistenz gegenüber [Korrelation](05%20Konfidenzintervalle%20und%20Darstellung.md#Korrelation).
Nachteilig ist der höhere Aufwand da ein größerer Anteil der Daten verworfen wird und die Schwierigkeit bei der exakten Bestimmung der Transienten Phase.

# Konfidenzintervalle für Wahrscheinlichkeiten
Die Werte $P(X \leq x)$ einer Verteilung lassen sich anhand von Daten auch innerhalb eines Konfidenzintervalls approximieren.
![](VerteilungsFunktionMitKonfidenzintervall.png)

Diese Verteilungsfunktion lässt sich mit dem `Jackknife Estimator` aus zwei gemessenen Zeitreihen $X_i$ und $Y_i$ abschätzen.

Gesucht ist dabei das Verhältnis $\phi$ der Erwartungswerte, welches sich i.d.R. vom Erwartungswert der Verhältnisse unterscheidet
$$
\phi = \frac{E[X]}{E[Y]} \neq E\left[\frac{X}{Y}\right]
$$
Ein einfacher Schätzer aus den [Empirischer bestimmten Mittelwerten](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Empirischer%20Mittelwert) $\hat \phi_C(n) = \frac{\overline X(n)}{\overline Y(n)}$ ist nicht erwartungstreu. Es kann also nicht garantiert werden, dass er (im Mittel) frei von Verzerrung ist.
Zusätzlich fehlen bei einem solchen Schätzer die Informationen zu Konfidenzintervallen.

Mit dem Jackknife-Estimator $\hat \phi_J(n)$ wird aus den $X_i$ und $Y_i$ eine neue Zufallsvariable $\theta_i$ erzeugt, um durch diese neue Stichprobe Konfidenzintervalle zu erzeugen.

$$
\theta_i = n \cdot \hat \phi_C(n) - (n-1) \cdot \frac{\sum_{0 \leq j < n, j \neq i} Y_j}{\sum_{0 \leq j < n, j \neq i} Y_j} \qquad \text{für} \; 0\leq i < n
$$
Aus dieser Serie lassen sich der Mittelwert $\hat \phi_J(n)$ und die Varianz $\hat \sigma^2_J(n)$ bestimmen.

Es gilt
$$
\frac{\hat \phi_J(n) - \phi}{\sqrt{\dfrac{\hat \sigma^2_J(n)}{n}}}
\xlongrightarrow{\mathcal{D}} N(0,1)
$$
Die Verteilung konvergiert also zur [Standardnormalverteilung](Normalverteilung.md#Die%20Standardnormalverteilung).

Für das Konfidenzniveau $1 - \alpha$ ist das Intervall begrenzt durch
$$
\hat \phi_J(n) \pm z_{1-\alpha / 2} \cdot \sqrt{\hat \sigma^2_J(n) / n}
$$

Für große Stichproben ist dieses Verfahren rechnerisch aufwändig.


# Simulation nicht-ergodischer Prozesse
## Definitionen zu Ergodizität
### Zeit-Mittel
Ist der Mittelwert einer Zeitreihe über den Zeitraum $T$.
![](TimeAverage.png)
$$
\overline{X}_T^K = \frac{1}{T} \int_0^T [X_0(t)]^k \; dt
$$
Wobei $X_0$ eine einzelne Realisierung des Stochastischen Prozesses beschreibt, die zu jedem Zeitpunkt $t$ genau einen Wert annimmt.

### Ensemble-Mittel
Ist der Grenzwert des Mittelwert aus unendlich vielen Realisationen eines Stochastischen Prozesses zu einem einzelnen Zeitpunkt $t$.
![](EnsembleAverage.png)
$$
E\left[X^k(t)\right] = \lim_{n \to \infty} \frac{\sum_{0 \leq i < n} \left[X_i(t)\right]^k}{n} = m_k(t)
$$
wobei $X_i(t)$ die unterschiedlichen Realisierungen zum Zeitpunkt $t$ sind.

### Ergodizität
Ein stochastischer Prozess ist `ergodisch` für das $k$-te [Moment](01%20Wahrscheinlichkeiten%20und%20Verteilungen.md#Momente), falls gilt:
$$
\lim_{t \to \infty}m_k (t) = \lim_{T \to \infty} \overline{X^k_T} = \overline{X^k}
$$

Ein stochastischer Prozess wird `ergodisch` genannt, falls er für alle Momente ergodisch ist.

Es ist bei ergodischen Prozessen also nicht relevant, ob ein bestimmtes Moment durch das [Zeit-Mittel](#Zeit-Mittel) oder das [Ensemble-Mittel](#Ensemble-Mittel) bestimmt wird.

Aus dieser Definition folgt, dass für ergodische Prozesse die [Batch-Means](#Batch-Means) Methode angewandt werden kann.

## (Nicht)-Ergodische Prozesse
Ein Beispiel für einen nicht-ergodischen Prozess ist ein System, bei dem einmalig eine Zufallszahl gewürfelt wird, die der Prozess für immer als Zustand annimmt.

![](NonErgodicExample.png)

Die Zeitmittelwerte entsprechen somit immer der gewürfelten Zufallszahl.
Die [Ensemble-Mittel](#Ensemble-Mittel) entsprechen dem Erwartungswert der Verteilung der Zufallszahl.

Offensichtlich sind diese beiden Mittelwerte nicht zwingend identisch.

### Beispiele Ergodische Prozesse
Charakteristisch sind zufällige und Unabhängige Ankunfts- und Bedienzeiten

- Klassische Wartesysteme $(GI / GI / n - \infty)$
- Warteverlustsysteme $(GI / GI / n - S)$ 

### Beispiele Nicht-Ergodische Prozesse
Systeme mit konstanten oder Deterministischen Ankunfts- und Bedienzeiten sind nicht ergodisch
- Wartesysteme $(n \cdot D / D / m - \infty)$
- Warteverlustsysteme $(n \cdot D / D / m - S)$

Charakteristisch ist die Eigenschaft, dass $n$ verschiedene Quellen Kunden in die Warteschlange senden und die Zwischenankunftszeit dieser Kunden einem festen Muster folgt.

![](PeriodicProcess.png)

Somit ergibt sich ein periodisches Verhalten des Systems, welches von seinem Startzustand abhängt.

# Simulation von Periodischen Systemen
Einige Echtzeitsysteme enthalten Datenquellen die mit festen Perioden $A$ Sprachproben / Videoframes / etc. generieren.

Diese Datenpakete können
- Gleich groß sein
- Einer [Verteilungsfunktion](Zufallsvariablen.md#Definition%20Verteilungsfunktion) folgen
- On / Off - Moduliert sein

> [!Question]- Was ist On / Off-Modulation?
> Beispielsweise bei Sprachübertragung kann der Sender erkennen, ob gerade gesprochen wird.
> In Sprechpausen kann er somit die Übertragung stoppen, um den Transfer unnützer Daten und damit Bandbreite zu sparen.
> 
> Ein naives System würde bei konstanter Übertragungsgeschwindigkeit eine riesige Menge “leerer” Sprachpakete übertragen, die alle eine Stille codieren.
>
> ![](OnOffModulation.png)
> 
> Die Obere Zeile zeigt das Datenvolumen eines solchen naiven Verfahrens.
> Die Mittlere Linie stellt eine ideale Aufteilung dar, bei der alle leeren Daten entfallen.
> Die untere Zeile ist ein Kompromiss, der auch ohne Sprechen des Senders stark komprimierte Daten sendet, um zu signalisieren, dass die Verbindung noch besteht. 

Wenn die Daten von $n$ solcher Quellen mit gleicher Periode $A$ auf einem gemeinsamem Medium übertragen werden, dann wiederholen sich die Ankunftsmuster in einem Zeitfenster der Länge $A$.

Somit hängen die Wartezeiten stark von den Ankunftsmustern ab.
Eine Lösung ist es:
1. mit vielen unterschiedlichen Mustern zu simulieren und die Wartezeit deterministisch für eine Periode zu berechnen.
2. Die Wartezeit stochastisch für mehrere Perioden zu simulieren.

Die Mittelwerte der Wartezeit für unterschiedliche Muster bilden die Stichprobenmenge für 
- die [Ensemble-Mittelung](#Ensemble-Mittel) für die Gesamtstatistik
- Die Berechnung von Konfidenzintervallen.

Fall 1. ist eine Typische Monte-Carlo-Simulation.
- Unabhängige Muster werden ausgewürfelt
- Auf Basis eines Musters wird eine Stichprobe deterministisch berechnet, was z.B. durch [Discrete Event Simulation (DES)](02%20Simulationsmodelle.md#Discrete%20Event%20Simulation%20(DES)) geschehen kann
- Auf Basis dieser Daten wird eine Statistik erstellt

Fall 2. verlangt den Einsatz von dynamischer [Discrete Event Simulation](02%20Simulationsmodelle.md#Discrete%20Event%20Simulation%20(DES)) und der [Replicate-Delete-Methode](#Replicate-Delete).
[Batch-Means](#Batch-Means) ist wegen der fehlenden [Ergodizität](#Ergodizität) der Mittelwerte nicht anwendbar.




























