# A4-Spick Statistik

**So liest du die Spalte «Wo?»**

- **FS S. 3, Nr. 9** = steht in der Formelsammlung, Seite 3, Formel (9). Nur nachschlagen, nicht abschreiben.
- **FS S. 1, 2.5** = Formelsammlung Seite 1, Abschnitt 2.5 (diese Formel hat dort keine Nummer).
- **✍️ A4** = steht NICHT in der Formelsammlung. Das gehört von Hand aufs A4.
- Seite = gedruckte Seitenzahl unten auf dem Blatt. Tabellen: S. 181 (z), S. 182 (t), S. 183–184 (Binomial).

Geprüft gegen: Formelsammlung Statistik v1.1 (Martin Schnauss). Wird nach jedem Thema ergänzt.
Erlaubt in der Prüfung: 2 A4-Blätter, von Hand geschrieben, je nur eine Seite.

Stand: 30.12.2026 · bis jetzt: Woche 2–9 (Kennzahlen, zwei Variablen, Kombinatorik, Wahrscheinlichkeit, Binomial, Dichten, Stichprobe)

---

## ZUERST: Welcher Weg? (Entscheidungshilfe, gehört zuoberst aufs A4)

| Im Text steht | Weg | Wo? |
|---|---|---|
| «normalverteilt», Grenze gegeben, Wahrscheinlichkeit gesucht | Normal CD | TR · von Hand: **FS S. 3, Nr. 8** + Tabelle S. 181 |
| «normalverteilt», Prozent gegeben, Grenze gesucht | Inverse Normal (Area = Fläche LINKS) | TR · von Hand: **FS S. 3, Nr. 8** |
| «Durchschnitt», «mittlere …» von n Stück | zuerst σ ÷ √n, dann Normal CD | **FS S. 3, Nr. 9** |
| «zusammen», «Gesamtgewicht» von n Stück | μ = n·μ, σ = σ·√n, dann Normal CD | ✍️ A4 |
| «k von n Stück», p gegeben | Binomial | TR · Formel: **FS S. 3, Nr. 4** |
| «k von n Stück» UND normalverteilt | Stufe 1: p für ein Stück mit Normal CD · Stufe 2: Binomial mit diesem p | ✍️ A4 |
| «gleichverteilt zwischen a und b» | Rechteck: Breite · Höhe, Höhe = 1/(b − a) | **FS S. 3, Nr. 12** |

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

**Eselsbrücke Binomial:** Welche Zahlen will ich? Ab 0 → CD direkt · bis zum Ende → 1 − CD(die Zahl davor) · nur eine → PD. Das «1 −» gleich zu Beginn aufschreiben.

**Mittlere oder Anzahl?** «mittlere Brenndauer von 10» = Durchschnitt → σ ÷ √n · «3 von 10 brennen kurz» = Anzahl → Normal CD, dann Binomial.

**Taschenrechner einstellen und kontrollieren**

- Kleine Zahlen normal anzeigen: SETTINGS → Calc Settings → Number Format → Norm → Norm 2
- 5.45 ×10⁻³ heisst: Komma 3 Stellen nach links = 0.00545
- Ergebnis fast 0 oder fast 1? Zuerst alle vier Felder prüfen (Lower, Upper, μ, σ)
- Über oder unter 0.5? Passt das zur Seite von μ?

## FS-Wegweiser: Wo steht was? (nur nachschlagen)

