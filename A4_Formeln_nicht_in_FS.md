# A4-Sammlung: Formeln und Regeln, die NICHT in der Formelsammlung stehen

Geprüft gegen: Formelsammlung Statistik v1.1 (Martin Schnauss), 4 Seiten + Tabellen z, t, Binomial.
Diese Liste wird nach jedem Thema ergänzt. Am Schluss daraus die 2 A4-Seiten von Hand schreiben.

Stand: 29.12.2026 · bis jetzt: Woche 2–9 (Kennzahlen, zwei Variablen, Kombinatorik, Wahrscheinlichkeit, Binomial, Dichten, Stichprobe)

---

## ZUERST: Welcher Weg? (Entscheidungshilfe, gehört zuoberst aufs A4)

| Im Text steht | Weg |
|---|---|
| «normalverteilt», Grenze gegeben, Wahrscheinlichkeit gesucht | Normal CD |
| «normalverteilt», Prozent gegeben, Grenze gesucht | Inverse Normal (Area = Fläche LINKS) |
| «Durchschnitt», «mittlere …» von n Stück | zuerst σ ÷ √n, dann Normal CD |
| «zusammen», «Gesamtgewicht» von n Stück | μ = n·μ, σ = σ·√n, dann Normal CD |
| «k von n Stück», p gegeben | Binomial |
| «k von n Stück» UND normalverteilt | Stufe 1: p für ein Stück mit Normal CD · Stufe 2: Binomial mit diesem p |
| «gleichverteilt zwischen a und b» | Rechteck: Breite · Höhe, Höhe = 1/(b − a) |

**Normal, 3 Fragen:** 1) Varianz? → Wurzel · 2) Durchschnitt? → ÷ √n · 3) Welche Fläche?

| Fläche | Lower | Upper |
|---|---|---|
| unter a | −9999 | a |
| über a | a | 9999 |
| zwischen a und b | a | b |
| weicht um mehr als d von μ ab | linker Rand: −9999 | μ − d, danach mal 2 |

**Binomial, 3 Fragen:** Kästchen 0 bis n aufschreiben und Gefragtes markieren.

| Markiert ist | Menü | x | 1 − Ans? |
|---|---|---|---|
| ein Kästchen | PD | diese Zahl | nein |
| mehrere, beginnt links bei 0 | CD | letzte markierte Zahl | nein |
| mehrere, geht bis rechts zu n | CD | letzte FREIE Zahl | ja |

## Woche 2: Kennzahlen

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Median | sortieren, mittlerer Wert. Bei gerader Anzahl: Mittel der zwei mittleren | 4, 6, 6, 8 → (6+6)/2 = 6 |
| Abweichung | xᵢ − x̄. Kontrolle: Summe aller Abweichungen = 0 | 4, 6, 6, 8 → −2, 0, 0, +2 |
| IQR | IQR = Q3 − Q1 | Q1 = 4.5, Q3 = 13 → IQR 8.5 |
| Ausreisser-Zäune | unten: Q1 − 1.5·IQR · oben: Q3 + 1.5·IQR | −8.25 und 25.75 → 30 ist Ausreisser |
| Quartile mit TR | Bei n = 6, 10, 14, 18 … (n durch 4 gibt Rest 2) rechnet der TR anders als der Kurs → von Hand mit Rang 0.25·(n+1) | n = 10: TR 5 und 12, Kurs 4.5 und 13 |
| Geometrische Rendite | n = Anzahl Zeitabschnitte (nicht Anzahl Kurse). Prozent als Faktor: +20 % = 1.2, −10 % = 0.9 | 100 → 120 → 108: √(1.2·0.9) − 1 = 3.92 % |
| sx oder σx | Stichprobe: sx · ganze Grundgesamtheit oder Wahrscheinlichkeitstabelle: σx | |

