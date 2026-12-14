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
| `sticky-ui.css` | 便利貼風，奶油色桌面、黃色便利貼、膠帶、螢光筆標題 | 淺色 |
| `sticky-dark-ui.css` | 深色便利貼風，暖炭色桌面、亮色便利貼 | 深色 |
| `neobrutalism-ui.css` | 新粗野主義，奶油底、粗黑框、硬陰影、粉彩色塊、藥丸按鈕 | 淺色 |

共通的細節：內文滿版、表格橫列換色（表頭粗體置中）、柔和的程式碼紅綠、清單層級用不同圓點。

![sticky-ui 預覽：螢光筆標題、黃色表頭的表格、側欄的便利貼圖示](screenshots/sticky-ui.png)

<sub>`sticky-ui.css`（淺色模式）</sub>

### 附加片段

和對應的主題一起開。

| 檔案 | 搭配 | 效果 |
|---|---|---|
| `sticky-kanban.css` | `sticky-ui.css` | Bases 看板：卡片變成便利貼，有膠帶和折角 |
| `sticky-kanban-dark.css` | `sticky-dark-ui.css` | Bases 看板：深色版便利貼卡片 |
| `sticky-table.css` | 任一 sticky 主題 | Bases 表格：橫列換色 |
| `neobrutalism-kanban.css` | `neobrutalism-ui.css` | Bases 看板：一個狀態（欄）一個顏色，欄頭和卡片同色，粗框、硬陰影（以預設欄寬 280px 計算，改了欄寬要調整檔案裡的位置數字） |

## 安裝

1. 在 Obsidian 開啟 **設定 → 外觀**，把「基礎顏色」設成該片段支援的模式（見上表）。
2. 找到你的儲存庫資料夾，進入 `.obsidian/snippets/`。沒有這個資料夾就自己建立。
   - 也可以在「外觀 → CSS 片段」旁按資料夾圖示，直接開啟這個位置。
3. 把想用的 `.css` 檔放進 `snippets` 資料夾。
4. 回到 **設定 → 外觀 → CSS 片段**，按重新整理，打開對應的開關。

> 一次只開一個風格。這些片段會設定同一批變數和元件，同時開啟會互相覆蓋。

## 字型

Obsidian 只能使用你電腦裡已安裝的字型，沒裝時會改用替代字型。

- `sticky-ui.css`、`sticky-dark-ui.css`、兩個看板片段：手寫字用 jf open 粉圓（jf-openhuninn），沒裝時改用 Segoe Print；內文用 Microsoft JhengHei UI（Windows 內建）或 Noto Sans TC
- `line-ui.css`：Noto Sans TC
- `neobrutalism-ui.css`：標題用 Archivo Black，內文用 Space Grotesk（兩者都在 Google Fonts），中文用 Microsoft JhengHei UI；沒裝時標題改用 Arial Black
- `icq-ui.css`：Tahoma（Windows 內建）
- `sticky-*.css`：jf open 粉圓（標題），可從 [justfont 的 GitHub](https://github.com/justfont/open-huninn-font) 下載

字型可從 [Google Fonts](https://fonts.google.com/) 下載。如果你在「外觀 → 字型」自訂過字型，會優先於片段的設定。

## 注意事項

- 部分片段針對特定的資料夾結構調整過。
- 編輯模式和閱讀模式的 DOM 結構不同，個別元件（例如表格、引用）的外觀可能有細微差異。
- 在 Obsidian 1.15 上測試。介面更新後，部分選擇器可能失效，歡迎開 issue 回報。

## 商標聲明

`icq-ui.css` 與 `line-ui.css` 只是借用這兩款產品的設計語彙（配色、版型、泡泡造型），圖示為原創簡化設計，不含官方素材。本專案與 ICQ、LINE 及其所屬公司無關，也未獲其授權或背書。

## 授權

[MIT License](LICENSE)，Copyright (c) 2026 Saori。
