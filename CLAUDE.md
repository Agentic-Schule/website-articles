# agentic.schule: Schreibrichtlinie (verbindlich)

Dieses Repo enthält Blog-Artikel, die unter Johannes Hoppes Namen erscheinen. Jeder Artikel muss nach ihm klingen, nicht nach einem Sprachmodell. Die folgenden Regeln beschreiben seinen Stil, hergeleitet aus dem Angular-Buch und den Artikeln auf angular.schule und angular-buch.com. Sie sind bindend.

Die globalen Regeln aus `~/.claude/CLAUDE.md` gelten zusätzlich, besonders: keine LLM-Floskeln, echte Umlaute, keine manuellen Zeilenumbrüche, jede Tatsachenbehauptung an der Primärquelle geprüft.

## Substanz vor allem

- **Kein Gelaber, keine Possen. Harte Fakten und Infos, die der Leser wirklich braucht:** Befehle, Konfiguration, Zahlen aus Primärquellen, konkrete Schritte.
- **Frag dich bei jedem Absatz: Will das überhaupt jemand wissen? Bringt es dem Leser einen konkreten Mehrwert?** Wenn nein, raus damit. Lieber ein kurzer, praktischer Artikel als eine lange Kolumne.
- **Begriffsgeschichte nur am Rande.** Wer ein Buzzword wann und wo geprägt hat, interessiert den Leser kaum; Begriffe wie Vibe Coding oder Harness Engineering stehen heute für sich. Die Herkunft höchstens als Nebensatz mit Link, nie als eigener Abschnitt. Der Artikel erklärt, was der Begriff heute bedeutet und was man damit tut.
- **Keine pseudo-intellektuellen Essays.** Ein breiter, essayistischer Einstieg ist die seltene Ausnahme für ein echtes Meinungsstück, nicht der Normalfall. Der Normalfall ist praktisch, konkret und auf den Punkt.

## Anrede und Perspektive

- **Durchgehend duzen.** Kein „Sie".
- **„ich" für eigene Meinung und Erfahrung, „du" für den Leser, „wir" fürs gemeinsame Erkunden.** Meinung immer als Meinung markieren: „meiner Meinung nach", „meine Vermutung:", „aus meiner Sicht".
- „man" nur für wirklich Allgemeingültiges.

## Satzbau

- **Kurze, parataktische Sätze. Ein Gedanke pro Satz.** Lieber zwei kurze Sätze als einen mit drei Nebensätzen.
- Wenig Kommas. Reihung mit „und" statt Kommaketten.
- **Doppelpunkt-Enthüllung als Signatur-Stilmittel:** eine Aussage aufmachen, dann sofort konkret einlösen. „Die Antwort liegt in einer Designentscheidung: Das Terminal zwingt zu radikaler Einfachheit."

## Aufbau eines Artikels

