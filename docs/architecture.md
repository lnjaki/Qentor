# Qentor 系統架構說明

> 本文說明 Qentor 各平台共用的通用架構。細節依各平台（教學／工控／環控／資料查詢）而異，此處為公開層級的概覽。

## 整體架構

```mermaid
flowchart LR
    U[使用者<br>一句中文] --> FE[Web 前端<br>Vue 3 / React]
    FE --> BE[後端 API<br>FastAPI]
    BE --> LLM[LiteLLM 統一介面<br>vLLM / llama.cpp / Ollama<br>或雲端模型 API]
    BE --> RAG[檢索層<br>FAISS 向量 + BM25 混合<br>ChromaDB]
    BE --> DB[(PostgreSQL<br>帳號/歷程/稽核)]
    BE --> DEV[設備整合層<br>Modbus TCP / 廠商 Web API / SQL]
```

## 模組組成

| 層 | 技術 | 說明 |
|----|------|------|
| 前端 | Vue 3 / React + TailwindCSS | 對話介面、儀表板、管理後台 |
| 後端 | FastAPI（Python, async） | 意圖解析、工具調度、權限與稽核 |
| 模型層 | LiteLLM 統一介面 | 一套程式碼支援 vLLM、llama.cpp、Ollama 與雲端 API，可依場域硬體替換 |
| 檢索層 | FAISS + BM25 混合、ChromaDB、多語 embedding | 向量與關鍵字雙引擎，答案附出處 |
| 資料庫 | PostgreSQL（Docker） | 使用者、學習歷程、操作稽核 |
| 設備層 | Modbus TCP、廠商 Web API、既有 SQL DB | 介接現場設備與系統 |

## 部署拓撲（地端離線）

```mermaid
flowchart TB
    subgraph 用戶場域（可完全離線）
        S[伺服器<br>建議 NVIDIA GPU]
        S --- M[本地 LLM + Embedding]
        S --- V[向量庫 / PostgreSQL]
        S --- W[Web 服務 systemd/Docker]
        W --- C1[教室/產線的瀏覽器]
        W --- E[Modbus 設備 / 環控箱]
    end
    USB[USB 離線安裝包] -.安裝/更新.-> S
```

要點：

- **資料不出門**：對話、文件、感測數據全部留在場域內
- **USB 離線安裝**：無外網環境以安裝包部署與更新
- **服務常駐**：systemd 服務 + 開機自動啟動 + 健康監控心跳
- **混合模式可選**：也可雲端模型 + 地端資料的折衷配置

## 工控寫入的誠信設計

寫入設備是高風險動作，Qentor 的鐵律是「**三態分離**」——未送達／已送出未確認／已確認套用，三者絕不混用：

```mermaid
sequenceDiagram
    participant 使用者
    participant AI
    participant 設備
    使用者->>AI: 「把速度調到 50%」
    AI->>使用者: 指令摘要（暫存器/數值），請確認
    使用者->>AI: 確認
    AI->>設備: Modbus 寫入
    AI->>設備: 回讀驗證
    設備-->>AI: 回讀值一致
    AI->>使用者: ✅ 已確認套用（含稽核紀錄）
```

每筆寫入留存：操作人、時間、指令、回讀結果。AI 只有在回讀一致後才可宣稱「已完成」。

## 權限模型

- 教學平台：管理者／教師／學生
- 研究平台：PI／研究員／助理
- 所有對話與操作留存紀錄；寫入類權限獨立授予，不隨讀取權自動取得
