# longyi-skills

Longyi 的个人 Claude Code 技能市场（marketplace）。把仓库推到 GitHub 后，可在任意机器（自己电脑、公司电脑）上一行命令安装，无需手动拷贝文件。

## 当前收录的技能

| 插件 | 作用 |
|------|------|
| `project-onboarding` | 快速理解陌生代码仓库：缕清结构、技术栈、业务、目录职责与功能分块，给出「新功能落点指南」。适合新入职 / 接手新项目时使用。 |
| `requirement-analysis` | 以产品经理视角读懂需求文档（立项/MRD/PRD/评审纪要），把「产品语言」翻译成「研发语言」，产出流程图、架构图、核心需求说明与实施难点总结。 |
| `study-notes` | 阅读 / 学习笔记助手：对笔记初稿做检索核对、分析纠错与答疑引导，按小节 / 章节 / 全书三种粒度生成可直接粘贴到 Notion 的 Markdown 总结。 |
| `dev-env-conventions` | 跨平台（Windows / macOS / Linux）本机开发环境约定：软件与代码装在哪、用哪个系统包管理器、Node/Python 多版本怎么管、缓存与环境变量往哪儿重定向、「命令找不到」怎么排查。先判平台再取路径。 |
| `project-retrospective` | 把做完的项目反向蒸馏成个人知识资产与简历素材：提炼架构决策、技术原理与实现难点，按「事实→机制→决策→可迁移经验」四层阶梯抽象，用代码与 git 证据核验每条主张，产出知识复盘 / 机读 experience.yml / STAR 简历条目 / 面试问答四件套，并可跨项目汇总成技术画像与简历初稿。 |
| `claude-env-guard` | 跨平台（Windows / macOS / Linux）Claude 防风控环境隔离与一键守护工具（升级替代 `claude-anti-ban`）：自动解析 Clash 配置与 HTTP / Named Pipe 控制接口、锁定固定静态出口节点并注入 Core / Persona KYC / 支付 / Turnstile / Arkose / 遥测与 Fake-IP 规则、双探针校验 `ipinfo` 与 `claude.ai` 边缘出口、对齐真实系统时区、隔离 Chrome Profile 防泄漏加固、接管 CLI OAuth 隔离浏览器，并支持 `reset-account` 安全清除历史账号/风控缓存同时严格保留项目记忆。 |
| `market-news-brief` | 全球经济新闻总结 + 市场分析：按指定时间窗口（默认近 7 天，可指定一天 / 一个月 / 任意日期）联网检索中美俄欧日等主要经济体的市场新闻、政策变动、发展方向与重大自然灾害，产出客观中立的新闻摘要；再以市场分析经理的视角用三层思维拆解因果链（如通胀上行为何股指反而下跌）、讲清市场原理与周期位置、分析必然 / 大概率的传导影响、梳理情绪驱动下的防御策略及其反向视角，不含个股推荐与买卖建议，渲染为统一的 HTML 报告。 |
| `prompt-architect` | 智能提示词架构师与合规可用性优化器（v1.3.0）：采用大脑与本机挂载记忆库解耦架构，通过难度分级追问、防深度读取分层检索优化（小文件直读提炼、大文档/知识库/设计稿 MCP 委派下游按需深读决策）与靶向文件锚定，将简短需求、软件开发、系统移植、技能创建、生活规划或存量提示词转化为高精确度、省 Token 且对下游执行 Agent 高可用、不误触安全识别机制的结构化提示词，坚持「功能零阉割、表达工程化」原则。 |
| `system-architect` | 高级系统架构师与项目骨架搭建：承接项目构思、完整需求（原生兼容 `requirement-analysis` 产出的 `REQUIREMENT_ANALYSIS.md`）或已有项目雏形，按 L1/L2/L3 复杂度分级与约束驱动引导完成系统边界、领域与数据建模、模块划分、技术选型权衡（ADR）与性能/安全/可观测/测试/部署设计；冻结后可搭建经实测验证的可运行项目骨架（Walking Skeleton），或联动 `prompt-architect` 输出下游执行 Agent 实操提示词。 |

## 一、首次发布（只需做一次）

把本目录初始化为 git 仓库并推到 GitHub（建议仓库名就叫 `longyi-skills`）：

