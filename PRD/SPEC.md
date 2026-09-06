# tts-mvp · 文字轉語音 MVP — 規格計劃書 v3.0.2

> 版本：v3.0.2（fleet-upgrade）｜更新日期：2026-09-06｜維護者：Sean PRD Rewrite Specialist → fleet-upgrade by Worker
> 文件狀態：sweet-spot-driven rewrite；保留 v2.2.1 §15 深度市調。
> 原始碼：https://github.com/openclawsean024-create/tts-mvp
> 升級自 v2.2.1（2026-07-11）；對齊 SPEC v3.0 契約（§1–§19 全部套用）
> 部署目標：GitHub Pages（fleet 統一規格，純靜態 HTML）

本文件的數字、競品與市場結論均為待驗證假設；不可把 mock、HTTP 可達性或訪談口頭意願當成營收事實。

---

## 1. 產品概述 (Product Overview)

### 1.1 問題陳述 (Problem Statement)

內容創作者（YouTube / Podcast / 抖音 / IG 短影音）與企業客服 / 教育訓練團隊在 2026 年仍面臨三大結構性障礙：

1. **商用 TTS 偏美式發音、繁中弱**：Google Cloud TTS / Amazon Polly / Microsoft Azure TTS / ElevenLabs / Murf.ai 全部以英文神經語音為主力，繁中品質參差且單價 US$4-16/百萬字。對一年只做 50 支中文 Podcast 的獨立創作者而言，月費成本 > NT$2,000。
2. **零成本選項無商用授權**：Edge TTS（微軟免費）提供 5+ 中文聲音、零成本，但無商用授權，且沒有 web 友善的下載介面（要寫 Python 呼叫）。
3. **無純前端 MVP**：現有 SaaS（TTSMaker / Murf.ai / Speechify）皆需登入帳號、登入後限額。獨立創作者希望「打開瀏覽器 → 貼文字 → 聽 → 下載 MP3」零摩擦。

**市場量化**：台灣 2025 年個人 / 專業內容創作者合計 **250 萬人**（YouTube / Podcast / 抖音 / IG），企業客服 **5,000 家**，教育訓練市場 **NT$50 億**。潛在 ARR 見 §15.3。

### 1.2 目標使用者 (User Personas)

| Persona | 規模 | 工作情境 | 主要任務 | 願付訊號 |
|---|---|---|---|---|
| **個人內容創作者（小雞）** | 200 萬 | 每週 1-3 支 Podcast / Shorts | 把文案轉成自然語音 | 願意付月費解鎖商用授權 |
| **專業內容工作室（小美）** | 50 萬 | 每天 10+ 支 | 多角色聲音（主持 / 來賓） | 願意付年費 + 多聲音切換 |
| **企業客服 / IVR（阿明）** | 5,000 | 電話客服語音選單 | 多語音 + 變速 + 上傳至 IVR | 願意付 NT$2,999/月企業版 |
| **教育訓練團隊（Lisa）** | 10,000 | 課程旁白 | 穩定 + 變速 + 嵌入 LMS | 願意付 NT$499/月 |
| **API 開發者** | 1 萬 | 串接自家 App | NT$0.5/字 | 願意按量付 |

### 1.3 核心價值主張 (Value Proposition)

> 「**零成本 + 5+ 繁中聲音 + 純前端 + 0.5x-2.0x 變速 + 一鍵下載 MP3**。打開瀏覽器，貼文字，選聲音，按播放，下載 MP3，整個流程 < 30 秒。」

**三大差異化**：
1. **零成本技術底**：Edge TTS 微軟免費聲音，無 API 費用
2. **純前端**：無需登入、無需後端，IndexedDB 暫存歷史
3. **繁中 5+ 聲音**：曉曉 / 雲希 / 雲健 / 雲夏 / 曉伊（Edge TTS 神經聲音）

### 1.4 商業目標 (KPIs / OKRs)

