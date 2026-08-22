# FOLIE 10 & 12: VERBESSERTE VERSIONEN FÜR PRÄSENTATION

## FOLIE 10: CONVOLUTIONAL NETWORKS – BULLET POINTS

### Slide Titel
**Ergebnisse: Convolutional Networks (Conv-2/4/6)**

---

### OBEN LINKS: Methodische Anpassungen
**Pruning-Strategien nach Netztiefe:**

**Flache Netze (Conv-2, Conv-4, Conv-6):**
- Schichtweises Pruning
- Vollverbundene Schichten: 20% pro Runde
- Convolutional-Schichten: 10–15% pro Runde

**Tiefe Netze (VGG-19, ResNet-18):**
- ⚠️ Wechsel zu globalem Pruning
- Grund: Layer-Größenvarianz würde Flaschenhals erzeugen
- Erfordert: Niedrigere Learning Rate oder Warmup

---

### OBEN RECHTS: Ergebnisse auf einem Blick

| Architektur | Accuracy Gewinn | Optimale Sparsity | Speedup |
|:------------|:---------------:|:------------------:|:--------:|
| Conv-2 | +3,4% | 4,6% | 3,5× |
| Conv-4 | +3,5% | 11,1% | 3,5× |
| Conv-6 | +3,3% | 26,4% | 2,5× |

**Vergleich zu Lenet-300-100:** 11× höherer Genauigkeitsgewinn!

---

### UNTEN: Grafiken (3 Subplots)

#### Grafik A: Test Accuracy (Occam's Hill)
```
Genauigkeit ↑
           │     Conv-2 ╱╲
           │          ╱  ╲
           │    Conv-4╱────╲
           │        ╱        ╲
           │  Conv-6╱──────────╲
           │      ╱              ╲___
           └─────────────────────────→ % Gewichte verbleibend
                    4,6%  11,1%  26,4%
                    (Peak-Positionen)
```

**Annotation:** "Hill-Shape konsistent; Tiefere Netze brauchen mehr Parameter"

#### Grafik B: Konvergenzgeschwindigkeit
```
Iterations ↓
           │  Conv-2: 3,5× schneller ├──┤
           │  Conv-4: 3,5× schneller ├──┤
           │  Conv-6: 2,5× schneller ├─┤
           │  Original Netz         ├────────┤
           └───────────────────────────────→
```

**Annotation:** "Winning Tickets konvergieren 2,5–3,5× schneller"

#### Grafik C: Train Accuracy
- Paralleles Muster zu Test Accuracy
- Keine Overfitting-Probleme

**Annotation:** "Stabile Generalisierung über alle Sparsity-Level"

---

### KONTROLLEXPERIMENT (Kleine Text-Box)
**Reinitialisierung zeigt: Initialisierung ist entscheidend**

→ Dieselbe Maske + zufällige Neuitialisierung = Massive Genauitverluste  
→ Beweis: Struktur allein reicht nicht; Winning Ticket = Glückliche Initialisierung

---

## FOLIE 12: ZUSAMMENFASSUNG & FAZIT – VERBESSERT

### Slide Titel
**Zusammenfassung und Fazit**

---

### HAUPTTEIL (3 Spalten oder Sektionen)

#### Spalte 1: Was ist die Hypothese?
**Kernaussage in 3 Sätzen:**

- Große Netze enthalten kleine, effiziente Subnetze (Winning Tickets)
- Mit der richtigen, ursprünglichen Initialisierung trainierbar
- Bis zu 98% Parameterreduktion ohne Genauistverlust

---

#### Spalte 2: Warum ist das praktisch relevant?

**4 konkrete Impacts:**

1. **Effizienz**
   - 2,5–3,5× schneller trainieren
   - Direkter ROI bei großen Modellen

2. **Compression**
   - 1–4% der ursprünglichen Gewichte
   - Deployment auf Edge-Devices möglich

3. **Verständnis**
   - Erklärt, warum Überparametrisierung hilft
   - Nicht bloßer Zufall, sondern systematisch

4. **Forschung**
   - Supermasks, Transfer-Learning, Rewinding
   - Ganze neue Forschungsrichtung

---

#### Spalte 3: Status & Ausblick

**Ist es ein Naturgesetz?**
- ❌ Nein – empirisch robust, aber nicht universell
- ✅ Wirksam bei vielen modernen Architekturen
- 🔄 Noch aktiv erforscht und verfeinert

**Bottom Line:**
> Ein fundamentaler Baustein für effizienteres,  
> kostengünstiger trainierbares und leichter  
> deploybares Deep Learning

---

### FOOTER / ABSCHLUSS

**Vielen Dank für Ihre Aufmerksamkeit!**

*Ich freue mich auf Ihre Fragen und zur anschließenden Diskussion.*

---

## VISUELLE EMPFEHLUNGEN

### Für Folie 10:

**Farbschema:**
- Conv-2: Blau
- Conv-4: Orange  
- Conv-6: Grün
(durchgehend alle 3 Grafiken verwenden!)

**Schriftgrößen:**
- Titel: 44pt
- Tabelle: 18pt
- Legenden: 14pt

**Layout:**
- Oben: Methodische Info (klein, referenziell)
- Mitte: Ergebnisstabelle (mittig, prominent)
- Unten: 3 Grafiken nebeneinander (2:1 Höhen-Breitenverhältnis)

---

### Für Folie 12:

**Layout-Option A (Empfohlen):**
```
┌────────────────────────────────────────────┐
│          ZUSAMMENFASSUNG UND FAZIT         │
├──────────────────┬──────────────────┬──────┤
│   Was ist die    │ 4 Praktische     │Status│
│   Hypothese?     │ Implikationen    │&     │
│                  │                  │      │
│   • Punkt 1      │ 1. Effizienz    │• Aktiv
│   • Punkt 2      │ 2. Kompression  │  erforscht
│   • Punkt 3      │ 3. Verständnis  │• Robust,
│                  │ 4. Forschung    │  aber nicht
│                  │                  │  universell
└──────────────────┴──────────────────┴──────┘
```

**Farben:**
- Hintergrund: Hellgrau oder Weiß
- Akzente: Grün (für positive Implikationen)
- Hervorhebung: Kontrast für "Bottom Line"

---

## TIMING-HINWEISE

- **Folie 10:** 1:25 Min. (verkürzt von 1:45 Min.)
  - Schneller vorbeilesen durch Struktur
  - Mehr Fokus auf Vergleich zu Lenet
  
- **Folie 12:** 1:05 Min. (verkürzt von 1:10 Min.)
  - Prägnanter formuliert
  - Wirkungsvoller abschließen

**Gesamtzeitersparnis:** ~20 Sekunden
**Neue Gesamtdauer:** ~15:40–15:50 Min. (statt 16–18 Min.)
