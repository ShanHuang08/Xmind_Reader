# XMind Reader

新增獨立的結構化 Markdown 流程：`python main.py read --input Vendor_API.pdf --vendor Vendor`。
經 MarkItDown 轉換、正規化與共用 reader 產生 `vendor_markdown/`；既有 DOC、test case 與 XMind 流程維持原行為。安裝、分階段操作及人工審核請見 [Markdown Reader 使用說明](MARKDOWN_READER_USAGE.md)。

## 專案目的

本專案是 Vendor API 測試知識管理工具，解決一個核心問題：**如何把分散在 XMind 測試地圖、Confluence 文件、PDF、網頁 URL 中的 Vendor API 測試知識，整理成 AI（Codex）能高效讀取和使用的格式。**

專案包含四個資料整理流程：

1. **XMind 知識庫讀取** (`input_xmind/` → `xmind_detail/`)
   解析已整理好的 XMind 測試案例，抽出結構化欄位（ID、前置條件、步驟、預期結果），按模組和標籤切分為 JSON chunk，供 AI 按需讀取。

2. **Vendor 文件解析** (`new_vendor_source/` → `new_vendor_detail/`)
   讀取新 Vendor 的 Confluence 匯出文件，抽取 API endpoints、error codes、capability profile 等結構化知識。

3. **PDF／HTML／URL 文件讀取** (來源 → `new_vendor_detail/<Vendor>/vendor_markdown/`)
   使用 `main.py read` 統一取得、轉成 Markdown、正規化並產生結構化文件與 JSON 索引。

4. **測試案例生成** (`new_vendor_detail/` → `output/`)
   從 Vendor 中間格式建立 draft JSON、自動產生 API parameter validation 與部分 User Behavior 測試案例、輸出 MeterSphere 相容的 XMind 檔，並回讀驗證。

另有一個與 production pipeline 隔離的 **Rovo MCP Confluence Phase 0 capability spike**，用來驗證 private Confluence page 的唯讀存取、Markdown fidelity、截斷／分頁行為與 REST storage-format 備援可行性。Phase 0 通過前，不會接入 `main.py doc`。

## 系統架構與流程

以下流程圖整理目前的主要資料流與模組分工。

### 1. 系統高階架構總覽

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 32, 'rankSpacing': 60, 'padding': 16}}}%%
flowchart LR
  user(("工程師 (Engineer)"))
  confluence(("Confluence 匯出\nVendor_{Vendor}.doc/.docx/.html"))
  vendor_web(("廠商 API 文件\n.pdf / .html / URL"))
  xmind_src(("XMind 來源\nuser_behavior_map.xmind\n或 *.xmind"))

  cli["統一 CLI 入口 (main.py)\nxmind | doc | read | generate | new-vendor"]
  phase0["Confluence 實驗整合\n(scripts/run_rovo_phase0.py)"]

  vendor["階段一：廠商文件處理\ndoc_reader_main.py\n→ new_vendor_detail/{Vendor}/"]
  read_iso["獨立文件讀取 (main.py read)\nMarkItDown_reader_main.py\n→ vendor_markdown/"]
  ingest["階段二：歷史知識擷取\nxmind_reader_main.py\n→ xmind_detail/User_Behavior_map/"]
  gen["階段三：測試案例生成\ngenerator_main.py\n→ output/{Vendor}/draft_test_cases.json"]
  xmindout["階段四：XMind 輸出與驗證\nmetersphere_xmind_writer.py\n→ output/{Vendor}/{Vendor}_test_cases.xmind"]

  user -->|"執行指令"| cli
  user -->|"執行獨立實驗"| phase0
  phase0 -.->|"唯讀讀取頁面"| confluence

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

  class user,confluence,phase0 toneIndigo
  class vendor_web,gen toneMint
  class cli toneTeal
  class vendor,read_iso toneAmber
  class ingest,xmind_src toneBlue
  class xmindout toneRose
```

### 2. 各階段輸入與輸出檔案規格

| 階段 | 對應指令 / 入口 | 需要的輸入檔案 | 搜尋 / 預設位置 | 產出位置與主要檔案 |
| :--- | :--- | :--- | :--- | :--- |
| **階段一：廠商文件處理**（`new-vendor` 自動流程） | `python main.py new-vendor <Vendor>`（`src/new_vendor_main.py`） | **`Vendor_<Vendor>.doc`**（優先）或 **`Vendor_<Vendor>.docx`**（不分大小寫） | 由 `--input-root`（預設 `.`）遞迴搜尋（忽略 `.git`、`output`、`__pycache__`），通常放在 `new_vendor_source/`；多檔同名會互動選擇 | `new_vendor_detail/<Vendor>/`（`api_summary.md`、`endpoints.json`、`error_codes.json`、`capability_profile.json`、`vendor_master_checklist.json`、`game_codes.json`、`raw_doc.json`、`source_meta.json`） |
| **階段一：廠商文件處理**（獨立 `doc` 指令） | `python main.py doc`（`src/doc_reader_main.py`） | **`.doc`**（Confluence MIME/HTML 匯出）、**`.docx`**、**`.html`**、**`.htm`** | 預設掃描 `new_vendor_source/`，或透過 `--input` 指定單檔／資料夾 | 同上（`new_vendor_detail/<Vendor>/`） |
| **階段一補充：PDF / HTML / URL 讀取** | `python main.py read`（`src/MarkItDown_reader_main.py`） | **`.pdf`**、本機 **`.html`** 或遠端 **`--url`** | 透過 `--input` 或 `--url` 指定（獨立流程，不自動餵給 `new-vendor` / `generate`） | `new_vendor_detail/<Vendor>/vendor_markdown/`（`full_text.md`、manifest 與 JSON 索引） |
| **階段二：歷史知識擷取**（`new-vendor` 自動流程） | `python main.py new-vendor <Vendor>`（內部呼叫 `xmind_reader_main.py`） | **固定讀取 `user_behavior_map.xmind`**（不分大小寫） | 由 `--input-root`（預設 `.`）遞迴搜尋，通常放在 `input_xmind/`；多檔同名會互動選擇 | `xmind_detail/User_Behavior_map/`（`summary/`、`modules/`、`tags/`、`markdown/`、`raw/`、`source_meta/`） |
| **階段二：歷史知識擷取**（獨立 `xmind` 指令） | `python main.py xmind`（`src/xmind_reader_main.py`） | 任意 **`*.xmind`**（例如既有廠商案例 `<Vendor>_test_cases.xmind` 或 `User_Behavior_map.xmind`） | 預設掃描 `input_xmind/`，或透過 `--input` 指定單檔／資料夾 | `xmind_detail/<Vendor>/`（依檔名推斷或由 `--vendor` 指定） |
| **階段三與四：測試生成與 XMind 輸出** | `python main.py generate --vendor <Vendor>`（`src/generator_main.py`） | `new_vendor_detail/<Vendor>/` + `xmind_detail/User_Behavior_map/`；選用 `--human-xmind <工作版.xmind>`（需含 `merge_key:`） | `--vendor-detail new_vendor_detail`、`--xmind-detail xmind_detail` | `output/<Vendor>/`（`draft_test_cases.json`、`<Vendor>_test_cases.xmind`、`<Vendor>_test_cases_no_merge_key.xmind`、驗證報告、摘要與 merge manifest） |

### 3. 新廠商整合端到端時序圖（`new_vendor_main.py`）

```mermaid
%%{init: {'sequence': {'actorMargin': 70, 'messageMargin': 46, 'boxMargin': 16, 'noteMargin': 14, 'width': 165}}}%%
sequenceDiagram
  autonumber
  actor Engineer as 工程師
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

