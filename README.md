# RAG Agent Course

RAG Agent 是一款結合檢索增強生成（Retrieval-Augmented Generation, RAG）與大型語言模型（Large Language Model, LLM）的智慧代理（AI Agent），具備網路搜尋、私有知識檢索與迭代優化回答的能力。

> **狀態：** 本專案為 2025 年課程教材，最後一次提交為 2025-07-25，之後未再維護。

- [課程簡報 (PPT)](https://github.com/SDPM-lab/rag-agent-course/blob/main/docs/2025%E6%99%BA%E6%85%A7%E5%89%B5%E6%96%B0%E9%97%9C%E9%8D%B5%E4%BA%BA%E6%89%8D-%E6%89%93%E9%80%A0%E5%B1%AC%E6%96%BC%E8%87%AA%E5%B7%B1%E7%9A%84%E6%99%BA%E6%85%A7%20AI%20Agent%20%E6%87%89%E7%94%A8.pptx)
- [Example Code](https://github.com/SDPM-lab/rag-agent-course/blob/main/rag-agent-example.ipynb)　[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SDPM-lab/rag-agent-course/blob/main/rag-agent-example.ipynb)

## Workflow

<image src="https://raw.githubusercontent.com/SDPM-lab/rag-agent-course/refs/heads/main/docs/workflow.png" alt="workflow.png">

Agent 以 LangGraph 建立（`modules/graph.py`），節點依序為：

1. **retrieve_documents**：由 LLM 擬定查詢語句，從使用者上傳的知識文件（FAISS 向量資料庫）檢索參考資料
2. **related_guard**：由 LLM 逐一判斷檢索結果是否與問題相關，只保留相關文件
3. **web_search**：相關文件不足 5 份時，由 LLM 擬定搜尋語句，透過 SearXNG（engines：`google`、`wiki`）上網搜尋補足
4. **answer_generation**：根據參考資料產生回答
5. **answer_guard**：由 LLM 檢查回答是否符合問題與參考資料；不合格時附上修改建議重新產生，最多 5 次

## 專案結構

```
├── app.py                     # Gradio 網頁介面（port 18080）
├── modules/
│   ├── graph.py               # RAG Agent 工作流程（LangGraph）
│   └── embeddings.py          # 呼叫 OpenAI 相容 API 的嵌入模型
├── rag-agent-example.ipynb    # 課堂範例：在 Colab 中部署 SearXNG 與 Ollama 並建立 Agent
├── demo-course-information.md # 網頁介面「Use Demo File」使用的示範知識文件
├── main.py                    # 隨機印出一個示範問題
├── searxng/                   # SearXNG 設定（settings.yml、uwsgi.ini）
├── Dockerfile
├── docker-compose.yaml        # searxng + rag-agent 兩個服務
└── docs/                      # 簡報、流程圖、SearXNG 設定說明
```

## Setup

### Environments
- python: 3.11

### 方式一：Colab Notebook（課堂範例）

`rag-agent-example.ipynb` 會在 Notebook 環境中下載並啟動 SearXNG（`127.0.0.1:18080`）與 Ollama（`localhost:11434`），拉取 `gemma3:12b` 與 `all-minilm:22m` 模型，再建立 Agent 與 Gradio 介面。建議使用有 GPU 的 Colab 執行環境，依序執行每個儲存格即可。

### 方式二：本機執行 `app.py`

```bash
pip install langchain langgraph gradio langchain-community faiss-cpu langchain-openai pypdf
```

`app.py` 透過 OpenAI 相容 API 使用聊天模型與嵌入模型（例如 OpenAI，或 Ollama 的 `/v1` 端點），並透過 SearXNG 上網搜尋。以環境變數設定：

| 環境變數 | 說明 | 程式預設值 |
| --- | --- | --- |
| `SEARXNG_BASE_URL` | SearXNG 位址 | `http://127.0.0.1:8080` |
| `OPENAI_BASE_URL` | OpenAI 相容 API 位址 | 無（使用 OpenAI 官方） |
| `OPENAI_API_KEY` | API 金鑰 | 無 |
| `CHAT_MODEL` | 聊天模型名稱 | `chatgpt-3.5-turbo` |
| `EMBED_MODEL` | 嵌入模型名稱 | `text-embedding-3-small` |
| `ROOT_PATH` | （選用）資源請求的根路徑，適用於以反向代理掛載多個服務的情境 | 無 |

```bash
python app.py
```

介面會在 `http://localhost:18080` 啟動（`share=True` 也會產生 Gradio 公開分享連結）。右側可上傳 `.pdf`、`.txt`、`.md` 知識文件，或按「Use Demo File」使用 `demo-course-information.md`。

### SearXNG 需開啟 JSON 格式

Agent 以 JSON 格式呼叫 SearXNG，但 `searxng/settings.yml` 目前的 `search.formats` 只有 `html`。請將 `json` 加入 `formats`，作法可參考 [docs/初次建立searxng-docker.md](docs/初次建立searxng-docker.md)，並以下列指令確認：

```bash
curl -H "Accept: application/json" "http://127.0.0.1:8080/search?q=agent&engines=google&format=json"
```

## Deploy

### Docker

`docker-compose.yaml` 會啟動 `searxng`（port 8080）與 `rag-agent`（port 18080）兩個容器。啟動前請先在 `docker-compose.yaml` 的 `rag-agent` 服務中，把 `OPENAI_BASE_URL`、`OPENAI_API_KEY`、`CHAT_MODEL`、`EMBED_MODEL` 改成你自己的 API 設定，並視需要調整 `ROOT_PATH`。

`Dockerfile` 會安裝 `requirements.txt`，但目前 repo 中沒有這個檔案，建置前需先自行建立（套件可參考上面的 `pip install` 清單）。

```bash
# run
docker-compose up -d --build
open http://localhost:18080

# check logs
docker-compose logs -f
```
