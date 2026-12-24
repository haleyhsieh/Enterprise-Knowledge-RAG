# 解決方案設計

## 解決方案概述

本自主研究以文件治理為基礎，規劃從多格式資料整理、版本管理到檢索增強生成（Retrieval-Augmented Generation，RAG）及品質驗證的概念流程。方案與實驗為 PLANNED，技術實作與成效尚未驗證。

## 資料來源與模擬資料規劃

商業問題源自過往企業工作中對知識管理、人資行政規範、文件品質與檢索問題的實際觀察；實驗則使用重新建構的去識別化情境，以及自行建立的虛構企業文件、制度與測試資料。兩者來源不同，研究並非原企業正式委託或導入專案。

V0.2 規劃四項主題：一般請假、颱風假、生理假及薪酬標準；建立 8–12 份 JPG、PDF、XLSX 模擬文件與 12–16 項測試案例。目前均尚未建立。不得使用原企業名稱、實際文件、公告、規章、薪酬資料、員工個資或可辨識企業的敏感細節；模擬制度僅供研究，不作為實際勞動法規或人資制度建議。

## 資料處理與治理流程

原始文件 → 資料盤點 → 文件解析／光學字元辨識（Optical Character Recognition，OCR）→ 資料清理與標準化 → 文件治理 → 分塊（Chunking）→ 向量嵌入（Embedding）／索引 → RAG 檢索與生成 → 結果驗證。

此為規劃中的邏輯流程，非已完成的架構或部署。處理時應保留原始來源與清理紀錄，並將內容或適用性不明的資料標記待確認。

