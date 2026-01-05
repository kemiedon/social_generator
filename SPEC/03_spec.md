# ContentForge - 技術規格書 v3.0（EEAT 導向 + 多平台 + 圖片生成）

**版本**：v3.0
**日期**：2025-12-23
**面向**：開發者 / GitHub Copilot Agent
**重大變更**：整合 EEAT 框架、作者語氣系統、圖片生成（Gemini Imagen 3）、多平台支援（Blog + FB + IG + Threads）

---

## 目錄

1. [架構概述](#1-架構概述)
2. [技術棧](#2-技術棧)
3. [資料庫設計（Prisma Schema）](#3-資料庫設計prisma-schema)
4. [API 規格](#4-api-規格)
5. [前端元件清單](#5-前端元件清單)
6. [後端服務清單](#6-後端服務清單)
7. [圖片生成服務](#7-圖片生成服務)
8. [平台整合 API](#8-平台整合-api)
9. [部署架構](#9-部署架構)
10. [環境配置](#10-環境配置)

---

## 1. 架構概述

### 1.1 系統整體架構（v3.0）

```
┌─────────────────────────────────────────────┐
│ Client Layer                                │
│ (React 18 + TypeScript + TailwindCSS)       │
│ - 7-Step 工作流                              │
│ - 作者選擇 UI                                │
│ - EEAT 檢查清單                              │
│ - 多平台內容預覽（Blog + FB + IG + Threads）│
│ - 圖片預覽與編輯                             │
│ - 成本監控儀表板                             │
└────────────────┬────────────────────────────┘
                 │ HTTP/WebSocket
┌────────────────▼────────────────────────────┐
│ API Layer                                   │
│ (Express.js + TypeScript)                   │
│ - RESTful API（7-Step Endpoints）           │
│ - WebSocket Server (Socket.io)              │
│ - 認證中間件 (JWT)                           │
│ - 速率限制                                   │
└────────────────┬────────────────────────────┘
                 │
┌────────────────▼────────────────────────────┐
│ Business Logic Layer                        │
│ - GPT-4o Service（文字生成）                │
│ - Gemini Imagen 3 Service（圖片生成）       │
│ - EEAT Validation Service                   │
│ - Multi-Platform Content Service            │
│ - Publishing Service (Blog + FB)            │
│ - Instagram Content Generator (無發佈)      │
│ - Threads Content Generator (無發佈)        │
│ - Cost Tracking Service                     │
└────────────────┬────────────────────────────┘
                 │
┌────────────────▼────────────────────────────┐
│ External Services Layer                     │
│ - OpenAI API (GPT-4o)                       │
│ - Google Gemini API (Imagen 3)              │
│ - Meta Graph API (FB 發佈 + IG 發佈)        │
│ - Self-hosted Blog API                      │
└─────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────┐
│ Data Layer                                  │
│ - PostgreSQL (Primary DB)                   │
│ - Redis (Caching & Queues)                  │
│ - Prisma ORM                                │
│ - Bull Queue (Job Processing)               │
│ - File Storage（圖片暫存）                   │
└─────────────────────────────────────────────┘
```

### 1.2 資料流（v3.0 - 7-Step）

**文章生成流程**

```
Step 1: 初始輸入表單
  ├─ 主題、目標客群、關鍵字
  ├─ 作者選擇（3 選 1）
  ├─ Threads 風格選擇（3 選 1）
  └─ 使用者觀點與經驗

Step 2: AI 澄清需求
  ├─ 固定 3-5 個問題
  ├─ 生成 goal profile（含 EEAT 規劃）
  └─ 選擇深度等級（short/standard/deep）

Step 3: 生成 4 組標題
  ├─ 根據 SEO 最佳實踐
  └─ 使用者選擇或手動編輯

Step 4: 生成完整 Blog 文章
  ├─ 依 EEAT 框架生成 2,000–3,500 字文章
  └─ 包含：Experience + Expertise + Authoritativeness + Trustworthiness

Step 5: 預覽 & 編輯 Blog
  ├─ Markdown 編輯器 + 預覽
  ├─ 字數統計 + EEAT 檢查清單
  └─ 使用者微調

Step 6: 生成各平台內容
  ├─ Facebook（AAIDA 框架，800-1,200 字）
  ├─ Instagram Reels（BAB 框架，30-45 秒腳本）
  ├─ Instagram 輪播（7 張圖架構）
  └─ Threads（SCQA 框架，4-6 則串文）

Step 7: 生成配圖 & 預覽發佈
  ├─ 生成圖片 Prompt
  ├─ 呼叫 Gemini Imagen 3（12 張圖片）
  ├─ 統一預覽所有內容 + 圖片
  ├─ 一鍵發佈（Blog API + FB API）
  └─ 手動下載（IG + Threads）
```

**發佈流程（v3.0）**

```
【自動發佈】
- Blog：呼叫自有網站 API
- Facebook：Meta Graph API 發佈貼文 + 圖片

【手動下載】
- Instagram：下載 Reels 腳本 + 輪播圖（7 張 ZIP）
- Threads：複製串文 + 下載三拼圖（3 張 ZIP）
```

---

## 2. 技術棧

### 2.1 後端

- 框架：Express.js 4.x
- 語言：TypeScript 5.x（strict mode）
- 執行環境：Node.js 20 LTS
- 資料庫：PostgreSQL 15
- ORM：Prisma 5.x
- 快取 / 隊列：Redis 7.x
- 任務隊列：Bull 4.x
- WebSocket：Socket.io 4.x
- HTTP Client：axios
- 驗證：JWT（jsonwebtoken）
- 密碼加密：bcrypt
- 日誌：winston / pino

### 2.2 前端

- 框架：React 18
- 語言：TypeScript 5.x
- 構建工具：Vite 5.x
- 狀態管理：Zustand
- 樣式：TailwindCSS 3.x
- UI 元件庫：Headless UI / Radix UI
- Markdown 編輯器：CodeMirror 6
- Markdown 預覽：react-markdown + remark
- 圖表：Recharts
- 表格：TanStack Table
- 表單：React Hook Form + Zod
- HTTP：axios

### 2.3 AI 服務

- **文字生成**：OpenAI GPT-4o
  - API：https://api.openai.com/v1/chat/completions
  - 用途：標題、文章、平台內容生成
- **圖片生成**：Google Gemini Imagen 3
  - API：https://generativelanguage.googleapis.com/v1/models/imagen-3-*
  - 用途：Blog 封面、FB 配圖、IG 輪播、Threads 拼圖
  - 規格：1080x1080 PNG

### 2.4 平台整合

- **Blog（自有網站）**：
  - 方式：呼叫自有 API（使用者提供 Endpoint + API Key）
- **Facebook**：
  - API：Meta Graph API v18+
  - Endpoint：`POST /{page-id}/photos`
  - 認證：Page Access Token（長期 Token）
- **Instagram**：
  - 現況：MVP 階段僅生成內容，不實作發佈
  - 未來：Instagram Graph API - Content Publishing
- **Threads**：
  - 現況：MVP 階段僅生成內容，無官方 API
  - 未來：等 Threads API 推出後再實作

### 2.5 DevOps

- 容器：Docker / Docker Compose
- CI/CD：GitHub Actions
- 靜態分析：ESLint, Prettier
- 測試：Jest, Supertest, Playwright
- 圖片儲存：本地檔案系統 / S3（未來擴充）

---

## 3. 資料庫設計（Prisma Schema）

### 3.1 完整 Schema（v3.0）

```prisma
// User Model
model User {
  id    String @id @default(cuid())
  email String @unique
  password String
  name  String
  avatar String?

  emailVerified DateTime?
  lastLogin     DateTime?

  // API keys (加密存儲)
  openaiApiKey    String? @db.Text
  geminiApiKey    String? @db.Text  // 新增：Gemini API Key
  metaAccessToken String? @db.Text
  blogApiKey      String? @db.Text  // 改名：原 wordpressApiKey
  blogApiUrl      String? @db.Text  // 新增：使用者自有 Blog API URL

  articles    Article[]
  costLogs    CostLog[]
  publishLogs PublishLog[]
  stats       UserStats?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([email])
}

// Article Model（v3.0 - 7-Step + EEAT）
model Article {
  id     String        @id @default(cuid())
  userId String
  user   User          @relation(fields: [userId], references: [id], onDelete: Cascade)

  // 基本資訊
  title  String        @db.VarChar(255)
  slug   String        @unique
  status ArticleStatus @default(DRAFT)
  step   Int           @default(0)  // 0-7

  // Step 1: 初始輸入
  topic           String? @db.VarChar(500)
  targetAudience  String? @db.Text
  keywords        String? @db.Text  // JSON 陣列
  authorProfile   String? @db.VarChar(100)  // "alex_chen" | "jamie_lin" | "chris_wang"
  threadsStyle    ThreadsStyle?
  userViewpoint   String? @db.Text  // 使用者的觀點與經驗

  // Step 2: AI 澄清需求
  clarificationData String? @db.Text  // goal profile JSON
  depthLevel        DepthLevel?
  targetWordCount   String? @db.VarChar(50)  // "1000-1500" | "1500-2500" | "2500-3500"

  // Step 3: 標題生成
  titleSuggestions String? @db.Text  // 4 個候選標題 JSON

  // Step 4: Blog 文章生成
  outline          String? @db.Text  // 自動生成的大綱
  content          String? @db.Text  // 完整 Markdown 文章
  contentWordCount Int?
  eeatChecklist    String? @db.Text  // EEAT 檢查清單 JSON

  // Step 6: 多平台內容
  multiPlatformContent String? @db.Text  // JSON: { blog, facebook, instagram, threads }

  // Step 7: 圖片
  images       String? @db.Text  // JSON: 所有圖片 URL
  imagePrompts String? @db.Text  // JSON: 所有圖片 Prompt

  // 成本追蹤
  totalTokensUsed Int   @default(0)
  estimatedCost   Float @default(0)

  // 發佈狀態
  featured    Boolean   @default(false)
  publishedAt DateTime?
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt

  publishLogs PublishLog[]

  @@index([userId])
  @@index([status])
  @@index([createdAt])
}

// Cost Log Model（v3.0 - 支援圖片生成）
model CostLog {
  id       String @id @default(cuid())
  userId   String
  user     User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  articleId String?

  step         Int
  serviceType  String  // "text" | "image"
  model        String  // "gpt-4o" | "gemini-3-pro-image-preview"

  inputTokens  Int?    // 文字生成用
  outputTokens Int?    // 文字生成用
  totalTokens  Int?    // 文字生成用

  imageCount   Int?    // 圖片生成用
  imageSize    String? // "1080x1080"

  costUsd      Float

  requestData  String? @db.Text

  createdAt DateTime @default(now())

  @@index([userId])
  @@index([createdAt])
  @@index([model])
}

// Publish Log Model（v3.0 - 支援 IG + Threads）
model PublishLog {
  id        String @id @default(cuid())
  userId    String
  user      User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  articleId String
  article   Article @relation(fields: [articleId], references: [id], onDelete: Cascade)

  platform       PlatformType
  contentType    String?  // "post" | "reels" | "carousel" | "threads"
  status         PublishStatus @default(PENDING)

  scheduleTime   DateTime?
  publishedAt    DateTime?

  platformPostId String?
  platformUrl    String?

  errorMessage   String?
  retryCount     Int @default(0)

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([userId])
  @@index([articleId])
  @@index([platform])
  @@index([status])
  @@index([createdAt])
}

// User Stats Model
model UserStats {
  id     String @id @default(cuid())
  userId String @unique
  user   User   @relation(fields: [userId], references: [id], onDelete: Cascade)

  totalArticlesGenerated Int   @default(0)
  totalCostUsd           Float @default(0)
  totalTokensUsed        Int   @default(0)
  totalImagesGenerated   Int   @default(0)  // 新增

  totalPublished Int @default(0)
  totalFailed    Int @default(0)

  monthlyArticles      Int   @default(0)
  monthlyCostUsd       Float @default(0)
  monthlyTokensUsed    Int   @default(0)
  monthlyImages        Int   @default(0)  // 新增

  monthStart DateTime @default(now())
  updatedAt  DateTime @updatedAt

  @@index([userId])
}

// Enums
enum ArticleStatus {
  DRAFT
  PUBLISHED
  ARCHIVED
}

enum PlatformType {
  BLOG
  FACEBOOK
  INSTAGRAM  // MVP 僅生成內容
  THREADS    // MVP 僅生成內容
}

enum PublishStatus {
  PENDING
  PUBLISHING
  SUCCESS
  FAILED
  SCHEDULED
}

enum DepthLevel {
  SHORT       // 1000-1500 字
  STANDARD    // 1500-2500 字
  DEEP        // 2500-3500 字
}

enum ThreadsStyle {
  BOLD_EMPHASIS      // 粗體標記關鍵句
  STRUCTURED_LAYOUT  // 短句 + 空行
  QUESTION_DRIVEN    // 問答式引導
}
```

### 3.2 Schema 變更說明（v2 → v3）

**新增欄位**：

- `Article.topic`, `targetAudience`, `keywords`, `authorProfile`, `threadsStyle`, `userViewpoint`
- `Article.depthLevel`, `targetWordCount`, `eeatChecklist`
- `Article.images`, `imagePrompts`
- `User.geminiApiKey`, `blogApiUrl`
- `CostLog.serviceType`, `imageCount`, `imageSize`
- `PublishLog.contentType`
- `UserStats.totalImagesGenerated`, `monthlyImages`

**新增 Enum**：

- `DepthLevel`（SHORT / STANDARD / DEEP）
- `ThreadsStyle`（3 種風格）
- `PlatformType` 新增 INSTAGRAM, THREADS

---

## 4. API 規格

### 4.1 認證 API

#### POST /api/auth/register

**描述**：使用者註冊

**請求體**：

```json
{
  "email": "user@example.com",
  "password": "securePassword123",
  "name": "張三"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "clxxx",
      "email": "user@example.com",
      "name": "張三"
    },
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

---

#### POST /api/auth/login

**描述**：使用者登入

**請求體**：

```json
{
  "email": "user@example.com",
  "password": "securePassword123"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "clxxx",
      "email": "user@example.com",
      "name": "張三",
      "lastLogin": "2025-12-23T10:00:00Z"
    },
    "token": "eyJhbGciOiJIUzI1NiIs..."
  }
}
```

---

#### GET /api/auth/me

**描述**：取得當前使用者資訊

**標頭**：

```
Authorization: Bearer <token>
```

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clxxx",
    "email": "user@example.com",
    "name": "張三",
    "avatar": "https://...",
    "hasOpenAIKey": true,
    "hasMetaToken": false
  }
}
```

---

### 4.2 文章生成 API

#### POST /api/articles

**描述**：建立新文章

**請求體**：

```json
{
  "title": "初始標題(選填)"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clyyy",
    "title": "",
    "slug": "article-clyyy",
    "status": "DRAFT",
    "step": 0,
    "createdAt": "2025-12-23T10:00:00Z"
  }
}
```

---

#### POST /api/articles/step1/generate

**描述**：Step 1 - 生成標題候選

**請求體**：

```json
{
  "articleId": "clyyy",
  "topic": "如何用 TypeScript 建立大型專案",
  "keywords": ["TypeScript", "專案架構", "最佳實踐"],
  "audience": "3-5 年經驗的前端工程師",
  "style": "務實、有具體步驟"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "suggestions": [
      "TypeScript 大型專案架構：5 個必知的模組化設計原則",
      "從 0 到 1 建立可維護的 TypeScript 專案：完整實戰指南",
      "3 年經驗工程師必學：TypeScript 專案的 7 個最佳實踐",
      "TypeScript 專案太亂？這套架構讓你的程式碼井然有序",
      "打造企業級 TypeScript 應用：架構設計與實作技巧"
    ],
    "tokensUsed": {
      "input": 150,
      "output": 200,
      "total": 350
    },
    "cost": 0.0021
  }
}
```

---

#### PUT /api/articles/:id/step1/select

**描述**：選定或編輯標題

**請求體**：

```json
{
  "title": "TypeScript 大型專案架構：5 個必知的模組化設計原則"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clyyy",
    "title": "TypeScript 大型專案架構：5 個必知的模組化設計原則",
    "step": 1
  }
}
```

---

#### POST /api/articles/:id/step2/generate-profile

**描述**：Step 2 - 生成文章目標檔案

**請求體**：

```json
{
  "q1_problem": "大型 TypeScript 專案常常變得難以維護",
  "q2_audience": "有 3-5 年經驗的前端工程師，正在或即將負責中大型專案",
  "q3_unique_angle": "我在 5 個專案中實際踩過的坑與解法",
  "q4_tone_style": "務實、直接、有具體程式碼範例",
  "q5_depth_level": "deep",
  "q6_need_examples": true,
  "q7_call_to_action": "實際在專案中套用這些原則，並分享結果"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "goalProfile": {
      "goal": "幫助中級前端工程師建立可維護的大型 TypeScript 專案架構",
      "audience": "3-5 年經驗的前端工程師，面臨專案規模擴大後的維護困難",
      "core_message": "多數人以為 TypeScript 本身就能解決架構問題，但實際上需要明確的模組化設計原則。本文提供 5 個實戰驗證的架構原則。",
      "style": "務實、直接、有具體程式碼範例",
      "depth": {
        "level": "deep",
        "expected_word_count_range": "2500-3500"
      },
      "includes_examples": true,
      "call_to_action": "實際在專案中套用這些原則，並分享結果",
      "key_points": [
        "為什麼大型專案需要明確的架構",
        "原則 1：依賴注入與控制反轉",
        "原則 2：領域驅動的目錄結構",
        "原則 3：型別安全的邊界層",
        "原則 4：配置與環境管理",
        "原則 5：測試友善的設計",
        "實際案例：重構一個混亂的專案"
      ]
    },
    "tokensUsed": {
      "input": 300,
      "output": 400,
      "total": 700
    },
    "cost": 0.0042
  }
}
```

---

#### POST /api/articles/:id/step3/generate-outline

**描述**：Step 3 - 生成文章大綱

**請求體**：

```json
{
  "clarificationData": {
    /* goal profile JSON */
  }
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "outline": "## 為什麼你的 TypeScript 專案越來越難維護\n\n### 常見的三種錯誤架構\n### 架構問題帶來的真實成本\n\n## 原則 1：依賴注入與控制反轉\n\n### 什麼是依賴注入\n### 在 TypeScript 中實作 DI\n### 實際案例：重構一個耦合的服務層\n\n...",
    "tokensUsed": {
      "input": 450,
      "output": 600,
      "total": 1050
    },
    "cost": 0.0063
  }
}
```

---

#### PUT /api/articles/:id/step3/update-outline

**描述**：更新大綱（使用者手動編輯後）

**請求體**：

```json
{
  "outline": "## 修改後的大綱內容..."
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clyyy",
    "step": 3,
    "outline": "## 修改後的大綱內容..."
  }
}
```

---

#### POST /api/articles/:id/step4/generate-article

**描述**：Step 4 - 生成完整文章

**請求體**：

```json
{
  "clarificationData": {
    /* goal profile JSON */
  },
  "outline": "## 大綱內容..."
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "content": "## 完整的 Markdown 文章內容...",
    "wordCount": 3200,
    "estimatedReadingTime": 13,
    "tokensUsed": {
      "input": 800,
      "output": 4500,
      "total": 5300
    },
    "cost": 0.0318
  }
}
```

---

#### PUT /api/articles/:id/step4/update-content

**描述**：更新文章內容（使用者手動編輯後）

**請求體**：

```json
{
  "content": "## 修改後的文章內容...",
  "wordCount": 3150
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clyyy",
    "step": 4,
    "contentWordCount": 3150
  }
}
```

---

#### POST /api/articles/:id/step5/generate-platforms

**描述**：Step 5 - 生成多平台內容

**請求體**：

```json
{
  "content": "## 完整文章內容...",
  "threadsStyle": "bold_emphasis"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "blog": {
      "content": "完整 Markdown 文章",
      "excerpt": "150 字摘要..."
    },
    "facebook": {
      "content": "FB 貼文內容（AAIDA 框架）..."
    },
    "threads": {
      "style": "bold_emphasis",
      "posts": [
        "第 1 則內容（用粗體標記重點）",
        "第 2 則內容",
        "第 3 則內容",
        "第 4 則內容",
        "第 5 則內容",
        "第 6 則內容（含 CTA）"
      ]
    },
    "tokensUsed": {
      "input": 3500,
      "output": 1200,
      "total": 4700
    },
    "cost": 0.0282
  }
}
```

---

#### GET /api/articles

**描述**：取得使用者的文章列表

**查詢參數**：

- `status`: DRAFT | PUBLISHED | ARCHIVED (選填)
- `page`: 頁碼（預設 1）
- `limit`: 每頁筆數（預設 20）

**回應**：

```json
{
  "success": true,
  "data": {
    "articles": [
      {
        "id": "clyyy",
        "title": "TypeScript 大型專案架構",
        "status": "DRAFT",
        "step": 4,
        "contentWordCount": 3200,
        "depthLevel": "DEEP",
        "estimatedCost": 0.0726,
        "createdAt": "2025-12-23T10:00:00Z",
        "updatedAt": "2025-12-23T12:30:00Z"
      }
    ],
    "pagination": {
      "total": 45,
      "page": 1,
      "limit": 20,
      "totalPages": 3
    }
  }
}
```

---

#### GET /api/articles/:id

**描述**：取得單篇文章完整資訊

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clyyy",
    "title": "TypeScript 大型專案架構",
    "slug": "typescript-large-project-architecture",
    "status": "DRAFT",
    "step": 5,
    "titleSuggestions": ["標題 1", "標題 2", ...],
    "clarificationData": { /* goal profile */ },
    "depthLevel": "DEEP",
    "targetWordCount": "2500-3500",
    "outline": "## 大綱...",
    "content": "## 完整文章...",
    "contentWordCount": 3200,
    "multiPlatformContent": {
      "blog": { /* ... */ },
      "facebook": { /* ... */ },
      "threads": { /* ... */ }
    },
    "threadsStyle": "bold_emphasis",
    "totalTokensUsed": 12000,
    "estimatedCost": 0.072,
    "publishLogs": [
      {
        "platform": "BLOG",
        "status": "SUCCESS",
        "publishedAt": "2025-12-23T14:00:00Z",
        "platformUrl": "https://blog.example.com/posts/xxx"
      }
    ],
    "createdAt": "2025-12-23T10:00:00Z",
    "updatedAt": "2025-12-23T14:00:00Z"
  }
}
```

---

#### DELETE /api/articles/:id

**描述**：刪除文章

**回應**：

```json
{
  "success": true,
  "message": "文章已刪除"
}
```

---

### 4.3 發佈 API

#### POST /api/publish/queue

**描述**：建立發佈任務

**請求體**：

```json
{
  "articleId": "clyyy",
  "platforms": ["BLOG", "FACEBOOK"],
  "scheduleTime": "2025-12-24T09:00:00+08:00"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "publishLogs": [
      {
        "id": "clzzz1",
        "platform": "BLOG",
        "status": "SCHEDULED",
        "scheduleTime": "2025-12-24T01:00:00Z"
      },
      {
        "id": "clzzz2",
        "platform": "FACEBOOK",
        "status": "SCHEDULED",
        "scheduleTime": "2025-12-24T01:00:00Z"
      }
    ]
  }
}
```

---

#### POST /api/publish/now

**描述**：立即發佈（不排程）

**請求體**：

```json
{
  "articleId": "clyyy",
  "platforms": ["BLOG"]
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "publishLogs": [
      {
        "id": "clzzz1",
        "platform": "BLOG",
        "status": "PENDING"
      }
    ]
  }
}
```

**WebSocket 事件**（發佈進度通知）：

```json
{
  "event": "publish:progress",
  "data": {
    "publishLogId": "clzzz1",
    "platform": "BLOG",
    "status": "PUBLISHING"
  }
}

{
  "event": "publish:success",
  "data": {
    "publishLogId": "clzzz1",
    "platform": "BLOG",
    "status": "SUCCESS",
    "platformPostId": "post_123",
    "platformUrl": "https://blog.example.com/posts/xxx"
  }
}

{
  "event": "publish:failed",
  "data": {
    "publishLogId": "clzzz1",
    "platform": "BLOG",
    "status": "FAILED",
    "errorMessage": "API 連線失敗"
  }
}
```

---

#### GET /api/publish/logs

**描述**：取得發佈記錄

**查詢參數**：

- `articleId`: 文章 ID（選填）
- `platform`: BLOG | FACEBOOK（選填）
- `status`: PENDING | SUCCESS | FAILED（選填）
- `page`: 頁碼
- `limit`: 每頁筆數

**回應**：

```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": "clzzz1",
        "articleId": "clyyy",
        "articleTitle": "TypeScript 大型專案架構",
        "platform": "BLOG",
        "status": "SUCCESS",
        "publishedAt": "2025-12-23T14:00:00Z",
        "platformUrl": "https://blog.example.com/posts/xxx",
        "createdAt": "2025-12-23T14:00:00Z"
      }
    ],
    "pagination": {
      "total": 30,
      "page": 1,
      "limit": 20,
      "totalPages": 2
    }
  }
}
```

---

#### POST /api/publish/:logId/retry

**描述**：重試失敗的發佈任務

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clzzz1",
    "status": "PENDING",
    "retryCount": 1
  }
}
```