### 4. 子系統細部管線圖

#### 4.1 資料輸入管線：廠商文件處理與歷史知識擷取

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 30, 'rankSpacing': 55, 'padding': 16}}}%%
flowchart LR
  subgraph lane_doc["階段一（主流程）：Confluence 廠商文件"]
    confluence(("new_vendor_source/\nVendor_{Vendor}.doc / .docx\n(獨立 doc 亦支援 .html/.htm)")) -->|"輸入文件"| doc_reader["文件讀取器 (doc_reader_main.py)"]
    doc_reader -->|"解析"| doc_parse["文件解析器 (doc_parser.py)"]
    doc_reader -->|"擷取"| doc_extract["廠商細節擷取 (doc_extractor.py)"]
    doc_extract -->|"相依性"| param_dep["參數相依性分析 (parameter_dependency.py)"]
    doc_reader -->|"匯出"| doc_export["廠商細節匯出 (doc_exporter.py)\n→ new_vendor_detail/{Vendor}/"]
  end

  subgraph lane_read["階段一（補充流程）：PDF / HTML / URL"]
    web_src(("廠商 .pdf / 本機 .html\n或遠端 --url")) -->|"main.py read"| md_reader["統一讀取器 (MarkItDown_reader_main.py)"]
    md_reader -->|"遠端抓取"| url_fetch["URL 抓取 (url_fetcher.py)"]
    md_reader -->|"轉換與正規化"| md_out["正規化與索引 (MarkItDown_reader/)\n→ vendor_markdown/"]
  end

  subgraph lane_xmind["階段二：歷史知識擷取（XMind）"]
    xmind_file(("input_xmind/\nnew-vendor 固定讀 user_behavior_map.xmind\n獨立 xmind 可讀任意 *.xmind")) -->|"輸入 XMind"| xmind_in["XMind 讀取器 (xmind_reader_main.py)"]
    xmind_in -->|"解析"| xmind_parse["XMind 解析器 (xmind_parser.py)"]
    xmind_in -->|"擷取"| k_extract["測試案例擷取 (knowledge_extractor.py)"]
    xmind_in -->|"分塊"| k_chunk["知識分塊 (knowledge_chunker.py)"]
    xmind_in -->|"匯出"| k_export["知識匯出器 (exporters/)\n→ xmind_detail/{Vendor}/"]
  end

  classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
  classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
  classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d

  class confluence toneIndigo
  class web_src toneMint
  class doc_reader,doc_parse,doc_extract,param_dep,doc_export,md_reader,url_fetch,md_out toneAmber
  class xmind_file,xmind_in,xmind_parse,k_extract,k_chunk,k_export toneBlue
```

#### 4.2 核心產出管線：測試案例生成與 XMind 輸出

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 30, 'rankSpacing': 55, 'padding': 16}}}%%
flowchart LR
  vendor_in(("new_vendor_detail/{Vendor}/\nendpoints / error_codes /\ncapability_profile / checklist"))
  xmind_in(("xmind_detail/User_Behavior_map/\nmodules/*.json"))
  human_in(("選用 --human-xmind\n含 merge_key: 的工作版 .xmind"))

  gen_cli["生成入口 (generator_main.py)"]

  subgraph stage_ctx["上下文與策略"]
    ctx["生成上下文 (case_generation_context.py)"]
    err_pol["多錯誤策略 (multi_error_policy.py)"]
    ref_sel["參考案例選擇器 (reference_selector.py)"]
  end

  subgraph stage_draft["草稿建構與驗證"]
    draft["草稿建構器 (draft_builder.py)"]
    ep_ana["Endpoint 分析 (endpoint_analyzer.py)"]
    beh_map["使用者行為對應 (user_behavior_mapping.py)"]
    draft_val["草稿驗證器 (draft_validator.py)"]
    draft_schema["草稿結構定義 (draft_schema.py)"]
  end

  subgraph stage_merge["人工修改合併"]
    human_merge["人工修改 XMind 合併器 (human_xmind_merger.py)"]
  end

  subgraph stage_out["XMind 輸出 (output/{Vendor}/)"]
    writer["MeterSphere XMind 寫入器\n{Vendor}_test_cases.xmind\n(可選 _no_merge_key.xmind)"]
    validator["XMind 驗證器 (xmind_validator.py)\nvalidation_report.json"]
  end

  vendor_in --> gen_cli
  xmind_in --> ref_sel
  human_in -.->|"合併人工編輯"| human_merge

  gen_cli -->|"建立上下文"| ctx
  ctx -->|"選擇錯誤策略"| err_pol
  ctx -->|"挑選參考分類"| ref_sel

  gen_cli -->|"建構草稿"| draft
  draft -->|"分析 Endpoint"| ep_ana
  draft -->|"對應行為"| beh_map

  draft_val -->|"檢查 Schema"| draft_schema
  draft_val -->|"檢查行為對應"| beh_map

  gen_cli -->|"合併人工修改"| human_merge
  human_merge -->|"使用 Schema"| draft_schema

  gen_cli -->|"寫入案例"| writer
  gen_cli -->|"回讀驗證"| validator
  draft_schema -.->|"案例 Schema"| writer
  draft_val -.->|"驗證草稿"| writer
  beh_map -.->|"行為對應"| writer

  classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
  classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
  classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
  classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554

  class vendor_in toneAmber
  class gen_cli,ref_sel,ctx,err_pol,draft,ep_ana,beh_map,draft_val,draft_schema,human_merge toneMint
  class writer,validator toneRose
  class xmind_in,human_in toneBlue
```


