# 實作路線圖與階段性交付規劃（Implementation Roadmap）

## 開發策略

採用作品集發布優先模式（Portfolio First Mode）：先完成商業問題分析、資料治理規劃與概念設計，以 V0.1 Portfolio Preview 作為第一階段公開交付；再以小規模功能概念驗證（Functional Proof of Concept，PoC）研究可行性，依結果與資源評估進階整合。可行性未確認前，不承諾完整系統開發。

本專案為自主系統分析與 AI 技術整合研究，非原企業正式委託或已完成導入的專案。商業問題源自實際工作經驗與觀察；研究情境重新建構，實驗文件與資料均自行建立並模擬，不使用原企業機密或真實員工個資。

## 版本規劃

| 版本 | 目標與範圍 | 狀態 |
|---|---|---|
| V0.1 Portfolio Preview | 公開可閱讀的分析及研究規劃：背景、需求、治理、概念圖、路線圖，以及 GitHub 發布與驗收；不含可操作 RAG 系統 | PUBLISHED |
| V0.2 Functional PoC | 建立小規模模擬知識庫，驗證解析、OCR、清理治理、最小 RAG 及資料治理前後的檢索品質 | PLANNED |
| V0.3 Extended Integration | 依 V0.2 結果、成本與需求評估進階整合；不承諾實作 | DEFERRED |

V0.2 規劃四項主題：一般請假、颱風假、生理假、薪酬標準；8–12 份 JPG、PDF、XLSX 模擬原始文件與 12–16 項檢索測試案例。資料與案例均尚未建立。

## V0.1 交付項目

| 交付項目 | 對應產出 | 目前狀態 |
|---|---|---|
| 專案定位與範圍 | 專案名稱、研究目標、版本邊界 | COMPLETED |
| Repository 初始化 | 本機 Git Repository | COMPLETED |
| 專案首頁 | README.md 初稿 | COMPLETED |
| 商業背景與高階需求 | 01-Business-Context.md 初稿 | COMPLETED |
| 解決方案設計 | 02-Solution-Design.md 初稿 | COMPLETED |
| 概念流程圖 | Knowledge-Pipeline.mmd 原始碼及靜態結構檢查 | COMPLETED |
| 預定技術整合架構 | Proposed-Technology-Architecture.mmd | COMPLETED |
| 實作路線圖 | 03-Implementation-Roadmap.md 初稿 | COMPLETED |
| GitHub 公開發布 | Public Repository | COMPLETED |
| 公開內容、連結與圖表渲染驗收 | 使用者人工 GitHub 線上驗收 | COMPLETED |

V0.1 Repository 已公開發布並通過使用者人工線上驗收（CLOSED WITH NOTES）；此成果不等於整體 PORT-02 求職作品交付結案。V0.2 技術可行性及四項檢索品質驗證仍為 NOT TESTED；AWS 與 Google Cloud 資源尚未建立，RAG 系統尚未實作或部署。

## V0.2 實作里程碑

| ID | 里程碑 | 預期交付 | 狀態 |
|---|---|---|---|
| POC-01 | 模擬資料建立 | 8–12 份自行建立的模擬文件 | PLANNED |
| POC-02 | 原始資料盤點 | 文件清冊、資料品質問題紀錄 | PLANNED |
| POC-03 | 文件解析與清理 | 驗證 Google Cloud Vision API OCR、Python、PyMuPDF、Pandas／openpyxl；保留 OCR 回應與校正紀錄，Tesseract 為備選 | PLANNED |
| POC-04 | 文件治理 | Metadata、版本、有效期間、來源追溯；JSON／CSV 候選中間格式，清洗後文件與 Metadata 的 S3／Knowledge Bases 匯入對應待驗證 | PLANNED |
| POC-05 | 技術可行性驗證 | Vision API、S3、Bedrock Knowledge Bases、S3 Vectors、模型、IAM 最小權限、Metadata Filtering、引用、Lambda／API、後端配額、前端部署與展示限制、區域及成本 | PLANNED |
| POC-06 | RAG 最小實作 | S3、Knowledge Bases、S3 Vectors、Lambda 最小 API、後端請求與用量驗證、HTML／CSS／JavaScript 展示介面及答案引用 | PLANNED |
| POC-07 | 對照實驗 | 12–16 項檢索案例及原始資料／治理後資料 A／B 紀錄 | PLANNED |
| POC-08 | 結果分析 | 治理前後差異、失敗案例、限制及改善方向 | PLANNED |

