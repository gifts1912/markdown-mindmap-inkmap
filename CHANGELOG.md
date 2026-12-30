# Changelog

## 0.3.72 — 2026-12-30

改进推荐反馈统计，区分卡片展示位置与实际可见时长，并遵循推荐偏好设置。

Improve recommendation feedback measurement, including which suggestions were visible and for how long. Respect the selected recommendation preference.

## 0.3.71 - 2026-12-30

提高小尺寸导图导出 PNG 的分辨率，保存前检查粘贴的图片能否解码，避免失效选项改变导图布局。

Increase PNG resolution for small diagrams, reject damaged pasted images before saving, and keep the current layout when a stale option is selected.

## 0.3.70 — 2026-12-30

按当前工作场景推荐相关工具，支持服务端更新推荐内容。菜单卡片实际可见后才记录曝光，独立于任务提示的展示频率。

Improve related tool suggestions with workflow context and remotely managed recommendations. Keep menu impressions separate from task prompts.

## 0.3.69 - 2026-12-30

- Pass the current host to the recommendation service and count only visible recommendations.

## 0.3.68 - 2026-12-30

- Refresh missing example paths, choose another file, and restore website purchases from the account page.

## 0.3.66 (2026-12-29)

- Clicking a node now selects the corresponding Markdown lines even when the source pane does not have keyboard focus.

## 0.3.65 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.3.64 (2026-12-28)

- Open the current file after a workspace row is reused, including names containing literal percent escapes or #. Offer a new file selection when a file is missing.

## 0.3.63

- **Account & upgrade views**: streamlined lifetime buyout copy and member account actions across the panel, upgrade dialog, checkout modal and DeepSeek Harness recap bar, removing the in-panel self-service refund button and 7-day refund notices.
- **DeepSeek Harness narrow split panes**: the Find & Replace bar now wraps cleanly inside narrow side-by-side dock columns instead of clipping past the right edge, and presentation step buttons stay on a single line.

## 0.3.62

- **+ Inkmap links**: a link that cannot be opened now says why: hidden folder, not text, over 5 MiB, or gone.
- **Flowcharts with Chinese names and no quotes** are drawn in the browser page a **+ Inkmap** link opens, instead of “Cannot render”.
- **DeepSeek Harness**: the button also appears when a reply changed a single file, and after a full path in backticks, spaces included. A picture or PDF named `.md` is refused without using a free open. Runs without a page get the skill too.
- **Antigravity**: without Pro the panel starts with the example instead of spending a free open on a file you did not choose, and it follows a dark system. The installer finds an Antigravity that was never started.
- **VS Code**: ⌘K G / Ctrl+K G also works on a Markdown file selected in the Explorer.
- **Presenting from a split view** puts the spotlight on the node, and messages no longer cover the step buttons.
- Narrow panels show the layout, theme and level names in full. Tooltips name the keys of your system.

## 0.3.61

- **Inkmap inside a Codex or Claude conversation**: without an account, your own first document no longer opens behind a paywall. You get the two full opens as everywhere else, and the paywall that follows has a way back.
- Each map in a conversation stays on its own file: opening another file no longer moves the earlier maps to it or locks them.
- That panel follows a dark app theme.
- **+ Inkmap links** keep working after an extension update, are answered by the newest Inkmap on the computer, and open the system browser from WorkBuddy, CodeBuddy and ZCode too.

## 0.3.60

- **`+ Inkmap` after every Markdown file in a chat, in more apps**: Claude Code, Claude Desktop and Codex now show the same link Cursor, Qoder and Antigravity already had. The Inkmap service tells the AI to add it, so there is nothing to set up.
- **The link opens your browser**: in every app the mind map now opens in the system browser, also where it used to open in the app's own browser tab or side pane.
- **VS Code**: right-click a Markdown file and choose **Show as a Clear Logic Chart** (显示为清晰的逻辑图) to open it in Inkmap. `inkmap install --vscode` also registers the Inkmap service with VS Code's chat, so you can ask it to open a file in Inkmap.
- **DeepSeek Harness on Windows**: a file the AI names with its drive written as `/C:/…`, `/c/…` or `/mnt/c/…` now opens from the button in the conversation, instead of being reported as missing.

## 0.3.59

- **A clearer introduction** in the extension page, the README and every plugin listing: what to do when an AI answer is too long to follow, and how to change tables, flowcharts and images without hunting through the source. The features are the same as in 0.3.58.

## 0.3.58

- **Recommendations look the same everywhere**: one card with an icon, a title and a line of text, in the panel, the account menu and the Pro window. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.

## 0.3.57

- **Pro in mainland China is now ¥29.9**, still a one-time lifetime purchase with a 7-day full refund. The reminders in VS Code and DeepSeek Harness and the installer's notes now name the same price as the payment panel. The price elsewhere ($5 by card) has not changed, and Pro you already bought stays yours.

## 0.3.56

- **Your own files open twice for free**, with every feature; the third opening needs Pro (it was five). Each opening counts, the same file included. Reloading the panel, switching tabs, saving and the built-in demo do not count, and a file you keep open stays usable however long. If you had already used two or more of the earlier five, you get one more.
- **No more countdown**: the account button no longer shows how many free openings are left.
- **A one-time introduction**: the first time you open Inkmap on a computer, a card marked "Promoted" introduces NoteHandoff, our free notes app. One click closes it for good.
- The Pro window is shorter: it no longer links to Inkmap's own page.

## 0.3.55