## 近期更新

- Rovo MCP contract 已升級至 v2：使用 `https://mcp.atlassian.com/v2/mcp`、`getAccessibleAtlassianResources` 與 `getConfluenceContent`。
- Phase 0 runner 新增 `--read-url`，可直接將單一 private Confluence page 讀成 Markdown 並輸出到終端；此模式不是完整 Hard Gate。
- API parameter generator 支援 vendor-specific multi-error policy；同一 Vendor 有多個文件化錯誤碼時，會依 mutation kind 選擇對應錯誤。
- Doc extractor 會從 parameter description 或 request example 標記 nullable 欄位；generator 對這類欄位產生 JSON `null` 測項。
- ISO-8601 time string 新增 wrong-format 測項；numeric/bool 的 wrong-type 測項優先使用 string，數值欄位也會覆蓋 `0`、負數與 decimal boundary。
- Currency validation step 統一命名為 `Input invalid currency`。

## 安裝方式

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

主要依賴：`lxml`、`python-docx`、`beautifulsoup4`、`markdownify`、`pymupdf4llm`。

如需執行 Rovo MCP Phase 0，另安裝隔離依賴：

```bash
pip install -r requirements-phase0.txt
```

Phase 0 目前固定使用 `mcp==2.1.1`。SDK 升級會使既有 tool-schema contract 失效，必須重新執行 Phase 0。

### macOS 相容性

核心流程（doc reader、draft builder、test case generator、XMind writer）使用 `pathlib`、`json`、`zipfile` 和 UTF-8 讀寫，沒有綁定 Windows 路徑或 shell 指令。macOS / Linux 請使用 `python3` 執行即可。

URL reader 有 Windows PowerShell fallback，但只會在 Windows 上啟用；macOS 會走 `urllib` 與 Playwright browser fallback。PDF / URL 額外流程仍需對應套件與 runtime 可用。


## 執行方式

Production pipeline 統一透過 `main.py` 進入，支援 `xmind`、`doc`、`read`、`generate`、`new-vendor` 五個子命令。Phase 0 使用獨立 script，不是 `main.py` 子命令。

> macOS / Linux 若沒有 `python` 指令，請將以下範例中的 `python` 改為 `python3`，例如 `python3 main.py xmind`。

### XMind 知識庫讀取

```bash
# 掃描 input_xmind/ 列出可處理檔案
python main.py xmind

# 指定單一檔案
python main.py xmind --input EGTDigital_test_cases.xmind

# 指定 Vendor 名稱
python main.py xmind --input EGTDigital_test_cases.xmind --vendor EGTDigital
```

### Vendor 文件解析

```bash
python main.py doc --input Vendor_Esoterica.doc
python main.py doc --input Vendor_Esoterica.doc --vendor Esoterica
python main.py doc --input Vendor_Esoterica.doc --vendor Esoterica --force
```

Doc reader 會依文件章節順序抽取 endpoint 的 request / response `<pre>` 範例。支援 JSON body，也支援 GET 常見的 URL encoded query，例如 `?token=abc&amount=100` 會轉成 JSON object。若 source file 未變更會跳過重建；調整 parser 或想重新產出 `new_vendor_detail/<Vendor>/` 時請加 `--force`。

### Rovo MCP Confluence Phase 0

目前完成的是**唯讀 capability spike 與 Hard Gate evidence runner**，尚未新增 `python main.py doc --confluence-url ...`。Phase 0 不會呼叫 Confluence write tool、不會修改既有 Vendor output，也不會把 private page body 寫入 repository 或 evidence。

準備方式：

1. 複製 `phase0/fixture_manifest.example.json` 為 `phase0/fixture_manifest.local.json`，換成九類受控測試頁。`long_content` 必須超過 20,000 字並保留 begin/middle/end markers。
2. 複製並完成 `admin_attestation.example.json`、`failure_observations.example.json`；`.local.json` 已被 gitignore。
3. 從 secret manager 或 shell environment 注入 credential，不可放在 CLI argument 或 JSON 檔案。

Rovo MCP 必要環境變數：

```text
ROVO_MCP_URL=https://mcp.atlassian.com/v1/mcp/authv2
ROVO_MCP_ALLOWED_SITES=company.atlassian.net
ROVO_MCP_EMAIL=...              # personal Basic auth
ROVO_MCP_API_TOKEN=...          # personal Basic auth
ROVO_MCP_API_KEY=...            # service-account Bearer auth
```

如需驗證 REST API v2 storage-format Plan B，再設定：

```text
CONFLUENCE_REST_AUTH_MODE=basic|bearer
CONFLUENCE_REST_EMAIL=...        # Basic only
CONFLUENCE_REST_API_TOKEN=...    # Basic only
CONFLUENCE_REST_BEARER_TOKEN=... # Bearer only
```

先執行不連網的 preflight：

> 下列多行命令使用 macOS/Linux 的 `\`；Windows PowerShell 請改用反引號 `` ` ``，或參考 [ROVO_PHASE0_RUNBOOK.md](ROVO_PHASE0_RUNBOOK.md) 的 PowerShell 範例。

```bash
python scripts/run_rovo_phase0.py \
  --manifest phase0/fixture_manifest.local.json \
  --admin-attestation phase0/admin_attestation.local.json \
  --failure-observations phase0/failure_observations.local.json \
  --include-rest \
  --preflight-only \
  --evidence phase0-evidence/preflight.json
```

Preflight 固定輸出 `status: pending` 並以 exit code `2` 結束，表示尚未執行 live calls，不是程式錯誤。

執行完整 live spike：

```bash
python scripts/run_rovo_phase0.py \
  --manifest phase0/fixture_manifest.local.json \
  --auth-mode personal \
  --auth-mode service_account \
  --admin-attestation phase0/admin_attestation.local.json \
  --failure-observations phase0/failure_observations.local.json \
  --include-rest \
  --evidence phase0-evidence/phase0.json
```

