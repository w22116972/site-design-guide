# DESIGN.md: 學習網站共用設計規範 v1.0.0

給**人和 AI** 共同遵守的 UI/UX 規範。適用於所有靜態學習網站（interview-prep、k8s-handbook、linux-troubleshooting 及之後的新站）。

> AI 生成頁面或元件前必讀本檔與 [VISUALIZATION.md](VISUALIZATION.md)。規範沒寫到的，選最接近 Material Design 的做法，並在 PR 說明中提出，之後補進本檔。

所有數值都來自 [`tokens/tokens.css`](tokens/tokens.css)。**在專案 CSS 裡只用變數，不寫死色碼。**

---

## 1. 設計原則

1. **學習效果優先**：版面、動畫、圖表都是為了幫助理解，不是裝飾。能用一張好圖講清楚，就不要寫三段文字。
2. **一頁一個重點**：每個區塊在手機上 5 到 15 分鐘讀完。要用標題、短段落、表格、步驟清單，不要寫長篇散文。
3. **一致的語意**：同一個顏色在每個網站都代表同一件事（§3）。
4. **Material 風格**：Google Material 色票、圓角、pill 按鈕、淺陰影、系統字型。
5. **可及性是必要條件**：支援鍵盤操作、對比度 ≥ 4.5:1、深淺色主題、`prefers-reduced-motion`。每張圖都要附文字說明。
6. **靜態、無後端**：不用 analytics，不依賴第三方 runtime API。視覺化套件可以用（見 VISUALIZATION.md），但要從 npm 安裝並 pin 版本，不從 CDN 載入。

## 2. 色彩

### 2.1 介面色

| Token | 淺色 | 深色 | 用途 |
|---|---|---|---|
| `--primary` | `#1A73E8` | `#8AB4F8` | 主要按鈕、連結、目前所在項目、focus 外框 |
| `--primary-soft` | `#E8F0FE` | `#394457` | 選取狀態背景、側欄目前頁 |
| `--bg` / `--surface` / `--surface-2` | `#F8F9FA` / `#FFF` / `#F1F3F4` | `#202124` / `#292A2D` / `#35363A` | 頁面底色、卡片、輸入框與 inline code |
| `--text` / `--text-2` | `#202124` / `#5F6368` | `#E8EAED` / `#BDC1C6` | 本文、次要說明 |
| `--outline` | `#DADCE0` | `#5F6368` | 邊框、分隔線 |
| `--success` `--warning` `--error` `--info` | Google 綠、橘、紅、藍 | 對應的淺色版本 | 狀態訊息、Callout、測驗對錯 |
| `--success-ink` `--warning-ink` `--error-ink` `--info-ink` | `#137333` `#8D4E00` `#C5221F` `#174EA6` | 同上 | **狀態色當文字時一律用 `-ink`**（`--success` 等只用於色條、圖示、邊框；淺色主題下它們在 soft 底上不到 4.5:1） |

### 2.2 類別色（圖表與圖解）

固定順序 **blue → green → orange → purple → yellow → red → teal → pink**，`gray` 保留給「外部／中性」。每個顏色都有 `-soft` 版本當填色。圖表的系列顏色一律照這個順序分配（`seriesColor(i)`）。

## 3. 領域語意色（跨站一致）

| 角色 | Token | 顏色 | k8s-handbook | linux-troubleshooting | interview-prep |
|---|---|---|---|---|---|
| control | `--d-control` | 藍 | Control Plane | CPU / compute | 計算、應用層 |
| state | `--d-state` | 紫 | etcd / 狀態 | Memory | 資料庫、狀態 |
| node | `--d-node` | 綠 | Node / data plane | 健康路徑 | Worker、正常流程 |
| network | `--d-network` | 橘 | Network | Network | 網路 |
| storage | `--d-storage` | 黃 | Volume / CSI | Disk / I/O | 儲存 |
| external | `--d-external` | 灰 | User / 外部 | 外部系統 | Client |
| failure | `--d-failure` | 紅 | 故障路徑 | 故障、飽和 | 錯誤 |

規則：
- 圖解中的元件用語意角色上色，不按心情挑色。Mermaid 用 `classDef control|state|node|network|storage|external|failure`（`viz-theme.mjs` 的 `mermaidClassDefs()` 會產生這些定義）。
- 紅色只用來表示失敗或錯誤，不能拿來做強調。
- 顏色不能是唯一的資訊來源：要搭配文字標籤、圖示或線型。

難度標籤：`--lv-foundation` teal、`--lv-intermediate` yellow、`--lv-advanced` pink。

## 4. 字型

