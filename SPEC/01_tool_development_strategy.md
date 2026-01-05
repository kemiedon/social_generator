# ContentForge - 工具開發策略計劃書（1 個月 MVP）

**版本**：v3.0（EEAT 導向 + 多平台 + 圖片生成）
**對象**：開發者、GitHub Copilot Agent、未來協作夥伴

---

## 1. 專案定位與 MVP 目標

### 1.1 工具定位

**ContentForge = EEAT 部落格優先＋社群延伸＋圖片生成＋一鍵發佈工具**

- **使用者**：3 位內部內容編輯 / 開發者
- **場景**：每月 12–30 篇深度內容，從 Blog 擴散到社群
- **核心策略**：Blog First（EEAT 框架）→ 社群延伸（引流回 Blog）
- **內容長度策略**：
  - **一般文章**：2,000–2,500 字（多數教學 / 心法）
  - **深度專題**：2,500–3,500 字（完整指南、案例匯總）
  - **快速筆記**：1,000–1,500 字（輕量級內容）
- **AI 模型策略**：
  - **文字生成**：GPT-4o（主力）
  - **圖片生成**：Gemini Imagen 3（1080x1080）
  - Gemini 文字模型作為未來備援（本 MVP 不實作）

### 1.2 EEAT 框架核心

**EEAT = Experience + Expertise + Authoritativeness + Trustworthiness**

```
部落格文章（EEAT 100%）
  ├─ Experience：真實故事、具體案例、數據
  ├─ Expertise：理論引用、深度分析、方法論
  ├─ Authoritativeness：作者簡介、背景展示
  └─ Trustworthiness：來源清楚、承認局限、更新日期

↓ 拆解延伸

社群平台（部分 EEAT + 導流）
  ├─ Facebook：AAIDA 框架（Experience + Expertise 部分）
  ├─ Instagram：Reels + 輪播（Experience 為主 + 視覺化）
  └─ Threads：SCQA 串文（Experience + 對話感）

↓ 引導回

部落格（完整 EEAT）+ 持續優化
```

### 1.3 1 個月 MVP 總目標

> 在 4 週內完成一個 **可實際上線使用** 的版本，讓 3 位內部使用者可以用它完成真實內容產出。

MVP 完成標準：

- **文章生成**：使用者從「主題 + 作者選擇」出發，經過 **7 個固定 Step**，產出：
  - 1 篇符合 EEAT 的 Blog 文章（2,000–3,500 字）
  - Facebook 長文貼文（800–1,200 字，AAIDA 框架）
  - Instagram Reels 腳本 + 輪播貼文文案
  - Threads 串文（4–6 則，SCQA 框架）
  - 所有平台配圖（1080x1080，AI 生成）
- **發佈功能**：
  - Blog：呼叫自有網站 API 發佈
  - Facebook：粉絲專頁貼文 + 圖片（Meta Graph API）
  - Instagram：生成 Reels 腳本 + 輪播文案（手動發佈，提供內容下載）
  - Threads：生成串文 + 3 張拼圖（手動發佈，提供內容下載）
- **圖片生成**：使用 Gemini Pro Image Preview (`gemini-3-pro-image-preview`)，全部 1080x1080
- **語言要求**：文章使用高中生可理解的語言，程式碼使用國中生可理解的架構
- **監控**：
  - 每篇文章的 token / 成本有記錄
  - 可看本月總成本與每篇成本
  - 成本包含文字生成 + 圖片生成
- **Agent 協作**：整個專案有清楚的 spec 結構，方便 GitHub Copilot Agent 依段落接任務實作

---

## 2. 核心功能（MVP 範圍）

> 本段所有功能，都預期在 1 個月內完成 **可用版本**。

### 2.1 完整工作流程（7-Step）

**目標**：讓使用者從零開始，完成符合 EEAT 的 Blog 文章 + 所有平台內容 + 配圖，並可一鍵發佈。

