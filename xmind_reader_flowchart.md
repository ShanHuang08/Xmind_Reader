# `xmind_reader` 工具介紹與操作指南（QA 分享版）

> **適用對象**：QA 團隊成員  
> **文件用途**：快速了解 `xmind_reader` 能幫 QA 省下哪些工、日常怎麼操作、檔案要放哪裡，以及背後的運作流程。  
> **原始碼來源**：`https://github.com/shanhuang08/xmind_reader`

---

## 1. 一分鐘認識 `xmind_reader`：為什麼需要它？

每次接手一個**新廠商（New Vendor）**的 API 整合測試時，QA 通常需要：
1. 從頭閱讀 Confluence 廠商文件、PDF 或 API 網頁。
2. 逐一整理每個 Endpoint 的參數驗證測項（必填、型別、邊界值、錯誤碼）。
3. 對照團隊過往經驗，把 Launch Game、Bet & Settle、Cancel Bet、Balance 等 **User Behavior** 測項一筆一筆建到 XMind 裡。

**`xmind_reader` 幫 QA 做的事很單純：**
> 把「**廠商 API 文件**」與「**QA 團隊既有的歷史測試知識（XMind）**」交給工具，**一行指令自動產出可匯入 MeterSphere 的 XMind 測試案例初稿**；而且後續 QA 手動調整完 XMind 後，下次廠商文件更新還能**安全合併人工修改**，不怕心血被覆蓋。

---

## 2. QA 最常用的 3 種使用情境

| 情境 | 什麼時候用？ | 只要跑哪一行指令？ |
| :--- | :--- | :--- |
| **情境 A：新廠商一鍵產出案例**（最常用） | 拿到新廠商的 Confluence 文件，想快速產出第一版 XMind 測試案例 | `python main.py new-vendor <Vendor>` |
| **情境 B：廠商改規格，保留 QA 人工修改** | QA 已經手動改過 XMind，但廠商文件更新想重跑，又不想覆蓋人工編輯 | `python main.py generate --vendor <Vendor> --human-xmind <工作版.xmind> --no-merge-key-copy` |
| **情境 C：廠商只給 PDF 或 API 網頁** | 文件不在 Confluence，想先整理成乾淨 Markdown 給自己或 AI 閱讀 | `python main.py read --input Vendor_API.pdf --vendor <Vendor>`（或改用 `--url <網址>`） |

> **macOS / Linux 使用者**：若系統沒有 `python` 指令，請改用 `python3`（例如 `python3 main.py new-vendor Veligames`）。

---

## 3. QA 執行前只要準備 2 個檔案（實作 Checklist）

以最常用的 `python main.py new-vendor Veligames` 為例，只需確認以下兩份檔案在專案資料夾內即可（程式會**自動遞迴搜尋、不分大小寫**）：

1. **廠商文件**：`new_vendor_source/Vendor_<Vendor>.doc`（優先）或 `.docx`
   - 來源：從 Confluence 匯出的廠商規格文件（例如 `Vendor_Veligames.doc`）。
2. **歷史行為地圖**：`input_xmind/user_behavior_map.xmind`
   - 來源：QA 團隊維護的共用 User Behavior 參考心智圖。

### 跑完去哪裡拿結果？

所有產出都在 `output/<Vendor>/` 資料夾內，QA 最常看這 4 個檔案：

| 產出檔案 | 用途說明 |
| :--- | :--- |
| `<Vendor>_test_cases.xmind` | **工作版 XMind**（含 `merge_key:` 標記），供 QA 編修與**下次合併用** |
| `<Vendor>_test_cases_no_merge_key.xmind` | **交付版 XMind**（移除 `merge_key:`），乾淨版可直接匯入 MeterSphere 或分享 |
| `<Vendor>_test_cases_summary.md` | **案例摘要報告**：一眼看懂這次產出多少 API / User Behavior 測項與涵蓋分類 |
| `<Vendor>_test_cases_validation_report.json` | **自動驗證報告**：確認產出的 XMind 結構完整、可正常開啟 |

---

## 4. 系統怎麼運作？（分層架構視圖）

為了方便分享與討論，以下將系統拆成**由大到小**的三層視圖來看：**整體總覽 → 執行順序 → 各模組內部細節**。

### 4.1 系統高階架構總覽

> **白話導讀**：左邊是資料來源（廠商文件 + 歷史 XMind），經過統一入口 `main.py` 分流處理成結構化資料後，交給生成器產出並驗證最終的 MeterSphere XMind。