[Knowledge Pipeline Mermaid 原始碼](../assets/diagrams/Knowledge-Pipeline.mmd)及 [README 概念流程圖](../README.md#企業知識治理與-rag-檢索概念流程圖)呈現 V0.1 概念設計，並非已實作或部署的架構。

## Metadata 與版本管理策略

以下中繼資料（Metadata）為最小概念建議，尚非正式資料庫 Schema 或 Dify Metadata 規格。

| 欄位 | 用途 |
|---|---|
| `document_id` | 文件識別碼 |
| `title` | 文件名稱 |
| `category` | 文件分類 |
| `source_reference` | 原始文件來源參照 |
| `version` | 文件版本 |
| `effective_from` | 生效日期 |
| `effective_to` | 失效日期 |
| `status` | 文件狀態 |

原始文件與清理後資料應保留可追溯關係，舊版本不直接覆寫。檢索應考量有效期間與查詢適用日期；缺乏版本或日期時標記待確認。版本衝突不僅依檔名或檔案修改時間自動判定，須保留問題供後續確認。

## RAG 概念架構

規劃將治理後文件分塊並建立向量索引，依查詢與適用條件檢索相關內容，再以檢索證據輔助生成回答及來源資訊。證據不足或適用性不明時應提示；實際過濾與生成方式仍待技術驗證，無法保證回答正確。

## 技術候選方案

| 方向 | 預定評估用途 | 狀態 |
|---|---|---|
| Dify | 優先評估知識庫與 RAG 應用平台 | PENDING |
| AWS Bedrock | 模型及 RAG 相關服務候選 | PENDING |
| 文件解析、OCR 與清理 | 評估多格式內容擷取與標準化 | PENDING |
| Chunking、Metadata、Embedding、向量資料庫（Vector Database） | 評估索引、檢索與治理所需能力 | PENDING |

預定技術方向已確認，具體工具選型、模型版本、平台整合、部署方式及成本仍待驗證；尚未完成帳號設定、串接、選型、部署或成本驗證，不預設平台支援任何特定格式或能力。

### 多格式文件解析策略（Multi-format Document Processing Strategy）

不同格式採適當方式解析為共同治理可用的中間內容，再進行文字清理、標準化、分類、Metadata、版本、有效期間與來源追溯，不為每種格式建立獨立完整架構。JSON／CSV 為候選中間資料與實驗紀錄格式，實際匯入及 Metadata 傳遞待 Dify 驗證，尚無正式 Schema。

| 格式 | 資料特性 | 預定處理方式與候選工具 | 範圍 |
|---|---|---|---|
| JPG | 影像型非結構化資料 | OCR：Google Cloud Vision API | V0.2 |
| PDF | 版面導向文件 | 文字擷取：PyMuPDF；掃描文件視需要使用 Vision OCR | V0.2 |
| XLSX | 表格型資料 | 表格及欄位解析：Pandas／openpyxl | V0.2 |
| PNG | 影像型非結構化資料 | OCR：Google Cloud Vision API | Target |
| CSV | 結構化表格 | 欄位解析：Pandas | Target |
| DOCX | 具文件結構的文字 | 段落、標題及表格擷取：python-docx | Target |
| TXT | 非結構化文字 | 文字讀取：Python | Target |
| XML | 半結構化資料 | 標籤與階層解析：ElementTree | Target |
| JSON | 半結構化資料 | 鍵值與階層解析：Python json | Target |
| HTML | 半結構化資料 | 標籤解析與文字擷取：Beautiful Soup | Target |

Target Scope 為上述格式的可擴充目標，不代表已支援。V0.2 PoC Scope 仍僅為 JPG、PDF、XLSX、四項人資知識主題、8–12 份模擬原始文件及 12–16 項測試案例，尚未建立。DOCX 指 Word Open XML，不包含舊版 DOC 或 Google Docs API。候選函式庫均不代表已安裝或驗證。

### Proposed Technology Stack

核心方向為 Google Cloud Vision API、Python、Dify 與 Amazon Bedrock（PROPOSED）；方向決策為 CONFIRMED，但具體工具、模型版本與部署方式為 PENDING，並非已實作。Tesseract 為 ALTERNATIVE，不要求與雲端 OCR 同時實作或新增正式比較實驗。

| 技術層級／技術 | 預定用途 | 選用理由 | 範圍 | 狀態 |
|---|---|---|---|---|
| VS Code／Codex | 開發環境 | 輔助編輯與開發 | 研究 | PROPOSED |
| Git／GitHub | 版本與發布 | 管理變更及公開作品 | V0.1 起 | PROPOSED；本機 Git 已初始化，GitHub 發布尚未完成 |
| Python | 多格式解析、API、清理、治理及實驗整理 | 批次處理及可重複執行紀錄 | V0.2 | PROPOSED |
| Google Cloud Vision API | 圖片及掃描文件 OCR，取得文字及結構化回應供校正 | 回應圖片不可檢索問題，研究 API request／response 與轉換 | V0.2 | PROPOSED |
| Tesseract | 本機 OCR 備選 | 因應雲端成本、限制或不宜外傳資料 | 備選 | ALTERNATIVE |
| PyMuPDF | PDF 文字擷取 | 評估版面文件解析 | V0.2 | PROPOSED |
| Pandas／openpyxl | Excel 表格解析 | 評估欄位處理 | V0.2 | PROPOSED |
| python-docx／ElementTree／json／Beautiful Soup | 擴充格式解析 | 依格式結構處理文字與資料 | Target | PROPOSED |
| JSON／CSV | 中間資料、Metadata 及實驗紀錄 | 便於交換與整理，實際匯入待驗證 | V0.2 候選 | PROPOSED |
| Dify | Knowledge Base、Chunking、Embedding 設定、索引與檢索、Metadata 輔助檢索、Chatflow、Prompt 及 Web App | 利用既有流程與介面，減少自行開發基礎設施 | V0.2 | PROPOSED |
| Amazon Bedrock | LLM、Embedding 模型服務及 IAM 存取研究 | 評估雲端模型與企業整合 | V0.2 | PROPOSED |
| Claude 系列 | LLM 候選 | 評估文件問答 | V0.2 候選 | PROPOSED |
| Cohere Embed Multilingual／Amazon Titan Text Embeddings | Embedding 候選；Titan 為備選方向 | 評估多語語意檢索 | V0.2 候選 | PROPOSED |
| Dify 管理的知識索引 | 知識索引及檢索 | 配合平台工作流程 | V0.2 | PROPOSED |
| Dify Web App | 既有對話介面 | 無須另行開發前端 | V0.2 | PROPOSED |
| Excel／CSV／Python | 實驗紀錄與結果分析 | 整理比較與限制 | V0.2 | PROPOSED |

Vision 優先評估 DOCUMENT_TEXT_DETECTION，TEXT_DETECTION 為其他候選；繁體中文品質、認證、雲端專案設定、計費限制、校正及例外處理均待驗證。JPG 與掃描 PDF 不假設使用相同 API 呼叫；PDF 直接處理或轉為頁面影像均待 V0.2 確認。

Dify 的格式與匯入、Metadata／版本過濾、知識庫與檢索參數、Bedrock 整合、Cloud／Self-hosted、Web App 分享與存取、成本及模型呼叫限制均待驗證。Bedrock 的供應商整合、Region 與模型可用性、多語品質、IAM、認證、存取條件、成本及檢索品質均待驗證，不指定模型版本。預定由 Dify 管理知識庫及 RAG 流程，Bedrock 提供候選模型服務；不要求另建 Bedrock Knowledge Bases，也不宣稱已有公開可用介面。

### 預定技術整合架構（Proposed Technology Architecture）

此圖為 V0.2 預定整合概念，並非已部署架構；虛線區分待驗證整合及後續研究。平台無關的商業資料流程仍見 [Knowledge Pipeline](../assets/diagrams/Knowledge-Pipeline.mmd)，本圖呈現候選工具關係。[本圖 Mermaid 原始碼](../assets/diagrams/Proposed-Technology-Architecture.mmd)為主要維護來源。

```mermaid
flowchart TD
    subgraph L1["Layer 01｜模擬資料來源 Data Sources"]
        JPG["JPG 圖片公告"]
        PDF["PDF 制度規章"]
        XLSX["XLSX 制度與薪酬表格"]
    end
    subgraph L2["Layer 02｜文件處理 Document Processing"]
        VISION["Google Cloud Vision API<br/>OCR"]
        PDFTEXT["PyMuPDF<br/>文字擷取"]
        SCAN["掃描 PDF<br/>OCR 路徑待驗證"]
        EXCEL["Pandas／openpyxl<br/>表格解析"]
        TESS["Tesseract<br/>ALTERNATIVE"]
    end
    subgraph L3["Layer 03｜資料治理 Data Governance"]
        PY["Python｜清理與標準化<br/>Normalized Content"]
        GOV["分類、Metadata、版本與有效期間<br/>原始來源追溯"]
    end
    subgraph L4["Layer 04｜AI 與 RAG 整合"]
        KB["Dify Knowledge Base<br/>Chunking 與 Knowledge Index"]
        RET["Dify Retrieval"]
        CHAT["Dify Chatflow"]
        EMB["Amazon Bedrock<br/>Embedding 候選模型"]
        LLM["Amazon Bedrock<br/>LLM 候選模型"]
    end
    subgraph L5["Layer 05｜應用與驗證 Application & Evaluation"]
        USER["使用者查詢 User Query"]
        APP["Dify Web App"]
        ANSWER["答案與資料來源參照"]
        TEST["A／B 對照實驗<br/>NOT TESTED"]
        METRICS["答案正確性、版本適用性<br/>來源追溯、證據不足回應"]
    end
    JPG --> VISION
    PDF --> PDFTEXT
    PDF --> SCAN
    SCAN --> VISION
    XLSX --> EXCEL
    VISION --> PY
    PDFTEXT --> PY
    EXCEL --> PY
    TESS -. "備選 OCR" .-> PY
    PY --> GOV
    GOV -. "匯入與 Metadata 對應待驗證" .-> KB
    KB --> RET
    USER --> APP --> CHAT
    CHAT --> RET
    RET --> CHAT
    CHAT --> APP --> ANSWER
    KB -. "跨平台整合待驗證：索引向量化" .-> EMB
    RET -. "跨平台整合待驗證：查詢向量化" .-> EMB
    CHAT -. "跨平台整合待驗證：生成" .-> LLM
    ANSWER -. "後續研究與測試" .-> TEST
    TEST -. "後續研究與測試" .-> METRICS
    classDef source fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef ocr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef python fill:#ccfbf1,stroke:#0f766e,color:#134e4a;
    classDef dify fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b;
    classDef bedrock fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef evaluation fill:#f3f4f6,stroke:#6b7280,color:#111827;
    class JPG,PDF,XLSX,USER,ANSWER source;
    class VISION ocr;
    class PDFTEXT,SCAN,EXCEL,TESS,PY,GOV python;
    class KB,RET,CHAT,APP dify;
    class EMB,LLM bedrock;
    class TEST,METRICS evaluation;
```

### 技術參考與資料安全

以下為後續研究的官方參考，並非已完成逐項研究或相容性驗證：[Google Cloud Vision OCR](https://cloud.google.com/vision/docs/ocr)、[Python](https://docs.python.org/3/)、[Dify](https://dify.ai/)、[Dify Documentation](https://docs.dify.ai/)、[Amazon Bedrock](https://aws.amazon.com/bedrock/)、[Amazon Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)、[Tesseract](https://tesseract-ocr.github.io/)。

未來 Google Cloud 與 AWS 憑證不得寫入 Repository；API Request／Response 紀錄須移除憑證及敏感資訊。實際企業資料傳送至外部雲端服務前須另行評估資料安全與合規要求；本研究不代表已完成正式企業環境安全評估。研究資料均自行建立並模擬，不使用原企業機密或真實員工個資，也不提供實際人資制度或法律建議。

## 資料品質改善對照實驗

| 組別 | 規劃資料處理 |
|---|---|
| A：原始資料 | 基本匯入或平台預設處理；保留原始命名及新舊版本混雜情境，不額外補充治理資訊。 |
| B：治理後資料 | 補充 OCR 或格式轉換、標準化命名與內容、分類、版本與有效期間管理及 Metadata。 |

兩組應盡量維持相同模型、Embedding、Chunking、檢索參數與測試問題。若平台限制使設定不一致，應記錄差異及其對結果的影響；若原始 JPG 或其他格式無法直接匯入，應記錄為資料可用性問題，不假設平台支援或隱藏限制。實驗尚未執行（NOT TESTED）。

## 檢索品質驗證方向

| 驗證維度 | 案例類型與預期行為 | 結果 |
|---|---|---|
| Answer Accuracy（答案正確性） | 以文件可支持的問題檢查回答是否符合內容 | NOT TESTED |
| Version Validity（版本與有效期間適用性） | 依查詢日期檢查是否引用適用版本 | NOT TESTED |
| Source Traceability（資料來源可追溯性） | 檢查回答是否能回溯至相關文件 | NOT TESTED |
| Insufficient Evidence（證據不足） | 文件缺漏或適用性不明時，應提示不足而非無依據回答 | NOT TESTED |

## 技術限制與待確認事項

- PENDING：格式可用性、解析與 OCR 品質、版本衝突處理，以及平台過濾和來源呈現方式。
- PENDING：模型與平台選型、整合方式、部署、成本、測試方法及對照組可比性。
- PLANNED：建立模擬資料與案例，執行最小可行流程及品質驗證。
- DEFERRED：V0.3 的 Bedrock 進階應用、API、自訂介面、權限管理及自動化，均屬選做且未承諾實作。

目前沒有實驗數據、準確率或企業導入改善成果，也未宣稱完成正式訪談、調查或需求確認。
