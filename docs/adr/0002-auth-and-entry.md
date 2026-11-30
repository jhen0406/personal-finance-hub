# ADR 0002：登入方式與產品入口

- 狀態：已採用
- 日期：2026-11-30
- 取代：ADR 0001 的限制 C1 與「LINE」一列

## 背景

ADR 0001 假設所有介面都放在 LINE MINI App 裡，登入用 LIFF 取得的 ID token。實際討論後發現三個問題：

1. **入口太深**：每次記帳都要「打開 LINE → 進聊天室 → 點圖文選單」。記帳是每天的動作，多一步就少一分使用意願。
2. **LINE 變成必要條件**：使用 LINE 登入主要是為了繳費提醒，但不是每個使用者都需要提醒，也不是每個人都想用 LINE 帳號。
3. **把「你是誰」和「怎麼通知你」綁在一起**：登入身分和通知管道是兩件事，綁在一起會讓之後新增登入方式或通知管道都要改動核心資料。

## 決定

| 項目     | 決定                                                                                         |
| -------- | -------------------------------------------------------------------------------------------- |
| 產品入口 | **PWA**：同一個 Next.js 網站，可加到主畫面直接開啟；LINE 圖文選單也連到同一批網址            |
| 登入     | **只用第三方 OAuth，不保存密碼**。v0.1 只接 **LINE Login**，之後再加 Google                  |
| 實作方式 | v0.1 **自己實作** OAuth 2.0 authorization code flow（含 `state`、`nonce`），不使用認證套件   |
| Session  | 存在資料庫（`sessions` 表），cookie 只放隨機 token，資料庫只存雜湊值                         |
| 資料模型 | 身分（`auth_identities`）與 LINE 提醒連結（`line_links`）分開，`users` 不存任何登入來源的 ID |
| LINE     | 新增 **LINE Login channel**，與 Messaging API channel 在同一個 Provider                      |

## 理由與被否決的方案

- **PWA 而非原生 App**：原生 App 多出的成本主要在推播和上架。推播已經由 LINE 官方帳號免費處理，PWA 可以用同一套程式碼解決入口太深的問題，部署後就生效，不必送審。
- **PWA 而非只用 MINI App**：MINI App 的主畫面捷徑只有通過認證的 MINI App 才能在正式環境使用；未認證的只能在開發用的內部 channel 測試。
- **不自己保管密碼**：密碼登入要處理雜湊、Email 驗證、忘記密碼、暴力破解防護、撞庫與帳號列舉。這是記帳 App，資料外洩的代價高，交給 LINE、Google 處理身分驗證比較安全。
- **自己實作而非使用認證套件（例如 Better Auth）**：這個專案也是學習專案（見 `docs/module/`）。只接一個登入來源時，自己實作的程式量不大，而且能完整理解 OAuth、ID token 驗證與 session 的運作。等加入第二個登入來源時再評估是否改用套件（SPEC Q6）。
- **資料庫 session 而非簽章 cookie（JWT）**：可以隨時讓 session 失效（登出、疑似被盜用），也不需要自己寫簽章邏輯。代價是每個請求多一次資料庫查詢，對目前的流量可以忽略。

## 後果

- 需要在 finance Provider 下新增 LINE Login channel，並設定 callback URL。已建立的 LINE MINI App channel 在 v0.1 不使用。
- `users.line_user_id` 要移除，改成 `auth_identities` 與 `line_links`。目前沒有正式資料，用一個新的 migration 處理。
- 從 LINE 圖文選單開啟時是在 LINE 內建瀏覽器，它和手機瀏覽器的 cookie 不共用，所以兩邊各需要登入一次。
- 登入流程需要 LINE 允許的 callback URL。Vercel 預覽網址每次都不同，而且有登入保護，所以登入流程只能在本機（若 LINE 接受 localhost callback）和正式網址上實測。
