# Noah Hayes

**I build small, dependency-free tools for Arabic-language AI and for agents that remember what happened.**

Arabic is my first language, Egyptian at home and Modern Standard for work. Most agent tooling assumes English, so I build the Arabic side of the problem: turning what a person actually said into arguments a tool call can use, and keeping an agent's memory honest.

## Building now: EON

EON is an agent platform I am building in stages: a local runtime, a permission-gated action layer, memory that survives across sessions, and an audit trail for every change it makes. Stage 1, the audit, is running now. It is not released, and I will not describe it as working before it does.

## Selected work

### [waqt · وقت](https://github.com/noah-hayes-dev/waqt)
Arabic dialect-first date, time and number resolver for tool calls. One file, no dependencies, runs in Node and in the browser.

Why it exists: Arabic is where function calling falls over. A public review of Arabic function-calling datasets reports 0.070 zero-shot argument exact match for GPT-4o on Arabic requests, and the failure is argument extraction: "بكرة" gets passed straight through where a date belongs. `waqt` resolves the phrase to an ISO timestamp and states out loud what it had to assume.

[Try it in the browser](https://noah-hayes-dev.github.io/waqt/), no server, no network, no API key.

### [agent-memory-starter](https://github.com/noah-hayes-dev/agent-memory-starter)
Dependency-free reference for LLM agent memory: an append-only JSONL store, recall scored by word overlap, recency and pinning, reflection that consolidates episodes into durable facts, and a propose-test-apply loop for an agent that edits its own project.

### [kai-self-improving-agent](https://github.com/noah-hayes-dev/kai-self-improving-agent)
A local experiment in a persistent agent with a stable self-model and an auditable propose-test-apply loop. Every candidate change is disposable, tested in a sandbox, and never deployed automatically. The README says what it is not: not general intelligence, no claim of consciousness.

### Small tools, each doing one thing
[csv-peek](https://github.com/noah-hayes-dev/csv-peek) profiles any CSV · [md-link-doctor](https://github.com/noah-hayes-dev/md-link-doctor) finds broken Markdown links and anchors · [cron-explain](https://github.com/noah-hayes-dev/cron-explain) turns a cron expression into plain English · [librivox-dl](https://github.com/noah-hayes-dev/librivox-dl) fetches LibriVox audiobooks · [whatsapp-chat-analyzer](https://github.com/noah-hayes-dev/whatsapp-chat-analyzer) reports on an exported chat. All standard library only.

## How I work

- I build with AI tools and review every line, link and claim myself. If you ask whether a piece of this work was AI-assisted, the answer is yes, and the review is mine.
- When I do not know something I write "unknown" rather than guess. The READMEs above are written the same way.
- Arabic and English, both mine.

[Website](https://noah-hayes-dev.github.io/) · [X](https://x.com/NoahHayesX)
