# 京旅支度帳｜travel-check-list

以京都東山文化（和紙、濃墨、朱印、苔綠、枯金）為視覺風格打造的**免建置（Zero-build）單頁旅裝點檢清單**，支援 PWA 加入手機主畫面與瀏覽器離線自動儲存。

---

## 檔案架構

```text
travel-check-list/
├── index.html      # 主應用程式（整合 HTML、京都和色樣式與 Vue 3 互動邏輯）
├── checklist.js    # 預設旅裝清單資料檔（掛載 window.CHECKLIST_DATA，方便純文字維護）
├── manifest.json   # PWA 設定檔（主畫面名稱、主題色與圖示設定）
├── icon-180.png    # iOS Safari 加入主畫面專用圖示（180×180）
├── icon-192.png    # Android / PWA 標準圖示（192×192）
├── icon-512.png    # Android / PWA 高解析圖示（512×512）
└── README.md       # 專案架構與使用說明
```

---

## 技術棧

| 層級 | 採用方案 | 說明 |
| --- | --- | --- |
| 前端框架 | **Vue 3**（CDN `vue.global.prod.js`） | 使用 Composition API 管理響應式狀態與衍生計算 |
| 樣式系統 | **Tailwind CSS**（CDN）＋ 自訂 CSS 變數 | 結合京都傳統和色色票與內嵌七寶文様和紙底紋 |
| 字體 | **Google Fonts** | `Shippori Mincho`、`Noto Serif TC`、`Noto Sans TC` |
| 資料儲存 | **`localStorage`** | Key 為 `packing_list_wei_kyoto_v1`，免後端、免打包即可自動儲存進度 |
| 行動端體驗 | **Web App Manifest + Apple Touch Icon** | 支援 iOS / Android 加入主畫面並以 `standalone` 全螢幕模式開啟 |

---

## 系統架構與資料流

本專案採用「**靜態預設底本（`checklist.js`）＋ 瀏覽器個人化進度（`localStorage`）合併**」架構，因此既能直接編輯 `checklist.js` 批次更新清單，又不會遺失已點檢進度與網頁中追記的自訂項目。

```mermaid
flowchart TD
    A["checklist.js (window.CHECKLIST_DATA)"] --> B["loadChecklistData() / parseChecklistData()"]
    C["localStorage (packing_list_wei_kyoto_v1)"] --> D["normalizeSaved()"]
    B --> E["mergeWithSaved() 合併預設清單與個人進度"]
    D --> E
    E --> F["Vue 3 Reactive State (db)"]
    F --> G["computed 衍生視圖 (visibleCategories / navCategories / 進度統計)"]
    F -->|"watch(db, save, { deep: true })"| C
    G --> H["UI 渲染（頁首進度 / 類目卡片 / 底部導覽列）"]
```

### 資料合併規則（`mergeWithSaved`）

1. **延續點檢進度**：以穩定的 `key`（`catId::text`，重複項目附帶 `#n`）與文字比對，自動還原已勾選狀態。
2. **保留移除紀錄**：透過 `removedCats` 與 `removedItems` 記錄使用者手動移除的預設項目，重新整理後不會無故復活。
3. **保留自訂內容**：網頁中透過「追記」建立的類目與物品會標記 `custom: true`，不受 `checklist.js` 更新影響。
4. **容錯降級**：若 `checklist.js` 載入失敗或語法異常，但瀏覽器已有暫存資料，系統會自動顯示暫存內容並以 Toast 提醒。

---

## 畫面與功能模組

| 區域 | 功能內容 |
| --- | --- |
| **頁首區（Header）** | 京都鳥居徽章、「京旅支度帳」標題與枯金 `wei` 落款、即時總進度條（達 100% 自動轉為苔綠色） |
| **工具列與追記抽屜** | 關鍵字即時搜尋（同時比對物品與安檢標籤）、`未點檢` 篩選、`＋ 追記` 抽屜（切換 `追記物品`／`追記類目`）、`整理` 模式切換 |
| **主清單區（Main）** | 旅裝進度摘要、一鍵展開／收合全部類目、全數點檢完備祝賀橫幅、空白支度帳引導畫面、類目摺疊卡片與單類快速追記鈕（`＋`） |
| **底部固定導覽列（Nav）** | 橫向滑動快速切換「全部」或單一類目，顯示各類目剩餘未點檢數量（備齊顯示 `✓`） |
| **頁尾操作與防呆機制** | `重啟點檢`（清零勾選但保留自訂項目）、`還原預設支度`（以 `checklist.js` 覆寫還原）、二次確認 Modal、移除後 4 秒內可點擊 Toast `復原` |

---

## `checklist.js` 資料結構

預設資料掛載於 `window.CHECKLIST_DATA`，同時相容 `{ wei: [...] }` 與直接陣列 `[...]` 兩種寫法：

```js
window.CHECKLIST_DATA = {
  wei: [
    {
      id: "documents",              // 選填，省略時以 FNV-1a hashKey 自動產生
      name: "證件",                 // 必填，顯示於底部導覽列
      emoji: "📄",                  // 選填，預設為 🧳
      full: "證件 & 重要財物",      // 選填，卡片完整標題（省略則沿用 name）
      items: [
        "護照",
        { text: "藍牙耳機", tag: "須隨身手提" },
        { text: "行動電源（160Wh 以下，限帶 2 個）", tag: "限帶2個/禁用充" }
      ]
    }
  ]
};
```

### 內建飛航／安檢標籤

| 標籤名稱 | CSS 類別 | 傳統和色 |
| --- | --- | --- |
| `須託運` | `.t-chk` | 黃蘗色 |
| `須隨身手提` | `.t-bag` | 縹色 |
| `限帶2個/禁用充` | `.t-pwr` | 茜色 |
| `液體限制` | `.t-liq` | 苔色 |

---

## 使用與部署方式

1. **本機使用**：直接以瀏覽器開啟 `index.html` 即可使用（因採 `<script src="./checklist.js">` 載入，不需啟動本機伺服器）。
2. **線上部署**：將專案目錄推送至 GitHub Pages 或任意靜態網站託管服務即可透過網址開啟。
3. **加入手機主畫面**：
   - **iOS Safari**：開啟網頁 → 點擊「分享」→「加入主畫面」。
   - **Android Chrome**：開啟網頁 → 右上角選單 →「加到主畫面」或「安裝應用程式」。