```
Step 1: 初始輸入表單
  ├─ 主題
  ├─ 目標客群
  ├─ 核心關鍵字
  ├─ 作者選擇（3 選 1）
  ├─ Threads 風格選擇（3 選 1）
  └─ 針對主題的觀點與經驗

Step 2: AI 協助澄清需求（找痛點）
  ├─ 固定 3-5 個問題
  ├─ 生成「文章目標檔案（goal profile）」
  └─ 包含 EEAT 四層的設計建議

Step 3: 生成 4 組標題候選
  ├─ 根據 SEO 最佳實踐
  ├─ 融入關鍵字 + 痛點
  └─ 使用者選擇或手動編輯

Step 4: 生成完整 Blog 文章
  ├─ 依 EEAT 框架自動生成大綱
  ├─ 生成 2,000–3,500 字完整文章
  ├─ 包含：經驗故事 + 專業知識 + 作者權威 + 可信來源
  └─ Markdown 編輯器 + 預覽

Step 5: 預覽 & 編輯 Blog 文章
  ├─ 字數統計 + 閱讀時間
  ├─ EEAT 檢查清單提示
  ├─ 使用者可編輯微調
  └─ 確認後進入Step 6

Step 6: 生成各平台內容
  ├─ Facebook：AAIDA 長文貼文（800–1,200 字）
  ├─ Instagram：Reels 腳本（30-45秒）+ 輪播貼文文案（7 張圖）
  └─ Threads：SCQA 串文（4–6 則）+ 三張拼圖設計

Step 7: 生成配圖 & 預覽發佈
  ├─ 根據各平台內容生成圖片 Prompt
  ├─ 使用 Gemini Pro Image Preview (gemini-3-pro-image-preview) 生成：
  │   ├─ Blog 封面圖（1080x1080）
  │   ├─ Facebook 配圖（1080x1080）
  │   ├─ Instagram 輪播圖（7張 1080x1080）
  │   └─ Threads 三拼圖（3張可拼接的 1080x1080）
  ├─ 統一預覽：文章 + 各平台貼文 + 配圖
  ├─ 使用者可編輯或重新生成
  └─ 一鍵發佈 / 下載內容
```

---

### 2.2 Step 1：初始輸入表單

#### 輸入欄位

1. **主題**（必填）

   - 短句描述，例如：「TypeScript 大型專案架構設計」

2. **目標客群**（必填）

   - 描述讀者背景，例如：「3-5 年經驗的前端工程師」

3. **核心關鍵字**（必填，可多個）

   - 例如：TypeScript, 架構設計, 依賴注入, 最佳實踐

4. **作者選擇**（必填，3 選 1）

   - Alex Chen（技術專家型）
   - Kemie Lin（教學親和型）
   - Chris Wang（實戰分享型）
   - 詳見：`00_author_profiles.md`

5. **Threads 風格選擇**（必填，3 選 1）

   - 粗體標記（bold_emphasis）
   - 結構化排版（structured_layout）
   - 問答式引導（question_driven）

6. **針對主題的觀點與經驗**（必填，文字框）

   - 使用者描述自己對這個主題的獨特觀點或實戰經驗
   - 例如：「我在 5 個專案中發現，依賴注入能減少 50% 的重構成本」

#### 行為

- 前端收集所有輸入
- 驗證必填欄位
- 儲存到 `Article` 初始記錄
- 進入 Step 2

#### Deliverables

- **後端**：
  - `POST /api/articles`（建立初始記錄）
  - `PUT /api/articles/:id/step1`（更新 Step 1 資料）
- **前端**：
  - Step1 表單元件（所有欄位）
  - 作者選擇 UI（含預覽）
  - Threads 風格選擇 UI
- **資料庫**：
  - `Article.topic`
  - `Article.targetAudience`
  - `Article.keywords` (JSON 陣列)
  - `Article.authorProfile`（作者 ID）
  - `Article.threadsStyle`
  - `Article.userViewpoint`（觀點與經驗）

---

### 2.3 Step 2：AI 協助澄清需求（找痛點）

#### 目的

產生一份「文章目標檔案（goal profile）」，包含：

- 核心問題與痛點
- EEAT 四層的具體建議
- 文章結構與深度規劃

#### 互動方式

前端呈現固定 3-5 個問題：

1. **這篇文章想解決的核心問題是什麼？**

   - 範例：讀者目前遇到什麼困難？為什麼需要這篇文章？

2. **目標讀者目前面臨什麼痛點？**

   - 範例：他們嘗試過什麼方法但失敗了？

