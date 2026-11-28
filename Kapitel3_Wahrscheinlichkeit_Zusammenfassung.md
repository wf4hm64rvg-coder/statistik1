# Kapitel 3: Wahrscheinlichkeit (Probability) – Zusammenfassung

> **Grundlage:** Kapitel 3 «Probability», S. 97–149, inklusive Anhang.
> **Lücke:** Nur S. 134 lag nicht vor, dort stehen ausschliesslich Übungen.

---

## 0. Aufbau des Kapitels

| Abschnitt | Inhalt |
|---|---|
| 3.1 | Zufallsexperiment, Ergebnisse, Ereignisse (Mengenlehre) |
| 3.2 | Wahrscheinlichkeit und ihre Axiome: klassisch, Kombinatorik, relative Häufigkeit, subjektiv |
| 3.3 | Rechenregeln: Komplement, Addition, **bedingte Wahrscheinlichkeit**, Multiplikation, **Unabhängigkeit** |
| 3.4 | Bivariate Wahrscheinlichkeiten (Kreuztabellen), Randwahrscheinlichkeiten, **Odds**, **Overinvolvement Ratios** |
| 3.5 | **Satz von Bayes**, subjektive Wahrscheinlichkeiten im Management (Prior → Posterior) |
| Anhang | Drei Mengen-Identitäten (Results 1–3) |

### Roter Faden
1. **Sprache aufbauen** (3.1): Was ist ein Ereignis, wie kombiniert man Ereignisse?
2. **Zahlen zuordnen** (3.2): Woher kommt eine Wahrscheinlichkeit, und welche Regeln muss sie erfüllen?
3. **Rechnen** (3.3): zusammengesetzte Ereignisse, Bedingungen, Unabhängigkeit.
4. **Zwei Merkmale gleichzeitig** (3.4): Kreuztabellen, Odds, Overinvolvement.
5. **Umkehren und aktualisieren** (3.5): Bayes, also neue Information verarbeiten.

### Einleitung: worum es geht
- Menschen **unterschätzen den Zufall**: Glück wird oft als Können gedeutet, Zufall als Gesetzmässigkeit. Das Buch verweist dazu auf Taleb, *Fooled by Randomness*.
- Die Welt ist **nicht deterministisch**. Wer Wahrscheinlichkeitsmodelle aufstellen und anwenden kann, trifft bessere Geschäftsentscheide.
- Es gibt aber auch **«Black Swans»**: seltene, folgenschwere Ereignisse, für die man kein Wahrscheinlichkeitsmodell aufstellen kann. Beispiele im Buch sind die Finanzkrise 2008 und Fukushima 2011.
- Später dienen Wahrscheinlichkeitsmodelle dazu, aus beobachteten Daten auf den zugrunde liegenden Prozess zu schliessen (Inferenz).

---

## 1. Abschnitt 3.1: Grundbegriffe

### Begriffe

| Begriff (DE) | Englisch (Buch) | Bedeutung | Notation |
|---|---|---|---|
| Zufallsexperiment | random experiment | Vorgang mit ≥ 2 möglichen Ergebnissen; man weiss nicht im Voraus, welches eintritt | – |
| Elementarereignis / Grundergebnis | basic outcome | ein einzelnes mögliches Ergebnis | O₁, O₂, … |
| Ergebnisraum | sample space | Menge **aller** Elementarereignisse | S |
| Ereignis | event | beliebige **Teilmenge** von S; tritt ein, wenn eines seiner Elementarereignisse eintritt | A, B, E |
| unmögliches Ereignis | null event | enthält kein Elementarereignis | ∅ |
| Schnittmenge | intersection | Ergebnisse, die in A **und** B liegen | A ∩ B |
| gemeinsame Wahrscheinlichkeit | joint probability | Wahrscheinlichkeit der Schnittmenge | P(A ∩ B) |
| Vereinigung | union | Ergebnisse, die in A **oder** B (oder beiden) liegen | A ∪ B |
| disjunkt / sich ausschliessend | mutually exclusive | keine gemeinsamen Ergebnisse | A ∩ B = ∅ |
| vollständig / erschöpfend | collectively exhaustive | zusammen decken sie ganz S ab | E₁ ∪ … ∪ E_K = S |
| Komplement / Gegenereignis | complement | alles in S, was **nicht** in A liegt | Ā |

**Zwei Bedingungen an die Elementarereignisse:**
1. Keine zwei können **gleichzeitig** eintreten (disjunkt).
2. Eines davon muss **sicher** eintreten (vollständig).

→ Die Elementarereignisse von S sind daher immer **disjunkt und vollständig**. Dasselbe gilt für A und Ā.

Bei K Ereignissen gelten sie als disjunkt, wenn **jedes Paar** (Eᵢ, Eⱼ) disjunkt ist.

### Vierfeldertafel (Tabelle 3.2)

|   | B | B̄ |
|---|---|---|
| **A** | A ∩ B | A ∩ B̄ |
| **Ā** | Ā ∩ B | Ā ∩ B̄ |

Bei disjunkten A und B ist das Feld A ∩ B **leer (∅)**.

### Leitbeispiel Baseball (Bsp. 3.1 und 3.3)

| | Ergebnis | P |
|---|---|---|
| O₁ | Safe hit | 0.30 |
| O₂ | Walk / hit by pitcher | 0.10 |
| O₃ | Strikeout | 0.10 |
| O₄ | Groundball out | 0.30 |
| O₅ | Fly ball out | 0.18 |
| O₆ | Base durch Fehler des Gegners | 0.02 |
| | **Summe** | **1.00** |

- A = «erreicht sicher die Base» = {O₁, O₂, O₆}
- B = «trifft den Ball» = {O₁, O₄, O₅, O₆}