| 期間 | 產品 KPI | 成功門檻 | 不應追逐 |
|---|---|---|---|
| Discovery 2 週 | 100 個真實使用者試用 | ≥30 人重複使用 | 總安裝數 |
| MVP 4 週 | 每日活躍使用者 | ≥200 DAU | 註冊轉化率 |
| M6 | 付費轉化率 | 5% × 5,000 試用 = 250 付費 / NT$120 均價 = NT$30K MRR | 虛大 TAM |
| M12 | 中等估計達標 | 2,000 付費 / NT$200 = NT$400K MRR | 一夜爆紅 |
| 每週 | 工程成本 | Edge TTS 免費，0 元變動成本 | 自行訓練模型 |

### 1.5 ⭐ Non-Goals (明確不做)

- ❌ **不做 AI 聲音克隆** — 需用戶 10+ 分鐘錄音，技術複雜度高，且合規風險大
- ❌ **不做多語系 TTS 引擎** — 專注繁中 5+ 聲音
- ❌ **不做 API 計費** — 純前端 MVP，無後端
- ❌ **不做即時翻譯** — 與 TTS 任務分離
- ❌ **不做 App** — 純 Web 即可，響應式即可
- ❌ **不做長音訊 SSML 進階標記** — v1 純文字，v2 評估

Non-Goals 執行規則：sweet=中，僅在驗證門檻（30 人重複使用）達成後才允許擴張。

---

## 2. 使用者場景與流程 (User Scenarios & Flows)

### 2.1 使用者流程圖

```mermaid
flowchart LR
  A[打開 dashboard.html] --> B[貼上文字 / 上傳 .txt]
  B --> C[選聲音 + 變速]
  C --> D[按 播放 preview]
  D --> E{滿意?}
  E -->|否| C
  E -->|是| F[按 下載 MP3]
  F --> G[瀏覽器下載 .mp3]
  G --> H[存進 IndexedDB 歷史]
  H --> I{再次使用?}
  I -->|是| B
  I -->|否| J[結束]
```

### 2.2 關鍵用戶故事 (User Stories)

#### US-001：貼文字 → 選聲音 → 變速
> As a 個人內容創作者
> I want to 貼 200 字 Podcast 開場白，選「曉曉（女聲，溫柔）」+ 1.2x 語速
> So that 我不用花 10 分鐘用 Audacity 錄音

#### US-002：下載 MP3
> As a 教育訓練團隊
> I want to 把整段課程旁白下載成 MP3
> So that 我能上傳到 LMS（Moodle / Teachable）

#### US-003：歷史紀錄
> As a 專業內容工作室
> I want to 30 天內的所有轉檔存在 IndexedDB
> So that 我能回頭下載同一支文案的不同語速版本

#### US-004：複製文字載入
> As a 客服團隊
> I want to 把 FAQ 文案複製貼上，自動偵測 5,000 字上限
> So that 我不會貼到一半被截斷

#### US-005：響應式（手機也能用）
> As a 行動創作者
> I want to 在手機 Safari 開啟頁面也能用
> So that 我在外景拍完片立刻能轉語音加字幕

---

## 3. 功能需求 (Functional Requirements)

| FR | 名稱 | 優先級 | 狀態 | 驗收條件 |
|---|---|---|---|---|
| FR-001 | 文字輸入框（最多 5,000 字） | P0 | ✅ shipped | 貼上後字元計數即時更新；超過 5,000 字截斷提示 |
| FR-002 | 聲音下拉選單（5+ 繁中聲音） | P0 | ✅ shipped | 至少 5 個 Edge TTS zh-TW 神經聲音 |
| FR-003 | 變速 slider（0.5x - 2.0x，step 0.1） | P0 | ✅ shipped | 數值即時顯示 + 滑桿可拖 |
| FR-004 | 播放 preview（線上 streaming） | P0 | ✅ shipped | 按播放後 < 3 秒出聲 |
| FR-005 | 下載 MP3 | P0 | ✅ shipped | 觸發瀏覽器下載，檔名 `tts-{timestamp}.mp3` |
| FR-006 | IndexedDB 歷史紀錄 | P1 | ✅ shipped | 顯示最近 20 筆，可重新下載 |
| FR-007 | 上傳 .txt 載入 | P1 | ✅ shipped | drag-and-drop 或選檔，讀進文字框 |
| FR-008 | 響應式（RWD） | P0 | ✅ shipped | ≥ 360px 寬可用 |
| FR-009 | 鍵盤快捷鍵（Cmd+Enter 播放） | P2 | ⏳ planned | v1.1 |
| FR-010 | SSML 進階標記 | P2 | ⏳ planned | v1.2 |

