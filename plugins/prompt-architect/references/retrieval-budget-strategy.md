# Anti-Deep-Read & Layered Retrieval Strategy (防深度读取与分层检索策略)

This protocol governs how `prompt-architect` inspects external MCP tools, plugins, design canvases, knowledge bases, online docs, API platforms, and local files **during prompt generation**. Its goal is to keep prompt drafting ultra-lean on context tokens while ensuring the downstream execution agent receives either **distilled base context** (for small sources) or **high-precision deep-retrieval & decision instructions** (for large/numerous sources).

---

## 1. Core Rationale: Context Router vs. Execution Worker

`prompt-architect` is a **Context Router & Prompt Architect**, not the downstream execution worker:
- Deep-reading a MasterGo/Figma DSL tree, pulling 10 sheets from Tencent Docs/Notion/Confluence, dumping an entire Apifox/OpenAPI spec, or reading dozens of local files during prompt drafting burns **30k–150k+ tokens** before implementation even starts.
- Worse, pasting truncated or paraphrased chunks of huge sources into a prompt introduces staleness and loss of fidelity—forcing the downstream agent to re-read them anyway.
- **Golden Rule**: **Size-check / probe lightly first; summarize only what is genuinely small and few; delegate everything large, numerous, or payload-heavy to the downstream execution agent via structured retrieval + decision instructions.**

---

## 2. Two-Tier Source Triage Matrix (`Tier S` vs. `Tier L`)

Before invoking any file reader, plugin, or MCP tool on a user-referenced resource, classify it into one of two tiers:

| Tier | Quantitative Signals & Resource Types | `prompt-architect` Action (Prompt Phase) | What Goes Into the Generated Prompt |
|------|---------------------------------------|------------------------------------------|-------------------------------------|
| **`Tier S` — Small & Focused (`小而少 · 直读提炼`)** | - `<= 3` plain-text local files (`.md`, `.json`, `.yaml`, `.ts`, `.py`, etc.) **AND** total `<= ~300` lines (or `<= ~15 KB`).<br>- A single short online doc/page (`<= ~15 KB`) or single small table/sheet (`<= ~50` rows).<br>- `1–2` specific, concise API endpoint schemas.<br>- User-pasted short text, snippet, or single-screen log. | **Direct Lightweight Read & Distill**: Read the target content directly, extract only task-relevant facts, field contracts, rules, and constraints. | **Base Context Summary (`轻量基础上下文摘要`)**: Embed the distilled key facts directly in the prompt so the downstream agent starts immediately without redundant reads. |
| **`Tier L` — Large / Numerous / Heavy MCP (`大或多 · 禁深读委派`)** | - **Any UI Design File / Canvas MCP**: MasterGo, Figma, Pen, Sketch, Pixso (DSL, layer trees, CSS/D2C, rendered images, SVG exports).<br>- **Knowledge Bases & Multi-Page Wikis**: Notion spaces, Confluence, Feishu/Lark Wiki, Yuque, multi-sheet or large Tencent Docs.<br>- **Full API / Protocol Specs**: Apifox projects/modules, full OpenAPI/Swagger JSON/YAML, Postman collections (`> 2` endpoints).<br>- **Heavy/Binary or Multi-File Local Sources**: PDFs, DOCX, XLSX, folders with `> 3` files, single files `> ~300` lines / `> ~15 KB`, or whole codebases. | **Hard Stop on Deep Read**: **FORBIDDEN** from calling heavy-payload MCP/plugin tools or reading full files. Perform **0 tool calls** if the user already provided URL/path/IDs; otherwise perform **at most 1 lightweight metadata/index probe** (directory listing, file size/line count, page/sheet title list, URL/ID parse). | **Retrieval Delegation & Decision Block (`下游深度检索与任务决策指引`)**: Embed exact resource locators + stepwise progressive retrieval instructions + extraction focus + task-driven decision rules so the **downstream agent** deep-reads on demand and decides implementation details directly from the source of truth. |

