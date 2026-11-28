# hono-rag-agent-demo

企業內部 AI 助理 demo —— 用 **Hono + pi-ai + ArliAI** 打造的 **Hybrid RAG 知識庫問答** 與 **Tool-calling AI Agent**。

> 靈感來自企業 AI 導入職缺的核心需求：RAG 檢索增強生成、AI Agent 開發、LLM 應用串接、企業知識管理。
> 所有資料皆為虛構公司「曜昇科技」的測試資料（15 份制度文件 + mock HR 系統）。

本專案把「讀知識庫」與「操作內部系統」拆成兩條路徑：前者用 hybrid retrieval 產生附引用的回答，後者透過工具呼叫操作 mock HR/IT 系統。知識庫文件、向量索引與 mock 資料都在本機，適合展示企業導入 AI 助理時的資料邊界、檢索品質與操作追蹤。

## 功能亮點

| 模式 | 說明 | 技術點 |
|---|---|---|
| **RAG 知識庫問答** | 對公司制度 / IT SOP / 產品文件提問，回答附引用來源 | Hybrid retrieval：向量語意（BGE-small-zh）+ BM25 關鍵字（CJK bigram）→ RRF 融合；SSE 逐字串流 |
| **AI Agent「小意」** | 查假勤餘額、送請假單、開 IT 工單、查通訊錄、搜知識庫 | pi-ai tool calling + 多輪推理迴圈 + 執行追蹤（trace） |

## 架構

```
public/index.html          靜態前端（GitHub Pages）── 離線 canned 模式備援
       │  POST /api/chat (SSE)      POST /api/agent (SSE)
       ▼
src/server.ts              Hono router + CORS + SSE
       │
       ├─ src/rag.ts       檢索 → context 組裝 → 引用格式
       │     └─ src/store.ts        node:sqlite + 向量 cosine + BM25 + RRF
       │          ├─ src/embeddings.ts   fastembed · BAAI/bge-small-zh-v1.5（本地 ONNX）
       │          ├─ src/bm25.ts        Okapi BM25
       │          └─ src/tokenizer.ts   CJK unigram+bigram / latin word
       │
       ├─ src/agent.ts     tool-calling loop（最多 6 輪，事件追蹤）
       │     └─ src/tools.ts        kb_search / employee_lookup / leave_balance /
       │                           create_leave_request / create_it_ticket
       │
       └─ src/llm.ts       @earendil-works/pi-ai
                              └─ ArliAI (OpenAI-compatible) ─ DeepSeek-V4-Flash-0731
```

## 前置需求

- Node.js **22.19 以上**（`package.json` 的 `engines` 限制；使用 `node:sqlite`）
- npm（依 `package-lock.json` 安裝鎖定版本）
- ArliAI API key：到 <https://arliai.com> 註冊取得；`/api/chat`、`/api/agent` 與 `npm run canned` 需要，文件索引與 `/api/search` 不需要外部 LLM
- 選用：`jq`（`npm run demo` 會用它格式化 JSON）、Docker（容器部署）、`cloudflared`（臨時公開 demo）

## Quickstart

```bash
npm install
cp .env.example .env          # 填入 ARLIAI_API_KEY
npm run seed                  # 建立向量索引（首次會下載約 100MB 的 embedding 模型）
npm run dev                   # http://localhost:8788
```

開啟 http://localhost:8788 即是完整 demo UI；另開一個終端機跑 `npm run demo`，可用 curl 巡一遍主要 endpoint 並觀察 SSE 輸出。

### 常用指令

| 指令 | 用途 |
|---|---|
| `npm run seed` | 重建知識庫索引（chunk → embed → SQLite） |
| `npm run eval` | 檢索品質評估（recall@5，目前 8/8） |
| `npm run canned` | 產生 `public/canned.json`（GitHub Pages 離線展示用） |
| `npm run demo` | curl 巡一遍主要 endpoint |

### 環境變數

`.env.example` 列出必要設定；以下選用值都有預設值，除非要調整行為，否則不需要填入 `.env`：

| 變數 | 預設值 | 說明 |
|---|---|---|
| `ARLIAI_API_KEY` | （無） | ArliAI API key；未設定時 `/api/chat`、`/api/agent` 回 503 |
| `ARLIAI_BASE_URL` | `https://api.arliai.com/v1` | OpenAI-compatible API endpoint |
| `CHAT_MODEL` | `DeepSeek-V4-Flash-0731` | 回答用模型；必須是 `src/llm.ts` 已定義的 ArliAI model id |
| `PORT` | `8788` | 後端監聽 port |
| `HOST` | `0.0.0.0` | 後端監聽 host |
| `DB_PATH` | `data/kb.sqlite` | SQLite 知識庫與 demo 表單資料位置 |
| `SEED_DIR` | `data/seed-docs` | 建立索引時掃描的 Markdown 文件目錄 |
| `EMBED_CACHE_DIR` | `data/.fastembed-cache` | fastembed ONNX 模型快取目錄 |
| `TOP_K` | `5` | RAG / 搜尋預設回傳 chunk 數 |

`DB_PATH` 指向的 SQLite 索引與 `EMBED_CACHE_DIR` 的模型快取都是本機產物，已被 `.gitignore` 排除；`SEED_DIR` 內的 Markdown 文件則隨 repo 提供，可直接修改後重建索引。

## 專案結構

