# LINE AI 自動化退貨客服系統（n8n + Gemini + Google Sheets）

這是一個**完全免費、可本地運行**的 AI 自動化退貨客服系統。結合 **LINE Messaging API**、**n8n 自動化工作流**、**Google Gemini 多模態模型** 與 **Google Sheets 後台帳本**，實現從「買家描述瑕疵並拍照」到「AI 自動審核退貨條款並即時返還逆向物流碼（含 QR Code）」的一條龍流程。

---

## 🏆 獲獎紀錄

<!-- 請將獎狀圖片放入 assets/certificate.png（若檔名不同，請同步修改下方 src 路徑） -->
<img src="assets/certificate.png" width="600" alt="比賽獎狀" />

---

## ⚙️ 系統運作流程

```mermaid
flowchart LR
    User["買家手機 (LINE)"] -- "1. 輸入訂單號 / 瑕疵 / 照片" --> LINE["LINE Official Account"]
    LINE -- "2. Webhook (Cloudflare Tunnel)" --> n8n["n8n 自動化工作流"]
    n8n <-- "3. 查詢訂單 / 記錄對話與退貨" --> Sheets["Google Sheets 後台帳本"]
    n8n <-- "4. 文字抽取 + 照片瑕疵審核" --> Gemini["Google Gemini AI"]
    n8n -- "5. 返還逆向物流碼 + QR Code" --> LINE
```

1. **STEP 01 用戶請求輸入**：買家透過 LINE 引導式對話輸入訂單編號、瑕疵描述並上傳照片。
2. **STEP 02 事件即時觸發**：LINE Webhook 透過 Cloudflare Tunnel 即時推播至本地 n8n 工作流。
3. **STEP 03 AI 規則決策**：查詢 Google Sheets `Orders` 確認訂單資訊，並將「訂單資料 + 買家描述 + 瑕疵照片 + 寬鬆退貨條款」交由 Gemini 多模態模型判定（`核准` / `拒絕` / `轉人工`）。
4. **STEP 04 代碼即時返還**：核准後自動產生模擬逆向物流碼（`RET-YYYYMMDD-XXXX`）與可掃描 QR Code 回傳至 LINE，並寫入 `Returns` 分頁存檔。

---

## 📖 安裝與使用教學

若要自行架設或重現本系統，請參考完整步驟教學：
👉 **[詳細安裝與操作教學（docs/SETUP.md）](docs/SETUP.md)**