## Woche 3: Kennzahlen bei zwei Variablen

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Kovarianz von Hand | s_xy = Σ(xᵢ − x̄)(yᵢ − ȳ) / (n − 1) | (1,6),(2,4),(3,2): (−2 + 0 − 2)/2 = −2 |
| Kovarianz mit TR | s_xy = r · sx · sy · oder s_xy = (Σxy − n·x̄·ȳ)/(n − 1) | |
| Korrelation | r = s_xy / (sx · sy) (FS 7.1 Nr. 15 umgestellt) | s_xy = 2, sx = 1, sy = 2 → r = 1 |
| Vorzeichen-Regel Produkt | gleiche Vorzeichen → +, verschiedene → − | (−1)·(+2) = −2 |
| r deuten | Vorzeichen = Richtung (+ steigend, − fallend) · Nähe zu ±1 = Stärke · s_xy und r haben immer dasselbe Vorzeichen | |
| r = 0 | heisst nur «kein LINEARER Zusammenhang», nicht automatisch unabhängig (z. B. U-Form) | |

## Woche 4: Kombinatorik

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Multiplikationsregel | Möglichkeiten der einzelnen Schritte mal rechnen | 3 T-Shirts · 2 Hosen = 6 |
| Fakultät | n! = n·(n−1)·…·1 = alle n in eine Reihe. n! = nPn | 5 Bücher: 5! = 120 |
| Wann was? | Wiederholung erlaubt → n^k · keine Wiederholung + Reihenfolge zählt → nPr · keine Wiederholung + Reihenfolge egal → nCr | |
| n und k | n = wie viele zur Auswahl (grössere Zahl) · k = wie viele Plätze / ausgewählt | PIN: n = 10, k = 4 |
| P oder C? | Plätze mit Namen (Präsident, Vize, Rang) → P · alle gleich (Team, Gruppe) → C | 8P3 = 336, 10C3 = 120 |
| n^k lesen | unten: Möglichkeiten pro Stelle · oben: Anzahl Stellen · 0 ist auch eine Ziffer | PIN mit Wiederholung: 10⁴ |
| «Mindestens ein» (Anzahl) | alle − keine | PIN mit mind. einer 0: 10⁴ − 9⁴ = 3439 |

## Woche 5: Wahrscheinlichkeitsrechnung

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Bedingte Wahrscheinlichkeit | P(A \| B) = P(A ∩ B) / P(B) (FS 4.1 umgestellt). Durch die Gruppe NACH dem Strich teilen | 20/60 = 0.3333 |
| Unabhängigkeit prüfen | unabhängig ⇔ P(A)·P(B) = P(A ∩ B) | 0.6·0.35 = 0.21 ≠ 0.25 → abhängig |
| Disjunkt | P(A ∩ B) = 0 → P(A ∪ B) = P(A) + P(B) · disjunkt (mit P > 0) ist IMMER abhängig | Bus und Velo |
| «Mindestens ein» (Wahrscheinlichkeit) | 1 − P(keins pro Versuch)^n (nur bei unabhängigen Versuchen) | 4 Würfe: 1 − (5/6)⁴ = 0.5177 |
| Baum | entlang eines Pfades mal · mehrere passende Pfade plus · Äste an jeder Gabel = 1 | |
| Totale Wahrscheinlichkeit | P(B) = P(A)·P(B \| A) + P(nicht A)·P(B \| nicht A) | 0.7·0.2 + 0.3·0.05 = 0.155 |
| Bayes | gesuchter Pfad ÷ Summe aller passenden Pfade | 0.14 / 0.155 = 0.9032 |
| Bayes mit Personen | mit 1000 Personen: krank/gesund aufteilen → Positive in beiden Gruppen → gesuchte Positive ÷ alle Positiven | 18 / 116 = 15.52 % |
| Test-Fachwörter | Prävalenz = P(krank) · Sensitivität = P(positiv \| krank) · falsch-positiv = P(positiv \| gesund) · Spezifität = P(negativ \| gesund) = 1 − falsch-positiv | |
| Runden | auf 4 Stellen runden, nicht abschneiden | 0.41666 → 0.4167 |

## Woche 6: Diskrete Verteilungen

