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

以下中繼資料（Metadata）為最小概念建議，尚非正式資料庫 Schema 或平台 Metadata 規格。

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

考量企業資安政策、供應商合規審查、第三方平台依賴、部署維護成本及 AWS 原生服務整合需求，本研究優先評估 AWS Managed Services 與 Serverless Architecture，以建立低維運負擔的輕量化 RAG 概念驗證方案。方向決策為 CONFIRMED，候選方案為 PROPOSED，具體選型、模型、區域、整合與部署均為 PENDING；技術實作及驗證為 PLANNED／NOT TESTED。

### 多格式文件解析策略（Multi-format Document Processing Strategy）

不同格式解析為共同治理可用的中間內容，再執行清理、標準化、分類、Metadata、版本、有效期間及來源追溯。JSON／CSV 為候選中間資料及實驗紀錄格式，尚無正式 Schema；S3 與 Knowledge Bases 的匯入格式、Metadata 對應及同步方式待驗證。

| 格式 | 特性 | 預定處理與候選工具 | 範圍 |
|---|---|---|---|
| JPG | 影像型 | Vision API OCR；Tesseract 備選 | V0.2 |
| PDF | 版面文件 | PyMuPDF 文字擷取；掃描文件必要時 OCR | V0.2 |
| XLSX | 表格資料 | Pandas／openpyxl 欄位解析 | V0.2 |
| PNG | 影像型 | Vision API OCR | Target |
| CSV | 結構化表格 | Pandas | Target |
| DOCX | 結構化文字 | python-docx 段落、標題及表格擷取 | Target |
| TXT | 非結構化文字 | Python 文字讀取 | Target |
| XML／JSON | 半結構化 | ElementTree／Python json 階層解析 | Target |
| HTML | 半結構化 | Beautiful Soup 標籤解析與文字擷取 | Target |

Target Scope 為既有可擴充目標，不代表已支援。V0.2 PoC Scope 不變：JPG、PDF、XLSX，四項人資主題、8–12 份模擬文件與 12–16 項測試案例，均尚未建立。DOCX 指 Word Open XML，不含舊版 DOC 或 Google Docs API。工具均為候選，尚未安裝或驗證。

### Proposed Technology Stack

| 技術／狀態 | 預定用途及選用理由 | 待確認事項 |
|---|---|---|
| Google Cloud Vision API／PROPOSED | JPG 與必要掃描文件 OCR；研究跨雲端 API 及結構化回應 | 繁體中文品質、格式、認證、費用、校正及例外處理 |
| Tesseract／ALTERNATIVE | 本機 OCR 備選，因應外傳限制或成本 | 是否採用及辨識品質；不強制與雲端 OCR 同時實作 |
| Python／PROPOSED | 多格式解析、清理、標準化、分類與 Metadata；保留原始文件、結果和來源關係，支援可重複的資料品質研究 | 函式庫與處理流程 |
| PyMuPDF、Pandas／openpyxl／PROPOSED | PDF 及 XLSX 解析 | 格式與資料擷取能力 |
| JSON／CSV／PROPOSED | 中間內容、Metadata 與實驗紀錄候選 | 實際匯入及對應方式 |
| Amazon S3／PROPOSED | 儲存清洗後文件及 Metadata，作為知識庫候選資料來源 | 格式、Metadata 對應與同步 |
| Amazon Bedrock Knowledge Bases／PROPOSED | 優先評估託管式知識庫，減少自行建立 RAG 基礎設施 | 匯入、Chunking、Embedding、Retrieval、Metadata Filtering 與來源引用 |
| Amazon S3 Vectors／PROPOSED | 優先評估低固定維運負擔的向量儲存，避免預先建立持續付費的叢集 | Region、模型相容性、Metadata 限制、檢索能力及費用；不保證免費 |
| Amazon Bedrock 模型／PROPOSED | 候選 Embedding 與 LLM 服務 | 模型、區域、中文品質、存取條件及費用 |
| AWS Lambda／PROPOSED | 輕量後端請求驗證、用量控制、RAG 查詢與結果回傳；不預先建立常駐 EC2 | Serverless 整合、部署與維護成本 |
| API Gateway 或 Lambda Function URL／PENDING | 候選 API 存取方式 | 安全性、節流及成本；不採完全無保護的公開 Function URL |
| HTML／CSS／JavaScript／PROPOSED | 最小問答展示，支援預設問題、輸入、答案與引用來源 | GitHub Pages 或 AWS Amplify 部署選型；不建立完整會員、歷史、上傳或管理後台 |
| DynamoDB 原子計數器或其他低成本方案／PENDING | 候選後端配額儲存 | 原子性、費用與整合 |
| AWS Budgets／PROPOSED | 預算警報 | 成本監控與提醒條件 |
| Git／GitHub、VS Code／Codex、Excel／CSV／Python | 版本管理、開發與研究紀錄 | 本機 Git 已初始化；其餘使用方式待確認 |

