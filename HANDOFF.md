# 專案交接文件 (HANDOFF) — PIT統一 作業小工具

本文件專為在 **Remote 環境** 接手開發與維護本專案的 AI 助理或開發者撰寫，整理了專案架構、功能規格、程式碼結構與部署流程。

---

## 1. 專案基本資訊

- **GitHub Repository**：`https://github.com/HikarinHz/shopee-pit-tool`
- **預設分支**：`main`
- **線上部署 (GitHub Pages)**：`https://hikarinhz.github.io/shopee-pit-tool/`
  - 部署來源：`main` 分支根目錄 (`/`)，每次 `git push origin main` 後約 1 分鐘自動重新建置上線。
- **技術棧**：純靜態單頁應用（Single-File HTML + CSS + Vanilla JavaScript），無任何外部套件、建置工具或後端相依。

---

## 2. 檔案結構

```text
shopee-pit-tool/
├── index.html   # 主程式（包含所有樣式、HTML 結構與互動邏輯）
├── README.md    # 專案說明與線上連結
└── HANDOFF.md   # 本交接文件
```

---

## 3. 功能與程式碼架構說明 (`index.html`)

介面採用行動端優先設計（`.container` 最大寬度 `480px`，主色 `--primary: #07c160`），頂部透過 `switchTab(tabId)` 切換兩大分頁，所有表單輸入皆會即時觸發對應的 `updateFresh()` 或 `updateOrder()` 更新預覽文字。

### 分頁一：`#tab-fresh`（🥛 新鮮屋回報）
- **核心函式**：`updateFresh()`、`buildBatch(name, b1, q1, b2, q2)`、`setBeanUsed(val)`、`formatBean(val)`
- **資料項目**：
  1. **回報日期** (`#date_fresh`)：預設為當天，輸出為 `M/D` 格式（由 `getFormatDate()` 處理）。
  2. **今日用量**：綠茶 (`#use_gt`)、豆漿 (`#use_sm`)、牛奶 (`#use_mk`)，單位皆為「瓶」。
  3. **架上與倉庫總庫存量**：綠茶 (`#gt_b1/#gt_q1`, `#gt_b2/#gt_q2`)、豆漿 (`#sm_*`)、牛奶 (`#mk_*`)，支援兩組批號與數量。
  4. **咖啡豆**：
     - 用量 (`#bean_used`) 與庫存 (`#bean_stock`) 皆為 `type="text"`，支援輸入數字或中文（例如 `半`、`半包`、`1包半`、`0.5`）。
     - 用量欄位上方附有 `+ 半包` 快捷按鈕（呼叫 `setBeanUsed('半')`）。
     - `formatBean()` 會自動補上「包」字（若結尾已是 `包` 則不重複添加；空值顯示 `包`）。
- **輸出區塊**：`#output_fresh`，搭配 `copyContent('output_fresh')` 一鍵複製。

### 分頁二：`#tab-order`（📦 叫貨回報）
- **核心函式**：`updateOrder()`、`addBagRow()`、`removeBagRow(btn)`、`updateSnackPlaceholder(type)`
- **類別切換**：`input[name="orderType"]`（`clean` / `snack`），切換顯示 `#block_clean` 或 `#block_snack`。

#### A. 【清潔用品類】(`#block_clean`)
目前固定品項、預設數量與單位如下：
- 錫箔紙 (`#chk_foil`, `#qty_foil`)：預設 `8` **盒**
- 抽取衛生紙 (`#chk_tissue`, `#qty_tissue`)：預設 `5` **箱**
- 擦手紙 (`#chk_towel`, `#qty_towel`)：預設 `10` **箱**
- 酒精(廁所) (`#chk_alcohol_toilet`, `#qty_alcohol_toilet`)：預設 `1` **箱**
- 酒精(一般) (`#chk_alcohol_normal`, `#qty_alcohol_normal`)：預設 `3` **瓶**
- 洗碗精 (`#chk_soap`, `#qty_soap`)：預設 `16` **瓶**
- 洗手乳 (`#chk_handsoap`, `#qty_handsoap`)：預設 `1` **瓶**
- 塑膠袋 (`#chk_bag`, `#bag_container`)：支援動態增減多尺寸列（`.bag-item-row`，預設數量 `12` **箱**）
- 目前庫存：`#stock_num`（預設 `2`）+ `#stock_unit`（`周` / `日`）

#### B. 【零食類】(`#block_snack`)
- 三個品項：**鋁箔包** (`foil`)、**鋁罐** (`can`)、**零食** (`food`)。
- 每個品項包含：
  - 勾選框 `#chk_snack_<type>`
  - 單選模式 `input[name="mode_snack_<type>"]`：
    - `exclude`（**不要的**，預設）：生成 `(<內容> 不用)`（若結尾已有 `不用` 或 `不要` 則不重複附加）
    - `include`（**需要的**）：生成 `(<內容> 需要)`（若結尾已有 `需要` 或 `要` 則不重複附加）
  - 備註欄 `#note_snack_<type>`（切換單選時由 `updateSnackPlaceholder(type)` 即時更新 placeholder）
- 目前庫存：`#snack_stock_num`（預設 `2`）+ `#snack_stock_unit`（`周` / `日`）

---

## 4. 近期變更紀錄 (Recent History)

| Commit | 說明 |
| :--- | :--- |
| `2c671e6` | fix: 擦手紙單位改為箱 |
| `ccd684f` | feat: 咖啡豆用量支援輸入『半』包與快速點擊按鈕 |
| `fadf999` | feat: 零食類品項新增『不要的/需要的』單選項與貼文格式聯動 |
| `326d315` | docs: 新增 GitHub Pages 線上網址 |
| `5fdd585` | feat: 新增 PIT 統一作業小工具 (新鮮屋與叫貨回報) |

---

## 5. Remote 環境開發與驗證建議

1. **維持單檔極簡原則**：除非使用者要求拆檔或導入框架，否則直接修改 `index.html` 即可，確保 GitHub Pages 開箱即用。
2. **注意 LINE 貼文格式空白與換行**：`updateFresh()` 與 `updateOrder()` 中有特定全形/半形空白與換行（例如 `buildBatch` 的縮排空白、`目前庫存：   可用`），修改時請勿隨意更動既有格式。
3. **語法驗證**：每次修改 `index.html` 後，可用 Node.js 快速檢查 `<script>` 區塊是否有語法錯誤：
   ```bash
   node -e "const fs=require('fs'),h=fs.readFileSync('index.html','utf8'),m=h.match(/<script>([\s\S]*?)<\/script>/); if(m){new Function(m[1]); console.log('OK');}"
   ```
4. **發布流程**：修改並驗證後，直接 `git add`、`git commit` 並 `git push origin main`，GitHub Pages 即會自動同步更新線上版本。