```mermaid
%%{init: {'flowchart': {'nodeSpacing': 32, 'rankSpacing': 60, 'padding': 16}}}%%
flowchart LR
  user(("工程師 / QA"))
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

### 4.2 各階段輸入與輸出檔案對照表

| 階段 | 對應指令 / 入口 | 需要的輸入檔案 | 搜尋 / 預設位置 | 產出位置與主要檔案 |
| :--- | :--- | :--- | :--- | :--- |
| **階段一：廠商文件處理**（`new-vendor` 自動流程） | `python main.py new-vendor <Vendor>`（`src/new_vendor_main.py`） | **`Vendor_<Vendor>.doc`**（優先）或 **`Vendor_<Vendor>.docx`**（不分大小寫） | 由 `--input-root`（預設 `.`）遞迴搜尋（忽略 `.git`、`output`、`__pycache__`），通常放在 `new_vendor_source/`；多檔同名會互動選擇 | `new_vendor_detail/<Vendor>/`（`api_summary.md`、`endpoints.json`、`error_codes.json`、`capability_profile.json`、`vendor_master_checklist.json`、`game_codes.json`、`raw_doc.json`、`source_meta.json`） |
| **階段一：廠商文件處理**（獨立 `doc` 指令） | `python main.py doc`（`src/doc_reader_main.py`） | **`.doc`**（Confluence MIME/HTML 匯出）、**`.docx`**、**`.html`**、**`.htm`** | 預設掃描 `new_vendor_source/`，或透過 `--input` 指定單檔／資料夾 | 同上（`new_vendor_detail/<Vendor>/`） |
| **階段一補充：PDF / HTML / URL 讀取** | `python main.py read`（`src/MarkItDown_reader_main.py`） | **`.pdf`**、本機 **`.html`** 或遠端 **`--url`** | 透過 `--input` 或 `--url` 指定（獨立流程，不自動餵給 `new-vendor` / `generate`） | `new_vendor_detail/<Vendor>/vendor_markdown/`（`full_text.md`、manifest 與 JSON 索引） |
| **階段二：歷史知識擷取**（`new-vendor` 自動流程） | `python main.py new-vendor <Vendor>`（內部呼叫 `xmind_reader_main.py`） | **固定讀取 `user_behavior_map.xmind`**（不分大小寫） | 由 `--input-root`（預設 `.`）遞迴搜尋，通常放在 `input_xmind/`；多檔同名會互動選擇 | `xmind_detail/User_Behavior_map/`（`summary/`、`modules/`、`tags/`、`markdown/`、`raw/`、`source_meta/`） |
| **階段二：歷史知識擷取**（獨立 `xmind` 指令） | `python main.py xmind`（`src/xmind_reader_main.py`） | 任意 **`*.xmind`**（例如既有廠商案例 `<Vendor>_test_cases.xmind` 或 `User_Behavior_map.xmind`） | 預設掃描 `input_xmind/`，或透過 `--input` 指定單檔／資料夾 | `xmind_detail/<Vendor>/`（依檔名推斷或由 `--vendor` 指定） |
| **階段三與四：測試生成與 XMind 輸出** | `python main.py generate --vendor <Vendor>`（`src/generator_main.py`） | `new_vendor_detail/<Vendor>/` + `xmind_detail/User_Behavior_map/`；選用 `--human-xmind <工作版.xmind>`（需含 `merge_key:`） | `--vendor-detail new_vendor_detail`、`--xmind-detail xmind_detail` | `output/<Vendor>/`（`draft_test_cases.json`、`<Vendor>_test_cases.xmind`、`<Vendor>_test_cases_no_merge_key.xmind`、驗證報告、摘要與 merge manifest） |

### 4.3 新廠商整合端到端時序圖（`new_vendor_main.py`）

> **白話導讀**：當 QA 執行 `python main.py new-vendor <Vendor>` 時，程式會依序自動完成 **找檔 → 讀歷史 XMind → 讀廠商文件 → 生成案例 → 寫出並回讀驗證 XMind**。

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

### 4.4 子系統細部管線圖（進階參考）

> 若有成員想了解各模組內部分別做了哪些步驟（或協助維護），可參考以下兩張細部管線圖。

#### 資料輸入管線：廠商文件處理與歷史知識擷取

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

#### 核心產出管線：測試案例生成與 XMind 輸出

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

---

## 5. QA 使用時必知的 5 個注意事項（避雷指南）

1. **工作版 vs 交付版不要混用**
   - `<Vendor>_test_cases.xmind` 內含 `merge_key:`，是讓工具辨識「哪一筆案例被 QA 改過」的錨點。
   - 下次要用 `--human-xmind` 合併時，**一定要拿工作版**；`_no_merge_key.xmind` 只用來交付或匯入 MeterSphere，不可當合併來源。
2. **看到 `{}` 不是壞掉，是刻意提醒補資料**
   - 工具只從文件的 `<pre>` code block 抽取 request / response 範例，**不會自己亂猜**；如果文件缺範例，會故意輸出 `{}` 並在 `api_summary.md` 的 Pre Check 標示 `N`，提醒 QA 人工補確認。
3. **Confluence 的 `Game Type` 勾選會直接決定測項**
   - 工具會讀取 Confluence `Vendor Master Check List > Game Type` 內的 checkbox 勾選狀態，只會針對「有勾選的遊戲類型」生成對應案例。
4. **圖片、截圖與掃描 PDF 不會自動 OCR**
   - 若廠商把參數表或流程寫在圖片裡，工具無法辨識文字，這部分仍需由 QA 人工檢視補齊。
5. **目前仍需手動從 Confluence 匯出文件**
   - 自動直連 Confluence 的 Rovo MCP 仍在唯讀實驗階段（Phase 0），尚未接入正式流程，現階段請先從 Confluence 匯出 `.doc` / `.docx` 放入 `new_vendor_source/`。

---

## 6. 附錄：原始完整系統架構流程圖（保留）

> 此圖保留完整的模組依賴全貌，適合工程人員或架構檢視時對照。

```mermaid
flowchart TD