3. **你的獨特觀點 / 實戰經驗是什麼？**

   - 範例：你跟別人的解法有什麼不同？為什麼你的方法更有效？

4. **期望的寫作風格與語氣？**（已由作者選擇決定，此處確認）

   - 範例：技術專家型、親和教學型、實戰分享型

5. **文章深度等級？**

   - short（1,000–1,500 字）：快速筆記、工具介紹
   - standard（1,500–2,500 字）：一般教學、心法分享
   - deep（2,500–3,500 字）：深度專題、完整指南

#### 行為

- 使用者填完問題 → 呼叫 GPT-4o → 生成 goal profile（JSON）
- goal profile 包含：
  - EEAT 四層的具體內容建議
  - 預期的文章結構（Experience 幾個案例、Expertise 引用哪些理論、Authoritativeness 如何展示、Trustworthiness 需要哪些來源）
  - 文章深度規劃（H2/H3 數量、案例數量、字數範圍）

#### 資料

```json
{
  "goal": "用一句話總結這篇文章想解決的核心問題",
  "audience": "具體描述目標讀者與當前痛點",
  "core_message": "用 2–3 句整理文章最重要的觀點",
  "depth": {
    "level": "short | standard | deep",
    "expected_word_count_range": "1000–1500 / 1500–2500 / 2500–3500"
  },
  "eeat_plan": {
    "experience": {
      "num_stories": 3,
      "story_types": ["個人經驗", "團隊案例", "數據對比"]
    },
    "expertise": {
      "num_theories": 2,
      "suggested_sources": ["Carol Dweck 成長型思維", "教育心理學研究"]
    },
    "authoritativeness": {
      "author_intro_length": "100-150字",
      "mentions_in_content": 2
    },
    "trustworthiness": {
      "num_citations": 3,
      "acknowledge_limitations": true,
      "last_updated_note": true
    }
  },
  "structure_plan": {
    "h2_count": 6,
    "h3_per_h2": 3,
    "code_examples": true
  }
}
```

#### Deliverables

- **後端**：
  - `POST /api/articles/:id/step2/generate-profile`
- **前端**：
  - Step2 問卷表單（3-5 題）
  - Goal profile 預覽卡片（含 EEAT 規劃）
- **資料庫**：
  - `Article.clarificationData`（JSON）
  - `Article.depthLevel`
  - `Article.targetWordCount`

---

### 2.4 Step 3：生成 4 組標題候選

#### 輸入

- Step 1 的主題、關鍵字、目標客群
- Step 2 的 goal profile（核心問題、痛點）

#### 行為

- 呼叫 GPT-4o，根據 SEO 最佳實踐生成 4 組標題
- 標題要求：

  - 25–60 字
  - 關鍵字出現在前 1/3 位置
  - 點出痛點或承諾收穫
  - 適合台灣正體中文讀者

- 使用者可：

  - 從 4 個中選 1 個作為「定稿標題」
  - 手動編輯定稿標題文本
  - 按「重新生成」再要一輪候選

#### 資料

- `Article.title`：定稿標題
- `Article.titleSuggestions`：最後一輪候選（JSON 陣列，4 個）

#### Deliverables

- **後端**：
  - `POST /api/articles/:id/step3/generate-titles`
  - `PUT /api/articles/:id/step3/select-title`
- **前端**：
  - 標題候選列表（Radio 選擇）
  - 標題編輯器
  - 重新生成按鈕
- **資料庫**：
  - `Article.title`
  - `Article.titleSuggestions`

---

### 2.5 Step 4：生成完整 Blog 文章

#### 輸入

- Step 1：作者選擇、主題、關鍵字
- Step 2：goal profile（含 EEAT 規劃）
- Step 3：定稿標題

#### 行為

- 呼叫 GPT-4o，**依 EEAT 框架**生成完整文章：
  - 自動生成結構大綱（H2/H3）
  - 生成 2,000–3,500 字 Markdown 文章
  - **語言要求**：使用高中生可理解的語言，程式碼使用國中生可理解的架構
  - **必須包含 EEAT 四層**：
    - **Experience**：至少 3 個真實故事 / 案例 / 數據
    - **Expertise**：至少 2 個理論引用 / 研究來源
    - **Authoritativeness**：作者簡介 100-150 字 + 文中自然提到背景 2-3 次
    - **Trustworthiness**：所有數據有來源、承認局限性、標記更新日期
