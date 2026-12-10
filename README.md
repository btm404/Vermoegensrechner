# Vermögensaufbau-Rechner

Sparplan- und Vermögensrechner mit Zinseszins, Kapitalertragsteuer, Inflation
und Entnahmephase – dazu ein Vergleich zwischen dem staatlich geförderten
Altersvorsorgedepot (ab 2027) und einem freien ETF-Depot. Ein einzelnes
HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/Vermoegensrechner/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Sparphase** | Startkapital, monatliche Sparrate, optionale jährliche Erhöhung; Laufzeit 1–45 Jahre per Schieberegler. |
| **Drei Szenarien** | Vorsichtig, realistisch, optimistisch – Renditen frei einstellbar (nominal, vor Kosten); laufende Kosten (TER) werden abgezogen. |
| **Steuer** | Abgeltungsteuer 26,375 % inkl. Soli, wahlweise mit Kirchensteuer (27,82 % bzw. 27,99 %); Teilfreistellung 30 / 15 / 0 %; Sparerpauschbetrag 1.000 € oder 2.000 €, einmalig oder jährlich genutzt. |
| **Inflation** | Endkapital zusätzlich in heutiger Kaufkraft. |
| **Diagramm** | Wachstumskurven aller Szenarien und der Einzahlungen; Antippen zeigt die Werte des jeweiligen Jahres. |
| **Entnahmephase** | Nachhaltige Entnahme (3 / 3,5 / 4 %) und Reichweite einer gewünschten Entnahme – beides in heutiger Kaufkraft. |
| **Altersvorsorgedepot** | Zulagen nach geltendem Recht ab 2027, Vergleich mit freiem ETF-Depot, Kostengrenze, bis zu der sich das AV-Depot lohnt, und zusätzliche Steuererstattung. |
| **Druckansicht** | Ergebnisbericht für A4 oder PDF: Eingaben als Werte, Diagramm, alle Ergebnisse und Rechenannahmen, mit Datum der Berechnung – immer in der hellen Darstellung. |
| **Teilen** | Link mit allen Eingaben, etwa um eine Rechnung weiterzugeben oder später wieder aufzurufen. |
| **Darstellung** | Hell- und Dunkelmodus „Kartentisch bei Nacht“; folgt der Geräteeinstellung, im Zahnrad umschaltbar. |

---

## Bedienung

Werte eintragen, Schieberegler bewegen oder Schalter antippen – alle Ergebnisse
aktualisieren sich sofort. Beim Verlassen eines Feldes werden große Zahlen mit
Tausenderpunkten dargestellt (150000 → 150.000). „Drucken / als PDF“ öffnet
den Druckdialog des Browsers; dort lässt sich der Bericht auch als PDF sichern.
„Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ – dieser Teil wird
nicht an einen Server übertragen; wer den Link erhält, sieht die Werte. Das
Zahnrad oben rechts wechselt zwischen Auto, Tag und Nacht; die Wahl wird nicht
gespeichert. Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben
werden weder gespeichert noch übertragen.

---

## Annahmen & Grenzen

Unverbindliche Modellrechnung, keine Anlage- oder Steuerberatung. Renditen sind
frei gewählte Annahmen, keine Zusage – Kurse schwanken und können fallen. Der
Rechner unterstellt eine konstante Jahresrendite und blendet damit das
Sequenzrisiko aus.

- **Sparphase:** Verzinsung monatlich aus der effektiven Jahresrendite nach
  Kosten, Sparrate nachschüssig. Steuer beim Verkauf am Ende:
  (Gewinn × (1 − Teilfreistellung) − Sparerpauschbetrag) × Steuersatz.
- **Nicht berücksichtigt:** Vorabpauschale (Basiszins 2026: 3,20 %),
  Ausgabeaufschläge, Krankenversicherungsbeiträge im Alter.
- **Entnahme:** in heutiger Kaufkraft; die Entnahme steigt jährlich mit der
  Inflation. Standard-Entnahmerate 3,5 %, weil Studien für deutsche und
  europäische Anleger niedrigere sichere Raten als die 4-Prozent-Regel aus den
  USA zeigen.
- **Altersvorsorgedepot:** Zulage 50 % auf die ersten 360 € Eigenbeitrag,
  25 % bis 1.800 € (höchstens 540 € im Jahr); Kinderzulage 100 % bis 300 € je
  Kind; einmalig 200 € unter 25 Jahren; Mindesteigenbeitrag 120 € im Jahr.
  Zulage jährlich am Jahresende gutgeschrieben; Auszahlung vereinfacht als
  gesamtes Kapital × Steuersatz im Alter. Förderberechtigte Beamte und Soldaten
  benötigen eine Einwilligung gegenüber ihrer Besoldungsstelle.
- **Stand:** Dezember 2026. Grundlagen: § 20, § 32d EStG; § 20 InvStG;
  Altersvorsorgereformgesetz (BGBl. 2026 I Nr. 156); BMF-Schreiben vom
  13.01.2026; Destatis.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Diagramm als selbst erzeugtes Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- Web-App-Manifest für die App-Ansicht nach „Zum Home-Bildschirm“.
- `index.html` ist minifiziert.

---

## Schriften

- Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
- Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
[Übersicht & Datenschutz](https://btm404.github.io/)
