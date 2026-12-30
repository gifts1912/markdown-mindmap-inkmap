<div align="center">
  <img src="packages/vscode/images/icon.png" width="84" height="84" alt="Inkmap Logo" />
  <h1>Markdown Mindmap · Inkmap（墨图）</h1>
  <p><strong>把 AI 的长篇回复变成一眼看懂的思维导图；表格、流程图、图片，像在 Word 里一样直接改</strong></p>
  <p><em>Turn long AI Markdown (.md) into a mind map you can read at a glance, and edit its tables, flowcharts &amp; images in place, as in Word</em></p>

  <p>
    <a href="https://www.zhiyuanv.com/inkmap.html"><img src="https://img.shields.io/badge/⚡_在线免安装试玩-Live_Playground-2563eb?style=for-the-badge" alt="Live Playground" /></a>
    <a href="https://www.zhiyuanv.com/inkmap.html#desktop"><img src="https://img.shields.io/badge/🖥️_桌面端下载-macOS_·_Win_·_Linux-0f172a?style=for-the-badge" alt="Desktop App" /></a>
    <a href="https://open-vsx.org/extension/inkmap/inkmap-vscode"><img src="https://img.shields.io/open-vsx/v/inkmap/inkmap-vscode?style=for-the-badge&label=Cursor%20%2F%20Open%20VSX&color=059669" alt="Open VSX" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=inkmap.inkmap-vscode"><img src="https://img.shields.io/visual-studio-marketplace/v/inkmap.inkmap-vscode?style=for-the-badge&label=VS%20Code&color=0284c7" alt="VS Code Marketplace" /></a>
    <a href="https://www.npmjs.com/package/inkmap-mcp"><img src="https://img.shields.io/npm/v/inkmap-mcp?style=for-the-badge&label=npm%20MCP&color=cb3837" alt="npm inkmap-mcp" /></a>
    <a href="https://glama.ai/mcp/servers/gifts1912/InkMap"><img src="https://glama.ai/mcp/servers/gifts1912/InkMap/badges/score.svg" alt="gifts1912/markdown-mindmap-inkmap MCP server" /></a>
  </p>

  <p>
    <a href="#简体中文"><strong>简体中文</strong></a> · <a href="#english"><strong>English</strong></a> · <a href="https://www.zhiyuanv.com/inkmap.html"><strong>在线体验台</strong></a> · <a href="https://www.zhiyuanv.com/inkmap.html#desktop"><strong>独立桌面端</strong></a> · <a href="https://www.zhiyuanv.com/inkmap-vs-markmap.html"><strong>对比 Markmap</strong></a> · <a href="https://www.zhiyuanv.com/software.html#inkmap-pricing"><strong>Pro 会员</strong></a>
  </p>
</div>

---

<a id="简体中文"></a>

## AI 写的文档太长？看得快，也改得顺

AI 的回复、方案和报告动辄几百行，逻辑绕、重点难找。想改也不方便：在长长的 `.md` 源码里先得找到位置，表格要对竖线，流程图要改代码，插图要自己存文件、写路径。

- **看得快**：Inkmap 把 `.md` 文件变成思维导图，文中的 Mermaid 流程图直接画出来；不重要的分支先收起，只看主干和重点。
- **改得顺**：不用在长长的源码里找位置。像在 Word 里一样点哪改哪：改表格、改流程图、粘贴图片，看到的就是改好的样子，自动存回原来的 `.md` 文件。

**改完仍是标准的 Markdown 文件，别的编辑器和 AI 照样能读：**

| 核心维度 | **Inkmap（墨图）** | 传统 Markmap 插件 | 传统脑图软件 (`.xmind`) |
| :--- | :--- | :--- | :--- |
| **底层存储与 Git 友好度** | **纯本地 `.md`，未改动的内容保持原样，Git Diff 干净** | 纯 `.md`（仅只读预览） | 私有压缩包，无法直接 Git Diff |
| **画布双向拖拽与快捷键** | **`Tab` / `Enter` / 拖拽实时毫秒级写回源文件** | 不支持画布编辑 | 支持，但脱离 Markdown 生态 |
| **剪贴板截图粘贴与拖拽插图** | **`⌘V` / `Ctrl+V` 自动存至 `<文档名>.assets/` 并写相对链接** | 不支持 | 图片封死在私有包内，外部不可复用 |
| **Mermaid 流程图体验** | **节点内高清渲染 + 画布直接点击改节点/连线实时写回** | 不支持或仅静态渲染 | 需另开绘图软件导出静态图 |
| **AI 智能体与 IDE 协同** | **原生支持 VS Code / Cursor / Claude / Codex / MCP 联动** | 仅单向查看 | AI 无法直接增量读写源文件 |