---

### 4.4 成本追蹤 API

#### GET /api/costs/summary

**描述**：取得成本摘要（本月 + 總計）

**回應**：

```json
{
  "success": true,
  "data": {
    "monthly": {
      "articles": 15,
      "totalTokens": 180000,
      "totalCost": 10.8,
      "monthStart": "2025-12-01T00:00:00Z"
    },
    "allTime": {
      "articles": 45,
      "totalTokens": 540000,
      "totalCost": 32.4
    },
    "averageCostPerArticle": 0.72
  }
}
```

---

#### GET /api/costs/logs

**描述**：取得詳細成本記錄

**查詢參數**：

- `startDate`: 開始日期（選填）
- `endDate`: 結束日期（選填）
- `articleId`: 文章 ID（選填）
- `page`: 頁碼
- `limit`: 每頁筆數

**回應**：

```json
{
  "success": true,
  "data": {
    "logs": [
      {
        "id": "clccc1",
        "articleId": "clyyy",
        "articleTitle": "TypeScript 大型專案架構",
        "step": 4,
        "model": "gpt-4o",
        "inputTokens": 800,
        "outputTokens": 4500,
        "totalTokens": 5300,
        "costUsd": 0.0318,
        "createdAt": "2025-12-23T12:00:00Z"
      }
    ],
    "pagination": {
      "total": 150,
      "page": 1,
      "limit": 20,
      "totalPages": 8
    }
  }
}
```

