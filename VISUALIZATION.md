# VISUALIZATION.md: 圖解與圖表選用規範 v1.0.0

**選工具的唯一標準：哪一種最能讓讀者理解這個概念。** 檔案大小和手機下載速度不列入考量。不過同一種圖要用同一種工具，讓讀者在各站看到一致的視覺語言。

## 1. 依學習目標選工具

| 想讓讀者理解的是… | 首選 | 為什麼 | 例子 |
|---|---|---|---|
| 元件之間誰呼叫誰、架構分層 | **Mermaid** flowchart / architecture | 宣告式、好維護、AI 好生成；自動排版 | K8s 元件圖、request path |
| 時序、誰先誰後、同步或非同步 | **Mermaid** sequence | 時間軸清楚，支援 activation、note 和自動編號 | `kubectl apply` 到 Pod Running 的流程 |
| 狀態與轉移 | **Mermaid** stateDiagram | 狀態機語意最清楚 | Pod phase、TCP state |
| 數值比較、分布、時間序列 | **Chart.js** | 有軸、刻度、tooltip、圖例，可以切換系列；讀數精確 | latency 分布、CPU 各模式比例、vmstat 時間序列 |
| 會隨操作改變的機制（explorable）、模擬器、逐步動畫 | **D3** | 資料綁定加 transition，可以精確控制每一步的視覺變化 | etcd quorum 模擬、scheduler 評分、封包逐跳動畫 |
| 要求精確位置的示意圖（記憶體布局、kernel 路徑、堆疊） | **手寫 SVG**（Astro 元件） | 自動排版會把它弄亂；需要逐元素加註解 | page cache 分層、network stack |
| 決策樹、排查流程 | 小的用 Mermaid flowchart；需要互動選擇的用 D3 或手寫 SVG 加 JS | 互動版可以一次只顯示當前路徑 | 效能排查決策樹 |

拿不定主意時：**先用 Mermaid；它表達不出來或排版很亂才換 D3 或手寫 SVG；只要是「數字」就用 Chart.js。**

## 2. 版本與安裝（2026-12，`npm audit` 0 漏洞）

| 套件 | 版本 | 備註 |
|---|---|---|
| `mermaid` | 12.4.1 | 渲染方式不限（build 時預先 render 或在瀏覽器 render 都可以），選對讀者最好讀的；同一站內統一一種 |
| `chart.js` | 4.6.3 | 用 tree-shaking 版本，只 `register` 需要的元件 |
| `d3` | 7.9.2 | 可以只裝子模組（`d3-selection`、`d3-transition`、`d3-scale`…） |

- 一律從 npm 安裝並 pin 精確版本（不加 `^`），不從 CDN 載入。
- 三個網站使用相同版本；升級時一起升，並更新本表。

## 3. 統一主題

全部從 [`tokens/viz-theme.mjs`](tokens/viz-theme.mjs) 取值：

```js
import { mermaidConfig, mermaidClassDefs, chartDefaults, seriesColor, cssVar } from './viz-theme.mjs';

// Mermaid
mermaid.initialize(mermaidConfig(isDark ? 'dark' : 'light'));
// 圖裡：class apiserver control;  class etcd state;  class kubelet node

// Chart.js：主題切換時重新呼叫，再 chart.update()
chartDefaults(Chart);
dataset.borderColor = seriesColor(0); dataset.backgroundColor = seriesColor(0, { soft: true });

// D3
d3.select(el).attr('fill', 'var(--d-network-soft)').attr('stroke', 'var(--d-network)');
```

- D3 和手寫 SVG 直接用 CSS 變數（`fill="var(--d-control)"`），深色模式會自動切換。
- 元件顏色依 DESIGN.md §3 的語意角色上色。

## 4. 每張圖的必要條件

1. 包在 **Figure** 元件裡：標題、一句話 takeaway、文字替代說明。
2. 圖例和標籤不能只靠顏色區分：失敗路徑要同時用紅色和虛線，或加上 ✗ 符號。
3. 箭頭語意：**實線 = 同步 request/response，虛線 = watch、非同步、reconcile**，並標上協定（HTTPS、gRPC、Unix socket）。
4. 每張圖最多約 8 個參與者或節點，超過就拆成多張圖。
5. 互動或動畫：要有逐步控制（上一步、下一步、重播），顯示步驟說明文字，`prefers-reduced-motion` 時直接顯示最終狀態。
6. 數據圖：軸要有單位，資料標「模擬資料」，不畫通用的紅線門檻，除非有來源。
7. 深淺色主題都要確認可讀。
