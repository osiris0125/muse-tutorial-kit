# 04｜自製 `SKILL.md` 開發規範與範本指南

> **本篇定位**：當你有一套反覆執行超過 3 次的工作流程（例如整理週報、審查 PR、發想行銷日曆或清洗資料），就適合將它封裝成標準 `SKILL.md`。本篇整理符合 **`agentskills.io` 開放規格** 與 **Meta Muse / Muse Code 實務慣例** 的完整開發規範。

---

## 一、Skill 資料夾標準結構

每個 Skill 必須擁有自己獨立的資料夾，最精簡的型態只需要一個 `SKILL.md`；若涉及腳本或參考文件，則可依需求擴充子目錄：

```text
my-first-skill/                 # 資料夾名稱必須與 YAML 中的 name 完全一致
├── SKILL.md                    # 【必填】技能定義檔（YAML frontmatter + Markdown SOP）
├── scripts/                    # 【選填】供代理呼叫的輔助腳本（Python / Shell 等）
├── references/                 # 【選填】過長的規範文件或對照表（避免主檔膨脹）
├── assets/                     # 【選填】輸出模板、範例檔或靜態素材
└── requirements.txt            # 【選填】若 scripts/ 需要額外 Python 套件時附上
```

### 對應擺放位置一覽
- **個人版 Meta Muse（`muse.ai` 雲端虛擬機）**：`~/workspace/custom-skills/<skill-name>/SKILL.md` 或直接將 `SKILL.md` 全文貼入對話。
- **Muse Code 專案共用（建議納入 Git 版控）**：`<repo>/.agents/skills/<skill-name>/SKILL.md`
- **Muse Code 個人全域共用**：`~/.config/muse/skills/<skill-name>/SKILL.md` 或 `~/.agents/skills/<skill-name>/SKILL.md`

---

## 二、YAML Frontmatter 欄位規範