---

#### GET /api/costs/by-article/:articleId

**描述**：取得單篇文章的成本明細

**回應**：

```json
{
  "success": true,
  "data": {
    "articleId": "clyyy",
    "articleTitle": "TypeScript 大型專案架構",
    "breakdown": [
      {
        "step": 1,
        "stepName": "標題生成",
        "totalTokens": 350,
        "cost": 0.0021
      },
      {
        "step": 2,
        "stepName": "目標檔案",
        "totalTokens": 700,
        "cost": 0.0042
      },
      {
        "step": 3,
        "stepName": "大綱生成",
        "totalTokens": 1050,
        "cost": 0.0063
      },
      {
        "step": 4,
        "stepName": "文章生成",
        "totalTokens": 5300,
        "cost": 0.0318
      },
      {
        "step": 5,
        "stepName": "多平台轉換",
        "totalTokens": 4700,
        "cost": 0.0282
      }
    ],
    "total": {
      "totalTokens": 12100,
      "totalCost": 0.0726
    }
  }
}
```

---

### 4.5 使用者設定 API

#### GET /api/settings

**描述**：取得使用者設定

**回應**：

```json
{
  "success": true,
  "data": {
    "openaiApiKey": "sk-xxx...xxx",
    "metaAccessToken": "EAABwz...xxx",
    "hasOpenAIKey": true,
    "hasMetaToken": true
  }
}
```

