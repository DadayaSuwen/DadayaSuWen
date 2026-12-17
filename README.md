**简体中文** · [English](https://github.com/DadayaSuwen/DadayaSuWen/blob/main/README.en.md)

<img src="https://raw.githubusercontent.com/DadayaSuwen/DadayaSuWen/main/assets/build-index-zh.svg" width="100%" alt="哒哒ya · DadayaSuwen：全栈开发，从界面到数据">

# 哒哒ya · DadayaSuwen

我做全栈开发，从用户看到的界面，到背后的数据和业务流程。我希望每次改动都小到别人能快速审查，也留下足够的证据让人复核。

## 代表作品

这四个项目覆盖 AI 内容制作、运营数据分析、开发者工具和剧本创作。

<table>
<tr>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/DadayaSuwen/DadayaSuWen/main/assets/showcase-slogan-zh.svg" width="100%" alt="Slogan: 把剧本、素材和分镜接进可审看的制作流程"><br><strong>Slogan</strong><br>将剧本、人物与场景素材、分镜和成片预览串联起来，方便按镜头审看。<br><em>私有项目 · 不提供源码链接</em></td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/DadayaSuwen/DadayaSuWen/main/assets/showcase-drama-insight-zh.svg" width="100%" alt="DramaInsight: 将分散的运营数据统一到可核对的报表"><br><strong>DramaInsight</strong><br>聚合多渠道运营数据，在看板中统一指标口径，并区分真实零值、缺失和待同步数据。<br><em>私有项目 · 不提供源码链接</em></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/DadayaSuwen/prompt-vault"><img src="https://raw.githubusercontent.com/DadayaSuwen/DadayaSuWen/main/assets/showcase-prompt-vault-zh.svg" width="100%" alt="Prompt Vault: 整理提示词，并用对照评测验证效果"></a><br><strong>Prompt Vault</strong><br>整理读代码、排错和交接提示词。实验分支保留同一任务下的提示词对照与验收记录。<br><a href="https://github.com/DadayaSuwen/prompt-vault">公开源码</a> · <a href="https://github.com/DadayaSuwen/prompt-vault/tree/feat/prompt-vault-mvp">实验分支</a> · <a href="https://github.com/DadayaSuwen/prompt-vault/blob/0e936c3b048761c7bb34d04e3a438868cfe4110c/evals/pilots/independent-acceptance-2026-12-17-short.md">评测记录</a></td>
<td width="50%" valign="top"><img src="https://raw.githubusercontent.com/DadayaSuwen/DadayaSuWen/main/assets/showcase-script-studio-zh.svg" width="100%" alt="Script Studio: 在同一工作台审阅与迭代 AI 草稿"><br><strong>Script Studio</strong><br>面向 AI 剧本创作的工作台，支持项目内编辑、审阅 AI 草稿、继续创作和保留历史版本。<br><em>私有项目 · 不提供源码链接</em></td>
</tr>
</table>

## 我怎么做项目

<img src="https://raw.githubusercontent.com/DadayaSuwen/DadayaSuWen/main/assets/workflow-map-zh.svg" width="100%" alt="明确范围与验收条件；拆成可审查的改动；验证真实场景；写清交接说明">

1. **明确：** 先说清楚要改什么，哪些原有行为不能破坏。
2. **实现：** 做最小但有用的改动，让代码容易审查。
3. **验收：** 先复现问题，再验证常规和边界场景；没测过的就写没测过。
4. **交付：** 记录改了什么，下一位接手时该看哪里。

## 技术栈

| 层级 | 常用工具 |
| --- | --- |
| **前端** | TypeScript、React、Next.js、Ant Design、Tailwind CSS |
| **后端与数据** | Node.js、Midway、Payload CMS、PostgreSQL、Prisma、Sequelize |
| **交付** | GitHub Actions、Docker、Nginx |

[浏览公开仓库](https://github.com/DadayaSuwen?tab=repositories)