- 文章結構範例：

```markdown
# {標題}

**作者**：{作者名稱}  
**發布日期**：2025-12-23  
**最後更新**：2025-12-23

---

## 作者簡介

{100-150 字作者背景、經驗年限、專業領域}

---

## 為什麼 {痛點}？

【Experience】個人觀察 + 真實案例
【Expertise】引用理論解釋原因

## {核心觀點 1}

【Experience】我做了什麼
【Expertise】為什麼有效
【Actionable】你可以怎麼做

## {核心觀點 2}

【Experience】團隊案例
【Expertise】方法論支撐
【Actionable】具體步驟

## {核心觀點 3}

【Experience】數據對比
【Expertise】研究引用
【Actionable】工具推薦

## 應對常見疑慮

【Trustworthiness】Q&A + 承認局限性

## 總結

【Experience + Trustworthiness】回到個人故事 + 邀請互動

---

## 參考來源

1. [來源 1](連結)
2. [來源 2](連結)

**最後更新日期**：2025-12-23
```

#### Deliverables

- **後端**：
  - `POST /api/articles/:id/step4/generate-article`
- **前端**：
  - Step4 文章生成中的載入動畫
  - 自動進入 Step 5 預覽畫面
- **資料庫**：
  - `Article.outline`（自動生成的大綱）
  - `Article.content`（完整文章）
  - `Article.contentWordCount`

---

### 2.6 Step 5：預覽 & 編輯 Blog 文章

#### 功能

- **Markdown 編輯器**（CodeMirror + 即時預覽）
- **字數統計**：
  - 當前字數 / 目標字數範圍
  - 視覺進度條
  - 閱讀時間估算（每分鐘 200-250 字）
- **EEAT 檢查清單**（自動檢測並提示）：
  - ✅ Experience：是否有至少 3 個具體案例？
  - ✅ Expertise：是否有至少 2 個理論引用？
  - ✅ Authoritativeness：作者簡介是否完整？
  - ✅ Trustworthiness：是否有參考來源？是否有更新日期？
- **使用者可編輯**：直接在編輯器中修改
- **確認後進入 Step 6**

#### Deliverables

- **後端**：
  - `PUT /api/articles/:id/step5/update-content`
- **前端**：
  - Markdown 編輯器 + 預覽（Split View）
  - 字數統計組件
  - EEAT 檢查清單組件
  - 「確認，進入下一步」按鈕
- **資料庫**：
  - `Article.content`（更新後的內容）
  - `Article.contentWordCount`
  - `Article.eeatChecklist`（JSON，檢查結果）

---

### 2.7 Step 6：生成各平台內容

#### 輸入

- Step 4/5 的完整 Blog 文章
- Step 1 的 Threads 風格選擇

#### 行為

呼叫 GPT-4o，**根據 Blog 文章延伸生成**各平台內容：

##### 6.1 Facebook 貼文（AAIDA 框架）

```
【長度】：800–1,200 字
【框架】：
- Attention（第 1-2 段）：用痛點情境開頭
- Agreement（第 3-4 段）：認同讀者的擔憂
- Interest（第 5-8 段）：分享核心觀點 + 故事
- Desire（第 9-12 段）：提出解法或方法
- Action（第 13-15 段）：邀請討論 + 附 Blog 連結

【重點】：
- 包含 Experience（故事）+ Expertise（簡化理論）
- 導流文案清楚：「完整文章在我的部落格」
- 最後一段是 CTA：「你怎麼看？歡迎留言 👇」
```

##### 6.2 Instagram Reels 腳本

```
【長度】：30-45 秒
【框架】：BAB（Before-After-Bridge）
- Scene 1（0-10秒）：Before - 痛點情境
- Scene 2（10-20秒）：轉折 - 但有另一個視角
- Scene 3（20-40秒）：After - 解法的效果
- Scene 4（40-45秒）：CTA - 「想知道怎麼做？Bio 有完整文章」

【輸出】：
{
  "scenes": [
    {
      "duration": "0-10秒",
      "visual": "畫面描述",
      "text_overlay": "螢幕文字",
      "voiceover": "旁白文字"
    },
    ...
  ],
  "caption": "IG Caption 文案（PAS 框架，200-300 字）",
  "hashtags": ["#標籤1", "#標籤2"]
}
```

