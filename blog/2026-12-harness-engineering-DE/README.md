---
title: 'Harness Engineering: Selbst bauen oder fertig nehmen?'
author: Johannes Hoppe
mail: johannes.hoppe@haushoppe-its.de
bio: '<a href="https://agentic.schule"><img src="/img/logo-agentic-schule.png" alt="agentic.schule Logo" style="float: right; margin-left: 30px; margin-top: -10px; margin-right: 30px; max-width: 220px;"></a>Johannes Hoppe ist Trainer und Berater für moderne Web-Entwicklung. In den Workshops von <a href="https://angular.schule" style="text-decoration: underline;"><b>angular.schule</b></a> und <a href="https://agentic.schule" style="text-decoration: underline;"><b>agentic.schule</b></a> geht es praxisnah um Angular – und zunehmend um agentische Entwicklung mit KI-Agenten wie Claude Code.'
bioHeading: Über den Autor
published: 2026-12-08
keywords:
  - Harness Engineering
  - Agent Harness
  - AI-Agent
  - Vercel AI SDK
  - pi
  - OpenCode
  - Lokale Modelle
  - Prompt Injection
language: de
header: header.jpg
---

**Ein Harness ist alles an einem AI-Agenten außer dem Modell: die Werkzeuge, die Schleife, das Gedächtnis und die Regeln, was der Agent darf. Harness Engineering heißt, sich so ein Gerüst zu bauen oder ein bestehendes anzupassen. Die Schleife ist in wenigen Zeilen geschrieben. Die Arbeit steckt in Freigaben, in Rechten und im Umgang mit fremdem Text. Und in den Voreinstellungen fertiger Bausteine, denn einige schicken Daten an ihren Hersteller, bis du es abschaltest. Dieser Artikel zeigt, was ein Harness leistet, welche fertigen Harnesses und Bibliotheken es heute gibt und wie ich mich für ein eigenes Projekt entschieden habe.**

