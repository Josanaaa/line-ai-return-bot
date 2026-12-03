# LINE AI 自動化退貨客服系統（n8n + Gemini + Google Sheets）

這是一個**完全免費、可本地運行**的 AI 自動化退貨客服系統。結合 **LINE Messaging API**、**n8n 自動化工作流**、**Google Gemini 多模態模型** 與 **Google Sheets 後台帳本**，實現從「買家描述瑕疵並拍照」到「AI 自動審核退貨條款並即時返還逆向物流碼（含 QR Code）」的一條龍流程。

---

## 系統運作流程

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

## 第一部分：前置軟體與免費帳號準備

在開始安裝工作流前，請先在電腦與瀏覽器準備好以下 **免費工具與帳號**：

### 1. 電腦軟體安裝
* **Docker Desktop**（用來一鍵啟動 n8n）
  * 下載網址：https://www.docker.com/products/docker-desktop/
  * Windows 安裝時建議選擇 **WSL 2**；安裝後打開確認左下角顯示綠燈 `Engine running`。
* **Cloudflare Tunnel (`cloudflared`)**（免註冊帳號即可建立公開 HTTPS 通道給 LINE 呼叫）
  * 下載網址：https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
  * 安裝後可在 PowerShell 輸入 `cloudflared --version` 確認安裝成功。

