<!-- Copyright (c) 2026 The Boutique Agency | https://www.the-boutique-agency.de/ | MIT License -->

# Google-Karussells mit strukturierten Daten (Beta) – Spezifikation

Quelle: https://developers.google.com/search/docs/appearance/structured-data/carousels-beta?hl=de
Doku-Stand: 2026-12-08

## 1. Verfügbarkeit (H1 – nur Hinweis)

Beta-Funktion, Computer und Mobilgeräte, nur in diesen Regionen und Kategorien:

| Region | Kategorien |
|---|---|
| EWR | Hotels, Ferienunterkünfte, Transportmittel, Flüge, lokale Unternehmen, mögliche Aktivitäten, Produkte |
| Türkei | Hotels, Ferienunterkünfte, lokale Unternehmen |
| Südafrika | Hotels, Ferienunterkünfte, mögliche Aktivitäten, Flüge, Produkte, Essenslieferdienste, Mietwagen, Busbuchungen |

Für die Teilnahme gibt es je Typ eigene Interessensformulare (EWR/Türkei; separates Formular für Südafrika) – auf der Doku-Seite verlinkt. Liegt der Zielmarkt außerhalb oder ist der Typ dort nicht gelistet: Hinweis ausgeben, JSON trotzdem erzeugen, wenn K1–K10 erfüllt sind.

## 2. Seitenanforderungen

- Es braucht eine **Übersichts-/Kategorieseite** mit mindestens drei Entitäten und **mehrere eigenständige Detailseiten**. Ankerpunkte auf einer einzigen Seite zählen nicht.
- Das Markup kommt **nur auf die Übersichtsseite**. Detailseiten brauchen kein Karussell-Markup, ihre URLs müssen aber im Markup der Übersichtsseite stehen.
- **Alle Elemente** der Übersichtsseite sollen ausgezeichnet werden.
- **Paginierung:** Jede Seite bekommt eine eigene `ItemList` mit genau den Entitäten dieser Seite.
- **Infinite Scroll:** Nur die Entitäten auszeichnen, die beim ersten Laden im Viewport erscheinen.
- Seiten dürfen nicht durch robots.txt, `noindex` oder Login blockiert sein (Abschnitt Validierung der Doku).
- Es gelten die Google-Grundlagen und die allgemeinen Richtlinien für strukturierte Daten.

## 3. Typen

- `ItemList` muss mit mindestens einem dieser Typen kombiniert werden: `LocalBusiness` (inkl. Untertypen wie `Restaurant`, `Hotel`, `VacationRental`), `Product`, `Event`.
- Typen dürfen gemischt werden (z. B. Event + LocalBusiness für „Mögliche Aktivitäten“).
- Generische Typen sind erlaubt. Für empfohlene typspezifische Properties muss aber der passende spezifische Typ verwendet werden:
  - `servesCuisine` nur bei `Restaurant`
  - `amenityFeature` nur bei `LodgingBusiness` und Untertypen (`Hotel`, `VacationRental` …)
- Immer den spezifischsten passenden schema.org-Untertyp wählen, der aus der Seite eindeutig hervorgeht.

### Entität vs. Navigation (TBA-Auslegung, nicht Google-Doku)

Die Doku verlangt, dass alle Elemente der Übersichtsseite ausgezeichnet werden, definiert aber nicht, was als Element zählt. Auslegung:

- **Entität:** ein einzelnes Produkt, Event oder Unternehmen mit eigener Detailseite.
- **Navigation:** Kachel/Link auf eine weitere Übersicht (Kategorie, Unterkategorie, Filter, Marke). Merkmale: Ziel listet wieder mehrere Entitäten, Pfad einer Kategorie-URL, meist kein Preis, oft Plural-Name (z. B. „Bücher“, „Kurse“, „Zubehör“).
- Navigation wird nicht ausgezeichnet und zählt weder für K2 noch für K10.
- Grenzfall (z. B. Bundle oder Paket): als Entität werten, wenn die Zielseite eine eigene Kauf- oder Buchungsmöglichkeit hat; sonst einmal nachfragen.
- Im Bericht die als Navigation gewerteten Kacheln in einer Zeile nennen, damit die Einordnung nachvollziehbar ist.

## 4. Feldtabellen

### ItemList

| Feld | Status | Regel |
|---|---|---|
| `itemListElement` | Pflicht | Liste von `ListItem`, mindestens 3 |
| `itemListElement.position` | Pflicht | Integer, beginnt bei 1, fortlaufend in Seitenreihenfolge |
| `itemListElement.item` | Pflicht | Objekt vom Typ LocalBusiness-Untertyp, Product oder Event |

Alle Item-URLs müssen auf **verschiedene** Seiten derselben Domain zeigen.

### Gemeinsame Item-Felder

| Feld | Status | Regel |
|---|---|---|
| `image` | Pflicht | URL oder `ImageObject`; mindestens ein Bild; **keine Logos**; crawlbar, von Google unterstütztes Format, zeigt den Inhalt. Empfohlen: mehrere Bilder in 16:9, 4:3, 1:1, je mindestens 50.000 Pixel (Breite × Höhe) |
| `name` | Pflicht | Text, wird als Titel angezeigt; HTML wird ignoriert → reinen Text verwenden |
| `url` | Pflicht | Kanonische URL der eigenständigen Detailseite; eindeutig; gleiche Domain oder Sub-/Superdomain der Übersichtsseite; **keine Ankerlinks** |
| `aggregateRating` | Empfohlen | Typ `AggregateRating` |
| `aggregateRating.ratingValue` | Empfohlen | Number oder Text (z. B. `4`, `60%`, `6/10`); Standardskala 1–5; Dezimalpunkt, kein Komma |
| `aggregateRating.ratingCount` | Empfohlen | Number, Gesamtzahl der Bewertungen |
| `aggregateRating.bestRating` | Empfohlen | Number, Standard 5; setzen, wenn die Skala nicht 5 ist |

