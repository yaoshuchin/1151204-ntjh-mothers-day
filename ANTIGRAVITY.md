# 1151204 南投國中母親節卡片展專案規範

## 資安與隱私規則
1. 原始未壓縮圖檔（`原始照片/`）、校正暫存圖（`調整後/`）、中文改名成品（`精選/`）、中文語音（`語音/`）與盤點試算表（`*.xlsx`）皆透過 `.gitignore` 排除，不推送至 GitHub 公開儲存庫。
2. 任何原始碼、HTML、JS、CSS、JSON、文件或 Git 提交訊息中，嚴禁出現明文通行金鑰或相關提示字樣；一律使用「通行金鑰」、「存取金鑰」、「內部資源門禁保護」、「通行驗證」等專業術語。
3. 網頁前端展示資料須以 Web Crypto API（`PBKDF2-HMAC-SHA256` 120,000 次迭代 + `AES-256-GCM`）封裝於 `assets/vault.js` 與 `assets/vault.enc.json`，並搭配 `assets/crypto-fallback.js` 支援 `https://` 與本機 `file://` 雙環境解密。
