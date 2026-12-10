# TBA SEO Skills

Claude Skills für SEO und GEO von [The Boutique Agency](https://www.the-boutique-agency.de/), München – frei nutzbar unter MIT-Lizenz.

*Free Claude Skills for SEO and GEO by The Boutique Agency, Munich. Skills are written in German.*

## Skills

| Skill | Wofür | Version |
|---|---|---|
| [`tba-seo-carousel-markup`](skills/tba-seo-carousel-markup) | Prüft Übersichtsseiten gegen Googles Anforderungen für „Karussells mit strukturierten Daten (Beta)“ und erzeugt `ItemList`-JSON-LD (Product, Event, LocalBusiness) – streng nach Google-Doku, ohne erfundene Werte. | 1.1.2 |

## Installation

### Claude (Web, Desktop)

1. Skill-Ordner herunterladen, z. B. `skills/tba-seo-carousel-markup`.
2. Den Ordner als ZIP packen – `SKILL.md` muss im obersten Ordner des ZIPs liegen.
3. In Claude unter *Einstellungen → Capabilities → Skills* hochladen.
4. Aufruf über den Skill-Namen, z. B. `/tba-seo-carousel-markup`.

### Claude Code

```bash
git clone https://github.com/The-Boutique-Agency/tba-seo-skills.git
cp -r tba-seo-skills/skills/tba-seo-carousel-markup ~/.claude/skills/
```

## Feedback

Fehler gefunden oder hat Google die Doku geändert? Bitte ein [Issue](../../issues) anlegen.

## Über uns

Als inhabergeführte Boutique-Agentur aus München beweisen wir, dass profitables Wachstum und nachhaltiges Handeln keine Gegensätze sind. Wir sind stolz darauf, eine der wenigen B Corp™ zertifizierten Agenturen Deutschlands zu sein. Unser Fokus: Komplexe organische Strukturen im E-Commerce- und Enterprise-Umfeld auf das nächste Level heben. Unser Team aus über 30 Expert:innen liefert maßgeschneiderte Strategien in den Bereichen [SEO/GEO](https://www.the-boutique-agency.de/de/seo/geo), [SEA](https://www.the-boutique-agency.de/de/sea-agentur) und [Paid Social](https://www.the-boutique-agency.de/de/services/paid-social-consulting).

## Lizenz

Der Code und die Inhalte der Skills stehen unter der [MIT-Lizenz](LICENSE) © 2026 The Boutique Agency.

Die Lizenz umfasst keine Marken- oder Namensrechte. Der Name „The Boutique Agency“, das TBA-Logo und weitere Kennzeichen dürfen nicht genutzt werden, um eigene Produkte oder Leistungen zu bewerben oder den Eindruck einer Zusammenarbeit mit The Boutique Agency zu erwecken.