Evidence 狀態：

| 狀態 | 意義 |
|---|---|
| `pass` | Basic/Bearer、九類 fixtures、admin checklist 與 failure matrix 全部通過；仍需人工簽核 evidence |
| `pending` | Live credential、管理員證據或 failure observations 尚未完成；不得進入 Phase 1 |
| `fail` | Required tool/schema、site mapping、內容完整性、截斷或 REST same-version 驗證失敗 |

Evidence 只保存 hash、數量、tool schema、錯誤分類與 gate decision；不保存 Authorization、token、email、page body/title、完整 URL query、cloud ID 或 continuation cursor。完整建置與操作細節請看 [ROVO_PHASE0_RUNBOOK.md](ROVO_PHASE0_RUNBOOK.md)，開發設計請看 [ROVO_MCP_CONFLUENCE_SERVICE_DEVELOPMENT_PLAN.md](ROVO_MCP_CONFLUENCE_SERVICE_DEVELOPMENT_PLAN.md)。

### URL 補充讀取

```bash
python main.py read --url https://vendor.example.com/api-docs --vendor NewVendor
python main.py read --url http://docs.gpk.asia/seamless-wallet --vendor GPK --username gpkdoc --password gpkdoc
python main.py read --input exported_vendor_doc.html --source-url https://vendor.example.com/api-docs --vendor NewVendor
```

### PDF 補充讀取

```bash
python main.py read --input Vendor_API_Spec.pdf --vendor Vendor
```

### 測試案例生成

```bash
python main.py generate --vendor Esoterica
python main.py generate --vendor CasinoGate --human-xmind input_xmind/CasinoGate_test_cases_copy.xmind
python main.py generate --vendor CasinoGate --human-xmind input_xmind/CasinoGate_test_cases_copy.xmind --no-merge-key-copy
```

### New Vendor 一次執行流程

`new-vendor` command 會從 repo 內遞迴搜尋 `user_behavior_map.xmind` 與
`Vendor_<Vendor>.doc` / `.docx`，檔名比對不分大小寫；若找到多個同名檔案，會列出路徑與建立時間讓使用者選擇。

Windows：

```bash
python main.py new-vendor Veligames
python run_new_vendor.py Veligames
```

macOS / Linux：

```bash
python3 main.py new-vendor Veligames
python3 run_new_vendor.py Veligames
```

`Veligames` 可替換成任何 vendor 名稱，例如 `CasinoGate` 或 `Vibra_Gaming`。

舊的 `run_new_vendor.py Veligames` 仍保留作為相容入口，內部會轉呼叫 `main.py new-vendor Veligames`。

兩個入口共用 `src/new_vendor_main.py` 的 `build_new_vendor_parser()`：

- `python run_new_vendor.py Veligames`：簡化入口，只接受 vendor 名稱。
- `python main.py new-vendor Veligames`：完整入口，可使用 `--input-root`、`--output`、`--force` 等 pipeline options。
- `run_new_vendor.py -h` 與 `main.py new-vendor -h` 會依入口顯示各自適用的說明，但 vendor argument 的定義只維護一份。

一次執行：建立 draft JSON → 產生 API parameter validation 與 User Behavior 案例 → 輸出 XMind → 回讀驗證。

API parameter test 會優先使用 doc reader 抽到的 request / response pre。request/response 範例不會從 parameter table 自產 sample；抓不到 pre 時輸出 `{}`，讓缺資料明確暴露。API parameter case 的參數順序會依 request pre 的欄位順序排列，pre 沒出現但 parameter table 有列的欄位會排在後面。

若提供 `--human-xmind`，generate 流程會先重新產生最新 base cases，再把人工維護的 XMind copy 合併回新版 draft。合併時會以 visible `merge_key:<stable_case_id>` 作為主要 matching key，保留人工調整過的 case title、steps、XMind markers，並透過 `<Vendor>_human_merge_manifest.json` 判斷人工刪除、新增與下一輪 merge 狀態。API parameter steps 由 generator 重新產生，不用 human copy 的舊 steps 覆蓋，避免 vendor doc 更新後留下過期預期結果。

`merge_key` 是工作用 XMind 的穩定合併錨點；若需要交付不含 key 的乾淨 XMind，可加 `--no-merge-key-copy` 另輸出 no-key copy。不要拿 no-key copy 當下一輪 `--human-xmind` 來源。完整設計、限制與後續改善請看 [HUMAN_XMIND_MERGE_PLAN.md](HUMAN_XMIND_MERGE_PLAN.md)。

`--show-case-id` 目前只是相容舊 CLI 的 deprecated option；工作用 XMind 會固定寫入 `merge_key:` topics。

輸出位置：

```text
output/<Vendor>/
  draft_test_cases.json
  <Vendor>_test_cases.xmind
  <Vendor>_test_cases_validation_report.json
  <Vendor>_test_cases_summary.md
  <Vendor>_human_merge_report.md
  <Vendor>_human_merge_manifest.json
  <Vendor>_test_cases_no_merge_key.xmind  # only when --no-merge-key-copy is used
```


## 核心設計概念

### 資料夾用途

| 資料夾 | 存放資料 | 設計原因 |
|---|---|---|
| `input_xmind/` | 原始 XMind 測試知識庫 | 人工維護的黃金參考來源，不動 |
| `new_vendor_source/` | 原始 Vendor API 文件（doc/html） | 保留原始文件，reader 可以重複執行 |
| `new_vendor_detail/` | Vendor 知識中間格式 | 結構化的 API 知識，供 Codex 和 generator 讀取 |
| `xmind_detail/` | XMind reader 輸出（chunk + Markdown） | AI 友好的知識切分結果 |
| `output/` | draft JSON + 生成的 XMind | AI 工作檔和最終產出 |

### 為什麼把 JSON 拆成 chunk

**目的：減少 AI token 消耗。**

原始 XMind 的 raw JSON 可能很大（幾千個 topic、上千個測試案例），如果 AI 一次讀完整個檔案會浪費大量 token 在不相關的內容上。所以設計了分層讀取：

