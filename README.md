# XMind Reader

## 專案目的

本專案是 Vendor API 測試知識管理工具，解決一個核心問題：**如何把分散在 XMind 測試地圖、Confluence 文件、PDF、網頁 URL 中的 Vendor API 測試知識，整理成 AI（Codex）能高效讀取和使用的格式。**

專案包含五個資料整理流程：

1. **XMind 知識庫讀取** (`input_xmind/` → `xmind_detail/`)
   解析已整理好的 XMind 測試案例，抽出結構化欄位（ID、前置條件、步驟、預期結果），按模組和標籤切分為 JSON chunk，供 AI 按需讀取。

2. **Vendor 文件解析** (`new_vendor_source/` → `new_vendor_detail/`)
   讀取新 Vendor 的 Confluence 匯出文件，抽取 API endpoints、error codes、capability profile 等結構化知識。

3. **URL 補充讀取** (URL → `new_vendor_detail/<Vendor>/vendor_url/`)
   抓取 Vendor API 文件網頁，支援靜態 URL + Playwright browser fallback + OpenAPI JSON 自動偵測。

4. **PDF 補充讀取** (PDF → `new_vendor_detail/<Vendor>/vendor_pdf/`)
   解析 Vendor 額外提供的 PDF API 文件，產生 endpoint index 和 section chunks。

5. **測試案例生成** (`new_vendor_detail/` → `output/`)
   從 Vendor 中間格式建立 draft JSON、自動產生 API parameter validation 與部分 User Behavior 測試案例、輸出 MeterSphere 相容的 XMind 檔，並回讀驗證。

另有一個與 production pipeline 隔離的 **Rovo MCP Confluence Phase 0 capability spike**，用來驗證 private Confluence page 的唯讀存取、Markdown fidelity、截斷／分頁行為與 REST storage-format 備援可行性。Phase 0 通過前，不會接入 `main.py doc`。

## 系統架構與資料流

依據 `xmind_reader_flowchart.md` 的分層架構，主流程將廠商規格與歷史案例知識匯入 generator，最後寫出並回讀驗證 XMind：

```mermaid
flowchart LR
  X["input_xmind/<br/>User_Behavior_map.xmind"] --> XR["xmind_reader_main.py<br/>解析、擷取、分塊"]
  XR --> XD["xmind_detail/User_Behavior_map/<br/>modules/*.json"]
  D["new_vendor_source/<br/>Vendor_&lt;Vendor&gt;.doc/.docx"] --> DR["doc_reader_main.py<br/>解析文件與參數相依性"]
  DR --> DD["new_vendor_detail/&lt;Vendor&gt;/<br/>endpoints、error codes、capabilities"]
  XD --> G["generator_main.py<br/>建構、生成與驗證 draft"]
  DD --> G
  G --> O["output/&lt;Vendor&gt;/<br/>draft_test_cases.json"]
  O --> W["metersphere_xmind_writer.py<br/>寫入 XMind"]
  W --> V["xmind_validator.py<br/>回讀驗證"]
  V --> F["&lt;Vendor&gt;_test_cases.xmind<br/>驗證報告與摘要"]
  P["廠商 PDF / API URL"] --> S["pdf / url 補充讀取"]
  S --> DD
```

| 階段 | 指令 | 輸入 | 主要輸出 |
| --- | --- | --- | --- |
| 歷史知識擷取 | `main.py xmind` | `input_xmind/*.xmind` | `xmind_detail/<Vendor>/` 的 raw、modules、tags 與 Markdown |
| 廠商規格處理 | `main.py doc` | `Vendor_<Vendor>.doc/.docx` 或 HTML | `new_vendor_detail/<Vendor>/` 的 endpoint、錯誤碼、能力與相依性資料 |
| 補充規格讀取 | `main.py pdf` / `main.py url` | PDF 或網頁文件 | `new_vendor_detail/<Vendor>/vendor_pdf/` 或 `vendor_url/` |
| 案例生成與驗證 | `main.py generate --vendor <Vendor>` | 廠商規格與 `User_Behavior_map` 的 JSON chunks | `draft_test_cases.json`、XMind、驗證報告與摘要 |

