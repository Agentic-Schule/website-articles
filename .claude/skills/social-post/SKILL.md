---
name: social-post
description: "Erstellt für einen Tag der 30-Tage-Serie alle Posts auf Deutsch: LinkedIn, X, Bluesky, das Video-Skript samt Drehplan und die Captions für TikTok, Instagram und YouTube Shorts. Nutzen, wenn Johannes einen Artikel promoten will, z. B. „/social-post 2“, „/social-post malicious-ai-skills“ oder „social media für Tag 3“."
---

# /social-post

Promotion eines Artikels der agentic.schule-Serie. Maßstab ist **`docs/social-media.md`**; lies die Datei vollständig, bevor du irgendetwas entwirfst. Sie enthält Sprachregeln, Plattform-Regeln, Skript-Muster, Vorlagen, das Tag-1-Beispiel und die Faktenregel.

## Eingabe

Das Argument ist entweder eine **Tagesnummer** (`2`, `day 2`) oder ein **Slug** (`malicious-ai-skills`). Ohne Argument gilt der heutige Tag.

- „Tag N" zählt die veröffentlichten Folgen, Lücken im Kalender sind erlaubt. Welcher Artikel welcher Tag ist, entscheidet Johannes. Ist das aus der Anfrage nicht klar, frag nach.
- Liegt der Artikel noch auf einem offenen Branch und nicht auf `main`, sag das und frag, ob du trotzdem entwerfen sollst.

## Ablauf

1. **Artikel lesen:** `blog/<slug>-DE/README.md` komplett. Alle Posts sind deutsch und verlinken die deutsche Fassung.
2. **Den Kern und den Post-Typ finden:** Gibt es ein zeigbares Stück echtes Material (zwei Zeilen einer Datei, ein Befehl, eine Ausgabe), wird daraus die **Knobelaufgabe** („Siehst du …?"). Zeigt der Artikel ein eigenes, nachmachbares Setup, wird das Video ein **Setup-Video** nach „Skript-Aufbau (Setup-Video)" im Playbook (Wechsel Vollbild/Split, Aufruf mit Kommentar-Stichwort); die Text-Posts nehmen dann die offene Frage. Geht es um eine Erfahrung oder eine Meinung, wird es die **offene Frage** („Wo laufen eigentlich deine …?"). Nicht jeden Tag denselben Typ, und den Wortlaut variieren.
3. **Entwerfen**, gemäß `docs/social-media.md` (Tag 1 dort ist das Muster):
   - LinkedIn-, X- und Bluesky-Post nach der passenden Vorlage im Playbook (Knobelaufgabe oder offene Frage), kurz, mit Link, höchstens ein passendes Emoji. X höchstens 280 Zeichen (Link zählt 23; nachzählen).
   - Bei der Knobelaufgabe eine Bildvorlage für LinkedIn und X: welche Datei, welche Zeilen wörtlich, was durch `[...]` ersetzt wird; der entscheidende Teil unten. Johannes macht den Screenshot im Editor. Bei der offenen Frage reicht das Header-Bild oder ein Foto.
   - Video-Skript (etwa 25 Sekunden, Schluss: „Den ganzen Artikel findest du auf meiner Website: agentic.schule") und Drehplan für den Split-Screen als Tabelle: Sekunde, oben (Bildschirm), Mitte (Text), Ton. Unten ist durchgehend Johannes.
   - Beim Setup-Video stattdessen: Skript (45 bis 50 Sekunden) als Tabelle Satz für Satz mit Bild, Drehliste (Take und eigene Aufnahmen), gerenderte Bilder in 1080×1920 mit echten Ausgaben, Cover-Text, Aufruf „Folg mir und kommentiere ‚<Codewort>‘, dann schick ich ihn dir.“ (Link nirgends sichtbar) und DM-Texte in mehreren Varianten. Für das Codewort sofort und ohne Rückfrage den Kurzlink `agentic.schule/<codewort>` anlegen (Abschnitt „Der Aufruf auf den Kurzvideo-Plattformen" im Playbook).
   - Bilder für die obere Videohälfte nach `docs/social-media.md` („Bilder für die obere Hälfte"): oben 200 px frei, Quellen unter `docs/video-bilder/tag<N>/`, Rendern mit `tools/render-video-image.mjs`.
   - Nach dem Dreh: zuerst die Schnitt-Anweisung für Underlord, nach Johannes' OK die Layout-Anweisung (Vorlagen in `docs/descript-instructions.md`).
   - Bluesky: Text wie auf X, höchstens 300 Zeichen inklusive voller URL (nachzählen).
   - Captions für Instagram und TikTok, Titelvorschlag (gern zugespitzt, „(Day N/30)" erwünscht) und Beschreibung für YouTube Shorts.
   - Aufs Äußerste verdichten. Emojis nur wie im Playbook. Gefährliche Adressen im Text entschärfen (`[.]`).
4. **Faktencheck:** Jede Aussage muss in der deutschen Fassung des Artikels stehen. Zahlen, Namen und Zuspitzungen einzeln gegen den Artikeltext abgleichen. Zitate und Zeilennummern gegen die verlinkte Quelle prüfen, zeitabhängige Aussagen („bis heute") gegen den aktuellen Stand, etwa per `gh`. Was nicht gedeckt ist, fliegt raus oder wird entschärft.
5. **Stil prüfen:** Alle Texte folgen `CLAUDE.md` und dem globalen Skill `lektorat` (duzen, kurze Sätze, keine Gedankenstriche, keine „nicht X, sondern Y"-Antithese, echte Umlaute). Das Video-Skript nutzt Sätze, die Johannes spontan so sagen würde.
6. **Vorlegen:** Ein kopierfertiger Block pro Element (LinkedIn, X, Bluesky, Bildvorlage, Video-Skript mit Drehplan, Instagram, TikTok, YouTube Shorts), dazu der Link.

7. **Regeln nachziehen:** Nach der Freigabe die Korrekturen durchgehen, die nach einer allgemeinen Regel klangen, und sie Johannes als neue Playbook-Regeln vorschlagen. Nach Zustimmung in `docs/social-media.md` an der passenden Stelle eintragen und direkt auf `main` committen (Details dort unter „Feedback und neue Regeln").

## Grenzen

- **Artikel nicht ändern.** Fällt ein Fehler im Artikel auf, nenne ihn mit Datei und Zeile; behoben wird er in einer Artikel-Sitzung.
- **Nichts veröffentlichen.** Keine Posts, keine Uploads, keine Nachrichten nach außen. Johannes postet selbst.