### 2. LINE 機器人帳號（Messaging API）
1. 前往 [LINE Developers Console](https://developers.line.biz/) 登入並建立一個 **Provider**。
2. 點擊 **Create a LINE Official Account** 建立一個免費的官方帳號（建議避免使用真實品牌商標作為名稱）。
3. 進入 LINE Official Account Manager 後台的「設定」：
   * **Messaging API** → 點擊「啟用 Messaging API」並綁定剛剛建立的 Provider。
   * **回應設定** → 將「自動回應訊息」設為**停用**，將「Webhook」設為**啟用**。
4. 回到 LINE Developers Console 的 `Messaging API` 分頁：
   * 在最下方點擊 `Issue` 取得並保存 **Channel Access Token**（長串英數字）。
   * 掃描頁面上的 **QR Code** 將機器人加為好友以便測試。

### 3. Google Gemini API Key（免費版）
1. 前往 [Google AI Studio](https://aistudio.google.com/) 使用 Google 帳號登入。
2. 點選 **Get API key** → **Create API key**，複製並保存你的 **Gemini API Key**。

### 4. Google Sheets 後台帳本與 OAuth 授權
1. 在你的 Google 雲端硬碟新增一個 Google 試算表，命名為 `AI退貨客服後台`，並在底下建立 **3 個分頁**：
   * **`Orders`**（假訂單資料做為測試用）：
     | order_id | product_name | category | purchase_date | price | status |
     | :--- | :--- | :--- | :--- | :--- | :--- |
     | ORD-001 | 不鏽鋼保溫瓶 | 一般商品 | 2026-11-30 | 890 | 已完成 |
     | ORD-002 | 藍牙降噪耳機 | 3C電子 | 2026-06-01 | 2990 | 已完成 |
     | ORD-003 | 客製化刻字皮夾 | 客製化商品 | 2026-12-01 | 1500 | 已完成 |
     | ORD-004 | 運動機能外套 | 一般商品 | 2026-11-20 | 1800 | 已完成 |
   * **`Returns`**（退貨紀錄表，先填入第一列標題即可）：
     `return_id` | `order_id` | `line_user_id` | `defect_description` | `ai_decision` | `ai_reason` | `created_at`
   * **`Sessions`**（對話狀態暫存表，先填入第一列標題即可）：
     `line_user_id` | `step` | `order_id` | `defect_description` | `updated_at`

2. 前往 [Google Cloud Console](https://console.cloud.google.com/) 建立新專案，並準備 OAuth2 授權給 n8n 讀寫試算表：
   * 搜尋並啟用 **Google Sheets API** 與 **Google Drive API**。
   * 設定 OAuth 同意畫面（類型選「外部」），並在**測試使用者（Test users）**加入你自己的 Gmail。
   * 建立 **OAuth 用戶端 ID**（類型選「網頁應用程式」），在「已授權的重新導向 URI」填入：
     ```text
     http://localhost:5678/rest/oauth2-credential/callback
     ```
   * 記下產生的 **Client ID** 與 **Client Secret**。

---

## 第二部分：分步驟啟動、匯入 Workflow 與修改設定

### 步驟 1：啟動 n8n 與秘密通道
1. 下載或 Clone 本專案後，在專案根目錄打開 PowerShell 執行：
   ```powershell
   docker compose up -d
   ```
2. 打開瀏覽器前往 `http://localhost:5678`，建立本地 n8n 帳號並登入。
3. 在 PowerShell 啟動 Cloudflare Tunnel（**測試期間請勿關閉此視窗**）：
   ```powershell
   cloudflared tunnel --url http://localhost:5678
   ```
4. 複製終端機顯示的 `https://xxxx.trycloudflare.com` 公開網址。

### 步驟 2：在 n8n 綁定 Google Sheets 帳號
1. 在 n8n 左上角點 **`+` → `Credential`** → 搜尋 **`Google Sheets OAuth2 API`**。
2. 貼入剛剛在 Google Cloud 取得的 **Client ID** 與 **Client Secret**。
3. 點擊 **`Sign in with Google`** 登入同一組 Gmail 帳號（若跳出「應用程式未經驗證」，點左下角「進階 → 前往 ...（不安全）」並允許權限），儲存後即可。

### 步驟 3：匯入 Workflow 檔案
1. 在 n8n 點選 **`Overview` → `Create Workflow`**。
2. 點擊右上角 **`...` → `Import from File...`**。
3. 選擇本專案中的 **`workflows/line-return-bot.json`** 匯入畫布。

### 步驟 4：匯入後必須修改的設定（⚠️ 必看）
匯入後，請務必修改以下 **兩處** 才能正常運行：

1. **修改 `Config` 節點（填入你的金鑰）**
   * 在畫布左半邊找到 **`Config`**（Code 節點），點兩下打開它。
   * 將前兩行雙引號內的佔位文字，替換為你自己的真實金鑰：
     ```javascript
     const LINE_CHANNEL_ACCESS_TOKEN = "貼上你的 LINE Channel Access Token";
     const GEMINI_API_KEY = "貼上你的 Gemini API Key";
     ```
2. **修改 6 個 Google Sheets 節點（綁定你的試算表）**
   * 畫布上共有 **6 個**綠色的 Google Sheets 節點：
     1. `Get User Session`
     2. `Save Session`
     3. `Lookup Order`
     4. `Clear Session (Not Found)`
     5. `Log to Returns Sheet`
     6. `Reset User Session`
   * 依序點開這 6 個節點，各自設定：
     * **Credential to connect with**：選擇步驟 2 建好的 Google Sheets 帳號
     * **Document**：選擇你的試算表 **`AI退貨客服後台`**
   * *(注意：各節點內的 `Sheet` 分頁名稱與欄位對應均已預設完成，**請勿隨意按下重新整理或更改欄位設定**。)*

### 步驟 5：上線並綁定 LINE Webhook 測試
1. 全部設定完成後，點擊 n8n 右上角的 **`Publish`** 讓工作流正式上線。
2. 回到 **LINE Developers Console** → `Messaging API` 分頁 → 將 **Webhook URL** 設為：
   ```text
   https://你的trycloudflare網址.trycloudflare.com/webhook/line-return
   ```
3. 點擊 **`Verify`** 確認出現 `Success`，並確保 **`Use webhook`** 開關已開啟。
4. 用手機打開 LINE 對機器人傳送 `ORD-001 保溫瓶蓋子會漏水`，再依提示上傳一張水壺或杯子照片，即可看到 AI 自動審核並回傳退貨碼與 QR Code！

---

## 下次重開機

第一次設定完成後，工作流與 Google 授權都會保存在 Docker Volume (`n8n_data`) 內，下次使用不需重設：
1. 打開 **Docker Desktop**（確認 `n8n-return-bot` 處於運行狀態，或執行 `docker compose up -d`）。
2. 在 PowerShell 執行 `cloudflared tunnel --url http://localhost:5678` 取得新的暫時網址。
3. 到 LINE Developers Console 更新 **Webhook URL** 並按 `Verify` 即可開始 Demo。

---

## 檔案結構與資安提醒

* `README.md`：本專案完整使用說明書
* `docker-compose.yml`：n8n 本地一鍵啟動設定檔
* `workflows/line-return-bot.json`：可匯入的 n8n 自動化工作流範本（不含任何真實金鑰）
* `.env.example`：環境變數參考範本
* `.gitignore`：排除機密檔案與本機暫存，避免將個人帳密誤傳至 GitHub

> ⚠️ **上傳 GitHub 注意事項**：若你從自己的 n8n 介面重新匯出（Download）工作流覆蓋 `workflows/line-return-bot.json`，請務必先將 `Config` 節點內的真實金鑰改回佔位文字後再 Push。