##### 6.3 Instagram 輪播貼文

```
【張數】：7 張
【內容】：
- 圖 1：標題圖（大標 + 副標）
- 圖 2：問題 / 痛點描述
- 圖 3-5：核心觀點 / 方法（每張 1 個重點）
- 圖 6：總結 / 視覺化數據
- 圖 7：CTA（「想看完整？點連結」）

【輸出】：
{
  "slides": [
    {
      "slide_number": 1,
      "title": "主標題",
      "subtitle": "副標",
      "content": "40-60 字說明"
    },
    ...
  ],
  "caption": "輪播 Caption（150-200 字）",
  "hashtags": ["#標籤1", "#標籤2"]
}
```

##### 6.4 Threads 串文（SCQA 框架）

```
【則數】：4-6 則
【框架】：
- 第 1 則：S + C（情境 + 矛盾）
- 第 2 則：C 深化（問題為什麼嚴重）
- 第 3 則：Q（提出關鍵問題）
- 第 4-5 則：A（回答 + 方法）
- 第 6 則：結尾 + CTA（邀請互動 + Blog 連結）

【風格】：根據使用者選擇的 Threads 風格
- bold_emphasis：用 **粗體** 標記關鍵句
- structured_layout：短句 + 空行製造呼吸感
- question_driven：問答式引導

【輸出】：
{
  "style": "bold_emphasis | structured_layout | question_driven",
  "posts": [
    "第 1 則內容",
    "第 2 則內容",
    ...
  ]
}
```

#### 資料

```json
{
  "blog": {
    "content": "完整 Markdown 文章",
    "excerpt": "150 字摘要（SEO meta）"
  },
  "facebook": {
    "content": "800-1200 字 AAIDA 貼文"
  },
  "instagram": {
    "reels": {
      "scenes": [...],
      "caption": "...",
      "hashtags": [...]
    },
    "carousel": {
      "slides": [...],
      "caption": "...",
      "hashtags": [...]
    }
  },
  "threads": {
    "style": "...",
    "posts": [...]
  }
}
```

#### Deliverables

- **後端**：
  - `POST /api/articles/:id/step6/generate-platforms`
- **前端**：
  - Step6 各平台內容預覽（分頁 UI）
  - FB Tab / IG Reels Tab / IG 輪播 Tab / Threads Tab
  - 每個 Tab 可編輯內容
- **資料庫**：
  - `Article.multiPlatformContent`（JSON，所有平台內容）

---

### 2.8 Step 7：生成配圖 & 預覽發佈

#### 7.1 生成圖片 Prompt

- 根據各平台內容，自動生成圖片 Prompt
- Prompt 設計原則：
  - 視覺化文章核心觀點
  - 符合各平台風格（專業 / 親和 / 視覺化）
  - 避免文字過多（AI 生成文字效果差）
  - 色彩明亮、對比清楚

#### 7.2 呼叫 Gemini Pro Image Preview 生成圖片

使用模型：`gemini-3-pro-image-preview`

生成以下圖片（全部 1080x1080）：

1. **Blog 封面圖**：1 張

   - 視覺化文章主題
   - 專業風格

2. **Facebook 配圖**：1 張

   - 突出核心觀點
   - 親和風格

3. **Instagram 輪播圖**：7 張

   - 對應 7 張輪播內容
   - 視覺一致性

4. **Threads 三拼圖**：3 張

   - 可橫向拼接成一張大圖
   - 視覺連貫性

#### 7.3 統一預覽

前端呈現完整預覽：

```
【部落格】
- 標題
- 封面圖（1080x1080）
- 完整文章內容（Markdown 預覽）
- 字數 / 閱讀時間

【Facebook】
- 貼文文字（800-1200 字）
- 配圖（1080x1080）

【Instagram Reels】
- Reels 腳本（分場景）
- Caption
- Hashtags

【Instagram 輪播】
- 7 張圖片預覽（縮圖）
- Caption
- Hashtags

【Threads】
- 4-6 則串文
- 3 張拼圖（可預覽拼接效果）
```

#### 7.4 使用者可操作