(Binomialformel, E(X) = n·p und σ² = n·p·(1−p) stehen in der FS 5.1, darum hier nicht nötig.)

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Wann binomial? | n gleiche Versuche · unabhängig · nur Treffer / kein Treffer · p immer gleich («mit Zurücklegen») | |
| PD oder CD? | ein Kästchen («genau k», «keiner» = genau 0) → Binomial PD · Bereich («höchstens», «mindestens», «mehr als», «weniger als») → Binomial CD | |
| Kästchen-Methode für CD | 0 1 2 … n aufschreiben, Gefragtes markieren. Markierung beginnt links bei 0 → x = letzte markierte Zahl. Markierung geht bis rechts → x = letzte FREIE Zahl, dann 1 − Ans | mind. 2 von 8, p = 0.3: □□■■■■■■■ → x = 1 → 1 − 0.2553 = 0.7447 |
| CD zählt von 0 bis x | höchstens k: P(X ≤ k) direkt · weniger als k: P(X ≤ k−1) · mindestens k: 1 − P(X ≤ k−1) · mehr als k: 1 − P(X ≤ k) | 10 Würfe, mind. 3 Sechsen: 1 − P(X ≤ 2) = 0.2248 |
| TR-Wege | HOME → Distribution → Binomial PD bzw. CD → Variable → x, N, p · danach 1 − Ans | |
| Kontrolle ohne TR | Binomial-Tabelle in der FS (n bis 12) | n = 10, x = 3, p = 0.25 → 0.2503 |
| σ statt σ² | Wird nach der Standardabweichung gefragt → Wurzel aus n·p·(1−p) | 10 · 0.25 · 0.75 = 1.875 → σ = 1.369 |
| Tabelle mit TR | HOME → Statistics → 1-Variable → in der Tabelle TOOLS → Frequency → On · x = Werte, Freq = Wahrscheinlichkeiten · μ = x̄, σ = **σx** (nicht sx!) | 0/5/20 mit 0.6/0.3/0.1 → μ = 3.5, σ = 5.937 |
| Lineare Transformation: σ | σ(a + bX) = \|b\| · σ(X) · a verschiebt nur, ändert die Streuung nicht | Y = X − 4 → σ bleibt gleich |

## Woche 7–8: Stetige Verteilungen

(Uniform: Höhe 1/(b−a), E = (a+b)/2, σ² = (b−a)²/12 stehen in der FS 6.2.)

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Grundidee | Wahrscheinlichkeit = Fläche unter f(x) · Gesamtfläche = 1 · P(X = genau a) = 0, darum P(X < a) = P(X ≤ a) | |
| Ist es eine Dichte? | 1) nirgends negativ (bei Geraden: Ränder einsetzen) · 2) Gesamtfläche = 1 | f = 1 − x auf [0, 2]: f(2) = −1 → keine Dichte |
| Flächen ohne Integral | Rechteck = Breite · Höhe · Dreieck = Breite · Höhe ÷ 2 | |
| Unbekannte Höhe (h, c) | Fläche = 1 setzen und auflösen · Dreieck: Breite · h ÷ 2 = 1 | Dreieck 0–4: 4·h/2 = 1 → h = 0.5 · Rechteck 2–6: 4·c = 1 → c = 0.25 |
| Höhe an der Grenze | Bei schräger Linie: Höhe an der GRENZE ablesen, nicht die Spitze. Steigung = Höhe ÷ Breite | Dreieck 0–4, h = 0.5: bei x = 1 Höhe 0.25 → P(X < 1) = 1·0.25/2 = 0.125 |
| Dreieck mit Spitze nicht in der Mitte | an der Spitze in zwei Dreiecke teilen, jedes einzeln: Breite · h ÷ 2 | 0–10, Spitze bei 2: h = 0.2 → P(X < 2) = 2·0.2/2 = 0.2, P(X > 2) = 8·0.2/2 = 0.8 |
| Rezept | Skizze → Fläche einzeichnen → Höhe an der Grenze → Fläche rechnen → Tricks: Symmetrie, «zwischen» = 1 − Ränder | P(1 < X < 3) = 1 − 0.125 − 0.125 = 0.75 |
| Integral mit TR | HOME → Calculate → CATALOG → Func Analysis → Integration (∫) · Mitte: f(x) mit x-Taste · unten/oben: x-Bereich (nicht die Höhe!) · bei dx nichts | ∫₀² 0.5x dx = 1 |
| Normal CD mit TR | HOME → Distribution → Normal CD → Lower, Upper, μ, σ · «keine Grenze» = −9999 bzw. 9999 · Minus-Vorzeichen: SHIFT, dann − · Varianz gegeben → zuerst Wurzel | μ = 500, σ = 10: P(X < 490) = 0.1587 |
| Lage-Check Normal | Wert < μ → links, Wert > μ → rechts · P(X < a) mit a < μ ist kleiner als 0.5 usw. | |
| Normal CD oder Inverse? | Grenze gegeben, Wahrscheinlichkeit gesucht → Normal CD · Wahrscheinlichkeit gegeben, Grenze gesucht → Inverse Normal | |
| Inverse Normal mit TR | HOME → Distribution → Inverse Normal → Area, μ, σ · **Area = immer Fläche LINKS** · «die besten / schwersten 15 %» → Area 0.85 · Plausibilität: Die Besten liegen über μ | μ = 70, σ = 12, beste 15 %: Area 0.85 → 82.44 |
| z-Tabelle bei negativem z | Die Tabelle hat nur positive z: F(−z) = 1 − F(z) · P(X > a) = 1 − F(z) | z = −1.25: 1 − 0.8944 = 0.1056 |
| z-Tabelle ablesen | z aufteilen: Zeile = 1. Nachkommastelle, Spalte = 2. Nachkommastelle · Wert = Fläche LINKS von z | z = 1.25: Zeile 1.2, Spalte 0.05 → 0.8944 |
| Zweistufig: Normal → Binomial | Erkennung: Normalverteilung + mehrere Stücke («Karton mit 10») · Stufe 1: p für EIN Stück mit Normal CD · Stufe 2: Binomial PD/CD mit diesem p | p = P(X < 1000) = 0.0912 → höchstens 1 von 10: CD x = 1 → 0.7700 |
| «höchstens k» | heisst 0, 1, …, k (die 0 gehört dazu!) → CD, nicht PD | höchstens 1 = 0 oder 1 |