---

#### PUT /api/settings

**描述**：更新使用者設定（API Keys）

**請求體**：

```json
{
  "openaiApiKey": "sk-newkey...",
  "metaAccessToken": "EAABwz..."
}
```

**回應**：

```json
{
  "success": true,
  "message": "設定已更新"
}
```

---

### 4.6 錯誤回應格式

所有 API 錯誤都使用統一格式：

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "請求資料格式錯誤",
    "details": {
      "field": "email",
      "issue": "Email 格式不正確"
    }
  }
}
```

**常見錯誤代碼**：

- `VALIDATION_ERROR`: 請求資料驗證失敗
- `UNAUTHORIZED`: 未授權（token 無效或過期）
- `FORBIDDEN`: 無權限存取
- `NOT_FOUND`: 資源不存在
- `RATE_LIMIT_EXCEEDED`: 超過速率限制
- `OPENAI_API_ERROR`: OpenAI API 呼叫失敗
- `PUBLISH_ERROR`: 發佈失敗
- `INTERNAL_ERROR`: 伺服器內部錯誤

---

## 5. 前端元件清單

### 5.1 頁面層級元件

#### AuthPages

- **LoginPage**: 登入頁面
- **RegisterPage**: 註冊頁面

#### DashboardPages

- **ArticlesListPage**: 文章列表（含篩選、排序、分頁）
- **ArticleEditorPage**: 文章編輯器（5 Steps 工作流）
- **PublishManagementPage**: 發佈管理（排程、記錄）
- **CostMonitoringPage**: 成本監控儀表板
- **SettingsPage**: 個人設定（API Keys 管理）

---

### 5.2 工作流元件（ArticleEditorPage 子元件）

#### Step1TitleGenerator

- 輸入區：主題、關鍵字、讀者描述
- 候選標題列表（Radio 選擇）
- 標題編輯器
- 重新生成按鈕

#### Step2ClarificationForm

- 6 題問卷表單
- 深度等級選擇器（Radio/Dropdown）
- 生成目標檔案按鈕
- 目標檔案預覽卡片

#### Step3OutlineEditor

- Markdown Textarea
- 預覽區域（split view）
- 生成大綱按鈕
- 手動編輯存檔按鈕

#### Step4ArticleEditor

- CodeMirror Markdown 編輯器
- 實時預覽（split view）
- 字數統計組件：
  - 當前字數 / 目標範圍
  - 視覺進度條
  - 閱讀時間估算
  - 狀態提示
- 生成文章按鈕
- 自動儲存提示

#### Step5PlatformConverter

- Threads 風格選擇器（3 個 Radio）
- 生成多平台內容按鈕
- 分頁預覽區：
  - Blog Tab（Markdown 預覽 + SEO 摘要）
  - Facebook Tab（純文字預覽）
  - Threads Tab（串文列表預覽）
- 發佈按鈕（進入發佈流程）

---

### 5.3 共用元件

#### UI Components

- **Button**: 主按鈕、次按鈕、危險按鈕
- **Input**: 文字輸入、Textarea
- **Select / Dropdown**: 下拉選單
- **Radio / Checkbox**: 單選 / 多選
- **Modal / Dialog**: 彈窗
- **Toast / Notification**: 通知訊息
- **Loading / Spinner**: 載入動畫
- **ProgressBar**: 進度條
- **Badge**: 狀態標籤（DRAFT / PUBLISHED）
- **Table**: 資料表格（文章列表、成本記錄）
- **Pagination**: 分頁器

#### Business Components

- **MarkdownEditor**: Markdown 編輯器（含預覽）
- **CostCard**: 成本卡片（顯示單篇或總計成本）
- **PublishScheduler**: 發佈排程選擇器（日期時間 + 平台勾選）
- **ThreadsStyleSelector**: Threads 風格選擇組件
- **TokenUsageChart**: Token 使用量圖表（Recharts）
- **ArticleStatusBadge**: 文章狀態標籤
- **PlatformIcon**: 平台圖示（Blog / FB / Threads）

---

### 5.4 Layout 元件

- **AppLayout**: 主應用佈局（Header + Sidebar + Content）
- **Header**: 頂部導航（Logo、使用者選單、通知）
- **Sidebar**: 側邊欄（導航連結）
- **Footer**: 頁尾（可選）

---

## 6. 後端服務清單

### 6.1 核心服務

#### AuthService

- `register(email, password, name)`: 註冊
- `login(email, password)`: 登入
- `validateToken(token)`: 驗證 Token
- `refreshToken(token)`: 刷新 Token

#### ArticleService

- `createArticle(userId, title?)`: 建立文章
- `getArticle(id, userId)`: 取得文章
- `listArticles(userId, filters, pagination)`: 列表
- `updateArticle(id, userId, data)`: 更新文章
- `deleteArticle(id, userId)`: 刪除文章

#### ContentGenerationService

- `generateTitles(topic, keywords, audience, style)`: Step 1
- `generateGoalProfile(answers)`: Step 2
- `generateOutline(goalProfile)`: Step 3
- `generateArticle(goalProfile, outline)`: Step 4
- `generatePlatforms(content, threadsStyle)`: Step 5

#### OpenAIService

- `callChatCompletion(messages, model, options)`: 呼叫 OpenAI
- `calculateCost(inputTokens, outputTokens, model)`: 計算成本
- `logUsage(userId, articleId, step, tokensUsed, cost)`: 記錄使用量

#### PublishService

- `queuePublish(articleId, platforms, scheduleTime)`: 建立發佈任務
- `publishNow(articleId, platforms)`: 立即發佈
- `retryPublish(publishLogId)`: 重試發佈
- `getPublishLogs(filters, pagination)`: 取得發佈記錄

#### BlogPublishAdapter

- `publishPost(title, content, excerpt)`: 發佈到自建 Blog
- `updatePost(postId, title, content)`: 更新貼文
- `deletePost(postId)`: 刪除貼文

#### FacebookPublishAdapter

- `publishPost(content, accessToken)`: 發佈到 Facebook
- `getPostStatus(postId, accessToken)`: 取得貼文狀態

#### CostTrackingService

- `logCost(userId, articleId, step, model, tokens, cost)`: 記錄成本
- `getMonthlySummary(userId)`: 取得本月摘要
- `getAllTimeSummary(userId)`: 取得總計摘要
- `getCostsByArticle(articleId)`: 取得單篇成本明細
- `getCostLogs(userId, filters, pagination)`: 取得成本記錄

---

### 6.2 工具服務

#### ValidationService

- `validateEmail(email)`: 驗證 Email
- `validatePassword(password)`: 驗證密碼強度
- `validateArticleData(data)`: 驗證文章資料

#### EncryptionService

- `encrypt(text)`: 加密（API Keys）
- `decrypt(encrypted)`: 解密
- `hashPassword(password)`: 雜湊密碼
- `comparePassword(password, hash)`: 比對密碼

#### SlugService

- `generateSlug(title)`: 生成 URL Slug
- `ensureUniqueSlug(slug)`: 確保 Slug 唯一性

#### WordCountService

- `countWords(markdown)`: 計算字數（中英文）
- `estimateReadingTime(wordCount)`: 估算閱讀時間

---

### 6.3 佇列與排程

#### PublishQueue (Bull)

- **Job**: `publish:execute`
  - 輸入：`{ publishLogId, articleId, platform, content }`
  - 處理：呼叫對應平台的 Adapter
  - 完成後更新 `PublishLog` 狀態與 URL
  - 失敗時記錄錯誤訊息，增加 retryCount

#### ScheduledPublishCron

- 每分鐘檢查 `PublishLog` 中 `status = SCHEDULED` 且 `scheduleTime <= now` 的記錄
- 將符合條件的記錄加入 `PublishQueue`

---

## 7. 部署架構

### 7.1 開發環境

```
本地開發
├── Frontend: Vite Dev Server (Port 5173)
├── Backend: Node.js Express (Port 3000)
├── PostgreSQL: Docker Container (Port 5432)
├── Redis: Docker Container (Port 6379)
└── docker-compose.yml: 一鍵啟動所有服務
```

---

### 7.2 生產環境

```
雲端部署（建議 AWS / GCP / Azure）
├── Frontend
│   ├── Vite Build → 靜態檔案
│   └── 部署到 CDN (CloudFront / Cloudflare)
│
├── Backend
│   ├── Docker Container (Node.js + Express)
│   ├── 部署到 Container Service (ECS / Cloud Run / App Service)
│   └── Reverse Proxy: Nginx（選用）
│
├── Database
│   ├── PostgreSQL (RDS / Cloud SQL / Azure Database)
│   └── 自動備份 + Replica
│
├── Cache & Queue
│   ├── Redis (ElastiCache / Cloud Memorystore)
│   └── 單獨實例用於 Bull Queue
│
└── 監控 & 日誌
    ├── Application Monitoring (New Relic / DataDog)
    ├── Log Aggregation (CloudWatch / Stackdriver)
    └── Error Tracking (Sentry)
