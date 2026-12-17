![Show the work. An engineering field-notes cover with an annotated chart, a continuity loop, and a side-by-side comparison.](assets/field-notes.svg)

# DadayaSuwen

I'm a full-stack developer building AI tools you can inspect. I like the moment an open-ended request turns into something concrete: a chart you can trace to its data, a memory you chose to keep, or a test you can run again.

## Selected work

### 01. AI Insight Platform

**From a question to a chart.** The model proposes what to plot. Application code assembles the chart from query results. Keeping those steps separate makes it easier to see where a number came from or why a chart went wrong.

[AI Insight source](https://github.com/DadayaSuwen/ai-insight-platform) · [Chart intent in TypeScript](https://github.com/DadayaSuwen/ai-insight-platform/blob/master/apps/server/src/modules/ai/agents/chart.agent.ts)

### 02. DSH Continuity

**Pick up where a conversation left off.** A local-first plugin for DeepSeek Harness. Import a chat archive, review the suggested memories, and choose what carries into a new conversation.

[DSH Continuity source](https://github.com/DadayaSuwen/dsh-continuity) · [Runtime evidence](https://github.com/DadayaSuwen/dsh-continuity/blob/main/docs/engineering/RUNTIME_EVIDENCE.md)

### 03. Prompt Vault

**Find out whether a better prompt actually helps.** A work-in-progress prompt library with side-by-side evaluations. In one small comparison, the everyday ask, the short template, and the long template all met the same checks. The extra instructions didn't win by default.

[Prompt Vault development branch](https://github.com/DadayaSuwen/prompt-vault/tree/feat/prompt-vault-mvp) · [Read the comparison](https://github.com/DadayaSuwen/prompt-vault/blob/0e936c3b048761c7bb34d04e3a438868cfe4110c/evals/pilots/independent-acceptance-2026-12-17-short.md)

---

Built with TypeScript, React, Node.js, and a little Python where it fits.
