# XMind Reader

將分散在 **XMind 測試心智圖**、**Confluence 廠商文件**、**PDF** 與 **API 網頁** 中的測試知識，整理成結構化資料並自動產出 **MeterSphere 相容 XMind 測試案例** 的工具。

> **想快速介紹給 QA 同仁，或看完整分層架構圖與執行時序？** 請直接看 [xmind_reader_flowchart.md](xmind_reader_flowchart.md)。

---

## 快速開始

### 1. 環境安裝

**Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

**macOS / Linux**（以下範例指令若無 `python`，請改用 `python3`）
```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

### 2. 最常用指令

統一入口為 `main.py`，支援五個子命令：`new-vendor`、`doc`、`xmind`、`generate`、`read`。

```bash
# 1) 一鍵新廠商流程（最常用）：自動找 user_behavior_map.xmind 與 Vendor_<Vendor>.doc/.docx，產出並驗證 XMind
python main.py new-vendor Veligames

# 2) 單獨解析既有 XMind 知識庫（預設掃描 input_xmind/）
python main.py xmind
python main.py xmind --input EGTDigital_test_cases.xmind --vendor EGTDigital

# 3) 單獨解析 Confluence 匯出文件（預設掃描 new_vendor_source/，支援 .doc/.docx/.html/.htm）
python main.py doc --input Vendor_Esoterica.doc --vendor Esoterica

# 4) 單獨生成測試案例（可選合併 QA 人工編輯過的工作版 XMind）
python main.py generate --vendor Esoterica
python main.py generate --vendor CasinoGate --human-xmind input_xmind/CasinoGate_test_cases_copy.xmind --no-merge-key-copy

# 5) 獨立補充流程：讀取 PDF / 本機 HTML / 遠端 URL 轉為結構化 Markdown（不自動接入 generate）
python main.py read --input Vendor_API.pdf --vendor NewVendor
python main.py read --url https://vendor.example.com/api-docs --vendor NewVendor
```

> 舊版相容入口 `python run_new_vendor.py <Vendor>` 仍保留，內部轉呼叫 `main.py new-vendor <Vendor>`。

---

## 系統架構總覽

### 1. 系統高階架構總覽

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 32, 'rankSpacing': 60, 'padding': 16}}}%%
flowchart LR
  user(("工程師 / QA"))
  confluence(("Confluence 匯出\nVendor_{Vendor}.doc/.docx/.html"))
  vendor_web(("廠商 API 文件\n.pdf / .html / URL"))
  xmind_src(("XMind 來源\nuser_behavior_map.xmind\n或 *.xmind"))

  cli["統一 CLI 入口 (main.py)\nxmind | doc | read | generate | new-vendor"]
  vendor["廠商文件處理\ndoc_reader_main.py\n→ new_vendor_detail/{Vendor}/"]
  read_iso["獨立文件讀取 (read)\nMarkItDown_reader_main.py\n→ vendor_markdown/"]
  ingest["歷史知識擷取\nxmind_reader_main.py\n→ xmind_detail/User_Behavior_map/"]
  gen["測試案例生成\ngenerator_main.py\n→ output/{Vendor}/draft_test_cases.json"]
  xmindout["XMind 輸出與驗證\nmetersphere_xmind_writer.py\n→ output/{Vendor}/{Vendor}_test_cases.xmind"]

  user -->|"執行指令"| cli
  confluence -->|"new_vendor_source/"| vendor
  vendor_web -->|"獨立補充來源"| read_iso
  xmind_src -->|"input_xmind/"| ingest

  cli -->|"doc / new-vendor"| vendor
  cli -->|"read"| read_iso
  cli -->|"xmind / new-vendor"| ingest
  cli -->|"generate / new-vendor"| gen

  vendor -->|"廠商規格 JSON"| gen
  ingest -->|"User_Behavior_map chunks"| gen
  gen -->|"驗證後 draft + 合併人工修改"| xmindout

  classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
  classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
  classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
  classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81

  class user,confluence toneIndigo
  class vendor_web,gen toneMint
  class cli toneTeal
  class vendor,read_iso toneAmber
  class ingest,xmind_src toneBlue
  class xmindout toneRose
```