- **From the demo to your own file**: under the built-in demo, "Open my document" lists the three Markdown files you changed last, one click to open. The demo does not use up a free open.
- **A first open that fails no longer hides the invitation**: it stays, says why the file could not be opened (missing, no permission, too large), and offers to retry.
- The demo and the walkthrough name the buttons as they are called in the editor you are using.
- Signing in now lasts on computers where the plugin cannot write to the home folder, such as inside a sandbox: Pro no longer shows as locked again after you paid or signed in.

## 0.3.54

- **VS Code: the card payment page opens beside the panel**, not over it. Paying no longer hides the Inkmap panel, and the panel is already unlocked when you look back. With two or more editor groups open the page takes a tab as before.
- **Narrow panels**: the refund confirmation ("Confirm full refund") and error messages are no longer cut off, and the toolbar wraps up to 960 px wide so the account button is always whole.

## 0.3.53

- **Antigravity: the refund button works**. "Request 7-day refund" in the account panel was never answered there: the panel stayed greyed out and nothing was refunded. It now refunds and returns to the free plan like everywhere else.
- **A slow card form comes back into the panel**: when the form takes more than 15 seconds to load, the "Pay in your browser" button is offered, and the form now keeps loading and appears as soon as it is ready (it used to be gone for good).
- **Dark panel, dark card form**: in a dark theme the card form is drawn dark instead of as a white slab.
- **Members are no longer given an unpaid order**: an order is prepared ahead of the buy click only once it is known that this account has no Pro.

## 0.3.52

- **The card form is ready when you press buy**: outside mainland China it starts loading as soon as the Pro window or the account panel appears, and it is shown at its full height (it used to be squeezed to a strip showing only the pay button).
- **VS Code and the DeepSeek Harness desktop app: one click to the payment page**. The card form cannot be shown inside these panels, so the buy button opens it directly: in VS Code in the editor's own browser tab, beside the map. No more wait of 15 seconds.
- **Dark editor, dark map**: in a dark VS Code or DeepSeek Harness a document that names no theme is drawn in the dark theme, with or without Pro.
- **VS Code: notifications stay off the map**. The first-run tip, the default-editor question and the Pro reminder no longer cover the map or the Pro window. A narrow side panel wraps the toolbar instead of cutting off the account button.
- **VS Code: open .md files from chat in Inkmap**: the command "Toggle Opening .md Links from Chat in Inkmap" makes a Markdown file clicked in a chat reply open as a map (VS Code 1.120 or later).
- **DeepSeek Harness: one pane, named tabs**. A second file opens as a tab beside the first map instead of in a pane of its own, each tab shows its file name, and the buttons follow the language Harness is set to.

## 0.3.51

- **Restructure sequence and state diagrams on the canvas**: besides changing text, give a participant an alias, add a reply to a message (Tab), reverse it, change its arrow or delete it; give a state a next state (Tab), a transition to another state, or delete it. Each change is written back as Mermaid source.
- **DeepSeek Harness: a "Mind map" button on changed files**: each Markdown file in a turn's changed-files card gets the button. A file that cannot be opened says why and shows its path.
- **DeepSeek Harness: copying works in the panel**, and the hint at the bottom no longer covers the send button in a narrow window.

## 0.3.50

- **The whole map stays in view**: while the panel changes size, the map keeps fitting until you move it yourself.
- **The buy button is always in sight**: the Pro window is shorter, and outside mainland China the card form opens inside it.
- **"+ Inkmap" opens the file it names**: a link in Antigravity no longer opens another document.

## 0.3.49

- **Edit sequence and state diagrams on the canvas**: click a participant, a message, a note or an alt/loop condition in a Mermaid sequence diagram, or a state, a composite state's title or a transition label in a state diagram, and type the new text. It is written back to the Markdown file; IDs and arrows stay as they are. This works in the map and in the diagram viewer.
- **New repository address**: Inkmap's public repository is now `gifts1912/markdown-mindmap-inkmap`. The old address redirects.

## 0.3.47

- **More tools**: the end of the account panel lists other tools from the makers of Inkmap. A click opens the tool's page.
- **An occasional recommendation**: once you have viewed five maps, a small card marked "Promoted" may suggest another of our tools. One click closes it, and its menu turns off every recommendation for good. It never appears while you are editing or presenting, and Inkmap for Claude does not show any.
- **Long words no longer widen the account panel**.

## 0.3.46

- **Opens again in the newest DeepSeek Harness**: with DeepSeek Harness 0.3.0 and the 0.2.3 previews, clicking the welcome example or the Inkmap button next to a Markdown file did nothing. Maps open again, and older versions keep working.
- **The built-in example works in full while free uses remain**: opening it in the browser or pasting a picture into it no longer asks for Pro, and neither takes a free use.
- **Open in browser on Windows without Chrome**: the map opens in the default browser instead of an error box about a missing "chrome".

## 0.3.45