| Ich brauche | Formel | Wo? |
|---|---|---|
| Mittelwert x̄ | Summe ÷ n | **FS S. 1, 2.1** |
| Geometrisches Mittel | n-te Wurzel aus dem Produkt | **FS S. 1, 2.2** |
| Geometrische Rendite | n-te Wurzel aus den Faktoren, − 1 | **FS S. 1, 2.3** |
| Varianz σ² und s², Standardabweichung s | ÷ n oder ÷ (n − 1) | **FS S. 1, 2.4** |
| Variationskoeffizient | CV = s ÷ x̄ | **FS S. 1, 2.4** |
| Quartile (Rang) | 0.25 / 0.50 / 0.75 · (n + 1) | **FS S. 1, 2.5** |
| Perzentil (Rang) | p/100 · (n + 1) | **FS S. 2, Nr. 1** |
| E(a + bX) | a + b · E(X) | **FS S. 2, Nr. 2** |
| Var(a + bX) | b² · Var(X) | **FS S. 2, Nr. 3** |
| nCr und nPr | ohne Wiederholung | **FS S. 2, 3.1** |
| n^k | mit Wiederholung, Reihenfolge zählt | **FS S. 2, 3.2** |
| Gegenteil, A ∪ B, A ∩ B | 1 − P(A) · P(A) + P(B) − P(A ∩ B) · P(A \| B)·P(B) | **FS S. 2, 4.1** |
| μ und Streuung aus einer Tabelle | Σ Wert · Wahrscheinlichkeit | **FS S. 2, 4.2** |
| Binomialformel (genau x) | (n über x) · pˣ · (1 − p)ⁿ⁻ˣ | **FS S. 3, Nr. 4** |
| Binomial E(X) und σ² | n·p und n·p·(1 − p) | **FS S. 3, Nr. 5 und 6** |
| z-Wert | z = (x − μ) ÷ σ · zurück: x = μ + σ·z | **FS S. 3, Nr. 8** |
| σ vom Durchschnitt | σ ÷ √n | **FS S. 3, Nr. 9** |
| Korrektur, wenn n/N > 5 % | σ ÷ √n · √((N − n)/(N − 1)) | **FS S. 3, Nr. 10** |
| t-Verteilung (σ unbekannt) | Freiheitsgrade f = n − 1 | **FS S. 3, Nr. 11** |
| Gleichverteilung: Höhe | 1 ÷ (b − a) | **FS S. 3, Nr. 12** |
| Gleichverteilung: E(X) und σ² | (a + b)/2 und (b − a)²/12 | **FS S. 3, Nr. 13 und 14** |
| Kovarianz ↔ Korrelation | Kovarianz = ρ · σx · σy (die FS schreibt dafür σ²xy) | **FS S. 4, Nr. 15** |
| R² aus r | R² = ρ² | **FS S. 4, Nr. 16** |
| Regressionsgerade, b₁, b₀ | ŷ = b₀ + b₁·x | **FS S. 4, 7.2** |
| SST, SSR, SSE, R² | SST = SSR + SSE · R² = SSR ÷ SST | **FS S. 4, 7.2.1** |
| s²e, s²b₀, s²b₁ | Varianz der Störterme und Koeffizienten | **FS S. 4, Nr. 17, 18, 19** |
| z-Tabelle · t-Tabelle · Binomial-Tabelle | Binomial nur für n bis 12 und p = 0.05, 0.10, 0.15 … | **FS S. 181 · 182 · 183–184** |

## Woche 2: Kennzahlen

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Median | sortieren, mittlerer Wert. Bei gerader Anzahl: Mittel der zwei mittleren | 4, 6, 6, 8 → (6+6)/2 = 6 | **FS S. 1, 2.5** (2. Quartil) |
| Abweichung | xᵢ − x̄. Kontrolle: Summe aller Abweichungen = 0 | 4, 6, 6, 8 → −2, 0, 0, +2 | ✍️ A4 |
| IQR | IQR = Q3 − Q1 | Q1 = 4.5, Q3 = 13 → IQR 8.5 | ✍️ A4 |
| Ausreisser-Zäune | unten: Q1 − 1.5·IQR · oben: Q3 + 1.5·IQR | −8.25 und 25.75 → 30 ist Ausreisser | ✍️ A4 |
| Rang oder Wert? | Rang = Platz, nur Zwischenschritt. Mit dem WERT weiterrechnen (IQR, Zäune) | Q3: Rang 7.5 → Wert 16 → Zaun 16 + 1.5·10 = 31 | ✍️ A4 |
| Quartile mit TR | Bei n = 6, 10, 14, 18 … (n durch 4 gibt Rest 2) rechnet der TR anders als der Kurs → von Hand mit Rang 0.25·(n+1) | n = 10: TR 5 und 12, Kurs 4.5 und 13 | ✍️ A4 · Regel: **FS S. 1, 2.5** |
| Geometrische Rendite | n = Anzahl Zeitabschnitte (nicht Anzahl Kurse). Prozent als Faktor: +20 % = 1.2, −10 % = 0.9 | 100 → 120 → 108: √(1.2·0.9) − 1 = 3.92 % | ✍️ A4 · Formel: **FS S. 1, 2.3** |
| sx oder σx | Stichprobe: sx · ganze Grundgesamtheit oder Wahrscheinlichkeitstabelle: σx | | **FS S. 1, 1** |

