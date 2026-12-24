# Feyker

把模糊工作問題做成**輕便、安全、可自訂、可驗證**的 AI 工具與交付流程。  
Building lightweight, deterministic, and verifiable AI tools & workflow gates — no bloat, no black-box promises.

- 個人作品集與實證案例：[**feyker.dev**](https://feyker.dev)

---

### Lightweight Tools（四把輕量小刀）

每個專案只解決一個明確痛點：零重型框架綁定、單檔設定可自訂、免 API Key 即可在 30 秒內離線試跑與看到紅燈攔截。

| 工具 | 專攻領域 | 核心機制 |
|---|---|---|
| [**ai-code-gate**](https://github.com/Feyker5642/ai-code-gate) | 程式碼安全與品質 | 零 npm 依賴純 JS 引擎（前後端同源），攔截明文金鑰、`expect(true)` 假測試、空 `catch`、`@ts-ignore` 與爆長函式；內附雙擊即開的離線互動工作台 |
| [**safe-build-kit**](https://github.com/Feyker5642/safe-build-kit) | PR 資安邊界與合規交付 | 以凍結契約與 SHA-256 驗證 AI 代理的 Commit 範圍（禁改 `.env`／`production/`、防竄改證據）；附零 JS 離線簽核報告與 `KR-01` 互動驗收讀卡機 |
| [**intake-guard**](https://github.com/Feyker5642/intake-guard) | B2B 散亂詢價防腦補 | 確定性規則層把關（未寫一律 `null`、衝突不代選、隔離提示注入），自動組裝禮貌追問訊息；換單一 JSON Profile 即可切換產業 |
| [**process-scout**](https://github.com/Feyker5642/process-scout) | 免錄螢幕的流程診斷 | 只吃你貼上的逐字稿，不常駐監控桌面；每張自動化評估卡強制命中唯一原文錨句，連人工覆寫欄位都重跑後端防造假驗證 |

---

### 工作原則

- **先有確定性驗收，再談 AI 生成**：AI 負責理解與草稿，邊界、格式、雜湊與權限一律由程式把關。
- **誠實標明邊界**：每個工具都明寫「故意不做什麼」與「未驗證範圍」，不把合成測試當成上線保證。
