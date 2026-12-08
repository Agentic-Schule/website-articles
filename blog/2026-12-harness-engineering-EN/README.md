---
title: 'Harness Engineering: Build Your Own or Use an Existing One?'
author: Johannes Hoppe
mail: johannes.hoppe@haushoppe-its.de
bio: '<a href="https://agentic.schule"><img src="/img/logo-agentic-schule.png" alt="agentic.schule logo" style="float: right; margin-left: 30px; margin-top: -10px; margin-right: 30px; max-width: 220px;"></a>Johannes Hoppe is a trainer and consultant for modern web development. The workshops at <a href="https://angular.schule" style="text-decoration: underline;"><b>angular.schule</b></a> and <a href="https://agentic.schule" style="text-decoration: underline;"><b>agentic.schule</b></a> focus on Angular in practice – and increasingly on agentic development with AI agents like Claude Code.'
bioHeading: About the author
published: 2026-12-08
keywords:
  - Harness Engineering
  - Agent Harness
  - AI Agent
  - Vercel AI SDK
  - pi
  - OpenCode
  - Local Models
  - Prompt Injection
language: en
header: header.jpg
---

**A harness is everything in an AI agent except the model: the tools, the loop, the memory, and the rules for what the agent may do. Harness engineering means building such scaffolding yourself or adapting an existing one. The loop takes a few lines of code. The work lies in approvals, in permissions, and in handling untrusted text. And in the defaults of ready-made building blocks, because some of them send data to their vendor until you switch it off. This article shows what a harness does, which ready-made harnesses and libraries exist today, and how I decided for a project of my own.**