- 一律用系統字型堆疊（`--font`、`--mono`），**不載入 web font、不使用 Google Fonts CDN**。
- 本文 16px，行高 1.7。標題行高 1.3，字重 600。
- 字級：`--fs-xs` 12、`--fs-sm` 14、`--fs-md` 16、`--fs-lg` 18.4、`--fs-xl` 23.2，`--fs-2xl` 是 h1 的 clamp 值。
- 語言：說明用繁體中文（zh-TW）。英文技術名詞保留原文（Control Plane、Shared Informer、page cache），不硬翻。面試題目和英文答案用英文。

## 5. 版面

- Header 固定在頂部，高度 `--header-h` 56px：左邊放品牌，中間放搜尋（pill 形，最寬 560px），右邊放主題切換。
- 桌面三欄：左側欄 `--rail-w` 272px、內容最寬 `--content-w` 760px、右側目錄 `--toc-w` 220px。
- 寬度 < 1100px 時隱藏目錄；< 800px 時側欄改成抽屜，從左側滑出，用漢堡按鈕開關。
- 間距用 4px 網格（`--sp-1` 到 `--sp-7`）。同一區塊內距 16px，區塊之間 24 到 32px。
- 手機寬度 375px 不能出現整頁水平捲動。寬表格和程式碼放在自己的捲動容器裡。

## 6. 元件

| 元件 | 規格 |
|---|---|
| 按鈕 | 圓角 `--radius-pill`，最小高度 36px（觸控 ≥ 40px）。主要按鈕：`--primary` 底配 `--primary-ink` 字；次要按鈕：透明底加 `--outline` 邊框。切換按鈕用 `aria-pressed`，按下狀態是 `--primary-soft` 底 |
| Chip、標籤 | pill 形，`--fs-xs`，soft 底色配同色系深字 |
| 卡片 | `--surface` 底、`--outline` 1px 邊框、`--radius-m`。hover 時用 `--shadow-1`，不要加位移 |
| Callout | 左側 4px 色條加 soft 底。類型：note（info）、tip（success）、caution（warning）、danger（error）、**simulated（gray，模擬資料）**、**simplified（purple，簡化模型）** |
| 程式碼、終端機 | inline code 用 `--surface-2` 底、`--radius-xs`。終端機用 `--term-*`，深底固定不隨主題變，附複製按鈕（`aria-label="複製"`）。範例輸出要標「模擬資料」 |
| 題目卡（Question） | 左側 4px 難度色條。題目用英文；英文答案預設收合（`<details>`）；下方是 zh-TW 詳解，接著 Follow-ups、常見錯誤、Sources。每題有穩定 ID，不重新編號 |
| 測驗（Quiz） | 單選，送出後顯示對錯（顏色加 ✓／✗ 文字）和解釋 |
| Figure | 所有圖表都包在 Figure 裡：標題、一句話重點（takeaway）、圖本身、文字替代說明（可展開），以及可選的「這張圖看得出／看不出什麼」 |
| 進度 | localStorage 鍵加站別前綴（`k8sh:`、`lpt:`、`ip:`）。頂部 3px 閱讀進度條用 `--primary` |
| 圖示 | 內嵌 SVG，24px，`currentColor`，不用 icon font |

## 7. 動畫與互動

- 時長：`--dur-fast` 150ms 用於 hover 和 focus，`--dur-med` 250ms 用於展開和抽屜，`--dur-slow` 400ms 用於圖表進場和步驟轉場。
- easing：`--ease`（Material 3 standard）。
- **講解型動畫要可以逐步控制**：提供「上一步、下一步、重播」按鈕和步驟計數，不要只能自動播放。如果有自動播放，要有暫停鍵。
- 動畫要表達因果或時序（封包怎麼走、狀態怎麼轉移），不做純裝飾動畫。
- `prefers-reduced-motion` 下直接跳到最終狀態（tokens.css 已處理 CSS 的部分，JS 動畫要自己檢查）。

## 8. 可及性檢查清單

- [ ] 每頁只有一個 `<h1>`，標題層級不跳級
- [ ] 互動元件都能用鍵盤操作，`:focus-visible` 時有 3px `--focus` 外框
- [ ] 文字對比 ≥ 4.5:1，深淺色主題都檢查過
- [ ] 每張圖有文字替代說明，圖例不只靠顏色區分
- [ ] 提供 Skip link（跳到主內容）
- [ ] 375 / 768 / 1280px × 淺色 / 深色都沒有破版

## 9. 內容標示

- 合成的數據、終端輸出、log 一律標 **模擬資料 / simulated**。
- 簡化過的教學模型標 **簡化模型**（Callout simplified）。
- 不捏造「某公司的真實面試題」。
- 引用要附一手來源連結。

## 10. 採用方式與版本

見 [README.md](README.md)。各專案把 `tokens/*.css` 複製到自己的 repo，**不改複製來的檔案**。專案專屬的別名（例如 `--k-cp: var(--d-control)`）寫在專案自己的 CSS。本規範用 SemVer 管理版本：改 token 值算 minor，刪除或改名 token 算 major。