Nach [Prompt und Context](https://agentic.schule/blog/2026-10-prompt-context-engineering), [Loop](https://agentic.schule/blog/2026-10-loop-engineering) und [Graph Engineering](https://agentic.schule/blog/2026-10-graph-engineering) geht es jetzt um die Software, in der all das läuft. Der Artikel ist für sich lesbar.

## Inhalt

[[toc]]

## Was ist ein Harness?

Ein Sprachmodell kann nur eines: Text vorhersagen. Es liest keine Datei, führt keinen Befehl aus und ruft keine API auf. Alles, was ein Agent darüber hinaus tut, erledigt die Software drumherum. Diese Software ist der Harness. Birgitta Böckeler fasst es auf martinfowler.com [so zusammen](https://www.martinfowler.com/articles/exploring-gen-ai/harness-engineering.html):

> The term harness has emerged as a shorthand to mean everything in an AI agent except the model itself

> **💡 Merke:** Agent = Modell + Harness. Das Modell entscheidet, welches Werkzeug es aufruft; der Harness führt es aus.

Ein Harness liefert dem Modell vier Dinge:

1. **Werkzeuge** (engl. *Tools*): beschriebene Funktionen, die das Modell aufrufen darf, vom Dateilesen bis zur Datenbankabfrage.
2. **Die Schleife**, die das Modell immer wieder aufruft, bis die Aufgabe erledigt ist.
3. **Kontext-Management**: Was bleibt im begrenzten Kontextfenster, was wird zusammengefasst, was liegt auf der Platte?
4. **Rechte und Sicherungen**: Welche Werkzeuge sind erlaubt, und wann muss ein Mensch bestätigen?

Claude Code ist ein Harness, OpenCode ist einer, und jeder selbst geschriebene Agent hat einen. Den Begriff Harness Engineering verwendet übrigens Mitchell Hashimoto [Anfang 2026 in einem Blogpost](https://mitchellh.com/writing/my-ai-adoption-journey). Heute steht er für sich: Du baust dir ein Gerüst um ein Modell oder passt ein vorhandenes an. Bevor wir uns ansehen, wie so ein Gerüst aufgebaut ist, lohnt ein Blick auf die Zahlen, die dazu kursieren.

## Was ist an den viralen Zahlen dran?

In den sozialen Medien kursieren zu Harnesses einige Zahlen. Drei davon schauen wir uns an. Alle drei haben einen wahren Kern, und alle drei sind verkürzt.

- **„Claude Code ist zu 98 % keine KI."** Die Zahl stammt aus einem Paper von MBZUAI und UCL, [„Dive into Claude Code"](https://arxiv.org/abs/2604.14228). Die Autoren haben sie allerdings nicht selbst gemessen, sie zitieren eine Schätzung aus der Community: „Community analysis of the extracted source estimates that only about 1.6% of Claude Code's codebase constitutes AI decision logic". Wahr ist: Der Harness ist der weitaus größere Teil des Codes. Verkürzt ist die Pointe. Jede Entscheidung in der Schleife trifft das Modell.
- **„NVIDIAs Harness plus Opus 5 schafft 100 % bei ARC-AGI-3, Opus 5 allein nur 30 %."** NVIDIA meldet das [selbst](https://developer.nvidia.com/blog/nvidia-avo-reaches-100-on-arc-agi-3-demonstrating-a-frontier-level-general-purpose-architecture-for-long-horizon-autonomous-agents/): „AVO achieved a 100.00 RHAE score across all 25 environments in the ARC-AGI-3 public set". Im selben Beitrag steht aber auch, dass das „not results on the semi-private or fully private competition sets" sind. Die rund 30 % für Opus 5 auf der [offiziellen Rangliste](https://arcprize.org/leaderboard) stammen aus einem anderen Aufbau, auch das schreibt NVIDIA dazu. Ein selbst gemeldetes Ergebnis auf dem öffentlichen Testset ist etwas anderes als ein bestätigter Wettbewerbswert.
- **„DeepSeek hat einen komplett modularen Open-Source-Harness veröffentlicht."** Den gibt es: [`deepseek-ai/deepseek-harness`](https://github.com/deepseek-ai/deepseek-harness), MIT-Lizenz, Beschreibung „Everything is a Plugin". Die README warnt allerdings selbst vor „COMPATIBILITY-BREAKING CHANGES". Es ist eine Vorschau für Entwickler, kein fertiges Produkt.

Lies bei solchen Zahlen die Primärquelle, die Einschränkungen stehen meist dort. Was ein Harness wirklich tut, zeigt ein Blick auf seinen Kern.

## Der Kern: eine Schleife mit Werkzeugen

Wie handelt ein Modell, das selbst nichts tun kann? Über einen festen Ablauf, den sogenannten *Agent-Loop*. Er ist erstaunlich kurz:

![Ablaufdiagramm des Agent-Loops: Vom Kasten „Modell aufrufen (Kontext + Werkzeuge)" führt ein Pfeil zur Raute „Werkzeug-Aufruf?". Von dort geht „ja" zum Kasten „Werkzeug ausführen (dein Code führt es aus)", dessen Ergebnis über eine gestrichelte Schleife zurück zu „Modell aufrufen" läuft. Der Zweig „nein" führt zum dunklen Kasten „fertig: Antwort (Text ohne Werkzeug-Aufruf)".](agent-loop.svg "Der ganze Agent-Loop. Die Schleife ist Code, die Entscheidung an der Raute trifft das Modell.")

Der Harness ruft das Modell mit dem bisherigen Gespräch und der Liste der Werkzeuge auf. Das Modell antwortet entweder mit einem Werkzeug-Aufruf oder mit fertigem Text. Bei einem Aufruf führt dein Code das Werkzeug aus und hängt das Ergebnis ans Gespräch. Dann geht es von vorne los. Kommt Text ohne Aufruf, ist die Aufgabe erledigt.

Als durchgehendes Beispiel dient in diesem Artikel ein Agent, der Belege in einer Buchhaltungssoftware einer Kategorie zuordnet. Ein Werkzeug ist eine Beschreibung mit Namen und JSON-Schema für die Eingaben. In der [Messages-API von Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) sieht das so aus:

```json
{
  "name": "read_voucher",
  "description": "Liest einen Beleg mit Betrag, Datum und Rechnungssteller.",
  "input_schema": {
    "type": "object",
    "properties": { "id": { "type": "string" } },
    "required": ["id"]
  }
}
```

Will das Modell das Werkzeug benutzen, antwortet es mit `stop_reason: "tool_use"` und einem Block mit Namen und Argumenten. Dein Code liest den Beleg und schickt das Ergebnis im nächsten Request als `tool_result` zurück, verknüpft über `tool_use_id`. Bei [OpenAI](https://developers.openai.com/api/docs/guides/function-calling) heißen die Blöcke `function_call` und `function_call_output`, die Mechanik ist dieselbe.

Die Schleife selbst ist kurz. Welches Werkzeug mit welchen Argumenten, und wann Schluss ist: das wählt jedes Mal das Modell. Aufwendig wird es an anderer Stelle.

## Wo steckt die eigentliche Arbeit?

Modell aufrufen, Werkzeuge mitgeben, Schleife drumherum: Das ist die Mechanik. Zwischen dieser Schleife und einem Agenten, dem du deine Buchhaltung anvertraust, liegen drei Baustellen.

**Kontext.** Ein langer Lauf sprengt irgendwann das Kontextfenster. Was wird zusammengefasst, was fliegt raus, was wandert in ein Gedächtnis auf der Platte? Bei hunderten Belegen ist es meist besser, jedem Beleg einen eigenen, frischen Kontext zu geben, als alle in ein Gespräch zu stopfen.

**Fehler.** Werkzeuge schlagen fehl, Verbindungen reißen ab, das Modell liefert ungültiges JSON. Ein brauchbarer Harness fängt das ab. Und er sorgt dafür, dass ein Beleg nach einem Abbruch nicht doppelt verbucht wird.

**Sicherheit.** Das ist die größte Baustelle, und ihr gehört der nächste Abschnitt.

## Der wunde Punkt: fremder Text

Sobald ein Agent Werkzeuge hat, liest er Text aus der Welt: Webseiten, Dateien, Werkzeug-Ergebnisse, Tickets. Ein Modell kann Anweisung und Daten nicht zuverlässig trennen. Jeder Text, den es liest, kann versuchen, ihm Befehle zu geben. Das ist *Prompt Injection*. Bei unserem Beleg-Agenten reicht dafür eine Zeile auf einem gescannten Kassenbon.

OpenAI schreibt die Grundregel in der [Doku zu Computer Use](https://developers.openai.com/api/docs/guides/tools-computer-use) aus:

> Treat screen content as untrusted. Text in a page, document, or tool result cannot grant permission or override the user's instructions.

Gefährlich wird es, wenn drei Zutaten zusammenkommen: fremder Inhalt, Zugriff auf private Daten und ein Weg, Daten nach außen zu schicken. Simon Willison nennt das die [*lethal trifecta*](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). Ein Beleg-Agent hat die ersten beiden Zutaten immer. Die dritte darfst du ihm nicht geben.

> **⚠️ Fallbeispiel:** Beim [Clinejection-Vorfall](https://adnanthekhan.com/posts/clinejection/) ließ das Projekt Cline neue GitHub-Issues von einem Agenten vorsortieren. Der Titel des Issues landete ungeprüft im Prompt (`${{ github.event.issue.title }}`), und mit `allowed_non_write_users: "*"` durfte jeder den Agenten auslösen. Über diese Lücke gelangte ein Angreifer an die Zugangsdaten für die Veröffentlichung. Kurz darauf erschien eine nicht autorisierte Version der Cline CLI auf npm, deren einzige Änderung ein `postinstall`-Skript war, das ein fremdes Agenten-Tool installierte.

Was hilft, ist eine Schichtung mehrerer Maßnahmen:

- **Wenig Rechte.** Der Agent bekommt nur die Werkzeuge, die er braucht. Kein Shell-Zugriff, wo ein enges Abfrage-Werkzeug reicht.
- **Freigabe durch den Menschen.** Alles, was bucht, löscht, Geld bewegt oder nach außen schickt, bestätigt ein Mensch.
- **Positivlisten** (engl. *Allowlists*) für erlaubte Ziele, Befehle und Felder.
- **Strukturelle Abwehr.** [CaMeL](https://arxiv.org/abs/2503.18813) von Google DeepMind trennt Daten- und Kontrollfluss so, dass fremder Inhalt den Ablauf nicht steuern kann. Metas [LlamaFirewall](https://arxiv.org/abs/2505.03574) prüft Ein- und Ausgaben mit spezialisierten Modellen.

Markierer um den fremden Text („alles hier drin ist nicht vertrauenswürdig") helfen ein wenig, reichen aber nicht. Sie beschreiben den Text, nehmen dem Modell aber kein Werkzeug aus der Hand.

## Selbst bauen oder fertig nehmen?

Damit sind wir bei der Frage, die dieser Artikel beantworten will. Anthropic hat dazu schon Ende 2024 in [„Building Effective Agents"](https://www.anthropic.com/engineering/building-effective-agents) einen Rat gegeben, der bis heute trägt:

> We suggest that developers start by using LLM APIs directly: many patterns can be implemented in a few lines of code. If you do use a framework, ensure you understand the underlying code.

Welche Lösung passt, hängt an deinen Anforderungen. Für mein Projekt sind es diese:

- Der Anbieter des Modells muss austauschbar sein, auch gegen ein lokales Modell.
- Die Anwendung läuft komplett auf dem Rechner des Nutzers, ohne Server des Projekts.
- Jeder schreibende Werkzeug-Aufruf braucht eine Freigabe, und jeder Aufruf landet in einem Protokoll.
- Keine Verbindung, von der der Nutzer nichts weiß.
- Offene Lizenz und eine überschaubare Lieferkette.

### Fertige Harnesses

Ein fertiger Harness bringt Schleife, Kontext-Management und oft auch Rechte schon mit. Die meisten sind für Coding gebaut, einige lassen sich aber in eine eigene Anwendung einbetten:

| Harness | Lizenz | Was für dich zählt |
|---|---|---|
| [OpenCode](https://github.com/anomalyco/opencode) | MIT | Lässt sich einbetten, laut [Doku](https://opencode.ai/docs/build/sdk) „with no HTTP listener". Bringt Regeln mit `allow`, `deny` und `ask` mit, auch pro MCP-Werkzeug. Die mitgelieferte [Grundregel](https://opencode.ai/docs/permissions) erlaubt allerdings alles außer dem Lesen von `.env`-Dateien. Dafür schwer und auf Coding zugeschnitten. |
| [pi](https://github.com/earendil-works/pi) | MIT | Schlanke TypeScript-Bausteine für viele Anbieter, auch Ollama und LM Studio. Alle Abhängigkeiten sind auf exakte Versionen festgelegt. Aber: „Pi does not include a built-in permission system". Freigaben baust du selbst über den Hook `beforeToolCall`. |
| [Goose](https://github.com/aaif-goose/goose) | Apache-2.0 | Viele Anbieter, auch lokale Modelle, Rechte pro Werkzeug. Läuft als eigenes Rust-Programm neben deiner Anwendung. Standard ist laut [Doku](https://github.com/aaif-goose/goose/blob/main/documentation/docs/guides/managing-tools/goose-permissions.md) der „Autonomous Mode", der nicht nachfragt. |
| [Codex CLI](https://github.com/openai/codex) | Apache-2.0 | Spricht nur noch OpenAIs Responses-API, `wire_api = "chat"` ist laut [Quellcode](https://github.com/openai/codex/blob/main/codex-rs/model-provider-info/src/lib.rs) „no longer supported". Andere Anbieter gehen also nur, wenn sie diese API anbieten. |
| Claude Agent SDK | proprietär | „© Anthropic PBC. All rights reserved" ([Lizenz](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/LICENSE.md)) und nur für Claude. |

### Bibliotheken für den eigenen Harness

Eine Ebene tiefer baust du die Schleife selbst, aber auf einer Bibliothek, die die Anbieter vereinheitlicht:

| Bibliothek | Lizenz | Was für dich zählt |
|---|---|---|
| [Vercel AI SDK](https://github.com/vercel/ai) | Apache-2.0 | Schlanker Kern, Freigaben pro Werkzeug über `toolApproval`, MCP-Client. Lokale Server über `@ai-sdk/openai-compatible`. |
| [LangGraph.js](https://github.com/langchain-ai/langgraphjs) | MIT | Unterbrechen und Fortsetzen mit dauerhaftem Zustand, etwa über [`checkpoint-sqlite`](https://github.com/langchain-ai/langgraphjs/tree/main/libs/checkpoint-sqlite). Dafür der schwerere LangChain-Unterbau. |
| [Mastra](https://github.com/mastra-ai/mastra) | Apache-2.0 plus Enterprise-Lizenz | Großer Funktionsumfang mit Workflows, Gedächtnis und *Evals* (automatisierten Qualitätstests). Code in `ee/`-Verzeichnissen ist laut Lizenz „not open source" und liegt teils im Kern. |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | MIT | Für .NET und Python, laut README für Teams, die „provider flexibility" brauchen, mit Workflows und *Checkpointing* (Zwischenstände speichern und später fortsetzen). Das Gegenstück, wenn du in C# baust. |

Drei dieser Bausteine setze ich selbst schon ein. In [learnly.school](https://learnly.school), einer Plattform für Lehrkräfte, nutze ich das Vercel AI SDK für kleine, klar umrissene Aufgaben: `generateText`, auch mit strukturierter Ausgabe nach einem Schema, mit einem Anbieter nach Wahl, auch ein lokales Ollama über `@ai-sdk/openai-compatible`. Für so etwas Kleines braucht es kein weiteres Gerüst. In meiner öffentlichen Demo [Agentic Analytics with Angular](https://github.com/angular-schule/demo-agentic-analytics) läuft derselbe Agent zweimal: mit Mastra in TypeScript und mit dem Microsoft Agent Framework in C#. Die Telemetrie von Mastra ist dort abgeschaltet, mit genau dem Schalter aus der nächsten Tabelle.

### Die Voreinstellungen prüfen

Für mich die wichtigste Erkenntnis aus diesem Vergleich steht in keiner Feature-Liste. Mehrere Bausteine schicken standardmäßig Daten an ihren Hersteller oder leiten Anfragen um. Für eine Anwendung mit sensiblen Daten ist jede dieser Voreinstellungen ein Ausschlusskriterium, solange sie nicht abgeschaltet ist:

| Baustein | Voreinstellung | Abschalten |
|---|---|---|
| Vercel AI SDK | Ein Modellname als Text läuft über Vercels Gateway: „By default, the AI SDK uses the Vercel AI Gateway" ([README](https://github.com/vercel/ai)) | Anbieter immer als Instanz übergeben (siehe Code unten) |
| Mastra | Telemetrie an PostHog ist an, solange `MASTRA_TELEMETRY_DISABLED` nicht gesetzt ist ([Quellcode](https://github.com/mastra-ai/mastra/blob/main/packages/core/src/telemetry/posthog.ts)) | `MASTRA_TELEMETRY_DISABLED=1` |
| OpenAI Agents SDK, OpenAIs eigene Bibliothek für Agenten | „Tracing is enabled by default in server runtimes": Ein Mitschnitt der Läufe geht an OpenAI ([Doku](https://github.com/openai/openai-agents-js/blob/main/docs/src/content/docs/guides/tracing.mdx)) | `OPENAI_AGENTS_DISABLE_TRACING=1` |
| Ollama | Die lokale API kann auch Cloud-Modelle ausführen: „Run cloud models from the Ollama app, CLI, local API, or official libraries" ([Doku](https://docs.ollama.com/cloud)) | `OLLAMA_NO_CLOUD=1` ([FAQ](https://docs.ollama.com/faq)) |
| pi | Die CLI lädt zur Laufzeit neue Modell-Kataloge von pi.dev nach ([README](https://github.com/earendil-works/pi)) | Die Bibliothek kennt einen Offline-Betrieb (`allowNetwork`); vor dem Einsatz prüfen |

> **⚠️ Achtung:** „Lokal" heißt bei Ollama nicht automatisch lokal. Wer seinen Nutzern Lokalität verspricht, schaltet die Cloud-Funktionen ab und beobachtet die ausgehenden Verbindungen.

### Und das Modell?

Für den lokalen Betrieb brauchst du eine Laufzeitumgebung mit OpenAI-kompatibler Schnittstelle. Drei sind verbreitet:

- **llama.cpp** mit `llama-server`, MIT-Lizenz, vorgebaut für Windows, macOS und Linux. Werkzeug-Aufrufe brauchen die Jinja-Vorlage des Modells, die ist [laut README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) von Haus aus an (`--jinja`). Bilder laufen über einen Projektor mit `--mmproj`. Lässt sich mit der eigenen Anwendung ausliefern.
- **Ollama**, MIT-Lizenz, in der Regel eine eigene Installation des Nutzers.
- **LM Studio**, bequem, aber proprietär. Die [Nutzungsbedingungen](https://lmstudio.ai/app-terms) verbieten, es zu „sublicense, distribute, sell". Deine Anwendung darf also ein vorhandenes LM Studio ansprechen, es aber nicht mitliefern.

Bei den offenen Modellen beschreibt Google seine Gemma-4-Familie als „multimodal, handling text and image input" mit „Native support for structured tool use" ([Modellkarte](https://huggingface.co/google/gemma-4-26B-A4B-it)). Das sind Herstellerangaben. Wie gut ein Modell deine Belege liest, zeigen nur eigene Tests mit deinen Daten.

## Mein Weg: ein dünner eigener Harness

Für [lex-harness](https://github.com/JohannesHoppe/lex-harness), ein quelloffenes Werkzeug für die Belege in Lexware Office, habe ich mich für einen dünnen eigenen Harness entschieden. Die fertigen Harnesses sind für Coding gebaut, und genau die Teile, auf die es mir ankommt, müsste ich ohnehin selbst bauen oder umbauen: Freigaben, Rechte und das Protokoll. Also schreibe ich die Schleife selbst, auf einer Bibliothek, die die Anbieter vereinheitlicht. Mit dem Vercel AI SDK sieht das so aus:

```ts
import { ToolLoopAgent, tool } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { createOpenAICompatible } from '@ai-sdk/openai-compatible';
import { z } from 'zod';

// ❌ Ein Modellname als Text läuft über Vercels Gateway
// const model = 'anthropic/claude-opus-5-5';

// ✅ Lokal: LM Studio lauscht auf Port 1234, Ollama auf 11434, llama-server auf 9931
const local = createOpenAICompatible({
  name: 'local',
  baseURL: 'http://localhost:1234/v1',
});

// ✅ Austauschbar: Der Nutzer wählt, wohin seine Daten gehen
const model = useCloud ? anthropic('claude-opus-5-5') : local('gemma-4');

const agent = new ToolLoopAgent({
  model,
  tools: {
    listCategories: tool({
      description: 'Listet die Kategorien, in die gebucht werden darf',
      inputSchema: z.object({}),
      execute: async () => lexware.listCategories(),
    }),
    readVoucher: tool({
      description: 'Liest einen Beleg mit Betrag, Datum und Rechnungssteller',
      inputSchema: z.object({ id: z.string() }),
      execute: async ({ id }) => lexware.readVoucher(id),
    }),
    bookVoucher: tool({
      description: 'Verbucht einen Beleg in einer Kategorie',
      inputSchema: z.object({ id: z.string(), categoryId: z.string() }),
      execute: async ({ id, categoryId }) => lexware.bookVoucher(id, categoryId),
    }),
  },
  toolApproval: {
    bookVoucher: 'user-approval', // Buchen nur nach Freigabe
  },
});

const result = await agent.generate({
  prompt: 'Ordne den Beleg 4711 einer Kategorie zu.',
});
```

`lexware` steht hier für den eigenen Client der Buchhaltungs-API, `useCloud` für die Einstellung des Nutzers, und `gemma-4` für den Namen, unter dem das Modell im lokalen Server geladen ist. Lesen darf der Agent frei. Will er buchen, endet der Aufruf mit einer Freigabe-Anfrage (`tool-approval-request`) statt mit der Buchung. Bestätigt der Mensch, hängst du eine `tool-approval-response` an die Nachrichten und rufst den Agenten [ein zweites Mal auf](https://github.com/vercel/ai/blob/main/content/docs/03-agents/06-tool-approvals.mdx); erst dann wird gebucht.

Die beiden anderen Baustellen bleiben beim dünnen Harness Eigenarbeit. Jeder Beleg bekommt einen eigenen Aufruf mit frischem Kontext. Der eigene Lexware-Client prüft vor dem Buchen den Status des Belegs, damit nach einem Abbruch nichts doppelt gebucht wird, und schreibt jeden Aufruf ins Protokoll.

Gleichwertig im Rennen ist pi mit seinen Bausteinen `pi-ai` und `pi-agent-core`. Es legt alle Abhängigkeiten auf exakte Versionen fest. Dafür baue ich die Freigaben komplett selbst. Welche der beiden Bibliotheken es wird, entscheidet ein kleiner Prototyp.

## Fazit

Harness Engineering heißt: Du baust das Gerüst um ein Modell selbst oder passt ein vorhandenes an. Die Schleife ist schnell geschrieben, und ich empfehle jedem, sie einmal von Hand zu bauen. Die Arbeit steckt in Freigaben, Rechten und im Umgang mit fremdem Text.

Ob du selbst baust oder fertig nimmst, entscheiden deine Anforderungen. Für Coding nimm einen fertigen Harness. Für ein eigenes Produkt mit sensiblen Daten bau einen dünnen Harness auf einer Bibliothek, die dich nicht an einen Anbieter bindet. Und lies in jedem Fall die Voreinstellungen, bevor du etwas einbaust.

Fang klein an: eine Schleife, zwei Werkzeuge, ein lokales Modell. Und frag dich bei jedem Agenten: Was könnte der schlimmste Text, den dieser Agent je liest, ihn tun lassen?

**Fragen, Feedback, eigene Harness-Erfahrungen?** Immer her damit, ich freue mich über jede Nachricht.

---

*Neugierig auf agentisches Arbeiten in der Praxis? In den Workshops von [agentic.schule](https://agentic.schule) und [angular.schule](https://angular.schule) zeigen wir, wie moderne KI-Agenten die tägliche Entwicklung verändern.*
