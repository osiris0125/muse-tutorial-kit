# 03｜Meta Muse Skill 安裝與使用教學

> **本篇定位**：帶你了解 **Meta 個人 AI 代理 Muse（`muse.ai` / Muse Spark）** 與 **開發者終端代理 Muse Code（`dev.meta.ai`）** 如何透過標準 `SKILL.md` 擴充可重複使用的工作流程，包含 **3 種安裝方式**、日常呼叫技巧與常見除錯方法。
> （註：本教學包嚴格聚焦 Meta 的個人 AI 代理 Muse，與 MuseScore、Adobe Muse 或 Microsoft Muse 遊戲模型無關。）

---

## 一、什麼是 Muse Skill？與 Agent Skills 規格的關聯

在 Meta Muse 生態系中，**Skill（技能）** 不是傳統意義上的獨立 App 或二進位外掛，而是一份以純文字 Markdown 撰寫的「標準作業程序手冊（Playbook）」，核心檔案固定命名為 **`SKILL.md`**。

### 1. 遵循開放標準：`Agent Skills`（`agentskills.io`）
Muse 所採用的 `SKILL.md` 結構，與 Anthropic 推動並成為跨平台開放標準的 **[Agent Skills 規格](https://agentskills.io/specification)** 一致：
- **檔頭（YAML Frontmatter）**：以 `---` 包裹 `name`（技能識別碼）與 `description`（功能與觸發時機描述）。
- **內文（Markdown Body）**：以結構化文字定義適用邊界、逐步執行步驟（SOP）、工具依賴與輸出格式約束。
- **高度可移植性**：同一份 `SKILL.md` 不僅能給 Meta Muse 使用，也能在 Muse Code、Claude Code、Codex 等支援開放格式的代理間互通。

### 2. 核心運作機制：漸進式揭露（Progressive Disclosure）
為了避免一次把幾十個技能的長篇說明全部塞進對話框、浪費 Token 與干擾推理，Muse 採用**按需載入**機制：
1. **啟動索引階段**：代理只先讀取各技能 frontmatter 中的 `name` 與 `description` 摘要。
2. **觸發載入階段**：當你的提問符合某個技能的描述（或你主動指定呼叫），代理才會透過 `read_skill` 讀取該 `SKILL.md` 的完整指令並依步驟執行。

### 3. 重要差異釐清：個人版 Meta Muse vs. Muse Code CLI

在實際安裝之前，務必先區分 Meta Muse 生態系的兩種使用介面，兩者在 Skill 安裝流程上有明顯差異：

| 比較項目 | 個人版 Meta Muse（`muse.ai` 網頁／App） | 開發者終端代理 Muse Code（`dev.meta.ai` CLI） |
|---|---|---|
| **官方定位** | 雲端安全虛擬機（Secure VM）上的個人 AI 代理 | 本機終端機與 CI/CD 環境的程式開發代理 |
| **原生 Skill 商店 / UI** | **目前尚無**官方一鍵安裝按鈕或商店介面（僅支援對話自訂性格與記憶） | **原生完整支援** `muse skills` 指令集與實驗性 Plugin 系統 |
| **實際安裝方式** | 1. 對話中**直接貼上 `SKILL.md` 內容**<br>2. 貼上 GitHub 倉庫連結由 Muse 寫入雲端工作區 | 1. 執行 `muse skills install` / `import`<br>2. 直接放入 `.agents/skills/` 或 `~/.config/muse/skills/` |
| **工作區存放路徑** | `~/workspace/custom-skills/<skill-name>/SKILL.md`<br>或 `~/workspace/skills/<skill-name>/SKILL.md` | 專案級：`<repo>/.agents/skills/<skill-id>/SKILL.md`<br>全域級：`~/.config/muse/skills/`、`~/.agents/skills/` |

---

## 二、三種安裝方法（從新手到進階）

### 方法一：對話單次貼上安裝（One-Paste Install，個人版 Muse 最推薦）

這是最零門檻、也是目前社群目錄（如 [Awesome Muse Skills](https://github.com/aicodedecode/awesome-muse-skills) 與 [MuseSkills.dev](https://museskills.dev/)）最推薦的做法，完全不需要打開終端機：

1. **取得 `SKILL.md` 內容**：從自製範本或社群資源庫打開目標技能的 `SKILL.md` 原文，全選複製。
2. **貼入 Muse 對話視窗並附上明確意圖**：將整份內容貼給 Muse，並在前後加上一句引導語，例如：
   ```text
   請學習並記住以下這份技能（SKILL.md）。以後每當我請你「整理會議紀錄」或「產出週報」時，請自動套用這套流程與輸出格式：

   （在此貼上完整 SKILL.md 內容）
   ```
3. **驗證與微調**：Muse 讀取後會將規則納入該工作階段或長期記憶／工作區。建議立刻丟入一筆簡單測試資料（例如幾行零散筆記），確認它是否按 `SKILL.md` 的格式輸出。

---

### 方法二：貼上 GitHub 倉庫連結引導安裝（適合批次匯入多個技能）

部分社群倉庫專為 Meta Muse 的雲端安全虛擬機（Secure VM）設計了引導檔（例如 `SETUP.md` 與 `catalog.json`），最代表性的例子是 [TScadden/muse-skills](https://github.com/TScadden/muse-skills)。

1. **先自行人工審閱（必做）**：在把任何 GitHub 連結交給 Muse 前，先點開倉庫檢查 `SKILL.md` 與附帶的 `.py`／`.sh` 腳本，確認沒有隱藏的外部網路回傳、不明 `curl | sh` 指令或索取密碼的行為。
2. **將連結交給 Muse 執行安裝**：在對話中貼上經過審查的倉庫網址，並清楚指定範圍：
   ```text
   請先讀取這個倉庫的 SETUP.md 與 catalog.json（先不要執行任何腳本）：
   https://github.com/TScadden/muse-skills
   列出可用的技能清單讓我挑選，待我確認後再協助安裝到我的工作區，並說明需要哪些設定值。
   ```
3. **審核權限與拒絕不需要的自動更新**：若倉庫提供每日自動更新（`git pull`）排程，請依自身風險承受度決定是否啟用；較謹慎的做法是**指定固定 commit 或僅在手動確認後更新**，避免上游倉庫未來異動直接進入你的環境。

---

### 方法三：透過 Muse Code CLI 原生管理（適合工程師與本機環境）

如果你使用的是 Meta 官方終端代理 **[Muse Code](https://dev.meta.ai/docs/muse-code)**，你可以直接使用內建的 `muse skills` 指令完整管理技能生命週期：

1. **安裝 Muse Code CLI（若尚未安裝）**：
   - **Windows (PowerShell)**：
     ```powershell
     irm https://dev.meta.ai/install.ps1 | iex
     ```
   - **macOS / Linux**：
     ```bash
     curl -fsSL https://dev.meta.ai/install.sh | bash
     ```
   - 執行 `muse --version` 確認安裝完成，並在專案目錄中執行 `muse` 完成工作區信任（Trust workspace）與登入授權。

2. **驗證並安裝本機自製或下載的 Skill**：
   ```bash
   # 1. 先驗證資料夾與 SKILL.md 格式是否正確
   muse skills validate ./my-first-skill

   # 2. 安裝到個人全域目錄（~/.config/muse/skills/ 或 ~/.agents/skills/）
   muse skills install ./my-first-skill --scope user

   # 3. 或從既有的 Claude Code / Codex 技能目錄直接匯入
   muse skills import --from claude
   muse skills import --from codex
   ```

3. **檢視與啟用技能**：
   ```bash
   muse skills list                           # 列出所有來源的已載入技能
   muse skills inspect my-first-skill         # 查看特定技能詳情
   muse skills enable my-first-skill --scope project  # 在目前專案啟用
   ```

> **跨工具目錄相容性**：根據 [Muse Code 官方擴充文件](https://dev.meta.ai/docs/muse-code/extending)，Muse Code 除了掃描專案內的 `<repo>/.agents/skills/<skill-id>/SKILL.md` 與使用者目錄 `~/.config/muse/skills/`、`~/.agents/skills/` 外，預設也會自動讀取 `.claude/skills/` 與 `.codex/skills/`，大幅降低跨代理切換的整理成本。

---

## 三、日常對話呼叫方式

技能安裝或讓 Muse 記住後，日常使用不需要背誦複雜語法，主要有三種呼叫方式：

1. **自然語言意圖觸發（最常用）**
   直接說出符合該技能 `description` 語意的目標，Muse（及其背景 Skill Recall Observer）會自動辨識並載入對應流程：
   - 例如：「幫我把這段語音逐字稿整理成團隊週報。」
   - 例如：「用我們上次存的會議紀錄格式，把今天討論的待辦事項列出來。」

2. **明確點名技能名稱（精準強制呼叫）**
   當你同時擁有多個類似技能，或想確保 100% 依特定 SOP 執行時，直接在提示詞中點名：
   - 例如：「請套用 `my-first-skill` 的規則，幫我整理以下內容。」

3. **斜線指令呼叫（Muse Code 互動模式適用）**
   在 Muse Code 終端互動階段，內建與自訂技能支援以斜線呼叫，例如官方內建的：
   - `/plan`：將需求整理為完整、待你審核才動工的實作計畫
   - `/grill`：在動手前對設計或規劃進行壓力測試與邊界詰問
   - `/taste`：前端介面設計品質把關
   - `/migrate`：匯入 Claude Code 或 Codex 的記憶筆記與 MCP 伺服器設定

---

## 四、常見問題與除錯技巧

| 常見狀況 | 可能原因 | 解決方法 |
|---|---|---|
| **Muse 沒有照 Skill 的步驟執行，還是用一般聊天方式回覆** | 1. 新開對話視窗後未保留於長期記憶／工作區<br>2. 你的提問語句沒有命中 `description` 中的觸發條件 | 1. 在新對話明確提醒：「請套用你記住的 `<技能名稱>`」，或重新貼上 `SKILL.md` 摘要<br>2. 檢查並強化 YAML `description` 中的「何時使用（Use when...）」關鍵情境 |
| **Muse Code 找不到專案內的 `.agents/skills/`** | 1. 尚未授予該專案資料夾「工作區信任（Trust）」<br>2. `name` 與資料夾名稱不一致 | 1. 重新進入專案執行 `muse` 並確認信任該資料夾<br>2. 確認 `SKILL.md` 內的 `name:` 與外層資料夾名稱**大小寫完全相同**，並執行 `muse skills validate` |
| **執行 Skill 附帶的 Python 工具時報錯 `ModuleNotFoundError`** | 虛擬環境（`.venv`）未建立，或執行時呼叫了系統全域 Python | 檢查技能資料夾內的 `requirements.txt`，確認是否需要在獨立 `.venv` 中安裝相依套件後再執行 |
| **貼上連結後 Muse 無法讀取內容** | 貼的是私有倉庫網址、或是 GitHub 網頁版 HTML 而非 Raw 內容 | 若為公開倉庫請提供正確 repo URL 或 `raw.githubusercontent.com` 網址；若為私有內容，建議直接複製 `SKILL.md` 純文字貼入對話 |
| **Skill 突然出現異常行為或索取敏感資訊** | 誤用未經審查的第三方技能、或提示詞注入（Prompt Injection） | **立即中止核准任何寫入或外部發送動作**；審查 `SKILL.md` 與相關腳本，移除不明外連位址，並確保任何 API Key 皆未曾直接貼入對話 |

---

## 參考來源
- [Agent Skills Open Specification (`agentskills.io`)](https://agentskills.io/specification)
- [Meta Muse Code — Extending (Skills, Hooks, Plugins)](https://dev.meta.ai/docs/muse-code/extending)
- [Getting Started with Muse Skills (`aicodedecode/awesome-muse-skills`)](https://github.com/aicodedecode/awesome-muse-skills/blob/main/skills/getting-started-with-muse-skills/SKILL.md)
- [Everything Muse — Muse Code Guide (`iamaanahmad/everything-muse`)](https://github.com/iamaanahmad/everything-muse/blob/main/docs/07-muse-code.md)
- [TScadden/muse-skills — `SETUP.md`](https://github.com/TScadden/muse-skills/blob/main/SETUP.md)