### 2. 新廠商整合端到端時序圖（`new_vendor_main.py`）

```mermaid
%%{init: {'sequence': {'actorMargin': 70, 'messageMargin': 46, 'boxMargin': 16, 'noteMargin': 14, 'width': 165}}}%%
sequenceDiagram
  autonumber
  actor Engineer as 工程師 / QA
  participant CLI as 統一 CLI<br/>(main.py)
  participant Orch as 新廠商流程<br/>(new_vendor_main.py)
  participant Disc as 檔案探索<br/>(input_discovery.py)
  participant Ingest as XMind 知識擷取<br/>(xmind_reader_main.py)
  participant Doc as 廠商文件讀取<br/>(doc_reader_main.py)
  participant Gen as 測試案例生成<br/>(generator_main.py)
  participant Out as XMind 輸出與驗證

  Engineer->>CLI: python main.py new-vendor {Vendor}
  CLI->>Orch: 分派新廠商流程

  rect rgb(241, 245, 249)
    Note over Orch,Disc: 前置步驟：遞迴搜尋輸入檔案（不分大小寫）
    Orch->>Disc: 搜尋 user_behavior_map.xmind
    Disc-->>Orch: 回傳 XMind 檔案路徑
    Orch->>Disc: 搜尋 Vendor_{Vendor}.doc / .docx
    Disc-->>Orch: 回傳廠商文件路徑
  end

  rect rgb(219, 234, 254)
    Note over Orch,Ingest: 歷史知識擷取（讀取 user_behavior_map.xmind）
    Orch->>Ingest: 傳入 user_behavior_map.xmind
    Note over Ingest: 內部處理：<br/>1. 解析心智圖與擷取案例<br/>2. SHA256 增量比對<br/>3. 依模組與標籤切分 chunks
    Ingest-->>Orch: 輸出至 xmind_detail/User_Behavior_map/
  end

  rect rgb(254, 243, 199)
    Note over Orch,Doc: 廠商文件處理（讀取 Vendor_{Vendor}.doc / .docx）
    Orch->>Doc: 傳入 Vendor_{Vendor}.doc(.docx)
    Note over Doc: 內部處理：<br/>1. 解析文件表格與 pre 範例<br/>2. 抽取 endpoints / error_codes<br/>3. 抽取 capability_profile / checklist
    Doc-->>Orch: 輸出至 new_vendor_detail/{Vendor}/
  end

  rect rgb(220, 252, 231)
    Note over Orch,Gen: 測試案例生成（結合兩者輸出）
    Orch->>Gen: 啟動生成 (--no-merge-key-copy)
    Note over Gen: 內部處理：<br/>1. 建立 draft_test_cases.json<br/>2. 產生 API parameter 測項<br/>3. 改寫 User_Behavior_map 參考測項
  end

  rect rgb(255, 228, 230)
    Note over Gen,Out: XMind 輸出與回讀驗證
    Gen->>Out: 寫入 {Vendor}_test_cases.xmind 與無 key 交付版
    Gen->>Out: xmind_validator.py 回讀驗證與產出報告
    Out-->>Engineer: 完成 output/{Vendor}/ 所有交付檔
  end
```

> 各子系統細部管線與 QA 分享版說明請見 [xmind_reader_flowchart.md](xmind_reader_flowchart.md)。

---

## 資料夾用途與輸入／輸出對照