- **Edit flowcharts right on the picture**: click a step, a connection label or a group title in a Mermaid flowchart and type; labels with brackets or quotes and the `@{ label: "…" }` form are written back correctly, decisions are drawn as diamonds, and a change that cannot be drawn is reported instead of being dropped.
- **Nothing typed is lost**: typing on a selected node keeps the first character and replaces its text, pausing in the split Markdown editor no longer drops what follows, and a file changed elsewhere while you type keeps both versions and tells you.
- **Nodes stay where you put them**: a node added or dropped next to a chapter keeps its place when the file is opened again, numbered lists are renumbered after a move, and headings underlined with `===` or `---` are part of the map.
- **Long and broken documents open readable**: a diagram with a mistake no longer leaves the map blank, long documents open folded at a readable size, and a reopened document returns to its zoom and position.
- **VS Code on Linux without a system keyring**: the map no longer stays blank there.
- **Exports**: the exported web page has branches that open and close, tall diagrams are exported whole, and PNG / SVG exports say when folded branches are left out.
- **Pictures and narrow panes**: paste a screenshot while editing any node, and the toolbar wraps in a narrow sidebar so every button stays visible.

## 0.3.44

- **Full-featured Welcome Demo preview**: trying export, presentation mode, dark theme, or any of the 9 layouts on the built-in Welcome Demo now works right away without consuming any of your 5 own-document free sessions (and opening the upgrade card while free uses remain shows your remaining balance instead of an exhausted banner).
- **Paywall return-to-unlocked-document escape hatch**: when a 6th own `.md` file opens the Pro upgrade dialog, a new `← 返回上一份免费体验文档` / `← Back to unlocked file` action lets you step straight back to your active free documents or the built-in Welcome Demo.
- **Sidecar, HiDPI & cross-platform polish**: fixed initial scroll positioning of the upgrade card in narrow Sidecar/MCP panes, auto-flushed pending debounced edits to their originating document before host-initiated file switches (eliminating false unsaved-changes warnings), added native Windows (`Microsoft YaHei UI` / `Cascadia Mono`) and Linux (`Noto Sans CJK SC`) font stacks across the canvas and split Markdown editor, kept top mind-map branches clear of wrapped two-row toolbars at 200% DPI / narrow widths, added a 2-click confirmation guard before signing out of an unbound WeChat Pay Pro device, upgraded link-button contrast to WCAG 2.1 AA in both light and dark themes, fixed mind-map viewport centering after resizing from narrow sidecar to desktop, and kept `Tab` keyboard navigation active across the toolbar when no node is selected.
- **Clearer MCP file validation**: `inkmap_open` now reports explicit file-not-found errors for missing paths and rejects binary payloads renamed to `.md`.

## 0.3.43

