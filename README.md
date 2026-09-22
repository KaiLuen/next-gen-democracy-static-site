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
| `join-us.html` | 加入我們 | `/join-us.html` | 原站未放進導覽列 |
| `about.html` | 關於 | `/3836426044.html` | 原站未放進導覽列（內容仍是 Weebly 預設文字） |

## 目錄結構

```
assets/css/style.css   版面樣式（重寫，仿原 Birdseye 版型）
assets/js/main.js      捲動時標題列變白、手機版選單
assets/images/         網站圖片（人民即皇帝漫畫、LINE 圖示）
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
