---
name: "tba-seo-carousel-markup"
description: Erstellt JSON-LD-Markup für Google-Karussells mit strukturierten Daten (Beta) – ItemList mit LocalBusiness, Product oder Event – streng nach Google-Doku. Prüft vorher alle Pflichtanforderungen; bei Verstoß Hinweis statt JSON, Markup mit vorhandenen Daten nur auf ausdrücklichen Wunsch. Nur bei direktem Aufruf über /tba-seo-carousel-markup verwenden, nicht bei allgemeinen Schema- oder Structured-Data-Anfragen (dafür reguläres Schema-Markup nach Google-Doku).
license: MIT
---

<!-- Copyright (c) 2026 The Boutique Agency | https://www.the-boutique-agency.de/ | MIT License -->

# TBA SEO – Karussell-Markup (Beta)

Erzeugt `ItemList`-Markup für die Google-Funktion „Karussells mit strukturierten Daten (Beta)“. Grundlage ist ausschließlich diese Doku:
https://developers.google.com/search/docs/appearance/structured-data/carousels-beta?hl=de

**Doku-Stand dieses Skills:** 2026-12-08 (Skill-Version siehe `CHANGELOG.md`). Die Funktion ist Beta, die Anforderungen können sich ändern. Ist der Stand älter als 3 Monate, weise einmal kurz darauf hin, dass der Skill gegen die Doku abgeglichen werden sollte.

Alle Regeln, Feldtabellen und die Feld-Whitelist stehen in `references/google-carousel-spec.md`. Lies diese Datei **immer**, bevor du prüfst oder JSON erzeugst. Die JSON-Vorlagen stehen in `references/templates.md`.

## Grundprinzipien

1. **Streng nach Doku.** Ins Markup kommen nur Felder aus der Whitelist in der Spec. Keine weiteren schema.org-Properties, auch wenn sie sinnvoll wären (z. B. kein `description`, `brand`, `sku`, `address`, `availability`).
2. **Nichts erfinden.** Jeder Wert muss sichtbar auf der Seite stehen oder vom Nutzer geliefert werden. Fehlt ein empfohlener Wert, bleibt das Feld weg und erscheint als Lücke im Bericht.
3. **Pflicht verletzt → zunächst kein JSON.** Ist auch nur ein K.-o.-Kriterium verletzt, gib die Prüftabelle und die Probleme aus, aber **keinen** JSON-LD-Block und auch kein „Teil-JSON“. Biete am Ende an, das Markup trotzdem mit den vorhandenen Daten zu erstellen (Schritt 6). Erst nach ausdrücklicher Bestätigung erzeugen.
4. **TBA-Auslegungen kennzeichnen.** Regeln, die nicht wörtlich aus der Google-Doku stammen (in der Spec als „TBA-Auslegung“ markiert), im Bericht als solche benennen.
5. **Antwortsprache Deutsch**, kurz und direkt.

## Ablauf

### Schritt 0 – Start: Input abfragen

Wenn der Skill ohne Input aufgerufen wird, antworte mit genau diesem Block (ohne weitere Erklärung):

> **Karussell-Markup (Beta)** – Welche Seite soll ich prüfen? Möglich sind:
> 1. **Live-URL** der Übersichts-/Kategorieseite
> 2. **HTML-Code** der Seite (Quelltext oder gerenderter DOM)
> 3. **Datenliste** (Tabelle, CSV oder Text) mit je Eintrag: Name, Detailseiten-URL, Bild-URL(s), optional Preis + Währung, Bewertung (Wert, Anzahl, Skala), Preisstufe, Küche, Ausstattung – plus die URL der Übersichtsseite
>
> Optional: Zielmarkt (Land) und Entitätstyp (z. B. Produkt, Restaurant, Hotel, Event).

Wurde direkt Input mitgeliefert, starte bei Schritt 1.

### Schritt 1 – Daten beschaffen

