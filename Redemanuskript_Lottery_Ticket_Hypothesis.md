# REDEMANUSKRIPT: Die Lottery Ticket Hypothesis

**Fachpräsentation – DLMDWDL01 – Deep Learning – IU Internationale Hochschule**

**Gesamtdauer:** ca. 16 Minuten (13 Folien)  
**Basierend auf:** Frankle & Carbin (2019)

---

## Hinweis zur Nutzung

Der folgende Text ist als vollständiges, wörtliches Sprechskript in lockerer, mündlicher Vortragssprache formuliert (Ich-Perspektive, direkte Ansprache). Er kann direkt vorgelesen oder als Grundlage für freies Sprechen mit Stichpunkten genutzt werden. Die Zeitangaben sind Richtwerte bei normalem Sprechtempo (ca. 120–140 Wörter/Minute).

---

## FOLIE 1 – TITEL
**(ca. 0:25 Min.)**

Hallo und herzlich willkommen zu meiner Präsentation im Kurs Deep Learning zum Thema der Lottery Ticket Hypothesis.

**Regieanweisung:** Blickkontakt aufbauen, ruhiges Tempo, Titel-Folie ca. 5 Sekunden stehen lassen, bevor gesprochen wird.

---

## FOLIE 2 – AGENDA
**(ca. 0:35 Min.)**

Zunächst ein kurzer Überblick über die Agenda: Wir starten mit dem Effizienzproblem bei Deep Learning und schauen uns dann Pruning als klassischen Lösungsansatz an. Darauf aufbauend stelle ich die Frage, wieso man nicht einfach direkt kleine Netzwerke trainiert – das führt uns zur Lottery Ticket Hypothesis und der damit verbundenen Lottery Ticket Conjecture. Anschließend zeige ich, wie man Winning Tickets mit dem iterativen Magnitude Pruning tatsächlich findet, und wie sich das konkret auf vollverbundene und auf Convolutional Deep Learning Models anwenden lässt. Zum Schluss gibt es eine kritische Einordnung sowie eine Zusammenfassung mit Fazit.

---

## FOLIE 3 – EFFIZIENZPROBLEM BEI DEEP LEARNING
**(ca. 1:15 Min.)**

Starten wir mit dem Effizienzproblem bei Deep Learning. Deep-Learning-Modelle sind in der Regel extrem groß und stark überparametrisiert – das ist auch der Ausgangspunkt, von dem Frankle und Carbin (2019) selbst ausgehen. Das sorgt für mehrere Probleme.

Zum einen sind da die hohen Ressourcenkosten, die ein großes Modell mit sich bringt: Training und Inferenz benötigen viel Rechenzeit, Speicher und Energie. Größere Modelle haben in der Regel auch eine höhere Inferenzzeit, also eine langsamere Vorhersage im Einsatz.

Ein weiterer, häufig diskutierter Nachteil ist eine erhöhte Neigung zu Overfitting: Sehr viele Parameter erlauben es dem Modell, sich sehr eng an die Trainingsdaten anzupassen, was die Generalisierung auf neue, ungesehene Daten verschlechtern kann – wobei dieser Zusammenhang in der Forschung nicht ganz so einfach ist, wie er klingt, und aktuell weiter diskutiert wird.

Ein letzter, sehr praktischer Nachteil: Große Modelle passen oft schlicht nicht auf Endgeräte wie Heimrechner oder Smartphones. Wie groß dieses Problem tatsächlich ist, zeigen Han et al. (2015): Sie belegen, dass sich über neunzig Prozent der Parameter eines trainierten Netzes entfernen lassen, ohne die Genauigkeit spürbar zu verschlechtern – ein deutlicher Beleg dafür, wie überparametrisiert viele Modelle in der Praxis tatsächlich sind.

---

## FOLIE 4 – PRUNING
**(ca. 1:20 Min.)**

Ein weit verbreiteter Ansatz, um dieser Problematik entgegenzuwirken, ist das sogenannte Pruning, was so viel wie „Stutzen" oder „Beschneiden" bedeutet. Hierzu gibt es verschiedene konkrete Verfahren, aber im Kern geht es immer darum, Verbindungen oder Gewichte aus dem Netzwerk zu entfernen, die kaum zur Ausgabe beitragen und somit in gewisser Weise redundant sind.