![Inkmap 双向实时同步动态演示](packages/vscode/images/demo-sync-zh.gif)

---

## 安装与快速开始（30 秒上手）

### 方式一：命令行一键安装（全平台自动配置 / DeepSeek Harness / Homebrew）

自动检测并一键配置到本机已安装的 **Cursor、VS Code、Windsurf、Trae、DeepSeek Harness、Claude Desktop、Claude Code、OpenAI Codex、Google Antigravity**（下方依次为全端自动配置、DeepSeek Harness 原生插件安装、macOS Homebrew 桌面端安装）：

```bash
npx -y inkmap-mcp@latest install
dsh plugin --profile web add dsh-inkmap
brew install --cask gifts1912/tap/inkmap
```

### 方式二：按你正在使用的平台安装与打开

| 所在平台 | 安装渠道 | 3 秒打开导图的操作方式 |
| :--- | :--- | :--- |
| **Cursor / VS Code / Windsurf / VSCodium** | 扩展商店直接搜索 **`Inkmap`** 安装 | 打开任意 `.md` 文件，点击**首行顶部 `用 Inkmap 思维导图打开`** 或**编辑器右上角导图图标**即可左右并排联动 |
| **独立桌面客户端（macOS / Win / Linux）** | 前往 **[官网下载安装包](https://www.zhiyuanv.com/inkmap.html#desktop)** | 无需打开代码编辑器，双击或拖入任意 `.md` 文件即可直接以全屏脑图与三栏工作台打开编辑 |
| **DeepSeek Harness** | 插件页右上角 `+ 添加插件` 输入 **`dsh-inkmap`** | 预览任意 `.md` 文档时，点击右上角工具栏 **「Inkmap 思维导图」** 即可在右侧分栏交互编辑 |
| **Claude / Codex / Antigravity** | 运行上方 `npx -y inkmap-mcp@latest install`（或 Claude Code 内执行 `/plugin install inkmap --marketplace gifts1912/markdown-mindmap-inkmap`） | 直接在对话中对 AI 说：*“用 Inkmap 打开 `README.md`”*，面板自动弹出并随 AI 改稿实时刷新 |
| **Trae / Qoder / 浏览器三栏工作台** | 终端执行 `npx -y inkmap-mcp@latest 你的文档.md`（Trae 也可从 Release 下载 `inkmap.vsix` 安装） | 在浏览器展开「项目目录树 + Markdown 源码 + 交互导图」全屏三栏工作台 |

> 💡 **免安装直接试手感？** 点击打开浏览器在线体验台 👉 **[zhiyuanv.com/inkmap.html](https://www.zhiyuanv.com/inkmap.html)**

---

## 功能特性详解（四大核心能力）

### 1. 剪贴板截图一键粘贴 & 拖拽插图（自动落盘 `<文档名>.assets/`）
彻底告别写 Markdown 插图还要手动保存、重命名、敲路径或配图床的繁琐流程：
- **画布节点直接贴图**：选中任意导图节点后按 **`⌘V`（`Ctrl+V`）** 粘贴截图，或直接从电脑文件夹将图片（`PNG` / `JPG` / `GIF` / `WebP`，单张最大 `10 MB`）**拖入节点**，自动在该节点下生成图文子节点并实时渲染预览（连续粘贴多张截图会自动并排为同级子节点）。
- **源码与编辑框光标处插图**：在左侧 Markdown 源码栏、节点内联编辑框或节点源码面板中按 **`⌘V`（`Ctrl+V`）**，直接在光标处插入标准相对路径语法 `![](文档名.assets/image-YYYYMMDD-HHMMSS.png)`。
- **零污染本地资产目录**：图片自动保存在同级 `<文档名>.assets/` 文件夹中（中文文档名原样保留可读路径，绝不覆盖已有文件），离线可用，Git 提交、Obsidian 与标准 Markdown 预览器 100% 原生兼容。（支持 VS Code、Cursor 等编辑器扩展、独立桌面端、DeepSeek Harness、Qoder 与浏览器工作台。）

![Inkmap 剪贴板截图一键粘贴与自动落盘演示](packages/vscode/images/demo-paste-zh.gif)

### 2. 双向同步，只改你动过的地方（Git Diff 干净）
- **左改右动、右改左动**：画布上按 `Tab` 新增子节点、`Enter` 新增同级、鼠标拖拽重组层级，底层 `.md` 毫秒级实时写回；未修改的标题、列表符号、代码块与空行**保持原样**（首次保存时，列表缩进会统一整理）。
- **光标与节点双向定位 + AI 投喂**：在 Markdown 源码移动光标，右侧导图自动聚焦对应节点；点击导图节点，左侧源码即时滚动高亮对应行，还可一键将选中分支 **`添加到对话 (Add to Chat)`** 发送给 AI 协同改写。

### 3. 节点内嵌可视化 Mermaid 流程图、LaTeX 公式与表格
- **架构大纲与流程图合二为一**：在导图分支下放置 ` ```mermaid ` 代码块，直接在节点内高清渲染**流程图、时序图、状态图**，同时支持 **LaTeX 数学公式**（`$...$` / `$$...$$`）与 **Markdown 表格**。
- **直接点击节点可视化改流程图**：点击 **「单独打开」** 进入独立大图检视器，可直接点击流程图中的任意节点、连线或子图标题进行原地改名、`Tab` 续接下一节点、连线、切换图形（矩形/菱形/胶囊/数据库等）与撤销重做；**时序图**可直接改参与者、消息、备注与分支标题，`Tab` 添加回复、切换箭头或反向，**状态图**可直接改状态名与转换文字、`Tab` 添加后继状态、连线与删除。画布上同样可以直接点击修改，每一处改动自动同步写回 `.md` 中的 Mermaid 代码块！

![Inkmap 节点内嵌 Mermaid 流程图与公式实时编辑演示](packages/vscode/images/demo-mermaid-zh.gif)

### 4. 9 种专业导图结构 · 夜色护眼深色主题 · 一键当 PPT 逐节点放映
- 一键切换 **左右思维导图、逻辑结构图、组织结构图、目录组织图、时间轴（横向/交错/竖向）、鱼骨图** 与 **夜色深色主题**（配置自动保存在文档 YAML front matter 中）。
- 点击顶部 **「演示」** 进入全屏聚光灯逐节点放映模式，技术评审、论文组会与方案汇报无需额外做 PPT；支持一键导出**高清无损 PNG、矢量 SVG 与单文件离线可交互 HTML**。

![Inkmap 多布局切换、深色主题与全屏演示模式](packages/vscode/images/demo-layouts-zh.gif)

---

## 配置与快捷键速查表

| 导图核心操作 | 快捷键 / 方式 | 图文与进阶操作 | 快捷键 / 方式 |
| :--- | :--- | :--- | :--- |
| **新增子节点 / 同级节点** | `Tab` / `Enter` | **粘贴剪贴板截图（生成子图或光标插图）** | **`⌘V`（`Ctrl+V`）或直接拖入图片** |
| **新增父级节点** | `⇧Tab`（`Shift+Tab`） | **编辑节点流程图 / 表格 / 公式源码** | 双击节点 或 `⌘E`（`Ctrl+E`） |
| **修改节点文字** | 选中直接打字 或 双击节点 | **上下移动同级节点顺序** | `⌘↑` / `⌘↓`（`Ctrl+↑` / `Ctrl+↓`） |
| **删除节点 / 拖拽重组** | `⌫`（`Backspace`）/ 鼠标拖拽 | **展开选中节点的全部子孙** | `⇧/` 或右键菜单「展开子孙」 |
| **立即保存文档** | `⌘S`（`Ctrl+S`） | **全图查找与批量替换** | `⌘F`（`Ctrl+F`） |
| **撤销 / 重做** | `⌘Z` / `⇧⌘Z`（`Ctrl+Z` / `Ctrl+Y`） | **画布平移 / 无级缩放** | 触控板双指滑动 / `⌘ + 滚轮` |

---

## 🎁 Pro 会员：¥29.9（中国大陆）/ $5.0（海外）终身买断

- **免费体验**：未开通 Pro 也能打开内置示例导图体验双向编辑，并可免登录**免费打开自己的 Markdown 2 次**（功能完整，同一文件每打开一次都算一次）；之后打开和编辑自己的文档需要 Pro（文档与图片资产 100% 保存在本机磁盘）。
- **一次买断 · 终身有效**：中国大陆微信支付**终身买断 ¥29.9**，其他地区银行卡**终身买断 \$5.0**，一次买断永久有效，无自动续费。
- **含三端桌面版 · 全平台一账通用**：开通 **Inkmap Pro** 后，验证同一邮箱即可在 **独立桌面客户端（macOS / Windows / Linux）、Cursor、VS Code、Windsurf、Trae、DeepSeek Harness、Qoder、WorkBuddy、Claude Desktop、Claude Code、OpenAI Codex、Google Antigravity** 全平台自动同步解锁。详见 [官方网站说明](https://www.zhiyuanv.com/inkmap.html)。
- Mac App Store 版同样为 Apple 内购一次性买断（¥19.9 / \$5.0）。

---

<a id="english"></a>

## English Guide — Markdown Mindmap · Inkmap

**AI answers too long to follow?** Inkmap shows a long `.md` file as a mind map (an editable **Markmap** alternative) and draws its **Mermaid flowcharts**, so you can fold away the details and get the point fast. **Editing is as direct as in Word:** click a table cell, a flowchart node or a branch to change it, paste an image, and the same `.md` file is saved — inside **VS Code, Cursor, Windsurf, Trae, the Native Desktop App (macOS / Windows / Linux), Claude Desktop, Claude Code, OpenAI Codex, Google Antigravity, DeepSeek Harness**, or your browser.

| Capability | **Inkmap** | Read-Only Markmap | Proprietary `.xmind` Tools |
| :--- | :--- | :--- | :--- |
| **Storage & Git Diff** | **Plain local `.md`, untouched content stays as it was** | Plain `.md` (read-only) | Binary archive (unreadable in Git) |
| **Canvas Editing** | **Two-way `Tab` / `Enter` / drag-and-drop sync** | No canvas editing | Yes, locked inside proprietary format |
| **Clipboard Paste & Drop Images** | **`⌘V` / `Ctrl+V` saves to `<doc>.assets/` + links `.md`** | Not supported | Locked inside binary bundle |
| **Mermaid Flowcharts** | **Inline rendering + direct visual click-to-edit nodes/edges** | Static or unsupported | Separate diagramming tool required |
| **AI Agent & IDE Workflow** | **Add-to-Chat + live MCP sync across 10+ hosts** | View only | Opaque to coding agents |

![Inkmap Two-Way Markdown Sync Demo](packages/vscode/images/demo-sync-en.gif)

### Quick Start (30 Seconds)

1. **One-line auto-installer for all local AI clients & IDEs**:
   ```bash
   npx -y inkmap-mcp@latest install
   ```
2. **IDE Extension Marketplaces**:
   - [VS Code Marketplace (`inkmap.inkmap-vscode`)](https://marketplace.visualstudio.com/items?itemName=inkmap.inkmap-vscode) · [Open VSX Registry (`inkmap/inkmap-vscode` for Cursor / Windsurf / VSCodium)](https://open-vsx.org/extension/inkmap/inkmap-vscode)
   - Open any `.md` file and click **`⇄ Open as Inkmap Mind Map`** at line 1 (or the **Mindmap icon** in the top-right editor bar).
3. **Standalone Desktop App (macOS / Windows / Linux)**:
   - Download at **[zhiyuanv.com/inkmap.html#desktop](https://www.zhiyuanv.com/inkmap.html#desktop)** — open and edit `.md` mind maps directly without launching an IDE.
4. **Zero-install browser playground**: Try it live at **[zhiyuanv.com/inkmap.html](https://www.zhiyuanv.com/inkmap.html?lang=en)**.

### Features

- **Paste & Drop Screenshots Straight into Markdown (`<doc>.assets/`)**: Press `⌘V` / `Ctrl+V` on any selected node to attach a clipboard screenshot as a child image node, paste inside any Markdown/node editor to insert `![](<doc>.assets/image-....png)` at the cursor, or drag `PNG` / `JPG` / `GIF` / `WebP` files (up to `10 MB`) onto a node. Images are saved locally right beside your document with clean relative links — never overwriting existing files and requiring zero cloud hosting. *(Supported in VS Code, Cursor & compatible IDEs, Desktop App, DeepSeek Harness, Qoder, and the Browser Editor.)*

![Inkmap Clipboard Screenshot Paste & Local .assets/ Sync Demo](packages/vscode/images/demo-paste-en.gif)
- **Visual Inline Mermaid Flowcharts & KaTeX Math**: Render `mermaid` flowcharts, sequence diagrams, state machines, KaTeX math (`$...$` / `$$...$$`), and tables inside mind map nodes. Open the diagram viewer to **click any flowchart node or edge to rename, add next steps (`Tab`), connect nodes, or switch shapes visually** — written straight back to your Mermaid source:

![Inkmap Inline Mermaid & Math Demo](packages/vscode/images/demo-mermaid-en.gif)

- **9 Professional Layouts, Dusk Dark Theme & Presentation Mode**: Switch effortlessly between **Two-Sided Mind Map, Logic Chart, Org Chart, Catalog, Timelines, and Fishbone**, toggle **Dusk dark mode**, present node-by-node in **Presentation Mode**, and export lossless **PNG, vector SVG, or standalone interactive HTML**:

![Inkmap Layouts, Dark Mode & Presentation Demo](packages/vscode/images/demo-layouts-en.gif)

---

## Monorepo Architecture & Development

| Package | Responsibility |
| :--- | :--- |
| `packages/core` | Byte-preserving Markdown ⇄ Mind Map AST parser, Mermaid editor & `.assets/` image helpers |
| `packages/web` | Shared interactive canvas, visual Mermaid/KaTeX renderer, image paste & UI (`VsCodeHost`, `HttpHost`, `McpAppHost`) |
| `packages/cli` | `inkmap-mcp` CLI, loopback HTTP workspace server, local `.assets/` writer & multi-client installer |
| `packages/vscode` | Native custom editor extension for VS Code, Cursor, Trae, Windsurf & VSCodium |
| `packages/desktop` | Cross-platform Electron desktop app for macOS, Windows & Ubuntu Linux |

```bash
npm install
npm run sync:all   # Builds all platform bundles, verifies asset hash parity, and runs unit + E2E + regression suites
```

## Privacy & License

Inkmap processes your Markdown documents and `<doc>.assets/` images **100% locally on your machine** — document contents are never uploaded to any server. The software sends anonymous usage counts, and after a successful export or a few documents viewed it may show one recommendation of another Yunfan plugin (marked as a promotion; you can turn recommendations off), whose list it requests from `zhiyuanv.com`. See [LICENSE.md](packages/vscode/LICENSE.md).

---

## More Local-First Tools by Zhiyuan Vision

- **[AI Notes & To-Do for Focus · NoteHandoff](https://www.zhiyuanv.com/en/notehandoff.html?utm_source=github_crosspromo)** — Native macOS, Windows & Linux desktop app + local `stdio` MCP server. Keep plain-text Markdown notes in `~/NoteHandoff` and your own LLM API keys strictly in `~/.noterecall` (zero cloud upload, GDPR / UK-GDPR / PIPEDA / PDPA friendly), with confirm-before-filing capture, per-item TODO progress, and character-verified date-cited Q&A (`brew install --cask gifts1912/tap/noterecall`).
- **[ClaimDiff](https://www.zhiyuanv.com/en/claimdiff.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ClaimDiff)) — Feature-grouped AI git diff verification & split-commit studio.
- **[WarmPass](https://www.zhiyuanv.com/en/warmpass.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)) — Cross-agent (<1,500-token) live coding session handoff across Cursor, Claude Code, Codex & Antigravity.
- **[WireDag](https://www.zhiyuanv.com/en/wiredag.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/WireDag)) — Polyglot layered experiment DAGs with content-addressable caching & data-leakage diagnostics.
- **[KeepFix](https://www.zhiyuanv.com/en/keepfix.html?utm_source=github_crosspromo)** ([GitHub](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)) — Guard historical bug fixes against regressions during AI refactoring.

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass
- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[AI Refactor & Regression Guard · KeepFix](https://github.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix)** — AI代码重构防回归与Bug修复保护 · KeepFix
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