```bash
cd longyi-skills
git init
git add .
git commit -m "init: longyi 个人技能市场"
git branch -M main
git remote add origin https://github.com/longyi-xw/longyi-skills.git
git push -u origin main
```

> 私有仓库也可以，只要安装时所在机器的 git 能访问该仓库即可（SSH key 或 token 配好）。

## 二、在任意机器上安装使用

在 Claude Code 会话里依次执行：

```bash
# 1. 添加你的市场（只需每台机器做一次）
/plugin marketplace add longyi-xw/longyi-skills

# 2. 安装技能
/plugin install project-onboarding@longyi-skills
/plugin install requirement-analysis@longyi-skills
/plugin install study-notes@longyi-skills
/plugin install project-retrospective@longyi-skills
/plugin install claude-env-guard@longyi-skills
/plugin install market-news-brief@longyi-skills
/plugin install prompt-architect@longyi-skills
/plugin install system-architect@longyi-skills
```

安装时会让你选 **scope**：

- **User scope** → 装到 `~/.claude/skills/`，所有项目可用（推荐通用技能选这个）
- **Project scope** → 装到当前仓库 `.claude/skills/`，仅当前项目可用

两者都是通用工具，建议选 User scope。

安装后当前会话即可使用，无需重启。在任意陌生项目目录里说「帮我梳理下这个项目」即可触发 `project-onboarding`；丢一份需求/PRD 文档并说「帮我分析一下这份需求」即可触发 `requirement-analysis`；丢一段读书 / 学习笔记并说「帮我校对 / 总结一下」即可触发 `study-notes`；说「帮我装个 xxx」「新电脑配一下环境」「这个命令怎么找不到」即可触发 `dev-env-conventions`；说「帮我配置 Claude 防风控隔离环境 / 固定 Clash 节点 / 清理 Claude 账号缓存保留项目记忆」即可触发 `claude-env-guard`；说「帮我总结下这周的财经新闻」「最近一个月全球市场局势怎么样」即可触发 `market-news-brief`；说「生成提示词」「优化这份提示词」「做一下提示词合规优化」即可触发 `prompt-architect`；说「帮我做架构设计」「基于需求/雏形设计架构并搭项目骨架」「架构定稿后出给 Agent 的落地提示词」即可触发 `system-architect`；也可显式点名让它用某个技能。

## 三、更新技能

改完技能内容后，提交并推送：

```bash
git add . && git commit -m "update: xxx" && git push
```

各机器上刷新市场并重装即可拿到最新版（插件系统暂无自动更新）：

```bash
/plugin marketplace update longyi-skills
/plugin install project-onboarding@longyi-skills
/plugin install requirement-analysis@longyi-skills
/plugin install study-notes@longyi-skills
/plugin install dev-env-conventions@longyi-skills
/plugin install claude-env-guard@longyi-skills
/plugin install market-news-brief@longyi-skills
/plugin install prompt-architect@longyi-skills
/plugin install system-architect@longyi-skills
```

## 四、以后添加新技能

本仓库可持续扩展。要新增一个技能（例如 `my-new-skill`）：

1. 在 `plugins/` 下新建一个文件夹，例如 `plugins/my-new-skill/`
2. 放入该技能的 `SKILL.md`（及其 `references/` 等资源）
3. 在 `plugins/my-new-skill/.claude-plugin/plugin.json` 写插件清单（可参照 `project-onboarding` 的）
4. 在根目录 `.claude-plugin/marketplace.json` 的 `plugins` 数组里追加一项
5. 提交推送

之后用 `/plugin install my-new-skill@longyi-skills` 即可安装。

## 目录结构

