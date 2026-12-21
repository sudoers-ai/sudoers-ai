# Sudoers AI — Cogno

**Cogno is an open-source family of small, composable libraries that
together form a complete conversational-agent platform.**

The libraries are the organs; a host is the body that joins them
for a business. Our reference host runs live on WhatsApp — [come talk to it](https://wa.me/5511931005696)
(+55 11 93100-5696; the agent itself answers).

![The Cogno ecosystem — every organ and how they connect](assets/cogno-ecosystem.svg)

## The organs (all on PyPI)

| Library | Role |
|---|---|
| [cogno-anima](https://github.com/sudoers-ai/cogno-anima) | The cognitive pipeline: NOUMENO → NER → ID → EGO → SUPEREGO |
| [cogno-soma](https://github.com/sudoers-ai/cogno-soma) | The reference orchestrator that runs a full turn |
| [cogno-synapse](https://github.com/sudoers-ai/cogno-synapse) | LLM & embedding backends (local and cloud) |
| [cogno-engram](https://github.com/sudoers-ai/cogno-engram) | Memory: store, knowledge graph, consolidation |
| [cogno-homeo](https://github.com/sudoers-ai/cogno-homeo) | Homeostasis: budgets, drift and self-regulation |
| [cogno-mcp](https://github.com/sudoers-ai/cogno-mcp) | Bridge any MCP server's tools into the pipeline |
| [cogno-cortex](https://github.com/sudoers-ai/cogno-cortex) | In-process skills |
| [cogno-herald](https://github.com/sudoers-ai/cogno-herald) | Email/SMTP + calendar invites + OTP |
| [cogno-vox](https://github.com/sudoers-ai/cogno-vox) | The voice/text surface layer |
| [cogno-gateway](https://github.com/sudoers-ai/cogno-gateway) | Messaging edge: channels ⇆ normalized messages |
| [cogno-persona](https://github.com/sudoers-ai/cogno-persona) | Who the agent is: scope, system, limits, voice prompts + selector |
| [cogno-meter](https://github.com/sudoers-ai/cogno-meter) | Usage metering → plan billing |
| [cogno-aegis](https://github.com/sudoers-ai/cogno-aegis) | Encryption at rest, HMAC and input guard |
| [cogno-observability](https://github.com/sudoers-ai/cogno-observability) | SRE/Ops monitoring: per-turn metrics → Prometheus, logs → Loki |
| [cogno-sync](https://github.com/sudoers-ai/cogno-sync) | Coordination when many hosts work together |
| [cogno-praxis](https://github.com/sudoers-ai/cogno-praxis) | Ready-made business verticals as MCP servers: scheduling, bookkeeping, companies, admin |

📦 **6,500+ downloads on PyPI and counting** — `pip install cogno-soma` · a complete agent on a free local model in ~15 minutes: see *Try it* in [cogno-anima](https://github.com/sudoers-ai/cogno-anima).

⭐ Using one of them? A star helps the next builder find it.

## Also here

- **[Jornada de Dados](https://sudoers-ai.github.io/)** — our gamified learning path (the repos named `jornada_*`): free, hands-on, in Portuguese.
- **[TalkSudoers on YouTube](https://www.youtube.com/@TalkSudoers)** — the full lessons behind the Jornada.

📖 **[A História do Cogno](HISTORIA.md)** — the story mode, in Portuguese: why every piece is named after the human thing it imitates.

🤖 **Reading this to help someone?** Start with [llms.txt](llms.txt): what Cogno is, the business problems it solves, and how to map them to a real business.

📬 [WhatsApp with the Cogno](https://wa.me/5511931005696) · contato@sudoers.com.br

---

Built by Vinicius Vale · Sudoers AI · São Paulo, Brazil