Ein gängiger Ansatz, das sogenannte Magnitude Pruning, funktioniert so: Man geht von einem sehr großen, überparametrisierten und bereits trainierten Netzwerk aus. Dann betrachtet man den Betrag aller Gewichte im Netzwerk und setzt diejenigen Gewichte auf null, deren Betrag unter einem bestimmten Schwellenwert liegt – in der Praxis meist so umgesetzt, dass pro Schicht ein fester Prozentsatz der betragskleinsten Gewichte entfernt wird.

Als Ergebnis erhält man ein sogenanntes gepruntes oder spärliches Netzwerk, das wesentlich komprimiert ist – Han et al. (2015) zeigen, dass sich auf diese Weise über neunzig Prozent der Parameter entfernen lassen, ohne die Genauigkeit spürbar zu verschlechtern.

---

## FOLIE 5 – WIESO NICHT KLEINE NETZWERKE TRAINIEREN?
**(ca. 1:10 Min.)**

Das bringt uns zu einer naheliegenden Frage: Wieso trainiert man nicht einfach direkt ein kleines Netzwerk? Das klassische Vorgehen wirkt nämlich etwas paradox und umständlich: Wir müssen jedes Mal zunächst ein riesiges Modell initialisieren, dieses dann sehr ressourcenintensiv vollständig trainieren, nur um anschließend den Großteil davon durch Pruning wieder zu entfernen – und am Ende ein kleines, effizientes Modell mit ähnlicher Genauigkeit zu erhalten.

Wenn das komprimierte Netzwerk am Ende eine ähnliche Genauigkeit erreicht, könnten wir nicht direkt von einem zufällig initialisierten, bereits spärlichen Netzwerk ausgehen und dieses von Grund auf trainieren, um wesentlich effizienter zu einem performanten Modell zu gelangen? Genau dieser naheliegende Gedanke wurde bereits vor der Lottery Ticket Hypothesis getestet – unter anderem von Han et al. (2015) selbst sowie in verwandten Arbeiten zum Pruning.

Das Ergebnis war ernüchternd: Wird ein solches spärliches Netzwerk einfach zufällig neu initialisiert und von Grund auf trainiert, erreicht es in der Praxis deutlich schlechtere Ergebnisse als das ursprüngliche, große Netzwerk vor dem Pruning.

Die offene Frage lautet also: Liegt es an der Netzstruktur – oder an der konkreten Startinitialisierung, die bei diesem Vorgehen verloren geht? Genau hier setzt die Lottery Ticket Hypothesis von Frankle und Carbin (2019) an.

---

## FOLIE 6 – DIE LOTTERY TICKET HYPOTHESIS
**(ca. 1:20 Min.)**

Eine mögliche Erklärung für dieses Paradox lieferten Jonathan Frankle und Michael Carbin mit ihrer Arbeit zur Lottery Ticket Hypothesis (Frankle & Carbin, 2019).

Kurz zur Einordnung: Eine erste Version dieser Arbeit wurde bereits 2018 als Preprint veröffentlicht und zunächst bei einer anderen Konferenz eingereicht; in überarbeiteter Form wurde sie 2019 auf der International Conference on Learning Representations, kurz ICLR, vorgestellt und dort mit einem Best Paper Award ausgezeichnet. In der Fachliteratur wird sie deshalb als Frankle und Carbin (2019) zitiert.

Die Kernaussage lautet sinngemäß: **Ein großes, zufällig initialisiertes neuronales Netz enthält ein kleines Teilnetz – ein sogenanntes Gewinnerlos oder Winning Ticket – das, wenn man es isoliert und mit seiner ursprünglichen Initialisierung trainiert, in höchstens ebenso vielen Trainingsschritten eine vergleichbare Genauigkeit erreicht wie das große Ursprungsnetz** (Frankle & Carbin, 2019, S. 2).

Entscheidend ist dabei: Nicht irgendein zufällig neu initialisiertes Teilnetz gewinnt, sondern nur eines mit genau der Initialisierung, die es bereits im ursprünglichen, großen Netz hatte.

