# Obsidian CSS Snippets

一組 Obsidian 外觀 CSS 片段：磨砂玻璃卡片、聊天泡泡、復古視窗風、便利貼風，以及搭配 Bases 看板與表格的附加片段。
A set of Obsidian CSS snippets: frosted-glass cards, chat bubbles, retro window chrome, sticky notes, and add-ons for Bases kanban and table views.

![preview](screenshots/icq-ui.png)

## 片段一覽

### 主題

一次只開一個主題。

| 檔案 | 風格 | 模式 |
|---|---|---|
| `saori-ui.css` | 深灰底、淡紫點綴、無邊框磨砂玻璃卡片 | 深色 |
| `icq-ui.css` | ICQ 99/2000 風，Windows 灰、立體斜角、綠色小花 | 淺色、深色 |
| `line-ui.css` | LINE 風，炭黑底、綠色，聊天泡泡 | 深色 |
| `sticky-ui.css` | 便利貼風，奶油色桌面、黃色便利貼、膠帶、螢光筆標題 | 淺色（深色模式下也會顯示成淺色） |
| `sticky-dark-ui.css` | 深色便利貼風，暖炭色桌面配亮色便利貼 | 深色 |

共通的細節：內文滿版、表格橫列換色（表頭粗體置中）、柔和的程式碼紅綠、清單層級用不同圓點。

### 便利貼風的細節

- 標題像被螢光筆畫過下半截。
- 側欄每個筆記前面有一張帶折角的小便利貼，顏色輪流換。
- 引用是貼著膠帶的黃色便利貼；callout 依類型換成不同顏色的便利貼。
- 屬性是白色索引卡，程式碼區塊是方格紙。
- `sticky-dark-ui.css` 的表格用深色卡片配琥珀色表頭，其他紙張元件維持亮色。

### 附加片段（Bases）

附加片段只改 Bases 視圖，可以和主題同時開啟。

| 檔案 | 作用 | 搭配 |
|---|---|---|
| `sticky-kanban.css` | 看板視圖的卡片改成便利貼，加上膠帶和折角，欄標題用手寫字 | `sticky-ui.css` |
| `sticky-kanban-dark.css` | 同上，深色桌面版 | `sticky-dark-ui.css` |
| `sticky-table.css` | 表格視圖隔行換色（半透明淡黃），表頭粗體置中 | 任何主題，淺色、深色都適用 |

看板片段只改顏色、陰影和字型，不動卡片的位置與大小，所以捲動和拖曳都和原本一樣。兩個看板片段擇一開啟。

## 安裝

1. 在 Obsidian 開啟 **設定 → 外觀**，把「基礎顏色」設成該片段支援的模式（見上表）。
2. 找到你的儲存庫資料夾，進入 `.obsidian/snippets/`。沒有這個資料夾就自己建立。
   - 也可以在「外觀 → CSS 片段」旁按資料夾圖示，直接開啟這個位置。
3. 把想用的 `.css` 檔放進 `snippets` 資料夾。
4. 回到 **設定 → 外觀 → CSS 片段**，按重新整理，打開對應的開關。

> 主題片段一次只開一個。它們會設定同一批變數和元件，同時開啟會互相覆蓋。`sticky-ui.css` 和 `sticky-dark-ui.css` 也算兩個主題，請擇一。

## 字型

Obsidian 只能使用你電腦裡已安裝的字型，沒裝時會改用替代字型。

- `sticky-ui.css`、`sticky-dark-ui.css`、兩個看板片段：手寫字用 jf open 粉圓（jf-openhuninn），沒裝時改用 Segoe Print；內文用 Microsoft JhengHei UI（Windows 內建）或 Noto Sans TC
- `line-ui.css`：Noto Sans TC
- `icq-ui.css`：Tahoma（Windows 內建）

Noto 字型可從 [Google Fonts](https://fonts.google.com/) 下載，jf open 粉圓可從 [justfont 的 GitHub](https://github.com/justfont/open-huninn-font) 下載。如果你在「外觀 → 字型」自訂過字型，會優先於片段的設定。

## 注意事項

- 部分片段針對特定的資料夾結構調整過。
- 編輯模式和閱讀模式的 DOM 結構不同，個別元件（例如表格、引用）的外觀可能有細微差異。
- 在 Obsidian 1.15 上測試。介面更新後，部分選擇器可能失效，歡迎開 issue 回報。

## 商標聲明

`icq-ui.css` 與 `line-ui.css` 只是借用這兩款產品的設計語彙（配色、版型、泡泡造型），圖示為原創簡化設計，不含官方素材。本專案與 ICQ、LINE 及其所屬公司無關，也未獲其授權或背書。

## 授權

[MIT License](LICENSE)，Copyright (c) 2026 Saori。