## Woche 9: Stichprobenverteilung

(σ/√n steht in der FS 6.1.1. Hier steht, WANN man es braucht.)

| Was | Formel / Regel | Mini-Beispiel |
|---|---|---|
| Einzelwert oder Durchschnitt? | ein einzelnes Stück → σ bleibt · «Durchschnitt», «Mittelwert», «mittlere …» von n Stück → σ ÷ √n | μ = 1200, σ = 150: eine Birne σ = 150 · Durchschnitt von 36: σ = 25 |
| Im TR | Normal CD wie immer, μ bleibt gleich, nur bei σ kommt σ ÷ √n hinein | P(Durchschnitt < 1150) = 0.0228 · eine Birne: 0.3694 |
| Typische Fehler | ÷ n statt ÷ √n · ÷ √n beim Einzelwert · «unter» und «über» vertauscht | σ = 8, n = 16: 8 ÷ 4 = 2 (nicht 0.5) |
| Summe von n Stück | μ der Summe = n · μ · σ der Summe = σ · √n (nur bei unabhängigen Stücken) | 25 Pakete, μ = 20, σ = 2: Summe μ = 500, σ = 10 |

---

## Was schon IN der FS steht (nicht abschreiben)

- 2.1–2.7: Mittel, geometrisches Mittel, geometrische Rendite, σ², s², s, CV, Quartil-Regel, Perzentil, E(a+bX) und Var(a+bX)
- 3: Kombination und Permutation, jeweils ohne und mit Wiederholung
- 4.1: P(nicht A) = 1 − P(A), P(A ∪ B), P(A ∩ B) = P(A \| B)·P(B)
- 4.2: günstige/mögliche, Erwartungswert und Streuung einer Zufallsvariablen
- 5.1: Binomialverteilung, E(X), σ²
- 6.1: Normalverteilung, Z = (x − μ)/σ, σ/√n, Korrekturfaktor bei n/N > 5 %, t mit f = n − 1
- 6.2: Uniformverteilung, E(X), σ²
- 7: Kovarianz-Korrelation (Nr. 15), R² = ρ², Regressionsgerade, b₁, b₀, SST/SSR/SSE, R², s²e, s²b0, s²b1
- Tabellen: z-Tabelle, t-Tabelle, Binomial-Tabelle (n bis 12)
