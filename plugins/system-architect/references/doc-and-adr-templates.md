# Architecture Documentation & ADR Templates（Stage 4 落盘模板）

本文件定义 L1 单文件模式与 L2/L3 分层目录模式的落盘规范。写文档时**只写本项目真实决策与事实，删除无关空壳小节**；技术术语、路径与标识符保留英文，正文默认跟随用户语言（中文为主）。

**防覆盖纪律**：落盘前先检查目标文件是否已存在。若是同一项目的迭代修订（经用户确认）则更新；若是全新设计且存在非空历史文档，自动另存为带时间戳副本（如 `ARCHITECTURE_YYYYMMDD_HHMMSS.md`）并告知用户。

---

## 1. L1 轻量项目：单文件 `ARCHITECTURE.md` 模板

适用于 CLI、脚本、个人工具、小型 MVP。控制在 150–250 行以内，干净紧凑。

```markdown
# <项目名> 架构设计文档

> **规模定级**：L1（轻量级） | **状态**：草案 / 已冻结（YYYY-MM-DD） | **输入来源**：<构思 / PRD / REQUIREMENT_ANALYSIS.md / 雏形路径>

## 1. 目标、范围与硬约束
- **核心目标**：<一句话说清解决什么问题、谁用>
- **本期必做（In Scope）**：
  - ...
- **本期明确不做（Non-Goals）**：
  - ...
- **硬约束与关键假设**：<运行环境、技术栈约束、关键假设（标注待确认）>

## 2. 系统上下文与模块结构
```mermaid
flowchart LR
  User["用户 / 调用方"] --> App["<项目名>"]
  App --> Store["<本地存储 / 外部服务>"]
```

### 核心分层与目录规划
```text
<project-root>/
├── src/
│   ├── ...
└── tests/
```

## 3. 核心数据模型与关键流程
- **数据/状态结构**：<关键实体、配置文件或存储格式>
- **主执行链路**：<简短步骤或小幅 Mermaid 流程图>

## 4. 关键技术选型与决策记录（轻量 ADR）
| 决策项 | 选定方案 | 备选方案 | 选择理由 | 演进逃生门 |
|-------|---------|---------|---------|-----------|
| 语言与运行时 | ... | ... | ... | ... |
| 存储/配置方式 | ... | ... | ... | ... |

## 5. 工程基线（安全 / 错误处理 / 测试 / 运行）
- **配置与敏感信息**：...
- **错误处理与日志**：...
- **测试与校验**：...
- **构建与运行方式**：...

## 6. 架构护栏（Architecture Guardrails）
- <例如：核心处理逻辑不直接读取环境变量或打印 stdout，由入口层注入配置并格式化输出>
- <例如：所有外部 IO 集中在 adapters/，便于单测 Mock>

## 7. 分阶段实施路线图与风险
1. **Stage 0（Walking Skeleton）**：<骨架、配置、1 条最小贯通路径与冒烟测试>
2. **Stage 1（核心闭环）**：...
3. **已知风险 / 待确认项**：...
```

---

## 2. L2 / L3 项目：分层目录结构

在目标仓库下创建以下结构（L2 可将专题合并到 `docs/architecture/README.md`，仅在单文件超过 ~300 行时拆分专题文件；L3 建议完整拆分）：

```text
<project-root>/
├── ARCHITECTURE.md                       # 根目录轻索引（30-60行摘要 + 架构护栏红线 + 文档导航）
└── docs/
    └── architecture/
        ├── README.md                     # 完整架构总览（上下文、C4、分层、技术栈、风险与路线图）
        ├── adr/
        │   ├── README.md                 # ADR 索引表
        │   ├── 0001-<key-decision>.md
        │   └── 0002-<key-decision>.md
        ├── data-and-contracts.md         # （按需拆分）领域模型、数据架构、接口/IPC 契约与关键时序图
        └── quality-and-ops.md            # （按需拆分）性能容量、安全威胁、可观测/容错、测试与部署拓扑
```

### 根目录轻索引 `ARCHITECTURE.md` 模板（给人类和后续 Coding Agent 秒读）

```markdown
# <项目名> Architecture Index

> **定级**：L2 / L3 | **状态**：已冻结（YYYY-MM-DD） | **详细架构总览**：[docs/architecture/README.md](docs/architecture/README.md)

## 一句话架构摘要
<系统形态、核心技术栈、主要模块与数据存储，3 行以内>

## 架构护栏（所有后续开发与 AI Agent 严禁违反）
1. **依赖方向红线**：<例如：domain/ 严禁 import framework 或数据库驱动；跨模块通信仅通过约定契约>
2. **目录落点规范**：<新接口放哪、新业务逻辑放哪、外部适配器放哪、测试放哪>
3. **安全与配置红线**：<严禁硬编码密钥；所有外部调用必设超时与错误边界>

## 架构文档导航
- 架构总览与 C4 视图：`docs/architecture/README.md`
- 架构决策记录（ADR）：`docs/architecture/adr/README.md`
- 数据与接口契约：`docs/architecture/data-and-contracts.md`（若已拆分）
- 质量属性与部署运维：`docs/architecture/quality-and-ops.md`（若已拆分）
```

### `docs/architecture/README.md` 核心章节骨架

1. **背景、目标与范围边界**（含 Non-Goals 与上游来源，如引用 `REQUIREMENT_ANALYSIS.md`）
2. **硬约束与架构显著性需求（ASR）**（含明确标出的「架构假设」）
3. **系统上下文视图（C4 Level 1 — Mermaid）**
4. **容器与模块架构（C4 Level 2 & 3 — Mermaid + 分层依赖规则）**
5. **领域建模与数据架构**（或链接至 `data-and-contracts.md`）
6. **技术栈清单与 ADR 索引**（表格汇总，详细理由见 `adr/`）
7. **关键质量属性与工程基线**（性能/容量、安全、可观测与容错、测试策略、部署拓扑；L3 可外链至 `quality-and-ops.md`）
8. **架构护栏（Architecture Guardrails）**
9. **风险登记簿、技术债与演进路线图（Implementation Roadmap）**

---

## 3. ADR（Architecture Decision Record）标准模板

文件名：`docs/architecture/adr/NNNN-<kebab-case-title>.md`（从 `0001` 递增）。

```markdown
# ADR-0001: <简短明确的决策标题，如“初期采用模块化单体与 PostgreSQL”>

- **状态**：提议（Proposed）/ 已采纳（Accepted）/ 已替代（Superseded by ADR-XXXX）
- **日期**：YYYY-MM-DD
- **关联驱动力**：<对应的约束或 ASR，如“3 人团队 6 周上线 + 强事务一致性”>

## 背景与问题（Context）
<客观陈述面临的技术决策背景与关键约束，2–4 句即可。>

## 备选方案对比（Options Considered）
| 方案 | 优势 | 劣势 / 风险 |
|-----|------|------------|
| **方案 A：<选定方案>** | ... | ... |
| 方案 B：<备选方案 1> | ... | ... |
| 方案 C：<备选方案 2>（可选） | ... | ... |

## 决策结论（Decision）
决定采用 **方案 A**，核心原因是：<直指权衡核心的 1–3 点理由>。

## 影响与演进逃生门（Consequences & Escape Hatch）
- **正面影响**：...
- **已知代价 / 约束**：...
- **演进逃生门**：当触发 <量化阈值或业务拐点，如 QPS > X 或团队拆分> 时，可通过 <已预留的抽象边界> 平滑演进到 <目标方案>。
```