| Operation | Ergebnis | Bedeutung |
|---|---|---|
| A ∩ B | {O₁, O₆} → P = 0.30 + 0.02 = **0.32** | trifft **und** erreicht die Base |
| A ∪ B | {O₁, O₂, O₄, O₅, O₆} | trifft **oder** erreicht die Base |
| Ā | {O₃, O₄, O₅} | erreicht die Base nicht |
| B̄ | {O₂, O₃} | trifft den Ball nicht |
| Ā ∩ B | {O₄, O₅} | trifft, ist aber trotzdem «out» |
| A ∪ Ā | S | immer so |

> Kleiner Fehler im Buch: Bei Bsp. 3.1 steht «one of the seven must occur». Es sind aber nur **sechs** Ergebnisse.

### Zweites Beispiel: Dow Jones an zwei Tagen (Bsp. 3.4)
O₁ = steigt an beiden Tagen, O₂ = nur am 1. Tag, O₃ = nur am 2. Tag, O₄ = an keinem Tag.
- A = «steigt am 1. Tag» = {O₁, O₂}, B = «steigt am 2. Tag» = {O₁, O₃}
- A ∩ B = {O₁}, A ∪ B = {O₁, O₂, O₃}, Ā = {O₃, O₄}, B̄ = {O₂, O₄}, Ā ∩ B = {O₃}

---

## 2. Abschnitt 3.2: Wahrscheinlichkeit und ihre Axiome

Eine Wahrscheinlichkeit liegt immer zwischen **0** (tritt sicher nicht ein) und **1** (tritt sicher ein).

### Drei Wahrscheinlichkeitsbegriffe im Vergleich

| | Klassisch | Relative Häufigkeit | Subjektiv |
|---|---|---|---|
| **Formel** | P(A) = N_A / N | P(A) = n_A / n (für n → ∞) | – (persönliche Einschätzung) |
| **Voraussetzung** | alle Ergebnisse **gleich wahrscheinlich** | viele Beobachtungen / Daten vorhanden | Wissen und Erfahrung einer Person |
| **Basis** | logisches Abzählen | beobachtete Daten | Überzeugungsgrad (degree of belief) |
| **Typisches Beispiel** | Würfel, Zufallsauswahl aus Regal | Statistiken, Volkszählung, Webdaten | Aktienkurs, Marktchancen, Pferderennen |
| **Formel-Nr.** | (3.3) | (3.6) | – |

### Klassische Wahrscheinlichkeit
**P(A) = N_A / N**: N_A = Anzahl der für A günstigen Ergebnisse, N = Anzahl aller Ergebnisse.

**Bsp. 3.5 (Tablets):** 3 iPads und 2 Samsung; man wählt zufällig 2. Es gibt N = 10 Paare, günstig (1 Apple + 1 Samsung) sind 3 · 2 = 6 → **P = 0.6**.

### Kombinatorik

**Leitfrage: Spielt die Reihenfolge eine Rolle?**

| Fall | Reihenfolge wichtig? | Formel | Beispiel |
|---|---|---|---|
| Alle x Objekte anordnen | ja | **x!** | 3 Objekte → 3! = 6 |
| x aus n auswählen und anordnen (**Permutation**) | ja | **Pₓⁿ = n! / (n−x)!** | 2 Buchstaben aus A–E → **20** |
| x aus n auswählen, ohne Reihenfolge (**Kombination**) | nein | **Cₓⁿ = n! / (x!·(n−x)!)** | 2 Tablets aus 5 → **10** |

- **0! = 1**
- **Cₓⁿ = Pₓⁿ / x!**, weil sich jede Auswahl auf x! Arten anordnen lässt. AB und BA sind dieselbe Kombination: 20 / 2! = 10.
- Andere Schreibweise: Cₓⁿ = (n über x).
- **Herleitung der Permutation (Kästchen-Logik):** n Möglichkeiten für das 1. Kästchen, n−1 für das 2., … und n−x+1 für das x-te.
- **Casio fx-991CW:** x!, nPr und nCr findest du unter CATALOG → Wahrscheinlichkeit (Probability).

#### Muster «Günstige / Mögliche» mit Kombinationen
- **Bsp. 3.7:** 8 Kandidaten (5 Männer, 3 Frauen), 4 Stellen; P(keine Frau) = C₄⁵ / C₄⁸ = 5/70 = **1/14**
- **Bsp. 3.8:** 10 Apple, 5 Samsung, 5 Huawei; man wählt 3; P(2 Apple + 1 Samsung) = C₂¹⁰ · C₁⁵ / C₃²⁰ = 225 / 1'140 ≈ **0.197**

**Schema:** Pro Gruppe die gewünschte Anzahl wählen, die Kombinationen **multiplizieren** und durch die Gesamtzahl teilen. Dieses Muster taucht später als *hypergeometrische Verteilung* wieder auf.

### Relative Häufigkeit
**P(A) = n_A / n**: Anteil der Fälle mit A in vielen Versuchen bzw. in einer Population, streng genommen der Grenzwert für n → ∞. Die Baseball-Werte sind so entstanden.

**Bsp. 3.9 (Autohaus Paderborn):** Ein Standort lohnt sich, wenn ≥ 40 % der Haushalte über € 75'000 verdienen. Die Volkszählung ergibt 0.566, eine Webquelle 0.570, berichtet wird **0.57**.
→ **Lehre:** Mit mehreren Quellen prüfen und beurteilen, ob die Abweichung klein genug ist.

### Subjektive Wahrscheinlichkeit
Sie drückt den **persönlichen Überzeugungsgrad** aus. Man erklärt sie über **faire Wetten**:
- P(Pferd gewinnt) = 0.4, also 40 : 60 → Fair ist: **3 $ gewinnen** bei Sieg und **2 $ verlieren** sonst.
- Kontrolle (eigene Ergänzung): Erwartungswert = 0.4 · 3 − 0.6 · 2 = **0** → fair.

