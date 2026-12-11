# Meta Muse 教學包（繁體中文完整指南）

> **主題聚焦**：本教學包專為 **Meta Muse（Muse from Meta，驅動模型：Muse Spark）**、**Muse Code CLI（`dev.meta.ai`）** 與開放標準 **Agent Skills（`SKILL.md` / `agentskills.io`）** 設計，涵蓋從零上手、連接器資安權限、Skill 安裝擴充到自製與資源庫總覽。  
> （註：本教學包嚴格聚焦 Meta Muse AI 生態系，與 MuseScore、Adobe Muse 或 Microsoft Muse 無關。）

---

## 一、教學包總覽

Meta Muse 是 Meta 於 2026 年 9 月發表、並於同年 12 月在台灣上線的**個人 AI 代理（Personal AI Agent）**。與傳統「一問一答」聊天機器人不同，Muse 擁有專屬的 **Muse Secure VM** 雲端安全虛擬機與獨立瀏覽器，能在背景**非同步持續執行**任務，並透過 **Connectors（連接器）**、**MCP（Model Context Protocol）** 與 **Skills（`SKILL.md`）** 串接外部服務與標準化工作流，直接產出報告、試算表與專屬空間（Spaces）。

本教學包已免費發布至 Cloudflare Pages 線上網站：**[`https://muse-tutorial-kit.pages.dev`](https://muse-tutorial-kit.pages.dev)**（並同時保留離線開啟相容性），完整內容拆解為 **6 份漸進式指南 ＋ 1 份可直接使用的 Starter Skill 範本 ＋ 動態社群資料 `updates.json` ＋ 互動導覽頁 `index.html`**：

- **一般與職場使用者**：掌握非回合制對話、「終點句（Goal-oriented Prompting）」下指令法、Gmail／Google Calendar 連接器安全設定與 6 組實戰 Prompt。
- **進階玩家與開發者**：了解 `agentskills.io` 開放規格、`read_skill` 漸進式揭露機制、Muse Code CLI 原生技能管理、80–150 行 `SKILL.md` 開發護欄與經查證的社群資源庫。

---

## 二、建議學習路徑

### 路徑 A：新手 15 分鐘快速上手路徑（無須終端機）
1. **建立正確心智模型（5 分鐘）**：閱讀 [01｜Meta Muse 快速入門與使用方法](./01_Muse_快速入門與使用方法.md)，登入 `muse.ai` 或「Muse from Meta」App、開啟推播通知，並學會「終點句」四要素公式。
2. **串接第一個唯讀連接器（5 分鐘）**：閱讀 [02｜連接器、權限與實戰情境範例](./02_連接器_權限與實戰情境範例.md)，連結 Gmail 或 Google Calendar（先採唯讀／草稿模式），實測「信件分類」或「會前簡報」Prompt。
3. **套用第一套標準工作流（5 分鐘）**：閱讀 [03｜Meta Muse Skill 安裝與使用教學](./03_Muse_Skill_安裝與使用教學.md) 的「方法一：對話單次貼上安裝」，直接複製 [Starter 範本 `SKILL.md`](./templates/my-first-skill/SKILL.md) 貼給 Muse 整理會議紀錄或週報。

### 路徑 B：開發者與團隊 Skill 進階路徑
1. **掌握資安邊界與 MCP 架構**：研讀 [02｜連接器、權限與實戰情境範例](./02_連接器_權限與實戰情境範例.md) 的三層系統防護（Secure VM、Secure Credentials Store `authd`、Sentinel）與 Remote MCP / `platform.muse.ai` 規範。
2. **建置 Muse Code CLI 環境**：依 [03｜Meta Muse Skill 安裝與使用教學](./03_Muse_Skill_安裝與使用教學.md) 安裝 `muse` CLI，練習 `muse skills validate / install / import / list / inspect / enable`，並了解 `.agents/skills/`、`~/.config/muse/skills/` 與 `.claude/skills/`、`.codex/skills/` 相容路徑。
3. **撰寫可驗證的自製 Skill**：依照 [04｜自製 `SKILL.md` 開發規範與範本](./04_自製_SKILL_md_開發規範與範本.md) 設計 YAML frontmatter（`name`、`description`、`license`、`compatibility`、`metadata`）、觸發邊界、最小權限護欄與雙重測試（冷啟動 + 髒資料壓力測試）。
4. **擴充與安全審查外部資源**：從 [05｜精選 Skill 資源庫與社群清單](./05_精選_Skill_資源庫與社群清單.md) 挑選官方 SDK／Cookbook 或社群技能，並逐項執行文末的「8 點安全檢核表」。

---

## 三、完整檔案對照表

| 檔案名稱 | 適用對象 | 核心內容摘要 | 相對連結 |
|---|---|---|---|
| **互動式導覽網頁** | 所有使用者 | 單檔離線網頁（支援深淺色主題、6 大分頁切換、終點句 Prompt／CLI／Starter 範本一鍵複製） | [開啟 `index.html`](./index.html) |
| **01｜快速入門與使用方法** | 首次接觸 Muse 的新手 | Muse Spark 與 Secure VM 架構、5 分鐘設定、五大介面、「終點句」四要素與實戰對照 | [01_Muse_快速入門與使用方法.md](./01_Muse_快速入門與使用方法.md) |
| **02｜連接器、權限與實戰情境** | 準備串接日常帳號者 | Gmail／行事曆／台灣在地夥伴／Remote MCP 設定、三層防護與人工審核原則、6 組實戰 Prompt | [02_連接器_權限與實戰情境範例.md](./02_連接器_權限與實戰情境範例.md) |
| **03｜Skill 安裝與使用教學** | 想重複套用 SOP 者 | `agentskills.io` 規格、`read_skill` 漸進式揭露、個人版 vs Muse Code 差異、3 種安裝法與除錯表 | [03_Muse_Skill_安裝與使用教學.md](./03_Muse_Skill_安裝與使用教學.md) |
| **04｜自製 `SKILL.md` 開發規範** | 流程自動化／開發者 | 資料夾結構、YAML frontmatter 欄位限制、五大內文設計原則、冷啟動與邊界測試法 | [04_自製_SKILL_md_開發規範與範本.md](./04_自製_SKILL_md_開發規範與範本.md) |
| **05｜精選 Skill 資源庫與清單** | 進階探索與團隊導入 | Meta 官方 SDK／文件、社群精選目錄、Muse Code 外掛、非官方歸檔風險說明與 8 點安全檢核 | [05_精選_Skill_資源庫與社群清單.md](./05_精選_Skill_資源庫與社群清單.md) |
| **06｜社群最新實戰與更新日誌** | 想掌握最新社群玩法者 | 彙整 X.com、小紅書、GitHub／實測部落格、YouTube／Reddit 最新實戰工作流與更新日誌 | [06_社群最新實戰與更新日誌.md](./06_社群最新實戰與更新日誌.md) |
| **社群動態資料檔** | 網站動態更新渲染 | 提供 `index.html`「🔥 社群最新動態」分頁讀取之結構化 JSON 更新資料 | [updates.json](./updates.json) |
| **Starter Skill 範本** | 立即實作與驗證 | 可直接貼入 Meta Muse 或放入 `.agents/skills/my-first-skill/` 測試的「會議紀錄與週報整理」範本 | [templates/my-first-skill/SKILL.md](./templates/my-first-skill/SKILL.md) |

---

## 四、快速開始檢核清單

在開始使用 Muse 代理與外部技能前，請逐項確認：

- [ ] **完成帳號與通知設定**：已登入 [`muse.ai`](https://muse.ai) 或「Muse from Meta」App，並開啟推播通知。
- [ ] **改採終點句指令**：指令明確包含「交付成果與格式、篩選條件、資料範圍／排除項、煞車確認點」。
- [ ] **落實連接器最小權限**：寄信、付款、對外發文或刪除等高風險動作一律維持「每次詢問（Always Ask）」，絕不在對話框輸入明文密碼或 API Key。
- [ ] **試用 Starter `SKILL.md`**：先以無關痛癢的測試筆記，驗證 [templates/my-first-skill/SKILL.md](./templates/my-first-skill/SKILL.md) 的輸出是否符合預期。
- [ ] **安裝外部 Skill 前先審查**：對任何第三方 GitHub 倉庫逐檔閱讀 `SKILL.md` 與附帶腳本，確認無不明外連或混淆指令後再載入。

---

## 五、`index.html` 開啟方式說明

`index.html` 為**純單檔離線互動導覽頁**（純 HTML + CSS + Vanilla JS，無任何外部 CDN 依賴，也不需要建置或啟動伺服器）：

1. **直接雙擊開啟**：在檔案總管中雙擊本資料夾內的 `index.html`（建議使用 **Google Chrome** 開啟）。
2. **透過 Google Chrome 開啟**：在網址列輸入本機 `file://` 路徑，或將 `index.html` 直接拖曳進 Google Chrome 分頁中即可瀏覽。
3. **終端機以 Google Chrome 開啟（Windows PowerShell）**：
   ```powershell
   & "C:\Program Files\Google\Chrome\Application\chrome.exe" ".\index.html"
   ```
4. **互動功能**：右上角可手動切換**淺色／深色主題**（預設自動跟隨系統 `prefers-color-scheme`），上方分頁可快速切換 6 大主題，並提供終點句 Prompt、Muse Code CLI 指令與 `templates/my-first-skill/SKILL.md` 全文的一鍵複製按鈕。