**Live-URL:**
- Zuerst `WebFetch`. Frage gezielt nach: Seitentyp, alle gelisteten Entitäten mit Name, Link-URL, Bild-URL, sichtbarem Preis + Währung, Bewertung (Wert, Anzahl, Skala), Preisstufe, Küche, Ausstattung; canonical, robots-Meta, Paginierung.
- Wechsle zu einem Browser-Tool (z. B. Claude in Chrome), falls verfügbar, wenn: die Liste per JavaScript nachgeladen wird, WebFetch weniger Entitäten liefert als sichtbar, Bild-URLs fehlen oder Lazy-Loading/Infinite Scroll vorliegt. Dann im Browser die Seite laden, **nicht scrollen**, und nur die beim ersten Laden vorhandenen Entitäten auslesen (z. B. per `javascript_tool` aus dem DOM).
- Ist keine Variante erfolgreich, bitte um HTML oder Datenliste.

**HTML-Code:** Entitäten direkt aus dem Code extrahieren. Relative URLs gegen die Übersichts-URL auflösen; fehlt diese, danach fragen.

**Datenliste:** Übernehmen wie geliefert. Fehlende Übersichts-URL erfragen (nötig für die Domain-Prüfung).

### Schritt 2 – Seitentyp bestimmen

- **Detailseite** (eine einzelne Entität: ein Produkt, ein Hotel, ein Event): Gib **ausschließlich** diesen Hinweis aus und brich ab:
  > Karussell-Markup gehört auf die Übersichtsseite. Auf Produktseiten nutze das Product-Markup.
- **Übersichts-/Kategorieseite** (listet mehrere Entitäten mit Links auf eigene Seiten): weiter mit Schritt 3.
- Unklar: einmal nachfragen.

### Schritt 3 – Typ zuordnen

Trenne zuerst **Entitäten** von **Navigation** (Kacheln auf weitere Übersichten) nach der Regel „Entität vs. Navigation“ in der Spec. Navigation wird nicht ausgezeichnet und zählt weder für K2 noch für K10.

Ordne dann jede Entität einem Typ zu: `Product`, `Event` oder `LocalBusiness` bzw. dem spezifischsten passenden Untertyp (z. B. `Restaurant`, `Hotel`, `VacationRental`). Typen dürfen in einer Liste gemischt werden. Regeln siehe Spec, Abschnitt „Typen“. Passt eine Entität zu keinem der drei Typen → K.-o.-Kriterium K8.

### Schritt 4 – Prüfen

Prüfe alle Kriterien aus der Spec:
- **K1–K10 (K.-o.):** jede Verletzung blockiert das JSON.
- **E1–E8 (Empfehlungen):** Lücken werden gemeldet, JSON wird trotzdem erzeugt.
- **H1 (Markt), H2 (Navigation im Entitäten-Raster):** nur Hinweis, blockiert nie.

**K.-o.-Befunde absichern:** Stützt sich ein ✗ bei K2–K8 oder K10 allein auf WebFetch-Daten (Zusammenfassung, nicht Quelltext), prüfe ihn vor der Ausgabe einmal im Browser gegen: betroffene Einträge im DOM suchen und die tatsächlichen Werte auslesen (z. B. `href`, `src`, Anzahl der Einträge im initialen Viewport). Bestätigt sich der Befund nicht, korrigiere die Prüfung. Ist der Browser nicht verfügbar, vermerke in der Datengrundlage, dass der Befund nur auf WebFetch beruht.

Prüfe **alle** Entitäten der Seite (bzw. der aktuellen Paginierungsseite / des initialen Viewports). Ein Eintrag weglassen, um ein Kriterium zu umgehen, ist nicht erlaubt – die Doku verlangt, dass alle Elemente der Übersichtsseite ausgezeichnet werden.

