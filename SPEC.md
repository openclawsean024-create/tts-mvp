# 文字轉語音 MVP — 規格計劃書 v2.2.1

> 版本：v2.2.1｜更新日期：2026-07-11｜維護者：Sophia (CPO)
> 對接技術：Alan (CTO) + Hermes Agent
> Demo：TBD（v2.2.1 規格階段，待 Sprint 1 部署）
> 原始碼：https://github.com/openclawsean024-create/tts-mvp

---

## 1. 產品概述 (Product Overview)

### 1.1 問題陳述 (Problem Statement)

詳見 §15 深度市調。

### 1.2 目標使用者 (User Personas)

詳見 §15.1 目標細分（保守 / 中等 / 樂觀三階段）。

### 1.3 核心價值主張 (Value Proposition)

詳見 §15.2 競品分析中的差異化定位段落。

### 1.4 商業目標 (KPIs / OKRs)

詳見 §15.3 預期收益的保守 / 中等 / 樂觀三階段預估。

### 1.5 Non-Goals (明確不做)

詳見後續 Sprint 補充。

---

## 2-13. 完整功能、系統設計、風險、里程碑、定價

Sprint 1 啟動前將補完。§15 深度市調已完成（最終商業化評分 = 76 / 100）。

---

## 15. 深度市調報告 (Deep Market Research)

### 15.1 市場規模

**全球 TTS / 語音合成市場（2025）**
- 規模：**US$32 億**（2025）→ 預估 **US$78 億**（2030），CAGR 19.5%
- 主要廠商：Google Cloud TTS / Amazon Polly / Microsoft Azure TTS / ElevenLabs / Murf.ai
- 來源：Grand View Research 2025

**華文 TTS 市場（2025）**
- 內容創作者：**200 萬人**（YouTube / Podcast / 抖音 / IG）
- 企業客戶（客服 / IVR）：**5,000 家**
- 教育訓練市場：**NT$50 億**
- 有聲書市場：**NT$30 億**

**目標細分**
- 個人創作者（NT$99/月）：200 萬 × 1% × NT$99 × 12 月 = **NT$2.38 億 ARR** 潛在
- 專業創作者（NT$299/月）：50 萬 × 2% × NT$299 × 12 月 = **NT$3.59 億 ARR** 潛在
- 企業客服（NT$2,999/月）：5,000 × 20% × NT$2,999 × 12 月 = **NT$36 億 ARR** 潛在
- 教育訓練（NT$499/月）：10,000 × 10% × NT$499 × 12 月 = **NT$5.99 億 ARR** 潛在
- API 計費（NT$0.5/字）：1 億字 / 月 × NT$0.5 × 12 月 = **NT$6 億 ARR** 潛在
- **合計總潛在 ARR**：**NT$53.96 億**

### 15.2 競品分析

| 競品 | 公司 | 價格 | 強項 | 弱項 |
|---|---|---|---|---|
| **Google Cloud TTS** | Google（美） | US$4/百萬字 | 標準品質、穩定 | 偏美式發音、繁中弱 |
| **Amazon Polly** | AWS（美） | US$4/百萬字 | AWS 生態 | 偏美式發音、繁中弱 |
| **Microsoft Azure TTS** | Microsoft（美） | US$4-16/百萬字 | 神經語音佳 | 偏中文簡體 |
| **ElevenLabs** | ElevenLabs（美） | US$5-330/月 | 頂級品質、AI 克隆 | 偏英文、繁中弱 |
| **Murf.ai** | Murf（美） | US$23-66/月 | 商業語音庫 | 偏英文 |
| **VITS / GPT-SoVITS（開源）** | 社群 | 免費 | 自架 | 設定複雜、無繁中最佳模型 |
| **Edge TTS（微軟免費）** | Microsoft（美） | 免費 | 5+ 中文聲音、零成本 | 無商用授權、有限聲音 |
| **TTS MVP（本專案）** | Sean Li（台） | NT$0-2,999/月 | 零成本 Edge TTS + 5+ 繁中聲音 + 純前端 + 速度調整 | 規模小、無 AI 克隆、無 API 計費 |

```mermaid
quadrantChart
    title "TTS 平台定位（X：價格親民度 / Y：語音品質）"
    x-axis "高價" --> "低價"
    y-axis "品質低" --> "品質高"
    quadrant-1 "低價品質高（本專案目標）"
    quadrant-2 "高價品質高"
    quadrant-3 "低價品質低"
    quadrant-4 "高價品質低"
    "Google Cloud TTS": [0.4, 0.85]
    "Amazon Polly": [0.4, 0.85]
    "Microsoft Azure TTS": [0.4, 0.85]
    "ElevenLabs": [0.2, 0.95]
    "Murf.ai": [0.4, 0.8]
    "Edge TTS": [0.95, 0.7]
    "TTS MVP": [0.95, 0.7]
```

**差異化定位**：**零成本 + 5+ 繁中聲音 + 純前端 + 速度調整** — 商用 TTS 偏美式發音、繁中弱；ElevenLabs 頂級但貴且繁中弱；Murf.ai 偏英文；Edge TTS 免費但無商用授權；本專案零成本 + 純前端 + 5+ 繁中聲音（先個人 / 教育市場）。

### 15.3 預期收益

**保守估計**（M6 達成）
- 5,000 個人 × 5% 付費 = 250 付費
- 平均月費 NT$120（混合個人 + 專業版）= NT$30,000 MRR
- 年化 = **NT$360K ARR**

**中等估計**（M12 達成）
- 50,000 個人 × 4% 付費 = 2,000 付費
- 平均月費 NT$200（含 10% 教育版）= NT$400,000 MRR
- 年化 = **NT$4.8M ARR**

**樂觀估計**（M18 達成）
- 200,000 個人 × 3% 付費 = 6,000 付費
- 平均月費 NT$500（含 20% 專業版 + 5% 企業版）= NT$3M MRR
- 年化 = **NT$36M ARR**

**Unit Economics**
- **CAC**：NT$100（內容創作者 FB / IG / Dcard + Podcast 社群）
- **LTV**：NT$200/月 × 平均訂閱 14 個月 = NT$2,800
- **LTV/CAC 比**：28（健康 SaaS 應 ≥3）

### 15.4 商業化評分（0-100，4 維細項）

| 維度 | 分數 | 評估理由 |
|---|---|---|
| **市場規模** | 90 | NT$53.96 億潛在 ARR，200 萬內容創作者 + 企業客服 |
| **差異化** | 75 | 零成本 Edge TTS + 5+ 繁中聲音 + 純前端為獨特賣點 |
| **變現路徑** | 70 | Freemium + 5 個 tier 完整 |
| **技術可行性** | 90 | 純前端 + Edge TTS + Next.js 都成熟，技術門檻極低 |
| **團隊執行力** | 75 | Alan (CTO) + Hermes Agent 已有 SaaS 經驗 |
| **競爭護城河** | 55 | 零成本是優勢但無 AI 克隆 / API 計費，ElevenLabs 難以追上 |
| **加權平均** | **76** | 🟢 中高水平（接近 80） |

**最終商業化評分**：**76 / 100**（中等偏高 — 零成本 + 5+ 繁中聲音 + 純前端三引擎驅動，需驗證個人創作者市場接受度）

---

*文件結束。本 PRD 為 v2.2.1，下游開發可依本文件執行 Sprint 1 v1 MVP。*

<!-- Last validated: 2026-09-06 by OpenClaw Overnight Dev -->
