<!-- Copyright (c) 2026 The Boutique Agency | https://www.the-boutique-agency.de/ | MIT License -->

# Changelog – tba-seo-carousel-markup

Format nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), Versionierung nach [SemVer](https://semver.org/lang/de/).

- **MAJOR:** Prüflogik oder Output ändert sich grundlegend (z. B. neue K.-o.-Kriterien durch Doku-Änderung)
- **MINOR:** neue Typen, Felder oder Input-Wege
- **PATCH:** Formulierungen, Korrekturen, Beispiele

Bei jedem Doku-Abgleich das Datum unter „Doku-Stand“ in `SKILL.md` und `references/google-carousel-spec.md` aktualisieren und hier eintragen – auch wenn sich nichts geändert hat.

## [1.1.2] – 2026-12-10

### Hinzugefügt
- Lizenz-Hinweis (MIT, The Boutique Agency) in `SKILL.md` und allen Referenz-Dateien, `license: MIT` im Frontmatter.

## [1.1.1] – 2026-12-08

### Geändert
- Verweise auf einen internen Skill durch allgemeine Hinweise ersetzt (öffentliche Version).
- Browser-Fallback toolneutral formuliert („Browser-Tool, z. B. Claude in Chrome, falls verfügbar“).
- Nummerierung der Grundprinzipien korrigiert.

## [1.1.0] – 2026-12-08

### Hinzugefügt
- Regel „Entität vs. Navigation“ (TBA-Auslegung): Kacheln auf Kategorie-/Unterkategorie-Übersichten werden nicht ausgezeichnet und zählen nicht für K2/K10.
- Hinweis H2: Navigationskacheln im selben Raster wie Entitäten.
- Absicherung von K.-o.-Befunden: Beruht ein ✗ allein auf WebFetch, wird er vor der Ausgabe im Browser gegen den DOM geprüft.
- Option nach „❌ Kein Markup“: Markup auf ausdrücklichen Wunsch trotzdem mit den vorhandenen Daten erstellen (neuer Schritt 6, mit Warnzeile und Liste der Verstöße). Nicht bei Detailseiten.
- Grundprinzip: TBA-Auslegungen im Bericht als solche kennzeichnen.

### Geändert
- Grundprinzip 3 und Skill-Beschreibung an die neue Option angepasst.
- Hinweise im Output unter einem Punkt zusammengefasst (H1, H2).

## [1.0.0] – 2026-12-08

### Hinzugefügt
- Erstversion auf Basis der Google-Doku „Karussells mit strukturierten Daten (Beta)“, Stand 2026-12-08.
- Aufruf nur direkt über `/tba-seo-carousel-markup`.
- Startmeldung mit drei Input-Wegen: Live-URL (WebFetch, Fallback Claude in Chrome), HTML-Code, Datenliste.
- Seitentyp-Erkennung: Detailseite → fester Hinweis „Karussell-Markup gehört auf die Übersichtsseite. Auf Produktseiten nutze das Product-Markup.“, kein JSON.
- Prüflogik mit 10 K.-o.-Kriterien (K1–K10, blockieren JSON), 8 Empfehlungen (E1–E8, JSON mit Lückenliste) und Markt-Hinweis (H1, nie blockierend).
- Feld-Whitelist: nur Properties aus der Doku.
- JSON-LD-Vorlagen für Product (Offer/AggregateOffer), Restaurant, Hotel/VacationRental, Event.
- Output: Ergebniszeile, Prüftabelle, Fixes, Marktinfo, JSON-LD, Validierungsschritte.