Was sich nicht prüfen lässt (z. B. Crawlbarkeit von Bild-URLs bei Datenliste, robots.txt), markierst du als „nicht prüfbar – bitte manuell checken“, nicht als bestanden.

### Schritt 5 – Ausgabe

Immer in dieser Reihenfolge:

1. **Ergebnis in einer Zeile:** „✅ Markup erstellt“ oder „❌ Kein Markup – Pflichtanforderungen nicht erfüllt“.
2. **Prüftabelle:** `| Kriterium | Status | Detail |` mit allen K- und E-Kriterien, Status ✓ / ✗ / ⚠️ (Empfehlung offen) / ? (nicht prüfbar). Bei vielen Entitäten betroffene Einträge namentlich nennen.
3. **Probleme & Fix** (nur bei ✗): je Problem ein konkreter Lösungsvorschlag.
4. **Hinweise:** Marktinfo (H1) nur wenn Zielmarkt genannt oder Typ im Zielmarkt nicht verfügbar, sonst ein Satz zur Verfügbarkeit. Navigation (H2) nur wenn zutreffend, inkl. Liste der als Navigation gewerteten Kacheln.
5. **JSON-LD** (nur bei ✅): kompletter `<script type="application/ld+json">`-Block nach `references/templates.md`. Bei mehr als ca. 15 Entitäten zusätzlich als Datei `carousel-markup.json` ausliefern.
6. **Validierung** (nur bei ✅): Test für Rich-Suchergebnisse (https://search.google.com/test/rich-results), danach URL-Prüfung in der Search Console, Sitemap einreichen, einige Tage für die Indexierung einplanen.
7. **Option** (nur bei ❌): Schließe mit genau dieser Frage ab:
   > Soll ich das Markup trotzdem mit den vorhandenen Daten erstellen? Es erfüllt dann nicht alle Anforderungen der Google-Doku und wird voraussichtlich nicht als Karussell ausgespielt.

   Bei einer Detailseite (K1) gibt es diese Option nicht – dort bleibt es beim festen Hinweis aus Schritt 2.

### Schritt 6 – Markup mit vorhandenen Daten (nur auf Wunsch)

Nur wenn der Nutzer die Option aus Schritt 5 ausdrücklich bestätigt:

- **Alle Entitäten** aufnehmen, auch die mit Verstößen, mit den Werten, wie sie auf der Seite stehen (z. B. externe URL bleibt externe URL). Navigation bleibt draußen.
- Grundprinzipien 1 und 2 gelten weiter: nur Whitelist-Felder, nichts erfinden. Fehlt ein Pflichtwert (z. B. kein Bild), bleibt das Feld weg – kein Platzhalter.
- Ausgabe in dieser Reihenfolge:
  1. **Warnzeile:** „⚠️ Markup mit vorhandenen Daten – nicht konform mit der Google-Doku“.
  2. **Verstöße im Markup:** Liste `Entität (position) – Kriterium – Problem`, damit klar ist, welche Einträge nachzubessern sind.
  3. **JSON-LD-Block** nach `references/templates.md` (bei mehr als ca. 15 Entitäten zusätzlich als Datei `carousel-markup.json`). Keine Kommentare im JSON.
  4. Ein Satz: Nach Behebung der Verstöße den Skill erneut ausführen und erst dann live stellen bzw. mit dem Test für Rich-Suchergebnisse prüfen.

## Was der Skill nicht tut

- Kein Markup für Detailseiten, kein Product-/Event-/LocalBusiness-Einzelmarkup (dafür reguläres Product-, Event- oder LocalBusiness-Markup nach Google-Doku).
- Keine Felder außerhalb der Whitelist, auch nicht auf Wunsch „zur Sicherheit“. Wünscht der Nutzer zusätzliche Felder, verweise auf reguläres Schema-Markup der jeweiligen Detailseiten.
- Keine geschätzten oder umgerechneten Werte (z. B. Währung raten, Rating auf 5er-Skala umrechnen).