- `summary.json`：只有統計數字，幾百 token 就能了解全局
- `modules/*.json`：按模組切分，AI 只讀需要的模組
- `tags/*.json`：按標籤切分（positive / negative / boundary 等），AI 依測試意圖讀取
- `markdown/*.md`：更易讀的版本，適合快速瀏覽
- `raw/*.json`：完整原始資料，只在除錯時使用

**增量更新**：程式會比對 SHA256 和統計數字，只有檔案真正改變時才重建。如果只有少數 case 內容更新，只做 case-level 替換，不重建全部 chunk。


### 增量處理策略

- `topic_count`、`test_case_count` 與 SHA256 都相同 → 略過重建
- SHA256 不同但統計相同 → case-level update（用 `content_hash` 判斷替換）
- `test_case_count` 增加 → 只追加新案例
- `topic_count` 或 `test_case_count` 減少 → 保留既有知識，不刪除
- topic 數變動但 case 沒增加 → 只更新 raw JSON


## 專案架構

```text
input_xmind/                          XMind 來源
new_vendor_source/                    Vendor 文件來源
new_vendor_detail/
  <Vendor>/
    api_summary.md                    API 摘要（Codex 入口）
    endpoints.json                    結構化 endpoint 清單
    error_codes.json                  Error code 對照
    capability_profile.json           Vendor 支援能力
    vendor_master_checklist.json      Vendor 功能 checklist
    game_codes.json                   遊戲代碼/類型表格
    raw_doc.json                      解析後原始段落/表格
    source_meta.json                  來源檔 meta
    vendor_markdown/                  獨立 read 流程輸出
xmind_detail/
  <Vendor>/
    summary/                          統計與報告
    modules/                          按模組切分 JSON
    tags/                             按標籤切分 JSON
    markdown/                         AI 友好 Markdown
    raw/                              原始 parse 結果
    source_meta/                      來源檔 meta
output/
  <Vendor>/
    draft_test_cases.json             工作 draft（含生成案例）
    <Vendor>_test_cases.xmind         生成的 XMind
    <Vendor>_test_cases_validation_report.json
    <Vendor>_test_cases_summary.md    生成案例摘要與分類統計
    <Vendor>_human_merge_report.md    human copy merge 報告
    <Vendor>_human_merge_manifest.json
    <Vendor>_test_cases_no_merge_key.xmind  可選，乾淨交付 copy
phase0/                                Phase 0 manifest／attestation 範本
phase0-evidence/                       Live evidence（gitignored，不可提交）
scripts/
  run_rovo_phase0.py                   Read-only Phase 0 runner
main.py                               CLI 統一入口
src/
  xmind_reader_main.py                XMind 流程控制
  doc_reader_main.py                  Doc 流程控制
  MarkItDown_reader_main.py             統一 read CLI
  generator_main.py                   Generate 流程控制
  parser/                             XMind 解析
  extractor/                          知識抽取
  chunker/                            知識切分
  exporters/                          JSON/Markdown 匯出
  doc_reader/                         文件解析與抽取
    confluence_phase0.py              Phase 0 MCP/REST capability、完整性與 evidence gate
  pdf_reader/                         PDF 解析
  url_reader/                         URL 抓取與解析
  generator/                          Draft 建立、Schema、驗證、案例生成
  xmind_writer/                       XMind 寫入與驗證
```


## 各檔案功能說明

### 統一入口

| 檔案 | 功能 |
|---|---|
| `main.py` | CLI 統一入口，提供 `xmind`、`doc`、`read`、`generate`、`new-vendor` 五個子命令，委派給對應流程執行。Phase 0 維持獨立 script。 |

### XMind 流程 (`python main.py xmind`)

| 檔案 | 功能 |
|---|---|
| `xmind_reader_main.py` | 流程主控制器。解析 CLI 引數，依序呼叫 parser → extractor → chunker → exporter，並做增量處理決策（skip / full / incremental / preserve / raw_only）。 |
| `xmind_reader/xmind_parser.py` | XMind 解析核心。解開 ZIP、自動偵測 `content.json` 或 `content.xml`，解析為 sheets → topics 樹狀結構，辨識 `case：` 開頭的測試用例並抽出結構化欄位；會讀取 `merge_key:`、markers、notes、labels、hyperlinks 等可支援欄位。 |
| `extractor/knowledge_extractor.py` | 知識抽取。推斷 module / api_name，用 18 種關鍵字規則自動打 tags，抽取 validation_points / db_checks，計算 content_hash 供增量更新。 |
| `chunker/knowledge_chunker.py` | 知識切分。依 module 和 tags 切分為 chunk，用 SequenceMatcher 偵測 ≥92% 相似度的疑似重複 case。 |
| `exporters/json_exporter.py` | JSON 匯出。輸出 raw、source_meta、summary、extraction_report、duplicate_report、chunks。 |
| `exporters/markdown_exporter.py` | Markdown 匯出。每個模組一個 `.md`，依 primary tag 分組列出案例。 |

### Doc Reader 流程 (`python main.py doc`)

| 檔案 | 功能 |
|---|---|
| `doc_reader_main.py` | 流程主控制器。檢查 `source_meta.json` 判斷是否已處理，未變更則跳過。 |
| `doc_reader/doc_parser.py` | 文件解析。`.doc` 走 MIME/HTML 解碼，`.docx` 走 python-docx，`.html` 走 lxml。輸出段落、表格（含 checkbox）、連結，並保留 `<pre>` / code block 內容。 |
| `doc_reader/doc_extractor.py` | Vendor API 知識抽取。提取 endpoints（regex）、error codes、vendor master checklist、capability profile（關鍵字規則 + checklist 優先）、request/response parameter tables，以及 doc code block 中的 request / success / error response example。pre 解析優先照章節中的 `request` / `response` 標題分配，支援 JSON body 與 GET URL encoded query。 |
| `doc_reader/doc_exporter.py` | 匯出 api_summary.md、endpoints.json、error_codes.json、capability_profile.json、vendor_master_checklist.json、game_codes.json、source_meta.json、raw_doc.json。`api_summary.md` 會列出 Pre Check，標示每個 endpoint 是否抓到 request / response / error response pre。 |

### Rovo MCP Phase 0（獨立 spike）

