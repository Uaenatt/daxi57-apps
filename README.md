# Daxi57 Apps Portal (`apps.daxi57.com`)

純靜態入口站，提供 `daxi57.com` 旗下個人工具與 Google OAuth 應用程式共用的公開首頁、隱私權政策與服務條款（繁中 + 英文雙語、零外部依賴、無追蹤 Cookie）。

## Google Auth Platform（品牌 / Branding）填寫對照

| 欄位 | 填入內容 |
| --- | --- |
| 應用程式首頁（Application home page） | `https://apps.daxi57.com/` |
| 應用程式隱私權政策連結（Privacy policy link） | `https://apps.daxi57.com/privacy` |
| 應用程式服務條款連結（Terms of service link） | `https://apps.daxi57.com/terms` |
| 授權網域（Authorized domains） | `daxi57.com` |
| 開發者聯絡資訊（Developer contact） | `thomaslu200304143721@gmail.com` |

## 檔案結構

- `index.html` — 入口首頁（`https://apps.daxi57.com/`）
- `privacy.html` — 隱私權政策（`https://apps.daxi57.com/privacy`）
- `terms.html` — 服務條款（`https://apps.daxi57.com/terms`）
- `styles.css` — 樣式表（支援淺色／深色模式）
- `favicon.svg` — 網站圖示
- `robots.txt` — 允許搜尋與驗證爬蟲存取
- `CNAME` — 自訂網域 `apps.daxi57.com`
- `.nojekyll` — 停用 Jekyll 建置，直接以純靜態檔發佈

## 未來新增單一 App 專用頁

若日後某個獨立專案需要獨立的 OAuth 審查頁，只需新增資料夾（例如 `my-app/index.html` 與 `my-app/privacy.html`），推送到 `main` 後即會自動發佈於 `https://apps.daxi57.com/my-app/`。