Subjektive Wahrscheinlichkeiten sind **persönlich**. Verschiedene Personen bzw. Firmen kommen bei unterschiedlicher Information oder Interpretation zu unterschiedlichen Werten und Entscheiden.

### Die drei Axiome (Probability Postulates)
1. **0 ≤ P(A) ≤ 1**
2. **P(A) = Σ P(Oᵢ)** über alle Oᵢ in A
3. **P(S) = 1**

→ Die **Summe aller Elementarwahrscheinlichkeiten ist 1.** Das ist ein guter Kontrollcheck für jede Tabelle.

| # | Folgerung | Formel | Beispiel |
|---|---|---|---|
| 1 | n gleich wahrscheinliche Ergebnisse | P(Oᵢ) = 1/n | Würfel: 1/6 |
| 2 | A enthält n_A davon | P(A) = n_A / n | gerade Zahl: 3/6 |
| 3 | A, B **disjunkt** | P(A ∪ B) = P(A) + P(B) | Web-Werbung (Bsp. 3.10): 0.01 + 0.10 = **0.11** |
| 4 | E₁…E_K **vollständig** | P(E₁ ∪ … ∪ E_K) = 1 | – |

- **Bsp. 3.11:** Dow Jones mit 4 gleich wahrscheinlichen Ergebnissen: P(steigt an mind. 1 Tag) = 3/4 = **0.75**
- **Bsp. 3.12 (Ölfeld):** P(> 1 Mrd.) = 0.5 und P(> 2 Mrd.) = 0.1, die Teile sind disjunkt → P(1–2 Mrd.) = **0.4**

---

## 3. Abschnitt 3.3: Rechenregeln

### Komplementregel (3.7)
> **P(Ā) = 1 − P(A)**

Sie lohnt sich, wenn P(Ā) einfacher zu berechnen ist, typischerweise bei «**mindestens ein …**».
- **Bsp. 3.13 (Wipro):** 5 Inder und 3 Amerikaner, 4 Stellen; P(mind. 1 Amerikaner) = 1 − C₄⁵/C₄⁸ = 1 − 1/14 = **13/14**

### Additionssatz (3.8)
> **P(A ∪ B) = P(A) + P(B) − P(A ∩ B)**

- **Warum minus?** Die Überlappung ist in P(A) + P(B) doppelt gezählt (Venn-Diagramm Abb. 3.7).
- **Spezialfall disjunkt:** P(A ∩ B) = 0
- **Bsp. 3.14 (Handy):** 75 % wollen SMS, 80 % eine Kamera, 65 % beides → P(mind. eines) = 0.75 + 0.80 − 0.65 = **0.90**
- **Tipp aus dem Buch:** Zuerst die Angaben **als Wahrscheinlichkeiten hinschreiben**, dann die Formel anwenden.

### Bedingte Wahrscheinlichkeit (3.9)
Die Wahrscheinlichkeit von A, **wenn man weiss, dass B eingetreten ist**:

> **P(A | B) = P(A ∩ B) / P(B)**, sofern P(B) > 0
> **P(B | A) = P(A ∩ B) / P(A)**, sofern P(A) > 0

- **Idee:** Man schränkt den Ergebnisraum auf B ein. In der Tabelle betrachtet man nur die Zeile bzw. Spalte von B und teilt durch deren Total.
- **Als Häufigkeit:** P(A | B) ≈ n_{A∩B} / n_B
- **Praxis:** Ein Testmarkt-Erfolg erhöht die Erfolgswahrscheinlichkeit einer Marke. Zinserwartungen beeinflussen die Börseneinschätzung.

**Bsp. 3.15 (Handy, Tabelle 3.4):**

| | SMS | keine SMS | Total |
|---|---|---|---|
| **Kamera** | 0.65 | 0.15 | 0.80 |
| **keine Kamera** | 0.10 | 0.10 | 0.20 |
| **Total** | 0.75 | 0.25 | 1.00 |

- P(SMS | Kamera) = 0.65 / 0.80 = **0.8125**
- P(Kamera | SMS) = 0.65 / 0.75 = **0.8667**
- ⚠️ **P(A | B) ≠ P(B | A)**

**Das Buch empfiehlt, solche Aufgaben mit einer Tabelle zu lösen.** Man kommt auf dasselbe Ergebnis wie mit den Formeln, behält aber den Überblick besser.

### Multiplikationssatz (3.10)
Er ist die umgestellte Definition der bedingten Wahrscheinlichkeit:

> **P(A ∩ B) = P(A | B) · P(B) = P(B | A) · P(A)**

- **Bsp. 3.16:** 0.8125 · 0.80 = 0.65 ✓

**Bsp. 3.17: Heikle Fragen (Randomized Response)**
Ein Münzwurf entscheidet, welche Frage jemand beantwortet: (a) «Ist die letzte Ziffer deiner Sozialversicherungsnummer ungerade?» oder (b) «Hast du je bei einer Bewerbung gelogen?». Niemand weiss, welche Frage beantwortet wurde, deshalb antworten die Leute ehrlicher.
- Insgesamt sagen 37 % «Ja». P(E₁) = P(E₂) = 0.5, P(Ja | E₁) = 0.5
- P(E₁ ∩ Ja) = 0.5 · 0.5 = 0.25 → P(E₂ ∩ Ja) = 0.37 − 0.25 = 0.12
- P(Ja | E₂) = 0.12 / 0.50 = **0.24** → Etwa 24 % haben schon bei einer Bewerbung gelogen.
- Die Rechnung kombiniert Mengen-Zerlegung, Multiplikationssatz und bedingte Wahrscheinlichkeit, ein typisches Prüfungsmuster.

### Statistische Unabhängigkeit (3.11)
A und B sind **unabhängig**, wenn das Wissen über B nichts an P(A) ändert:

> **P(A ∩ B) = P(A) · P(B)**
> gleichwertig dazu: **P(A | B) = P(A)** bzw. **P(B | A) = P(B)**

- K Ereignisse sind **gegenseitig unabhängig**, wenn P(E₁ ∩ … ∩ E_K) = P(E₁) · … · P(E_K).
- **Unabhängigkeit prüfen:** P(A) · P(B) ausrechnen und mit P(A ∩ B) vergleichen.
  - Tabelle 3.4 (Handy): 0.75 · 0.80 = 0.60 ≠ 0.65 → **abhängig**
  - Tabelle 3.5 (Variante): gleiche Randwerte, Feld = 0.60 → **unabhängig**
- **Bsp. 3.18 (Studienabschlüsse):** 54 % der Abschlüsse gehen an Frauen, 20 % sind in Business, 8 % sind Frauen in Business.
  - 0.54 · 0.20 = 0.108 ≠ 0.08 → **abhängig**
  - P(Frau | Business) = 0.08 / 0.20 = 0.40 < 0.54. Frauen sind in Business also untervertreten.
- Manchmal folgt Unabhängigkeit **aus der Natur des Experiments**, z. B. bei wiederholten Münzwürfen oder Geräten aus verschiedenen Produktionslinien.
  - **Bsp. 3.19:** 3 Computer, je 90 % ohne Reparatur → P(alle 3) = 0.9³ = **0.729**
- ⚠️ **Unabhängigkeit ist eine Annahme und muss begründet werden.** Hängen die 3 Computer am selben Stromkreis ohne Überspannungsschutz, kann ein einziger Stromstoss alle gleichzeitig treffen. Dann sind die Ausfälle **nicht** unabhängig, und 0.729 wäre zu optimistisch.

### Disjunkt vs. unabhängig ⚠️ (häufige Prüfungsfrage)

| | Disjunkt (mutually exclusive) | Unabhängig (independent) |
|---|---|---|
| Bedeutung | können **nicht gleichzeitig** eintreten | eines **beeinflusst** das andere **nicht** |
| Schnitt | P(A ∩ B) = **0** | P(A ∩ B) = **P(A)·P(B)** |
| Wenn A eintritt … | … kann B **sicher nicht** eintreten | … bleibt P(B) gleich |
| Zusammenhang | Disjunkte Ereignisse mit P > 0 sind **immer abhängig**. | – |

### Überraschende Ergebnisse mit der Komplementregel

**Bsp. 3.20: Geburtstagsproblem**
Wie gross ist die Wahrscheinlichkeit, dass in einer Gruppe von M Personen mindestens 2 am selben Tag Geburtstag haben?
- **Vereinfachende Annahmen:** Der 29. Februar zählt als 1. März, alle 365 Tage sind gleich wahrscheinlich, und die Gruppe ist eine Zufallsstichprobe.
- A direkt zu berechnen wäre mühsam, weil es auch mehrere Paare geben kann. Deshalb rechnet man über das Komplement Ā = «alle haben verschiedene Geburtstage».
  - Mögliche Geburtstagskombinationen: 365ᴹ
  - Alle verschieden: 365 · 364 · … · (365−M+1). Das ist eine **Permutation** von M aus 365.
- **P(A) = 1 − (365 · 364 · … · (365−M+1)) / 365ᴹ**

| M | 10 | 20 | 22 | **23** | 30 | 40 | 60 |
|---|---|---|---|---|---|---|---|
| P(A) | 0.117 | 0.411 | 0.476 | **0.507** | 0.706 | 0.891 | 0.994 |

- Ab **23 Personen** ist P(A) **> 0.5**, bei 60 Personen ist es fast sicher.
- **Grund:** Ein einzelnes Paar hat nur Wahrscheinlichkeit 1/365, aber die Zahl der Paare wächst schnell. Viele einzeln unwahrscheinliche Ereignisse sind **zusammen** recht wahrscheinlich.
- Das Beispiel verbindet drei Werkzeuge aus dem Kapitel: Komplementregel, Permutation und klassische Wahrscheinlichkeit.

**Bsp. 3.21 (Airline-Gutscheine):** Jeder Gutschein gewinnt mit Wahrscheinlichkeit 1/325, die Gutscheine sind unabhängig.
- P(kein Gewinn bei M Gutscheinen) = (324/325)ᴹ → P(mind. 1 Gewinn) = 1 − (324/325)ᴹ
- Für ≥ 0.5 braucht es **M = 225** Gutscheine, nicht 163 (≈ 325/2), wie man naiv denken würde.
- Der naive Ansatz addiert die Einzelwahrscheinlichkeiten und **vergisst die Schnittmengen**, also Fälle mit mehreren Gewinnen.

---

## 4. Abschnitt 3.4: Bivariate Wahrscheinlichkeiten

### Grundidee
Zwei **verschiedene Merkmale** werden gleichzeitig betrachtet:
- Merkmal 1: A₁, …, A_H (z. B. Fernsehverhalten)
- Merkmal 2: B₁, …, B_K (z. B. Einkommen)

Innerhalb jedes Merkmals sind die Kategorien **disjunkt und vollständig**. Die Schnitte Aᵢ ∩ Bⱼ bilden die Elementarereignisse, dargestellt als **Kreuztabelle** (two-way table).

| Begriff | Englisch | Was | Wo in der Tabelle |
|---|---|---|---|
| Gemeinsame W'keit | joint probability | P(Aᵢ ∩ Bⱼ) | innere Felder |
| Rand-W'keit | marginal probability | P(Aᵢ) bzw. P(Bⱼ) | Zeilen- bzw. Spaltensummen |
| Bedingte W'keit | conditional probability | P(Aᵢ \| Bⱼ) | Feld ÷ Spaltensumme |