`main.py new-vendor <Vendor>` 會依序尋找並解析 `User_Behavior_map.xmind`、處理廠商 DOC／DOCX，然後生成、寫入與驗證案例；`--human-xmind` 可在生成階段合併人工修改的工作版。Confluence Phase 0 是獨立的唯讀實驗流程。

## 近期更新

- Rovo MCP contract 已升級至 v2：使用 `https://mcp.atlassian.com/v2/mcp`、`getAccessibleAtlassianResources` 與 `getConfluenceContent`。
- Phase 0 runner 新增 `--read-url`，可直接將單一 private Confluence page 讀成 Markdown 並輸出到終端；此模式不是完整 Hard Gate。
- API parameter generator 支援 vendor-specific multi-error policy；同一 Vendor 有多個文件化錯誤碼時，會依 mutation kind 選擇對應錯誤，不再任意套用單一 fallback。
- Doc extractor 會從 parameter description 或 request example 標記 nullable 欄位；generator 對這類欄位產生 JSON `null` 測項，而不是空字串。
- ISO-8601 time string 新增 wrong-format 測項；numeric/bool 的 wrong-type 測項優先使用 string，數值欄位也會覆蓋 `0`、負數與 decimal boundary。
- Currency validation step 統一命名為 `Input invalid currency`，並持續優先匹配文件化的 currency error。


## 安裝方式

本專案直接使用電腦上已安裝的 Python，不要求建立 virtual environment。建議 Python 3.10 以上，並使用 user-site 安裝，避免需要系統管理員權限。

### Windows（PowerShell / Command Prompt）

```bash
py -3.12 -m pip install --user --upgrade pip
py -3.12 -m pip install --user -r requirements.txt
```

### macOS / Linux

```bash
python3 -m pip install --user --upgrade pip
python3 -m pip install --user -r requirements.txt
```

主要依賴：`lxml`、`python-docx`、`beautifulsoup4`、`markdownify`、`pymupdf4llm`。

如需執行 Rovo MCP Phase 0，另安裝隔離依賴：

```bash
# Windows
py -3.12 -m pip install --user -r requirements-phase0.txt

# macOS / Linux
python3 -m pip install --user -r requirements-phase0.txt
```

Phase 0 目前固定使用 `mcp==2.1.1`。SDK 升級會使既有 tool-schema contract 失效，必須重新執行 Phase 0。

### macOS 相容性

核心流程（doc reader、draft builder、test case generator、XMind writer）使用 `pathlib`、`json`、`zipfile` 和 UTF-8 讀寫，沒有綁定 Windows 路徑或 shell 指令。macOS / Linux 請使用 `python3` 執行即可。

URL reader 有 Windows PowerShell fallback，但只會在 Windows 上啟用；macOS 會走 `urllib` 與 Playwright browser fallback。PDF / URL 額外流程仍需對應套件與 runtime 可用。


## 執行方式

Production pipeline 統一透過 `main.py` 進入，支援 `xmind`、`doc`、`pdf`、`url`、`generate`、`new-vendor` 六個子命令。Phase 0 使用獨立 script，不是 `main.py` 子命令。

> macOS / Linux 若沒有 `python` 指令，請將以下範例中的 `python` 改為 `python3`，例如 `python3 main.py xmind`。

### XMind 知識庫讀取

```bash
# 掃描 input_xmind/ 列出可處理檔案
python3 main.py xmind

# 使用完整參數讀取單一 XMind，輸出至指定知識庫目錄
python3 main.py xmind \
  --input input_xmind/user_behavior_map.xmind \
  --output xmind_detail \
  --vendor User_Behavior_map \
  --log-level INFO

# 強制重新產生，包含新版內容比既有輸出更小的情況
python3 main.py xmind \
  --input input_xmind/user_behavior_map.xmind \
  --output xmind_detail \
  --vendor User_Behavior_map \
  --force \
  --log-level INFO
```

參數說明：