## Woche 3: Kennzahlen bei zwei Variablen

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Kovarianz von Hand | s_xy = Σ(xᵢ − x̄)(yᵢ − ȳ) / (n − 1) | (1,6),(2,4),(3,2): (−2 + 0 − 2)/2 = −2 | ✍️ A4 |
| Kovarianz mit TR | s_xy = r · sx · sy · oder s_xy = (Σxy − n·x̄·ȳ)/(n − 1) | | ✍️ A4 · erste Formel: **FS S. 4, Nr. 15** |
| Korrelation | r = s_xy / (sx · sy) | s_xy = 2, sx = 1, sy = 2 → r = 1 | **FS S. 4, Nr. 15** (umstellen) |
| Vorzeichen-Regel Produkt | gleiche Vorzeichen → +, verschiedene → − | (−1)·(+2) = −2 | ✍️ A4 |
| r deuten | Vorzeichen = Richtung (+ steigend, − fallend) · Nähe zu ±1 = Stärke · s_xy und r haben immer dasselbe Vorzeichen | | ✍️ A4 |
| r = 0 | heisst nur «kein LINEARER Zusammenhang», nicht automatisch unabhängig (z. B. U-Form) | | ✍️ A4 |

## Woche 4: Kombinatorik

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Multiplikationsregel | Möglichkeiten der einzelnen Schritte mal rechnen | 3 T-Shirts · 2 Hosen = 6 | ✍️ A4 |
| Fakultät | n! = n·(n−1)·…·1 = alle n in eine Reihe. n! = nPn | 5 Bücher: 5! = 120 | ✍️ A4 |
| Wann was? | Wiederholung erlaubt → n^k · keine Wiederholung + Reihenfolge zählt → nPr · keine Wiederholung + Reihenfolge egal → nCr | | ✍️ A4 · Formeln: **FS S. 2, 3.1 und 3.2** |
| n und k | n = wie viele zur Auswahl (grössere Zahl) · k = wie viele Plätze / ausgewählt | PIN: n = 10, k = 4 | ✍️ A4 |
| P oder C? | Plätze mit Namen (Präsident, Vize, Rang) → P · alle gleich (Team, Gruppe) → C | 8P3 = 336, 10C3 = 120 | ✍️ A4 · Formeln: **FS S. 2, 3.1** |
| n^k lesen | unten: Möglichkeiten pro Stelle · oben: Anzahl Stellen · 0 ist auch eine Ziffer | PIN mit Wiederholung: 10⁴ | ✍️ A4 · Formel: **FS S. 2, 3.2** |
| «Mindestens ein» (Anzahl) | alle − keine | PIN mit mind. einer 0: 10⁴ − 9⁴ = 3439 | ✍️ A4 |

## Woche 5: Wahrscheinlichkeitsrechnung

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Bedingte Wahrscheinlichkeit | P(A \| B) = P(A ∩ B) / P(B) · durch die Gruppe NACH dem Strich teilen | 20/60 = 0.3333 | **FS S. 2, 4.1** (umstellen) |
| Unabhängigkeit prüfen | unabhängig ⇔ P(A)·P(B) = P(A ∩ B) | 0.6·0.35 = 0.21 ≠ 0.25 → abhängig | ✍️ A4 |
| Disjunkt | P(A ∩ B) = 0 → P(A ∪ B) = P(A) + P(B) · disjunkt (mit P > 0) ist IMMER abhängig | Bus und Velo | ✍️ A4 · P(A ∪ B): **FS S. 2, 4.1** |
| «Mindestens ein» (Wahrscheinlichkeit) | 1 − P(keins pro Versuch)^n (nur bei unabhängigen Versuchen) | 4 Würfe: 1 − (5/6)⁴ = 0.5177 | ✍️ A4 |
| Baum | entlang eines Pfades mal · mehrere passende Pfade plus · Äste an jeder Gabel = 1 | | ✍️ A4 |
| Totale Wahrscheinlichkeit | P(B) = P(A)·P(B \| A) + P(nicht A)·P(B \| nicht A) | 0.7·0.2 + 0.3·0.05 = 0.155 | ✍️ A4 |
| Bayes | gesuchter Pfad ÷ Summe aller passenden Pfade | 0.14 / 0.155 = 0.9032 | ✍️ A4 |
| Bayes mit Personen | mit 1000 Personen: krank/gesund aufteilen → Positive in beiden Gruppen → gesuchte Positive ÷ alle Positiven | 18 / 116 = 15.52 % | ✍️ A4 |
| Bayes-Tabelle | Zeilen: krank / gesund / zusammen · Spalten: Anzahl, positiv, NICHT positiv · Durch das Total der Spalte teilen, die man kennt | 5 % Betrug, 90 % / 4 % Alarm: P(Betrug \| Alarm) = 45/83 = 0.5422 · P(Betrug \| kein Alarm) = 5/917 = 0.0055 | ✍️ A4 |
| Test-Fachwörter | Prävalenz = P(krank) · Sensitivität = P(positiv \| krank) · falsch-positiv = P(positiv \| gesund) · Spezifität = P(negativ \| gesund) = 1 − falsch-positiv | | ✍️ A4 |
| Runden | auf 4 Stellen runden, nicht abschneiden | 0.41666 → 0.4167 | ✍️ A4 |