- **5 free full-featured sessions on your own Markdown files**: use Inkmap on 5 of your own `.md` / `.markmap.md` documents without signing in (full two-way sync, all 9 layouts, Mermaid diagrams, themes, presentation mode, and PNG/SVG export), with a clear remaining-uses indicator in the top-right toolbar (`免费体验剩余 4/5` / `Free 4/5 left`) while the built-in welcome demo stays unlimited.
- **1-click WeChat Pay QR checkout & auto-account unlock**: clicking Buy Pro in mainland China now displays the ¥19.9 WeChat Pay QR code immediately without an upfront email verification wall, unlocks Pro automatically upon payment, and supports optional post-payment email linking or recovery by WeChat transaction ID (`42000…`).
- **Global $5.0 overseas one-time lifetime buyout & 7-day self-service full refund**: Pro outside mainland China is now a $5.0 one-time lifetime purchase with no recurring subscription and a 7-day self-service full refund right inside the account panel (matching mainland China's ¥19.9 WeChat Pay lifetime license and updated Mac App Store pricing).
- **3-OS Desktop App & Official Product Page in Pro panel**: the Pro upgrade and account panels now highlight standalone macOS, Windows, and Linux Desktop App coverage alongside all 10 AI & IDE clients, with a one-click link to the official product showcase at https://www.zhiyuanv.com/inkmap.html.
- **Public repository & desktop auto-updater feed migrated to `gifts1912/InkMap`**: updated public repository manifests, desktop auto-update feed, and Homebrew Tap (`gifts1912/tap/inkmap`).

## 0.3.42

- **Antigravity App vs. Antigravity IDE `+ Inkmap` routing**: `+ Inkmap` links in standalone Antigravity App (2.x) now open the mind map Sidecar pane directly via `sidecar://inkmap/inkmap/?file=…` (including `SafeContentFrame` query forwarding and `对话产物` / `Artifacts` retention for conversation artifacts), while Antigravity IDE continues using the `~/.inkmap/open.md` custom editor relay with a bilingual fallback guide.
- **Cross-platform outside-workspace plan & artifact opening**: fixed opening and switching back to plan and conversation artifacts outside the workspace (`~/.cursor/plans/*.md`, `~/.claude/plans/*.md`, `~/.gemini/antigravity/brain/<id>/*.md`) across Cursor 3.x Glass, Claude Desktop, Claude Code, and OpenAI Codex MCP panels, plus relative `.md` link resolution in DeepSeek Harness previews and symlinked local image asset loading.
- **Mainland China lifetime buyout & self-service refund**: Pro in mainland China is now a ¥19.9 one-time lifetime purchase via WeChat Pay with a 7-day self-service full refund ($19.9 / year with a 7-day free trial elsewhere).

## 0.3.41

- **Domestic edition detection for any Chinese OS language**: system language detection now selects Domestic (¥3.9 / month, WeChat Pay) whenever Chinese appears anywhere in the OS preferred language list (macOS `AppleLanguages`, Windows `User Profile\Languages` / `LocaleName`, Linux `LANGUAGE`), even when not the primary language, with `navigator.languages` fallback in client scripts.
- **NoteRecall cross-promotion**: replaced the paywall and account panel bundle link with NoteRecall (`https://www.zhiyuanv.com/noterecall.html`).

## 0.3.40

- **Pro is now a subscription**: ¥3.9 / month through WeChat Pay in mainland China, $19.9 / year by card elsewhere, renewed automatically. First-time subscribers get a 7-day free trial: nothing is charged when you sign the contract or enter a card, the first payment is taken 7 days later, and cancelling during the trial costs nothing. Cancel any time; access lasts to the end of the paid period.
- The trial that needed no account is gone: without Pro you can use the built-in demo map; opening and editing your own Markdown needs Pro.
- The one-time purchase is no longer sold. Earlier one-time purchases remain valid forever. The Mac App Store edition stays a one-time Apple purchase.

## 0.3.39

- Selecting every node and then pressing Enter or Tab leaves the file unchanged and asks to pick one node.

## 0.3.38

- Store listings now share one source (`listing.json`): the title "Markdown Mindmap · Inkmap", core capabilities, and the same search keywords on every host.
- Entry points are easier to find in DeepSeek Harness, Antigravity and Cursor.
- A failed store submission no longer stops the rest of the release. The Mac App Store icon is 1024px.

## 0.3.37

- **DeepSeek Harness: just ask for a mind map**: Inkmap now registers a skill with Harness. Ask for a mind map, outline, flowchart or architecture diagram (or type `/inkmap`) and the agent writes the Markdown file and hands it over; one click opens it as an editable map.
- **DeepSeek Harness: clearer entry points**: the button beside a `.md` file now reads "Mind map" instead of "+ Inkmap". Closing the welcome prompt on an empty screen, or trying the demo, no longer hides the offer for your own files.
- **Gentler trial-expiry reminder**: in DeepSeek Harness and VS Code / Cursor the reminder now comes back at most every 3 days instead of being silenced for good after one view, with a "Don't remind" button to turn it off.
- Anonymous usage counts in DeepSeek Harness now include which entry point opened a map (see the licence).

## 0.3.36

- **A home page of its own**: the project page and desktop download links now point to https://www.zhiyuanv.com/inkmap.html.

## 0.3.35

- **DeepSeek Harness: Open Outside-Workspace & Built-In `app.asar` Skill Markdown Files**: Clicking `+ Inkmap` (or the preview toolbar button) on local Markdown files outside the current workspace—including `~/...` home-abbreviated paths, `/tmp/...` deliverables, and built-in DeepSeek Harness preset skills inside Electron `app.asar`—now opens their interactive mind map cleanly instead of showing a workspace-only error. Read-only archive files load in an interactive in-memory session (avoiding `ENOTDIR` / `EROFS`), while directory listings remain strictly confined to the active workspace and truncated ellipsis labels or escaping symlinks remain blocked.
- **Google Antigravity Marketplace & Multi-Directory Release Alignment**: Added native `.antigravity-plugin/plugin.json` v1 schema manifest and root `mcp_config.json` to the public plugin repository (`agy plugin validate` zero-warning compliant) alongside version-synced WorkBuddy Connector, WorkBuddy Skill, and Qoder single-skill archives.

## 0.3.34

- **Antigravity: `+ Inkmap` Opens the Mind Map, Not the Artifact Preview**: Clicking `+ Inkmap` after a conversation artifact (`walkthrough.md`, `implementation_plan.md`) in Antigravity IDE now opens the Inkmap mind map instead of Antigravity's built-in Markdown preview. Links route through a local relay file (`~/.inkmap/open.md?path=…`), and Inkmap's toolbar button, shortcut and "Reopen Editor With" now work on Antigravity artifact preview tabs too, always editing the real file on disk.
- **DeepSeek Harness: Quick-Open in the Real File Tree**: The "Map" button now appears on `.md` rows of Harness's workspace file tree, `+ Inkmap` also appears on multi-file links in tool steps, and no button is added inside the message composer or on home-abbreviated paths outside the workspace.
- **Fixed: Installing Inkmap Could Stop a Fresh DeepSeek Harness from Starting**: Adding the Inkmap plugin index to a new Harness profile no longer leaves an invalid `cordis.patch.yml`.

## 0.3.33

- **Instant DeepSeek Harness Welcome Pill on Launch**: Fixed the first-run welcome pill in DeepSeek Harness so new users can open the interactive starter mind map in 1 click right from the home screen before opening any conversation session.
- **Accurate Open & Edit Session Telemetry**: Separated built-in starter demo opens (`demo_open`) from real Markdown file opens (`doc_open`), deduplicated repeated panel reloads on the same document, and coalesced rapid 400ms auto-saves into clean editing sessions across VS Code, Cursor, DeepSeek Harness, MCP App, and Antigravity.

## 0.3.32

- **Zero-File Interactive Welcome Demo Across Hosts**: Added a 1-click interactive welcome mind map (with editable GFM spreadsheet table and Mermaid flowchart) in empty workspaces, DeepSeek Harness right sidebar, MCP App / Codex, and VS Code so you can try Inkmap in 10 seconds with zero `.md` setup.
- **Personalized Trial-Expiry Value Recap & Contextual Upgrade**: Added local usage recap (`opens` & `edits`) to the Pro upgrade card and account panel, plus gentle trial-ending / expired status bar cues and region-isolated lifetime pricing (`¥29.9` / `$15`).

## 0.3.31

- **Claude Directory Policy Compliance**: Scoped `packages/claude-plugin/` to a pure CommonMark & Mermaid authoring skill linking to `zhiyuanv.com/inkmap.html` without undeclared local MCP server commands (`DP_TAG_BOUNCE` compliance).

## 0.3.30

- **Claude Directory Listing & Package Compliance**: Synced `displayName` (`Markdown Mindmap · Inkmap`) across Claude plugin manifests, scoped `packages/claude-plugin/LICENSE.md` to the zero-telemetry pure-Markdown Claude Skill package, and re-encoded `icon-512.png` to eliminate false-positive binary string matches during directory scans.

## 0.3.29

- **Fixed: Repeated "Inkmap Pro Is Active" Toast on Every Open**: Opening a Markdown mind map while already signed in to Inkmap Pro no longer pops up the Pro activation toast every time; the notice now appears only when Pro is newly unlocked or explicitly restored.

## 0.3.28

- **Get Started Walkthrough & Section CodeLenses**: A three-step Get Started walkthrough in VS Code and Cursor, and CodeLenses above every Markdown table and Mermaid diagram that open Inkmap right at that section (edit the table like a spreadsheet, or the flowchart on the canvas).
- **Inkmap as the Default .md Editor, Only If You Want It**: New commands to make Inkmap the default editor for `.md` files and to restore the text editor; they change only your user settings, never copy one workspace's settings into another, and tell you when a workspace setting takes precedence. After you have opened a few maps, Inkmap offers this once.
- **Optional Auto Side-by-Side**: Turn on `inkmap.autoOpenToSide` (or run "Toggle Auto-Open Mind Map Beside Markdown") to show the map beside every Markdown file you open. It skips diff views and leaves a file alone once you close its map.
- **Opening from the Markdown Preview Picks the Right File**: Opening Inkmap from VS Code's Markdown preview now asks the Markdown extension which file the preview shows, so a `README.md` in another folder is never opened by mistake.
- **New Shortcut `Ctrl+K G` / `⌘K G`**: Opens the current Markdown file in Inkmap; the old `Ctrl+Alt+M` clashed with AltGr typing on European Windows keyboards.

## 0.3.27

- **Pro Accounts Stay Signed In**: A signed-in session now lasts 30 days from its last use instead of 30 days from sign-in, and if the server briefly rejects a session while you were recently verified as Pro, Inkmap keeps Pro and asks you to sign in again instead of locking you out.
- **WeChat QR Refresh & Account Switching Fixes**: Refreshing an expired WeChat QR code restarts the purchase instead of doing nothing, starting a purchase while signed in no longer signs other editors out if you abandon it, and switching accounts never carries the previous account's Pro over.
- **Mac App Store: Refunds Honoured**: The Mac App Store build now takes StoreKit 2 as the source of truth, so a refunded or revoked purchase ends Pro on every device.

## 0.3.26

- **Accurate Open & Edit Telemetry Across All Layouts**: Opening a Markdown document via AI editor/Sidecar bridges now records a single `doc_open` event from the rendering view instead of double-counting across the bridge, while counting every layout (`logicalStructure`, `mindMap`, `organizationStructure`, `timeline`, `fishbone`), spreadsheet table edit, and on-canvas Mermaid flowchart edit uniformly.

## 0.3.25

- **Spreadsheet-Style Markdown Table Editing & Direct On-Canvas Flowchart Editing**: Click or double-click any cell in a rendered GFM Markdown table on the canvas to edit cells in place, navigate with `Tab` / `Enter` / Arrow keys, and add or remove rows and columns without opening raw pipe syntax; click any Mermaid flowchart node, edge, or group title directly on the canvas to rename, connect, or add downstream steps in real time.
- **Logical Structure Default Layout, Dark Host CSS Isolation & Layout Race Fix**: Defaulted new documents to the left-to-right Logical Structure layout, fixed macOS `⌘V` paste and `+ Inkmap` document links across Antigravity IDE, Cursor, and DeepSeek Harness, isolated inline `code` colors against dark IDE webview styles, and eliminated ghost connector paths during concurrent layout redraws.

## 0.3.24

- **Fixed: "Open with Inkmap" Reported as Failed in Claude and Other AI Chats**: In a workspace with many Markdown files, the result of opening a file was larger than the chat host accepts, so the AI was told the call had failed even though the mind map opened. The result is now a short confirmation, and the mind map panel loads the document and the file list itself.

## 0.3.23

- **Redesigned Floating Glass Toolbar Across All Clients**: Upgraded the top toolbar across the browser editor, desktop app, VS Code, Cursor, DeepSeek Harness, Antigravity, Claude, Codex and WorkBuddy to a centered frosted-glass island with recessed segmented view/history controls (`[◫ Split | 📄 Source]`, `[↶ | ↷]`), icon-adorned layout & expand pills, a live theme color swatch dot, and a balanced two-deck responsive header for compact side panes with zero overlapping controls or orphan dividers.
- **Improved Store Search Discovery & Polite Review Snoozing**: Expanded high-intent English and Chinese search keywords on VS Code Marketplace and Open VSX, added the **Inkmap: Rate Inkmap 5 Stars ⭐** command, and fixed premature one-shot silencing of the review prompt so choosing "Later" politely snoozes instead of permanently locking out future reminders.
- **DeepSeek Harness `dsh-markdown-mindmap` Alias & CI Provenance Hardening**: Added the `dsh-markdown-mindmap` npm & GitHub Release package for `"markdown"` keyword discovery in DeepSeek Harness, with per-package Sigstore provenance publishing and full parity checks.

## 0.3.22

- **Refined 3-Word Store Title & Pure Per-Language Summaries**: Streamlined the extension title to `Markdown Mindmap · Inkmap` (`Markdown 思维导图 · Inkmap`) with dedicated single-language English and Chinese summaries across all platforms for cleaner readability and higher `"markdown"` / `"mindmap"` search relevance.

## 0.3.21

- **Unified AI-First Title & Store Guides Across All Platforms**: Updated the display name (`Markdown AI Mind Map — Inkmap` / `Markdown AI 思维导图 — Inkmap`), summary, search tags and introduction pages across VS Code, Open VSX, npm, Claude, Codex, Antigravity, Qoder and DeepSeek Harness to spotlight turning long, complex AI-generated Markdown outlines into clear, editable mind maps and visual Mermaid flowcharts.

## 0.3.20

- **Fixed: Overlapping Nodes After Switching Back to the Map**: When the map was in a background tab (a side pane tab, an editor tab behind the text editor, a collapsed panel) and the document changed or another file was opened, the nodes shrank to tiny boxes with their text piling up on top of each other. The map is now drawn again at its real size as soon as it is shown, including Mermaid diagrams that could not be drawn while hidden.
- **Fixed: Wrong Zoom After Switching Back**: A "fit to window" asked for while the map was hidden (after opening a file or resizing the pane) used to size the view to the collapsed nodes; it now happens once the map is shown.
- **Fixed: Cursor Sync While the Map Is Hidden**: Moving the cursor in the Markdown while the map's tab is hidden now selects and centres that node once the map is shown, instead of leaving nothing selected.
- **Fixed: Saved Zoom Lost in a Background Pane**: A file opened while its pane was hidden now keeps the zoom and position it was saved with, and no longer stores a wrong view while hidden.
- **Exports and presentations** started right after switching back wait until the map has been redrawn.

## 0.3.19

- **Paste and Drop Pictures**: Paste a screenshot onto a selected node to add it as a child node, paste into the node editor or a Markdown source box to insert it at the cursor, or drag a picture file onto a node. Each picture is saved as a file in `<document name>.assets/` next to your Markdown and linked by a relative path (PNG, JPG, GIF or WebP, up to 10 MB; existing files are never replaced). Available in VS Code, Cursor and compatible editors, DeepSeek Harness, the browser editor and the desktop app.
- **Fixed: Pasted Pictures Were Lost**: A picture pasted onto a node used to appear in the map without being written to the Markdown, so it disappeared when the file was reopened. In the Claude, Codex, Antigravity and WorkBuddy panels, which cannot write files beside the document, Inkmap now says so instead.
- **Desktop App for Windows, macOS and Linux**: Download it from [zhiyuanv.com](https://zhiyuanv.com/software.html#desktop) to open Markdown files as mind maps without an editor.
- **Desktop Fixes**: A second Open command no longer queues another file dialog behind the first (which made Cancel look unresponsive), maximised windows are restored correctly, and a new window never covers a small screen.

## 0.3.18

- **A One-Time Invitation to Support Inkmap on Every Client**: After a few documents have been opened and edited, DeepSeek Harness, Qoder, the browser editor, WorkBuddy and the Claude, Codex and Antigravity panels show a small corner card once, asking for a GitHub star. It never blocks editing. VS Code and its forks keep their existing store review prompt.
- **Qoder Plugin**: The package now ships a README with requirements, usage, trial and network notes.

## 0.3.17

- **Edit Flowcharts Directly in the Diagram Viewer**: Click any flowchart node, line or subgraph title to edit it in place — rename, add a next node (`Tab`), add a standalone node, connect two nodes, change the shape, add or remove text on a line, delete, with undo / redo. Every change is written back to the Mermaid block in the Markdown; the source pane no longer pops open on a click (it stays available from the toolbar).
- **Smoother Typing Next to Diagrams**: Editing the Markdown while the diagram viewer is open no longer stutters, the open viewer now follows edits made in the Markdown, and a diagram is redrawn only after a short pause while you type inside its `mermaid` block.
- **Mind Map Layout by Default**: A document that has not chosen a layout opens as a mind map with branches on both sides; documents with a chosen layout are unchanged.
- **Two-Way Sync Fixes**: An outside change is no longer overwritten by stale text in the Markdown pane or wrongly marked as saved; the save status recovers after an undo; `⌘S` no longer reports "Saved" when the save failed. Shortcut labels read `Ctrl` / `Shift` on Windows and Linux.
- **Account & Payment**: A paid account keeps Pro for 7 days while the billing server cannot be reached; an in-plugin payment in progress is no longer interrupted by another Inkmap client on the same computer; the end-of-trial sign-in form can no longer be dismissed with `Esc`.
- **Installer**: `inkmap install` now detects VS Code, Trae, Windsurf and VSCodium as well, and keeps the permissions and symlinks of the client configuration files it updates. Antigravity lists Inkmap once instead of twice.
- **Hardening**: `<style>` and `<form>` in a Markdown file can no longer restyle the editor; "Open in Browser" no longer hangs on Linux; the MCP server exits when its client disconnects.

## 0.3.16

- **DeepSeek Harness Visibility & Linux Host Fix**: Upgraded the Markdown toolbar button to a high-contrast `Inkmap 思维导图` / `Inkmap Mind Map` pill for instant discoverability, and allowed wildcard (`0.0.0.0` / `::`) local server binds on Linux/WSL/Docker while still strictly enforcing loopback client connections.

## 0.3.13

- **Streamlined Extension Display Title**: Refined Marketplace & Open VSX display title (`Inkmap — Markdown Mindmap & Markmap 思维导图`) for cleaner tab/sidebar readability and higher search relevance.

## 0.3.12

- **Top-of-Document Markdown CodeLens Quick Actions**: Added non-intrusive `⇄ Open as Inkmap Mind Map | Open in Browser` (`⇄ 用 Inkmap 思维导图打开 | 浏览器全屏打开`) CodeLens buttons at line 1 of every `.md` file so newly installed users can open a side-by-side editable mind map or full-screen browser canvas in a single click (configurable via `inkmap.codeLens`).

## 0.3.11

- **DeepSeek Harness Setup Now Asks First**: The extension no longer edits DeepSeek Harness's desktop profile or runs `dsh plugin add` on its own at startup. The first time it finds DeepSeek Harness without the Inkmap plugin, it asks once (Install / No thanks) and remembers the answer; the new **Inkmap: Install in DeepSeek Harness** command installs it at any time.
- **Fewer Steps to Sign In & Pay**: The email field is prefilled with the last address used on this computer. On Claude, Codex and Antigravity panels, the end-of-trial screen opens the email form directly, and paying from the email unlocks Pro automatically without typing the code — even when the email is opened late, an earlier email is used, or the code was entered before paying.
- **Markdown Round-Trip Fixes**: Front matter with non-ASCII or spaced keys (such as `标题:` or `Last Modified:`) is recognized; quoted titles round-trip; a lone `-` or `2024.` line no longer splits a paragraph; a code fence left open in a node no longer swallows the nodes after it; UTF-8 BOM and CRLF files are written back unchanged.
- **Mermaid & Editing Fixes**: "Edit diagram" selects the right Mermaid block even when other code blocks contain Mermaid samples; an invalid diagram is no longer re-rendered on every keystroke; braces inside quoted flowchart labels are kept; switching files with an unsaved edit now says that the edit was not written.
- **Browser Editor Hardening**: "Open in Browser" only answers its own loopback or VS Code port-forwarded address and same-origin writes (blocking DNS rebinding), opens symlinked files as the same document, and also serves `.avif`, `.bmp` and `.ico` images.

## 0.3.10

- **Studio Animated GIF Walkthroughs & Upgraded Visual Usage Guide**: Replaced static Marketplace & repository screenshots with three annotated animated GIF demos (real-time Markdown ⇄ Mindmap line sync & `Tab` write-back, inline Mermaid flowchart & KaTeX `⌘E` live source editing, and 9 layouts + Dusk dark theme + fullscreen spotlight presentation) alongside a streamlined 3-second quick-start and shortcut cheat sheet.

## 0.3.9

- **First-Run Markdown Onboarding & Multi-Host Activation Funnel**: Added a one-time side-by-side mind map quick-open tip when opening a Markdown file for the first time, plus accurate activation funnel & host detection across VS Code, Cursor, Trae, Windsurf, Qoder, DeepSeek Harness, and MCP clients.
- **Store Listing Animated Demo & `Mindmap` Search Ranking**: Added animated two-way Markdown & Mermaid showcase GIFs, live browser playground link (`zhiyuanv.com/inkmap.html`), and exact `Mindmap` title indexing across VS Code Marketplace and Open VSX.

## 0.3.8

- **Redesigned Brand Icon**: Crafted a clean, high-contrast Aurora Mind Tree squircle icon (`icon.svg` / `icon.png`) and browser tab favicon, sharp from 16×16 IDE tab pills up to 400×400 Marketplace banners.
- **Unified "Open in Browser" (`浏览器打开`) Toolbar Action**: Added a one-click full-screen browser launch button across VS Code, Cursor, Antigravity Sidecar, DeepSeek Harness, Qoder, Claude, and Codex with live two-way file sync (automatically hidden when already inside a standalone browser window).
- **Antigravity One-Click Mind Map Pill & Rich Markdown Rendering**: Added automatic `sidecar://inkmap/inkmap/` entrypoint rules, lossless horizontal-rule (`---`) & unindented fenced block round-tripping, formatted nested ```` ```markdown ```` cards, CJK punctuation-flanked bold (`**“...”**`), and automatic line wrapping inside code blocks.

## 0.3.7

- **Interactive Standalone HTML Export & Store ASO**: Added zero-dependency interactive HTML export (`exportAs("html")`), trial PNG/SVG watermark (removed automatically for Pro), and `AI` / `Notebooks` Marketplace categories.

## 0.3.6

- **Multi-Platform Marketplace Search & Discovery Optimization**: Added bilingual search titles, descriptions, and enriched keyword coverage across Open VSX (Cursor, Trae, Windsurf), VS Code Marketplace, Official MCP Registry (`server.json`), Antigravity, Claude, Codex, Qoder, and DeepSeek Harness plugin catalogs.

## 0.3.5

- **Decoupled Category 1 vs. Category 2 Verification Emails**: In-plugin direct checkout emails (Category 1) now show only the 6-digit verification code and Pro perks overview with zero external jump buttons; Category 2 emails include a device-bound Magic Link that automatically signs in the open plugin window without manual code entry and syncs Pro access upon 1-step payment.
- **OS-Level Language & Timezone Detection**: Domestic (`¥29.9`) vs. Overseas (`$15`) edition routing now strictly reads the computer's OS system language and OS timezone (`detectOsLocale`), ignoring IDE/client UI language overrides (`vscode.env.language`), and removes legacy Command Palette browser-redirect commands.

## 0.3.4

- **Streamlined Two-Category Account & Payment UX**:
  - **Category 1 (In-Plugin Direct Checkout)**: VS Code, Cursor, DeepSeek Harness, Qoder, and Browser IDE display payment directly inside the plugin (WeChat Pay QR **¥29.9** for Domestic edition, Card Checkout **\$15** for Overseas edition) with zero redundant browser links or popups.
  - **Category 2 (Inline Email Sign-In + Email Checkout Link)**: OpenAI Codex, Claude Desktop, Claude Code, and Google Antigravity share the unified MCP App codebase and inline 6-digit email verification (auto-verifies immediately on the 6th digit).
- **Strict Domestic (`¥29.9`) vs. Overseas (`$15`) Edition Separation**: Automatic detection by system timezone (`Asia/Shanghai`, etc.) or language (`zh*`) with zero cross-currency leakage across UI and verification emails, plus complete multi-client Pro perks coverage (`Cursor`, `VS Code`, `DeepSeek Harness`, `Qoder`, `WorkBuddy`, `Claude`, `Codex`, `Antigravity`, `Trae`).

## 0.3.3

- **DeepSeek Harness Inline Pro Purchase & Email Verification**: Enabled inline WeChat Pay QR checkout, inline email verification sign-in, and official web checkout links directly inside the DeepSeek Harness sidebar (`dsh-inkmap`).

## 0.3.2

- **DeepSeek Harness Full Integration (`dsh-inkmap`)**: Upgraded the DeepSeek Harness sidebar plugin with the full 3-column workspace controls (Project Explorer + Live Markdown Split Pane + Mind Map), localized Chinese/English plugin metadata & details, automatic cross-client installation from VS Code / Cursor / `inkmap-mcp install`, and official plugin index support (`https://zhiyuanv.com/dsh-index.json`).

## 0.3.1

- **Explicit Save Shortcut (`⌘S` / `Ctrl+S`)**: Intercept `⌘S` / `Ctrl+S` in the capture phase to prevent the browser's "Save Page As" dialog, immediately commit any active inline or Markdown edits, flush the file save to disk, and display a confirmation toast (`已保存 · <filename>`).

## 0.3.0

- **Cursor Right-Pane Instant Preview**: Opening a Markdown mind map via MCP App in Cursor now instructs the agent to auto-open the right-side Browser Preview (`browser_navigate` with `side: true`) on the same turn, and renders a direct clickable preview link on the compact banner so clicking **Open in Right Pane** opens the preview immediately without sending an extra chat prompt.
- **Full Mind Map Keyboard Shortcuts**: Moved mind map shortcut dispatch (`Tab`, `Enter`, `⇧Tab`, `⌘↑` / `⌘↓`, `⌘E`, `⇧/`, `⌫`, `⌘Z` / `⌘⇧Z`, `F2`, and direct typing) to the `window` capture phase so shortcuts work reliably inside Cursor BrowserView without focus-stealing from the left Markdown pane.
- **One-Click Email Magic-Link Checkout & 10-Minute Code Validity**: Clicking the purchase button in verification emails now pre-verifies the recipient email and jumps straight to Step 2 payment with a unified 10-minute verification window.

## 0.2.9

- Unified Email verification code registration & sign-in for both domestic and international users, plus automatic language/timezone detection (`zh` / `Asia/Shanghai`).
- Docked 3-column Browser IDE Workspace (Project File Tree + Live Markdown Split Pane with line numbers & active line highlight + Mind Map) with two-way line-to-node selection sync and complete node context menu shortcuts (`Tab`, `Enter`, `⇧Tab`, `⌘↑`, `⌘↓`, `⌫`).
- Redesigned account & membership popover with direct links to official pricing & web checkout (`zhiyuanv.com/software.html`), on-screen presentation playback controls (`Prev / Next / Exit`), and Cursor 3.30 Glass editor bridge support.

## 0.2.4

- Inline WeChat Pay checkout and phone verification directly inside the account popover, unlocking Pro automatically upon payment.
- Simplified top-right account button (avatar + compact membership badge) and expanded Pro lifetime perks overview.
- Automatically refresh Pro access after sign-in; browser sign-in remains available as an explicit alternative.

## 0.2.3

- Simplify the connected account display and add an English / Chinese language selector to the map and Pro dialog.
- Cursor: select a node and click **Add to Chat** at its top-right corner, or use the node's right-click menu, to send its Markdown lines to the chat.
- Restore Inkmap Pro across supported editors with a Yunfan account.

## 0.2.2

- Simplify the upgrade dialog by hiding the account row until an account is connected.

## 0.2.0

- 7-day free trial with all features. Continued use requires Pro. Pro is a one-time purchase through Yunfan, with all future updates included. Sign in to purchase or restore access.
- Pro: no ads, editing in Chrome, PNG / SVG export, 7 extra layouts, 3 extra themes, find and replace, presentation mode.
- Find nodes in the map (`⌘F` / `Ctrl+F`).
- Layout and theme are saved in the document's front matter.
- English and Chinese interface, following the editor's display language.
- Compact toolbar: expand-to-level menu and icon buttons for undo and redo.

## 0.1.1

- **Open as Inkmap** in the explorer, editor and tab context menus.
- Expand everything under the selected node (`Shift+/`, context menu or toolbar).

## 0.1.0

- Mind map beside the editor, linked to the Markdown cursor both ways.
- Mind map in the browser, written back to the editor's document.
