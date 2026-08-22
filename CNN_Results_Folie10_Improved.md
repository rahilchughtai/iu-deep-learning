# FOLIE 10: ERGEBNISSE BEI CONVOLUTIONAL NETWORKS
## Verbesserte Version mit Bullet Points und prägnanten Ergebnissen

---

## Struktur der Folie

### Oberer Teil: Methodisches Vorgehen

**Titel:** Ergebnisse: Convolutional Networks (Conv-2/4/6)

#### Methodische Anpassungen
- **Shallow Networks (Conv-2, Conv-4, Conv-6):**
  - Schichtweises Pruning: 20% in vollverbundenen Schichten
  - Convolutional-Schichten: 10–15% pro Runde
  
- **Deep Networks (VGG-19, ResNet-18):**
  - Wechsel zu globalem Pruning (nicht schichtweise)
  - Grund: Layer-Größen variieren zu stark → Flaschenhals bei schichtweisem Pruning
  - Erforderlich: Niedrigere Lernrate oder Learning-Rate-Warmup

---

## Unterer Teil: Graphische Ergebnisse (3 Kurven)

### Grafik 1: Accuracy bei Early-Stop (Test)
**Occam's Hill Pattern – Genauigkeitsgewinn**

| Architektur | Max. Genauigkeitsgewinn | Optimale Sparsity | Vergleich zu Lenet-300-100 |
|-------------|------------------------|--------------------|---------------------------|
| **Conv-2** | +3,4 Prozentpunkte | 4,6% verbleibend | 11x größer |
| **Conv-4** | +3,5 Prozentpunkte | 11,1% verbleibend | 11x größer |
| **Conv-6** | +3,3 Prozentpunkte | 26,4% verbleibend | 11x größer |

**Beobachtung:** Je tiefer das Netz, desto früher (bei größerer verbleibender Größe) liegt das Optimum.

---

### Grafik 2: Konvergenzgeschwindigkeit (Early-Stop Iteration)
**Trainingsgeschwindigkeit im Vergleich zum Original-Netz**

| Architektur | Konvergenz-Speedup |
|-------------|-------------------|
| **Conv-2** | 3,5× schneller |
| **Conv-4** | 3,5× schneller |
| **Conv-6** | 2,5× schneller |

**Trend:** Auch tiefere Netze konvergieren deutlich schneller beim Winning Ticket.

---

### Grafik 3: Trainings-Accuracy
**Verlauf der Trainings-Accuracy über Sparsity**

- Paralleles Muster zu Test-Accuracy
- Kein Overfitting-Problem bei geprunten Winning Tickets
- Stabile Leistung über breite Sparsity-Range

---

## Kontrollexperiment: Reinitialisierung
**Vergleich: Winning Ticket vs. Reinitialisiertes Netz**

```
Winning Ticket (orig. Initialisierung) | Reinitialisiert (zufällig)
├─ Conv-2/4/6: Stabil bis 4-11% Sparsity | └─ Massive Genauitätsverluste
├─ Occam's Hill Pattern erhalten        | └─ Kein Hill-Pattern
└─ Beweis: Es geht um Initialisierung    └─ Beweis: Struktur allein reicht nicht
```

---

## Key Findings: CNN vs. Fully-Connected

### Vergleich Lenet-300-100 (FC) vs. Conv-2/4/6

| Metrik | Lenet (FC) | Conv-Netze | Faktor |
|--------|-----------|-----------|--------|
| **Genauigkeitsgewinn** | +0,3% | +3,3–3,5% | **10–11× höher** |
| **Konvergenz-Speedup** | 38% schneller | 2,5–3,5× schneller | **7–9× höher** |
| **Lottery Ticket Effect** | Klein, subtil | Signifikant, robust | Stark ausgeprägt |

**Interpretation:** Der Lottery Ticket Effekt ist bei komplexeren, tieferen Architekturen systematisch stärker!

---

## Take-Aways für die Folie

1. **Skalierbarkeit:** Lottery Tickets funktionieren auch bei tieferen Netzen
2. **Praktischer Nutzen:** Speedup von 2,5–3,5× ist industriell relevant
3. **Architektur-Abhängigkeit:** Methodische Anpassungen sind wichtig (global vs. schichtweise Pruning)
4. **Konsistenz:** Das „Hill"-Pattern zeigt sich konsistent über alle Architekturen

---

## Beschriftungen für Folien-Elemente

### Linke Grafik (Accuracy):
**"Occam's Hill: Genauigkeit steigt bis zur Sparsity, dann Abfall"**

Annotationen:
- Conv-2: Peak bei 4,6% (+3,4%)
- Conv-4: Peak bei 11,1% (+3,5%)
- Conv-6: Peak bei 26,4% (+3,3%)

### Mittlere Grafik (Early-Stop Iteration):
**"Winning Tickets konvergieren 2,5–3,5× schneller"**

### Rechte Grafik (Train Accuracy):
**"Stabile Trainingsgenauigkeit – Kein Overfitting"**

---

## Optionale Ergänzung: Deep Networks Hinweis
*Kleine Notiz auf der Folie:*

"VGG-19 & ResNet-18 erfordern globales Pruning + Learning-Rate-Anpassung"