`SKILL.md` 的最頂端必須以兩組三個連字號 `---` 包裹 YAML 設定區塊。以下是依據 [Agent Skills 官方規格（`agentskills.io`）](https://agentskills.io/specification) 的欄位定義與限制：

| 欄位名稱 | 是否必填 | 格式與字數限制 | 撰寫規範與用途說明 |
|---|---|---|---|
| **`name`** | **必填** | `1–64` 字元<br>僅限小寫英數 `a-z`、`0-9` 與連字號 `-` | **技能唯一識別碼**。不可包含空白、底線 `_`、大寫字母，不可用 `-` 開頭或結尾，也不可有連續 `--`。**必須與外層資料夾名稱完全一致**（例如 `my-first-skill`）。 |
| **`description`** | **必填** | `1–1024` 字元<br>不可為空 | **整份檔案最重要的欄位**。AI 代理會靠這段文字判斷「現在該不該啟動這個技能」。建議寫成 1–3 句：先講「做什麼」，再明確寫出「何時觸發（Use when...）」。 |
| **`license`** | 選填 | 字串 | 宣告授權條款，例如 `MIT` 或 `Apache-2.0`。 |
| **`compatibility`** | 選填 | 最多 `500` 字元 | 說明執行環境需求、需要的 CLI 工具、系統套件或網路存取條件（例如 `Requires git CLI` 或 `Pure text workflow, no external tools required.`）。 |
| **`metadata`** | 選填 | Key-Value 鍵值對 | 記錄作者、版本號或團隊歸屬（例如 `author: ops-team`、`version: "1.0.0"`）。 |
| **`allowed-tools`** | 選填（實驗性） | 空白分隔字串或清單 | 宣告技能預計會調用的工具清單；實際是否自動放行仍受宿主代理（如 Muse Code 沙盒與核准策略）嚴格管控，無法繞過系統安全邊界。 |
| **`category`** | 社群慣例 | 字串 | 如 `productivity`、`development`、`everyday-assistant`，方便於 [Awesome Muse Skills](https://github.com/aicodedecode/awesome-muse-skills) 等目錄分類檢索。 |

> **實務注意**：Meta 官方 `dev.meta.ai/docs/muse-code/extending` 文件目前著重於載入路徑與 CLI 指令，並未額外定義專屬於 Muse 的特殊 frontmatter 欄位。因此遵循上述 `agentskills.io` 標準欄位，並在寫完後執行 `muse skills validate ./<skill-name>` 檢查，是最穩妥的做法。

### Frontmatter 標準範例
```yaml
---
name: weekly-digest-organizer
description: 將零散的會議筆記、對話紀錄或工作項目整理為結構化繁體中文週報與行動清單。當使用者要求「整理會議紀錄」、「彙整本週進度」、「產出週報」時使用；不適用於單純翻譯或程式碼除錯。
license: MIT
compatibility: 純文字與對話工作流程，無須額外系統套件；若需匯入行事曆或郵件請先確認已授權對應連接器。
metadata:
  version: "1.0.0"
  language: zh-TW
---
```

---

## 三、內文架構五大核心設計原則

一份高品質的 `SKILL.md` 建議將篇幅控制在 **80～150 行**之間——長到足以穩定規範輸出，短到方便使用者直接複製貼入個人版 Muse 對話視窗。內文建議包含以下五個結構區塊：

### 1. 角色定位與總覽（Overview）
用 2–3 句話定義這個 Skill 解決什麼重複痛點，並提前揭露限制（例如：純文字整理不代發信件、缺乏資訊時應標註待補而非捏造）。

### 2. 觸發邊界（When to use / Do NOT use）
除了寫清楚「什麼時候該用」，更要明確寫出**排除條件（Do NOT use when）**，防止多個 Skill 互相搶觸發：
- **適用時機**：收到雜亂會議逐字稿、Slack/LINE 討論串、週報草稿。
- **不適用時機**：撰寫正式合約條文、程式碼 Review、或使用者只是想隨口問一個簡單問題。

### 3. 核心原則與工具／連接器依賴宣告（Core Rules & Dependencies）
- **資料真實性護欄**：明確規定「不可編造未提及的決策、日期、負責人或數據；缺少欄位一律標註 `[待確認]`」。
- **工具與連接器最小權限原則**：若流程會用到 Google Workspace（Gmail / Calendar / Drive）、GitHub 或網頁搜尋，必須明確標示為**唯讀讀取優先**；任何**寄信、發文、修改遠端資料、購買**等外部寫入動作，**必須要求停下來等待使用者人工確認**。
- **零機密鐵則**：嚴禁要求使用者把密碼、API Key、Token 寫進 `SKILL.md` 或貼入一般對話；若真需驗證，應引導使用 Muse 內建連接器（Settings → Connectors）或安全憑證流程。

### 4. 標準執行步驟（Practical Workflow / SOP）
用有編號的祈使句描述執行順序，並在關鍵節點加上「停損與提問條件」：
1. **盤點輸入**：辨識輸入資料類型（會議記錄／多日筆記／待辦清單），若缺少關鍵時間區間或輸出對象，**最多反問 1～2 個關鍵問題**或先以預設格式產出並標註假設。
2. **去蕪存菁與歸納**：抽出「已完成事項」、「關鍵決議」、「風險與卡關點」、「待辦行動項目（含負責人與期限）」。
3. **事實與推測分離**：將明確記錄的事實與 AI 協助補充的建議分開標示。
4. **自我檢查**：對照輸出約束確認沒有遺漏或虛構數字後，再輸出最終結果。

### 5. 輸出格式約束（Output Contract）
直接給出 **Markdown 固定模板**（包含標題層級、表格欄位、項目符號規範），讓代理每次產出的結構都高度一致，方便使用者直接轉貼到 Notion、Email 或 Google Docs。

---

## 四、測試與迭代方法

寫完 `SKILL.md` 後，建議依照以下四步驟進行驗證再正式上線或分享：

1. **靜態格式驗證**：
   - 若使用 Muse Code，執行：`muse skills validate ./<skill-name>`，確認 YAML 語法正確、`name` 與資料夾名稱一致且長度未超標。
   - 人工目視檢查：確認內文沒有任何個人真實姓名、Email、內部網址或測試用金鑰。
2. **空白對話冷啟動測試（Cold-start Test）**：
   - 在個人版 Muse 開一個**全新對話**，只貼上你的 `SKILL.md` 加上一句：「請用這個技能幫我處理以下內容」，不要額外口頭補充背景知識。
   - 觀察代理是否會問出多餘問題，或漏掉哪個步驟——**代理每多問一個原本能寫清楚的細節，就代表你的 `SKILL.md` 還少寫一句規則**。
3. **邊界與缺失資料壓力測試**：
   - 刻意給一份「沒有寫負責人、沒有寫截止日、而且部分內容模糊」的髒資料測試。
   - 檢查代理是否遵守護欄標註 `[待確認]`，而不是自作主張幫你編造人名或日期。
4. **最小化迭代（Keep it Lean）**：
   - 若發現流程太龐大、涵蓋太多不相關任務（例如把「會議整理」和「自動寄行銷信」混在一起），請果斷拆分為兩個單一職責的小 Skill，維持組合彈性。

---

## 參考來源
- [Agent Skills Specification (`agentskills.io`)](https://agentskills.io/specification)
- [Meta Muse Code — Extending](https://dev.meta.ai/docs/muse-code/extending)
- [Anil-matcha/awesome-muse-connectors — Evaluation Checklist](https://github.com/Anil-matcha/awesome-muse-connectors)
- [aicodedecode/awesome-muse-skills — `getting-started-with-muse-skills`](https://github.com/aicodedecode/awesome-muse-skills/blob/main/skills/getting-started-with-muse-skills/SKILL.md)