Lassen Sie mich kurz die zentralen Begriffe klären. Mit „isoliert trainiert" ist gemeint, dass beim weiteren Training ausschließlich die Verbindungen des Teilnetzes aktualisiert werden – alle übrigen, entfernten Gewichte bleiben fest auf null fixiert. Die Bezeichnung „Winning Ticket" spielt bewusst auf die Lotterie an: Jedes einzelne Gewicht im großen Netz ist wie ein Los, das bei der zufälligen Initialisierung gezogen wird; nur eine kleine Kombination dieser Lose – eben das Gewinnerlos – erweist sich am Ende als tatsächlich eigenständig trainierbar.

Und das Ausgangsnetz bezeichnen Frankle und Carbin bewusst als „dicht", weil zu Beginn noch alle Verbindungen aktiv sind – im Gegensatz zum späteren, spärlichen Teilnetz, das nach dem Pruning übrig bleibt.

---

## FOLIE 7 – DIE LOTTERY TICKET CONJECTURE
**(ca. 1:15 Min.)**

Die Hypothese selbst behauptet zunächst nur, dass ein Gewinnerlos existiert – sie erklärt aber noch nicht, warum es sich in einem dichten Netz überhaupt finden lässt.

Genau diese Erklärung liefern Frankle und Carbin (2019) am Ende ihrer Ergebnisse mit einer zweiten, weiterführenden und von ihnen selbst ausdrücklich als ungetestet bezeichneten Vermutung: der **Lottery Ticket Conjecture**.

Sie lautet sinngemäß: **Der stochastische Gradientenabstieg sucht gewissermaßen gezielt eine Teilmenge gut initialisierter Gewichte aus einem dichten Netz heraus und trainiert vor allem diese Teilmenge besonders wirksam.**

Daraus leiten die Autoren nun tatsächlich die Erklärung für die Rolle der Überparametrisierung ab, die wir am Anfang gesucht hatten: Dichte, zufällig initialisierte Netze lassen sich deshalb leichter trainieren als die spärlichen Netze, die man durch Pruning erhält, weil ein dichtes Netz schlicht mehr mögliche Teilnetze enthält – und damit eine höhere Chance besteht, dass sich darunter ein Gewinnerlos befindet, das der Optimierungsprozess auch tatsächlich finden und trainieren kann.

Wichtig ist hier die Formulierung: Frankle und Carbin sprechen ausdrücklich von einer Vermutung, die sie in dieser Arbeit nicht empirisch prüfen, sondern nur als Erklärungsversuch anbieten. Genau das macht sie für die Praxis aber interessant: Sie liefert eine mögliche Antwort auf die Frage, warum überparametrisierte Netze überhaupt so gut trainierbar sind.

---

## FOLIE 8 – WINNING TICKETS FINDEN MIT IMP
**(ca. 1:35 Min.)**

Wie findet man nun ein solches Winning Ticket konkret? Frankle und Carbin (2019) schlagen dafür das sogenannte **iterative Magnitude Pruning (IMP)** vor.

Das zentrale Experiment läuft in vier Schritten ab:

1. **Im ersten Schritt** initialisiert man das Netz zufällig – diese Startwerte, θ₀, muss man sich unbedingt merken.

2. **Im zweiten Schritt** trainiert man das vollständige Netz für j Iterationen.

3. **Im dritten Schritt** entfernt man p Prozent der Parameter, wobei man die Gewichte mit dem kleinsten Betrag auswählt, und erhält so eine Pruning-Maske.

4. **Im vierten, entscheidenden Schritt** werden die verbleibenden, nicht entfernten Gewichte nicht auf ihrem aktuellen, trainierten Wert belassen, sondern exakt auf ihren ursprünglichen Initialisierungswert θ₀ zurückgesetzt – genau das ist das Gewinnerlos.

Beschrieben ist das zunächst als einmaliges, sogenanntes One-Shot-Verfahren. Der Fokus der Arbeit liegt aber auf der iterativen Variante: Hier wird über n Runden hinweg trainiert, geprunt und zurückgesetzt, wobei jede Runde jeweils die p^(1/n)-Prozent der Gewichte entfernt, die die vorherige Runde überlebt haben – sodass am Ende insgesamt p Prozent aller ursprünglichen Gewichte entfernt sind.

