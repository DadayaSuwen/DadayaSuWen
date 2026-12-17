![哒哒ya · DadayaSuwen：全栈开发、AI 应用、数据产品](./assets/profile-hero.svg)

![Evidence Loop：先复现，再修改，最后验收](./assets/evidence-loop.svg)

我喜欢把一个模糊的需求做成能跑、能验收、也能交给别人接着做的东西。最近更关注一件事：让 AI 不只给个看起来不错的答案，还能留下别人可以核对的依据。

## 代表项目

### [AI Insight Platform](https://github.com/DadayaSuwen/ai-insight-platform) · 对话式数据分析

用自然语言提问，Agent 调用查询和图表工具，把分析结果以表格、图表和流式消息呈现。这个项目可以看到从模型工具调用到前端数据展示的一整条链路。

[看架构：Planner、工具调用与流式展示](https://github.com/DadayaSuwen/ai-insight-platform/blob/master/docs/architecture/SYSTEM.md)

### [DSH Continuity](https://github.com/DadayaSuwen/dsh-continuity) · 对话迁移与记忆

一个本地优先的 DeepSeek Harness 插件。迁移对话时保留原始导出，提取出的角色记忆先由用户审核，再带进新的对话。

[看中文文档](https://github.com/DadayaSuwen/dsh-continuity/blob/main/README.zh-CN.md)

### [Prompt Vault](https://github.com/DadayaSuwen/prompt-vault) · 中文 AI 编程工作流

把读代码、排错、交接和独立验收整理成可复用的提示词。在实验分支里，用真实源码做对照，看长模板究竟少漏查了什么，还是只写得更长。

[看验收提示词对照记录（实验分支）](https://github.com/DadayaSuwen/prompt-vault/blob/0e936c3b048761c7bb34d04e3a438868cfe4110c/evals/pilots/independent-acceptance-2026-12-17-short.md)

---

**常用技术**：TypeScript · React / Next.js · Node.js / NestJS · PostgreSQL · GitHub Actions

**做事顺序**：先复现，再做最小改动，最后拿证据验收。没测过的，就写没测过。
