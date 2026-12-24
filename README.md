# 企業知識治理與 RAG 檢索

**Enterprise Knowledge Governance & RAG**  
以企業人資行政規範為情境的文件治理、資料清理與 AI 知識檢索導入研究

- Project Status：**In Progress**
- Target Version：**V0.1 Portfolio Preview**
- 目前處於規劃與預發布準備階段；尚未完成 RAG 技術實作及檢索品質驗證。

## 專案概述

本專案是自主系統分析與 AI 技術整合研究，從文件品質、資料治理、版本管理及知識檢索可靠性出發，以檢索增強生成（Retrieval-Augmented Generation，RAG）作為後續技術驗證手段。

## 商業背景與核心問題

本專案源自過往企業工作經驗中，對內部知識管理、人資行政規範、文件品質及資訊檢索問題的實際觀察。文件命名不一致、新舊版本混雜、公告格式分散，以及正式制度名稱與員工用語不同，都可能增加查找與確認適用資訊的難度；導入 AI 知識庫時，資料來源或有效期間不明也可能影響回答可靠性。

為保護原企業機密及員工個人資料，本研究重新建構去識別化的企業應用情境，並規劃使用自行建立的模擬文件與測試資料進行後續研究。實際問題觀察與模擬研究資料是不同的來源。

## 專案目標與作品定位

- 定義知識查詢與文件治理問題，整理高階需求及研究範圍。
- 規劃文件盤點、清理、分類、中繼資料及版本管理方式。
- 設計概念性 RAG 流程與檢索品質驗證方向，評估資料治理的影響。
- 呈現自主分析與技術研究過程；本專案並非原企業正式委託或已完成導入的專案。

## 應用情境與研究範圍

研究情境聚焦企業內部人資行政規範，規劃一般請假、颱風假、生理假及薪酬標準四項知識主題。員工為制度查詢者，文件管理者負責文件內容、分類、版本與有效性。

V0.2 規劃建立 8–12 份 JPG、PDF、XLSX 模擬原始文件及 12–16 項檢索測試案例；數量僅為規劃，資料與案例尚未建立。模擬制度只供研究，不作為實際勞動法規或人資制度建議。

## 解決方案與資料處理概念

規劃流程為：原始文件 → 資料盤點 → 文件解析／光學字元辨識（Optical Character Recognition，OCR）→ 資料清理與標準化 → 文件治理 → 分塊（Chunking）→ 向量嵌入（Embedding）／索引 → RAG 檢索與生成 → 結果驗證。文件來源、版本與有效期間將是治理和驗證的重點；此流程尚未實作。


### 企業知識治理與 RAG 檢索概念流程圖

Enterprise Knowledge Governance & RAG — Conceptual Knowledge Processing Pipeline

```mermaid
flowchart TD
    subgraph L1["Layer 01｜資料來源層 Data Sources"]
        JPG["JPG｜圖片公告<br/>模擬文件 Synthetic Documents"]
        PDF["PDF｜制度規章<br/>模擬文件 Synthetic Documents"]
        XLSX["XLSX｜薪酬及制度表格<br/>模擬文件 Synthetic Documents"]
    end
    subgraph L2["Layer 02｜資料治理層 Data Governance"]
        INV["原始文件盤點<br/>Data Inventory"]
        PARSE["文件解析；需要時執行 OCR<br/>Document Parsing & OCR"]
        CLEAN["資料清理與標準化<br/>Cleaning & Standardization"]
        GOV["文件分類與 Metadata<br/>版本、有效期間、原始來源追溯"]
    end
    subgraph L3["Layer 03｜知識檢索層 RAG Retrieval"]
        CHUNK["文字分段<br/>Chunking"]
        EMBED["向量化<br/>Embedding"]
        INDEX["知識索引／向量資料庫<br/>Knowledge Index / Vector Database"]
        QUERY["員工查詢<br/>User Query"]
        RET["相關知識檢索 Retrieval<br/>考量版本與有效期間適用性"]
        LLM["大型語言模型生成<br/>LLM Generation"]
        ANSWER["查詢答案與資料來源參照<br/>證據不足時適當回應"]
    end
    subgraph L4["Layer 04｜品質驗證層 Evaluation"]
        EVAL["V0.2 Planned Evaluation<br/>Evaluation Status: NOT TESTED"]
        ACC["答案正確性<br/>Answer Accuracy"]
        VER["版本與有效期間適用性<br/>Version Validity"]
        TRACE["資料來源可追溯性<br/>Source Traceability"]
        INSUFF["證據不足時的回應<br/>Insufficient Evidence"]
    end
    JPG --> INV
    PDF --> INV
    XLSX --> INV
    INV --> PARSE --> CLEAN --> GOV
    GOV --> CHUNK --> EMBED --> INDEX
    INDEX --> RET
    QUERY --> RET
    QUERY --> LLM
    RET --> LLM --> ANSWER
    ANSWER -. "後續研究與測試" .-> EVAL
    EVAL --> ACC
    EVAL --> VER
    EVAL --> TRACE
    EVAL --> INSUFF
    classDef source fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef governance fill:#ccfbf1,stroke:#0f766e,color:#134e4a,stroke-width:2px;
    classDef retrieval fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b;
    classDef evaluation fill:#f3f4f6,stroke:#6b7280,color:#111827;
    class JPG,PDF,XLSX source;
    class INV,PARSE,CLEAN,GOV governance;
    class CHUNK,EMBED,INDEX,QUERY,RET,LLM,ANSWER retrieval;
    class EVAL,ACC,VER,TRACE,INSUFF evaluation;
    style L2 fill:#f0fdfa,stroke:#0f766e,stroke-width:2px
```

