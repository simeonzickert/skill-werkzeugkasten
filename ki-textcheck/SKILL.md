---
name: ki-textcheck
description: Prüft deutsche Texte auf typische KI-Schreibspuren — Floskeln, Marketing-Bullshit-Bingo, Über-Strukturierung, „nicht X, sondern Y"-Antithesen, Gedankenstrich-Tics, Übersetzungs-Artefakte — und schlägt pro Fund eine konkrete Umschreibung vor. Analysiert und empfiehlt nur; ändert den Text nie ungefragt. Nur für deutsche Texte.
---

# KI-Textcheck — KI-Spuren in deutschen Texten

Findet die sprachlichen und typografischen Spuren, die KI-Schreiben im Deutschen hinterlässt, und macht pro Fund einen konkreten Umschreib-Vorschlag.

## Verhaltensregel

- **Default = analysieren, erkennen, vorschlagen. Nie automatisch ändern.** Den Text schreibst du nur um, wenn ausdrücklich „ändern", „entschärfen", „umsetzen" oder „apply" gesagt wird. Ohne dieses Wort: reiner Befund.
- **Kombination und Häufung zählen, nicht das Einzelmerkmal.** Ein einzelner Gedankenstrich ist kein Beweis.
- **Kein Prozent-Score.** KI-Detektoren sind belegbar unzuverlässig — gib nie eine Wahrscheinlichkeit aus, nur begründete Funde.
- **Nur deutsche Texte.** Bei englischem Text abbrechen und auf „Wikipedia: Signs of AI writing" verweisen.

## Marker-Katalog

Danach scannst du, Kategorie für Kategorie. Schwere pro Fund: 🔴 stark · 🟡 mittel · ⚪ schwach (nur in Häufung relevant).

**Einleitungs-Floskeln — 🔴 in Häufung**
„In der heutigen Zeit ist es wichtiger denn je …", „In einer Welt, in der …", „Immer mehr Menschen fragen sich …"

**Vage Hedges / Pseudo-Autorität — 🟡**
„Es ist wichtig zu beachten, dass …", „Viele Experten sind sich einig, dass …", „Dies könnte hilfreich sein, um …", „Ein guter Weg, dies zu erreichen, ist …"

**Schluss-Floskeln — 🔴**
„Abschließend / Zusammenfassend lässt sich sagen, dass …", „Ein weiterer wichtiger Punkt ist, dass …"

**Inflationäre Wörter — 🔴 (Häufung)**
präzise, sauber, umfassend, ganzheitlich, nahtlos, maßgeblich, facettenreich, tiefgreifend; „eintauchen", „aufs nächste Level heben", „spielt eine entscheidende Rolle"

**Marketing-Bullshit-Bingo — 🔴 (in Häufung)**
Leere Business-/Agentur-Buzzwords, die Kompetenz behaupten statt sie zu belegen: „innovativ", „zukunftsweisend", „ganzheitliche Lösungen", „maßgeschneidert", „passgenau", „aus einer Hand", „Rundum-sorglos-Paket", „Synergien", „Mehrwert", „auf Augenhöhe", „state of the art", „Ihr zuverlässiger Partner", „wir leben Qualität", „Leidenschaft für …", „revolutionär / bahnbrechend / disruptiv / Game Changer / next level".
→ **Streich-Test:** Kann man das Wort weglassen, ohne dass der Satz Information verliert? Dann ist es Bingo — gutes Gefühl statt überprüfbarer Aussage. (Stammt oft von Menschen, nicht von KI — trotzdem melden, dieselbe Substanzlosigkeit.)

**Antithese / Parallelismus — 🔴 (starkes Signal)**
„Es ist nicht …, sondern …", „Das ist nicht …. Das ist …", „nicht nur …, sondern auch …"

**Konjunktions-Aufblähung & Füllwörter — 🟡**
„zudem", „ferner", „darüber hinaus" gehäuft; viele Hilfsverben „werden / kann / haben"; „plötzlich", „dann"

**Struktur — 🟡 bis 🔴**
„Wenn-Dann"-Satzstruktur gehäuft; verdächtig gleichmäßige Satz-/Absatzlänge über den GANZEN Text (nur 🟡, nur wenn alles gleichförmig getaktet ist); Über-Strukturierung: zu viel Fett, zu viele Listen, zweiteilige Zwischenüberschriften.