| 資料夾 | 用途 | 常見內容 |
| :--- | :--- | :--- |
| `input_xmind/` | 原始 XMind 知識庫（人工維護） | `user_behavior_map.xmind`、各廠商歷史 `*_test_cases.xmind` |
| `new_vendor_source/` | 原始廠商 API 文件 | Confluence 匯出的 `Vendor_<Vendor>.doc` / `.docx` / `.html` |
| `new_vendor_detail/<Vendor>/` | 解析後的廠商結構化資料 | `endpoints.json`、`error_codes.json`、`capability_profile.json`、`vendor_master_checklist.json`、`api_summary.md`、`vendor_markdown/` |
| `xmind_detail/<Vendor>/` | 切分後的 XMind 知識（減少 AI token 消耗） | `summary/`、`modules/`、`tags/`、`markdown/`、`raw/` |
| `output/<Vendor>/` | 生成結果與交付檔案 | `draft_test_cases.json`、`<Vendor>_test_cases.xmind`（工作版）、`<Vendor>_test_cases_no_merge_key.xmind`（交付版）、驗證報告與摘要 |

---

## 關鍵規則與注意事項

- **增量更新**：`xmind` 與 `doc` 會比對來源檔 metadata / SHA256，檔案未變更時自動跳過；調整 parser 後需重建請加 `--force`。
- **工作版 vs 交付版 XMind**：`<Vendor>_test_cases.xmind` 含 `merge_key:`，供下次 `--human-xmind` 合併人工修改；加 `--no-merge-key-copy` 產出的乾淨版僅供交付或匯入 MeterSphere，**不可作為下一輪合併來源**。
- **不猜測缺漏範例**：API 測項的 request / response 只從文件 `<pre>` 抽取；缺範例時刻意輸出 `{}` 並在 `api_summary.md` 標記，方便人工確認。
- **已知限制**：不支援圖片／截圖／掃描 PDF 自動 OCR；Confluence 舊式二進位 `.doc` 需先轉 `.docx`；`Game Type` 測項依 Confluence `Vendor Master Check List` 勾選狀態決定。
- **Rovo MCP Confluence Phase 0**：目前為獨立的唯讀能力驗證腳本（`scripts/run_rovo_phase0.py`），尚未接入 `main.py doc`，操作方式請見 [ROVO_PHASE0_RUNBOOK.md](ROVO_PHASE0_RUNBOOK.md)。

---

## 測試

```bash
# 執行全部單元測試
python -m unittest discover -s tests

# 只執行 Rovo Phase 0 contract tests
python -m unittest tests.test_confluence_phase0 -v
```

---

## 延伸閱讀（專題文件導覽）

| 文件 | 說明 |
| :--- | :--- |
| [xmind_reader_flowchart.md](xmind_reader_flowchart.md) | **QA 分享版指南**、完整分層架構圖、新廠商時序圖與避雷清單 |
| [HUMAN_XMIND_MERGE_PLAN.md](HUMAN_XMIND_MERGE_PLAN.md) | 人工編修 XMind 合併（`--human-xmind`）設計與限制 |
| [GENERATION_PLAN.md](GENERATION_PLAN.md) | 測試案例生成規格、API 參數規則與未來擴充方向 |
| [USER_BEHAVIOR_NEW_ARCHITECTURE_PLAN.md](USER_BEHAVIOR_NEW_ARCHITECTURE_PLAN.md) | User Behavior 案例生成架構規劃 |
| [PARAMETER_DEPENDENCY_VENDOR_DEVELOPMENT_PLAN.md](PARAMETER_DEPENDENCY_VENDOR_DEVELOPMENT_PLAN.md) | 參數相依性與廠商解析開發計畫 |
| [ROVO_PHASE0_RUNBOOK.md](ROVO_PHASE0_RUNBOOK.md) | Rovo MCP Confluence Phase 0 操作手冊（另見 [開發計畫](ROVO_MCP_CONFLUENCE_SERVICE_DEVELOPMENT_PLAN.md)） |
| [VENDOR_REGRESSION_TEST_PLAN.md](VENDOR_REGRESSION_TEST_PLAN.md) | Vendor 回歸測試計畫 |
