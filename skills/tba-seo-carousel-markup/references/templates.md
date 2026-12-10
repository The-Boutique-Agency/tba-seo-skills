<!-- Copyright (c) 2026 The Boutique Agency | https://www.the-boutique-agency.de/ | MIT License -->

# JSON-LD-Vorlagen

Nur Felder verwenden, die für die jeweilige Entität mit sichtbaren Werten belegt sind. Leere oder unbekannte Felder komplett weglassen.

## Grundgerüst

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "ItemList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "item": { … }
    }
  ]
}
</script>
```

## Product – Einzelpreis (Offer)

```json
{
  "@type": "Product",
  "name": "Wintermantel Classic",
  "image": [
    "https://www.example.com/bilder/mantel-classic-16x9.jpg",
    "https://www.example.com/bilder/mantel-classic-4x3.jpg",
    "https://www.example.com/bilder/mantel-classic-1x1.jpg"
  ],
  "url": "https://www.example.com/maentel/wintermantel-classic",
  "offers": {
    "@type": "Offer",
    "price": "199.00",
    "priceCurrency": "EUR"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": 4.6,
    "ratingCount": 128
  }
}
```

## Product – Preisspanne (AggregateOffer)

```json
"offers": {
  "@type": "AggregateOffer",
  "lowPrice": "149.00",
  "highPrice": "229.00",
  "priceCurrency": "EUR"
}
```

## Restaurant

```json
{
  "@type": "Restaurant",
  "name": "Trattoria Esempio",
  "image": "https://www.example.com/bilder/trattoria.jpg",
  "url": "https://www.example.com/restaurants/trattoria-esempio",
  "priceRange": "€€",
  "servesCuisine": "Italienisch",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": 4.3,
    "ratingCount": 512
  }
}
```

## Hotel / VacationRental (LodgingBusiness)

```json
{
  "@type": "Hotel",
  "name": "Hotel Beispiel",
  "image": "https://www.example.com/bilder/hotel-beispiel.jpg",
  "url": "https://www.example.com/hotels/hotel-beispiel",
  "priceRange": "€€€",
  "amenityFeature": [
    { "@type": "LocationFeatureSpecification", "name": "WLAN", "value": true },
    { "@type": "LocationFeatureSpecification", "name": "Pool", "value": true }
  ]
}
```

## Event

```json
{
  "@type": "Event",
  "name": "Stadtführung Altstadt",
  "image": "https://www.example.com/bilder/stadtfuehrung.jpg",
  "url": "https://www.example.com/aktivitaeten/stadtfuehrung-altstadt",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "EUR"
  }
}
```

## Bild als ImageObject (Alternative zur URL)

```json
"image": {
  "@type": "ImageObject",
  "url": "https://www.example.com/bilder/produkt.jpg"
}
```