%% 外部角色與入口
node_user(("工程師 (Engineer)"))
node_cli["統一 CLI 入口 (main.py)"]
node_confluence(("Confluence"))
node_vendor_web(("廠商 API 文件"))

subgraph group_phase0["Confluence 實驗整合 (Confluence Spike)"]
  node_phase0_runner["Rovo Phase 0 執行器 (run_rovo_phase0.py)"]
end

%% 第 1 層：廠商文件處理
subgraph group_vendor["廠商文件處理 (Vendor Documentation)"]
  node_vendor_orchestrator["新廠商整合流程 (new_vendor_main.py)"]
  node_doc_reader["文件讀取器 (doc_reader_main.py)"]
  node_doc_parse["文件解析器 (doc_parser.py)"]
  node_doc_extract["廠商細節擷取 (doc_extractor.py)"]
  node_parameter_dependency["參數相依性分析 (parameter_dependency.py)"]
  node_doc_export["廠商細節匯出 (doc_exporter.py)"]
  node_url_reader["URL 讀取器 (url_reader_main.py)"]
  node_url_fetch["URL 內容抓取 (url_fetcher.py)"]
  node_url_processing["URL 內容索引 (url_reader/)"]
  node_pdf_reader["PDF 讀取器 (pdf_reader_main.py)"]
  node_pdf_index["PDF Endpoint 索引 (pdf_endpoint_indexer.py)"]
  node_pdf_processing["PDF 章節處理 (pdf_reader/)"]
end

%% 第 2 層：知識擷取
subgraph group_ingest["知識擷取 (Knowledge Ingestion)"]
  node_xmind_ingest["XMind 讀取器 (xmind_reader_main.py)"]
  node_xmind_parse["XMind 解析器 (xmind_parser.py)"]
  node_knowledge_extract["測試案例擷取 (knowledge_extractor.py)"]
  node_chunking["知識分塊 (knowledge_chunker.py)"]
  node_knowledge_export["知識匯出器 (exporters/)"]
end

%% 第 3 層：測試案例生成
subgraph group_generation["測試案例生成 (Test Generation)"]
  node_generation_cli["生成入口 (generator_main.py)"]
  node_case_context["生成上下文 (case_generation_context.py)"]
  node_multi_error["多錯誤策略 (multi_error_policy.py)"]
  node_draft["草稿建構器 (draft_builder.py)"]
  node_endpoint_analysis["Endpoint 分析 (endpoint_analyzer.py)"]
  node_behavior_mapping["使用者行為對應 (user_behavior_mapping.py)"]
  node_draft_validation["草稿驗證器 (draft_validator.py)"]
  node_draft_schema["草稿結構定義 (draft_schema.py)"]
  node_reference_selector["參考案例選擇器 (reference_selector.py)"]
  node_human_merge["人工修改 XMind 合併器 (human_xmind_merger.py)"]
end

%% 第 4 層：XMind 輸出
subgraph group_xmindout["XMind 輸出 (XMind Output)"]
  node_xmind_writer["MeterSphere XMind 寫入器"]
  node_xmind_validation["XMind 驗證器 (xmind_validator.py)"]