| 檔案 | 功能 |
|---|---|
| `scripts/run_rovo_phase0.py` | Phase 0 CLI。執行 manifest/config preflight，或以 personal Basic + service-account Bearer 完成 live read-only spike；輸出 sanitized evidence。 |
| `doc_reader/confluence_phase0.py` | 驗證 required tools、tool schema、host → cloudId 唯一映射、MCP response envelope、Markdown inventory、continuation/cursor、payload limits、REST storage DOM inventory與 Rovo/REST page version 一致性。 |
| `phase0/*.example.json` | 九類 fixture manifest、admin checklist 與 failure matrix 範本。實際 `.local.json` 不提交。 |
| `tests/test_confluence_phase0.py` | Synthetic contract tests，涵蓋 schema mismatch、empty/malformed response、ambiguous Markdown、cursor loop、截斷上限、REST complex structure、event-loop guard 與 evidence secret redaction。 |
### 統一文件讀取流程 (`python main.py read`)

PDF／HTML 經 MarkItDown 轉換，再正規化成 full_text.md，由共用 reader 輸出 JSON。所有結果都直接放在 `new_vendor_detail/<Vendor>/vendor_markdown/`，不再建立來源或版本子資料夾。`pdf`／`url` 舊 CLI 已移除；詳細流程見 [使用說明](MARKDOWN_READER_USAGE.md)。

| 模組 | 功能 |
|---|---|
| `MarkItDown_reader_main.py` | 統一 read CLI 與階段參數驗證。 |
| `MarkItDown_reader/` | 轉換、正規化、canonical Markdown reader、flat manifest 與 JSON 輸出。 |

遠端抓取仍共用底層 `url_reader/url_fetcher.py`；明確指定 legacy PDF converter 時沿用 `pdf_reader/pdf_markdown_reader.py`。這些底層模組不提供舊 CLI。

### Generate 流程 (`python main.py generate`)

| 檔案 | 功能 |
|---|---|
| `generator_main.py` | 流程主控制器。依序：build_draft → generate_test_cases → write_xmind → validate。 |
| `generator/draft_builder.py` | Draft JSON 鷹架。讀取 capability_profile / endpoints / error_codes / checklist，組合 draft 檔。包含 endpoint 角色推斷、前置條件模板、generation_mapping（category → XMind section 對應表）。 |
| `generator/draft_schema.py` | Draft schema 常數。定義 `SCHEMA_VERSION`、XMind 欄位標籤、API parameter test 合約、allowed output sections、category → section mapping、required/optional 欄位、negative keywords。 |
| `generator/draft_validator.py` | Draft JSON 驗證器。檢查 required fields、output_section 合法性、category → section routing、scenario 格式、preconditions/remarks 標籤、steps 完整性、expected_error、id 唯一性。 |
| `generator/case_generation_context.py` | 生成上下文。從 draft 取出 generation context（capability_profile、endpoint_roles、endpoint_analysis、error_codes、game_codes），選擇 parameter error code，產生預設測試帳號。 |
| `generator/endpoint_analyzer.py` | Endpoint topology / parameter semantics 分析器。從 endpoint role 和 request parameters 判斷 betAndSettle combined endpoint、multiple bets endpoint 形態、settlement 是否有 round-end control parameter / jackpot control parameter。 |
| `generator/reference_selector.py` | 參考知識選擇。依 capability_profile + endpoint_analysis 選擇 mandatory、conditional mandatory、capability-specific categories，並找出對應的 xmind_detail chunk 檔案作為參考。 |
| `generator/test_case_generator.py` | 測試案例生成器。遍歷每個 endpoint 的 request parameters，產生 required/optional/array 參數測項；API parameter remarks 和 expected response 使用 doc pre，沒有 pre 就輸出 `{}`，不自產 response sample；若 error response pre 看起來是 parameter validation shape，會沿用該 shape 並替換 code 欄位；同時從 User_Behavior_map 參考案例產生 Launch Game、Bet and Settle、Cancel Bet、Balance、Game type 等 User Behavior 測項。 |
| `generator/human_xmind_merger.py` | Human-edited XMind merge。以 `merge_key:<stable_case_id>` 對齊新舊 case，保留 human scenario / steps / markers，追蹤人工新增與刪除，並刷新舊的 API payload remarks，避免 launch-game payload 或舊 error sample 污染新版案例。 |
| `generator/test_case_summary.py` | 產生 `<Vendor>_test_cases_summary.md`，統計 User Behavior / API parameter test 數量、抽到的 User_Behavior_map 分支與 endpoint topology 摘要。 |
| `xmind_writer/metersphere_profile_extractor.py` | MeterSphere profile 提取。從 golden XMind 參考檔抽出 case 欄位風格、topic 深度、writer guidance，供 writer 遵循。 |
| `xmind_writer/metersphere_xmind_writer.py` | XMind 寫入器。將驗證過的 draft 寫為 XMind ZIP（content.json + metadata.json + manifest.json），依 output_section 建立層級結構，寫入 visible `merge_key:` topics 與 XMind markers；也可產生移除 merge key 的 no-key delivery copy。 |
| `xmind_writer/xmind_validator.py` | XMind 回讀驗證。用 xmind_reader 讀回生成的 XMind，比對 case 數量、scenario、層級結構是否正確。 |

### API Parameter Test 產生規則

- Request / success response / error response body 使用 doc pre 抽到的資料；缺 pre 時輸出 `{}`，不從 parameter table 自產 response sample。
- Error response pre 若看起來是 parameter validation shape，會沿用 doc pre 的 response shape，並把可辨識的 code 欄位替換成該測項選到的錯誤碼；若是 insufficient funds、duplicate、rollback 等交易錯誤 shape，則不拿來套 parameter validation。
- Request pre 支援 JSON body 與 GET URL encoded query；URL query 會轉為 JSON object，方便人類 review。
- Case 排序以 endpoint 為群組；endpoint 內的 request parameters 依 request pre 欄位順序排列，path parameter 仍會先產生。
- `amount Input negative number` 會優先關聯文件中包含 `Insufficient funds` / `Insufficient balance` 的 error code。
- rollback/refund 類 endpoint 若有 `amount`，會加上 `amount Input lower than bet_amount`。
- request 內若有 `currency`，會加上 `currency Input invalid currency`，並優先關聯 `Currency mismatch`。
- data type 測項會依 doc parameter type 命名，例如 string 參數產生 `input int`，int/bool 參數產生 `input string`；array/object 仍保留特殊測項。
- timestamp/time 類 sample value 會用目前 Unix timestamp 產生，避免固定舊時間。