- **編輯文字**：所有文字內容可再次編輯
- **重新生成圖片**：單張或全部重新生成
- **下載內容**：
  - 下載所有圖片（ZIP）
  - 下載各平台文字內容（TXT）
- **一鍵發佈**：
  - Blog：呼叫自有網站 API 發佈
  - Facebook：呼叫 Meta Graph API 發佈貼文 + 圖片
  - IG / Threads：提供「複製內容」+ 「下載圖片」功能

#### Deliverables

- **後端**：
  - `POST /api/articles/:id/step7/generate-images`
  - `POST /api/publish/blog`（發佈到自有網站）
  - `POST /api/publish/facebook`（發佈到 FB）
  - `GET /api/articles/:id/download`（打包下載）
- **前端**：
  - Step7 統一預覽介面
  - 分頁顯示各平台內容
  - 圖片預覽 + 編輯功能
  - 發佈按鈕 + 下載按鈕
- **資料庫**：
  - `Article.images`（JSON，所有圖片 URL）
  - `Article.imagePrompts`（JSON，所有圖片 Prompt）
  - `Article.publishLogs`（發佈記錄）

---

## 3. 平台整合需求

### 3.1 Blog（自有網站）

#### 發佈方式

- 呼叫自有網站 API

#### 需要提供的資訊

- **API Endpoint**：`POST /api/blog/posts`
- **認證方式**：API Key（存在使用者設定）
- **請求體範例**：

```json
{
  "title": "文章標題",
  "content": "Markdown 內容",
  "excerpt": "150 字摘要",
  "featured_image": "封面圖 URL",
  "author_id": "作者 ID",
  "status": "published",
  "published_at": "2025-12-23T10:00:00Z"
}
```

- **回應範例**：

```json
{
  "success": true,
  "post_id": "123",
  "url": "https://yourblog.com/posts/article-slug"
}
```

---

### 3.2 Facebook（粉絲專頁）

#### 發佈方式

- Meta Graph API：`POST /{page-id}/photos`

#### 需要提供的資訊

- **Page Access Token**（長期 Token）
- **Page ID**

#### API 流程

1. 上傳圖片：`POST /{page-id}/photos`
   ```json
   {
     "url": "圖片 URL",
     "caption": "FB 貼文文字（800-1200 字）",
     "published": true
   }
   ```
2. 取得貼文 URL：從回應中取得 `post_id` 和 URL

---

### 3.3 Instagram（Reels + 輪播）

#### 現況

- MVP 階段：**只生成內容，不實作自動發佈**
- 提供功能：
  - 複製 Reels 腳本
  - 複製 Caption
  - 下載輪播圖片（7 張 ZIP）
  - 使用者手動到 IG 發佈

#### 未來擴充（需要的資訊）

- **Instagram Business Account ID**
- **Page Access Token**（連結 FB 粉絲專頁）
- **API**：Instagram Graph API - Content Publishing
  - Reels：`POST /{ig-user-id}/media`（video）
  - 輪播：`POST /{ig-user-id}/media`（carousel）

---

### 3.4 Threads

#### 現況

- Threads **目前沒有官方 API**
- MVP 階段：**只生成內容，不實作發佈**
- 提供功能：
  - 複製 4-6 則串文（含序號）
  - 下載 3 張拼圖（ZIP）
  - 使用者手動到 Threads 發佈

#### 未來擴充

- 等 Threads 官方 API 推出後再實作自動發佈

---

## 4. 成本監控

### 4.1 成本計算

- **文字生成**：GPT-4o Token 計費

  - Step 3：標題生成（~350 tokens）
  - Step 4：文章生成（~5,300 tokens）
  - Step 6：各平台內容生成（~4,700 tokens）

- **圖片生成**：Gemini Imagen 3 計費

  - 每張圖片成本（需查詢 Google 最新定價）
  - 總計：12 張圖片（Blog 1 + FB 1 + IG 輪播 7 + Threads 3）

### 4.2 記錄內容

- 每個 API 呼叫記錄：

  - Step 編號
  - Model 名稱
  - Input / Output Tokens
  - 成本（USD）
  - 時間戳記

- 每篇文章總成本：

  - 文字生成成本
  - 圖片生成成本
  - 總計成本

---

**下一步**：更新 `02_platform_prompts.md` 和 `03_spec.md`
