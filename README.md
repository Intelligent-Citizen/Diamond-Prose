# Diamond-Prose

> 基於《智慧公民：AI 時代的能力養成》第七章「鑽石營銷」5I 方法論，
> 以 **OpenProse** 驅動的**六階段獨立 Agent 協同系統**。
> 把一份「用戶需求契約」自動轉化為完整的 B2B 營銷分析：從信息收集、深度洞察、
> ROI 測算、執行方案，到 52 週可執行計劃與三層儀表板。

---

## 目錄

1. [什麼是鑽石營銷（5I 方法論）](#1-什麼是鑽石營銷5i-方法論)
2. [系統架構（六個獨立 Agent）](#2-系統架構六個獨立-agent)
3. [安裝前置：OpenProse Skill](#3-安裝前置openprose-skill)
4. [使用方式](#4-使用方式)
5. [目錄結構](#5-目錄結構)
6. [如何為新公司寫「契約」（用戶需求）](#6-如何為新公司寫契約用戶需求)
7. [範例：精銘科技 × KNIME HUB](#7-範例精銘科技--knime-hub)

---

## 1. 什麼是鑽石營銷（5I 方法論）

鑽石營銷出自《智慧公民》第七章，核心主張：**營銷是一發一收的信息流**——
從廠商定位出發向外發散（前端·正三角形），再由市場收集數據、分析客戶向內收斂
（後端·倒三角形），兩者合成一個 **Diamond（鑽石）**。

### 1.1 5I 五階段（對應書中 7.2～7.6）

| 階段 | 原文 | 一句話職責 |
|------|------|-----------|
| **I**nformation | 7.2 把線索找齊 | MECE 五類資料收集 + SWOT + 初步定位 |
| **I**nsights | 7.3 組織出鑽石營銷框架 | 四塊地基 + ARC 三環節 + 市場階段判讀 |
| **I**ntention | 7.4 可持續的 ROI 系統 | LTV 估算 + ABC 全成本 + 加權 ROI + SMART 目標 |
| **I**nitiative | 7.5 給 ARC 各定一條主軸 | A/R/C 三主軸分解為 12 子任務 + WBS + 工具推薦 |
| **I**mplementation | 7.6 產出一張可執行的計劃表 | 52 週甘特圖 + 檢查點 + KPI 追蹤 + 風險應對 |

> 本系統在此之上新增**第六階段 Master（匯總）**——把前五階段產出匯總為
> 資料層（dashboard.json）與三層儀表板（master.html），這是專為多 Agent 協同
> 場景設計的收口階段，不在原書 5I 之內。

### 1.2 鑽石之形：一次發散、一次收斂

```
        前端 · 正三角形（向外發散）
        ┌─────────────┐
        │  品牌定位     │  ← 三根支柱（自身能力 × 市場 × 客戶）收斂出「價值訴求」
        │  營銷策略 4P  │  ← 先判讀市場階段，再配 4P
        │  整合營銷 IMC │  ← 「一個聲音」貫穿所有渠道
        │  客戶管理 CRM │  ← 把「結果」接住，沉澱關係
        └──────┬──────┘
               │  市場 / 客戶
        ┌──────┴──────┐
        │  後端 · 倒三角形（向內收斂）│
        │  A 獲取 → R 留存 → C 轉化 │
        └─────────────┘
```

### 1.3 四塊地基（前端）

1. **品牌定位** — 三根支柱收斂出一個「價值訴求」；
2. **營銷策略** — 先判讀市場階段（Early Market / Chasm / Bowling Alley / Tornado / Main Street），再配 4P；
3. **整合營銷（IMC）** — 所有渠道「一個聲音」（One Voice）；
4. **客戶管理（CRM）** — 把營銷帶來的「結果」接住、沉澱為關係（粉絲經濟）。

### 1.4 ARC 三環節（後端）

| 環節 | 英文 | 含義 |
|------|------|------|
| **A** | Acquisition | 獲取——用內容生成吸引潛在客戶 |
| **R** | Retention | 留存——用自動互動服務維護「情緒價值」 |
| **C** | Conversion | 轉化——認清客戶類型，抓住銷售機會 |

---

## 2. 系統架構（六個獨立 Agent）

### 2.1 六階段 Agent 對照表

| 序 | 階段 | Agent（概念名） | 對應章節 | 核心產出 |
|----|------|----------------|----------|----------|
| 1 | Information | `diamond-information` | 7.2 | information.json / html / 初步定位 |
| 2 | Insights | `diamond-insights` | 7.3 | insights.json / 四塊地基 / ARC / IMC |
| 3 | Intention | `diamond-intention` | 7.4 | roi-scenarios.json / ltv-estimates.json |
| 4 | Initiative | `diamond-initiative` | 7.5 | arc-subtasks.json / wbs.json / 工具推薦 |
| 5 | Implementation | `diamond-implementation` | 7.6 | schedule.json / checkpoints.json |
| 6 | Master | `diamond-master` | （新增） | dashboard.json / master.html |

> **Agent ID 可自訂。** 本專案實際部署時使用 `dm-prose-*` 前綴
> （如 `dm-prose-information`）；概念名 `diamond-*` 對應合約文檔中的設計名稱。

### 2.2 Agent 隔離原則（硬性約束）

這是整個系統的核心紀律——**六個 Agent 之間零共享上下文**：

- ❌ 不共享 AGENTS.md / SOUL.md / IDENTITY.md / MEMORY.md；
- ❌ 不共享 prompt 歷史（Agent A 看不到 Agent B 的推理）；
- ❌ 不共享上下文（Coordinator 只傳「契約 + 上游文件路徑」，不傳對話歷史）；
- ✅ **僅通過文件交換**——上游 Agent 寫入文件，下游 Agent 讀取文件路徑；
- ✅ **Conversation handoff**——每個階段的消息歸屬同一 `conversation_id = run_id`。

如果環境無法滿足隔離，Coordinator 必須如實報告「當前環境不支持獨立 Agent」，
**不得降級為共享 executor 模式並聲稱已隔離**。

### 2.3 Coordinator 執行流程

Coordinator（主 Agent）按順序分派 6 個獨立 Agent，每個 Agent 走
**執行 → Evaluation → 門禁** 三步：

```
1. 準備消息（conversation_id = run_id，含該階段契約 + 上游文件路徑）
2. 發送消息給目標 Agent（Agent 只看到自己的 workspace 上下文）
3. Agent 執行階段工作（讀上游文件 → 按契約執行 → 寫產出）
4. Agent 返回結果（fulfillment 狀態 + 產出清單 + 摘要 + gaps）
5. 【Evaluation】Coordinator 按 evaluate 標準獨立評估（區分目標達成 vs 忠實執行）
6. 【門禁】等待用戶操作：
   ├─ approve  → 分派下一個 Agent
   ├─ reject   → 附修正意見重新發送同一 Agent
   └─ input    → 用戶補資料 → 更新 input.json → 重發
```

---

## 3. 安裝前置：OpenProse Skill

### 3.1 什麼是 OpenProse

OpenProse 是一個**多 Agent 協同的「型別系統」**：把「裸提示詞」升級為「有契約、
可審計、可復用」的工作流。

- 裸提示詞 = `any`：會跑，但沒有任何檢查；
- 契約 = 有型別的函數：輸入輸出被聲明、呼叫方可推理組合、違規會大聲失敗。

本專案的 `contract/diamond-marketing-op.md` 就是一份 OpenProse 契約，它採用了
OpenProse kernel 的幾項標準：

| OpenProse 標準 | 用途 |
|----------------|------|
| Bounded independent work | 協調六個獨立 Agent 的分派、收集、門禁 |
| Conversation | 消息歸屬同一 conversation，定義完成條件與 handoff |
| Result | 每個 Agent 返回證據 + 產出清單 + 未完成工作 |
| Source grounding | 每條事實性結論必須有可追溯出處 |
| Evaluate | Coordinator 作為 evaluator 獨立評估契約滿足度 |

### 3.2 安裝方式

OpenProse 以 **skill** 的形式提供。將 `open-prose` skill 目錄放到 Agent 的
skills 目錄下即可：

```bash
# 以 OpenClaw 為例（其他 host 對應自己的 skills 路徑）
cp -r open-prose ~/.agents/skills/open-prose
# 或
cp -r open-prose ~/.openclaw/skills/open-prose
```

安裝後，Agent 在以下任一情況會自動激活 OpenProse skill：

- 用戶輸入 `prose ...` 指令；
- 打開一份帶 `kind:` frontmatter 的 `.prose.md` 文件；
- 提出「可復用的多 Agent 協同」需求。

> 本系統**不需要你手寫 `.prose.md` 契約文件**——`diamond-marketing-op.md` 已經是
> 一份完整契約。你只需要準備「用戶需求」（見第 6 節），Coordinator 會按照契約
> 驅動六個 Agent 執行。

### 3.3 依賴

- 一個支援多 Agent（`spawn_session` / `sessions_send`）的 host 環境；
- 每個 Agent 可獨立配置模型（本專案預設 `deepseek-v4-pro`，fallback 免費模型）；
- 若要 Email 交付 HTML 報告，需配置郵件工具（如 gog）。

---

## 4. 使用方式

### 4.1 快速開始

```bash
# 1. 克隆本倉庫
git clone https://github.com/<owner>/Diamond-Prose.git
cd Diamond-Prose

# 2. 安裝 OpenProse skill（見 3.2）

# 3. 準備用戶需求契約（見第 6 節），寫成 input.json

# 4. 交給 Coordinator（主 Agent），下達指令：
#    「依據 contract/diamond-marketing-op.md，對 input.json 執行六階段鑽石營銷分析」
```

Coordinator 會自動：

1. 確認 6 個 Agent 已配置；
2. 依序分派 `information → insights → intention → initiative → implementation → master`；
3. 每階段完成後執行 Evaluation + 門禁（等待你 approve / reject / input）；
4. 最終產出三層儀表板 `master.html` 與完整資料層。

### 4.2 完整流程（六階段產出）

| 階段 | 輸入 | 產出 |
|------|------|------|
| 1 Information | input.json | information.json + information.html + 初步定位 |
| 2 Insights | information.json | insights.json（四塊地基 + ARC + IMC + CRM） |
| 3 Intention | insights.json | roi-scenarios.json + ltv-estimates.json |
| 4 Initiative | intention.json | arc-subtasks.json + wbs.json + 工具推薦 |
| 5 Implementation | initiative.json | schedule.json + checkpoints.json |
| 6 Master | 前五階段全部 | dashboard.json + master.html |

---

## 5. 目錄結構

```
Diamond-Prose/
├── README.md                        # 本文件
├── contract/
│   └── diamond-marketing-op.md      # ★ 核心契約：六階段完整規範
├── agents/
│   ├── chapter7-method.md           # 《智慧公民》第七章方法論原文
│   ├── common-rules.md              # 共享執行規則（六 Agent 共用）
│   ├── report-style.md              # 報告風格規範（HTML/Markdown/SVG）
│   ├── data-contracts.md            # 各階段 JSON 產出的 Schema 定義
│   ├── diamond-information/AGENTS.md  # 階段 1 專屬指令
│   ├── diamond-insights/AGENTS.md     # 階段 2 專屬指令
│   ├── diamond-intention/AGENTS.md    # 階段 3 專屬指令
│   ├── diamond-initiative/AGENTS.md   # 階段 4 專屬指令
│   ├── diamond-implementation/AGENTS.md # 階段 5 專屬指令
│   └── diamond-master/AGENTS.md       # 階段 6 專屬指令
├── docs/
│   └── how-to-write-contract.md     # ★ 如何寫用戶需求（含自然語言舉例）
└── examples/
    ├── input.json                   # 精銘科技 × KNIME 的範例輸入
    └── run-001/                     # 一次完整執行的產出
        ├── handoffs/                # 六階段交接文檔（.md）
        ├── data/                    # 六階段資料層（.json）
        ├── gates/                   # 每階段 Evaluation + 門禁
        ├── dispatch/                # 每階段分派記錄
        └── master.html              # 最終三層儀表板
```

---

## 6. 如何為新公司寫「契約」（用戶需求）

### 6.1 核心概念：方法論固定，契約可換

這是本系統可重複使用的關鍵設計：

> **鑽石營銷的六階段方法論（契約骨架）是固定的，你永遠不需要重建 `prose.md`。
> 你只需要為每一家新公司填寫一份「用戶需求契約」——也就是 `input.json`。**

`input.json` 描述這家公司是誰、賣什麼、賣給誰、預算多少、目標是什麼。
Coordinator 讀到這份契約後，會自動套用固定方法論跑完六階段。

### 6.2 用戶需求 = input.json + 一句任務描述

你只需要兩樣東西：

1. **input.json**——結構化公司資料（對應 `agents/data-contracts.md` 的輸入 schema）；
2. **一句任務描述**——告訴 Coordinator 這次要分析什麼（可選，通常就是「做鑽石營銷分析」）。

### 6.3 自然語言舉例（一家 SaaS 公司）

假設你要為一家叫「云帆科技」的數據中台 SaaS 公司做分析，你**用自然語言**這樣描述
用戶需求即可，Coordinator 會（或由你手動）轉成 `input.json`：

> ---
> 我們公司叫**云帆科技**，做企业级数据中台软件，幫传统制造企业整合分散的数据源。
>
> - **产品**：云帆数据中台（低代码数据集成 + 可视化 + 数据治理）
> - **目标市场**：中国大陆，制造业中大型企业（年营收 5 亿以上）
> - **团队**：8 人（4 技术 + 2 销售 + 1 市场 + 1 创始人）
> - **年度营销预算**：50 万人民币
> - **现有客户**：3 家制造企业，都在江浙沪地区
> - **定价**：按年订阅，基础版 30 万/年起，企业版 80 万/年
> - **主要竞争对手**：阿里云 DataWorks、帆软 FineBI、神策数据
> - **想解决的问题**：品牌知名度低、获客成本高（线索→成交转化率仅 3%）、复购率不足
> - **年度目标**：签约 6 个新客户，营收 500 万
> ---

這份自然語言需求，對應成 `input.json` 大概長這樣（結構化後）：

```json
{
  "project_id": "yunfan-20261201",
  "company": "云帆科技",
  "product": "云帆数据中台（低代码数据集成 + 可视化 + 数据治理）",
  "website": "https://www.yunfan.example",
  "target_market": "中国大陆",
  "business_model": "B2B 软件订阅",
  "target_customers": "制造业中大型企业（年营收 5 亿以上）",
  "marketing_goal": "建立品牌知名度，年度签约 6 个新客户",
  "deal_size": "30万-80万 CNY/年订阅",
  "annual_budget_cny": 500000,
  "annual_growth_target_pct": 40,
  "metrics": {
    "MET-001": {"name": "毛利率", "value": 70, "unit": "%"},
    "MET-002": {"name": "线索→成交转化率", "value": 3, "unit": "%"},
    "MET-003": {"name": "年度目标成交数", "value": 6, "unit": "案"},
    "MET-004": {"name": "目标年营收", "value": 5000000, "unit": "CNY"}
  }
}
```

> 完整欄位定義與更多行業舉例，見 **[docs/how-to-write-contract.md](docs/how-to-write-contract.md)**。

---

## 7. 範例：精銘科技 × KNIME HUB

本倉庫附帶一次**真實完整執行**（`examples/run-001/`）：精銘科技（Precision Data）
代理 KNIME HUB 進軍中國市場的六階段分析。

- **項目**：KNIME HUB 中國區代理（低代碼數據分析平台）
- **關鍵結論**：
  - 加權 ROI（基準情境）**+87.4%**，回本第 7 個月；
  - LTV:CAC = **1.87:1**（低於健康線 3:1，警示需優化）；
  - ABC 全成本 92 萬/年（人力 72 + 營銷 20）；
  - 市場階段 = **Chasm（斷層）**，品牌知名度 0%，需 2 個種子 POC 跨越；
  - WBS 26 個工作包、10 個檢查點、6 項遺留缺口。
- **最終產出**：`examples/run-001/master.html` 三層儀表板
  （KPI 卡 → 圖表區 → 執行區）。

可直接用瀏覽器打開 `examples/run-001/master.html` 查看最終成果。

---

## License

本系統的方法論源自《智慧公民：AI 時代的能力養成》（作者：白培銘）。契約骨架與
Agent 規範以範例形式提供，供個人與內部使用。商業分發請自行確認授權。