## 測試

完整測試：

```bash
python -m unittest discover -s tests
```

只執行 Phase 0 contract tests：

```bash
python -m unittest tests.test_confluence_phase0 -v
```

Live Rovo/REST integration 不會在一般 test discovery 中執行；必須透過 `scripts/run_rovo_phase0.py` 明確 opt in。


## Codex 閱讀順序

### XMind 知識庫

1. 讀 `xmind_detail/<Vendor>/summary/summary.json`
2. 根據需求讀 `modules/*.json` 或 `tags/*.json`
3. 需要更易讀時讀 `markdown/*.md`
4. 追查來源時才讀 raw JSON

### 新 Vendor 生成

1. `output/<Vendor>/draft_test_cases.json`
2. `new_vendor_detail/<Vendor>/capability_profile.json`
3. `new_vendor_detail/<Vendor>/endpoints.json`
4. `new_vendor_detail/<Vendor>/error_codes.json`
5. 必要時才讀 `api_summary.md`
6. 對照既有 `xmind_detail/<Vendor>/modules/*.json`
7. PDF／HTML／URL 額外文件使用獨立的 `main.py read`，先看 `vendor_markdown/` 的 manifest 與索引，再讀需要的 Markdown／JSON
8. 除錯時才讀 `raw_doc.json` 或 `vendor_markdown/full_text.md`

DOC/HTML reader output 是 generator 的主要來源；`read` 產物目前不會自動餵入 `generate` 或 `new-vendor`。


## 已知限制

- `.doc` 主要支援 Confluence 匯出的 MIME/HTML Word 檔；舊式二進位 Word 需先轉 `.docx`。
- capability profile 是規則式偵測，仍需人工確認。
- endpoint method 如果文件沒有清楚標示，會顯示 `unknown`。
- Word 圖片、截圖、流程圖中的文字不會自動 OCR。
- PDF Reader 不做 OCR；掃描版或圖片型 PDF 只輸出 validation report。
- URL 靜態抓取不一定能處理 JavaScript render 的文件（Stoplight、Swagger UI、Redoc）。
- User Behavior 目前是參考案例改寫，不是完整 business-flow payload composer。
- Rovo MCP 目前只完成 Phase 0 runner，尚未接入 `main.py doc`、extractor 或 exporter；不得把 `status: pending` 視為 Hard Gate 通過。
- Live Phase 0 需要 organization admin 設定、兩種測試 identity、受控 fixture pages 與 failure observations；repository 內只有 synthetic fixtures，不含 private Confluence body。


## Vendor Doc Reader 目前限制與改進方向

目前限制：

- Confluence 匯出的 `.doc` 表格如果欄位跨列、換行或 section 標題包含多個 endpoint，request / response table 可能會配錯 endpoint。
- 文件中的 GET request URL example 若以 `?key=value` 或完整 URL query 形式放在 pre，會被轉成 JSON object；若只出現在一般文字段落，仍不一定會被保留下來。
- response format 若只出現在非 JSON 文字段落，仍不一定能完整抽取。
- request / response example 只從 doc pre 抽取，不會從 parameter table 自產 sample；缺 pre 時會在 `api_summary.md` 的 Pre Check 顯示 `N`。
- error response example 只從 error response pre 抽取；沒有 error response pre 時，API parameter expected response body 會是 `{}`。若 error response pre 是 parameter validation shape，generator 可能只替換其中的 code 欄位。
- `game code` 表格欄位空白時使用 fallback。
- 個別 step 內的 parameter normal value 仍可能用 heuristic 補值，仍可能和 vendor 真實格式不同。

改進方向：

- 增強 code block / URL example extractor，保留原始 request URL、JSON body、success/error response 與 `example_source`，並在抓不到 pre 時提供更清楚的 parser 調整線索。
- 增加 endpoint section parser profile，處理同一 heading 包含多個 endpoint 的情況。
- 建立 parameter value generator profile，依 type / description / enum / format 產生更接近 vendor 文件的值。
- 強化 error code selector，依 parameter name / endpoint role 選擇更準確的 error code。
- 在 validation report 中列出使用 heuristic 的欄位，方便人工 review。


## PDF / URL Reader 目前限制與改進方向

PDF Reader 限制：

- 依賴可抽取文字，不做 OCR。
- `pymupdf4llm` 不可用時 fallback 到 `pdfplumber`，品質較不穩定。
- 從網頁列印的 PDF 可能混入頁首、頁尾、導覽列。
- 章節標題若非 Markdown heading，需靠 regex 判斷，可能漏抓。
- 複雜表格只做基本 Markdown 化。

URL Reader 限制：

- 靜態抓取不一定能處理 JavaScript render 文件。
- Playwright fallback 需要可用的 Chromium binary。
- 企業網路、憑證、代理、Cloudflare 可能導致抓取失敗。
- 不處理複雜登入流程、SSO、MFA、cookie session。
- Stoplight 類文件尚未直接讀取底層 OpenAPI schema。
- 多 URL vendor 仍需逐頁處理。

PDF Reader 改進方向：

- 加入 OCR 選項。
- 強化表格解析，輸出 JSON schema。
- 增加 endpoint/action 偵測規則。
- 加入頁首頁尾清理。
- 建立 extraction report 標記抽取信心度。

URL Reader 改進方向：

- 優先偵測 OpenAPI / Swagger JSON schema。
- 支援多 URL 合併。
- 將 parameters / error codes 從 section text 結構化為 JSON。
- 增加 browser fallback 快取。
- 加入 source hash / fetched_at 跳過未變更文件。


## 未來擴充方向

詳細規格請參考 [GENERATION_PLAN.md](GENERATION_PLAN.md)。

### User Behavior 案例生成

目前 `test_case_generator.py` 已能產生部分 User Behavior cases，來源是 `xmind_detail/User_Behavior_map/modules` 的參考案例，再依 Vendor endpoint、game code、request/response example 做改寫。

**方案：Scenario Templates XMind**

長期仍建議手動維護一份 `scenario_templates.xmind`，以 category 驅動、配合 `capability_profile.supports`，透過現有 xmind_reader 管線分解成 JSON chunks 後供 generator 使用。

```
xmind_detail/scenario_templates/   ← 資料夾已建立，等待 XMind 完成
```

XMind 結構分為兩層：