```

---

### 7.3 CI/CD 流程

#### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy ContentForge

on:
  push:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Setup Node.js
      - Install dependencies
      - Run ESLint
      - Run unit tests
      - Run integration tests

  build-frontend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Build React app (Vite)
      - Upload artifacts to S3 / CDN

  build-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - Checkout code
      - Build Docker image
      - Push to Container Registry

  deploy:
    needs: [build-frontend, build-backend]
    runs-on: ubuntu-latest
    steps:
      - Deploy backend to Cloud Service
      - Run DB migrations (Prisma)
      - Invalidate CDN cache (if needed)
      - Send deployment notification
```

---

## 8. 環境配置

### 8.1 環境變數

#### Backend (.env)

```env
# App
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000
FRONTEND_URL=http://localhost:5173

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/contentforge

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# JWT
JWT_SECRET=your-super-secret-key
JWT_EXPIRES_IN=7d

# OpenAI
OPENAI_API_KEY=sk-xxx (儲存在使用者設定，此為預設/測試用)

# Meta (Facebook)
META_APP_ID=xxx
META_APP_SECRET=xxx

# Email (選用，用於通知)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=

# Logging
LOG_LEVEL=info

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

#### Frontend (.env)

```env
VITE_API_URL=http://localhost:3000/api
VITE_WS_URL=ws://localhost:3000
VITE_APP_NAME=ContentForge
```

---

### 8.2 資料庫遷移

使用 Prisma Migrate：

```bash
# 開發環境
npx prisma migrate dev --name init