**Randwahrscheinlichkeit:** P(Aᵢ) = P(Aᵢ ∩ B₁) + P(Aᵢ ∩ B₂) + … + P(Aᵢ ∩ B_K), also die Zeilensumme. Das folgt aus Result 3 im Anhang.

### Beispiel Fernsehen × Einkommen (Tabelle 3.7)
Ein Werbekunde will wissen, wie Sehgewohnheiten und Einkommen bei einer TV-Serie zusammenhängen. Es gibt H = 3 × K = 3 Kategorien, also 9 Kombinationen. Die Werte stammen aus **Zuschauerumfragen** (relative Häufigkeit, bei genügend grosser Stichprobe als Wahrscheinlichkeit verwendet). Beispiel: 10 % der Familien haben ein hohes Einkommen **und** schauen gelegentlich.

| | B₁ hoch | B₂ mittel | B₃ tief | **Rand** |
|---|---|---|---|---|
| **A₁ regelmässig** | 0.04 | 0.13 | 0.04 | **0.21** |
| **A₂ gelegentlich** | 0.10 | 0.11 | 0.06 | **0.27** |
| **A₃ nie** | 0.13 | 0.17 | 0.22 | **0.52** |
| **Rand** | **0.27** | **0.41** | **0.32** | **1.00** |

- **Baumdiagramm (Abb. 3.8/3.9):** Die Gesamtheit verzweigt sich zuerst nach Sehverhalten (3 Äste), jeder Ast dann nach Einkommen (je 3 Unteräste). So entstehen 9 Endäste. An den Hauptästen stehen die Randwahrscheinlichkeiten P(Aᵢ), an den Endästen die Schnitte. Das ist besonders nützlich bei **mehr als zwei Merkmalen**, z. B. zusätzlich dem Alter oder der Kinderzahl.
- **Bedingt:** P(regelmässig | hoch) = 0.04 / 0.27 = **0.15**. Für einen Werbekunden ist das oft interessanter als die Randwahrscheinlichkeit.
- **Tabelle 3.8**, Fernsehverhalten gegeben Einkommen (jede **Spalte** summiert sich zu 1):

| | hoch | mittel | tief |
|---|---|---|---|
| regelmässig | 0.15 | 0.32 | 0.12 |
| gelegentlich | 0.37 | 0.27 | 0.19 |
| nie | 0.48 | 0.41 | 0.69 |

- **Tabelle 3.9**, Einkommen gegeben Fernsehverhalten (jede **Zeile** summiert sich zu 1). Beispiel: P(tief | gelegentlich) = 0.06 / 0.27 = **0.22**

| | hoch | mittel | tief |
|---|---|---|---|
| regelmässig | 0.19 | 0.62 | 0.19 |
| gelegentlich | 0.37 | 0.41 | 0.22 |
| nie | 0.25 | 0.33 | 0.42 |

- **Allgemein:** Σᵢ P(Aᵢ | Bⱼ) = 1, denn bedingte Wahrscheinlichkeiten **innerhalb derselben Bedingung** summieren sich zu 1.

### Unabhängigkeit in Kreuztabellen
Zwei **Merkmale** sind unabhängig, wenn **jedes** Aᵢ von **jedem** Bⱼ unabhängig ist, also wenn **jedes Feld** = Zeilenrand × Spaltenrand.
- Test: P(A₂ ∩ B₁) = 0.10, aber P(A₂) · P(B₁) = 0.27 · 0.27 = 0.0729 → **nicht unabhängig**. Ein einziges abweichendes Feld reicht.
- In der Praxis sind die Werte nur **Schätzungen aus Stichproben**. Einen formalen Test dafür gibt es später im Buch.

### Odds / Chancen (3.12)
> **Odds(A) = P(A) / (1 − P(A)) = P(A) / P(Ā)**

| Umrechnung | Formel | Beispiel |
|---|---|---|
| Wahrscheinlichkeit → Odds | P / (1 − P) | P = 0.60 → 0.60/0.40 = **3 : 2** |
| Odds a : b → Wahrscheinlichkeit | a / (a + b) | 2 : 1 → 2/3 ≈ **0.67** |

### Overinvolvement Ratio (3.13)
**Wozu?** Manchmal kommt man an die gewünschte bedingte Wahrscheinlichkeit nicht heran, weil das zu teuer, unethisch oder illegal wäre. Die «umgekehrten» bedingten Wahrscheinlichkeiten sind aber verfügbar.

> **Overinvolvement Ratio = P(A₁ | B₁) / P(A₁ | B₂)**, wobei B₁ und B₂ disjunkt und komplementär sind.

- **Ratio > 1** ⇔ A₁ erhöht die **bedingten Odds** zugunsten von B₁:
  P(B₁ | A₁) / P(B₂ | A₁) > P(B₁) / P(B₂)
- **Herleitung:** P(Bⱼ | A₁) über Bayes einsetzen, dann kürzt sich P(A₁) weg.
- **Werbe-Beispiel:** 60 % der Käufer, aber nur 30 % der Nichtkäufer haben die Werbung gesehen → Ratio = **2.0** → Die Werbung geht mit höherer Kaufwahrscheinlichkeit einher.
  - Vorteil: Man braucht kein Experiment mit Test- und Kontrollgruppe. Solche Experimente sind fehleranfällig, weil sich beobachtete Leute anders verhalten.
- **Bsp. 3.22 (Alkohol und Unfälle):** 32.4 % der Fahrer in Einzelunfällen hatten getrunken, aber nur 10.3 % aller Nachtfahrer.
  - Ratio = 0.324 / 0.103 ≈ **3.15** → Alkohol erhöht die Unfallwahrscheinlichkeit, ohne dass ein unethisches Experiment nötig war.
- Dank Scannerkassen, Zuschauermessung usw. sind solche Analysen heute Alltag in Marketing und Produktmanagement.

---