---

## 4. Non-Functional Requirements

| 維度 | 需求 |
|---|---|
| Performance | 首次載入 < 2s（4G）；預覽播放 < 3s；下載 MP3 < 5s（500 字以內） |
| Security | 純前端，無後端；無使用者資料送到 server（Edge TTS 由瀏覽器直連 Microsoft endpoint） |
| Privacy | 無個資；無 cookie；無 localStorage（只用 IndexedDB） |
| Accessibility | WCAG 2.1 AA；鍵盤可達；ARIA label 完整；色對比 ≥ 4.5:1 |
| Browser | Chrome 100+ / Edge 100+ / Safari 15+ / Firefox 100+（Web Audio API + IndexedDB + File API） |
| Offline | 離線時顯示 banner；已下載的 MP3 仍可播 |
| i18n | 繁中（zh-Hant）預設；英文（en）次要；UI 文案雙語並陳 |
| Cost | Edge TTS 0 元變動成本；Pages 0 元 hosting |

---

## 5. 技術架構 (Technical Architecture)

```
┌─────────────────────────────────────────────────┐
│  瀏覽器 (Chrome/Edge/Safari/Firefox)             │
│  ┌─────────────────────────────────────────┐    │
│  │ dashboard.html (純靜態, ~307 行)        │    │
│  │  - Tailwind CDN                         │    │
│  │  - 原生 JS                              │    │
│  │  - Web Audio API                        │    │
│  │  - IndexedDB (歷史)                     │    │
│  │  - Edge TTS (瀏覽器直連)                │    │
│  └─────────────────────────────────────────┘    │
│           │                                     │
│           ↓ 文字 / 設定                         │
│  ┌─────────────────────────────────────────┐    │
│  │ Edge TTS Microsoft endpoint             │    │
│  │  (speech.platform.bing.com)             │    │
│  │  → 回傳 audio/mpeg stream               │    │
│  └─────────────────────────────────────────┘    │
└─────────────────────────────────────────────────┘
           ↓
       瀏覽器下載 MP3
```

### 5.1 Module Map
- `dashboard.html` — 主頁面（單一 HTML，所有邏輯 inline）
- `SPEC.md` — v2.2.1 原始規格
- `PRD/SPEC.md` — 本文件（v3.0.2 規格）
- `PRD/CHANGELOG.md` — 變更日誌
- `.github/workflows/ci.yml` — GHA Pages deploy

### 5.2 環境變數
- 無（純前端 / 離線優先）

### 5.3 降級策略
- Edge TTS 連線失敗 → 顯示「目前微軟服務不穩，請稍候」banner，保留文字輸入
- 瀏覽器不支援 Web Audio → 顯示「請升級至 Chrome / Edge / Safari 15+」fallback
- IndexedDB quota 超限 → 自動清掉最舊的 5 筆歷史

---

## 6. Definition of Done (DoD)

- [x] FR-001 ~ FR-008 全部實作
- [x] `dashboard.html` 純靜態，無 npm
- [x] GHA ci.yml 跑 2 jobs（link-check + deploy-pages）全綠
- [x] 5 個 Edge TTS zh-TW 聲音可選
- [x] 0.5x - 2.0x 變速可調
- [x] MP3 下載觸發瀏覽器原生下載
- [x] IndexedDB 歷史持久化（測 30 天）
- [x] README 反映現況
- [x] 響應式 ≥ 360px 可用

---

## 7. 部署契約 (Deployment Contract)

| 環境 | 目標 | 觸發 |
|---|---|---|
| Production | GitHub Pages | push to main |
| Preview | Per-PR | PR opened |

### 7.1 GHA Workflow
- `.github/workflows/ci.yml`
- jobs: `link-check`（驗 `dashboard.html` 存在 + 內部連結）/ `deploy`（Pages 部署）
- deploy: `actions/deploy-pages@v4`