- `--input`：XMind 檔案、`input_xmind/` 下的檔名，或包含多個 `.xmind` 的目錄。省略時掃描 `input_xmind/`。
- `--output`：知識庫輸出根目錄，預設為 `xmind_detail`。
- `--vendor`：指定 Vendor 輸出目錄名稱；省略時從 XMind 檔名推導。
- `--force`：忽略既有內容大小保護並強制重新產生。
- `--log-level`：設定 log level，預設為 `INFO`。

### Vendor 文件解析

```bash
python main.py doc --input Vendor_Esoterica.doc
python main.py doc --input Vendor_Esoterica.doc --vendor Esoterica
python main.py doc --input Vendor_Esoterica.doc --vendor Esoterica --force
```

Doc reader 會依文件章節順序抽取 endpoint 的 request / response `<pre>` 範例。支援 JSON body，也支援 GET 常見的 URL encoded query，例如 `?token=abc&amount=100` 會轉成 JSON object。若 source file 未變更會跳過重建；調整 parser 或想重新產出 `new_vendor_detail/<Vendor>/` 時請加 `--force`。

### Rovo MCP Confluence Phase 0

目前完成的是 **Rovo MCP v2 唯讀 capability spike、單頁 Markdown reader 與 Hard Gate evidence runner**，尚未新增 `python main.py doc --confluence-url ...`。Phase 0 不會呼叫 Confluence write tool、不會修改既有 Vendor output，也不會把 private page body 寫入 repository 或 evidence。

準備方式：

1. 複製 `phase0/fixture_manifest.example.json` 為 `phase0/fixture_manifest.local.json`，換成九類受控測試頁。`long_content` 必須超過 20,000 字並保留 begin/middle/end markers。
2. 複製並完成 `admin_attestation.example.json`、`failure_observations.example.json`；`.local.json` 已被 gitignore。
3. 從 secret manager 或 shell environment 注入 credential，不可放在 CLI argument 或 JSON 檔案。

Rovo MCP 必要環境變數：

```text
ROVO_MCP_URL=https://mcp.atlassian.com/v2/mcp
ROVO_MCP_ALLOWED_SITES=ngvgs.atlassian.net
ROVO_MCP_EMAIL=...              # personal Basic auth
ROVO_MCP_API_TOKEN=...          # personal Basic auth
ROVO_MCP_API_KEY=...            # service-account Bearer auth
```

Personal token 的 Confluence read scope baseline 是 `read:confluence:agent-interface`。Organization 仍須啟用 API token authentication，並在 Rovo MCP Permissions 允許 Confluence Read。

可將上述設定放在 gitignored 的 `.env.rovo`，執行前載入：

```bash
set -a
source .env.rovo
set +a
```

直接讀取單一 Confluence page，輸出完整 Markdown 到終端：

```bash
PYTHONPATH=src python3 scripts/run_rovo_phase0.py \
  --read-url "https://ngvgs.atlassian.net/wiki/spaces/GA/pages/1471053840/Vendor_Alea" \
  --auth-mode personal
```

`--read-url` 仍會驗證 v2 endpoint、required tools、allowed site、唯一 `cloudId`、canonical URL、response page ID、Markdown envelope 與 payload limits，但不需要 fixture/attestation，也不會產生 Hard Gate evidence。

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
PYTHONPATH=src python3 scripts/run_rovo_phase0.py \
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
PYTHONPATH=src python3 scripts/run_rovo_phase0.py \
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
python main.py url --url https://vendor.example.com/api-docs --vendor NewVendor
python main.py url --url http://docs.gpk.asia/seamless-wallet --vendor GPK --username gpkdoc --password gpkdoc
python main.py url --html exported_vendor_doc.html --url https://vendor.example.com/api-docs --vendor NewVendor
```

### PDF 補充讀取

```bash
python main.py pdf --pdf Vendor_API_Spec.pdf --vendor Vendor
```

### 測試案例生成

新 Vendor 建議使用 `new-vendor` 一次完成來源搜尋、文件解析、測試案例生成、XMind 輸出與回讀驗證。Vendor 名稱是必要的 positional argument：

```bash
# 使用預設目錄處理新 Vendor
python3 main.py new-vendor Veligames

