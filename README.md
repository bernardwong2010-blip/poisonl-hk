# POISON L.HK STUDIO

香港獨立網站設計工作室官方靜態網站。

## 專案結構

- `index.html` — 極簡黑白＋暖石灰品牌主頁（支援繁／EN 切換、雙模 Demo 預覽與 `?fx=` 特效查詢預填）
- `effects.html` — 109 個純前端事件驅動互動特效庫（C01–C09 旗艦區 + `#01`–`#100` 模組庫，支援 4 套主題與即時搜尋）
- `demos/roast-cafe.html` — 餐飲示範站（ROAST.）
- `demos/lumiderm-clinic.html` — 美容示範站（LumiDerm）
- `demos/kowloon-club.html` — 潮牌示範站（KOWLOON CLUB®）
- `demos/creator-studio.html` — 創作者媒體包示範站（Creator Studio）
- `og-preview.png` — 1200×630 Open Graph 社群預覽圖
- `favicon.svg` — 極簡單色品牌標記
- `robots.txt` / `sitemap.xml` — 基礎 SEO 索引檔案

## 快速部署至 Netlify Drop（不含個人 GitHub 帳號名）

1. 前往 [Netlify Drop](https://app.netlify.com/drop)。
2. 將本專案資料夾（或隨附的 `poisonl-hk-netlify-drop.zip`）拖曳上傳。
3. 於 Netlify Site Settings → Domain management 更改免費子域名（例如 `poisonl-hk.netlify.app`）。
4. 將 `index.html`、`effects.html`、`robots.txt`、`sitemap.xml` 內的舊網域前綴替換為你的最終 `https://<your-domain>`，使 WhatsApp 與 Instagram 的連結預覽圖（`og:image` / `twitter:image`）指向正式網址。

## 日後綁定自訂域名（例如 `poisonl.hk`）

1. 於香港域名註冊商（HKDNR / Cloudflare / Porkbun / Namecheap）註冊域名（如 `poisonl.hk`）。
2. 於本專案根目錄新增檔案 `CNAME`，內容只寫一行：
   ```text
   poisonl.hk
   ```
3. 於域名 DNS 新增以下 4 筆 GitHub Pages `A` 紀錄（Apex `@`）及 1 筆 `www` `CNAME` 紀錄：
   - `A` `@` → `185.199.108.153`
   - `A` `@` → `185.199.109.153`
   - `A` `@` → `185.199.110.153`
   - `A` `@` → `185.199.111.153`
   - `CNAME` `www` → `bernardwong2010-blip.github.io`
4. 於 GitHub Repository Settings → Pages 填入自訂域名並勾選 **Enforce HTTPS**。
5. 將 `index.html`、`effects.html`、`robots.txt`、`sitemap.xml` 內的網址更新為 `https://poisonl.hk`。