Frankle und Carbin zeigen, dass diese iterative Variante zuverlässiger kleinere Winning Tickets findet als einmaliges Pruning, allerdings auch deutlich teurer ist, weil das Netz dafür mehrfach hintereinander trainiert werden muss.

---

## FOLIE 9 – ERGEBNISSE: VOLLVERBUNDENE NETZE (LENET-300-100)
**(ca. 1:35 Min.)**

Schauen wir uns konkret an, wie Frankle und Carbin (2019) Winning Tickets in einem vollverbundenen Netz identifizieren und was dabei tatsächlich herauskommt, am Beispiel des Lenet-300-100-Netzes auf MNIST.

Methodisch läuft das schichtweise: In den beiden Hidden-Layern werden pro Runde 20 Prozent der betragskleinsten Gewichte entfernt, die Ausgabeschicht nur halb so schnell, mit 10 Prozent, bei Gaussian-Glorot-Initialisierung und Adam als Optimierer.

Und jetzt zu den beiden Kurven, die ich Ihnen zeige, weil sie das eigentliche Ergebnis viel klarer machen als reine Zahlen.

Die **linke Kurve** zeigt die Testgenauigkeit gegenüber dem Originalnetz, aufgetragen über den Anteil verbleibender Gewichte. Sie sehen ein klassisches Muster, das die Autoren selbst als **Occam's Hill** bezeichnen:

- Die Genauigkeit steigt zunächst an, je mehr man beschneidet
- Erreicht ihren Höhepunkt bei rund 13,5% verbleibender Größe mit einem Plus von 0,3 Prozentpunkten
- Fällt danach wieder ab, bis sie bei 3,6% wieder auf dem Ausgangsniveau landet
- Darunter fällt sie deutlich ab

Die **rechte Kurve** zeigt dasselbe Prinzip für die Trainingsgeschwindigkeit:

- Bei 21,1% verbleibender Größe konvergiert das Winning Ticket 38% früher als das Originalnetz (der Tiefpunkt der Kurve)
- Die Leistung kehrt bei 3,6% zum Ausgangsniveau zurück und verschlechtert sich bei noch stärkerem Pruning deutlich

Das **entscheidende Kontrollexperiment** bestätigt, dass es wirklich an der Initialisierung liegt: Setzt man dieselbe Maske mit einer neu gewürfelten Initialisierung ein, bricht die Genauigkeit schon ab etwa 21% verbleibender Größe ein – deutlich früher als beim echten Winning Ticket.

---

## FOLIE 10 – ERGEBNISSE: CONVOLUTIONAL NETWORKS (CONV-2/4/6)
**(ca. 1:25 Min.)**

Jetzt schauen wir uns an, wie Lottery Tickets in echten, praktischen Convolutional Networks funktionieren – und das ist der spannende Teil.

**Zur Methodik:** Bei den flacheren Architekturen Conv-2, Conv-4 und Conv-6 nutzen wir schichtweises Pruning: 20 Prozent bei vollverbundenen Schichten, 10 bis 15 Prozent bei Convolutional-Schichten pro Runde. Bei tieferen Netzen wie VGG-19 und ResNet-18 müssen wir auf globales Pruning wechseln – der Grund ist praktisch: Die Layer-Größen variieren dort so extrem, dass schichtweises Pruning kleine Schichten zum Engpass machen würde. Diese tieferen Netze benötigen zudem niedrigere Lernraten oder Learning-Rate-Warmup, um überhaupt Winning Tickets zu finden.

**Und jetzt zu den Ergebnissen – hier wird es beeindruckend:** Alle drei Netze zeigen das typische Occam's-Hill-Muster, aber schaut man auf die Höhe der Genauigkeitskurven, sieht man sofort einen **qualitativen Unterschied** zu Lenet:

- **Conv-2** erreicht +3,4 Prozentpunkte Gewinn bei 4,6% verbleibender Gewichtsgröße
- **Conv-4** erreicht +3,5 Prozentpunkte bei 11,1%
- **Conv-6** erreicht +3,3 Prozentpunkte bei 26,4%