# 使用完整 pipeline 參數，並強制重新讀取 Vendor 文件
python3 main.py new-vendor Veligames \
  --input-root . \
  --xmind-detail xmind_detail \
  --vendor-detail new_vendor_detail \
  --output output \
  --force \
  --log-level INFO
```

如果 `new_vendor_detail/<Vendor>/` 已經存在，只想重新生成測試案例與 XMind，才使用 `generate --vendor`：

```bash
python3 main.py generate \
  --vendor Esoterica \
  --vendor-detail new_vendor_detail \
  --xmind-detail xmind_detail \
  --output output \
  --log-level INFO

# 合併人工維護的 XMind，並額外輸出不含 merge_key 的交付版本
python3 main.py generate \
  --vendor CasinoGate \
  --human-xmind input_xmind/CasinoGate_test_cases_copy.xmind \
  --no-merge-key-copy
```

`new-vendor` 參數說明：

- `vendor`：必要的 Vendor 名稱，例如 `Veligames`；不使用 `--vendor`。
- `--input-root`：遞迴搜尋 `user_behavior_map.xmind` 與 Vendor 文件的起始目錄，預設為目前目錄。
- `--xmind-detail`：XMind 知識庫輸出／參考根目錄，預設為 `xmind_detail`。
- `--vendor-detail`：Vendor 文件解析結果根目錄，預設為 `new_vendor_detail`。
- `--output`：測試案例與 XMind 輸出根目錄，預設為 `output`。
- `--force`：強制重新讀取 Vendor 文件。
- `--log-level`：設定 log level，預設為 `INFO`。

### New Vendor 一次執行流程

`new-vendor` command 會從 repo 內遞迴搜尋 `user_behavior_map.xmind` 與
`Vendor_<Vendor>.doc` / `.docx`，檔名比對不分大小寫；若找到多個同名檔案，會列出路徑與建立時間讓使用者選擇。

Windows：

```bash
py -3.12 main.py new-vendor Veligames
py -3.12 run_new_vendor.py Veligames
```

macOS / Linux：

```bash
python3 main.py new-vendor Veligames
python3 run_new_vendor.py Veligames
```

`Veligames` 可替換成任何 vendor 名稱，例如 `CasinoGate` 或 `Vibra_Gaming`。它是 positional argument，因此正確格式是 `new-vendor Veligames`，不是 `new-vendor --vendor Veligames`。

舊的 `run_new_vendor.py Veligames` 仍保留作為相容入口，內部會轉呼叫 `main.py new-vendor Veligames`。

兩個入口共用 `src/new_vendor_main.py` 的 `build_new_vendor_parser()`：

- `python3 run_new_vendor.py Veligames`：簡化入口，只接受 vendor 名稱。
- `python3 main.py new-vendor Veligames`：完整入口，可使用 `--input-root`、`--xmind-detail`、`--vendor-detail`、`--output`、`--force`、`--log-level` 等 pipeline options。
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
    vendor_pdf/                       PDF reader 輸出
    vendor_url/                       URL reader 輸出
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
src/
  main.py                             CLI 統一入口
  xmind_reader_main.py                XMind 流程控制
  doc_reader_main.py                  Doc 流程控制
  pdf_reader_main.py                  PDF 流程控制
  url_reader_main.py                  URL 流程控制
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
| `main.py` | CLI 統一入口，提供 `xmind`、`doc`、`pdf`、`url`、`generate`、`new-vendor` 六個子命令，委派給對應流程執行。Phase 0 維持獨立 script。 |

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
| `scripts/run_rovo_phase0.py` | Rovo MCP v2 Phase 0 CLI。可用 `--read-url` 直接輸出單頁 Markdown，或執行 manifest/config preflight 與 Basic/Bearer Hard Gate，輸出 sanitized evidence。 |
| `doc_reader/confluence_phase0.py` | 驗證 v2 endpoint、`getConfluenceContent` typed arguments、host → cloudId 唯一映射、response page ID、Markdown envelope、continuation/cursor、payload limits、REST storage DOM inventory與 Rovo/REST page version 一致性。 |
| `phase0/*.example.json` | 九類 fixture manifest、admin checklist 與 failure matrix 範本。實際 `.local.json` 不提交。 |
| `tests/test_confluence_phase0.py` | Synthetic contract tests，涵蓋 schema mismatch、empty/malformed response、ambiguous Markdown、cursor loop、截斷上限、REST complex structure、event-loop guard 與 evidence secret redaction。 |
### PDF Reader 流程 (`python main.py pdf`)

| 檔案 | 功能 |
|---|---|
| `pdf_reader_main.py` | 流程主控制器。執行 validation → Markdown 轉換 → endpoint index → section chunking。 |
| `pdf_reader/pdf_validator.py` | PDF 可讀性驗證。檢查是否有可抽取文字；掃描版只輸出報告，不做 OCR。 |
| `pdf_reader/pdf_markdown_reader.py` | 用 `pymupdf4llm` 轉 Markdown，僅供除錯或 fallback。 |
| `pdf_reader/pdf_endpoint_indexer.py` | Endpoint index 建立器。偵測 GET/POST、`/api/xxx`、action-style 等格式，含 wallet endpoint role 對應。 |
| `pdf_reader/pdf_section_chunker.py` | 依 endpoint 切分 section，不產生 page-level JSON。 |
| `pdf_reader/pdf_exporter.py` | 輸出 manifest、validation_report、endpoint_index、sections/、full_text.md。 |

### URL Reader 流程 (`python main.py url`)

| 檔案 | 功能 |
|---|---|
| `url_reader_main.py` | 流程主控制器。抓取 URL 或讀取本地 HTML，自動偵測 OpenAPI JSON 或 HTML，合併 endpoint index + action index，切分 section chunks。 |
| `url_reader/url_fetcher.py` | URL 抓取。全平台優先用 `urllib`，Windows 補用 PowerShell fallback。靜態失敗時自動嘗試 Playwright Chromium。提供 `is_openapi_like()` 偵測 OpenAPI schema。 |
| `url_reader/html_markdown_reader.py` | HTML → Markdown。優先用 BeautifulSoup + markdownify，否則用內建 parser。自動清除 script/style/nav/footer。 |
| `url_reader/openapi_reader.py` | OpenAPI JSON → Markdown。將 `paths` 轉為 endpoint / method / parameters / responses 表格。 |
| `url_reader/action_indexer.py` | Wallet action index。偵測 `action: bet`、`action: win` 等格式，自動分類 role（balance / bet / settlement / rollback），補充 PDF endpoint indexer 漏抓的 wallet action。 |
| `url_reader/url_section_chunker.py` | 依 endpoint index 切分 section chunks。 |
| `url_reader/url_exporter.py` | 輸出 manifest、validation_report、endpoint_index、sections/、full_text.md。結構與 PDF reader 對齊。 |

### Generate 流程 (`python main.py generate`)

| 檔案 | 功能 |
|---|---|
| `generator_main.py` | 流程主控制器。依序：build_draft → generate_test_cases → write_xmind → validate。 |
| `generator/draft_builder.py` | Draft JSON 鷹架。讀取 capability_profile / endpoints / error_codes / checklist，組合 draft 檔。包含 endpoint 角色推斷、前置條件模板、generation_mapping（category → XMind section 對應表）。 |
| `generator/draft_schema.py` | Draft schema 常數。定義 `SCHEMA_VERSION`、XMind 欄位標籤、API parameter test 合約、allowed output sections、category → section mapping、required/optional 欄位、negative keywords。 |
| `generator/draft_validator.py` | Draft JSON 驗證器。檢查 required fields、output_section 合法性、category → section routing、scenario 格式、preconditions/remarks 標籤、steps 完整性、expected_error、id 唯一性。 |
| `generator/case_generation_context.py` | 生成上下文。從 draft 取出 generation context（capability_profile、endpoint_roles、endpoint_analysis、error_codes、game_codes），保留文件化 parameter-error candidates，並產生預設測試帳號。 |
| `generator/multi_error_policy.py` | 多錯誤碼選擇策略。依 Vendor、mutation kind、parameter 與 endpoint context 選擇文件化錯誤碼；未註冊的多錯誤情境 fail closed。 |
| `generator/endpoint_analyzer.py` | Endpoint topology / parameter semantics 分析器。從 endpoint role 和 request parameters 判斷 betAndSettle combined endpoint、multiple bets endpoint 形態、settlement 是否有 round-end control parameter / jackpot control parameter。 |
| `generator/reference_selector.py` | 參考知識選擇。依 capability_profile + endpoint_analysis 選擇 mandatory、conditional mandatory、capability-specific categories，並找出對應的 xmind_detail chunk 檔案作為參考。 |
| `generator/test_case_generator.py` | 測試案例生成器。遍歷 request parameters，產生 required/optional/nullable/array/object 測項；支援 vendor multi-error policy、numeric/decimal boundary、ISO time format 與 currency 規則。API parameter remarks/response 使用 doc pre，缺少時輸出 `{}`；同時從 User_Behavior_map 產生各類 User Behavior 測項。 |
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
- request 內若有 `currency`，會加上 `Input invalid currency`，並優先關聯 `Currency mismatch`。
- 文件 description 標示 `nullable`／`can be null`／`may be null`，或 request example 使用 JSON `null` 時，blank 類測項會改為 `<parameter> input null` 並送出 JSON `null`。
- data type 測項會依 doc parameter type 命名，例如 numeric/bool 參數產生 `input string`，string 參數產生 `input int`；array/object 仍保留特殊測項。
- 數值參數涵蓋 `0`、負數與 decimal precision boundary；numeric string 會保留 JSON string 格式。
- request example 為 ISO-8601 datetime string 時，會增加 `input wrong format` 測項。
- 同一 Vendor 有多個 parameter-validation error 時，registered vendor policy 會依 missing/blank/wrong-type/invalid-format 等 mutation kind 選擇文件化錯誤碼；無匹配 policy 時 fail closed，不臆測錯誤碼。
- timestamp/time 類 sample value 會用目前 Unix timestamp 產生，避免固定舊時間。


## 測試

完整測試：

```bash
python3 -m unittest discover -s tests
```

只執行 Phase 0 contract tests：

```bash
python3 -m unittest tests.test_confluence_phase0 -v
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
6. DOC/HTML 不足時讀 `vendor_pdf/manifest.json` → `endpoint_index.json` → 需要的 `sections/*.json`
7. URL 補充時讀 `vendor_url/manifest.json` → `endpoint_index.json` → 需要的 `sections/*.json`
8. 對照既有 `xmind_detail/<Vendor>/modules/*.json`
9. 除錯才讀 `raw_doc.json`、`vendor_pdf/full_text.md` 或 `vendor_url/full_text.md`

重點：DOC/HTML reader output 是主要來源，PDF Reader 與 URL Reader 是補充來源。


## 已知限制

- `.doc` 主要支援 Confluence 匯出的 MIME/HTML Word 檔；舊式二進位 Word 需先轉 `.docx`。
- capability profile 是規則式偵測，仍需人工確認。
- endpoint method 如果文件沒有清楚標示，會顯示 `unknown`。
- Word 圖片、截圖、流程圖中的文字不會自動 OCR。
- PDF Reader 不做 OCR；掃描版或圖片型 PDF 只輸出 validation report。
- URL 靜態抓取不一定能處理 JavaScript render 的文件（Stoplight、Swagger UI、Redoc）。
- User Behavior 目前是參考案例改寫，不是完整 business-flow payload composer。
- Rovo MCP 目前提供 Phase 0 runner 與獨立 `--read-url` Markdown 輸出，尚未接入 `main.py doc`、MarkdownDocumentParser、extractor 或 exporter；不得把單頁讀取成功或 `status: pending` 視為 Hard Gate 通過。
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
