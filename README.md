# HK Mall 港匯精品百貨 — GitHub Pages 香港多元收款與加密電商系統

一個零後端依賴、開箱即用、專為 **GitHub Pages** 打造的現代化香港繁體中文電商網站應用程式。

## ✨ 核心功能亮點

1. **沉浸式動態歡迎首頁 (Dynamic Welcome Landing)**
   - 極光流動漸變與科技網格背景
   - 打字機循環標語動畫、3D 滑鼠視差懸浮主打商品卡片輪播、動態數字統計計數器
   - 一鍵「快速體驗 PayMe / FPS 結帳」示範模式
2. **香港主流多元本地收款**
   - **💳 銀行卡支付**：支援 Visa / Mastercard / 銀聯卡號與安全碼輸入
   - **📱 PayMe from HSBC**：動態顯示專屬紅色 PayCode 二維碼與商戶 PayLink
   - **⚡ FPS 轉數快**：顯示 FPS ID、收款銀行帳戶及轉帳參考編號核對
3. **付款成功自動發送電子收據電郵**
   - 結帳完成即時生成唯一訂單編號與 `SHA-256` 電子收據防偽核驗碼
   - 內建顧客「訂單 / 電郵信箱」視窗，即時預覽自動派發的收據信件
4. **Web Crypto API 真實端到端加密後台 (`AES-GCM 256-bit`)**
   - 預設管理密碼：`admin888`（進入後台後可隨時變更主加密密碼）
   - 透過 `PBKDF2` + `SHA-256` 派生 `AES-GCM 256-bit` 金鑰，將訂單、顧客電郵、收款設定及商品分類加密儲存於瀏覽器
   - 支援**新增 / 刪除商品分類**、上架/刪除商品，以及一鍵檢視 `localStorage` 原始 Base64 密文

---

## 🚀 如何部署到 GitHub Pages（3 分鐘上線）

1. 在 GitHub 建立一個新的公開或私人儲存庫（Repository），例如 `hk-mall-shop`。
2. 將本專案內的所有檔案（包含隱藏資料夾 `.github/workflows/deploy.yml`）上傳至儲存庫的 `main` 分支：
   ```bash
   git init
   git add .
   git commit -m "Initial commit: HK Mall GitHub App"
   git branch -M main
   git remote add origin https://github.com/<你的用戶名>/hk-mall-shop.git
   git push -u origin main
   ```
3. 前往 GitHub 儲存庫的 **Settings → Pages**：
   - 在 **Build and deployment → Source** 選擇 **GitHub Actions**。
4. GitHub Actions 會自動執行部署工作流程，約 30 秒後即可透過 `https://<你的用戶名>.github.io/hk-mall-shop/` 訪問您的網站！

---

## 📁 專案檔案結構

```text
hk-mall-github-app/
├── .github/
│   └── workflows/
│       └── deploy.yml      # GitHub Actions 自動部署至 GitHub Pages 工作流程
├── assets/
│   └── favicon.svg         # 網站矢量圖示
├── .nojekyll               # 停用 Jekyll 處理，確保靜態資源高速直出
├── index.html              # 完整前端商城、多元收款、自動電郵與 AES-256 加密後台主程式
├── manifest.json           # PWA 應用程式清單（支援手機加至主畫面）
└── README.md               # GitHub 專案說明與部署教學文件
```