Je tiefer das Netz, desto später, also bei größerer Netzgröße, liegt das Optimum – das ist interessant, weil es zeigt, dass größere Netze auch bei weniger aggressivem Pruning ihre Winning Tickets behalten.

Bei der **Trainingsgeschwindigkeit** ergibt sich ein ähnliches Muster: Conv-2 und Conv-4 konvergieren 3,5-mal schneller zum Optimum, Conv-6 immerhin noch 2,5-mal schneller als ihre Original-Versionen.

**Der kritische Vergleich:** Erinnern Sie sich an Lenet? Dort war der Genauigkeitsgewinn gerade mal 0,3 Prozentpunkte. Hier bei den Convolutional Networks erhalten wir 3,3 bis 3,5 Prozentpunkte – das ist das **elffache des Effekts**. Das Muster bleibt gleich, aber in praktischen, tieferen Netzen ist der Lottery Ticket Effekt exponentiell stärker. Das macht die Methode industriell relevant.

---

## FOLIE 11 – KRITISCHE EINORDNUNG
**(ca. 1:35 Min.)**

Bevor ich zusammenfasse, möchte ich die Hypothese noch kurz kritisch einordnen.

**Erstens** setzen sich Frankle und Carbin (2019) in ihrer eigenen Diskussion bereits mit einer wichtigen Gegenposition auseinander: der Arbeit von Liu et al. (2019). Liu et al. (2019) finden, dass geprunte Netze auch bei zufälliger Reinitialisierung gut trainierbar sind, was den eigenen Reinitialisierungs-Experimenten von Frankle und Carbin zunächst zu widersprechen scheint.

Konkret zeigen sie für VGG-19 auf CIFAR-10 – demselben Setup, das auch Frankle und Carbin verwenden – dass ein bis zu 80 Prozent gepruntes Netz bei zufälliger Reinitialisierung die Genauigkeit des Originalnetzes erreicht, und Frankle und Carbin bestätigen das für diesen Sparsity-Bereich sogar selbst.

Entscheidend ist die Fortsetzung: Prunt man deutlich stärker, bis zu 98,5% bei VGG-19, finden Frankle und Carbin weiterhin Winning Tickets, während zufällig reinitialisierte Netze bei dieser Sparsity deutlich schlechter abschneiden.

Ihre eigene Einordnung: Bis zu einem gewissen Grad an Überparametrisierung lassen sich Netze auch ohne die exakte ursprüngliche Initialisierung erfolgreich trainieren, jenseits dieses Punktes wird die glückliche ursprüngliche Initialisierung zunehmend notwendig.

**Zweitens** bestätigt sich die bereits erwähnte methodische Grenze: Bei VGG-19 und ResNet-18 funktioniert iteratives Magnitude Pruning nur bei niedrigerer Lernrate oder mit Warmup zuverlässig.

**Und drittens** liefert die Folgeforschung wichtige Erkenntnisse dazu, was ein Winning Ticket eigentlich ausmacht:

- **Zhou et al. (2019)** zeigen, dass primär das Vorzeichen der ursprünglichen Gewichte entscheidend ist, weniger deren exakter Betrag – sie prägen dafür den Begriff **Supermask**.
- **Morcos et al. (2019)** zeigen, dass Winning Tickets zumindest innerhalb ähnlicher Bilddatensätze und Optimierungsverfahren teilweise übertragbar sind.

Insgesamt zeigt sich: Die Grundidee ist empirisch gut belegt, muss aber je nach Netzarchitektur und Trainingssetup angepasst und differenziert betrachtet werden.

---

## FOLIE 12 – ZUSAMMENFASSUNG UND FAZIT
**(ca. 1:05 Min.)**

Fassen wir zusammen.

**Die zentrale Erkenntnis:** Die Lottery Ticket Hypothesis erklärt ein fundamentales Phänomen des Deep Learning: Große, überparametrisierte Netze funktionieren in der Praxis hervorragend, weil sie von der Initialisierung an ein hocheffizientes, kleines Teilnetz enthalten – ein sogenanntes Winning Ticket. Mit diesem Ticket, richtig initialisiert, erreicht man trainierbare Genauigkeit mit bis zu 98% weniger Parametern. Das iterative Magnitude Pruning macht solche Tickets systematisch auffindbar – nicht nur in einfachen Netzen wie Lenet, sondern in praktischen, industriellen Architekturen wie Conv-2 bis Conv-6, VGG und ResNet.