[Mermaid 原始碼](assets/diagrams/Knowledge-Pipeline.mmd)為主要維護來源。本圖屬 V0.1 概念設計，尚未實作或部署；檢索的版本與有效期間過濾方式仍待平台能力驗證。品質驗證為 V0.2 規劃中的後續研究與測試，並非每次查詢的既有系統功能。

## 技術研究方向

預定技術方向（PROPOSED）為 Google Cloud Vision API、Python、Dify 與 Amazon Bedrock：分別研究圖片文字辨識、多格式資料處理與治理、知識庫及 RAG 工作流程，以及候選模型服務。此組合對應圖片公告難以檢索、文件治理及小規模 PoC 的需求；Tesseract 為本機 OCR 備選（ALTERNATIVE）。

技術方向已確認，實際工具與模型選型、平台整合、部署及成本均待驗證；技術實作與可行性驗證為 NOT TESTED，尚未完成雲端服務或 Dify 串接。詳見[技術選用與預定架構](docs/02-Solution-Design.md#技術候選方案)及[預定技術整合架構原始碼](assets/diagrams/Proposed-Technology-Architecture.mmd)。

## 版本規劃與目前進度

| 版本 | 規劃內容 | 狀態 |
|---|---|---|
| V0.1 Portfolio Preview | 問題與需求、治理及概念設計、實作路線圖、GitHub 公開預發布 | IN PROGRESS；路線圖初稿已建立，公開發布及驗收待完成 |
| V0.2 Functional PoC | 模擬資料、解析與治理、最小可行 RAG、清理前後比較 | PLANNED |
| V0.3 Extended Integration | Bedrock 進階應用、API、自訂介面、權限與自動化 | DEFERRED；選做，未承諾實作 |

專案命名、定位、最小發布範圍、版本與實作邊界已確認；本機儲存庫與基礎目錄已建立。文件與路線圖初稿已建立，尚待使用者最終驗收；GitHub 公開發布尚未完成，RAG 實作及檢索品質驗證尚未完成（NOT TESTED）。

## 專案文件導覽

- [商業背景與高階需求](docs/01-Business-Context.md)
- [解決方案設計](docs/02-Solution-Design.md)
- [實作路線圖](docs/03-Implementation-Roadmap.md)：初稿已建立，尚待使用者最終驗收。

## 資料聲明與研究限制

不公開原企業名稱，不使用原企業實際文件、公告、規章、薪酬資料或員工個資，也不揭露可辨識原企業的敏感業務細節。研究用企業名稱、制度內容、原始文件及測試資料均為自行建立的虛構資料，尚待後續建立。

本研究未宣稱進行正式訪談、調查、需求確認或接受企業委託，也未宣稱在原企業導入 RAG 或取得實際改善成果。技術實作、對照實驗及檢索品質均尚未驗證（NOT TESTED）。