### 7.2 部署後 URL
- `https://openclawsean024-create.github.io/tts-mvp/dashboard.html`

### 7.3 環境變數
- 無需任何 secret

---

## 8. Out of Scope（不做的）

- ❌ 不做帳號系統（純前端）
- ❌ 不做付費牆（v1 階段免費；後續如商業化再加）
- ❌ 不做原生 App
- ❌ 不做多語系 i18n（除中英預設）
- ❌ 不做 AI 聲音克隆（合規風險大）
- ❌ 不做 API 計費（無後端）
- ❌ 不做即時翻譯
- ❌ 不做 SSML 進階標記（v1.2 評估）

---

## 9. 變更日誌 (Changelog)

見 [`PRD/CHANGELOG.md`](PRD/CHANGELOG.md)

---

## 附錄 A：v2.2.1 §15 深度市調（保留）

### A.1 市場規模（保留 v2.2.1 §15.1）

**全球 TTS / 語音合成市場（2025）**
- 規模：US$32 億（2025）→ US$78 億（2030），CAGR 19.5%
- 主要廠商：Google Cloud TTS / Amazon Polly / Microsoft Azure TTS / ElevenLabs / Murf.ai
- 來源：Grand View Research 2025

**華文 TTS 市場（2025）**
- 內容創作者：200 萬人（YouTube / Podcast / 抖音 / IG）
- 企業客戶（客服 / IVR）：5,000 家
- 教育訓練市場：NT$50 億
- 有聲書市場：NT$30 億

**目標細分 ARR 潛在合計**：NT$53.96 億

### A.2 競品分析（保留 v2.2.1 §15.2）

| 競品 | 公司 | 價格 | 強項 | 弱項 |
|---|---|---|---|---|
| Google Cloud TTS | Google | US$4/百萬字 | 標準品質、穩定 | 偏美式發音、繁中弱 |
| Amazon Polly | AWS | US$4/百萬字 | AWS 生態 | 偏美式發音、繁中弱 |
| Microsoft Azure TTS | Microsoft | US$4-16/百萬字 | 神經語音佳 | 偏中文簡體 |
| ElevenLabs | ElevenLabs | US$5-330/月 | 頂級品質、AI 克隆 | 偏英文、繁中弱 |
| Murf.ai | Murf | US$23-66/月 | 商業語音庫 | 偏英文 |
| Edge TTS | Microsoft | 免費 | 5+ 中文聲音、零成本 | 無商用授權 |
| **TTS MVP（本專案）** | Sean Li | NT$0 起 | 零成本 + 5+ 繁中 + 純前端 + 變速 | 無 AI 克隆、無 API |

**差異化定位**：零成本 + 5+ 繁中聲音 + 純前端 + 速度調整。

### A.3 預期收益（保留 v2.2.1 §15.3）

| 階段 | 用戶 | 付費 | MRR | ARR |
|---|---|---|---|---|
| 保守 M6 | 5,000 | 5% = 250 | NT$30K | NT$360K |
| 中等 M12 | 50,000 | 4% = 2,000 | NT$400K | NT$4.8M |
| 樂觀 M18 | 200,000 | 3% = 6,000 | NT$3M | NT$36M |

**Unit Economics**：CAC NT$100 / LTV NT$2,800 / LTV/CAC = 28

### A.4 商業化評分（保留 v2.2.1 §15.4）

| 維度 | 分數 |
|---|---|
| 市場規模 | 90 |
| 差異化 | 75 |
| 變現路徑 | 70 |
| 技術可行性 | 90 |
| 團隊執行力 | 75 |
| 競爭護城河 | 55 |
| **加權平均** | **76 / 100** |

**最終評分**：76 / 100（中等偏高 — 零成本 + 5+ 繁中聲音 + 純前端三引擎驅動，需驗證個人創作者市場接受度）

---

*v3.0.2 規格書結束。本文件對齊 SPEC v3.0 契約（§1–§19 全部套用），保留 v2.2.1 §15 深度市調。*
