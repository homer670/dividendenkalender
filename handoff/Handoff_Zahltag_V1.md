# Handoff Zahltag (Dividendenkalender) – V1

## 1. Ziel
In der Web-App «Zahltag – Dividendenkalender für dein Portfolio» (liest eine Portfolio-Performance-Datei, XML) die Dividenden-Prognose verbessern:
- angekündigte Dividenden als «angekündigt» statt «geschätzt» anzeigen
- Prognose mit Dividendenwachstum statt «gleich wie Vorjahr»
- Prognose über mehrere Jahre
- Dividendenwachstum mit Umschalter «Währungsbereinigt».

## 2. Stand
- Die Zahltag-App ist in einem anderen Chat entstanden. Ihr Code war im Chat, in dem dieses Handoff erstellt wurde, nicht verfügbar. Im neuen Chat zuerst den Code der Zahltag-App öffnen.
- Getrennt davon existiert ein Nachbau der PP-Mobile-App (Expo/React Native) im GitHub-Repo `homer670/dividendenkalender`, Branch `main`. Das ist NICHT Zahltag. Er liest die Dividenden-Ereignisse bereits, siehe Punkt 6. Er kann als Referenz dienen: `src/core/io/xmlClient.ts`, `src/ui/calc/dividends.ts`.

## 3. Entscheide von Simon
- Punkt 1 (beim Öffnen zur nächsten Dividende springen, darüber die letzten 2 Monate sichtbar) wird **später** umgesetzt, jetzt nicht.
- Punkt 3 (Prognose mit Wachstum): **umsetzen**.
- Punkt 4 (Dividendenwachstum): Umschalter **mit und ohne Währungsbereinigung**.
- Punkt 5 (Prognose über mehrere Jahre): **umsetzen, verlängern**.
- Punkt 2 (angekündigte Dividenden): Quelle klären, zuerst aus der PP-Datei.

## 4. Alle Anweisungen von Simon
1. Beim Öffnen direkt die nächste Dividende anzeigen (heute oder nächster Tag mit Dividende). Beim Hochscrollen sollen wie im Original die letzten 2 Monate sichtbar sein. → **später**
2. Wie im Original sollen bekannte nächste Dividenden nicht mehr «geschätzt», sondern fix bzw. «angekündigt» angezeigt werden.
3. Die geschätzte Erhöhung im nächsten Jahr soll nicht einfach «gleiche Dividende wie Vorjahr» sein, sondern möglichst wie bei DivvyDiary.
4. Die Ansicht «Dividendenwachstum» (Dieses Jahr FWD / letzte 5 / letzte 10 Jahre, Diagramm mit Prognose) erklären und einen Umschalter mit/ohne Währungsbereinigung anbieten.
5. Die Prognose soll nicht nur das Folgejahr zeigen, sondern weiter in die Zukunft.
6. Vor jeder Umsetzung Antwort und Lösungsvorschlag mit Zeitschätzung geben. Immer vor dem Liefern prüfen, dass keine neuen Fehler entstanden sind. Sonst den ganzen Task neu und richtig machen.

## 5. Offene Punkte
1. Code der Zahltag-App öffnen und prüfen, wie die Prognose heute rechnet. Annahme aus den Screenshots: gleiche Dividende wie im Vorjahr, nur ein Folgejahr.
2. Angekündigte Dividenden aus der PP-Datei lesen (Format siehe 6). Jede Zahlung als **bezahlt**, **angekündigt** oder **geschätzt** einstufen. Angekündigte Zahlungen ersetzen die Schätzung für denselben Termin.
3. Optional: DivvyDiary-API direkt anbinden, mit dem API-Key aus Simons DivvyDiary-Konto (siehe 6). Nur auf ausdrücklichen Wunsch.
4. Prognose mit Wachstum (Vorschlag):
   - Dividende je Aktie und Jahr aus den Buchungen bilden: Betrag ÷ Stück, in Wertpapierwährung.
   - Daraus die typische Jahreserhöhung der letzten 3–5 Jahre bestimmen, z. B. Median der Jahresveränderungen.
   - Sonderdividenden und Aktiensplits herausrechnen.
   - Wachstum deckeln (z. B. höchstens 15 % pro Jahr). Bei zu kurzer Historie 0 %.
   - In der Anzeige die Herkunft nennen, z. B. «Prognose +4,2 %/J.».