end

%% 入口與外部來源
node_user -->|"執行指令"| node_cli
node_user -->|"執行獨立實驗"| node_phase0_runner
node_phase0_runner -.->|"讀取頁面"| node_confluence

%% CLI 分派至第 1 層（廠商文件處理）
node_cli -->|"分派新廠商流程"| node_vendor_orchestrator
node_cli -->|"分派文件讀取"| node_doc_reader
node_cli -->|"分派 URL 讀取"| node_url_reader
node_cli -->|"分派 PDF 讀取"| node_pdf_reader

node_confluence -->|"提供匯出文件"| node_doc_reader
node_vendor_web -->|"提供網頁文件"| node_url_reader
node_vendor_web -->|"提供 PDF 文件"| node_pdf_reader

%% 廠商文件處理內部流程
node_vendor_orchestrator -->|"執行文件讀取"| node_doc_reader
node_doc_reader -->|"解析文件"| node_doc_parse
node_doc_reader -->|"擷取細節"| node_doc_extract
node_doc_reader -->|"匯出細節"| node_doc_export
node_doc_extract -->|"使用相依性規則"| node_parameter_dependency

node_url_reader -->|"抓取內容"| node_url_fetch
node_url_reader -->|"建立內容索引"| node_url_processing

node_pdf_reader -->|"建立 Endpoint 索引"| node_pdf_index
node_pdf_reader -->|"處理文件章節"| node_pdf_processing

%% 強制第 1 層 → 第 2 層垂直排序
node_doc_export ~~~ node_xmind_ingest
node_url_processing ~~~ node_xmind_ingest
node_pdf_processing ~~~ node_xmind_ingest

%% 第 2 層（知識擷取）
node_cli -->|"分派 XMind 任務"| node_xmind_ingest
node_vendor_orchestrator -->|"執行 XMind 讀取"| node_xmind_ingest
node_xmind_ingest -->|"解析心智圖"| node_xmind_parse
node_xmind_ingest -->|"擷取案例"| node_knowledge_extract
node_xmind_ingest -->|"建立知識分塊"| node_chunking
node_xmind_ingest -->|"匯出知識"| node_knowledge_export

%% 強制第 2 層 → 第 3 層垂直排序
node_knowledge_extract ~~~ node_generation_cli
node_chunking ~~~ node_generation_cli
node_knowledge_export ~~~ node_generation_cli

%% 第 3 層（測試案例生成）
node_cli -->|"分派測試生成"| node_generation_cli
node_vendor_orchestrator -->|"執行案例生成"| node_generation_cli

node_generation_cli -->|"建立上下文"| node_case_context
node_generation_cli -->|"建構草稿"| node_draft
node_generation_cli -->|"合併人工修改"| node_human_merge

node_case_context -->|"選擇錯誤策略"| node_multi_error
node_draft -->|"分析 Endpoint"| node_endpoint_analysis
node_draft -->|"對應使用者行為"| node_behavior_mapping
node_draft_validation -->|"檢查 Schema"| node_draft_schema
node_draft_validation -->|"檢查行為對應"| node_behavior_mapping
node_xmind_parse -.->|"提供來源心智圖"| node_human_merge
node_human_merge -->|"使用草稿 Schema"| node_draft_schema

%% 第 4 層（XMind 輸出，全部由上往下流向）
node_generation_cli -->|"寫入測試案例"| node_xmind_writer
node_generation_cli -->|"驗證輸出結果"| node_xmind_validation
node_draft_schema -.->|"提供案例 Schema"| node_xmind_writer
node_draft_validation -.->|"提供驗證結果"| node_xmind_writer
node_behavior_mapping -.->|"提供行為對應"| node_xmind_writer

%% 樣式定義
classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a

class node_xmind_ingest,node_xmind_parse,node_knowledge_extract,node_chunking,node_knowledge_export toneBlue
class node_doc_reader,node_doc_parse,node_doc_extract,node_parameter_dependency,node_doc_export,node_url_reader,node_url_fetch,node_url_processing,node_pdf_reader,node_pdf_index,node_pdf_processing,node_vendor_orchestrator toneAmber
class node_generation_cli,node_draft,node_draft_schema,node_draft_validation,node_case_context,node_endpoint_analysis,node_behavior_mapping,node_multi_error,node_reference_selector,node_human_merge,node_vendor_web toneMint
class node_xmind_writer,node_xmind_validation toneRose
class node_phase0_runner,node_user,node_confluence toneIndigo
class node_cli toneTeal
```