## 5. Abschnitt 3.5: Satz von Bayes

### Idee
Bayes **dreht bedingte Wahrscheinlichkeiten um** und **aktualisiert** eine Wahrscheinlichkeit mit neuer Information.
- Man kennt **P(Test positiv | krank)** (Qualität des Tests), will aber **P(krank | Test positiv)** wissen.
- **Prior** (a-priori-W'keit) P(B): Einschätzung **vor** der neuen Information
- **Posterior** (a-posteriori-W'keit) P(B | A): Einschätzung **nach** der neuen Information A
- Historisches: Thomas Bayes (1702–1761); die Arbeit erschien 1763 nach seinem Tod. Seit dem Zweiten Weltkrieg ist sie zentral für Statistik und Entscheidungstheorie.

### Formeln
**Grundform (3.14)**, direkt aus dem Multiplikationssatz:

> **P(B₁ | A₁) = P(A₁ | B₁) · P(B₁) / P(A₁)**

**Erweiterte Form (3.15)** für disjunkte und vollständige E₁, …, E_K:

> **P(Eᵢ | A) = P(A | Eᵢ) · P(Eᵢ) / [ P(A | E₁)·P(E₁) + … + P(A | E_K)·P(E_K) ]**

- Der Nenner ist **P(A)**, zerlegt über alle Eⱼ. Im Deutschen heisst das oft *Satz der totalen Wahrscheinlichkeit*.
- **Vorteil:** Genau diese Grössen (Prior und Trefferquoten) sind in der Praxis meistens bekannt.
- **Posterior = Prior · P(A | B) / P(A)**

### Lösungsschritte (Buch)
1. **Ereignisse definieren** (z. B. D₁/D₂ = Nutzer/Nichtnutzer, T₁/T₂ = Test positiv/negativ)
2. **Gegebene Wahrscheinlichkeiten** und bedingte Wahrscheinlichkeiten hinschreiben
3. **Komplemente berechnen**
4. **Bayes formal aufschreiben und anwenden**

Das Buch betont: Echte Aufgaben laufen nicht immer linear ab. Man darf zurückspringen, die Formel zuerst hinschreiben oder **direkt eine Kreuztabelle bauen**.

### Beispiele

**Bsp. 3.23 (Doping-Test)** ⭐ wichtigstes Beispiel
- P(D₁) = 0.10, P(T₁ | D₁) = 0.90, P(T₂ | D₂) = 0.90 → P(T₁ | D₂) = 0.10

| | T₁ (Test positiv) | T₂ (Test negativ) | Total |
|---|---|---|---|
| D₁ (Nutzer) | 0.9 · 0.1 = **0.09** | 0.01 | 0.10 |
| D₂ (kein Nutzer) | 0.1 · 0.9 = **0.09** | 0.81 | 0.90 |
| Total | **0.18** | 0.82 | 1.00 |

- P(Nutzer | positiv) = 0.09 / 0.18 = **0.50**
- P(kein Nutzer | negativ) = 0.81 / 0.82 = **0.988**
- **Lehre:** Ein 90-%-Test liefert bei positivem Ergebnis nur eine **50-%-Trefferquote**, weil es viel mehr Nichtnutzer gibt. Deren 10 % Fehlalarme sind gleich viele wie die echten Treffer. Ein positiver Test allein reicht also nicht für eine Sperre. Das Buch empfiehlt einen **zweiten, unabhängigen Test** und weist auf ethische und rechtliche Probleme hin.

**Bsp. 3.24 (Autohaus, Gratis-Abendessen)**
- P(Kauf) = 0.10; 40 % der Käufer und 10 % der Nichtkäufer nahmen das Essen an.
- P(Kauf | Essen) = 0.40·0.10 / (0.40·0.10 + 0.10·0.90) = 0.04 / 0.13 = **0.308** > 0.10 → Die Aktion wirkt.
- P(Kauf | kein Essen) = 0.60·0.10 / (0.60·0.10 + 0.90·0.90) = 0.06 / 0.87 = **0.069**

**Bsp. 3.25 (Marktforschung, 3 Zustände)**
- Prior: P(Nachfrage tief) = 0.1, P(mittel) = 0.5, P(hoch) = 0.4
- Die Studie sagt «Poor». Bisherige Trefferquoten: P(Poor | tief) = 0.6, P(Poor | mittel) = 0.3, P(Poor | hoch) = 0.1
- P(Poor) = 0.06 + 0.15 + 0.04 = **0.25**
- Posterior: P(tief | Poor) = **0.24**, P(mittel | Poor) = **0.60**, P(hoch | Poor) = **0.16**
- → «Hoch» sinkt von 0.4 auf 0.16, am wahrscheinlichsten ist jetzt «mittel».

**Bsp. 3.26 (Revision)**
- Prior: 15 % der Konten sind fehlerhaft. 60 % der fehlerhaften Konten sind auffällig, 20 % aller Konten sind auffällig.
- P(Fehler | auffällig) = 0.60 · 0.15 / 0.20 = **0.45** → Der Prior von 0.15 wird zum Posterior von 0.45.
- So arbeitet ein Revisor intuitiv: Er hat eine Einschätzung aus früheren Prüfungen und schaut genauer hin, wenn ein Wert ungewöhnlich ist.

---

## 6. Anhang: Mengen-Identitäten

| Nr. | Aussage | Warum nützlich |
|---|---|---|
| (3.16) Result 1 | (A ∩ B) ∪ (Ā ∩ B) = **B**, beide Teile disjunkt | B lässt sich in «mit A» und «ohne A» zerlegen → P(B) = P(A ∩ B) + P(Ā ∩ B) |
| (3.17) Result 2 | A ∪ (Ā ∩ B) = **A ∪ B**, beide Teile disjunkt | Grundlage für den Additionssatz |
| (3.18) Result 3 | E₁…E_K disjunkt und vollständig → (E₁ ∩ A) ∪ … ∪ (E_K ∩ A) = **A** | Grundlage für Randwahrscheinlichkeiten und den Nenner bei Bayes |

**Würfel-Beispiele (Bsp. 3.27/3.28):**
- A = {2, 4, 6}, B = {4, 5, 6} → A ∩ B = {4, 6}, Ā ∩ B = {5}, Vereinigung = B ✓
- E₁ = {1, 2}, E₂ = {3, 4}, E₃ = {5, 6} → Eᵢ ∩ A = {2}, {4}, {6}, Vereinigung = A ✓

---

## 7. Formelübersicht (Spickzettel)

| Nr. | Was | Formel |
|---|---|---|
| (3.3) | Klassische W'keit | P(A) = N_A / N |
| – | Anordnungen | x! |
| – | Permutationen | Pₓⁿ = n! / (n−x)! |
| (3.4)/(3.5) | Kombinationen | Cₓⁿ = n! / (x!·(n−x)!), 0! = 1 |
| (3.6) | Relative Häufigkeit | P(A) = n_A / n |
| Axiome | | 0 ≤ P(A) ≤ 1; P(A) = Σ_A P(Oᵢ); P(S) = 1 |
| (3.7) | Komplementregel | P(Ā) = 1 − P(A) |
| (3.8) | Additionssatz | P(A ∪ B) = P(A) + P(B) − P(A ∩ B) |
| (3.9) | Bedingte W'keit | P(A \| B) = P(A ∩ B) / P(B) |
| (3.10) | Multiplikationssatz | P(A ∩ B) = P(A \| B)·P(B) = P(B \| A)·P(A) |
| (3.11) | Unabhängigkeit | P(A ∩ B) = P(A)·P(B) ⇔ P(A \| B) = P(A) |
| – | Randwahrscheinlichkeit | P(Aᵢ) = Σⱼ P(Aᵢ ∩ Bⱼ) |
| (3.12) | Odds | P(A) / (1 − P(A)) |
| (3.13) | Overinvolvement Ratio | P(A₁ \| B₁) / P(A₁ \| B₂) |
| (3.14) | Bayes | P(B \| A) = P(A \| B)·P(B) / P(A) |
| (3.15) | Bayes (erweitert) | P(Eᵢ \| A) = P(A \| Eᵢ)P(Eᵢ) / Σⱼ P(A \| Eⱼ)P(Eⱼ) |
| (3.16)–(3.18) | Mengen-Identitäten | siehe Anhang |

---

## 8. Analyse

### Welche Regel wann?

| Signal in der Aufgabe | Regel |
|---|---|
| «A **und** B», Ereignisse unabhängig | P(A)·P(B) |
| «A **und** B», allgemein | P(A \| B)·P(B) (Multiplikationssatz) |
| «A **oder** B» | Additionssatz, Schnitt abziehen (ausser disjunkt) |
| «**mindestens ein** …» | 1 − P(keiner) |
| «**von den** …», «**unter den** …», «**gegeben** …», «**wenn** …» | bedingte W'keit; die Bezugsgruppe ist die Bedingung |
| P(A \| B) gegeben, P(B \| A) gesucht | **Bayes** |
| Prior und Trefferquoten eines Tests/einer Prognose | **Bayes** (am besten mit Tabelle) |
| zwei Merkmale mit Kategorien | **Kreuztabelle**, Randsummen bilden |
| «Sind A und B unabhängig?» | P(A ∩ B) mit P(A)·P(B) vergleichen |
| «Auswahl von x aus n» | Kombination (Reihenfolge egal) oder Permutation |
| Wettquote «a : b» | Odds → P = a/(a+b) |

### Universal-Strategie: die Tabelle
Fast jede Aufgabe aus 3.3–3.5 lässt sich mit **einer Kreuztabelle** lösen:
1. Zeilen = Merkmal 1, Spalten = Merkmal 2
2. Ränder eintragen (gegebene Wahrscheinlichkeiten)
3. Innere Felder mit dem Multiplikationssatz füllen (Rand × bedingte W'keit)
4. Rest über «Summe = Rand» ergänzen
5. Ablesen: Schnitt = Feld, Rand = Summe, bedingt = Feld ÷ Rand

### Typische Fallen
1. **P(A | B) mit P(B | A) verwechseln.** Beim Doping-Test ist P(positiv | Nutzer) = 0.9, aber P(Nutzer | positiv) = 0.5.
2. **Die Basisrate ignorieren.** Ist ein Ereignis selten, sind die meisten positiven Tests **Fehlalarme**, auch wenn der Test gut ist.
3. **«Von den Fehlerhaften sind 60 % auffällig»** heisst **P(auffällig | Fehler) = 0.6** und nicht P(Fehler ∩ auffällig) = 0.6.
4. **Disjunkt mit unabhängig verwechseln.** Disjunkt bedeutet maximal abhängig (siehe «Disjunkt vs. unabhängig» in Abschnitt 3).
5. **Den Schnitt beim Additionssatz vergessen.** Das ist der Fehler hinter der naiven «163 Gutscheine».
6. **Unabhängigkeit einfach annehmen.** Nur multiplizieren, wenn die Aufgabe es sagt oder es aus der Situation klar folgt. Gegenbeispiel aus dem Buch: Computer am selben Stromkreis.
7. **Bedingte W'keiten über verschiedene Bedingungen summieren.** Zu 1 summieren sich nur Werte **innerhalb derselben Bedingung**, z. B. eine Spalte von Tabelle 3.8.
8. **Klassisch rechnen ohne Gleichwahrscheinlichkeit.** Beim Baseball geht 1/6 pro Ergebnis nicht.
9. **Reihenfolge nicht prüfen.** Ohne Rollen nimmt man eine Kombination, bei Rängen oder Rollen eine Permutation.
10. **Kontrollcheck vergessen.** Jede vollständige Tabelle muss sich zu 1 aufsummieren.

---

## 9. Übungen im Buch: was sie trainieren

| Übungen | Thema |
|---|---|
| 3.1–3.7 | Mengenoperationen, disjunkt/vollständig, Identitäten |
| 3.8–3.18 | Klassische W'keit mit Kombinationen, Wahrscheinlichkeitstabellen, Additionssatz |
| 3.19–3.26 | Basis: aus P(A), P(B), P(A ∪ B) den Schnitt, bedingte W'keiten und Unabhängigkeit bestimmen |
| 3.27–3.36 | Anwendungen Kombinatorik (Ranglisten, Auswahl, Komitees) |
| 3.37–3.51 | Anwendungen bedingte W'keit, Multiplikationssatz, Unabhängigkeit |
| 3.52–3.58 | Kreuztabelle 3.10 (TV × Studiengang): gemeinsame und bedingte W'keiten |
| 3.59–3.63 | Odds und Overinvolvement Ratios |
| 3.64–3.77 | Anwendungen bivariat (S. 134 lag nicht vor, Nummern ungefähr) |
| 3.78–3.82 | Basis Bayes |
| 3.83–3.87 | Anwendungen Bayes |
| **3.88–3.94** | **Theoriefragen:** disjunkt vs. unabhängig erklären, Richtig/Falsch, bedingte W'keit, Prior/Posterior. Ideal für Verständnisfragen an der Prüfung. |
| 3.95 | Herleitung: P(A ∪ B) = P(A) + P(B)·[1 − P(A \| B)] |
| 3.96–3.122 | Gemischte Anwendungen; Bayes-Klassiker z. B. 3.108 (Zollprofil), 3.109 (Krankheitstest), 3.114, 3.119–3.122 |

---

## 10. Selbsttest (eigene Aufgaben, nicht aus dem Buch)

1. Würfel: A = «ungerade Zahl», B = «Zahl ≤ 2». Bestimme A ∩ B, A ∪ B und P(A ∪ B) und prüfe mit dem Additionssatz.
2. Aus 6 Projekten werden 3 ausgewählt. Wie viele Möglichkeiten gibt es (a) ohne Reihenfolge, (b) mit Rang 1, 2, 3?
3. Team aus 7 Personen (4 Marketing, 3 IT), 3 werden zufällig gewählt. Wie gross ist P(genau 2 aus dem Marketing)?
4. 9 Kandidaten (6 Männer, 3 Frauen), 3 Stellen. Wie gross ist P(mindestens eine Frau)?
5. Welcher Wahrscheinlichkeitsbegriff passt? (a) Münzwurf, (b) Ausfallquote aus 10'000 Geräten, (c) Einschätzung des CEO zu einem neuen Markt.
6. P(A) = 0.4, P(B) = 0.5, P(A ∩ B) = 0.2. Wie gross ist P(A | B)? Sind A und B unabhängig? Sind sie disjunkt?
7. A und B sind disjunkt mit P(A) = 0.3 und P(B) = 0.4. Sind sie unabhängig?
8. (a) Die Odds sind 4 : 1. Wie gross ist P? (b) P = 0.25. Wie lauten die Odds?
9. 4 Server laufen unabhängig voneinander, jeder ist zu 95 % verfügbar. Wie gross ist P(mind. einer fällt aus)?
10. 2 % der Bauteile sind defekt. Ein Prüfgerät schlägt bei 95 % der defekten Teile an, aber auch bei 5 % der intakten. Wie gross ist P(defekt | Alarm)?
11. 45 % der abgesprungenen Kunden hatten vorher eine Beschwerde, aber nur 15 % der treuen Kunden. Wie gross ist das Overinvolvement Ratio, und was bedeutet es?
12. Du schätzt P(Projekt gewinnt Ausschreibung) = 0.25. Wie sieht eine faire Wette mit 1 CHF Einsatz aus?

<details>
<summary>Lösungen anzeigen</summary>

1. A = {1, 3, 5}, B = {1, 2} → A ∩ B = {1}, A ∪ B = {1, 2, 3, 5}, P = 4/6. Kontrolle: 3/6 + 2/6 − 1/6 = 4/6 ✓
2. (a) C₃⁶ = 20, (b) P₃⁶ = 120
3. C₂⁴ · C₁³ / C₃⁷ = 18/35 ≈ 0.514
4. 1 − C₃⁶/C₃⁹ = 1 − 20/84 ≈ 0.762
5. (a) klassisch, (b) relative Häufigkeit, (c) subjektiv
6. P(A | B) = 0.2/0.5 = 0.4 = P(A) → **unabhängig** (Kontrolle: 0.4 · 0.5 = 0.2 ✓). **Nicht disjunkt**, weil P(A ∩ B) ≠ 0.
7. **Nein:** P(A ∩ B) = 0, aber P(A)·P(B) = 0.12. Disjunkt mit P > 0 heisst immer abhängig.
8. (a) 4/5 = 0.8, (b) 0.25 : 0.75 = 1 : 3
9. 1 − 0.95⁴ = 1 − 0.8145 ≈ **0.185**
10. Tabelle: defekt ∩ Alarm = 0.02 · 0.95 = 0.019, intakt ∩ Alarm = 0.98 · 0.05 = 0.049 → P(Alarm) = 0.068 → P(defekt | Alarm) = 0.019/0.068 ≈ **0.28**. Basisrate beachten!
11. 0.45/0.15 = **3.0** > 1 → Eine Beschwerde erhöht die Odds, dass ein Kunde abspringt.
12. Odds 1 : 3 → 3 CHF gewinnen bei Erfolg, 1 CHF verlieren sonst. Kontrolle: 0.25 · 3 − 0.75 · 1 = 0 ✓

</details>