### Default-Safe Rule & Prompt-Phase Tool Budget Cap (`未知体量默认兜底 + 工具预算硬顶`)
1. **Unknown Size = Treat as `Tier L` First**: Never pull full content "just to see how big it is." Check size/line-count/metadata index first (or rely directly on the URL/path/ID the user gave).
2. **Design MCP = Always `Tier L`**: Never call `getDsl`, `getD2c`, `renderLayers`, `getComponentGenerator`, `extractSvg`, `downloadExportAssets`, or deep recursive `getPageLayers` during prompt drafting.
3. **Hard Tool Cap (`<= 3` Lightweight Probes)**: After mounting host memory (`index.md` + 1 project file), spend at most **3 lightweight probe/read calls** in total during prompt drafting.
4. **Immediate Abort on Truncation (`遇截断即止损`)**: If any single read/MCP call returns a truncated response, pagination cursor, `> ~15 KB` payload, or `> 3` matching docs/sheets, **stop immediately**—do NOT paginate, fetch remaining chunks, or inspect additional nodes. Promote that resource to `Tier L` and delegate it.

---

## 3. Resource-Type Playbooks (`分类型防深读执行细则`)

### A. UI Design Canvases & Design MCP (`MasterGo / Figma / Pen / Sketch`)
- **Always `Tier L`**.
- **Forbidden in `prompt-architect`**: Calling `mcp__getDsl`, `mcp__getD2c`, `mcp__renderLayers`, `mcp__getPageLayers` (deep), `mcp__extractSvg`, `mcp__downloadExportAssets`, or Figma `get_file` / node-tree dumps.
- **Allowed in `prompt-architect`**:
  - Prefer **0 MCP calls**: Extract the exact design URL, `fileId`, `layerId`, or page/section name directly from the user's message or host memory (`projects/<name>.md`).
  - Only if the user provided a bare link with ambiguous target screens and needs `D-xx` confirmation, call **at most 1** ultra-light metadata/section-index tool (e.g., `getMeta` or `getDesignSections`) to list section names—stop immediately afterward.
- **Delegate to Downstream Agent**: Instruct the downstream agent to inspect target layers progressively (`getMeta`/`getPageLayers` -> `getDsl`/`getD2c` on target components only -> `downloadExportAssets` only for missing icons), map design tokens to existing team UI components first, and decide layout/state details from the live canvas.

### B. Knowledge Bases & Online Docs (`Tencent Docs / Notion / Feishu / Confluence / Yuque`)
- **Probe Before Fetch**:
  - If the user already provides a clear URL + section/sheet scope (or refers to an entire knowledge base/wiki): prefer **0 MCP calls** and treat as `Tier L`.
  - If scope/size is unclear: call **at most 1** index/resolve tool (e.g., `docs_resolve` / `docs_list_sheets` / wiki title search).
  - Fetch content directly **only** if the index confirms a single tiny doc/sheet (`<= ~15 KB` / `<= ~50` rows) -> summarize as `Tier S`.
  - If multiple sheets, multiple pages, long PRD, or full knowledge base -> stop immediately (`Tier L`) and delegate with exact doc URL, `file_id`, relevant `sheet_id`/chapter titles, and search keywords.

### C. API Platforms & Specs (`Apifox / OpenAPI / Swagger / Postman`)
- **Forbidden in `prompt-architect`**: Exporting full OpenAPI JSON/YAML, listing dozens of endpoints with full schemas, or crawling an entire Apifox project.
- **Tier S Exception**: Only when the user asks about `1–2` specific tiny endpoints whose schema fits cleanly in a brief contract summary.
- **Tier L Default**: Pass the Apifox Project ID / branch / module tag / endpoint path prefix (or local OpenAPI file path) to the downstream agent, instructing it to retrieve only the endpoints needed for the current module and resolve exact field types/error codes directly from the spec.

### D. Local Files, Folders, PDFs & Codebases
- **Check Size & Count First**: Use shallow `ls` / filename match / file size or line-count check before reading content.
- **Tier S (`<= 3` files AND total `<= ~300` lines / `<= ~15 KB`)**: Read directly and extract a crisp summary (key interfaces, constants, rules, or bug context).
- **Tier L (`> 3` files, single file `> ~300` lines / `> ~15 KB`, PDF/DOCX/XLSX, or multi-module repo)**: Do NOT read full contents or extract full PDF text during prompt drafting. Record exact file/folder paths (and relevant section/symbol keywords if known) and delegate targeted reading (`grep` headings/symbols -> read matched slices only) to the downstream agent.

