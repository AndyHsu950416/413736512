# 遠距教學智慧助理：AI 串接部署

網站已改成支援 OpenAI 模型，但 GitHub Pages 無法安全存放 API Key，故採用 Cloudflare Workers 代理。

## 部署

1. 登入 Cloudflare，安裝 Node.js，在 `ai-worker` 目錄執行 `npx wrangler login`。
2. 執行 `npx wrangler deploy`，記下顯示的 `https://...workers.dev` 網址。
3. 執行 `npx wrangler secret put OPENAI_API_KEY` 並在終端機輸入自己的金鑰。**不要提交金鑰到 GitHub。**
4. 打開 GitHub Pages 網站，切換「遠距中心行政入口」→「AI 模型串接」，貼上 Worker 網址後按「儲存服務網址」及「測試連線」。
5. 模型預設使用 `gpt-6-luna`。可在 `wrangler.toml` 更換。

此網站依然不會真正送出遠距教學申請，亦未接校務系統。請勿在聊天中輸入個資。

**公開服務的資安重點**：網域 CORS 限制不是身份驗證，Worker 中的記憶體限流也不是跨實例穩定的限流。正式開放之前要在 Cloudflare 設定 WAF／Rate Limiting、防濫用、成本警示與使用者身分驗證。OpenAI API 額度與 ChatGPT 訂閱分開。