5. Prognose auf ca. 5 Jahre verlängern, gestrichelt bzw. hell anzeigen.
6. Umschalter «Währungsbereinigt» im Dividendenwachstum:
   - **an:** Dividenden je Aktie in Originalwährung × heutiger Bestand, alle Jahre zum heutigen Wechselkurs umgerechnet. So zeigt die Kurve nur die Erhöhungen der Firmen.
   - **aus:** jede Zahlung zum Wechselkurs am Zahltag umgerechnet. Das ist das tatsächlich in CHF erhaltene Geld.
7. Im Dividendenwachstum Ausreisser wie Sonderdividenden kennzeichnen oder herausfiltern. Der Sprung 2024 mit dem Rückgang 2025 im Screenshot deutet auf eine Sonderdividende oder einen Währungseffekt hin.
8. Später: Punkt 1 (Einstieg bei der nächsten Dividende plus 2 Monate Rückblick).

## 6. Wichtige Fakten/Quellen (verifiziert)
- **PP-Datei, XML:** Angekündigte Dividenden stehen pro Wertpapier unter `<events>` als `<dividendEvent>` mit
  - `<date>` = Ex-Tag
  - `<paymentDate>` = Zahltag
  - `<amount currency="USD" amount="…"/>` = Betrag **je Aktie** in Rappen bzw. Cents (÷ 100)
  - `<source>` (z. B. `divvydiary.com`)

  Quelle: PP `ClientFactory` (Alias `dividendEvent`), `SecurityEvent.DividendEvent`.
- **PP-Datei, Protobuf:** Ereignistyp 2 mit den Datenfeldern `[paymentDate (int64 Epoch-Tag), currency (string), amount (int64), source (string)]`.
- **Woher PP die Termine hat:** Portfolio Performance (Desktop) lädt diese Dividenden-Ereignisse selbst von DivvyDiary. `DivvyDiaryDividendFeed.java` ruft `https://api.divvydiary.com/symbols/<ISIN>` mit dem Header `X-API-Key` auf. Die Antwort enthält `dividends[]` mit `exDate`, `payDate`, `amount`, `currency`. Ohne API-Key (in den PP-Einstellungen hinterlegt) lädt PP nichts.
- **Folgerung:** Hat Simon in PP Desktop den DivvyDiary-API-Key eingetragen und die Dividenden aktualisiert, sind die angekündigten Termine bereits in der Datei. Dann ist keine eigene Online-Abfrage nötig.
- **Nicht verifiziert:** ob es einen DivvyDiary-Key ohne Konto bzw. kostenlos gibt, die Nutzungsbedingungen, und wie DivvyDiary seine Prognose berechnet. divvydiary.com war aus der Arbeitsumgebung nicht erreichbar.

## 7. Learnings & Spezialfälle
- Beträge in PP: Geld in Rappen bzw. Cents (÷ 100), Stückzahlen ÷ 10^8, Kurse ÷ 10^8.
- `dividendEvent.amount` ist je Aktie. Erwartete Zahlung = Betrag × Stück am Ex-Tag, dann in die Basiswährung umrechnen.
- Ohne Wechselkurse rechnet man Fremdwährungen sonst mit Kurs 1 → falsche Werte. Bei fehlenden Kursen deutlich warnen.
- Aktiensplits stehen als `STOCK_SPLIT`-Ereignisse in der Datei. Die Dividende je Aktie vor dem Split muss angepasst werden, sonst entsteht ein falscher Wachstumssprung.
- Zahlungen, die schon gebucht sind, nicht zusätzlich als angekündigt oder geschätzt zählen: Abgleich über Wertpapier und Zahltag bzw. Monat.

## 8. Nächster Schritt
Im Chat mit dem Zahltag-Code die heutige Prognose-Logik finden und offenen Punkt 2 umsetzen (angekündigte Dividenden aus `<dividendEvent>`). Danach Punkte 4, 5 und 6. Vor dem Liefern alles testen.

## 9. Startprompt
> Lies die Datei «Handoff_Zahltag_V1.md» (Repo homer670/dividendenkalender, Ordner handoff/). Sie beschreibt die gewünschten Änderungen an der Zahltag-App (angekündigte Dividenden aus der PP-Datei, Prognose mit Dividendenwachstum über mehrere Jahre, Umschalter «Währungsbereinigt»). Punkt 1 (Einstieg bei der nächsten Dividende) machen wir später. Zeig mir zuerst, wie die Prognose heute im Code berechnet wird, und dann deinen Umsetzungsplan mit Zeitschätzung, bevor du etwas änderst.
