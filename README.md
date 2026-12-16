# next-gen-democracy-static-site
A simple static website

「民主改革」網站的靜態版本，內容搬自原 Weebly 網站 <https://nextgendemo.weebly.com/>（Weebly 台灣區停止服務前備份）。
純 HTML / CSS / JS，無任何建置步驟，可直接用 GitHub Pages 或任何靜態主機發佈。

## 頁面對照

| 檔案 | 頁面 | 原 Weebly 網址 | 導覽列 |
| --- | --- | --- | --- |
| `index.html` | 主頁 | `/` | ✔ |
| `concept.html` | 概念 | `/2701024565.html` | ✔ |
| `action.html` | 推動 | `/2551221205.html` | ✔ |
| `faq.html` | 常見問題 | （新增，原站沒有） | ✔ |
| `join-us.html` | 加入我們 | `/join-us.html` | 原站未放進導覽列 |
| `about.html` | 關於 | `/3836426044.html` | 原站未放進導覽列（內容仍是 Weebly 預設文字） |

## 目錄結構

```
assets/css/style.css   版面樣式（重寫，仿原 Birdseye 版型）
assets/js/main.js      捲動時標題列變白、手機版選單
assets/images/         網站圖片（人民即皇帝漫畫、LINE 圖示、分享圖、網站圖示）
sitemap.xml            網站地圖（見下方 SEO）
favicon.ico            網站圖示
```

## 本機預覽

直接用瀏覽器開啟 `index.html`，或：

```
python -m http.server 8000
```

## 與原站的差異

- **橫幅背景照片未搬移**：原站各頁橫幅（及主頁「加入助我們」區塊）使用的是 Weebly 內建圖庫照片，授權僅限 Weebly 網站使用，因此改用深色漸層。
  要換成自己的照片，把圖片放到 `assets/images/`，在該頁的 `<section class="hero">` 加上
  `style="background-image:url(assets/images/xxx.jpg)"` 即可。原站使用的照片：
  主頁 Bridge、概念 Beach-Biking、推動 Graph、加入我們 Beach-Swing、關於 Biking、主頁加入區塊 Chairs。
- 原站的 Birdseye 字型為商業授權字型，改用 Montserrat（Google Fonts）＋系統中文字型。
- 已移除 Weebly 的追蹤程式、會員系統與「Powered by Weebly」頁尾。
- 聯絡信箱原本經 Cloudflare 加密顯示，現改為一般 `mailto:` 連結。
- 「加入我們」頁的按鈕（法律群組、投票系統、文宣製作）與 LINE 圖示在原站就沒有連結，保持原樣。

## SEO

正式網址：<https://kailuen.github.io/next-gen-democracy-static-site/>

### 新增的檔案

| 檔案 | 用途 |
| --- | --- |
| `sitemap.xml` | 網站地圖，列出要被收錄的頁面（`about.html` 目前為 noindex，暫不列入） |
| `assets/images/og.jpg` | 社群分享圖（1200×630），供 `og:image`／`twitter:image` 使用 |
| `assets/images/favicon.png` | 網站圖示（192×192），同時作為首頁 JSON-LD 的 Organization logo |
| `assets/images/apple-touch-icon.png` | iOS 加到主畫面時的圖示（180×180） |
| `favicon.ico` | 傳統 favicon（16／32／48） |

分享圖與圖示以 Python（Pillow）產生，字型為微軟正黑體，背景沿用 hero 的深色漸層（`#3b4d5e` → `#1b2530`）。

### 頁面上的設定

- 每頁 `<head>` 都有各自的 description、canonical、Open Graph、Twitter Card 與網站圖示；canonical／`og:url` 一律用完整網址，首頁用結尾是 `/` 的網址。
- `index.html` 另有 JSON-LD 結構化資料（`WebSite`＋`Organization`）。
- `faq.html` 有 `FAQPage` 結構化資料，修改問答時 JSON-LD 裡的文字要跟頁面上的一致。每題的 `<details>` 有 id，可用 `faq.html#learning` 這種網址直接連到該題（會自動展開）。
- 每頁頁尾有主頁、概念、推動、常見問題的連結。「加入我們」「關於」內容失效，暫不放進頁尾，目前沒有任何頁面連到這兩頁。
- 網站在子路徑 `/next-gen-democracy-static-site/` 下，搜尋引擎只讀網域根目錄的 `robots.txt`，所以本 repo **不放** `robots.txt`，sitemap 要自己到 Search Console 提交。同理，瀏覽器只會自動找網域根目錄的 `/favicon.ico`，因此頁面用 `<link rel="icon">` 指定圖示。
- 修改頁面內容時，記得一併更新該頁的 `description`／`og:description`／`twitter:description`（三者要一致），以及 `sitemap.xml` 的 `lastmod`。
- 新增頁面時：複製既有頁面的 `<head>` 改 title、description、canonical、`og:url`，再加進 `sitemap.xml` 與每頁頁尾。

### 待辦

- [ ] 到 [Google Search Console](https://search.google.com/search-console) 驗證網站：新增「網址前置字元」資源 `https://kailuen.github.io/next-gen-democracy-static-site/`（github.io 無法用網域驗證，可用 HTML 檔案或 HTML 標記驗證），驗證後提交 `sitemap.xml`。
- [ ] 補寫 `about.html` 內容；補完後移除 `<meta name="robots" content="noindex, follow">`，並把 about.html 加回 `sitemap.xml` 與每頁頁尾。
- [ ] 修好 `join-us.html` 失效的內容（群組按鈕、LINE 連結）後，把它加回每頁頁尾。
- [ ] 設定 GitHub repo 的 About 欄位：Description、Website（填正式網址）、Topics。
