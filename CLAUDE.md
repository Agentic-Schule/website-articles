# agentic.schule: Schreibrichtlinie (verbindlich)

Dieses Repo enthält Blog-Artikel, die unter Johannes Hoppes Namen erscheinen. Jeder Artikel muss nach ihm klingen. Sein Stil ist hergeleitet aus dem Angular-Buch und den Artikeln auf angular.schule und angular-buch.com.

**Die allgemeinen Schreibregeln (Substanz, Ton, harte Regeln, Floskel-Wortlisten) stehen im globalen Skill `lektorat`** (`~/.claude/skills/lektorat/SKILL.md` und `floskeln.md`). Vor dem Schreiben oder Ändern eines Artikels beide Dateien lesen. Hier steht, was für die Artikel zusätzlich gilt. Bei Widersprüchen gilt diese Datei.

## Anrede und Perspektive

- **Durchgehend duzen.** Kein „Sie".
- **„ich" für eigene Meinung und Erfahrung, „du" für den Leser, „wir" fürs gemeinsame Erkunden.**

## Aufbau eines Artikels

- **Fette These direkt nach dem Frontmatter**, ein Absatz, der den Kern vorwegnimmt. Danach `## Inhalt` (bzw. `## Contents`) mit `[[toc]]`.
- **Die Form richtet sich nach dem Artikeltyp:** ein Tutorial läuft Schritt für Schritt, ein Meinungsstück von Problem zu Lösung, ein Überblick Thema für Thema. Kein festes Schema erzwingen. Der Normalfall ist praktisch und konkret, ein essayistischer Einstieg die seltene Ausnahme für ein echtes Meinungsstück.
- **Lösungsartikel: Das Problem benennen, nicht ausmalen.** Wer einen Artikel zu einem bekannten, konkreten Problem aufruft („Wochenlimit erreicht“), kennt das Problem bereits. Einstieg und Überschriften nennen es sachlich in einem Satz und liefern sofort die Lösung, mit harten Fakten: Befehle, Zahlen aus Primärquellen, konkrete Schritte. Keine Metaphern und kein Erzählbogen um das Problem herum („Ein Tank reicht nicht mehr“).
- Optionale Mittel für Meinungs- und Deep-Dive-Artikel: gescheiterte Versuche durchspielen, bevor die Lösung kommt, oder Varianten als nummerierte „Idee 1 … Idee 5" gegenüberstellen. Kein Muss.
- **Brückensätze am Sektionsende**, die die nächste Sektion ankündigen. „Doch bei aller Begeisterung: Claude Code ist nicht perfekt."
- **Überschriften als Frage, Imperativ/Infinitiv oder „Thema: Untertitel".** „Warum ein Terminal?", „Den MCP-Server einrichten", „Herausforderung: veraltetes Wissen". Kapitel schließen mit „Fazit" oder „Was haben wir gelernt?".
- **Abschluss:** persönliches Urteil plus Handlungsaufruf („Fang einfach an."), danach eine Feedback-Einladung.

## Belege und Schwächen

- **Jede starke Aussage bekommt ihre Quelle im Text** (Link, Zeilennummer, Issue). Was sich nicht belegen lässt, wird als unbestätigt markiert oder fliegt raus.
- **Zu jedem gelobten Werkzeug gehört eine eigene Schwächen-Sektion** mit den offenen Trade-offs.

## Fachsprache und Code

- **Fachbegriffe bei Erstnennung** kursiv und kurz deutsch erklärt: „den JIT-Modus (Just-in-Time)", „(engl. *Context Summarization*)".
- **Geläufige Abkürzungen bleiben ohne Erklärung:** LLM, GPU, VM, CI, MCP.
- API-Namen und Befehle in Inline-Code (`rxResource()`, `/loop`).
- **Code als Vorher/Nachher** mit sprechenden Kommentaren und `❌`/`✅` für falsch/richtig. Eine durchgehende Beispiel-Domäne (im Buch: BookMonkey).
- **Analogien und Alltagsmetaphern nur sparsam und nie ungefragt.** Wir beschreiben die Dinge exakt, so wie sie sind, statt sie mit ungenauen Vergleichen zu vereinfachen (etwa „X ist das GitHub für Y" oder „das Docker für Z"). Solche bereichsfremden Vergleiche sind technisch oft ungenau und stiften mehr Verwirrung als Klärung. Bietet sich im Einzelfall wirklich eine Analogie an, dann nur nach Rücksprache mit Johannes. Metaphern ersetzen keine Fakten und schmücken kein bekanntes Problem aus.

## Zeichen

- **Kein Gedankenstrich-Einschub als Stilmittel.** Statt eines dramatischen Strichs entweder zwei ganze Sätze oder ein Semikolon. Ein Strich ist ganz selten erlaubt, wenn er sich wirklich anbietet; die Länge des Strichs ist egal. Der Grund: der Gedankenstrich gilt heute als typisches LLM-Zeichen.
- **Der `bio`-Block im Frontmatter** bleibt, wie er ist, samt Strich.
- **Kein Mittelpunkt (·).** Einzige Ausnahme: wörtlich zitierte Programmausgaben, die den Punkt selbst enthalten. Sie stehen exakt im Originalwortlaut als Inline-Code oder Code-Block; das kennzeichnet die Ausnahme. `tools/check-typography.mjs` läuft vor jedem Build und bricht bei einem Mittelpunkt außerhalb von Code ab.

## Emojis und Kästen

- **Emojis in Artikeln:** `🇩🇪`/`🇬🇧` für den Sprachlink, `⚠️` Warnung, `💡`/`ℹ️` Info, `❌`/`✅` falsch/richtig, gelegentlich `😅`/`😎` für Selbstironie.
- Hinweise als Blockquote-Callout mit Präfix: `> **💡 Tipp:**`, `> **⚠️ Achtung:**`, `> **❌ Fehlermeldung:**`.

## Bilder und Bildunterschriften

- **Jedes eingebundene Bild bekommt eine Bildunterschrift.** Der Blog rendert dafür das Markdown-Title-Attribut, den Text in Anführungszeichen hinter der Bild-URL: `![Alt-Text](bild.png "Bildunterschrift")`. Diese Unterschrift erscheint sichtbar unter dem Bild.
- **Alt-Text und Unterschrift haben verschiedene Aufgaben.** Der Alt-Text beschreibt das Bild nüchtern und vollständig für Screenreader und Suchmaschinen (bei einem Screenshot mit Text den Text wörtlich). Die Unterschrift ordnet ein, kommentiert oder pointiert, im selben Ton wie der Fließtext, gern mit trockenem Humor.
- **In der Bildunterschrift nur typografische Anführungszeichen** („…“, EN “…”). Ein gerades `"` beendet das Title-Attribut vorzeitig, und GitHub zeigt das Bild nicht an.
- **Ausnahme Lizenz-Attribution:** Muss unter einem Bild eine Quelle mit Link stehen (etwa CC-BY-Fotos von Wikimedia Commons), kommt die Credit-Zeile als `<small>`-Zeile direkt unter das Bild, weil das Title-Attribut keine Links rendern kann. Die beschreibende Unterschrift bleibt trotzdem im Title.

## Serien

Teile einer Serie dürfen aufeinander verweisen. Jeder Teil bleibt trotzdem allein verständlich: Namen, Begriffe und Voraussetzungen aus anderen Teilen kurz erklären.

## Zweisprachigkeit

Viele Artikel liegen in zwei Ordnern (`-DE`/`-EN`). Beide Fassungen bleiben strukturgleich (gleiche Überschriften, gleiche Reihenfolge). Zitate aus englischen Quellen bleiben in beiden Fassungen zeichengenau im Original.

## Lektorat (vor jedem Merge)

Jeder Artikel wird vor dem Merge gegen diese Schreibrichtlinie und die gemeinsamen Regeln geprüft. Dafür gibt es global einen Skill und einen Workflow, je nach Umfang:

- **Skill `lektorat`** ist der Normalfall. Er darf jederzeit ohne Rückfrage laufen.
- **Workflow `lektorat-workflow`** ist für große Aufträge mit viel Text oder vielen Tatsachen. Er startet viele Agenten und kostet entsprechend, deshalb **vor jedem Start Johannes fragen**. Sagt er nein, reicht der Skill. Aufruf: `Workflow({ name: 'lektorat-workflow', args: ['/absoluter/pfad/blog/<ordner>-DE/README.md'] })`. Für einen neuen Artikel ist er wegen des Faktenchecks meist die richtige Wahl, also aktiv vorschlagen.

In der Regel wird die DE-Fassung geprüft, die EN-Fassung zieht die Befunde strukturgleich nach. Faktenbefunde werden vor dem Einarbeiten selbst an der Primärquelle nachgeprüft.

## Banner (Artikel-Header)

Jeder Artikel bekommt ein Header-Bild im agentic.schule-Look: tiefes Lila-Schwarz mit einem Verlauf von Lila nach Magenta, Logo oben links, rechts eine schlichte artikel-eigene Illustration. Die verbindlichen Markenfarben, das Logo, eine Kopiervorlage und die Render-Pipeline stehen in **[`docs/banner.md`](docs/banner.md)**. Ein neues Banner immer nach dieser Vorgabe bauen.

## Social Media (Posts und Videos)

Die Promotion der Artikel (LinkedIn, X, Bluesky, Video-Skript, TikTok, Instagram und YouTube Shorts, alles auf Deutsch) läuft in einer eigenen Sitzung nach **[`docs/social-media.md`](docs/social-media.md)**, am einfachsten über den Skill `/social-post`. Schnitt und Layout der Videos in Descript stehen in **[`docs/descript-instructions.md`](docs/descript-instructions.md)**, die Quellen der Videobilder unter `docs/video-bilder/`. In dieser Sitzung werden Artikel nur gelesen, nie geändert, und es wird nichts veröffentlicht.
