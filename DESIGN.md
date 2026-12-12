# DESIGN.md — MUSE 教學誌設計系統 V2.0

> 狀態：改版實作規範 | 語言：繁體中文（zh-Hant-TW） | 2026-12-12

本文件為 MUSE 教學誌的設計規範單一事實來源（Single Source of Truth）。所有 AI Agent 與開發者必須依照本文件調整現有網站，並讓 `index.html` 的 `:root` 或既有共用樣式檔與本文件同步。以下是目標設計，不代表現有網站已實作或通過測試。

## 01. Design Philosophy｜品牌與設計原則

### 1.1 產品定位

繁體中文、獨立編選的 Muse 實戰知識網站。結合科技媒體的編輯感、技術文件的可讀性、實作教材的操作性。讀者應能找到符合需求的教學、完成操作、驗證結果並找到下一步。

設計關鍵詞：Editorial、Warm Paper、Quiet Confidence、Task-oriented、Readable、Practical。

- 參考 [AI 郵報](https://www.aiposthub.com/) 的內容分層、指南入口、編選與更新機制。
- 參考 [Stripe Docs](https://docs.stripe.com/) 的目錄、操作步驟、範例與技術閱讀體驗。
- 參考 [Linear](https://linear.app/) 的克制配色、留白與元件細節。
- 上述僅為方向參考，不複製其品牌、文字、圖片或專有介面；不將參考網站描述為本站的官方合作方。
- 保留既有站名、品牌素材、文章、真實連結與社群資訊；不得自行虛構作者、數據、實測成果、更新日期或官方背書。

### 1.2 規範權限

| 層級 | 規則 |
|---|---|
| Immutable | 品牌定位、首頁七區塊順序、既有章節內容與主要導覽、暖紙色與墨色品牌基調。 |
| Flexible | 欄數、比例、留白、文字階梯、卡片尺寸及不同裝置的排列方式。 |
| Extensible | 文章目錄、麵包屑、搜尋、提示詞複製、驗收清單、相關教學與更新狀態。 |

不得以改版為由重寫整站架構、刪除真實內容、變更既有 URL 或引入不必要的框架。若既有功能與規範衝突，優先保留功能並說明差異。

## 02. Design Tokens｜設計變數

沿用現有 token 命名；若已有等效變數，整併而非重複建立。以下為 CSS 目標值。

```css
:root {
  color-scheme: light;
  /* Primitive / semantic colors */
  --bg: #faf7f2;
  --bg-subtle: #f3efe7;
  --bg-hover: #ece7db;
  --ink: #111318;
  --ink-body: #2c323d;
  --ink-muted: #5b6575;
  --ink-faint: #5f6b7a;
  --hairline: #e6e0d3;
  --hairline-strong: #d6cfbf;
  --control-border: #867d70;
  --accent: #0a4da8;
  --accent-hover: #083c85;
  --accent-soft: #eef4fc;
  --signal-info: #0a4da8;
  --signal-success: #047857;
  --signal-warn: #9a3412;
  --signal-danger: #991b1b;
  --footer-bg: #111318;
  --footer-ink: #faf7f2;
  --footer-muted: #d6cfbf;
  /* Category colors */
  --cat-efficiency: #0a4da8;
  --cat-setup: #92580a;
  --cat-beginner: #c2410c;
  --cat-resource: #6d28d9;
  --cat-teaching: #047857;
  --cat-community: #b91c1c;
  /* Typography */
  --font-serif: Merriweather, "Noto Serif TC", Georgia, serif;
  --font-sans: Inter, "Noto Sans TC", system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;
  --text-masthead: clamp(2rem, 1.5rem + 2vw, 2.75rem);
  --text-display: clamp(1.875rem, 1.45rem + 1.5vw, 2.5rem);
  --text-h1: clamp(1.75rem, 1.4rem + 1.3vw, 2.25rem);
  --text-h2: clamp(1.5rem, 1.3rem + .7vw, 1.75rem);
  --text-h3: clamp(1.25rem, 1.15rem + .4vw, 1.375rem);
  --text-card: clamp(1.125rem, 1.05rem + .3vw, 1.25rem);
  --text-body: 1rem;
  --text-article: clamp(1rem, .95rem + .2vw, 1.0625rem);
  --text-small: .875rem;
  --text-caption: .8125rem;
  --heading-line-height: 1.35;
  --body-line-height: 1.85;
  --caption-line-height: 1.5;
  /* Spacing: 4px base */
  --space-1: .25rem;
  --space-2: .5rem;
  --space-3: .75rem;
  --space-4: 1rem;
  --space-5: 1.25rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-10: 2.5rem;
  --space-12: 3rem;
  --space-16: 4rem;
  --page-gutter: clamp(16px, 4vw, 48px);
  --section-gap: clamp(32px, 5vw, 64px);
  --card-gap: clamp(16px, 2vw, 24px);
  --card-padding: clamp(12px, 2vw, 20px);
  /* Layout / geometry */
  --max-wide: 1200px;
  --max-read: 720px;
  --toc-width: 216px;
  --radius-sm: 3px;
  --radius-md: 6px;
  --radius-button: 0px;
  --shadow-card: 0 2px 8px rgba(17, 19, 24, .06);
  /* Interaction */
  --tap-min: 44px;
  --focus-ring: 2px solid var(--accent);
  --focus-offset: 3px;
  --duration-fast: 150ms;
  --duration-normal: 220ms;
  --z-sticky: 10;
  --z-overlay: 100;
  --anchor-offset: 24px;
}
```

### 2.1 色彩使用規則

暖米白為主要畫布，炭黑用於標題，鈷藍為主要連結與操作色。六種分類色僅作局部識別，不得同時疊加彩色背景、彩色邊框及彩色標籤。任務卡預設紙底加中性色分隔線，分類標籤可採彩底白字，或通過對比驗證的分類色文字。警示色不可用來表示一般分類。分隔線不承擔控制元件唯一邊界；需要可辨識邊界時使用 `--control-border` 並檢查對比。

| 分類 | Token | 任務 |
|---|---|---|
| 效率 | `--cat-efficiency` | 整理信箱與行程 |
| 設定 | `--cat-setup` | 連接器與權限 |
| 新手 | `--cat-beginner` | 安裝 Skill |
| 資源 | `--cat-resource` | 找現成資源 |
| 教學 | `--cat-teaching` | 撰寫 SKILL.md |
| 社群 | `--cat-community` | 社群實測 |

不變更既有章節編號與對應關係；以上分類不等同強制章節排序。學習路線三階段數字依序用效率藍、教學綠、資源紫。文字對比一般至少 4.5:1、大字至少 3:1；必要控制邊界及圖示至少 3:1。須測量實際前景與背景組合，包含 hover、focus、淡底、深色頁尾，不沿用未重新驗證的舊對比數字。

### 2.2 字體與排版

| 角色 | 目標尺寸（手機–桌面） | 字重 |
|---|---|---|
| 報頭 Masthead | 32–44px | 700–800 |
| 主打 Display | 30–40px | 700 |
| 文章 H1 | 28–36px | 700 |
| 章節 H2 | 24–28px | 700 |
| 子標 H3 | 20–22px | 600–700 |
| 卡片標題 | 18–20px | 600–700 |
| 文章內文 | 16–17px | 400 |
| 輔助文字 | 14px | 400–500 |
| 圖說與日期 | 13px | 400 |

報頭、H1/H2、頭條標題優先使用 serif；內文、導覽、操作元件與技術小節用 sans；程式碼用 mono。中文正文行高 1.85；標題行高 1.35；段落間距約 1em。正文不強制兩端對齊，不使用極細字重或過度字距。標題自然換行，不裁掉關鍵資訊。字體載入用 `font-display: swap`，保留系統字體 fallback，不阻塞主要內容。

## 03. Layout System｜版面系統

桌面使用最大 1200px 的內容容器，正文最大 720px。容器含左右 gutter，使用 `box-sizing: border-box`；網格子項設 `min-width: 0`。區塊留白採 `--section-gap`，卡片間距採 `--card-gap`。分隔線與字級優先於背景色與陰影。避免把每個段落包成卡片。

### 3.1 首頁七區塊（順序固定）

| 區塊 | 視覺及內容要求 |
|---|---|
| 1. 報頭 | 置中既有站名與一句明確副標；不另造英文品牌名。桌面可有細緻編輯資訊，僅展示真實內容。 |
| 2. 導覽 | 首頁、既有 01–05 章節、社群實戰、搜尋；明確當前頁，底部細分隔線。 |
| 3. 任務入口 | 「你想先完成什麼？」六張文字任務卡；桌面 3 欄，平板與手機依空間調整。 |
| 4. 頭條 | 「本期精選」或既有等效標題；桌面約 3:2 左右欄，左主打大卡，右 YouTube 與實測兩張橫卡；主打為唯一主要焦點。 |
| 5. 學習路線 | 三階段大數字、目標、簡述與真實章節入口；桌面橫排，窄屏堆疊。 |
| 6. FAQ / 編選與更新 | 桌面並排、手機堆疊；FAQ 解答真實問題；更新紀錄須有真實日期與變更內容。 |
| 7. 頁尾 | 深炭黑底、站名、真實資源與社群連結、獨立編選聲明；不新增假社群圖示或假訂閱功能。 |

### 3.2 頭條區層級

主打卡使用最大標題和 16:9 圖片；次要卡採圖左文右、較小標題。右欄兩則由分隔線區隔，不與主打使用等大的標題或同等強調色。不得因圖片不足插入無關裝飾素材；沒有合法素材時以文字型精選呈現。

### 3.3 章節頁結構

保留原章節內容流程，新增輔助導覽與學習元件：

麵包屑 → 分類標籤 → H1 → 摘要 → 作者/日期/閱讀時間/最後驗證日期 → 16:9 封面與圖說（操作截圖例外） → 學習成果與前置需求 → 文章目錄及正文 → 驗收清單 → 資料來源 → 相關教學 → 上一章/下一章/回指南 → 頁尾。

正文順序：先準備 → 操作步驟 → 提示詞範本 → 常見地雷 → 驗收清單 → 資料來源。寬桌面可採左側 sticky TOC + 右側正文，正文仍維持 720px 上限；窄屏改為正文之前的可展開目錄。封面在文章欄或頁首內容容器內全寬，禁止伸出視窗。

## 04. Component System｜元件規格

### 4.1 三種主要卡片

| 元件 | 構成 | 外觀及行為 |
|---|---|---|
| TaskCard | 分類/編號、任務動詞標題、一句成果描述、方向箭頭 | 無圖片；中性紙底及細邊界，12–20px 內距；整卡單一真實連結。 |
| FeatureCard | 16:9 封面、分類、主標題、摘要、真實 metadata | 圖上文下；標題優先、無厚重外框；圖片與文字共用單一目的地。 |
| HorizontalCard | 16:9 縮圖、分類或媒體類型、標題、來源/摘要 | 圖左文右；圖片約占 38–42%，不裁切文字；窄屏必要時改圖上文下。 |

摘要以 1–3 行為編輯目標，不強制截斷重要資訊。主標與卡片標題不用全大寫中文或過度粗黑。所有卡片一致使用 gap token，不用大圓角、玻璃擬態或滿版柔陰影。無多重操作的卡片優先使用整卡 `<a>`，有多重操作則分離連結與按鈕，不嵌套互動元素。

### 4.2 按鈕、標籤與導覽

- PrimaryButton：鈷藍底白字，直角，使用動詞標籤；hover 加深，focus 有清楚描邊。
- SecondaryButton：透明或紙底、可辨識邊界、深色文字；不用第二個主色搶焦點。
- TextLink：鈷藍並具底線或其他非色彩識別；正文連結預設底線。
- CategoryLabel：13–14px、適量 padding、小圓角；不把無互動標籤做成按鈕樣貌。
- Navigation：真實連結、`aria-current="page"`；手機可獨立橫向捲動，露出部分下一項以提示可滑動，不能讓整頁水平溢出。
- Breadcrumb：可點上層、當前頁以文字標明，不捏造階層。
- FooterLink：在深色背景下維持對比及明顯焦點。
- 圖示採單一圖示系統或既有 SVG；一般操作圖示 16–20px，圖示按鈕有可讀名稱。

### 4.3 搜尋與 FAQ

搜尋須能查找現有文章的標題、分類及可用摘要或關鍵字；結果連到真實頁面，支援鍵盤，提供清除、查無結果及必要錯誤狀態。靜態站可使用本地搜尋索引；不因搜尋引入不必要後端。若尚無功能，不能交付空殼搜尋按鈕，須實作或在交付報告明列未完成並移除假入口。

FAQ 優先採原生 `details/summary`，或有正確 `aria-expanded` 的按鈕。使用者可閱讀所有必要資訊，不把關鍵安全警告藏在摺疊區內。

## 05. Editorial System｜編輯與圖片

### 5.1 圖片類型與比例

| 類型 | 比例 | 顯示方式 |
|---|---|---|
| 主打封面/一般文章封面 | 16:9（建議 1600×900） | cover，先檢查安全裁切區 |
| 一般縮圖 | 16:9 | cover 或預先裁切；資訊圖用 contain |
| YouTube 封面 | 16:9 | contain，播放入口連真實影片 |
| 桌面軟體操作截圖 | 原始比例 | contain，不裁切介面文字 |
| 手機 App 操作截圖 | 原始直式比例 | contain，限制最大寬度，可點開看原圖 |
| 吉祥物 | 依既有構圖 | contain，延續同一角色與風格 |

- 16:9 是編輯封面容器規格，不是所有內文圖片的硬性比例；有關鍵文字的圖片不得為填滿容器而裁切。`object-fit: contain` 時使用中性背景補空白。
- 只使用有內容價值的圖；不新增抽象 AI 光球、隨機漸層、假軟體截圖。AI 生成素材明示「AI 生成示意圖」，不可冒充官方介面或實測。
- 優先既有授權素材及自行取得的實測截圖，遮蔽 Email、API Key、個資與敏感資料。外部圖片須確認授權/使用條件；標示來源本身不等於取得授權。無法確認則用連結、原創圖或文字替代，不直接抓取重製。
- YouTube 使用允許的縮圖或官方嵌入方式，真實時長才顯示，標頻道及原影片連結。嵌入可延遲載入。
- 內文資訊圖使用 `figure/figcaption`；格式「畫面說明（圖片來源：XXX）」並連來源；純裝飾圖使用空 alt。卡片來源可用 metadata 表達，避免重複圖說。
- 資訊圖具描述性 alt；圖中文字是教學關鍵時，提供正文文字說明。圖片具真實 `width`/`height` 或預留比例；`max-width:100%; height:auto`；首屏 LCP 主圖不 lazy-load，其他非首屏圖可 lazy-load，適合時使用 WebP/AVIF、srcset/sizes。

### 5.2 內容可信度

明確區分官方文件、站內實測、社群案例、編者推論及待驗證資訊。保留既有真實來源。閱讀時間可依實際字數與公開一致的估算方法計算，標為約略；不捏造作者、影片長度、瀏覽量、測試成果或產品能力。最後更新日期僅在內容有更新時修改，最後驗證日期僅在操作或來源確實重新查核時修改。

## 06. Learning Experience｜學習與實作

每篇教學應協助讀者完成一個明確任務，以下元件按內容適用性使用，不為湊版面硬塞。

| 元件 | 實作規則 |
|---|---|
| LearningOutcomes | 1–3 個可觀察成果，說明學會什麼。 |
| Prerequisites | 帳號、權限、費用、必要工具及適用版本；不確定標待查證。 |
| TableOfContents | 由實際 H2/H3 生成穩定錨點；當前章節明確；手機可展開。 |
| ReadingProgress | 依正文閱讀位置計算，非學習完成率；非必要時可省略。 |
| StepBlock | 編號、操作指令、預期結果；必要時附真實截圖。 |
| PromptBlock / CodeBlock | 標題、保留換行及一鍵複製；成功與失敗皆有文字回饋。 |
| Callout | Info/Tip/Warning/Danger 使用圖示加文字標題及局部色彩，不只靠色彩區分。 |
| Checklist | 可勾選的實際驗收項目；未驗收預設未勾選，不等同平台操作成功。 |
| Sources | 原始文件、文章或影片名稱、真實連結；必要時註明查核日期。 |
| RelatedArticles | 2–3 篇真正相關且存在的教學，不用假推薦。 |
| ChapterNavigation | 上一章、下一章、回指南；第一章/最後一章不呈現不存在的方向。 |

目錄 sticky 不遮擋正文，若高度超過視窗可在自身區域捲動；錨點使用 `scroll-margin-top` 與實際固定導覽高度配合。PromptBlock 的複製應使用可用的 Clipboard API，失敗時提供手動選取方式，不可假報成功。程式碼保留格式，區塊內可橫向捲動但不可造成整頁溢出。Checklist 預設不宣稱跨裝置同步；若實作本地儲存，需提供重設及明確保存範圍。

## 07. Responsive Design｜響應式規範

採 mobile-first。以下是建議實作斷點（CSS px），可依真實內容微調，但不得破壞驗收要求。

| 版寬 | 任務卡 | 頭條區 | 文章目錄 | FAQ / 更新 |
|---|---|---|---|---|
| <360px | 1 欄 | 單欄 | 內嵌摺疊 | 單欄 |
| 360–639px | 2 欄，文字不足則 1 欄 | 單欄；次要卡優先橫卡，必要時直排 | 內嵌摺疊 | 單欄 |
| 640–1023px | 3 欄，空間不足則 2 欄 | 主打全寬，次要兩卡並排或堆疊 | 內嵌目錄 | 空間足夠才並排 |
| >=1024px | 3 欄 | 約 3:2 雙欄 | 空間足夠才 sticky 側欄 | 雙欄 |

```css
*, *::before, *::after { box-sizing: border-box; }
.container {
  width: 100%;
  max-width: calc(var(--max-wide) + 2 * var(--page-gutter));
  padding-inline: var(--page-gutter);
  margin-inline: auto;
}
.article-body { width: 100%; max-width: var(--max-read); margin-inline: auto; }
.task-grid { display: grid; grid-template-columns: minmax(0, 1fr); gap: var(--card-gap); }
@media (min-width: 360px) {
  .task-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (min-width: 640px) {
  .task-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media (min-width: 1024px) {
  .feature-grid { display: grid; grid-template-columns: minmax(0, 3fr) minmax(0, 2fr); gap: var(--card-gap); }
}
```

上述 class 名稱僅為參考，優先適配現有程式結構。必要時使用容器查詢或內容驅動斷點。不得用 `overflow-x: hidden` 掩蓋版面錯誤。手機不靠縮小字體塞滿欄位；若兩欄無法呈現長中文標題，降為一欄。桌面不要過度拉長正文。測試橫向、直向、長標題、長 URL、程式碼與圖片。

## 08. Interaction States｜互動狀態

| 狀態 | 規則 |
|---|---|
| Default | 清楚辨識操作與非操作元素。 |
| Hover | 僅改色、底線或局部背景，避免卡片大幅移動。觸控不依賴 hover。 |
| Focus-visible | 使用 `--focus-ring` 及 offset；深色頁尾改用高對比淺色描邊。 |
| Active / Current | 顏色加底線、文字或符號表示；導覽用 aria-current。 |
| Disabled | 使用真正 disabled 或適當 aria-disabled 與行為限制；必要時說明原因。 |
| Loading | 只有真實非同步操作才顯示；保留空間，避免畫面跳動，阻止不必要重複提交。 |
| Empty | 明確說明查無內容，提供清除搜尋或回指南等可行動作。 |
| Error | 可理解錯誤與復原方式，不只顯示紅色。 |
| Success | 真實操作成功後才回饋；複製成功用 aria-live polite。 |

動畫 150–220ms，只用於有意義的狀態轉換。禁止自動輪播、持續閃爍、無用途入場動畫；尊重 `prefers-reduced-motion`，關閉非必要動態與平滑捲動。

## 09. Accessibility｜無障礙硬規則

以 WCAG 2.2 AA 為目標；以下為必要檢查而非完整合規認證。

- 使用 `lang="zh-Hant-TW"`、header/nav/main/article/footer 等語意結構；每頁明確 H1，標題順序合理，提供跳至正文的 skip link。
- 優先原生 `<a href>` / `<button type="button">` / input 等。禁止以 div 加 click 模擬原生控制，除非有合理必要且完整支援語意、鍵盤、焦點。連結由 Enter 啟動，按鈕由 Enter/Space 啟動。
- 主要觸控目標至少 44×44 CSS px；正文內連結依文字自然排列並保留足夠間距。focus 不被 sticky header 或其他元件遮擋；禁止 `outline: none` 未提供替代。
- 所有操作具可存取名稱，表單有 label，錯誤與結果狀態可被輔助科技感知。若有 modal，支援 Escape、焦點限制、關閉後返回觸發點。
- 文字及必要非文字對比符合第 02 節；不可僅用色彩傳遞意義。圖片依用途提供 alt，影片優先提供字幕或可用文字摘要。
- 200% 文字放大及 320 CSS px reflow 仍可操作；資料表或程式碼等必要二維內容可在自身容器捲動。不得遮擋內容或禁用縮放。
- 實際鍵盤 Tab / Shift+Tab、Enter、Space、Escape 測試；自動化掃描不能取代人工測試。

## 10. Acceptance Criteria｜驗收與交付

### 10.1 實作順序（給 Muse / AI Agent）

1. 先讀取現有 `index.html`、CSS、JS、章節頁、圖片資產及適用的 `AGENTS.md`，列出現況與本規範差異；不可假設檔案或框架存在。
2. 優先完成 P0：修復死連結、假控制、溢出、文字對比、焦點、圖片裁切及錯誤語意。
3. 完成 P1：同步 tokens、首頁視覺層級、三種卡片、字體、響應式及文章閱讀欄。
4. 完成 P2：依現有內容實作目錄、提示詞複製、驗收清單、搜尋狀態及相關教學；保留可用舊功能。
5. 實作後使用可用瀏覽器或測試工具驗證，修復回歸。沒有瀏覽器或環境限制時明確標為未測，不假稱完成。
6. 提交實際修改與測試證據；不只提供改版建議或靜態 mockup。不得在未獲授權時部署、公開內容或改動無關服務。

### 10.2 驗收清單

- [ ] 首頁七區塊順序、現有章節內容與 URL 保留，無無關重構。
- [ ] 320、360、390、768、1024、1440px 檢查首頁與至少一篇代表性文章，長中文標題不重疊，整頁無水平溢出。
- [ ] 200% 放大、鍵盤操作、焦點可見、目錄錨點不被遮擋。
- [ ] 文字與互動元件實際色彩對比已驗證，包含深色頁尾與各狀態。
- [ ] 首頁精選主次清楚、六張任務卡一致，圖片無變形及關鍵資訊裁切。
- [ ] 站內外連結逐一檢查；外部阻擋或需登入者單獨記錄，不誤報失效或成功。
- [ ] 搜尋、FAQ、複製、目錄、清單及章節導覽（如已實作）驗證正常，含空結果與失敗狀態。
- [ ] 來源、圖片授權、作者、更新日期及聲稱的實測皆有依據；不使用假資料。
- [ ] HTML/CSS/JS 語法與既有建置/測試通過，無新增 console error。
- [ ] 若環境允許，產生首頁與文章頁桌面及手機改版前後截圖，以及對比/無障礙測試報告。
- [ ] Lighthouse Accessibility 目標 >=95，且人工確認無已知 WCAG AA 阻斷問題；分數本身不代表合規。
- [ ] 效能目標：LCP <=2.5s、CLS <=0.1、INP <=200ms（真實使用者第 75 百分位）；若只有本地或 Lighthouse 實驗室測試，分開報告，不將 TBT 或單次測量當作真實 INP。

### 10.3 交付報告格式

提供：變更檔案與摘要、設計決策及偏離規範的理由、功能測試結果、各斷點截圖（可用時）、效能與無障礙結果、未完成項目及限制。驗收清單必須依實際證據標記，不得預先打勾。

## 11. Anti-patterns｜禁止事項

- 不做通用 SaaS landing page：巨型促銷 Hero、漸層光球、玻璃擬態、滿版膠囊、同權重卡片牆、過度陰影與過度圓角。
- 不讓六種分類色變成六種競爭的主色；不使用無意義裝飾圖、假截圖、無來源的數據與見證。
- 不把正文變成一連串卡片；不用極小字、強制截斷或裁切關鍵資訊以維持整齊。
- 不交付 `href="#"` 的假導航、無作用控制或假成功提示；合法錨點必須有真實目標。
- 不新增不必要的框架、套件、追蹤器、遠端依賴或重複 CSS token。
- 不覆蓋真實內容、授權資訊或使用者設定；不聲稱未執行的測試已完成。

最終判準：讓讀者進站後迅速理解本站用途，找到適合的 Muse 任務，閱讀清楚的步驟，完成實作並驗證成果。視覺精緻服務於這個目標，而不是取代它。