## Woche 6: Diskrete Verteilungen

(Binomialformel, E(X) und σ²: **FS S. 3, Nr. 4, 5 und 6**)

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Wann binomial? | n gleiche Versuche · unabhängig · nur Treffer / kein Treffer · p immer gleich («mit Zurücklegen») | | ✍️ A4 |
| PD oder CD? | ein Kästchen («genau k», «keiner» = genau 0) → Binomial PD · Bereich («höchstens», «mindestens», «mehr als», «weniger als») → Binomial CD | | ✍️ A4 |
| Kästchen-Methode für CD | 0 1 2 … n aufschreiben, Gefragtes markieren. Markierung beginnt links bei 0 → x = letzte markierte Zahl. Markierung geht bis rechts → x = letzte FREIE Zahl, dann 1 − Ans | mind. 2 von 8, p = 0.3: □□■■■■■■■ → x = 1 → 1 − 0.2553 = 0.7447 | ✍️ A4 |
| CD zählt von 0 bis x | höchstens k: P(X ≤ k) direkt · weniger als k: P(X ≤ k−1) · mindestens k: 1 − P(X ≤ k−1) · mehr als k: 1 − P(X ≤ k) | 10 Würfe, mind. 3 Sechsen: 1 − P(X ≤ 2) = 0.2248 | ✍️ A4 |
| TR-Wege | HOME → Distribution → Binomial PD bzw. CD → Variable → x, N, p · danach 1 − Ans | | ✍️ A4 |
| Kontrolle ohne TR | Binomial-Tabelle in der FS (n bis 12) | n = 10, x = 3, p = 0.25 → 0.2503 | **FS S. 183–184** |
| σ statt σ² | Wird nach der Standardabweichung gefragt → Wurzel aus n·p·(1−p) | 10 · 0.25 · 0.75 = 1.875 → σ = 1.369 | **FS S. 3, Nr. 6**, dann Wurzel |
| Tabelle mit TR | HOME → Statistics → 1-Variable → in der Tabelle TOOLS → Frequency → On · x = Werte, Freq = Wahrscheinlichkeiten · μ = x̄, σ = **σx** (nicht sx!) | 0/5/20 mit 0.6/0.3/0.1 → μ = 3.5, σ = 5.937 | ✍️ A4 · Formel: **FS S. 2, 4.2** |
| Lineare Transformation: σ | σ(a + bX) = \|b\| · σ(X) · a verschiebt nur, ändert die Streuung nicht | Y = X − 4 → σ bleibt gleich | **FS S. 2, Nr. 3**, dann Wurzel |

## Woche 7–8: Stetige Verteilungen