```
longyi-skills/
├── .claude-plugin/
│   └── marketplace.json          # 市场清单：列出所有插件
├── plugins/
│   ├── project-onboarding/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体
│   │   └── references/            # 技能引用资源
│   │       ├── project-types.md
│   │       └── output-template.md
│   ├── requirement-analysis/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体
│   │   └── references/            # 技能引用资源
│   │       ├── extraction-and-translation.md
│   │       └── output-template.md
│   ├── study-notes/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体
│   │   └── references/            # 技能引用资源
│   │       └── output-templates.md
│   ├── dev-env-conventions/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体：三平台对照表 + 判定与排查流程
│   │   └── references/            # 各平台细则，按需加载
│   │       ├── windows.md
│   │       ├── macos.md
│   │       └── linux.md
│   ├── project-retrospective/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体：两种模式 + 六阶段工作流
│   │   └── references/            # 方法论与模板，按需加载
│   │       ├── config-and-paths.md    # 知识库位置解析与首次配置
│   │       ├── mining-playbook.md     # 难点雷达 / 四层阶梯 / 防注水
│   │       ├── output-templates.md    # 四件套模板与 experience.yml 规范
│   │       └── aggregate-mode.md      # 跨项目汇总与简历初稿
│   ├── claude-env-guard/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体：Clash 探针 + 规则锁定 + 隔离浏览器 + OAuth 接管 + 账号缓存清理工作流
│   │   └── scripts/               # 跨平台守护与浏览器隔离模板
│   │       ├── clash_override_template.js
│   │       ├── claude_browser_opener.cs
│   │       ├── claude_browser_opener.rs
│   │       ├── claude_guard_template.py
│   │       └── shell_templates.md
│   ├── market-news-brief/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单
│   │   ├── SKILL.md               # 技能主体：时间窗口 → 检索核实 → 新闻总结 → 市场分析 → HTML 报告
│   │   ├── assets/
│   │   │   └── report-template.html   # 数据驱动的通用 HTML 报告模板（深浅色、筛选、引用跳转、打印）
│   │   ├── scripts/
│   │   │   └── build_report.py        # 校验报告 JSON（日期/引用/措辞）并注入模板
│   │   └── references/            # 按需加载
│   │       ├── search-playbook.md     # 各经济体权威来源、检索模板、日期核实
│   │       ├── writing-rules.md       # 中立措辞规范、分析区边界与正反例
│   │       ├── analysis-framework.md  # 分析结构、指标解读、周期定位与切换、信号提取
│   │       ├── market-mechanics.md    # 三层思维、市场原理库、传导确定性、防御策略与反向视角
│   │       └── report-schema.md       # 报告数据 JSON 字段规范
│   ├── prompt-architect/
│   │   ├── .claude-plugin/
│   │   │   └── plugin.json        # 插件清单（v1.3.0）
│   │   ├── SKILL.md               # 技能主体：脑体解耦记忆挂载 + 防深度读取分层检索 + 难度分级追问 + 合规保真双检
│   │   ├── domains/               # 领域专属追问维度与提示词模板
│   │   │   ├── skill-creation.md
│   │   │   ├── software-dev.md
│   │   │   ├── system-arch.md
│   │   │   └── travel-life.md
│   │   ├── presets/               # 可复用工程习惯与生活偏好开关
│   │   │   ├── dev-habits.md
│   │   │   └── life-preferences.md
│   │   └── references/            # 按需加载协议规范
│   │       ├── memory-protocol.md             # 宿主机记忆库挂载与「四记四不记」协议
│   │       ├── retrieval-budget-strategy.md   # 防深度读取与分层检索委派策略（小源直读提炼 / 大源委派下游）
│   │       └── compliance-and-usability.md    # 去敏不阉割：合规可用性与功能保真协议
│   └── system-architect/
│       ├── .claude-plugin/
│       │   └── plugin.json        # 插件清单（v1.0.0）
│       ├── SKILL.md               # 技能主体：L1/L2/L3 分级、约束驱动架构设计、冻结门禁、Walking Skeleton 与 prompt-architect 联动
│       └── references/            # 按需加载指南与模板
│           ├── architecture-process.md        # 定级矩阵、三类输入（含雏形审计）与 C4/分层指南
│           ├── quality-and-ops-checklist.md   # 数据/接口/性能/安全(STRIDE)/可观测/测试/部署按级裁剪清单
│           ├── doc-and-adr-templates.md       # L1 单文件、L2/L3 docs/architecture/、ADR 与护栏模板
│           ├── scaffold-playbook.md           # Walking Skeleton 标准、本机约定联动与强制实测验证门禁
│           └── prompt-handoff.md              # 联动 prompt-architect 协议与未安装降级模板
└── README.md
```
