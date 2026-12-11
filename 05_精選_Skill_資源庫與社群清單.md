# 05｜精選 Meta Muse Skill 資源庫與社群清單

> **查核聲明**：本清單收錄之 GitHub 倉庫與網站皆經實際聯網核對存在（HTTP 200 回應並檢視專案說明），嚴格排除同名無關產品（MuseScore、Adobe Muse、Microsoft Muse）。除標註「Meta 官方」者外，其餘皆為獨立社群或第三方開源專案，使用任何外部腳本或連接器前請務必先審查原始碼與權限範圍。

---

## 一、Meta 官方資源與開發者文件

| 專案／網站名稱 | 連結 | 內容說明 |
|---|---|---|
| **Muse AI 官方網站** | [https://muse.ai/](https://muse.ai/) / [https://ai.meta.com/muse/](https://ai.meta.com/muse/) | Meta 個人 AI 代理 Muse 官方入口與產品介紹。 |
| **Muse Code 官方擴充文件** | [https://dev.meta.ai/docs/muse-code/extending](https://dev.meta.ai/docs/muse-code/extending) | 官方文件，詳述 Muse Code 的 `SKILL.md` 載入路徑、`muse skills` CLI 指令、Hooks、MCP 與實驗性 Plugin 機制。 |
| **meta-models / muse-code-sdk** | [https://github.com/meta-models/muse-code-sdk](https://github.com/meta-models/muse-code-sdk) | Meta 官方組織發布的 Muse Code 程式化控制 SDK 與文件（MIT 授權）。 |
| **meta-models / meta-model-cookbook** | [https://github.com/meta-models/meta-model-cookbook](https://github.com/meta-models/meta-model-cookbook) | Meta Model API（Muse Spark 等模型）開發食譜，含單代理、多代理編排與成本比較範例（MIT 授權）。 |
| **meta-models / legal-agent-workshop** | [https://github.com/meta-models/legal-agent-workshop](https://github.com/meta-models/legal-agent-workshop) | 官方工作坊範例，示範如何以 Muse Code 與 Muse Spark 建置法務代理（MIT 授權）。 |

---

## 二、精選社群 Skill 目錄與教學指南庫

| 資源名稱 | 連結 | 規模與特色 | 適合對象 |
|---|---|---|---|
| **Awesome Muse Skills** | [GitHub 倉庫](https://github.com/aicodedecode/awesome-muse-skills)<br>[線上搜尋目錄](https://aicodedecode.github.io/awesome-muse-skills/) | 收錄 **901 個原創技能（涵蓋 31 個分類）＋ 2,560 個經安全掃描的精選匯入技能**（MIT／原專案授權）。網頁支援全文搜尋與一鍵複製 `SKILL.md`，新手可從 `getting-started-with-muse-skills` 讀起。 | 個人版 Meta Muse 新手與重度使用者（最推薦起點） |
| **MuseSkills.dev** | [https://museskills.dev/](https://museskills.dev/) | 獨立社群網站，將各種工作流整理成開發與自動化、生產力、行銷創作、生活購物等分類，每項技能均提供完整原始碼與 **One-Paste 複製貼上安裝提示**。 | 喜歡圖形介面瀏覽並快速複製貼上的使用者 |
| **Everything Muse** | [https://github.com/iamaanahmad/everything-muse](https://github.com/iamaanahmad/everything-muse) | 結構最嚴謹的社群綜合指南（MIT 授權），涵蓋 Muse 基礎操作、資安隱私、Model API、Muse Code CLI、Poppy 協定、範例 `SKILL.md` 與嚴格的社群專案安全檢核表。 | 想全面掌握 Muse 生態與資安邊界的進階使用者 |
| **TScadden / muse-skills** | [https://github.com/TScadden/muse-skills](https://github.com/TScadden/muse-skills) | 約 35 個去識別化的實戰型技能（含 NASA EONET 自然災害查詢、openFDA 藥品查詢、空間清理、Blender、GSAP 動畫、多代理協作等），附帶 `SETUP.md` 與 `catalog.json`，可直接把連結貼給 Muse 引導安裝。 | 想直接讓 Muse 自動讀倉庫、一步步引導設定的人 |
| **Awesome Muse AI Skills** | [https://github.com/AdityaRaj2434/awesome-muse-ai-skills](https://github.com/AdityaRaj2434/awesome-muse-ai-skills) | 聚焦高槓桿創作與工程整合（影音製作、語音克隆、3D 互動網頁、系統稽核、寫作去 AI 味等），標明哪些為純 Playbook、哪些需搭配本機後端。 | 影音創作者、前端工程師與進階玩家 |

---

## 三、分類精選：連接器（Connectors）與特定功能技能

| 專案名稱 | 連結 | 功能與注意事項 |
|---|---|---|
| **Awesome Muse Connectors** | [https://github.com/Anil-matcha/awesome-muse-connectors](https://github.com/Anil-matcha/awesome-muse-connectors) | 收錄 150 個社群連接器技能與整合清單（MIT 授權），並依「官方能力 / 社群範本 / 實驗性」標註驗證狀態與權限分級。 |
| **jonathancruzate / muse-connectors** | [https://github.com/jonathancruzate/muse-connectors](https://github.com/jonathancruzate/muse-connectors) | 社群實務導向的自訂連接器範本集合。 |
| **kgmkm / muse-grok-x-search** | [https://github.com/kgmkm/muse-grok-x-search](https://github.com/kgmkm/muse-grok-x-search) | 放置於 `~/workspace/custom-skills/grok_x_search/`，讓 Muse 具備 X（Twitter）即時資訊搜尋能力。 |
| **sureshsankaran / github-muse-connector** | [https://github.com/sureshsankaran/github-muse-connector](https://github.com/sureshsankaran/github-muse-connector) | 透過 GitHub REST API 安全管理程式碼倉庫的工作區技能，強調以保險箱（Vault）管理 Token、不將密鑰寫入檔案。 |

---

## 四、Muse Code 開發者外掛與橋接工具

> 專為終端機版 **Muse Code** 設計的延伸清單，多屬早期實驗性社群專案，使用前建議先閱讀原始碼。

| 專案名稱 | 連結 | 用途說明 |
|---|---|---|
| **metacpp / awesome-muse-code** | [https://github.com/metacpp/awesome-muse-code](https://github.com/metacpp/awesome-muse-code) | 專注於 Muse Code 的技能、子代理、狀態列與 Plugin 資源彙整清單。 |
| **hypery11 / oh-my-musecode** | [https://github.com/hypery11/oh-my-musecode](https://github.com/hypery11/oh-my-musecode) | 針對 Muse Code 的生產力增強套件（含多組技能、斜線指令與 Hooks，附帶可反安裝紀錄）。 |
| **danny-hines / muse-code-bridge** | [https://github.com/danny-hines/muse-code-bridge](https://github.com/danny-hines/muse-code-bridge) | 本地 MCP 橋接器，讓 Codex、OpenCode 等其他開發代理能調用 Muse Code。 |

---

## 五、跨平台通用 Agent Skills 資源（相容 `SKILL.md` 格式）

因為 Meta Muse 與 Muse Code 採用開放的 `SKILL.md` 規格，以下主流 AI 廠商與開源社群的技能庫也能直接複製貼上，或透過 `muse skills import`／手動整理後使用：

- **Anthropic 官方 Agent Skills 參考庫**：[https://github.com/anthropics/skills](https://github.com/anthropics/skills)
- **Vercel Labs Skills CLI 與 Agent Skills**：[https://github.com/vercel-labs/skills](https://github.com/vercel-labs/skills) ／ [https://github.com/vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)
- **Google Gemini 官方 Skills**：[https://github.com/google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills)
- **OpenAI Codex 官方 Skills**：[https://github.com/openai/skills](https://github.com/openai/skills)

---

## 六、重要資安提醒：非官方歸檔與第三方客戶端

在搜尋 Meta Muse 資源時，你可能會遇到高星數的非官方快照或第三方客戶端工具，請務必清楚區分其性質與風險：

1. **運行環境快照歸檔（非一般擴充套件）**：
   - **`win4r/MuseAI-Skills`**：[https://github.com/win4r/MuseAI-Skills](https://github.com/win4r/MuseAI-Skills)
   - **真實性質說明**：此倉庫為 `muse.ai`（Hatch）運行環境與 68 個技能的**非官方快照存檔（Unofficial archive）**，檔案龐大（完整 LFS 約 2 GB）且**沒有統一的開源授權（MIT/Apache）**，亦無法獨立開機運行。它適合研究人員觀察個人 AI 代理架構參考，**不適合一般使用者直接當成外掛安裝**。
2. **第三方非官方客戶端／瀏覽器自動化工具**：
   - 如 [nikships/muse-cli](https://github.com/nikships/muse-cli)（讀取瀏覽器登入 Cookie 連線）、[andrew-babo/muse4ai](https://github.com/andrew-babo/muse4ai)（桌面端管理多個 Muse 帳號）、[duclm1x1/Muse-Chat-MCP](https://github.com/duclm1x1/Muse-Chat-MCP)（驅動已登入的 Chrome 瀏覽器）。
   - **風險提醒**：這類專案大多依賴非公開閘道或瀏覽器自動化，可能因官方改版隨時失效，且涉及帳號使用條款與憑證暴露風險。若有自動化或程式串接需求，**強烈建議優先採用 Meta 官方 Model API 或 Muse Code SDK**；若確需試用第三方工具，請使用獨立測試帳號並避免連結真實敏感服務。

---

## 七、安裝任何社群 Skill 前的 8 點安全檢核表

在貼上來路不明的 `SKILL.md` 或執行其中的腳本前，請快速核對以下項目：

1. **逐檔打開檢視**：讀完 `SKILL.md` 與資料夾內每支腳本，確認沒有隱藏的 `curl | sh`、編碼混淆指令或異常外連。
2. **檢查允許連線的主機**：腳本連線的 API 網域應合理且最小化，不應把你的對話或本機檔案回傳給未知伺服器。
3. **寫入動作必經確認**：凡涉及寄信、發文、刪檔、金流購買，必須要求人工審核把關。
4. **絕不硬寫密鑰**：不要將 API Key、Cookie 或密碼貼進 `SKILL.md` 或一般對話。
5. **唯讀優先原則**：第一次接上 Google／GitHub 等連接器時，先只開唯讀權限測試。
6. **鎖定版本／停用無條件自動更新**：參考他人倉庫時建議鎖定特定 commit，審核過再手動更新。
7. **檢視倉庫健康度**：留意最近更新日期、Issue 回報與授權條款（MIT / Apache-2.0 等）。
8. **先用假資料試跑**：第一次測試新技能時，先用無關痛癢的測試文本或測試帳號，確認輸出與行為紀錄（Activity Log）正常再投入日常工作。