(Gleichverteilung: **FS S. 3, Nr. 12, 13 und 14**)

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Grundidee | Wahrscheinlichkeit = Fläche unter f(x) · Gesamtfläche = 1 · P(X = genau a) = 0, darum P(X < a) = P(X ≤ a) | | ✍️ A4 |
| Ist es eine Dichte? | 1) nirgends negativ (bei Geraden: Ränder einsetzen) · 2) Gesamtfläche = 1 | f = 1 − x auf [0, 2]: f(2) = −1 → keine Dichte | ✍️ A4 |
| Flächen ohne Integral | Rechteck = Breite · Höhe · Dreieck = Breite · Höhe ÷ 2 | | ✍️ A4 |
| Unbekannte Höhe (h, c) | Fläche = 1 setzen und auflösen · Dreieck: Breite · h ÷ 2 = 1 | Dreieck 0–4: 4·h/2 = 1 → h = 0.5 · Rechteck 2–6: 4·c = 1 → c = 0.25 | ✍️ A4 |
| Höhe an der Grenze | Bei schräger Linie: Höhe an der GRENZE ablesen, nicht die Spitze. Steigung = Höhe ÷ Breite | Dreieck 0–4, h = 0.5: bei x = 1 Höhe 0.25 → P(X < 1) = 1·0.25/2 = 0.125 | ✍️ A4 |
| Dreieck mit Spitze nicht in der Mitte | an der Spitze in zwei Dreiecke teilen, jedes einzeln: Breite · h ÷ 2 | 0–10, Spitze bei 2: h = 0.2 → P(X < 2) = 2·0.2/2 = 0.2, P(X > 2) = 8·0.2/2 = 0.8 | ✍️ A4 |
| Rezept | Skizze → Fläche einzeichnen → Höhe an der Grenze → Fläche rechnen → Tricks: Symmetrie, «zwischen» = 1 − Ränder | P(1 < X < 3) = 1 − 0.125 − 0.125 = 0.75 | ✍️ A4 |
| Integral mit TR | HOME → Calculate → CATALOG → Func Analysis → Integration (∫) · Mitte: f(x) mit x-Taste · unten/oben: x-Bereich (nicht die Höhe!) · bei dx nichts | ∫₀² 0.5x dx = 1 | ✍️ A4 |
| Normal CD mit TR | HOME → Distribution → Normal CD → Lower, Upper, μ, σ · «keine Grenze» = −9999 bzw. 9999 · Minus-Vorzeichen: SHIFT, dann − · Varianz gegeben → zuerst Wurzel | μ = 500, σ = 10: P(X < 490) = 0.1587 | ✍️ A4 |
| Lage-Check Normal | Wert < μ → links, Wert > μ → rechts · P(X < a) mit a < μ ist kleiner als 0.5 usw. | | ✍️ A4 |
| Normal CD oder Inverse? | Grenze gegeben, Wahrscheinlichkeit gesucht → Normal CD · Wahrscheinlichkeit gegeben, Grenze gesucht → Inverse Normal | | ✍️ A4 |
| Inverse Normal mit TR | HOME → Distribution → Inverse Normal → Area, μ, σ · **Area = immer Fläche LINKS** · «die besten / schwersten 15 %» → Area 0.85 · Plausibilität: Die Besten liegen über μ | μ = 70, σ = 12, beste 15 %: Area 0.85 → 82.44 | ✍️ A4 |
| z-Tabelle bei negativem z | Die Tabelle hat nur positive z: F(−z) = 1 − F(z) · P(X > a) = 1 − F(z) | z = −1.25: 1 − 0.8944 = 0.1056 | ✍️ A4 · Tabelle: **FS S. 181** |
| z-Tabelle ablesen | z aufteilen: Zeile = 1. Nachkommastelle, Spalte = 2. Nachkommastelle · Wert = Fläche LINKS von z | z = 1.25: Zeile 1.2, Spalte 0.05 → 0.8944 | ✍️ A4 · Tabelle: **FS S. 181** |
| Zweistufig: Normal → Binomial | Erkennung: Normalverteilung + mehrere Stücke («Karton mit 10») · Stufe 1: p für EIN Stück mit Normal CD · Stufe 2: Binomial PD/CD mit diesem p | p = P(X < 1000) = 0.0912 → höchstens 1 von 10: CD x = 1 → 0.7700 | ✍️ A4 |
| «höchstens k» | heisst 0, 1, …, k (die 0 gehört dazu!) → CD, nicht PD | höchstens 1 = 0 oder 1 | ✍️ A4 |

## Woche 9: Stichprobenverteilung

(σ ÷ √n: **FS S. 3, Nr. 9**. Hier steht, WANN man es braucht.)

| Was | Formel / Regel | Mini-Beispiel | Wo? |
|---|---|---|---|
| Einzelwert oder Durchschnitt? | ein einzelnes Stück → σ bleibt · «Durchschnitt», «Mittelwert», «mittlere …» von n Stück → σ ÷ √n | μ = 1200, σ = 150: eine Birne σ = 150 · Durchschnitt von 36: σ = 25 | ✍️ A4 · Formel: **FS S. 3, Nr. 9** |
| Im TR | Normal CD wie immer, μ bleibt gleich, nur bei σ kommt σ ÷ √n hinein | P(Durchschnitt < 1150) = 0.0228 · eine Birne: 0.3694 | ✍️ A4 |
| Typische Fehler | ÷ n statt ÷ √n · ÷ √n beim Einzelwert · «unter» und «über» vertauscht | σ = 8, n = 16: 8 ÷ 4 = 2 (nicht 0.5) | ✍️ A4 |
| Summe von n Stück | μ der Summe = n · μ · σ der Summe = σ · √n (nur bei unabhängigen Stücken) | 25 Pakete, μ = 20, σ = 2: Summe μ = 500, σ = 10 | ✍️ A4 |