上述為主要交付順序；格式支援、OCR 能力及匯入限制可於前期確認，不必等全部資料清理完成。POC-05 是正式可行性及候選方案評估。AWS Managed RAG 與 Serverless 方向已確認，但服務、模型、Region、API Gateway 或 Function URL、展示部署、整合與成本均待驗證，所有雲端服務尚未建立或部署。

A 組使用原始資料與基本匯入或預設處理；B 組使用治理後資料。盡量維持相同模型、Embedding、Chunking、檢索設定與問題；格式、匯入或技術限制使條件不一致時記錄差異與限制。若 A 組無法直接匯入或檢索，須記錄實際限制，不得未記錄便清理原始資料。實驗尚未執行（NOT TESTED）。

## V0.3 延伸研究

下列方向均為 DEFERRED，非 V0.2 必要項目，也不構成實作承諾：Amazon Bedrock 進階應用、Amazon Textract 候選研究、進階 API 與應用整合、完整自訂對話介面、會員與角色權限管理、自動化文件處理、自動化知識庫更新，以及進階監控與治理。

是否實作取決於 V0.2 驗證結果、技術可行性、成本與維護需求、實際應用價值及可投入資源。
## 風險與相依條件

以下為規劃中的風險及因應方向，不代表風險已發生或已處理。

| ID | 風險項目 | 潛在影響 | 預定因應方向 |
|---|---|---|---|
| RISK-01 | 文件格式支援限制 | 原始資料可能無法直接匯入 | 前期驗證格式及轉換方式 |
| RISK-02 | OCR 辨識品質 | 文字錯誤影響檢索與答案 | 抽樣檢查並記錄問題 |
| RISK-03 | 文件版本衝突 | 引用過期或不適用制度 | 管理版本、有效期間與待確認狀態 |
| RISK-04 | Metadata、引用與雲端整合限制 | 難以控制適用範圍或追溯來源 | 驗證 Knowledge Bases、S3 Vectors、Region 與整合能力 |
| RISK-05 | 雲端模型及展示成本 | PoC 成本超出預期 | 試算全服務成本，評估後端配額與預算警報 |
| RISK-06 | 對照實驗條件不一致 | 難以判斷治理影響 | 控制變因並記錄差異 |
| RISK-07 | 模擬資料代表性不足 | 結果不能直接推廣至真實企業 | 說明樣本規模及研究限制 |

## 驗收條件與目前狀態

### V0.1

1. 專案名稱及定位一致。
2. 商業問題與應用情境清楚。
3. 研究範圍及排除事項明確。
4. 資料治理及 RAG 概念流程可閱讀。
5. Implementation Roadmap 完整。
6. 規劃、實作及驗證狀態明確區分。
7. 不包含原企業機密或真實員工個資。
8. GitHub 公開發布、文件連結及圖表渲染通過驗收。
9. SA／PM 履歷專案文字及作品連結完成準備。

第 8 項為 Repository 公開發布驗收，已完成使用者人工線上驗收；第 9 項為整體求職作品交付驗收，SA／PM 履歷文字及作品連結準備維持 PENDING。Repository 公開發布不等於整體 PORT-02 求職交付任務結案。

### V0.2

完成規劃範圍內的模擬資料、文件盤點與解析及必要 OCR、資料清理與標準化、可追溯治理資訊、最小可行 RAG 流程及 A／B 對照實驗；記錄答案正確性（Answer Accuracy）、版本與有效期間適用性（Version Validity）、來源可追溯性（Source Traceability）、證據不足時的回應（Insufficient Evidence）四項結果，並說明技術限制、失敗案例及改善方向。所有實作與驗證目前尚未執行（NOT TESTED），不設定未確認的數值門檻。

### V0.3

驗收條件尚未定義，待 V0.2 完成後評估（DEFERRED）。