```text
.
├─ public/
│  ├─ index.html          # 單頁 demo UI（RAG / Agent 雙模式、SSE、離線展示）
│  └─ canned.json         # 預錄問答與 agent trace，供 GitHub Pages 離線展示
├─ src/
│  ├─ server.ts           # Hono API、SSE、靜態檔服務
│  ├─ rag.ts              # 檢索結果組裝成 grounded prompt
│  ├─ store.ts            # SQLite schema、向量 cosine、BM25、RRF fusion
│  ├─ embeddings.ts       # fastembed 本地 embedding（BGE-small-zh）
│  ├─ chunking.ts         # Markdown heading-aware chunking
│  ├─ bm25.ts             # Okapi BM25
│  ├─ tokenizer.ts        # CJK unigram/bigram + latin token tokenizer
│  ├─ agent.ts            # pi-ai tool-calling loop（最多 6 輪）
│  ├─ tools.ts            # kb_search 與 mock HR/IT 工具
│  ├─ llm.ts              # ArliAI provider 與模型註冊
│  ├─ config.ts           # 環境變數與 demo 問題
│  ├─ seed.ts             # 建立 / 重建知識庫索引
│  ├─ eval.ts             # recall@5 檢索品質評估
│  └─ canned.ts           # 重新產生 public/canned.json
├─ data/
│  ├─ seed-docs/          # 15 份虛構公司制度、SOP、FAQ Markdown
│  └─ mock/               # 員工通訊錄與假勤餘額 mock JSON
├─ scripts/demo.sh        # curl / SSE demo 腳本（需 jq）
├─ Dockerfile             # 後端容器化範例
└─ .github/workflows/     # GitHub Pages 靜態前端部署
```

## API

| Method | Path | 說明 |
|---|---|---|
| GET | `/api/health` | 狀態（模型、文件數、chunk 數） |
| GET | `/api/config` | demo 問題清單與模型名稱 |
| GET | `/api/docs` | 已索引文件列表 |
| POST | `/api/search` | `{q, topK}` → hybrid 檢索結果（含 via 標記） |
| POST | `/api/chat` | `{q, messages?}` → SSE：`sources` → `token`* → `done` |
| POST | `/api/agent` | `{q}` → SSE：`round`/`tool_call`/`tool_result` → `answer` → `done` |
| POST | `/api/reindex` | 重新建立索引 |

## 部署

- **GitHub Pages**：`public/` 為純靜態前端，push 到 `main` 由 Actions 自動發佈。前端讀取 API base 的順序是 `?api=` 參數 → localStorage；只有從 `localhost` / `127.0.0.1` 開啟時才會預設 `http://localhost:8788`。連不上後端則進入**離線展示模式**（播放 `canned.json` 預錄問答）。
- **後端（任何 Docker 主機）**：預計用法是 `docker build -t demo . && docker run -e ARLIAI_API_KEY=xxx -p 8080:8080 demo`，可部署到 Zeabur / Render / Fly.io。注意：目前 `Dockerfile` 先用 `npm ci --omit=dev` 安裝，卻在 build 階段執行需要 devDependency `tsx` 的 `npm run seed`，因此需先修正 Dockerfile 或依賴配置才能成功建置。
- **臨時公開 demo**：`cloudflared tunnel --url http://localhost:8788` 取得 `*.trycloudflare.com` 網址，貼到前端 API base 即可。

## 常見問題

### 沒有 ArliAI API key 可以體驗嗎？

可以體驗一部分。建立索引、本地 embedding、`/api/search`、`/api/docs` 都不需要 API key；但 `/api/chat` 與 `/api/agent` 會回 503。GitHub Pages 的離線展示模式會播放 `public/canned.json` 內預先產生的問答，也不需要 API key。

### 修改 `data/seed-docs/` 後要怎麼生效？

重新跑 `npm run seed`，或對正在運行的後端送 `POST /api/reindex`。兩者都會清空並重建 SQLite 內的文件與 chunk 索引。

### 如何更換回答模型？

在 `.env` 設定 `CHAT_MODEL`。model id 必須已註冊在 `src/llm.ts`；目前檔案內有 `DeepSeek-V4-Flash-0731`、`GLM-4.7`、`GLM-4.6-Derestricted-v5`。

### `npm run demo` 為什麼需要 `jq`？

`scripts/demo.sh` 用 `jq` 格式化 `/api/health`、`/api/docs` 與 `/api/search` 的 JSON 輸出。未安裝 `jq` 時仍可直接用瀏覽器或 curl 呼叫 API。

## 為什麼這樣設計

- **Hybrid retrieval 而非純向量**：制度文件常有精確名詞（統編、SLA、P0），BM25 補向量模型的盲點；CJK 用 bigram tokenizer 避免分詞器落差。
- **本地 embeddings**：知識庫向量不經外部 API，呼應「企業資料不出內網」的導入場景；只有最終回答走 LLM。
- **pi-ai 作為 LLM 抽象層**：目前的 ArliAI OpenAI-compatible endpoint 可用 `CHAT_MODEL` 切換已註冊模型；若要接其他 provider，則在 `src/llm.ts` 透過 pi-ai 註冊對應 provider，不必重寫 RAG / Agent 流程。
- **Agent 與 RAG 分層**：RAG 是只讀問答；Agent 才賦予寫入權（開單、請假），並保留完整 tool-call 追蹤供稽核。