# 生產環境
npx prisma migrate deploy
```

---

## 9. 錯誤處理

### 9.1 全域錯誤處理中間件

```typescript
// middleware/errorHandler.ts
export const errorHandler = (err, req, res, next) => {
  const statusCode = err.statusCode || 500
  const message = err.message || 'Internal Server Error'

  // 記錄錯誤
  logger.error({
    message: err.message,
    stack: err.stack,
    url: req.url,
    method: req.method,
    userId: req.user?.id
  })

  // 回傳統一格式
  res.status(statusCode).json({
    success: false,
    error: {
      code: err.code || 'INTERNAL_ERROR',
      message: message,
      ...(process.env.NODE_ENV === 'development' && { stack: err.stack })
    }
  })
}
```

---

### 9.2 自定義錯誤類別

```typescript
export class AppError extends Error {
  constructor(
    public message: string,
    public statusCode: number = 500,
    public code: string = 'INTERNAL_ERROR'
  ) {
    super(message)
    this.name = this.constructor.name
    Error.captureStackTrace(this, this.constructor)
  }
}

export class ValidationError extends AppError {
  constructor(message: string, public details?: any) {
    super(message, 400, 'VALIDATION_ERROR')
  }
}

export class UnauthorizedError extends AppError {
  constructor(message: string = 'Unauthorized') {
    super(message, 401, 'UNAUTHORIZED')
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string) {
    super(`${resource} not found`, 404, 'NOT_FOUND')
  }
}