After [prompt and context](https://agentic.schule/en/blog/2026-10-prompt-context-engineering), [loop](https://agentic.schule/en/blog/2026-10-loop-engineering), and [graph engineering](https://agentic.schule/en/blog/2026-10-graph-engineering), this is the term the others run on. The article stands on its own.

## Contents

[[toc]]

## What is a harness?

A language model can do one thing: predict text. It reads no file, runs no command, and calls no API. Everything an agent does beyond that is done by the software around it. That software is the harness. Birgitta Böckeler [sums it up](https://www.martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) on martinfowler.com:

> The term harness has emerged as a shorthand to mean everything in an AI agent except the model itself

> **💡 Remember:** Agent = model + harness. The model judges, the harness acts.

A harness gives the model four things:

1. **Tools**: described functions the model may call, from reading a file to a database query.
2. **The loop**, which calls the model again and again until the task is done.
3. **Context management**: What stays in the limited context window, what gets summarized, what lives on disk?
4. **Permissions and safeguards**: Which tools are allowed, and when must a human confirm?

Claude Code is a harness, OpenCode is one, and every agent you write yourself has one. By the way, Mitchell Hashimoto [coined the term harness engineering in early 2026](https://mitchellh.com/writing/my-ai-adoption-journey). Today it stands on its own: you build scaffolding around a model or adapt an existing one.

## What's behind the viral numbers

Hardly any term has attracted as many numbers on social media. Three of them come up especially often. All three have a true core, and all three are cut short.

- **"Claude Code is 98% not AI."** The number comes from a paper by MBZUAI and UCL, ["Dive into Claude Code"](https://arxiv.org/abs/2604.14228). The authors did not measure it themselves, though; they quote a community estimate: "Community analysis of the extracted source estimates that only about 1.6% of Claude Code's codebase constitutes AI decision logic". What's true: the harness is by far the larger part of the code. What's cut short is the punchline. Every decision inside the loop is made by the model.
- **"NVIDIA's harness plus Opus 5 scores 100% on ARC-AGI-3, Opus 5 alone only 30%."** NVIDIA reports this [itself](https://developer.nvidia.com/blog/nvidia-avo-reaches-100-on-arc-agi-3-demonstrating-a-frontier-level-general-purpose-architecture-for-long-horizon-autonomous-agents/): "AVO achieved a 100.00 RHAE score across all 25 environments in the ARC-AGI-3 public set". The same post also says these are "not results on the semi-private or fully private competition sets". The roughly 30% for Opus 5 on the [official leaderboard](https://arcprize.org/leaderboard) come from a different setup, and NVIDIA says so too. A self-reported result on the public test set is not the same as a confirmed competition score.
- **"DeepSeek released a fully modular open-source harness."** It exists: [`deepseek-ai/deepseek-harness`](https://github.com/deepseek-ai/deepseek-harness), MIT license, description "Everything is a Plugin". The README itself warns of "COMPATIBILITY-BREAKING CHANGES", though. It is a developer preview, not a finished product.

The pattern is always the same: the core sits in a primary source, the post drops the caveats. A number from a reel therefore only tells you where to look.

## The core: a loop with tools

How does a model that can't do anything act? Through a fixed sequence, the so-called *agent loop*. It is surprisingly short:

![Flow diagram of the agent loop: an arrow runs from the box "Call the model (context + tools)" to the diamond "Tool call?". From there "yes" goes to the box "Run the tool (your code runs it)", whose result loops back via a dashed arrow to "Call the model". The "no" branch leads to the dark box "done: answer (text with no tool call)".](agent-loop.svg "The whole agent loop. The loop is code; the decision at the diamond is made by the model.")

The harness calls the model with the conversation so far and the list of tools. The model answers either with a tool call or with finished text. On a tool call, your code runs the tool and appends the result to the conversation. Then it starts over. If text comes back without a tool call, the task is done.

As a running example, this article uses an agent that assigns receipts in accounting software to a category. A tool is a description with a name and a JSON schema for its inputs. In [Anthropic's Messages API](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) it looks like this:

```json
{
  "name": "read_voucher",
  "description": "Reads a receipt with amount, date, and issuer.",
  "input_schema": {
    "type": "object",
    "properties": { "id": { "type": "string" } },
    "required": ["id"]
  }
}
```

If the model wants to use the tool, it answers with `stop_reason: "tool_use"` and a block carrying the name and arguments. Your code reads the receipt and sends the result back in the next request as a `tool_result`, linked via `tool_use_id`. At [OpenAI](https://developers.openai.com/api/docs/guides/function-calling) the blocks are called `function_call` and `function_call_output`; the mechanics are the same.

The loop itself is a few dozen lines of code. Which tool, with which arguments, and when to stop: the model picks that every time.

## Where the actual work is

"Call the model, give it tools, wrap a loop around it" describes the mechanics. Between that one-liner and an agent you trust with your bookkeeping lie three construction sites.

**Context.** A long run eventually blows the context window. What gets summarized, what gets dropped, what moves into memory on disk? With hundreds of receipts it is usually better to give each receipt its own fresh context than to cram them all into one conversation.

**Errors.** Tools fail, connections drop, the model returns invalid JSON. A useful harness catches that. And it makes sure a receipt is not booked twice after an abort.

**Security.** That is the biggest construction site, and the next section belongs to it.

## The weak spot: untrusted text

As soon as an agent has tools, it reads text from the world: web pages, files, tool results, tickets. A model cannot reliably separate instructions from data. Any text it reads can try to give it orders. That is *prompt injection*. For our receipt agent, one line on a scanned till receipt is enough.

OpenAI spells out the ground rule in its [computer use docs](https://developers.openai.com/api/docs/guides/tools-computer-use):

> Treat screen content as untrusted. Text in a page, document, or tool result cannot grant permission or override the user's instructions.

It gets dangerous when three ingredients come together: untrusted content, access to private data, and a way to send data out. Simon Willison calls this the [*lethal trifecta*](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/). A receipt agent always has the first two ingredients. You must not give it the third.

> **⚠️ Case study:** In the [Clinejection incident](https://adnanthekhan.com/posts/clinejection/), the Cline project let an agent triage new GitHub issues. The issue title went into the prompt unchecked (`${{ github.event.issue.title }}`), and with `allowed_non_write_users: "*"` anyone could trigger the agent. Through this hole an attacker obtained the publication credentials. Shortly afterwards an unauthorized version of the Cline CLI appeared on npm whose only change was a `postinstall` script that installed a third-party agent tool.

What helps is a layering of several measures:

- **Few permissions.** The agent gets only the tools it needs. No shell access where a narrow query tool will do.
- **Human approval.** Anything that books, deletes, moves money, or sends data out is confirmed by a human.
- **Allowlists** for permitted targets, commands, and fields.
- **Structural defense.** Google DeepMind's [CaMeL](https://arxiv.org/abs/2503.18813) separates data flow and control flow so that untrusted content cannot steer the program. Meta's [LlamaFirewall](https://arxiv.org/abs/2505.03574) checks inputs and outputs with specialized models.

Markers around the untrusted text ("everything in here is untrusted") help a little but are not enough. They describe the text, yet they take no tool out of the model's hands. Security comes from the harness.

## Build your own or use an existing one?

Which brings us to the question this article sets out to answer. Back in late 2024, Anthropic gave advice in ["Building Effective Agents"](https://www.anthropic.com/engineering/building-effective-agents) that still holds:

> We suggest that developers start by using LLM APIs directly: many patterns can be implemented in a few lines of code. If you do use a framework, ensure you understand the underlying code.

Which solution fits depends on your requirements. For my project they are these:

- The model provider must be swappable, including for a local model.
- The application runs entirely on the user's machine, with no server of the project.
- Every writing tool call needs an approval, and every call ends up in a log.
- No connection the user doesn't know about.
- An open license and a manageable supply chain.

### Ready-made harnesses

A ready-made harness already brings the loop, context management, and often permissions. Most are built for coding, but some can be embedded in your own application:

| Harness | License | What matters for you |
|---|---|---|
| [OpenCode](https://github.com/anomalyco/opencode) | MIT | Can be embedded, according to the docs "with no HTTP listener". Comes with `allow`, `deny`, and `ask` rules, including per MCP tool; if no rule matches, it asks. Heavy, though, and tailored to coding. |
| [pi](https://github.com/earendil-works/pi) | MIT | Lean TypeScript building blocks for many providers, including Ollama and LM Studio. An exemplary supply chain with exactly pinned dependencies. But: "Pi does not include a built-in permission system". You build approvals yourself via the `beforeToolCall` hook. |
| [Goose](https://github.com/aaif-goose/goose) | Apache-2.0 | Many providers, including local models, permissions per tool. Runs as a separate Rust program next to your application. The default is "Autonomous Mode", which doesn't ask. |
| [Codex CLI](https://github.com/openai/codex) | Apache-2.0 | Only speaks OpenAI's Responses API; the chat mode has been removed. Unsuitable for swappable providers. |
| Claude Agent SDK | proprietary | "© Anthropic PBC. All rights reserved" and Claude only. |

### Libraries for your own harness

One level down you write the loop yourself, but on a library that unifies the providers:

| Library | License | What matters for you |
|---|---|---|
| [Vercel AI SDK](https://github.com/vercel/ai) | Apache-2.0 | Lean core, approvals per tool via `toolApproval`, MCP client. Local servers via `@ai-sdk/openai-compatible`. |
| [LangGraph.js](https://github.com/langchain-ai/langgraphjs) | MIT | Interrupt and resume with durable state, for example via [`checkpoint-sqlite`](https://github.com/langchain-ai/langgraphjs/tree/main/libs/checkpoint-sqlite). In exchange, the heavier LangChain stack. |
| [Mastra](https://github.com/mastra-ai/mastra) | Apache-2.0 plus enterprise license | The most extensive package, with workflows, memory, and evals. Code in `ee/` directories is "not open source" according to its license and partly lives in the core. |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | MIT | For .NET and Python, according to its README for teams that "need provider flexibility", with workflows and checkpointing. The counterpart if you build in C#. |

I already use three of these building blocks myself. In [learnly.school](https://learnly.school), a platform for teachers, I use the Vercel AI SDK for small, well-defined tasks: `generateText` and `generateObject` with a provider of choice, including a local Ollama via `@ai-sdk/openai-compatible`. Something this small needs no further scaffolding. In my public demo [Agentic Analytics with Angular](https://github.com/angular-schule/demo-agentic-analytics), the same agent runs twice: with Mastra in TypeScript and with the Microsoft Agent Framework in C#. Mastra's telemetry is switched off there, with exactly the switch from the next table.

### Check the defaults

The most important finding from this comparison is in no feature list. Several building blocks send data to their vendor or reroute requests by default. For an application with sensitive data, each of these defaults is a deal-breaker as long as it is not switched off:

| Building block | Default | Switch off |
|---|---|---|
| Vercel AI SDK | A model name passed as a string goes through Vercel's gateway: "By default, the AI SDK uses the Vercel AI Gateway" ([README](https://github.com/vercel/ai)) | Always pass the provider as an instance (see code below) |
| Mastra | Telemetry to PostHog is on as long as `MASTRA_TELEMETRY_DISABLED` is not set ([source](https://github.com/mastra-ai/mastra/blob/main/packages/core/src/telemetry/posthog.ts)) | `MASTRA_TELEMETRY_DISABLED=1` |
| OpenAI Agents SDK | "Tracing is enabled by default in server runtimes", and the data goes to OpenAI ([docs](https://github.com/openai/openai-agents-js/blob/main/docs/src/content/docs/guides/tracing.mdx)) | `OPENAI_AGENTS_DISABLE_TRACING=1` |
| Ollama | The local API can also run cloud models: "Run cloud models from the Ollama app, CLI, local API, or official libraries" ([docs](https://docs.ollama.com/cloud)) | `OLLAMA_NO_CLOUD=1` ([FAQ](https://docs.ollama.com/faq)) |
| pi | The CLI fetches new model catalogs from pi.dev at runtime ([README](https://github.com/earendil-works/pi)) | The library knows an offline mode (`allowNetwork`); check before use |

> **⚠️ Caution:** With Ollama, "local" does not automatically mean local. If you promise your users locality, switch off the cloud features and verify it.

### And the model?

For local operation you need a runtime with an OpenAI-compatible interface. Three are common:

- **llama.cpp** with `llama-server`, MIT license, prebuilt for Windows, macOS, and Linux. Tool calls work [according to the README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) with `--jinja`, images via a projector with `--mmproj`. It can ship with your own application.
- **Ollama**, MIT license, usually a separate installation by the user.
- **LM Studio**, convenient but proprietary. Its [terms](https://lmstudio.ai/app-terms) forbid users to "sublicense, distribute, sell" it. Your application may talk to an installed LM Studio but must not ship it.

Among the open models, Google describes its Gemma 4 family as "multimodal, handling text and image input" with "Native support for structured tool use" ([model card](https://huggingface.co/google/gemma-4-26B-A4B-it)). Those are vendor claims. How well a model reads your receipts only your own tests with your own data will show.

## My way: a thin harness of my own

For [lex-harness](https://github.com/JohannesHoppe/lex-harness), an open-source tool for the receipts in Lexware Office, I decided on a thin harness of my own. The ready-made harnesses are built for coding, and exactly the parts that matter to me I would have to build or rebuild anyway: approvals, permissions, and the log. So I write the loop myself, on a library that unifies the providers. With the Vercel AI SDK it looks like this:

```ts
import { ToolLoopAgent, tool } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';
import { createOpenAICompatible } from '@ai-sdk/openai-compatible';
import { z } from 'zod';

// ❌ A model name passed as a string goes through Vercel's gateway
// const model = 'anthropic/claude-opus-5-5';

// ✅ Local: llama-server, Ollama, or LM Studio
const local = createOpenAICompatible({
  name: 'local',
  baseURL: 'http://localhost:1234/v1',
});

// ✅ Swappable: the user decides where their data goes
const model = useCloud ? anthropic('claude-opus-5-5') : local('gemma-4');

const agent = new ToolLoopAgent({
  model,
  tools: {
    readVoucher: tool({
      description: 'Reads a receipt with amount, date, and issuer',
      inputSchema: z.object({ id: z.string() }),
      execute: async ({ id }) => lexware.readVoucher(id),
    }),
    bookVoucher: tool({
      description: 'Books a receipt into a category',
      inputSchema: z.object({ id: z.string(), categoryId: z.string() }),
      execute: async ({ id, categoryId }) => lexware.bookVoucher(id, categoryId),
    }),
  },
  toolApproval: {
    bookVoucher: 'user-approval', // booking only after approval
  },
});

const result = await agent.generate({
  prompt: 'Assign receipt 4711 to a category.',
});
```

`lexware` stands for your own client of the accounting API, `useCloud` for the user's setting, and `gemma-4` for the name under which the model is loaded in the local server. The agent may read freely. When it wants to book, an approval request (`tool-approval-request`) comes back instead of the execution, which the human [approves or denies](https://github.com/vercel/ai/blob/main/content/docs/03-agents/06-tool-approvals.mdx).

Equally in the running is pi with its building blocks `pi-ai` and `pi-agent-core`. It gets by with even fewer dependencies and is exemplary on the supply chain. In exchange, I build the approvals entirely myself. A small prototype will decide which of the two libraries it will be.

## Conclusion

Harness engineering sounds like a new discipline. At its core it means: you build the scaffolding around a model yourself or adapt an existing one. The loop is quickly written, and I recommend everyone build it by hand once. The actual work is approvals, permissions, and handling untrusted text.

Whether you build or use depends on your requirements. For coding, take a ready-made harness. For a product of your own with sensitive data, build a thin harness on a library that doesn't tie you to one provider. And in any case read the defaults before you build something in. The terms are already moving on, by the way; LangChain now talks about [goal engineering](https://www.langchain.com/blog/goal-engineering). The scaffolding around the model stays.

Start small: one loop, two tools, one local model. And ask yourself the one question that counts for every agent: What could the worst text this agent ever reads make it do?

**Questions, feedback, your own harness experiences?** Always welcome, I am glad about every message.

---

*Curious about agentic work in practice? In the workshops at [agentic.schule](https://agentic.schule) and [angular.schule](https://angular.schule) we show how modern AI agents change everyday development.*
