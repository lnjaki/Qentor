# Qentor — 讓機器聽懂人話・讓學習更生動

> **Qentor**（[qentor.net](https://qentor.net)）是台灣的生成式 AI 落地應用品牌，為**技職院校、設備商與研究單位**打造「**可地端部署、用中文就能操作**」的 AI 系統。
>
> 品牌名 = **Question × Mentor**：讓 AI 成為你能用一句話就請教的導師。

**Qentor** (qentor.net) is a Taiwan-based brand focused on putting generative AI to work in the field: **on-premise, plain-language-operated AI systems** for vocational schools, equipment makers and research institutes. The name combines **Question × Mentor** — an AI mentor you can consult in a single sentence.

---

## 為什麼存在

大多數 AI 專案停在「展示」；現場真正的問題是：

- 學校/工廠的資料**不能上雲**（隱私、法規、封閉網路）
- 現場人員**不想學指令**，只想把事情講出來就完成
- 系統要能**接上既有設備與資料庫**，而不是另建孤島

Qentor 的答案：整套系統（語言模型、向量檢索、資料庫）裝進**用戶自己的機器**，支援 **USB 離線安裝**，操作介面就是**一句中文**。

## 五套實際上線的平台

| # | 平台 | 一句話說明 | 核心技術 |
|---|------|-----------|---------|
| 1 | **CM-Assistant AI 教學助理** | 老師上傳講義即成知識庫，AI 引用教材原文回答並附出處，追蹤學習歷程 | LLM + RAG（FAISS 向量 + BM25 混合檢索）、多模型支援 |
| 2 | **AI 智慧工控平台** | 用一句中文操控 Modbus 工業設備，警報即時解讀、異常趨勢預警 | 自然語言 → Modbus TCP、執行前確認、回讀驗證、完整稽核 |
| 3 | **蘇格拉底 AI 程式導師** | 不直接給答案的 AI 家教：五級提示逐步解鎖，培養獨立解題 | 引導式教學、Docker 程式碼沙箱、誤區診斷 |
| 4 | **AI 智慧植物箱平台** | 對話式環控研究平台：中文控制設備、文獻查詢、影像庫、閉迴路控制 | 設備 Web API 整合、栽培文獻 RAG、CLIP 以圖搜圖 |
| 5 | **AI 資料庫助理** | 對資料庫「說中文」查庫存、看報表 | 自然語言 → 安全唯讀 SQL、白名單、權限控管 |

> 🖥️ 互動展示：[qentor.net/demos.html](https://qentor.net/demos.html)

## 關鍵差異

- **地端離線部署（on-premise / offline）** — LLM、向量庫（FAISS／ChromaDB）、資料庫（PostgreSQL）全部裝在用戶場域，支援 USB 離線安裝，**資料不出門**
- **中文自然語言操作** — 操作設備、查知識、查數據都是一句話完成
- **真實上線** — 五套平台皆為實際運轉中的系統，非概念展示
- **模型彈性** — LiteLLM 統一介面：vLLM / llama.cpp / Ollama 本地引擎，或雲端模型 API
- **誠信設計** — 工控寫入「執行前確認＋操作人＋時間＋回讀驗證」完整稽核；AI 只在確認送達後才說「已完成」

## 文件

- [系統架構說明](docs/architecture.md) — 通用架構、部署拓撲、模組組成
- [地端離線部署 LLM 實務筆記](docs/on-premise-llm-notes.md) — 我們踩過的坑與作法
- [常見問答（技術與資安）](docs/faq.md) — 模型/硬體、權限稽核、可介接系統、維運

## 導入流程

```
需求訪談與場域盤點 → 快速 PoC（用真實資料實測）→ 客製整合 → 地端部署與維運
```

## 聯絡

- 官網：[https://qentor.net](https://qentor.net)（繁中／English／日本語）
- Email：service@cenming.com.tw（1 個工作天內回覆）

---

*本 repo 為 Qentor 的公開技術介紹文件，不包含產品原始碼。內容以 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh_TW) 授權。*
