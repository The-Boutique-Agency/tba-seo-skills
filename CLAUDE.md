# tba-seo-skills – Hinweise für Claude

Öffentliches Repo von The Boutique Agency. Alles hier ist für jeden im Internet lesbar.

Skills liegen unter `skills/<skill-name>/`, jeweils mit `SKILL.md` und optional `references/`, `scripts/`, `assets/`, `CHANGELOG.md`.

## Regeln für Inhalte

- Skill-Namen: `tba-seo-<topic>`. Ordnername = `name:` im Frontmatter der `SKILL.md`.
- Keine Verweise auf interne Skills, Kunden, Personen, interne Tools oder Projektzahlen.
- Jeder Skill bekommt `license: MIT` im Frontmatter und direkt unter dem Frontmatter von `SKILL.md` sowie oben in jeder weiteren Datei den Hinweis `<!-- Copyright (c) 2026 The Boutique Agency | https://www.the-boutique-agency.de/ | MIT License -->` (in Skripten als Code-Kommentar). Nie vor dem Frontmatter – `SKILL.md` muss mit `---` beginnen.
- Jede Änderung an einem Skill bekommt einen Eintrag im `CHANGELOG.md` des Skills (SemVer) und die Version in der `README.md` wird angepasst.
- Nach dem Merge einer neuen Skill-Version ein Release anlegen: Tag `<skill-name>-v<version>`, als Asset `<skill-name>.skill` (ZIP mit dem Skill-Ordner als oberster Ebene, ohne `.DS_Store`). Danach den Download-Link in der `README.md` auf das neue Release umstellen.
- Keine Zugangsdaten, keine Rohdaten.

## Git-Workflow (für Claude Code)

Wenn jemand „committen und pushen“ o. ä. sagt:

1. Nie direkt auf `main` committen. Ist der aktuelle Branch `main`, zuerst einen Branch anlegen: `<typ>/<kurzbeschreibung>` (typ: `feat`, `fix`, `docs`).
2. Vor dem Commit `git status` und `git diff` prüfen. Nur Dateien committen, die zur Änderung gehören.
3. Vor dem Push den Diff auf interne Inhalte prüfen (Kundennamen, Personen, interne Tools). Funde melden und nicht pushen.
4. Commit-Message auf Deutsch: erste Zeile max. 72 Zeichen, Skill-Kürzel vorne. Bei größeren Änderungen darunter 1–3 Stichpunkte zum *Warum*.
5. Pushen, Pull Request mit `gh pr create` anlegen. Bei öffentlichen Repos **nicht** selbst mergen, sondern den Link ausgeben – eine zweite Person schaut drüber.
6. Danach `git switch main` und `git pull`.
