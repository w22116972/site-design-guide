# site-design-guide

所有靜態學習網站共用的 UI/UX 設計規範與 design tokens（Material 藍為基準色）。同時也是 AI 生成頁面時的依據。

| 檔案 | 內容 |
|---|---|
| [DESIGN.md](DESIGN.md) | 設計規範：原則、色彩、領域語意色、字型、版面、元件、動畫、可及性 |
| [VISUALIZATION.md](VISUALIZATION.md) | 圖解與圖表選用規範（Mermaid、Chart.js、D3、手寫 SVG），以學習效果為準 |
| [tokens/tokens.css](tokens/tokens.css) | CSS 變數：淺色與深色主題，`prefers-reduced-motion` |
| [tokens/starlight.css](tokens/starlight.css) | 把 Starlight 的變數對應到 tokens（Starlight 網站使用） |
| [tokens/viz-theme.mjs](tokens/viz-theme.mjs) | Mermaid、Chart.js、D3 共用的配色與設定 |
| [preview.html](preview.html) | 色票與元件預覽，直接用瀏覽器打開 |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | 給 AI agent 的維護說明：檔案分工、同步規則、版本規則、驗證方式 |

## 在專案中採用

1. 把需要的 `tokens/*` 檔案**原封不動**複製到專案（例如 `src/styles/`），不改複製來的檔案。
2. 在最前面載入 `tokens.css`；Starlight 網站接著載入 `starlight.css`。
3. 專案 CSS 只使用 token 變數。專案專屬的別名寫在自己的檔案，例如：
   ```css
   :root { --k-cp: var(--d-control); --k-store: var(--d-state); }
   ```
4. 把下面這段加到專案的 `AGENTS.md`（`CLAUDE.md` 用 `@AGENTS.md` 匯入它，不重複內容）：

```markdown
## UI / Design
- 遵守 site-design-guide（https://github.com/w22116972/site-design-guide）的 DESIGN.md 與 VISUALIZATION.md，目前採用 v1.0.0。
- 樣式只用 tokens.css 的變數，不寫死色碼。領域顏色依 DESIGN.md §3（control 藍、state 紫、node 綠、network 橘、storage 黃、external 灰、failure 紅）。
- 圖表工具依 VISUALIZATION.md §1，以學習效果選擇：關係、時序、狀態用 Mermaid；數值用 Chart.js；互動機制用 D3；精確示意圖用手寫 SVG。
- `src/styles/tokens.css` 是從 site-design-guide 複製來的，不要直接修改。
```

## 更新

本 repo 用 SemVer 管理版本（見 [CHANGELOG.md](CHANGELOG.md)）。升級時，重新複製 `tokens/*` 到各專案，並更新各專案 AGENTS.md 裡的版本號。

## 各專案遷移重點（v1.0.0）

| 專案 | 要做的事 |
|---|---|
| interview-prep | 改用 `tokens.css` 的變數名稱（`--pri` 改成 `--primary` 等）；移除 Google Fonts 與 Material Symbols CDN，改用系統字型和內嵌 SVG icon；Mermaid 改用 `mermaidConfig()` 和語意 classDef |
| k8s-handbook | 加入 `tokens.css` 和 `starlight.css`；`--k-*` 改成 `--d-*` 的別名；Mermaid classDef 的顏色從 Tailwind 色改成 Material 色（`cp→control`、`store→state`、`net→network`、`ext→external`、`fail→failure`） |
| linux-troubleshooting | `global.css` 的 token 已經很接近，改成直接引用 `tokens.css`；**network 從綠色改成橘色**（跨站語意一致）；字型堆疊移除 "Google Sans" 和 "Product Sans" |
