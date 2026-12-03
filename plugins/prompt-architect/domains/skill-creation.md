# Domain Plugin: Agent Skill Creation & Evolution (`skill-creation`)

Load this domain guide when the user wants to design, generate, refactor, or package an **Agent Skill** (`SKILL.md` + `references/` + `scripts/` + `assets/` + optional `.claude-plugin/plugin.json`), turn a recurring personal/team workflow into a reusable skill, or generate an execution prompt for building a new skill.

## 1. Inquiry Dimensions for L2/L3 Skill Tasks (`D-xx` Checklist)

Inspect user-provided reference samples or target directories strictly under **Core Principle 2 (`Tier S / Tier L` budget cap)** **before** asking: read directly only when `<= 3` small plain-text samples (`<= ~300` lines total); if the reference corpus, API doc, or online knowledge base/table is large or multi-sheet, perform at most 1 lightweight index/metadata check and delegate deep sampling to the downstream agent. Then present only unresolved decisions in a single batch with recommended defaults:

- **D-01 [技能标识与挂载发布范围]**: Confirm `kebab-case` skill name (must strictly equal folder name), local installation layer (`catalog/<category>/` shared vs `local/<category>/` personal), `skills.ps1 validate / build / link` mounting across local agents, and whether to register/push to the personal GitHub marketplace (`longyi-skills`).
- **D-02 [触发场景与多源数据采集]**: Confirm trigger keywords/contexts for `description` (`<= 1024` chars, bilingual CN/EN, no `<` or `>`), and clarify how input context is gathered (e.g., current repo `git log` vs multi-repo `git log` filtered by author/date, current conversation context, or user-pasted notes).
- **D-03 [文风基准与反机械化规则]**: Anchor concrete historical examples (e.g., past `.md` files) to extract structural templates, line-length targets, and explicit anti-AI-cliché rules (banning hollow filler words, preserving authentic engineer phrasing).
- **D-04 [本地归档与外部系统写入门禁]**: When the skill interacts with local logs or external platforms (Tencent Docs Smartsheet/Sheet, GitHub, Notion, Apifox), clarify:
  - Read vs. on-demand write trigger (e.g., **preview first; write to external doc only when the user explicitly requests/confirms**);
  - Exact target schema (`file_id`, `sheet_id`, field types, reference/lookup tables, default values, insert vs. same-day update deduplication);
  - Whether to bundle a deterministic CLI helper in `scripts/` (reusing existing host environments like `uv run --project D:\mcp-servers\...`) so every agent works reliably regardless of stdio MCP write-lock flags.
- **D-05 [技能工程规范与预设挂载]**: Pre-select applicable skill authoring rules (`[UTF-8无BOM+LF]`, `[渐进式披露 SKILL.md+references/+scripts/]`, `[skills.ps1 validate 零告警]`, `[禁AI签名]`).

## 2. Output Template: Agent Skill Creation Blueprint Prompt

Output the assembled skill-building prompt inside a single Markdown code block:

```markdown
# [技能中文名]（`[skill-name]`）Agent Skill 开发与挂载任务

## 一、 任务目标
创建一个符合 Agent Skills 规范的高可用技能 **`[skill-name]`**，实现以下核心闭环：
1. 【多源信息聚合】：[如：支持从当日 Git 提交记录与当前对话上下文自动提炼工作项]。
2. 【真人风格生成】：[如：严格对齐往期样本的简练工程表达，杜绝 AI 套话与机械化扩写]。
3. 【按需双端同步】：[如：默认输出预览并按约定更新本地归档，仅在用户明确指示时自动写入指定在线文档/智能表]。
4. 【全端校验挂载】：[完成目录落盘、`skills.ps1 validate & build & link` 校验挂载及可选仓库同步]。

---

## 二、 本机环境锚定与靶向读取清单（严禁全盘盲扫）

### 1. 靶向参考样本与外部契约（轻量直读 / 大源委派）
- **历史风格参考目录**：`[精确路径；小样本可直附提炼要点，大目录则指派下游 Agent 仅抽样 1~2 个近期文件提取格式与语感]`
- **关联工具 / MCP 服务**：`[精确路径与运行方式，如 D:\mcp-servers\tencent-docs-mcp]`
- **在线文档 / 知识库 / 接口锚点与下游检索指引**：
  - 资源锚点（URL / `file_id` / `sheet_id`）：`[精确锚点；若外部文档/表格较大，提示下游 Agent 先查表结构与字段 Schema，再按需读取少量样本行校验，严禁全量拉取]`
  - 目标字段映射或待检索核对项：`[小契约直接列明字段名/field_id/数据类型/默认值；大契约指派下游 Agent 从权威接口/表头现场读取后落盘至 references/]`
- **禁读与安全边界**：禁止遍历无关业务代码仓；严禁将环境变量令牌/密钥硬编码写入技能文件或 Git 仓库。

### 2. 技能目标目录与渐进式披露结构
```text
[目标根路径]/[skill-name]/
├── SKILL.md                  # 核心工作流、触发条件、反AI味铁律与交互门禁（UTF-8 无 BOM, LF, <300行）
├── references/
│   └── [style-or-schema.md]  # 往期真实正反例对照、字段映射与边缘场景处理细则
└── scripts/
    └── [helper.py / .ps1]    # 确定性辅助脚本（如多仓 Git 日志采集、智能表查询/预览/按需写入）
```

---

## 三、 详细功能与工作流规范

### 1. 触发机制与 Frontmatter 规范
- `name`: `[skill-name]`（小写连字符，与目录名严格一致）
- `version`: `"1.0.0"`
- `description`: `<= 1024` 字符，严禁包含 `<` 或 `>`，覆盖日常口语触发词与显式调用场景。

### 2. 数据采集与总结提炼规则（去机械化核心）
- **输入源优先级与融合**：[Git 提交提取命令、作者/日期过滤、同模块琐碎 commit 合并规则、与聊天上下文融合方式]。
- **真人语感与格式红线**：
  - 正向句式：[基于真实样本提炼的句式特征、字数区间、条目数量]。
  - 禁用词黑名单：[明确禁止的 AI 腔词汇、冗长背景铺垫、空洞总结句]。

### 3. 输出预览与按需写入门禁（Explicit Write Gate）
- **默认行为**：[展示精炼日报草稿；明确询问或识别用户指令是否写入本地文件 / 腾讯文档]。
- **在线写入防呆与幂等逻辑**：[仅在用户明确要求写入时执行；关联字段解析、必填校验、同日同人查重提示更新或追加]。

---

## 四、 实施步骤与挂载验证

1. **靶向采样**：读取 `[指定 1~2 个样本文件]` 提炼真实语感正反例写入 `references/`。
2. **编写确定性脚本**：实现 `scripts/` 下的辅助工具，支持 `--dry-run` 只读校验，密钥统一读取系统环境变量。
3. **编写 `SKILL.md`**：串联完整决策树与异常兜底。
4. **规范校验与挂载**：
   - 运行 `D:\skills\bin\skills.ps1 validate` 确保 **0 错误、0 告警**（UTF-8 无 BOM + LF）。
   - 运行 `D:\skills\bin\skills.ps1 build` 与 `link`（及可选同步至 `longyi-skills`）。
   - 用 `--dry-run` 实测脚本连通性与 Git 提取效果，严禁在测试阶段向生产在线表写入测试脏数据。

---

## 五、 执行红线与验收清单
- **严禁泄露凭证**：严禁打印或落盘任何 Token 明文。
- **严禁未授权写入**：未经用户明确指令，不得向在线文档写入或修改已有记录。
- **严禁 AI 签名**：如涉及 Git 提交，禁止附加任何 AI 协作者签名。
```