### LocalBusiness (inkl. Untertypen)

| Feld | Status | Regel |
|---|---|---|
| `amenityFeature` | Empfohlen | Nur `LodgingBusiness`-Typen; `LocationFeatureSpecification` mit `name` und `value` |
| `priceRange` | Empfohlen | Text, Preisstufe (`$`, `$$`, `€€`) oder Spanne (`$-$$`); **unter 12 Zeichen**, sonst wird er nicht angezeigt |
| `servesCuisine` | Empfohlen | Nur `Restaurant`; Text zur Küche |

### Product

| Feld | Status | Regel |
|---|---|---|
| `offers` | Empfohlen | `Offer` **oder** `AggregateOffer` |
| `offers.price` | (bei Offer) | Preis; Dezimalpunkt |
| `offers.lowPrice` / `offers.highPrice` | (bei AggregateOffer) | Preisspanne; **kein `price`** bei AggregateOffer |
| `offers.priceCurrency` | (bei beiden) | Dreistelliger ISO-4217-Code; fehlt er, nimmt Google USD an → immer setzen |

### Event

| Feld | Status | Regel |
|---|---|---|
| `offers` | Empfohlen | Gleiche Struktur wie Product; kostenlos → `price` = `0`; Preis inkl. Servicegebühren |

## 5. Feld-Whitelist (nichts anderes ausgeben)

```
@context, @type
ItemList: itemListElement
ListItem: @type, position, item
item: @type, name, image, url, aggregateRating, offers, priceRange, servesCuisine, amenityFeature
ImageObject: @type, url
AggregateRating: @type, ratingValue, ratingCount, bestRating
Offer: @type, price, priceCurrency
AggregateOffer: @type, lowPrice, highPrice, priceCurrency
LocationFeatureSpecification: @type, name, value
```

Typbindung: `priceRange`, `servesCuisine`, `amenityFeature` nur bei LocalBusiness-Typen (mit den Einschränkungen oben); `offers` nur bei Product und Event.

## 6. Prüfkriterien

### K.-o.-Kriterien (blockieren JSON)

| ID | Kriterium |
|---|---|
| K1 | Seite ist eine Übersichts-/Kategorieseite, keine Detailseite (Detailseite → fester Hinweis aus SKILL.md, Abbruch) |
| K2 | Mindestens 3 Entitäten (pro Paginierungsseite bzw. im initialen Viewport) |
| K3 | Jede Entität verlinkt auf eine eigenständige Detailseite – keine Ankerlinks (`#…`), keine fehlenden Links |
| K4 | Alle Detail-URLs sind eindeutig (keine Dubletten) |
| K5 | Alle Detail-URLs liegen auf derselben Domain oder einer Sub-/Superdomain der Übersichtsseite |
| K6 | Jede Entität hat mindestens ein Bild, das kein Logo ist und eine absolute, crawlbare URL hat |
| K7 | Jede Entität hat einen Namen |
| K8 | Jede Entität lässt sich LocalBusiness (Untertyp), Product oder Event zuordnen |
| K9 | Übersichtsseite nicht durch `noindex`, robots.txt oder Login blockiert (soweit prüfbar) |
| K10 | Alle Entitäten der Seite werden ausgezeichnet – keine Einträge weglassen |

### Empfehlungen (Lücke melden, JSON trotzdem)

| ID | Kriterium |
|---|---|
| E1 | `aggregateRating` vorhanden, wo Bewertungen sichtbar sind; vollständig (Wert, Anzahl, ggf. Skala) |
| E2 | Mehrere Bilder in 16:9, 4:3, 1:1 mit je ≥ 50.000 Pixeln |
| E3 | Product/Event: `offers` mit Preis und Währung (ISO 4217) |
| E4 | LocalBusiness: `priceRange` vorhanden und < 12 Zeichen (≥ 12 Zeichen → weglassen und melden) |
| E5 | Restaurant: `servesCuisine` |
| E6 | LodgingBusiness: `amenityFeature` |
| E7 | Spezifischster Typ statt generischem Typ (z. B. `Restaurant` statt `LocalBusiness`) |
| E8 | Detail-URL ist die kanonische URL (z. B. ohne Tracking-Parameter) |

### Hinweise (blockieren nie)

| ID | Hinweis |
|---|---|
| H1 | Markt/Kategorie: Zielmarkt oder Typ nicht in der Verfügbarkeitstabelle (Abschnitt 1) |
| H2 | Navigationskacheln stehen im selben Raster wie Entitäten → optisch trennen (TBA-Auslegung) |

## 7. Formatregeln

- JSON-LD, ein `<script type="application/ld+json">`-Block pro Seite.
- Absolute URLs (https://…).
- Zahlen mit Dezimalpunkt; Preise als String oder Zahl ohne Währungszeichen und ohne Tausendertrennzeichen (`"1299.00"`, nicht `"1.299,00 €"`).
- `name` ohne HTML, Entities dekodiert.
- Reihenfolge der `ListItem` = Reihenfolge auf der Seite.
