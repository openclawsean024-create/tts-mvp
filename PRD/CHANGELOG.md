# Changelog · tts-mvp PRD

所有 PRD / SPEC 變更記錄於此。最新在上。

---

## [v3.0.2] · 2026-09-06 · fleet-upgrade

### Added（新增）
- §1 產品概述（v3.0 結構：問題 / Persona / Value Prop / KPIs / Non-Goals）
- §2 使用者場景與流程（5 個 User Stories：US-001 ~ US-005）
- §3 功能需求（10 個 FR + 驗收條件，6 P0 + 2 P1 + 2 P2）
- §4 Non-Functional Requirements（8 維度：Performance / Security / Privacy / Accessibility / Browser / Offline / i18n / Cost）
- §5 技術架構（瀏覽器 → Edge TTS Microsoft endpoint 流程圖 + 降級策略）
- §6 Definition of Done（9 條 checkbox）
- §7 部署契約（Pages 部署 + URL + 環境變數）
- §8 Out of Scope（8 條明確排除）
- §9 變更日誌（即本文件）
- 附錄 A：v2.2.1 §15 深度市調（市場 / 競品 / 收益 / 評分 = 76）完整保留
- 版本號升級 v2.2.1 → v3.0.2
- 標頭加入 fleet-upgrade 標記 + 部署目標明確為 GitHub Pages

### Changed（變更）
- 升級對齊 SPEC v3.0 契約（fleet 統一規格）
- 部署目標從「待部署」→ **GitHub Pages**（純靜態）
- 結構重整：v2.2.1 散落式章節 → v3.0.2 9 章標準結構

### Status
- 純靜態 HTML 1 個入口（dashboard.html, ~307 行）
- Edge TTS 整合（5+ 繁中聲音）
- 0.5x - 2.0x 變速 slider
- MP3 下載（瀏覽器原生）
- IndexedDB 歷史（20 筆）
- 響應式 ≥ 360px
- GHA: ✅ ci.yml 建立（Pages deploy）

---

## [v2.2.1] · 2026-07-11 · 規格階段

### Added
- §1 產品概述（5 子節）
- §15 深度市調（4 子節：市場規模 / 競品分析 / 預期收益 / 商業化評分）
- 商業化評分：76 / 100
- 潛在 ARR：NT$53.96 億

### Status
- 規格階段，無 demo
- 後續 Sprint 1 預計部署純前端 MVP

### Notes
- sweet spot：中等（76 分）｜建議動作：MVP 驗證市場接受度

---

*本文件由 fleet-upgrade worker 於 2026-09-06 自動生成。*