Vision 優先評估 DOCUMENT_TEXT_DETECTION，TEXT_DETECTION 為其他候選。JPG 與掃描 PDF 不假設採相同 API 呼叫；PDF 直接處理或轉換成頁面影像須在 V0.2 確認。

### 展示存取與成本控制

規劃免註冊展示，不要求完整會員或登入系統，可評估限時 Demo 體驗碼。AWS 憑證不得暴露於前端，也不允許前端取得可任意呼叫 Bedrock 的權限；後端必須先驗證請求及配額，再呼叫付費模型。預先記錄的測試案例可作為非即時展示備援。

候選機制包括單次輸入與體驗提問數限制、全站每日配額、輸出 Token 限制、API Rate Limiting、Lambda Reserved Concurrency、後端原子配額計數、緊急停用及 AWS Budgets 預算警報。

| 控制項目 | 初步候選值 |
|---|---|
| 單次提問長度 | 300 字 |
| 單次體驗提問數 | 5 次 |
| 全站每日查詢上限 | 30 次 |
| 模型輸出 Token | 500 |
| 每月預算警報 | USD 5 |

數值僅供 V0.2 試算及可行性驗證，非已確認限制。Lambda 併發限制不等於每日用量或費用上限；AWS Budgets 警報不等於硬性費用上限；前端 JavaScript 限制不可取代後端配額。成本估算應涵蓋模型、Embedding、知識庫同步、儲存、API、日誌、OCR 及其他實際使用服務；所有雲端服務尚未建立或部署。

商業背景文件原將 API 與自訂介面列為延後評估；本次更新後，V0.2 僅規劃最小 API 與展示介面，進階整合及完整自訂介面仍列為 V0.3 延後研究。

### 預定技術整合架構（Proposed Technology Architecture）

此圖為 V0.2 預定整合概念，非已部署架構；虛線標示備選、待驗證整合及後續研究。平台無關的流程見 [Knowledge Pipeline](../assets/diagrams/Knowledge-Pipeline.mmd)；[本圖 Mermaid 原始碼](../assets/diagrams/Proposed-Technology-Architecture.mmd)為主要維護來源。