export class OpenAIError extends AppError {
  constructor(message: string) {
    super(message, 502, 'OPENAI_API_ERROR')
  }
}
```

---

### 9.3 前端錯誤處理

#### API Client 錯誤攔截

```typescript
// utils/apiClient.ts
axios.interceptors.response.use(
  response => response,
  error => {
    if (error.response?.status === 401) {
      // Token 過期，導向登入
      router.push('/login')
    }

    if (error.response?.data?.error) {
      // 顯示錯誤訊息
      toast.error(error.response.data.error.message)
    }

    return Promise.reject(error)
  }
)
```

---

## 10. 測試策略

### 10.1 後端測試

#### 單元測試 (Jest)

```typescript
// tests/unit/services/articleService.test.ts
describe('ArticleService', () => {
  describe('createArticle', () => {
    it('should create article with default values', async () => {
      const article = await articleService.createArticle(userId)
      expect(article.status).toBe('DRAFT')
      expect(article.step).toBe(0)
    })
  })
})
```

#### 整合測試 (Supertest)

```typescript
// tests/integration/articles.test.ts
describe('POST /api/articles', () => {
  it('should create new article', async () => {
    const res = await request(app)
      .post('/api/articles')
      .set('Authorization', `Bearer ${token}`)
      .send({ title: 'Test' })
      .expect(201)

    expect(res.body.success).toBe(true)
    expect(res.body.data.title).toBe('Test')
  })
})
```

---

## 4.2 Step 1–7 API（v3.0 新增）

### Step 1：初始輸入表單

#### POST /api/articles

**描述**：建立新文章（Step 1 初始化）

**請求體**：

```json
{
  "topic": "TypeScript 大型專案架構設計",
  "targetAudience": "3-5 年經驗的前端工程師",
  "keywords": ["TypeScript", "架構設計", "依賴注入"],
  "authorProfile": "alex_chen",
  "threadsStyle": "bold_emphasis",
  "userViewpoint": "我在 5 個專案中發現，依賴注入能減少 50% 的重構成本"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "id": "clxxx",
    "step": 1,
    "topic": "TypeScript 大型專案架構設計",
    "authorProfile": "alex_chen"
  }
}
```

---

### Step 2：AI 澄清需求

#### POST /api/articles/:id/step2/generate-profile

**描述**：生成文章目標檔案（goal profile）

**請求體**：

```json
{
  "core_problem": "大型 TypeScript 專案常常變得難以維護",
  "audience_pain_point": "團隊成員不知道該如何組織程式碼",
  "unique_viewpoint": "依賴注入不是銀彈，但能解決 80% 的耦合問題",
  "depth_level": "deep"
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "goalProfile": {
      "goal": "幫助中級工程師建立可維護的大型 TypeScript 專案架構",
      "audience": "3-5 年經驗，面臨專案規模擴大後的維護困難",
      "core_message": "明確的模組化設計原則是關鍵",
      "depth": {
        "level": "deep",
        "expected_word_count_range": "2500-3500"
      },
      "eeat_plan": {
        "experience": {
          "num_stories": 3,
          "story_types": ["個人經驗", "團隊案例", "數據對比"]
        },
        "expertise": {
          "num_theories": 2,
          "suggested_sources": ["依賴注入原理", "SOLID 原則"]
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
        "h2_count": 8,
        "h3_per_h2": 3,
        "code_examples": true
      }
    },
    "tokensUsed": 700,
    "cost": 0.0042
  }
}
```

---

### Step 3：生成標題

#### POST /api/articles/:id/step3/generate-titles

**描述**：生成 4 組標題候選

**回應**：

```json
{
  "success": true,
  "data": {
    "suggestions": [
      "TypeScript 大型專案架構：5 個必知的模組化設計原則",
      "從混亂到有序：我如何重構 50 萬行 TypeScript 程式碼",
      "依賴注入實戰指南：讓你的 TypeScript 專案減少 50% 耦合",
      "3 年經驗工程師必學：企業級 TypeScript 架構設計"
    ],
    "tokensUsed": 350,
    "cost": 0.0021
  }
}
```

#### PUT /api/articles/:id/step3/select-title

**描述**：選定標題

**請求體**：

```json
{
  "title": "TypeScript 大型專案架構：5 個必知的模組化設計原則"
}
```

---

### Step 4：生成 Blog 文章

#### POST /api/articles/:id/step4/generate-article

**描述**：生成符合 EEAT 標準的完整文章

**回應**：

```json
{
  "success": true,
  "data": {
    "outline": "## 為什麼大型專案需要明確的架構\n## 原則 1：依賴注入...",
    "content": "# TypeScript 大型專案架構：5 個必知的模組化設計原則\n\n**作者**：Alex Chen...",
    "contentWordCount": 2850,
    "eeatChecklist": {
      "experience": true,
      "expertise": true,
      "authoritativeness": true,
      "trustworthiness": true
    },
    "tokensUsed": 5300,
    "cost": 0.0318
  }
}
```

---

### Step 5：編輯文章

#### PUT /api/articles/:id/step5/update-content

**描述**：使用者編輯文章

**請求體**：

```json
{
  "content": "# TypeScript 大型專案架構...",
  "contentWordCount": 2900
}
```

---

### Step 6：生成各平台內容

#### POST /api/articles/:id/step6/generate-platforms

**描述**：生成 Blog + FB + IG + Threads 內容

**回應**：

```json
{
  "success": true,
  "data": {
    "multiPlatformContent": {
      "blog": {
        "content": "完整 Markdown 文章",
        "excerpt": "150 字摘要"
      },
      "facebook": {
        "content": "800-1200 字 AAIDA 貼文"
      },
      "instagram": {
        "reels": {
          "scenes": [
            {
              "duration": "0-10秒",
              "visual": "主角困擾表情",
              "text_overlay": "你的 TypeScript 專案是否越來越難維護？",
              "voiceover": "很多工程師都遇過這個問題"
            }
          ],
          "caption": "PAS 框架 Caption",
          "hashtags": ["#TypeScript", "#軟體架構"]
        },
        "carousel": {
          "slides": [
            {
              "slide_number": 1,
              "title": "TypeScript 大型專案架構",
              "subtitle": "5 個必知原則",
              "content": "簡化說明"
            }
          ],
          "caption": "輪播 Caption",
          "hashtags": ["#TypeScript"]
        }
      },
      "threads": {
        "style": "bold_emphasis",
        "posts": [
          "第 1 則：你的 TypeScript 專案是否...",
          "第 2 則：這個問題的根源在於...",
          "第 3 則：那我們該怎麼辦？",
          "第 4 則：**答案是：明確的架構原則。**",
          "第 5 則：完整方法在我的部落格..."
        ]
      }
    },
    "tokensUsed": 4700,
    "cost": 0.0282
  }
}
```

---

### Step 7：生成圖片

#### POST /api/articles/:id/step7/generate-images

**描述**：生成所有平台配圖（12 張）

**請求體**：

```json
{
  "imagePrompts": {
    "blog_cover": "A modern, minimalist illustration showing a developer...",
    "facebook": "A friendly illustration of a person having an 'aha moment'...",
    "instagram_carousel": [
      "Bold, energetic background with abstract shapes...",
      "... (7 張)"
    ],
    "threads_collage": [
      "Part 1 of 3: Left section of a continuous panoramic...",
      "Part 2 of 3: Center section...",
      "Part 3 of 3: Right section..."
    ]
  }
}
```

**回應**：

```json
{
  "success": true,
  "data": {
    "images": {
      "blog_cover": "https://storage.example.com/images/blog_xxx.png",
      "facebook": "https://storage.example.com/images/fb_xxx.png",
      "instagram_carousel": [
        "https://storage.example.com/images/ig_1.png",
        "... (7 張)"
      ],
      "threads_collage": [
        "https://storage.example.com/images/th_1.png",
        "https://storage.example.com/images/th_2.png",
        "https://storage.example.com/images/th_3.png"
      ]
    },
    "imageCount": 12,
    "cost": 0.24
  }
}
```

---

#### GET /api/articles/:id/download

**描述**：打包下載所有內容與圖片

**回應**：ZIP 檔案

- `blog.md`：Blog 文章
- `facebook.txt`：FB 貼文
- `instagram_reels.json`：Reels 腳本
- `instagram_carousel.json`：輪播內容
- `threads.txt`：Threads 串文
- `images/`：所有圖片檔案

---

## 7. 圖片生成服務

### 7.1 GeminiImageService

```typescript
// services/GeminiImageService.ts
import axios from 'axios'

interface ImageGenerationRequest {
  prompt: string
  aspectRatio?: '1:1' | '16:9' | '9:16'
  numImages?: number
}

interface ImageGenerationResponse {
  images: Array<{
    url: string
    width: number
    height: number
  }>
  cost: number
}

export class GeminiImageService {
  private apiKey: string
  private apiUrl =
    'https://generativelanguage.googleapis.com/v1/models/imagen-3-fast:generateImages'

  constructor(apiKey: string) {
    this.apiKey = apiKey
  }

  async generateImage(
    request: ImageGenerationRequest
  ): Promise<ImageGenerationResponse> {
    try {
      const response = await axios.post(
        this.apiUrl,
        {
          prompt: request.prompt,
          number_of_images: request.numImages || 1,
          aspect_ratio: request.aspectRatio || '1:1'
        },
        {
          headers: {
            Authorization: `Bearer ${this.apiKey}`,
            'Content-Type': 'application/json'
          }
        }
      )

      // 計算成本（需查詢 Google 最新定價）
      const costPerImage = 0.02 // USD，假設值
      const cost = (request.numImages || 1) * costPerImage

      return {
        images: response.data.images.map((img: any) => ({
          url: img.url,
          width: 1080,
          height: 1080
        })),
        cost
      }
    } catch (error) {
      console.error('Gemini Image Generation Error:', error)
      throw new Error('圖片生成失敗')
    }
  }

  async generateBlogCover(
    articleTitle: string,
    coreIdea: string
  ): Promise<string> {
    const prompt = `Create a professional blog cover image with the following specifications:
    - Theme: ${coreIdea}
    - Style: Modern, clean, professional
    - Mood: Serious, inspiring
    - Main concept: Visualize "${articleTitle}"
    - No text overlays
    - Dimensions: 1080x1080 pixels
    - High contrast for readability`

    const result = await this.generateImage({ prompt, numImages: 1 })
    return result.images[0].url
  }

  // 其他方法：generateFacebookImage, generateInstagramCarousel, generateThreadsCollage...
}
```

---

## 8. 平台整合 API

### 8.1 Blog 發佈（自有網站）

```typescript
// services/BlogPublishService.ts
import axios from 'axios'

interface BlogPublishRequest {
  title: string
  content: string
  excerpt: string
  featured_image: string
  author_id: string
}

export class BlogPublishService {
  private apiUrl: string
  private apiKey: string

  constructor(apiUrl: string, apiKey: string) {
    this.apiUrl = apiUrl
    this.apiKey = apiKey
  }

