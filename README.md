# Skill-Werkzeugkasten

Ein Werkzeugkasten praktischer Skills für Claude. Deutsch-nativ, wo es zählt — Englisch, wo es passt. Klein anfangen, mit der Zeit wachsen.

> Ein „Skill" ist eine Anleitung, die Claude eine wiederkehrende Aufgabe zuverlässig und gleich gut erledigen lässt — du musst sie nicht jedes Mal neu erklären.

## Skills

| Skill | Was er macht |
|-------|--------------|
| [**KI-Textcheck**](./ki-textcheck/) | Prüft deutsche Texte auf typische KI-Schreibspuren (Floskeln, Marketing-Bullshit-Bingo, „nicht X, sondern Y"-Antithesen, Übersetzungs-Artefakte) und schlägt konkrete Umschreibungen vor. Ändert nie ungefragt. |
| [**KNAPP**](./knapp/) | Constraint-first-Problemlösung: findet die kleinstmögliche Lösung, die das Kernproblem trotzdem löst, und macht Begrenzungen (Budget, Zeit, Team) zum Vorteil. Mit Streichliste und konkretem nächsten Schritt. |

*Mehr in Arbeit.*

## So nutzt du einen Skill in Claude

Zwei Wege:

### Weg A — Als Skill hinzufügen (empfohlen)
Den Skill-Ordner (`ki-textcheck/` samt `SKILL.md`) als Skill in Claude einbinden — in **Claude Code** den Ordner als Skill ablegen, in der **Claude-App** unter *Skills* hinzufügen (die genaue Stelle hängt von deiner App-Version ab). Das **Frontmatter bleibt dran**: `name` und vor allem `description` sind genau das, woran Claude erkennt, *wann* der Skill greifen soll. Danach feuert er automatisch, sobald es passt — z. B. „prüf den Text mal auf KI-Spuren".

### Weg B — Schnell einfügen (ohne Skill-Setup, zum Ausprobieren)
Den Teil **unter** dem Frontmatter (alles ab `# KI-Textcheck …`) kopieren und als erste Nachricht in einen Chat einfügen. Hier feuert nichts automatisch — du gibst Claude die Anweisung direkt, sie gilt für diesen Chat. Das Frontmatter (`name`/`description`) brauchst du beim manuellen Einfügen nicht.

## Lizenz

MIT — frei nutzen, anpassen, weitergeben. Ein Autor-Vermerk reicht. Siehe [LICENSE](./LICENSE).

## Autor

[Simeon Zickert](https://simeonzickert.de) — Klarheit für Unternehmer.
