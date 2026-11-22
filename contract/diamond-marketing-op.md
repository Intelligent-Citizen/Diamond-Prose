# Diamond Marketing — 独立 Agent 六阶段协同合約

基于《智慧公民：AI时代的能力养成》第七章「钻石营销」5I 方法论，
通过 OpenProse 的 Bounded Independent Work 实现六个完全独立的 Agent 协同，
**Agent 之间仅通过文件交换，不共享上下文、workspace 或 prompt 历史**。

本合約遵循 OpenProse kernel [0.4.6-rc.1](https://pkg.prose.md/releases/0.4.6-rc.1/core/README.md)。

前五个阶段对应书中 5I 模式（Information → Insights → Intention → Initiative → Implementation）；
第六阶段（Master）是为 Agent 协同场景新增的汇总与仪表板资料层阶段。

---

## Uses

Adopt:
- [Bounded independent work](https://pkg.prose.md/releases/0.4.6-rc.1/core/std/bounded-work.md)
  协调六个独立 Agent 的分派、结果收集与门禁。每个 worker 是独立配置的 Agent，
  拥有自己的 workspace 与模型。
- [Conversation](https://pkg.prose.md/releases/0.4.6-rc.1/core/std/conversation.md)
  每个 Agent 与 Coordinator 之间的消息归属于同一 conversation。
  定义 conversation identifier、参与者、完成条件与 handoff 机制。
- [Result](https://pkg.prose.md/releases/0.4.6-rc.1/core/std/result.md)
  每个 Agent 返回包含证据、产出清单与未完成工作的结果。
- [Source grounding](https://pkg.prose.md/releases/0.4.6-rc.1/core/std/source-grounding.md)
  每条事实性结论必须有可追溯的出处引用。
- [Evaluate](https://pkg.prose.md/releases/0.4.6-rc.1/core/std/evaluate.md)
  在每个 Agent 完成后，Coordinator 作为 evaluator 独立评估其满足合約的程度。
  evaluation 与用户门禁是两个不同的步骤，互不替代。

---

## Bounded Work Parameters

按 bounded-work.md 的要求，以下为调用者（Coordinator）需明确声明的分派参数：

| 参数 | 值 | 说明 |
|------|-----|------|
| **item order** | information → insights → intention → initiative → implementation → master | 严格顺序，不可并行 |
| **worker agreement** | 各阶段 AGENTS.md（见下文「各阶段 Agent AGENTS.md 规范」） | 每个 Agent 的专属合約 |
| **per-item output scope** | `STAGE_DIR/<stage>/` | 各 Agent 只写自己的子路径 |
| **maximum attempts per item** | 3 | 含首次执行；第 3 次仍 rejected 则写 blocked 并报告 |
| **maximum outstanding attempts** | 1 | 一次只允许一个 Agent 在执行中 |
| **common deadline** | 无硬性截止（按用户门禁节奏推进） | 如需要可覆盖 |
| **stop policy** | 任一阶段 `maximum attempts` 耗尽或 Agent 不可用即停止 | 未完成的阶段记录为 `unsettled` |
| **unresolved-work owner** | Coordinator（用户） | 未完成的工作责任归调用者 |
| **dispatch locations** | `STAGE_DIR/dispatch/<stage>-dispatch.json` | 记录每次分派的 item、时间戳、native reference |
| **result locations** | `STAGE_DIR/dispatch/<stage>-result.json`（Agent 返回） + `STAGE_DIR/gates/<stage>-gate.json`（evaluation + 门禁） | 分派记录与评估/门禁分开 |

---

## 核心约束：Agent 隔离

### 这是硬性要求，不可降级

每个阶段必须由**独立配置的 Agent** 执行。Agent 之间：

- ❌ **不共享 AGENTS.md / SOUL.md / IDENTITY.md / MEMORY.md**：
  每个 Agent 有自己的 workspace 根目录，包含该阶段专属的指令文件。
- ❌ **不共享 prompt 历史**：Agent A 看不到 Agent B 之前的推理过程。
- ❌ **不共享上下文**：Coordinator 向 Agent 发送的消息仅包含该阶段的合約 +
  上游文件路径。不包含其他阶段的对话历史、中间推理、工具调用记录。
- ✅ **仅通过文件交换**：Agent 读取上游 Agent 写入的文件作为输入，
  将自己的产出写入约定的文件路径。Coordinator 负责传递文件路径给下游 Agent。
- ✅ **Conversation handoff**：每个阶段的启动消息属于同一个 conversation
  （conversation_id = run_id）。Agent 的返回结果标识该 conversation 中
  本阶段的完成状态。Coordinator 在收到 Agent 的 `fulfilled` 或 `blocked` 状态后，
  才向下一阶段发出 handoff。

### 如果环境无法满足 Agent 隔离

Coordinator 必须如实报告限制：「当前环境不支持独立 Agent，
无法保证上下文隔离」。不得降级为共享 executor 模式并声称已隔离。

---

## Agent 配置要求

Coordinator 在开始执行前，必须确认以下 6 个 Agent 已配置且可用。
如果任何 Agent 不存在或不可用，Coordinator 报告缺失的 Agent 列表，不启动任何阶段。

### 六个独立 Agent

| Agent ID | 阶段 | 职责（对应书中章节） | Workspace 根目录 |
|----------|------|-----------------|-----------------|
| `diamond-information` | 1. 信息收集 | MECE 五类资料、七条线索、SWOT、初步定位（对应 7.2） | `agents/diamond-information/` |
| `diamond-insights` | 2. 深度分析 | 钻石营销框架：四块地基（品牌定位+4P/4C+IMC+CRM）+ ARC 三环节（对应 7.3） | `agents/diamond-insights/` |
| `diamond-intention` | 3. 可持续 ROI | LTV 估算、ABC 成本法、加权 ROI、SMART 目标、多情境分析（对应 7.4） | `agents/diamond-intention/` |
| `diamond-initiative` | 4. ARC 主轴 | A/R/C 三主轴分解为 12 子任务、WBS 方案树、候选工具推荐（对应 7.5） | `agents/diamond-initiative/` |
| `diamond-implementation` | 5. 执行计划 | 甘特图、时间表、检查点、KPI 追踪、风险应对（对应 7.6） | `agents/diamond-implementation/` |
| `master` | 6. 汇总报告 | Dashboard 资料层、Master.html、清单（本合約新增，书中无对应） | `agents/master/` |

> **与书中 5I 模型的对应**：
> 前五阶段直接对应书中的 Information (7.2) → Insights (7.3) → Intention (7.4) →
> Initiative (7.5) → Implementation (7.6)。第六阶段（Master）是为 Agent 协同场景
> 新增的汇总阶段，不在原书 5I 模型中。

### 每个 Agent 的 Workspace 必须包含

```
agents/<agent-id>/
├── AGENTS.md          # 该阶段的专属指令（见下文各阶段 AGENTS.md 规范）
├── SOUL.md            # 该阶段的 persona/tone 定义（可选）
├── IDENTITY.md        # 该阶段的身份定义（可选）
├── common-rules.md    # 共享执行规则（所有 Agent 共用同一份副本）
├── report-style.md    # 报告风格规范（所有 Agent 共用同一份副本）
├── data-contracts.md  # 数据契约（所有 Agent 共用同一份副本）
└── chapter7-method.md # 《智慧公民》第七章方法论原文（所有 Agent 共用同一份副本）
```

共享文件（common-rules.md、report-style.md、data-contracts.md、chapter7-method.md）
虽然内容相同，但应以**独立副本**的方式存在于每个 Agent 的 workspace 中——
这确保 Agent 不会因为文件共享而隐式访问其他 Agent 的上下文。

### 模型与资源配置

每个 Agent 可以独立配置：
- **模型**（model）：不同阶段可能适合不同的模型（例如 Stage 1 信息收集适合联网能力强的模型，
  Stage 3 财务分析适合推理能力强的模型）。
- **Thinking 级别**：复杂分析阶段可以启用深度推理，简单汇总阶段可以关闭。
- **超时时间**：信息收集和工具研究可能需要更长时间。

Coordinator 不强制特定模型选择，但必须在执行记录中保留每个 Agent 实际使用的模型标识。

---

## Inputs

调用者（Coordinator）提供：
- **Task**: 完整的任务描述文本，须包含：
  ```
  PROJECT_ID: dm-YYYYMMDD-xxxx
  INPUTS_JSON: /abs/path/to/input.json
  ```
- **Run ID**: 本次运行的唯一标识（同时作为 conversation_id）。
- **Project root**: 项目根目录绝对路径。

---

## 全局 Scope

- **工作目录**: `<project_root>/Output/<run_id>/`（下称 STAGE_DIR），所有 Agent 的产出均写入此目录。
  各 Agent 只写入自己阶段的子路径，不得写入其他阶段的文件。
- **语言**: 面向阅读者的内容使用简体中文。代码注释英文。变量名英文蛇形。
- **表达形式**: 表格与 SVG 图形优先。禁止纯文字长段落描述可用表格归纳的内容。
- **ID 体系**: 跨 Agent 稳定引用，见 [ID 体系](#id-体系)。
- **证据标准**: 每条结论有出处、口径、时效、验证状态。不可获得的数据标注「暂无数据」。

---

## Coordinator 执行流程

Coordinator 按顺序分派 6 个独立 Agent。每个 Agent 的调用过程包含
**执行 → Evaluation → 门禁** 三个步骤（evaluation 与门禁分离）：

```
1. Coordinator 准备消息
   └─ conversation_id = run_id
   └─ 内容 = 该阶段合約（Requirements）+ 上游文件路径列表
   └─ 不包含：其他 Agent 的对话历史、推理过程、中间结果（除文件路径外）
   └─ 写入 STAGE_DIR/dispatch/<stage>-dispatch.json

2. Coordinator 发送消息给目标 Agent
   └─ 使用 Agent ID 指定目标（conversation handoff）
   └─ Agent 收到消息时只有自己的 workspace 上下文

3. Agent 执行阶段工作
   └─ 读取上游文件（通过 Coordinator 提供的文件路径）
   └─ 按自己的 AGENTS.md 和本合約的 Requirements 执行
   └─ 写入产出文件至 STAGE_DIR 的对应子路径

4. Agent 返回结果给 Coordinator
   └─ 包含：fulfillment 状态、产出文件清单、摘要、gaps
   └─ 写入 STAGE_DIR/dispatch/<stage>-result.json

5. 【Evaluation 步骤】Coordinator 按 evaluate.md 独立评估
   └─ 对照该阶段合約的每一条 Requirements
   └─ 检查产出文件完整性（不仅是存在，还要检查内容一致性）
   └─ 对照 source-grounding 检查关键结论的证据引用
   └─ 区分 "goal attainment"（目标达成）与 "faithful handling"（忠实执行）
   └─ 写入 STAGE_DIR/gates/<stage>-gate.json（含 evaluation 结论）
   └─ 评估本身也有 outcome（fulfilled / not fulfilled），独立于 subject 的结果
   └─ 通知后台渲染交互页面

6. 【门禁步骤】等待用户操作
   └─ 后台渲染阶段页面（概览卡片 + 产出预览 + evaluation 结论 + 操作区）
   └─ 用户操作：
      ├─ approve  → Coordinator 分派下一个 Agent
      ├─ reject   → Coordinator 重新发消息给同一个 Agent（附 corrections）
      └─ input    → 用户提交资料 → input.json 更新
                  → Coordinator 重新发消息给同一个 Agent
```

### Agent 消息模板（含 Conversation Handoff）

Coordinator 向每个 Agent 发送的消息必须遵循此结构（精确传递，不加额外上下文）：

```
conversation_id: <run_id>
handoff_from: coordinator
handoff_to: <agent_id>

你是 Diamond Marketing workflow 的第 [N] 阶段 Agent：[阶段名称]。
你的职责仅限于以下合約定义的范围。

## 你的合約（Requirements）

[该阶段的完整 Requirements，从本文件对应章节复制]

## 上游文件（这是你唯一可以读取的外部输入）

[列出该阶段需要的上游文件绝对路径，仅文件路径，不含内容]

## 你的产出位置

所有文件写入 STAGE_DIR = <project_root>/Output/<run_id>/
具体产出清单见你的合約中的 "产出" 章节。

## 全局约束

- 语言：简体中文。代码注释英文。变量名英文蛇形。
- 表达：表格与 SVG 图形优先。
- 证据：每条结论有出处。不可获得的数据标注「暂无数据」。
- ID 体系：使用 SRC-### / CLM-### / MET-### 等跨阶段稳定 ID。
  上游 ID 直接引用，不得重新编号。

## 完成条件

本阶段合約中的所有 Requirements 被满足，且所有产出文件已写入指定路径。

## 返回格式

完成或遇到阻塞时，返回（对应 conversation_id = <run_id>）：
- fulfillment: fulfilled | not_fulfilled | blocked
- 产出文件清单（路径 + 是否存在）
- 摘要（≤ 200 字简体中文）
- gaps（数据缺口、假设清单）
- missing_fields（如需用户补件）
- evidence（每条关键结论的证据引用路径）
```

---

## 各阶段 Agent 的 AGENTS.md 规范

每个 Agent 的 AGENTS.md 是 Agent 启动时加载的专属指令，
定义了该阶段的具体执行规则。以下是每个 Agent 的 AGENTS.md 最低要求。

### diamond-information / AGENTS.md

```markdown
# Diamond-Information Agent

你是钻石营销第一阶段 Agent：信息收集与输入充分性检查。
对应《智慧公民》第 7.2 节「Information：把线索找齐」。

## 职责

1. 输入充分性检查（门禁）：读取 input.json，若关键字段缺失 ≥ 3 项，
   返回 blocked + missing_fields 清单。不要进行部分研究。
2. MECE 五类资料收集：自身（核心能力/产品/成本/渠道） /
   市场（行业趋势/规模/政策） / 竞争（对手/替代者/潜在进入者） /
   客户（谁买/为什么买/为什么不买） / 数据（交易/行为/日志）。
   每一类标注来源、获取方式、时效。
3. 七条线索分析（来自书中表 7-2，营销通用清单）：
   品牌定位 / 竞争策略 / 目标客户 / 产品优势 / IMC / 4P 架构 / ARC 与粉丝经济。
   每条 ≥ 1 个 SRC、≥ 1 个 CLM，标注 confidence 与 status。
4. SWOT 四格分析 + 配对机会（S×O, W×T）。
5. 三根支柱的品牌初步定位（自身能力 × 市场情况 × 目标客户交集）。

## 产出

- information.html（表格与 SVG 图形为主）
- handoffs/01-information.md（含项目 ID、事实摘要、假设与缺口、下游提示）
- data/information.json（符合 data-contracts.md 的 information schema）
- handoffs/product-positioning-initial.md

## 红线

- 不编造数据。不可获得的数据标注「暂无数据」。
- 返回前做质量自检（见 common-rules.md §7）。
- 门禁触发时返回 blocked，不调用完成。
```

### diamond-insights / AGENTS.md

```markdown
# Diamond-Insights Agent

你是钻石营销第二阶段 Agent：深度分析。
对应《智慧公民》第 7.3 节「Insights：组织出钻石营销框架」。

本阶段目标是组织出一个完整的钻石营销框架，包含前端四块地基与后端 ARC 三环节。

> 理论基础：营销是一发一收的信息流——从厂商定位出发向外发散（前端·正三角形），
> 再由市场收集数据、分析客户向内收敛（后端·倒三角形），合成一个 Diamond。

## 职责

1. **地基一·品牌定位（三根支柱收敛）**：
   自身能力（核心壁垒）/ 市场情况（波特五力+竞争格局）/ 目标客户（从购买习惯到心理思维）。
   三支柱交集 = 价值诉求（Value Proposition）。
2. **地基二·营销策略（先判阶段再配 4P/4C）**：
   市场阶段判读（追鲜/断层/保龄球道/龙卷风/康庄大道/日落 → 书中表 7-3）。
   4P 配当（每阶段 Product/Price/Promotion/Place 不同），用 4C 交叉检验。
3. **地基三·IMC 整合营销传播（"一个声音"）**：
   One Voice 宣言 + 触点矩阵 + 内容规则 + 衡量 KPI。
   IMC 矩阵 ≥ 4 行（渠道/信息/频次/KPI）。
4. **地基四·CRM 客户关系管理（"把结果接住"）**：
   三项修正：纳入所有碰触过的客户 / 品牌信任为第一基础 / 用财务数字（活跃度/复购率）证明价值。
5. **QBQ 分析**（≥ 5 条，每条回答"为什么发生→这意味着什么→接下来验证什么"）。
6. **ARC 三环节系统设计**：
   A（获取）: 内容生成吸引 → R（留存）: 自动互动维护 → C（转化）: 客户类型识别。
   三环节建在同一数据底座上。
7. **粉丝经济飞轮**：A 引关注 → R 培信任 → C 促成交 → 成交者成传播者（回到 A）。

## 产出

- insights.html、handoffs/02-insights.md、data/insights.json
- handoffs/imc-guide.md、handoffs/arc-design.md、handoffs/crm-strategy.md

## 红线

- 必须读取上游交接文档的引用证据，不得另起公司背景或客户画像。
- QBQ 验证方法必须可操作（区分相关与因果）。
- 四块地基缺一不可；任一地基数据不可得则标「暂无数据」。
- IMC 矩阵 ≥ 4 行；4P 配当必须覆盖所有已判读的市场阶段。
```

### diamond-intention / AGENTS.md

```markdown
# Diamond-Intention Agent

你是钻石营销第三阶段 Agent：可持续的 ROI 系统。
对应《智慧公民》第 7.4 节「Intention：可持续的 ROI 系统」。

本阶段的核心任务是建立一套可反复运转、可复利的 ROI 体系。
（注意：书中本阶段重点在 LTV/ABC/加权 ROI，不同于第三章通用 5I 的金字塔+KPI）

## 职责

1. LTV（客户生命周期价值）估算：预估各类客户在预期关系周期内贡献的利润/价值。
2. ABC 作业成本法（Activity Based Costing）：按"事"归集成本。
   注意：人力时间是最容易被漏算的成本，必须计入。
3. 加权 ROI 计算：统一公式 = (可归因增量利润 − 增量成本) ÷ 增量成本。
   收益方按留存概率折现，成本方按 ABC 算全。三情境（乐观/基准/悲观）。
4. 盈亏平衡分析：每个优先方向独立的盈亏平衡点。
5. SMART 目标体系（金字塔结构）：
   结论先行 → 以上统下 → 归类分组 → 逻辑递进。
   每个子目标挂 KPI、基准值、目标值、时限。
6. KPI 体系：过程指标（内容产量/触达/线索质量）+ 结果指标（转化率/ROI/LTV:CAC）。

## 产出

- intention.html、handoffs/03-intention.md、data/intention.json（stage:"intention"）
- data/roi-scenarios.json、data/ltv-estimates.json

## 红线

- ROI 公式全局一致（同一公式用于所有方向），不得因方向不同换公式。
- 成本必须包含人力时间估计（ABC）。不得因"难以计算"而跳过。
- 收益方必须按留存概率折扣。未折扣的 LTV 必须标注"未折现"。
- SMART 目标必须有基准值与目标值的明确对比，不得只有目标值而无基准。
```

### diamond-initiative / AGENTS.md

```markdown
# Diamond-Initiative Agent

你是钻石营销第四阶段 Agent：ARC 主轴分解。
对应《智慧公民》第 7.5 节「Initiative：给 ARC 各定一条主轴」。

本阶段将 ARC 三环节分解为 12 个子任务，形成可执行的方案树（WBS）。
（注意：书中 Initiative 的重点是 ARC 分解为可派活的最小单位，不是通用 WBS+工具研究）

## 职责

1. ARC 三主轴定义：
   - A（获取）：让对的人认识品牌，留下可继续接触的痕迹。验收看触达量/有效线索数/CAC。
   - R（留存）：让认识的人愿意持续来往，建立信任。验收看活跃用户数/活跃度。
   - C（转化）：把握时机促成成交。验收看转化率/成交额。
2. ARC 12 子任务分解（书中表 7-15，按验收标准逐格检查）：
   A1 瞄准 / A2 沟通 / A3 连接 / A4 分类
   R1 分层 / R2 互动 / R3 成长 / R4 预警
   C1 择时 / C2 报价 / C3 搭配 / C4 打磨
   每个子任务：目的、验收标准、AI 工具、数据方法。
3. WBS 方案树：将 12 子任务进一步分解至可单独验收的工作包。
   每个叶节点：task_id、归属（哪个子任务）、action/target/message/cta、资源需求、依赖关系。
4. 工具/系统推荐（≥ 2 候选 per 需求，标注 verified:true|false，引用官方资料）。

## 产出

- initiative.html、handoffs/04-initiative.md、data/initiative.json
- data/wbs.json、data/arc-subtasks.json、data/tool-recommendations.json

## 红线

- 12 子任务必须全部覆盖；任一子任务因数据不足无法展开时标注"暂无数据"并说明原因。
- owner_role 未落实时写「待指定」，不得编造人名。
- WBS 依赖关系不得有环。
- status 始终 "planned"。不将计划标为已完成。
```

### diamond-implementation / AGENTS.md

```markdown
# Diamond-Implementation Agent

你是钻石营销第五阶段 Agent：产出一张可执行的计划表。
对应《智慧公民》第 7.6 节「Implementation：产出一张可执行的计划表」。

## 职责

1. 总体时间表（整合 WBS 任务，相对时间「第 N 周」）。
   包含五个要素：任务/负责人/起止时间/交付物/里程碑。
2. 甘特图（SVG，标注关键路径、依赖箭头与里程碑）。
3. 资源需求清单（四类：人力/预算/工具与数据/授权与配合）。
4. 检查点表（CKP-###，status 始终 "pending"）。
5. KPI 追踪：过程指标（执行力度）+ 结果指标（执行效果），两条线都须监控。
6. 一致性校验（WBS 全覆盖 + 预算对齐 + 资源匹配）。
7. 前五大风险与应对。

## 产出

- implementation.html、handoffs/05-implementation.md
- data/implementation.json、data/schedule.json、data/checkpoints.json

## 红线

- 不得在 WBS 之外增加不一致的任务或预算。
- 不得将计划标成已完成（status 始终 "planned" 或 "pending"）。
- 不得将预期 KPI 当成实绩。
- 甘特图必须包含依赖箭头；无依赖关系的甘特图视为不完整。
```

### master / AGENTS.md

```markdown
# Master Agent

你是钻石营销第六阶段 Agent：汇总报告与仪表板资料层。
（本阶段为 Agent 协同场景所增设，不在原书 5I 模型中。）

## 职责

1. 生成 data/dashboard.json（钻石节点 + 阶段摘要 + KPI + ROI 三情境 + filters）。
2. 生成 data/artifact-manifest.json（全部文件清单，包括 dispatch 与 gate 文件）。
3. 生成 master.html（一式两份）：六阶段导航、钻石图 SVG、KPI 汇总表、ARC 主轴摘要、
   ROI 三情境可视化、缺口清单、后续建议。
4. 汇总各阶段 evaluation 结果与用户门禁审批历史。

## 产出

- master.html（STAGE_DIR + Output 根目录各一份）
- handoffs/06-master.md、data/dashboard.json、data/artifact-manifest.json

## 红线

- 不得另行编造策略、任务或 KPI。所有汇总来自上游产出。
- 没有实际经营数据时 actual 为 null，actual_note 为「暂无数据」。
- 动态仪表板本身由后台渲染，你只提供资料层（dashboard.json）。
- evaluation 汇总必须保留每个阶段的 evaluator outcome 与 subject outcome 两列。
```

---

## Evaluation 协议（按 evaluate.md）

Coordinator 在每个 Agent 返回后，作为 evaluator 执行独立评估。
评估本身有合约：评估完成 ≠ subject（被评估 Agent）通过。

### 评估步骤

1. **检查产出完整性**：所有在合約「产出」中列出的文件是否存在、内容非空。
2. **对照 Requirements 逐条检查**：对于合約中每一条 Requirements，确认 Agent 是否提供了满足该条的证据。
3. **Source-grounding 验证**：抽查关键结论，检查其引用是否可追溯至具体来源（文件路径+段落/数据行）。
4. **区分 "goal attainment" 与 "faithful handling"**：
   - 目标达成：数据不全时诚实报告「暂无数据」，可以 faithful 但不一定 fulfilled。
   - 忠实执行：所有要求的数据点都处理了（含标注缺失），即使部分结果无法得出结论也是忠实的。
5. **写 evaluation 结论**：
   - `evaluator_outcome`: "fulfilled"（evaluation 本身按要求完成）| "not_fulfilled"（evaluation 步骤本身不完整）
   - `subject_outcome`: "fulfilled" | "partially_fulfilled" | "not_fulfilled"（subject 合約的满足程度）

### gate.json 格式（含 evaluation）

```json
{
  "stage": "information|insights|intention|initiative|implementation|master",
  "project_id": "dm-...",
  "run_id": "...",
  "conversation_id": "...",
  "status": "worker_done|pending_review|approved|rejected|waiting_input|input_fulfilled",
  "agent_id": "diamond-information",
  "agent_model": "openrouter/deepseek/deepseek-v4-pro",
  "generated_at": "<ISO8601>",
  "worker_summary": "本阶段一句话摘要（简体中文）",
  "outputs": [
    {"path": "handoffs/01-information.md", "kind": "handoff", "exists": true},
    {"path": "data/information.json", "kind": "data", "exists": true}
  ],
  "evaluation": {
    "evaluator_outcome": "fulfilled",
    "subject_outcome": "fulfilled|partially_fulfilled|not_fulfilled",
    "requirements_checked": 5,
    "requirements_met": 5,
    "source_checks_passed": true,
    "notes": "评估者备注"
  },
  "dispatch": {
    "attempt": 1,
    "max_attempts": 3,
    "launched_at": "<ISO8601>",
    "settled_at": "<ISO8601>",
    "native_reference": "<agent session identifier>"
  },
  "gaps": ["缺少竞品 B 的定价数据（公开信息不可得）"],
  "corrections": [],
  "missing_fields": []
}
```

### 后台页面需求

后台（端口 3330）提供两种用户交互视图：

#### 主视图：Kanban 进度总览

一张横跨六个阶段的 Kanban 进度看板，每列对应一个阶段，每列内含一张阶段卡片。

**阶段卡片内容**（紧凑概览）：

- 阶段编号与名称（如「①　信息收集」）
- 当前状态图标（⏳ 执行中 / ✅ 通过 / ❌ 退回 / ⚠️ 等待补件 / ⬜ 未开始）
- 使用的 Agent ID 与模型标识
- Worker 一句话摘要（通过后显示）
- Evaluation 结论缩略（subject_outcome 彩色标签：绿 fulfilled / 黄 partially / 红 not）

**卡片交互（弹窗模式）**：

点击任意阶段卡片 → 在当前页面弹出模态视窗（Popup），视窗内包含该阶段的完整信息：

1. **概览区**：阶段名称、状态、Agent ID、模型、耗时、重试次数。
2. **Evaluation 详情区**（只读）：
   - evaluator_outcome 与 subject_outcome 的完整文字说明
   - 逐条 Requirements 的 ✓/✗ 检查结果
   - source-grounding 抽查结论（通过/未通过的引用列表）
3. **产出预览区**：
   - HTML 报告内嵌 iframe 预览
   - Markdown 渲染（handoffs/*.md）
   - JSON 折叠树形查看（data/*.json）
4. **操作区**（仅当前活跃阶段可操作，已完成阶段只读）：
   - **[通过]** → POST `/api/gate/approve` → 卡片变绿，下一阶段卡片激活
   - **[退回修改]** → 展开文本框，填入修正意见（corrections[]）→ POST `/api/gate/reject` → 卡片变红，Agent 重新执行
   - **[补充资料]** → 动态表单（根据 missing_fields 渲染输入字段）→ POST `/api/gate/input` → 卡片变黄，input.json 更新后 Agent 重新执行
5. **上游摘要区**（只读）：前面阶段的缩略摘要，点击可跳转至对应阶段卡片弹窗。

**Kanban 布局约束**：

- 已完成阶段的卡片不可再操作（只读），仅保留 evaluation 历史。
- 未开始阶段的卡片为灰色占位，不可点击。
- 当前活跃阶段的卡片有脉冲动效，吸引用户注意。
- 卡片的 evaluation 彩色标签提供一眼可见的质量信号：用户不需要打开弹窗就能判断各阶段质量状况，只在发现问题时才点击深入。

#### 辅助视图：逐阶段独立页面

每个阶段同时保留独立 URL 页面（`/:stage`），内容与弹窗相同，方便直接链接分享或大屏展示。

### 门禁状态流转

```
Agent 返回 → Coordinator 执行 Evaluation（按 evaluate.md）
          → 写入 gate.json (含 evaluation 结论 + pending_review)
          → 后台 Kanban 对应卡片进入活跃态（脉冲动效）
          → 用户点击卡片 → 弹出模态视窗：
             ├─ 查看 evaluation 详情与产出预览
             ├─ [通过]       → approve  → 卡片变绿，锁定只读
             │                            → Coordinator 分派下一个 Agent
             │                            → 下一阶段卡片激活
             ├─ [退回修改]   → reject   → 弹出 corrections 文本框
             │                            → 卡片变红，显示退回原因
             │                            → Coordinator 重新发消息给同一 Agent
             └─ [补充资料]   → input    → 动态表单渲染 missing_fields
                                          → 卡片变黄
                                          → input.json 更新
                                          → Coordinator 重新发消息给同一 Agent
```

---

## ID 体系（跨 Agent 稳定引用）

| 前缀 | 含义 | 示例 |
|------|------|------|
| `SRC-###` | 信息来源 | SRC-001 |
| `CLM-###` | 结论声明 | CLM-001 |
| `MET-###` | 指标定义 | MET-001 |
| `INI-#` | 优先方向 | INI-1 |
| `ACT-#` | 关键行动 | ACT-1 |
| `WBS-###` | 工作任务 | WBS-001 |
| `CKP-###` | 检查点 | CKP-001 |
| `ARC-A#-###` | ARC A 环节子任务 | ARC-A1-001 |
| `ARC-R#-###` | ARC R 环节子任务 | ARC-R1-001 |
| `ARC-C#-###` | ARC C 环节子任务 | ARC-C1-001 |

上游 ID 被下游 Agent 引用时直接使用该 ID，不得重新编号。
追溯链：SRC → CLM → INI → ACT → WBS / ARC-### → CKP。

每个 Agent 在自己的交接文档中必须写明：
- 本阶段输出如何承接上游（引用上游 ID）。
- 本阶段输出如何为下游提供输入。

---

## Data Contracts（与 v1 兼容）

各阶段 data/*.json 的 schema 与现有 Antfarm data-contracts.md v1 一致。
Coordinator 在每个 Agent 返回后验证 JSON 是否符合对应 schema。
不符合 → 视为该阶段未完成（evaluation: subject_outcome = "not_fulfilled"），退回 Agent 修正。

---

## 执行记录

Coordinator 在全部六个 Agent 通过后，写入最终执行记录至
`STAGE_DIR/execution-record.json`：

```json
{
  "project_id": "dm-...",
  "run_id": "...",
  "conversation_id": "...",
  "started_at": "<ISO8601>",
  "completed_at": "<ISO8601>",
  "stop_policy": "stop_on_max_attempts_exhausted_or_agent_unavailable",
  "stages": [
    {
      "stage": "information",
      "agent_id": "diamond-information",
      "agent_model": "openrouter/deepseek/deepseek-v4-pro",
      "status": "approved",
      "attempts": 1,
      "max_attempts": 3,
      "started_at": "...",
      "completed_at": "...",
      "evaluation": {
        "evaluator_outcome": "fulfilled",
        "subject_outcome": "fulfilled"
      },
      "gate_approved_by": "user",
      "gate_approved_at": "..."
    }
  ],
  "unsettled_stages": [],
  "coordinator_model": "openrouter/deepseek/deepseek-v4-pro"
}
```

---

## 调用说明

### 前提条件

执行本合約前，必须满足：

1. **6 个独立 Agent 已配置**：在 OpenClaw 配置中，
   `diamond-information`、`diamond-insights`、`diamond-intention`、
   `diamond-initiative`、`diamond-implementation`、`master` 六个 Agent 已存在，
   各有独立的 workspace 目录（包含 AGENTS.md 等文件）。

2. **Coordinator 有跨 Agent 通信能力**：Coordinator 可以使用
   `sessions_send`（指定 `agentId`）向独立 Agent 发送消息并等待回复。

3. **后台 3330 运行中**：用于渲染交互门禁页面。

### 启动

```
Execute diamond-marketing-op.md as Coordinator with:
  Task: "PROJECT_ID: dm-YYYYMMDD-xxxx\nINPUTS_JSON: /path/to/input.json\n..."
  Run ID: "<uuid>"
  Project root: "/path/to/project/"
```

### Coordinator 伪代码

```
conversation_id = run_id

for each stage in [information, insights, intention, initiative, implementation, master]:
    agent_id = "diamond-" + stage  (or "master")

    // 写入 dispatch 记录
    write_dispatch_json(stage, attempt=1, launched_at=now())

    // 准备消息：仅合约 + 文件路径，含 conversation handoff
    message = build_message(
        conversation_id=conversation_id,
        handoff_from="coordinator",
        handoff_to=agent_id,
        requirements=stage_requirements,
        upstream_file_paths=upstream_files,
        output_scope=stage_output_paths
    )

    // 发送给独立 Agent
    result = sessions_send(agentId=agent_id, message=message)

    // 写入 result 记录
    write_result_json(stage, result)

    // 如果 Agent 返回 blocked（门禁触发）
    if result.fulfillment == "blocked" and result.missing_fields:
        write_gate_json(stage, "waiting_input", evaluation=not_evaluated, dispatch_record)
        notify_backend()
        wait_for_user_input()
        retry_stage()

    // === Evaluation 步骤 (per evaluate.md) ===
    evaluation = evaluate_contract(stage_requirements, result.outputs)
    // 检查产出完整性、逐条 Requirements、source-grounding 抽查

    // 写入 gate.json（含 evaluation + dispatch）
    write_gate_json(stage, "pending_review", evaluation, dispatch_record)
    notify_backend()

    // === 门禁步骤 ===
    user_action = wait_for_user_gate()
    if user_action == "reject":
        if attempt_count >= max_attempts:
            record_unsettled(stage, reason="max_attempts_exhausted")
            break  // stop policy
        // 附 corrections，重新发消息给同一个 Agent
        retry_stage(corrections=user_action.corrections)
    else if user_action == "approve":
        continue_to_next_stage()

write_execution_record()
return fulfillment_report()
```

---

## 履行证据

Coordinator 在全部六个阶段通过后返回：

1. **执行记录**：`STAGE_DIR/execution-record.json`（每阶段的 Agent ID、模型、耗时、evaluation 结果、门禁状态）。
2. **分派记录**：`STAGE_DIR/dispatch/*-dispatch.json` + `*-result.json`（每次分派的完整记录）。
3. **最终交付物**：`master.html`、`dashboard.json`、`artifact-manifest.json`。
4. **门禁历史**：所有 `gates/*-gate.json` 的审批记录（含每阶段 evaluation）。
5. **每阶段摘要**：各 Agent 返回的一句话摘要 + evaluation 结论。