```mermaid
flowchart TD
    subgraph L1["Layer 01｜資料來源 Data Sources"]
        JPG["JPG 圖片公告"]
        PDF["PDF 制度規章"]
        XLSX["XLSX 制度與薪酬表格"]
    end
    subgraph L2["Layer 02｜文件處理 Document Processing"]
        VISION["Google Cloud Vision API<br/>OCR"]
        TESS["Tesseract<br/>Alternative OCR"]
        PDFTEXT["PyMuPDF<br/>文字擷取"]
        SCAN["掃描 PDF OCR 路徑<br/>待驗證"]
        EXCEL["Pandas／openpyxl<br/>表格解析"]
    end
    subgraph L3["Layer 03｜資料治理 Data Governance"]
        PY["Python 清理與標準化"]
        GOV["分類、Metadata、版本與有效期間<br/>原始來源追溯"]
    end
    subgraph L4["Layer 04｜AWS 託管式 RAG AWS Managed RAG"]
        S3["Amazon S3<br/>清洗後文件與 Metadata"]
        KB["Amazon Bedrock Knowledge Bases<br/>匯入、Chunking、索引及 Retrieval"]
        EMB["Bedrock Embedding<br/>候選模型"]
        VEC["Amazon S3 Vectors<br/>向量儲存與檢索"]
        LLM["Bedrock LLM<br/>候選生成模型"]
    end
    subgraph L5["Layer 05｜應用與驗證 Application & Evaluation"]
        USER["使用者查詢 User Query"]
        WEB["最小網頁問答 Minimal Web Chat"]
        API["API Access<br/>Gateway 或 Function URL"]
        LAMBDA["AWS Lambda"]
        QUOTA["後端請求驗證與用量控制<br/>Quota & Request Validation"]
        ANSWER["答案與引用來源<br/>Answer & Source Citations"]
        TEST["A／B Comparison<br/>Evaluation: NOT TESTED"]
        METRICS["答案正確性、版本適用性<br/>來源追溯、證據不足回應"]
    end
    JPG --> VISION
    JPG -. "備選 OCR" .-> TESS
    PDF --> PDFTEXT
    PDF --> SCAN
    SCAN -. "OCR 路徑待驗證" .-> VISION
    SCAN -. "必要轉換後備選" .-> TESS
    XLSX --> EXCEL
    VISION --> PY
    TESS --> PY
    PDFTEXT --> PY
    EXCEL --> PY
    PY --> GOV
    GOV -. "文件與 Metadata 對應待驗證" .-> S3
    S3 -. "匯入與同步待驗證" .-> KB
    KB -. "索引建立與查詢向量化待驗證" .-> EMB
    KB -. "向量索引與檢索待驗證" .-> VEC
    USER --> WEB --> API --> LAMBDA --> QUOTA
    QUOTA -. "驗證後查詢；整合待驗證" .-> KB
    KB -. "生成與引用待驗證" .-> LLM
    KB -. "結果回傳待驗證" .-> LAMBDA
    LAMBDA --> WEB --> ANSWER
    ANSWER -. "後續研究與測試" .-> TEST
    TEST -. "品質驗證" .-> METRICS
    classDef source fill:#f3f4f6,stroke:#6b7280,color:#111827;
    classDef ocr fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef governance fill:#ccfbf1,stroke:#0f766e,color:#134e4a;
    classDef aws fill:#ffedd5,stroke:#c2410c,color:#7c2d12;
    classDef app fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b;
    class JPG,PDF,XLSX,USER,ANSWER,TEST,METRICS source;
    class VISION,TESS,PDFTEXT,SCAN,EXCEL ocr;
    class PY,GOV governance;
    class S3,KB,EMB,VEC,LLM,LAMBDA aws;
    class WEB,API,QUOTA app;
```

### 技術參考與資料安全

以下僅為候選技術研究參考，未宣稱完成逐項閱讀、連結可用性或服務相容性驗證：[Google Cloud Vision OCR](https://cloud.google.com/vision/docs/ocr)、[Python](https://www.python.org/)、[Amazon S3](https://aws.amazon.com/s3/)、[Amazon Bedrock](https://aws.amazon.com/bedrock/)、[Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)、[Amazon S3 Vectors](https://aws.amazon.com/s3/features/vectors/)、[AWS Lambda](https://aws.amazon.com/lambda/)、[AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)、[Tesseract](https://github.com/tesseract-ocr/tesseract)。

未來 Google Cloud 與 AWS 憑證不得寫入 Repository；API Request／Response 紀錄須移除憑證及敏感資訊。實際企業資料傳送至外部雲端服務前須另行評估資料安全與合規要求；本研究未完成正式企業環境安全評估。實驗資料自行建立並模擬，不使用原企業機密或真實員工個資，也不提供實際人資制度或法律建議。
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
- DEFERRED：V0.3 的 Bedrock 進階應用、進階 API、完整自訂介面、會員與權限及自動化，均屬選做且未承諾實作。

目前沒有實驗數據、準確率或企業導入改善成果，也未宣稱完成正式訪談、調查或需求確認。