---

## 4. Reusable Prompt Templates (`嵌入最终提示词的标准区块`)

### Template 1: For `Tier S` Sources (`轻量基础上下文摘要`)
Use when target files/docs are small and few—embed distilled facts directly so the downstream agent does not waste a turn re-reading trivial inputs:

```markdown
### 轻量基础上下文摘要（已从源文档提炼）
- **来源**：`[精确文件路径 / 短文档链接]`（共 N 个小文件，已直读提炼核心契约）
- **核心事实与契约**：
  - `[字段/配置/规则 1]`：`[精确值、类型或约束]`
  - `[字段/配置/规则 2]`：`[精确值、类型或约束]`
- **补充说明**：如实现过程中需核对原文细节，仅回看上述精确路径即可。
```

### Template 2: For `Tier L` Sources (`下游深度检索与任务决策指引`)
Use when design files, knowledge bases, multi-sheet docs, PDFs, or large file sets are involved—hand exact locators + retrieval order + decision authority to the downstream execution agent:

```markdown
### 下游深度检索与任务决策指引（大源按需深读，禁止盲目全量拉取）
- **资源精确锚点**：
  - `[资源名称，如 MasterGo 设计稿 / 腾讯文档 PRD / 本地 docs 目录]`：`[精确 URL / file_id / layer_id / 本地路径 / MCP 服务名]`
- **渐进式检索顺序**：
  1. 先查索引/目录/元数据（如 `getMeta`/`getPageLayers`、`docs_list_sheets`、目录标题或关键词 `grep`），定位与本次任务直接相关的 `[目标画板 / 章节 / 接口分组 / 文件]`；
  2. 仅对命中的局部节点/章节/文件执行深度读取（如 `getDsl`/`getD2c`、读取指定 sheet 或切片行），跳过与本次范围无关的页面与历史归档。
- **重点提取维度**：`[如：布局间距与色值 Token、交互状态机、接口入参/出参及错误码、异常兜底约定]`
- **基于检索结果的任务决策准则**：
  - `[如：以设计稿最新图层参数为准，组件实现优先映射到项目公共组件库并覆盖主题变量]`
  - `[如：若文档字段与既有代码定义存在差异，以新版文档为准并列出变更影响面；若文档存在未定义边界，先采用最小侵入兜底方案并在输出末尾标注待确认项]`
```

---

## 5. Anti-Pattern vs. Best Practice (`正反例对照`)

| Scenario | Anti-Pattern (FORBIDDEN in `prompt-architect`) | Best Practice (REQUIRED in `prompt-architect`) |
|----------|-----------------------------------------------|------------------------------------------------|
| **MasterGo 多页面设计稿还原** | 在生成提示词阶段连续调用 `getPageLayers`、`getDsl`、`getD2c`、`renderLayers` 把整页 JSON/CSS 读进上下文，耗掉 80k Token 再勉强拼出残缺提示词。 | **0 次深读**：直接提取用户给出的 MasterGo 链接与目标模块名，在提示词中写入「下游深度检索与任务决策指引」，指导执行 Agent 先查目标画板再按组件粒度拉取 DSL 并决策复用现有 UI 库。 |
| **腾讯文档 / Notion 需求知识库** | 递归抓取整个知识库 12 个页面或多个大表格，上下文爆满且提示词冗长。 | 最多做 1 次目录/子表列表探测（或直接按用户给定链接与章节名 0 探测）；确认篇幅大后立即停止，把文档 URL、目标子表/章节关键词及决策准则写给下游 Agent 按需深读。 |
| **2 个共 120 行的本地 JSON/MD 配置** | 明明很小却偷懒不读，让提示词缺乏具体字段约束。 | 判定为 **`Tier S`**：直接读取并提炼出 5~8 条精确字段/规则摘要写入「轻量基础上下文摘要」，下游 Agent 拿来即用。 |
| **本地 18 个 PDF/MD 协议文档目录** | 写脚本或循环工具把 18 个文件全文全部解析一遍来生成提示词。 | 仅做 1 次浅层目录列举确认文件名清单（`Tier L`），在提示词中列出相关目录与关键词检索顺序，让下游 Agent 根据当前任务按需定位章节并做出实现决策。 |