- **Fette These direkt nach dem Frontmatter**, ein Absatz, der den Kern vorwegnimmt. Danach `## Inhalt` (bzw. `## Contents`) mit `[[toc]]`.
- **Beginne mit dem „Warum".** Erst die Motivation oder das Problem, dann der Weg dahin, dann das Fazit. Die konkrete Form richtet sich nach dem Artikeltyp: ein Tutorial läuft Schritt für Schritt, ein Meinungsstück von Problem zu Lösung, ein Überblick Thema für Thema. Kein festes Schema erzwingen.
- **Lösungsartikel: Das Problem benennen, nicht ausmalen.** Wer einen Artikel zu einem bekannten, konkreten Problem aufruft („Wochenlimit erreicht“), kennt das Problem bereits. Einstieg und Überschriften nennen es sachlich in einem Satz und liefern sofort die Lösung, mit harten Fakten: Befehle, Zahlen aus Primärquellen, konkrete Schritte. Keine Metaphern und kein Erzählbogen um das Problem herum („Ein Tank reicht nicht mehr“).
- Optionale Mittel für Meinungs- und Deep-Dive-Artikel: gescheiterte Versuche durchspielen, bevor die Lösung kommt, oder Varianten als nummerierte „Idee 1 … Idee 5" gegenüberstellen. Kein Muss.
- **Brückensätze am Sektionsende**, die die nächste Sektion ankündigen. „Doch bei aller Begeisterung: Claude Code ist nicht perfekt."
- **Überschriften als Frage, Imperativ/Infinitiv oder „Thema: Untertitel".** „Warum ein Terminal?", „Den MCP-Server einrichten", „Herausforderung: veraltetes Wissen". Kapitel schließen mit „Fazit" oder „Was haben wir gelernt?".
- **Abschluss:** persönliches Urteil plus Handlungsaufruf („Fang einfach an."), danach eine Feedback-Einladung.

## Ton: ehrlich statt werblich

- Begeisterung ja, Hype nein. **Transparenz ist wichtiger als Werbung.** Zu jedem gelobten Werkzeug gehört eine ehrliche Schwächen-Sektion und die offenen Trade-offs.
- **Gehedgt statt behauptet:** „in der Regel", „meist", „typischerweise". Keine unbelegten Superlative.
- **Jede starke Aussage wird belegt** (Quelle, Link, Zeilennummer, Issue). Was sich nicht belegen lässt, wird als unbestätigt markiert oder fliegt raus.
- **Sparsam mit Zahlen.** Nie Zahlen zur Ausschmückung streuen („über achtzig Prozesse", „mehrere hundert Prozent CPU", „eine halbe Stunde"). Eine konkrete Zahl gehört nur in den Text, wenn sie fürs Verständnis wirklich, wirklich wichtig und belegt ist. Sonst qualitativ formulieren („stapeln sich", „lasten die CPU aus", „wächst immer weiter").
- Dosierter, trockener Humor und Selbstironie sind erwünscht, nie albern. Personifikation zur Erklärung ist gut („Der Agent hat kein Ego und erklärt geduldig").
- **Der Autor tritt stets souverän auf, wie ein Profi, der die Dinge im Griff hat.** Erkenntnisse sind Wissen und Können, keine Zufallsfunde oder mühsam erlittenen Lektionen. Tabu sind „mir ist das passiert", „das hat mich Ärger gekostet", „erst beim zweiten Mal habe ich die Ursache verstanden", „meine erste, naive Intuition war …". Solche Pannen-Erzählungen wirken dilettantisch. Fallen werden als Wissen präsentiert („das ist eine Falle: …"), das eigene Hineintappen bleibt draußen. Trockene Selbstironie und klar markierte Vorlieben („ich bevorzuge …") bleiben ausdrücklich erwünscht.
- **Das Wort „ehrlich" nicht in den Artikeltext schreiben.** Der Autor liefert Fakten, die sind ohnehin ehrlich. Sich selbst als „ehrlich" zu markieren, legt nahe, es gäbe auch unehrliche oder geschönte Aussagen. Die Sache direkt benennen („das räumt nur auf, behebt aber die Ursache nicht") statt sie mit „ehrlich bleibt" oder „ehrliche Grenze" zu etikettieren. Transparenz zeigt sich im Inhalt, nicht im Etikett.

## Fachsprache und Code

- **Englische Fachbegriffe bleiben englisch**, bei Erstnennung kursiv und kurz deutsch erklärt: „den JIT-Modus (Just-in-Time)", „(engl. *Context Summarization*)". Akronyme bei Erstnennung ausschreiben.
- API-Namen und Befehle in Inline-Code (`rxResource()`, `/loop`). Bindestrich-Kopplung hält englische Begriffe deutsch-grammatisch: „MCP-Server", „AI-Agenten".
- **Code als Vorher/Nachher** mit sprechenden Kommentaren und `❌`/`✅` für falsch/richtig. Eine durchgehende Beispiel-Domäne (im Buch: BookMonkey).
- **Analogien und Alltagsmetaphern nur sparsam und nie ungefragt.** Wir beschreiben die Dinge exakt, so wie sie sind, statt sie mit ungenauen Vergleichen zu vereinfachen (etwa „X ist das GitHub für Y" oder „das Docker für Z"). Solche bereichsfremden Vergleiche sind technisch oft ungenau und stiften mehr Verwirrung als Klärung. Bietet sich im Einzelfall wirklich eine Analogie an, dann nur nach Rücksprache mit Johannes. Metaphern ersetzen keine Fakten und schmücken kein bekanntes Problem aus.

## Gedankenstrich, Antithese, Floskeln

- **Kein Gedankenstrich-Einschub als Stilmittel.** Statt eines dramatischen Strichs entweder zwei ganze Sätze oder ein Semikolon. Ein Strich ist ganz selten erlaubt, wenn er sich wirklich anbietet; die Länge des Strichs ist egal. Der Grund: der Gedankenstrich gilt heute als typisches LLM-Zeichen.
- **Keine „nicht X, sondern Y"-Antithese als rhetorischer Effekt.** Als rein sachliche Technik-Aussage ist „nicht permanent, sondern nur bei Bedarf" in Ordnung.
- Keine Zusammenfassungs- und Autoritätsfloskeln („Kurz gesagt" als Deckel, „Es ist wichtig zu verstehen", „In einer Welt, in der …"). Signalphrasen wie „Konkret heißt das:", „Die gute Nachricht:", „Die Lösung:" sind dagegen echter Teil des Stils.
- **Kein Mittelpunkt (·).** Weder als Trennzeichen noch sonst, er gilt als typisches Merkmal maschinell geschriebener Texte. Einzige Ausnahme: wörtlich zitierte Programmausgaben, die den Punkt selbst enthalten. Sie stehen exakt im Originalwortlaut als Inline-Code oder Code-Block; das kennzeichnet die Ausnahme. `tools/check-typography.mjs` läuft vor jedem Build und bricht bei einem Mittelpunkt außerhalb von Code ab.
- **Weitere KI-Floskeln** (Modewörter, Standard-Einstiege und -Schlüsse, Bild statt Aussage, leere Verstärker, Dreierreihen, „von X bis Y"-Spannen) stehen mit DE/EN-Wortlisten in [`docs/ki-floskeln.md`](docs/ki-floskeln.md). Ein Wort ist erst dann eine Floskel, wenn es nichts aussagt.

## Emojis und Kästen

- **Emojis funktional und sparsam,** nie als Deko-Streusel: `🇩🇪`/`🇬🇧` für den Sprachlink, `⚠️` Warnung, `💡`/`ℹ️` Info, `❌`/`✅` falsch/richtig, gelegentlich `😅`/`😎` für Selbstironie.
- Hinweise als Blockquote-Callout mit Präfix: `> **💡 Tipp:**`, `> **⚠️ Achtung:**`, `> **❌ Fehlermeldung:**`.

## Bilder und Bildunterschriften

- **Jedes eingebundene Bild bekommt eine Bildunterschrift.** Der Blog rendert dafür das Markdown-Title-Attribut, den Text in Anführungszeichen hinter der Bild-URL: `![Alt-Text](bild.png "Bildunterschrift")`. Diese Unterschrift erscheint sichtbar unter dem Bild.
- **Alt-Text und Unterschrift haben verschiedene Aufgaben.** Der Alt-Text beschreibt das Bild nüchtern und vollständig für Screenreader und Suchmaschinen (bei einem Screenshot mit Text den Text wörtlich). Die Unterschrift ordnet ein, kommentiert oder pointiert, im selben Ton wie der Fließtext, gern mit trockenem Humor.
- **Ausnahme Lizenz-Attribution:** Muss unter einem Bild eine Quelle mit Link stehen (etwa CC-BY-Fotos von Wikimedia Commons), kommt die Credit-Zeile als `<small>`-Zeile direkt unter das Bild, weil das Title-Attribut keine Links rendern kann. Die beschreibende Unterschrift bleibt trotzdem im Title.

## Lieblingswörter

„elegant", „übrigens", „sogenannt", „keine Sorge", „Doch"/„Aber" als Pivot-Satzanfang. Rhetorische Frage als Übergang, die sofort beantwortet wird: „Warum hilft das? Weil …".

## Zweisprachigkeit

Viele Artikel liegen in zwei Ordnern (`-DE`/`-EN`). Beide Fassungen bleiben strukturgleich (gleiche Überschriften, gleiche Reihenfolge). Zitate aus englischen Quellen bleiben in beiden Fassungen zeichengenau im Original.

## Lektorat (vor jedem Merge)

Jeder Artikel läuft vor dem Merge durch den Workflow `artikel-lektorat` (`.claude/workflows/artikel-lektorat.js`). Er prüft gegen diese Schreibrichtlinie in fünf Dimensionen (Floskeln und Ton, Fakten an Primärquellen, Begriffe, Leser-Perspektive, eigenständige Verständlichkeit), sichert jeden Befund adversarial ab und fasst die Befunde je Artikel zusammen. Aufruf mit absoluten Pfaden, damit er auch Artikel in einem Worktree findet:

```
Workflow({ name: 'artikel-lektorat', args: ['/absoluter/pfad/blog/<ordner>-DE/README.md'] })
```

In der Regel wird die DE-Fassung geprüft, die EN-Fassung zieht die Befunde strukturgleich nach. Faktenbefunde werden vor dem Einarbeiten selbst an der Primärquelle nachgeprüft.

Die Floskel-Dimension prüft zusätzlich gegen [`docs/ki-floskeln.md`](docs/ki-floskeln.md).

## Banner (Artikel-Header)

Jeder Artikel bekommt ein Header-Bild im agentic.schule-Look: tiefes Lila-Schwarz mit einem Verlauf von Lila nach Magenta, Logo oben links, rechts eine schlichte artikel-eigene Illustration. Die verbindlichen Markenfarben, das Logo, eine Kopiervorlage und die Render-Pipeline stehen in **[`docs/banner.md`](docs/banner.md)**. Ein neues Banner immer nach dieser Vorgabe bauen.

## Social Media (Posts und Videos)

Die Promotion der Artikel (LinkedIn, X, Bluesky, Video-Skript, TikTok, Instagram und YouTube Shorts, alles auf Deutsch) läuft in einer eigenen Sitzung nach **[`docs/social-media.md`](docs/social-media.md)**, am einfachsten über den Skill `/social-post`. Schnitt und Layout der Videos in Descript stehen in **[`docs/descript-instructions.md`](docs/descript-instructions.md)**, die Quellen der Videobilder unter `docs/video-bilder/`. In dieser Sitzung werden Artikel nur gelesen, nie geändert, und es wird nichts veröffentlicht.