  async publish(
    request: BlogPublishRequest
  ): Promise<{ postId: string; url: string }> {
    try {
      const response = await axios.post(`${this.apiUrl}/posts`, request, {
        headers: {
          Authorization: `Bearer ${this.apiKey}`,
          'Content-Type': 'application/json'
        }
      })

      return {
        postId: response.data.post_id,
        url: response.data.url
      }
    } catch (error) {
      console.error('Blog Publish Error:', error)
      throw new Error('部落格發佈失敗')
    }
  }
}
```

---

### 8.2 Facebook 發佈（Meta Graph API）

```typescript
// services/FacebookPublishService.ts
import axios from 'axios'

interface FacebookPublishRequest {
  pageId: string
  imageUrl: string
  caption: string
}

export class FacebookPublishService {
  private accessToken: string

  constructor(accessToken: string) {
    this.accessToken = accessToken
  }

  async publishPhoto(
    request: FacebookPublishRequest
  ): Promise<{ postId: string; url: string }> {
    try {
      const response = await axios.post(
        `https://graph.facebook.com/v18.0/${request.pageId}/photos`,
        {
          url: request.imageUrl,
          caption: request.caption,
          published: true
        },
        {
          params: {
            access_token: this.accessToken
          }
        }
      )

      return {
        postId: response.data.post_id,
        url: `https://www.facebook.com/${response.data.post_id}`
      }
    } catch (error) {
      console.error('Facebook Publish Error:', error)
      throw new Error('Facebook 發佈失敗')
    }
  }
}
```

---

### 8.3 Instagram 內容生成（無發佈）

MVP 階段僅生成內容，不實作發佈功能。

**提供功能**：

- 複製 Reels 腳本
- 複製 Caption
- 下載輪播圖片（7 張 ZIP）

**未來擴充**：

- Instagram Graph API - Content Publishing
- Reels：`POST /{ig-user-id}/media`（video）
- 輪播：`POST /{ig-user-id}/media`（carousel）

---

### 8.4 Threads 內容生成（無發佈）

Threads 目前沒有官方 API，MVP 階段僅生成內容。

**提供功能**：

- 複製 4-6 則串文（含序號）
- 下載 3 張拼圖（ZIP）

**未來擴充**：

- 等 Threads 官方 API 推出後再實作自動發佈

---

## 9. 前端元件清單（v3.0）

### 9.1 Step 元件

| 元件名稱             | 路徑                                      | 用途                  |
| -------------------- | ----------------------------------------- | --------------------- |
| Step1Form            | components/steps/Step1Form.tsx            | Step 1 初始輸入表單   |
| AuthorSelector       | components/steps/AuthorSelector.tsx       | 作者選擇 UI           |
| ThreadsStyleSelector | components/steps/ThreadsStyleSelector.tsx | Threads 風格選擇      |
| Step2Clarification   | components/steps/Step2Clarification.tsx   | Step 2 澄清問卷       |
| GoalProfilePreview   | components/steps/GoalProfilePreview.tsx   | Goal profile 預覽卡片 |
| Step3Titles          | components/steps/Step3Titles.tsx          | Step 3 標題候選列表   |
| Step4ArticleEditor   | components/steps/Step4ArticleEditor.tsx   | Step 4 文章編輯器     |
| WordCountDisplay     | components/steps/WordCountDisplay.tsx     | 字數統計與進度條      |
| EEATChecklist        | components/steps/EEATChecklist.tsx        | EEAT 檢查清單         |
| Step6Platforms       | components/steps/Step6Platforms.tsx       | Step 6 多平台內容預覽 |
| PlatformTabs         | components/steps/PlatformTabs.tsx         | 平台分頁 UI           |
| Step7Images          | components/steps/Step7Images.tsx          | Step 7 圖片預覽       |
| ImageGallery         | components/steps/ImageGallery.tsx         | 圖片庫 UI             |
| FinalPreview         | components/steps/FinalPreview.tsx         | 統一預覽介面          |

---

## 10. 部署架構

### 10.1 Production 環境

```yaml
# docker-compose.prod.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.prod
    ports:
      - '3000:3000'
    environment:
      NODE_ENV: production
      DATABASE_URL: ${DATABASE_URL}
      REDIS_URL: ${REDIS_URL}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      GEMINI_API_KEY: ${GEMINI_API_KEY}
    depends_on:
      - postgres
      - redis

  postgres:
    image: postgres:15-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: contentforge
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

  nginx:
    image: nginx:alpine
    ports:
      - '80:80'
      - '443:443'
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./ssl:/etc/nginx/ssl

volumes:
  postgres_data:
  redis_data:
```

---

**文件版本**：v3.0
**最後更新**：2025-12-23
**維護者**：ContentForge Development Team

---

**所有三個 SPEC 文件已更新完成！**

#### 元件測試 (Vitest + Testing Library)

```typescript
// tests/components/Button.test.tsx
describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })

  it('handles click events', async () => {
    const handleClick = vi.fn()
    render(<Button onClick={handleClick}>Click</Button>)

    await userEvent.click(screen.getByText('Click'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
})
```

#### E2E 測試 (Playwright)

```typescript
// tests/e2e/article-creation.spec.ts
test('user can create article through 5 steps', async ({ page }) => {
  await page.goto('/articles/new')

  // Step 1: Title
  await page.fill('[name="topic"]', 'TypeScript 專案架構')
  await page.click('button:has-text("生成標題")')
  await page.click('[data-testid="title-option-0"]')

  // Step 2: Clarification
  await page.fill('[name="q1_problem"]', '大型專案難維護')
  await page.selectOption('[name="q5_depth_level"]', 'deep')
  await page.click('button:has-text("生成目標檔案")')

  // ... 繼續測試 Step 3-5
})
```

---

### 10.3 測試覆蓋率目標

- **後端**：
  - 單元測試：80% 以上
  - 整合測試：主要 API 端點 100%
- **前端**：
  - 元件測試：核心元件 70% 以上
  - E2E 測試：主要使用者流程 100%

---

## 11. 安全性考量

### 11.1 認證與授權

- JWT Token 有效期限：7 天
- Refresh Token 機制（選用）
- API Keys 使用 AES-256 加密儲存
- Password 使用 bcrypt（salt rounds: 10）

### 11.2 資料驗證

- 所有輸入使用 Zod 驗證
- SQL Injection 防護（Prisma ORM）
- XSS 防護（前端 sanitize 使用者輸入）

### 11.3 速率限制

```typescript
// middleware/rateLimit.ts
import rateLimit from 'express-rate-limit'

export const apiLimiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 分鐘
  max: 100, // 限制 100 次請求
  message: '請求過於頻繁，請稍後再試'
})

export const strictLimiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 10, // OpenAI API 呼叫限制更嚴格
  message: '生成請求過於頻繁，請稍後再試'
})
```

---

## 12. 監控與日誌

### 12.1 應用監控

- **Health Check Endpoint**: `/api/health`
- **Metrics Endpoint**: `/api/metrics`（Prometheus 格式）

### 12.2 日誌策略

```typescript
// utils/logger.ts
import winston from 'winston'

export const logger = winston.createLogger({
  level: process.env.LOG_LEVEL || 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
    ...(process.env.NODE_ENV === 'development'
      ? [new winston.transports.Console({ format: winston.format.simple() })]
      : [])
  ]
})
```

### 12.3 關鍵指標追蹤

- API 回應時間
- OpenAI API 呼叫成功率
- 發佈成功率
- 錯誤率
- 成本追蹤（每日、每月）

---

**文件版本**：v1.0
**最後更新**：2025-12-23
**維護者**：ContentForge Development Team