- **Mandatory**：不管 vendor capability 為何都要產生的必要測項（launch game、balance、bet、settlement、rollback）。Amount precision 屬於 `API parameter test`，不進入 User Behavior。
- **Conditional Mandatory**：屬於必要測項，但必須先由 API doc 形態判斷是否可套用。例如 `BetAndSettle` 只有在偵測到 combined bet-and-settlement endpoint 時才選入，最後仍放在 `User Behavior > Bet and Settle`。
- **Capability: xxx**：先依 `capability_profile.supports[xxx]` 決定是否選入，再依 `endpoint_analysis` 選擇正確分支（multiple_bets、multiple_settlements、rollback_settlements、cancel_bet、jackpot、idempotency 等）。`jackpot` 與 `free_spin` 只要 vendor capability 宣告支援就載入；即使 capability 未標記，`free_spin_control` parameter semantics 仍可補選 FreeSpin cases。

`endpoint_analyzer.py` 會把完整 endpoint / parameter table 壓縮成小型摘要，讓後續 generator 不必反覆讀完整 vendor doc，也避免抽錯 User Behavior template：

```text
endpoint_roles + request_parameters
  -> endpoint_analysis.endpoint_topology
  -> endpoint_analysis.parameter_semantics
  -> selected User_Behavior_map branch
```

目前已定義的分支：

- `Authenticate`：conditional mandatory。只要 `endpoint_analysis.endpoint_topology.authenticate.mode = endpoint_present`，就抽 `Authenticate > Mandatory > test cases` 底下所有案例。
  - `Authentication is necessary`：只有 API doc 確認 authenticate 是必要的，且沒 call 會回 unauthenticated / unauthorized / invalid token / missing session 類錯誤時才抽；輸出到 `User Behavior > Bet and Settle > Bet config`。
- `BetAndSettle`：conditional mandatory。只有 `endpoint_analysis.endpoint_topology.bet_and_settle.mode = combined_endpoint` 時才抽。
  - `has_round_end_control_parameter`：combined endpoint 有 round-end control parameter。
  - `no_round_end_control_parameter`：目前用不到，先不抽。
  - Source leaf 為 `BetAndSettle config` 時固定輸出到 `User Behavior > Bet and Settle > BetAndSettle config`，不拆成 Bet config 或 Settle config。
- `multiple_bets`
  - `one_bet_endpoint`：同一個 bet endpoint，可能靠 action/method parameter 控制；User_Behavior_map 結構為 `Multiple Bets > one_bet_endpoint > test cases`。
  - `two_bet_endpoint`：兩個分開的 bet-like endpoints，例如 Bet / Rebet；User_Behavior_map 結構為 `Multiple Bets > two_bet_endpoint > test cases`。
- `multiple_settlements`
  - `has_round_end_control_parameter`：settlement/result endpoint 有 round-end control parameter。
  - `no_round_end_control_parameter`：沒有 round-end control parameter，測項重點改看 transfer posting、balance change、idempotency / duplicate behavior。
- `FreeSpin`、jackpot、adjustment success 與 multiple-flow success 統一輸出到 `User Behavior > Bet and Settle > Game type > Main flow`。
- Bet、Settle、combined BetAndSettle 與 Cancel/rollback 的 config cases 分別輸出到 `Bet config`、`Settle config`、`BetAndSettle config`、`Cancel config`。
- `Special accounts`、`Player / Game status` 優先依 source path leaf 路由；title keyword 只作舊資料 fallback。
- XMind writer 會預建 canonical tree；`BetAndSettle config` 採資料驅動，只有存在對應 cases 才建立，沒有資料時不輸出空節點。舊的 `Jackpot / FreeSpin`、`Adjustment`、`Vendor specific cases` 不再輸出。
- `Special test cases`：預留給未來擴充，目前 selector 會跳過，不會抽取或生成。

目前已實作：

- Mandatory / conditional mandatory 參考案例選取。
- Launch Game、Get Player balance，以及 Bet and Settle／Cancel Bet 下完整 canonical leaf sections。
- Game category cases 來自 `xmind_detail/User_Behavior_map` 的 Instant Win、Live game、Mini game、Poker game、Slot game、Table game、Video Bingo modules。
- Game category selection 以 Confluence `Vendor Master Check List > Game Type` 內每個 inline task 的 checked 狀態為準；reader 會保存 `available_values` 與 `selected_values`，未勾選項目不會因 game-code 字串而被加入。只有舊 detail 尚未包含 per-item checkbox metadata 時才 fallback 到 game-code table。
- Provider/game coverage 必須有 Confluence 明確 mapping；目前保留需求但不開發、不猜測 provider。
- 每筆生成的 User Behavior case 記錄 source module/path、mapping rule id 與 mapping status；inventory 對所有 source cases 做 mapped/excluded/unmapped accounting。
- Amount parameters 先從 Confluence 明確 decimal range 取得 `max_decimal`；找不到時預設 8，並同時生成 8 位成功與 9 位失敗邊界 steps。
- 非專門 Launch Game 的 User Behavior remarks / preconditions 使用和 API Parameter test 相同的 endpoint doc example。
- Dedicated Launch Game cases 保留 launch request template，但會替換 `username` 和 `gameCode`。

**後續實現路徑：**

1. 完成 Scenario Templates XMind 並用 xmind_reader 分解到 `xmind_detail/scenario_templates/`
2. Endpoint Analyzer + Category → Endpoint 反向映射（先判斷 topology / parameter semantics，再找對應 endpoint）
3. Capability-Driven Error Code Selection（依能力決定成功/失敗 + 選擇對應的錯誤碼）
4. Multi-Step Flow Builder（組合多 endpoint payload 成多步驟流程）
5. Draft Validator 擴展（加入 User Behavior scenario 格式驗證規則）

**注意：** 現階段 User Behavior 是 reference-case adaptation；完整多步驟 payload composition 仍需 Scenario Templates XMind 與 flow builder 補齊。

### 其他待做項目

- **Test Case Map 重新分類**：將現有知識庫改為依 `parameter_validation` 與 `user_behavior` 兩大類別組織。
- **Capability profile override**：增加人工可編輯的 override 機制。
- **強化 doc reader**：改善 Confluence 表格的 endpoint request / response 欄位歸類。
- **更多文件來源**：例如 PDF OCR 後的 Markdown。