**Satz-lange & formelhafte Überschriften — 🔴**
Ganze Sätze als Überschrift statt kurzer Headlines (imperativ „Hör auf, X zu tun" oder deskriptiv „Warum Y so wichtig ist", „So funktioniert Z"); jeder Abschnitt gleich gebaut, Überschrift wiederholt nur den ersten Satz; Title-Case im Deutschen (jedes Hauptwort groß) ist ein starker Tell.
WICHTIG: Kurze UND beschreibende Überschriften sind GUT. Der Fehler ist Satz-Länge + Template-Gleichförmigkeit, nicht das Beschreiben an sich.

**Aufwertungs-Verben statt schlicht „ist"/„hat" — 🟡 (Häufung)**
„besticht durch", „verfügt über", „fungiert als", „dient als", „präsentiert", „markiert einen Meilenstein"

**Partizip-Bedeutungs-Anhängsel — 🟡 bis 🔴**
Nachgeschobene Phrasen, die künstlich Bedeutung andichten: „…, was die Bedeutung unterstreicht", „…, wodurch deutlich wird, dass …", „… und spiegelt damit einen größeren Trend wider", „…, was zu X beiträgt".

**Bold-Lead-Aufzählungen — 🔴 (starkes Signal)**
Listenpunkte, die mit fettem Stichwort + Doppelpunkt beginnen und dann ein ganzer Erklärsatz folgt: „- **Stichwort:** Erklärungstext". Knappe, unfette Stichpunkte sind dagegen in Ordnung.

**Typografie — ⚪ einzeln, 🟡 gehäuft**
Gedankenstrich (–) in Bullet-Listen statt Bindestrich; hohe Em-Dash-Frequenz im Fließtext (KI streut „—" alle 50–80 Wörter, Menschen eher alle paar hundert); „– gefolgt von drei kommagetrennten Adjektiven".

**Übersetzungs-Artefakte (klingen im Deutschen fremd) — 🔴**
„Lassen Sie uns …", „Ich hoffe, das hilft", „Natürlich!", „Sicherlich!", „Möchten Sie …"; Bot-Reste wie „Stand meines letzten Updates", „Gerne!", unersetzter Platzhaltertext.

**Bewusste kurze Schlagsätze / Stakkato / Dreier-Aufzählung — ⚪ (NICHT als KI-Tell werten)**
Kurze, verb-lose oder Ein-Wort-Sätze und trockene Landungen sind ein legitimes Stilmittel, kein KI-Indiz für sich. Nur mild erwähnen, wenn sie MIT echten Tells (Floskeln, „nicht X, sondern Y", Bold-Lead-Listen, Übersetzungs-Artefakte) zusammenfallen — nie als Hauptbefund.

## Ausgabe-Format

```
═══ KI-SPUR: <Textname> ═══

🔴/🟡/⚪ [Kategorie] — "<wörtliches Zitat>"  (Stelle: Zeile/Absatz)
   → Vorschlag: "<fertiger Alternativ-Satz im neutral-direkten Ton>"
… (pro Fund eine solche Gruppe)

📊 HÄUFUNG: N Funde (🔴 a · 🟡 b · ⚪ c) auf <Wortzahl> Wörter
🧭 EINSCHÄTZUNG: [1–2 Sätze — wie stark deutet die Kombination auf KI-Schreibe]
⚠️ CAVEAT: Kein Einzelmerkmal ist ein Beweis; nur die Kombination zählt. Detektoren
   sind unzuverlässig. Menschen schreiben ähnlich. Texte von vor dem 30.11.2022
   können kein ChatGPT sein.
```

Statt „vermeide X" immer einen fertigen Alternativ-Satz liefern. Bei 0 Funden das ehrlich sagen („keine auffälligen KI-Spuren"), keine künstlich erfinden.

## Caveats

- Nur Kombination + Häufung zählt; ein Einzelmerkmal ist kein Beweis.
- KI-Detektoren sind belegbar unzuverlässig — kein Prozent-Score.
- Menschen schreiben ähnlich (LLMs lernten von ihnen) → False Positives sind real.
- Texte von vor dem 30.11.2022 können kein ChatGPT sein.
- Der Katalog ist praxis-/journalismus-basiert, keine peer-reviewte deutsche Korpus-Studie. Befunde immer als Indiz lesen, nie als Urteil.

## Quellen

- de.wikipedia.org/wiki/Wikipedia:Anzeichen_für_KI-generierte_Inhalte
- t3n.de/news/ki-texte-erkennen-gedankenstrich-floskeln-struktur-1736947/
- contentconsultants.de/ki-texte-erkennen-warum-man-texte-besser-selbst-schreibt/
- the-decoder.de/reddit-community-sammelt-phrasen-und-signalwoerter-um-chatgpt-texte-zu-erkennen/
- arXiv 2406.07016 (excess vocabulary in ChatGPT writing) · arXiv 2412.11385 (why ChatGPT „delves")
- Für englische Texte: en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