**Warum ist das wichtig? Vier konkrete Implikationen:**

1. **Effizienzsprung:** 2,5- bis 3,5-fache Konvergenzgeschwindigkeit bei gleicher Genauigkeit – das ist ein direkter Kostensparfaktor beim Training großer Modelle.

2. **Modellkompression:** Reduzierung auf 1–4% der ursprünglichen Gewichte ohne Genauistverlust. Das macht die Deployment von KI-Systemen auf Smartphones und Edge-Devices praktikabel.

3. **Verständnis von Überparametrisierung:** Die Hypothese liefert eine konkrete Erklärung, warum wir so große Netze überhaupt trainieren können – die Überparametrisierung ist nicht Zufall, sondern hilft, die Lottery Tickets zu finden.

4. **Katalysator für neue Forschung:** Von Supermasks (Zhou et al., 2019), die zeigen, dass Vorzeichen der Gewichte entscheidender sind als ihr Betrag, über die Übertragbarkeit von Winning Tickets (Morcos et al., 2019) bis zu Rewinding-Strategien für tiefe Netze (Frankle et al., 2020) – die Hypothese hat ganze Forschungsrichtungen geöffnet.

**Fazit:** Die Lottery Ticket Hypothesis ist keine mathematische Invariante, sondern eine empirisch robuste, aktiv erforschte Erklärung mit praktischen Konsequenzen. Sie bildet einen Schlüsselbaustein auf dem Weg zu effizienterem, kostengünstiger trainierten und leichter deploybaren Deep Learning Systemen.

Vielen Dank für Ihre Aufmerksamkeit – ich freue mich auf Ihre Fragen.

---

## FOLIE 13 – LITERATURVERZEICHNIS
**(ca. 0:10 Min.)**

Auf dieser letzten Folie finden Sie alle verwendeten Quellen im APA-Siebte-Auflage-Format zum Nachschlagen – dasselbe Literaturverzeichnis liegt auch am Ende dieses Redemanuskripts vor. Ich gehe damit direkt in die Fragerunde über.

---

## Metainformationen

**Gesamtwortzahl (Sprechtext):** ca. 2.650 Wörter  
**Geschätzte Sprechdauer bei 150–165 Wörtern/Minute (inkl. Sprechpausen):** ca. 16–18 Minuten

*Bei Bedarf lässt sich Folie 11 (Kritische Einordnung) für ein strengeres 15-Minuten-Zeitlimit leicht kürzen.*

---

## LITERATURVERZEICHNIS

Alle im Redemanuskript zitierten Quellen (APA, 7. Auflage)

Frankle, J., & Carbin, M. (2019). The lottery ticket hypothesis: Finding sparse, trainable neural networks. In *International Conference on Learning Representations* (ICLR). https://arxiv.org/abs/1803.03635

Frankle, J., Dziugaite, G. K., Roy, D. M., & Carbin, M. (2020). Linear mode connectivity and the lottery ticket hypothesis. In *Proceedings of the 37th International Conference on Machine Learning* (ICML). https://arxiv.org/abs/1912.05671

Han, S., Pool, J., Tran, J., & Dally, W. (2015). Learning both weights and connections for efficient neural networks. In *Advances in Neural Information Processing Systems* (Vol. 28). https://arxiv.org/abs/1506.02626

Liu, Z., Sun, M., Zhou, T., Huang, G., & Darrell, T. (2019). Rethinking the value of network pruning. In *International Conference on Learning Representations* (ICLR). https://arxiv.org/abs/1810.05270

Morcos, A. S., Yu, H., Paganini, M., & Tian, Y. (2019). One ticket to win them all: Generalizing lottery ticket initializations across datasets and optimizers. In *Advances in Neural Information Processing Systems* (Vol. 32). https://arxiv.org/abs/1906.02773

Zhou, H., Lan, J., Liu, R., & Yosinski, J. (2019). Deconstructing lottery tickets: Zeros, signs, and the supermask. In *Advances in Neural Information Processing Systems* (Vol. 32). https://arxiv.org/abs/1905.01067
