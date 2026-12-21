Rechenregeln Skript 1.3.6

# Vorlesung 2
Definition [Discrete Event Simulation (DES)](02%20Simulationsmodelle.md#Discrete%20Event%20Simulation%20(DES))

[Kendall Notation](02%20Simulationsmodelle.md#Kendall%20Notation) für einfache Warteschlangenmodelle anwenden können.

[Bestandteile](02%20Simulationsmodelle.md#Bestandteile) eines Simulationsmodells beschreiben und erklären können.
Insbesondere die Simulationszeit / Echtzeit (Darstellung von Zeit als Int um gleichbleibende Abstände zu sichern)

Diagramm aus [Hauptmodellierungsansätze](02%20Simulationsmodelle.md#Hauptmodellierungsansätze) lesen und für einfache Systeme erstellen können.

[Klassifikation von Simulationsmodellen](02%20Simulationsmodelle.md#Klassifikation%20von%20Simulationsmodellen)

# Vorlesung 3?
Accept-Reject Methode Herleiten, erklären und verwenden

Majorante?

Bedeutungen der Verteilungen (Gleichungen weniger wichtig aber auch relevant)
3.2.1 Alles außer Varianz
3.2.2 Verteilungs(dichte)funktion, Erwartungswert, Variationskoeffizient

Zusammenhang zwischen Begriff “Rate” und Parameter $\lambda$ in Exponentialverteilung erklären

Was modelliert die Erlang K Verteilung?
- Die Summe von K exponentiell verteilten Zufallsvariablen
Wertebereich, Mittelwert (Dichte-Funktionen sind nicht relevant)

Was ist eine $\text{H}_2$
- Hyperexponentiale Verteilung 2ter Ordnung

# Vorlesung 4
Gesamtes Kapitel 3 ([03 Verteilungsfunktionen](03%20Verteilungsfunktionen.md) und [04 Diskrete Verteilungen](04%20Diskrete%20Verteilungen.md)) sehr relevant für Klausur, besonders die Wahl von Verteilungsfunktionen um verschiedene Systeme zu modellieren und die Übertragbarkeit von diskreten auf stetige Verteilungen.

Vergleichsdiagramm [Vergleich](03%20Verteilungsfunktionen.md#Vergleich) beschriften können und die Verwandtschaft zwischen den Verteilungen kennen.

Wissen, dass Normalverteilung per Accept-Reject erzeugt wird. Algorithmus muss nicht exakt auswendig gewusst sein.

Erzeugungsalgorithmus [Beliebige Diskrete Verteilung](04%20Diskrete%20Verteilungen.md#Beliebige%20Diskrete%20Verteilung)

Summe einer unendlichen Reihe mit unendlich vielen Termen

Erzeugungsalgorithmus der Poisson-Verteilung durch Quasi-Komponente

Konfidenzintervalle (Sehr wichtig)
Unterschied Standardabweichung und Standardfehler, beide Begriffe existieren Separat

Begriffe
- Freiheitsgrade
- Quantile
- OneSided
- TwoSided

# Vorlesung 5
Konfidenzintervalle, Herleitung und Bedeutung

Gleichung zur empirischen Berechnung der [Autokovarianz](05%20Konfidenzintervalle%20und%20Darstellung.md#Autokovarianz) wiedergeben.
Ebenfalls Gleichungen zu [Korrelation](05%20Konfidenzintervalle%20und%20Darstellung.md#Korrelation) und [Kovarianz](05%20Konfidenzintervalle%20und%20Darstellung.md#Kovarianz) angeben können (Jeweils Zufallsvariable und Empirisch zu Zeitreihen).

# Vorlesung 6
Batch Mean Verfahren
Warum kann man die normale Statistischen methoden nicht verwenden? (Korrelation der einzelnen Werte - Für viele Methoden wird unabhängigkeit angenommen)
Replicate-Delete-Verfahren
Vor- und Nachteile kennen
Vorteile
- Einfach
- Nicht anfällig gegen Korrelation
- In Software breit als Packages Verbreitet
Nachteile
- Korrekte Bestimmung der Transienten Phase ist notwendig
- Dadurch höherer simulationsaufwand

Bei Batch-Mean Verfahren sind Vor-und Nachteile exakt gegenteilig

Check-Knife Estimator verstehen, nicht auswendig

Definitionen Zeit-Mittel und Ensemble-Mittel

Was ist ein (Nicht)-Ergodischer Prozess?
Jeweils Beispiele

Ein Unterschied zwischen zwei Systemen ist statistisch Relevant wenn die 0 nicht im Konfidenzintervall der Differenz liegt.
Diese Erkenntnis ist essentiell und leicht zu berechnen.

6.8.2.3
Argumentation verstehen
Vergleichbare Bedingungen -> Kleine Varianz -> Schmaleres Konfidenzintervall -> Kürzere Simulation notwendig bis 0 nicht im Konf.Intervall liegt.


## Vorlesung 7
6.7

> [!Info] Unsure
> Nicht-Korrelierte Stichproben erzeugen korrelierte Mittelwerte, normale Statistische Methoden sind daher trotzdem anwendbar.


> [!NOTE] Begriff
> `IID` Identically and independently distributed (Identisch != konstant, lediglich nach der selben Verteilungsfunktion)

Größere Intervalle haben höheren Einfluss als kleine, da sie bei zufälliger Auswahl eines Ereignisses eher in dem Intervall enthalten sind.

Erklären wie Algorithmus 7.3.3 Instationäre Poisson Prozesse funktioniert und Reproduzieren

Angeben von Rekurrenzzeiten 7.3.4
- Ob man in der Lage ist sich in das System hineinzudenken
- Vorher reinschauen -> Kleinere Zeit
- Nachher reinschauen -> höherere Zeit


# Vorbereitungsstunde
[Funktionskurve im Beispielbild](00%20Fragen.md#Funktionskurve%20im%20Beispielbild) war mein Fehler

Accept-Reject nochmal erklärt

[Poisson-Verteilung](04%20Diskrete%20Verteilungen.md#Poisson-Verteilung), in einem Intervall der Länge $\tau$ werden $y = \lambda \cdot \tau$ Ereignisse erwartet
Poisson-Algorithmus zur Erzeugung von Zufallsvariablen
Position im Skript in Kapitel 3 über `... kann sehr groß werden`

Konfidenzintervalle
- Bei $n > 20$ kann in der Praxis die Normalverteilung angewandt werden
- Sonst Student-T Verteilung, Bedingung dass Stichprobenwerte Normalverteilt sind (Sonst werden intervalle zu klein und der Fehler wird unterschätzt)

5.3 und 5.4 Empirische (Auto-) Kovarianz
- 2.32 Auswendig
- 2.33 Auswendig
- 2.34 Zweite Zeile unwichtig, erste Zeile verstehen

Irgendwo in Kapitel 6: Maximaler Relativer Fehler
- Es darf für die Gleichung 5.4 angenommen werden dass der echte Mittelwert positiv ist

6.8.1 Naive vs. Elegante Berechnung der Transienten Phase
- Für Praxis relevant
- Wenig wichtig für die Klausur
- Sehr wichtig:
	- Vergleich von Systemen unter vergleichbaren Bedingungen sehr wichtig
	- Mathematische Erklärung von Simulationsbeschleunigung durch vergleichbaren Bedingungen???
		  bei `Systemvergleiche unter vergleichbaren Bedingungen...`

6.7 Vergleich alternativer Systemkonfiguration
- Sehr wichtig
- Herleitung ist nicht relevant
- Gesamtes Kapitel 6.7 ist ein Schwerpunkt

[Moving Average Gleichung](00%20Fragen.md#Moving%20Average%20Gleichung)

6.3.5 Länge der Simulation bis zum Ende der Transienten phase
Gegeben ist eine Beispielrechnung für ein System ohne Warteschlange, was ist bei Systemen mit zusätzlicher Warteschlange
- Frage nicht Klausurrelevant

Jack-knife Estimator
- Wissen welches Problem er löst

6.7.3 modifiziertes t-Konfidenzintervall
- Welch-Konfidenzintervall
  Verstehen, welches Problem gelöst wird und dass der Trick existiert

Raum N06 Morgenstelle

Poisson-Prozess ist gedächtnislos, woran kann man die Eigenschaft erkennen / Begründen
- Die Vorwärtsrekkurenzzeit ist unabhängig von der letzten Ankunft  

Pivot Tabellen
- Beschreiben was sie tun / warum sie hilfreich sein können
- Systeme die von vielen Parametern abhängen können übersichtlich aggregiert / dargestellt werden. Abhängigkeiten von einzelnen Variablen werden sichtbar


# Komplettes Skript Übersicht
## Kapitel 1
Grundlagen sind wichtig
Simpson Paradoxon
Stat. Unabhängigkeit
Bayes Formel
Gesetz der Totalen Wahrscheinlichkeit

Begriffe
- Verteilung
- Dichtefunktion
- Verteilungsfunktion
- Komplementäre Verteilungsfunktion
- Eigenschaften Komplementäre
- Zusammenhang Verteilung / Verteilungsdichte / Komplementäre

Bernoulli
Binomial
Geometrische

Exponentialverteilung

Min / Max von Verteilungen

Summe / Differenz von diskreten Verteilungen mit wenigen Werten händisch rechnen

Definitionen für Statistische Größen anwenden können (Auch empirisch für Stichproben)
- Var-Kof (Unter welchen Bedingungen Sinnvoll?)
- (Zentrale) Momente

Skalierungseigenschaften

Quantile verstehen

Messobjekte in Simulationen
- Was ist ein Discrete / Time-weighted Counter
- Wie berechnen / Was bedeutet es

## Kapitel 2
Vergleich Simulation vs Andere Technik

Ereignistreue Simulation verstanden haben

Kendall Notation
- Bezeichnung Warte / Verlustssytem bestimmt ob $0$ oder $\infty$ bei Weglassen der Warteschlangengröße angenommen wird

Zeitdiskrete Simulation erklären

Hauptmodellierungsansätze 
- Ereignis- vs. Prozessorientiert (Prozess als teilmenge von Ereignis)

## Kapitel 3
Inversions / Accept-Reject Methode

Beweise und Beispiele im Skript nicht wichtig, 
vermutlich an eigenem Beispiel mit einer der Methoden Zufallszahlen erzeugen

Verteilungsfunktionen (Semantik: Was kann mit welcher Verteilung modelliert werden?)
- Gleichverteilung
- Exponentielle Verteilung (Sehr wichtig)
- Erlang-k 
- Hyperexponentiell Verteilung
- Bernoulli
- Binomial
- Polynomialverteilung 
- geometrische Verteilung
- Um 1 Verschobene Geometrische
- Zusammenhang Expo, Geometrische und Versch. Geometrische
- Neg-Binomial inklusive Verteilungsgleichung
- Poisson

Verwandschaft kontinuierliche und diskrete Verteilungen

## Kapitel 4
Zentraler Grenzwertsatz und Gesetz der großen Zahlen als Herleitung für Konfidenzintervalle

Konfidenzintervalle berechnen (Auswahl Student-T / Normalverteilung)
- Autokorrelation der Daten stört Berechnung, dann Anwendung von batch-means / replicate Delete
- Vorraussetzungen für Anwendbarkeit von Konfidenzintervallen

Intervalle für WKeiten eher zum Nachschlagen

Was können Fehlerbalken typischerweise aussagen?

Boxplots

Skalierung von Diagrammen um unterschiedliches Wachstum sichtbar zu machen.
- Zwischenwerte in Logarithmischer Skalierung rechnen / einzeichnen

## Kapitel 5
Kovarianz ist die wichtigste Formel im Kapitel
- Beweise unwichtig
- Was bedeutet Positive / Negative Korrelation?

5.5 Nicht relevant

## Kapitel 6
Abs / Relativer Fehler

Arten von Simulationen nennen, wie werden sie simuliert?

Random Walk
- Kennen
- Besondere Metrik (First Passage Time)

6.4 Theorie für korrellierte Zeitreihen
- Gleichungen nicht relevant
- Verständnis dass korrellation Einen Einfluss hat und Unterschätzung der Konf.Intervallle verursacht

Batch-Means / Repl.Delete

JackKnife-Estimator
- Welches Problem wird gelöst
- Nicht wichtig wie er funktioniert

6.5.3 nicht Klausurrelevant

Ergodizität
- Definition kennen

Konfidenzintervall für Paare als Schwerpunkt
- Trick mit $0$ im Konfidenzintervall der Differenzen

Bonferroni-Ungleichung
- Wichtig / Eben nicht ??? wegen abwesenheit von Taschenrechner

Nächstes Thema nicht gehörtr?? 


## Kapitel 7
Wie sieht ein Stoch. Prozess aus?

Autoregressiver Prozess
- Kennen, wie ist er aufgebaut?
- Offensichtlich keine Markov Eigenschaft

Zustandsprozesse / Punktprozesse / Erneuerung / Ankunftsprozess
- Mit den begriffen umgehen könnnen
- Welche sind durch andere Darstellbar oder Spezialfälle?

Rekurrenzzeit
- Wie berechnet man sie (Keine Herleitung)
- Wie berechnet man den Mittelwert der Rek.Zeit?
- Allgemeine Formel (rekursiv) ist nicht wichtig

Poisson Prozess (Sonderfall mit besonderer Rate)
- Kennen
- Algorithmus zur Generierung von Werten reproduzieren können
- Ist nicht gedächtnisslos

Rek.Zeit für diskrete Prozesse

















