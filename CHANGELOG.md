---
title: Changelog — AI Team Build Guide
version: v1.2
date: 2026-04-10
status: public
---

# Changelog

本專案採 [semver-lite](#版本策略) 版本策略。所有對外公開的變更都會記錄在此檔。

---

## 版本策略

- **v1.x** — 穩定期，frontmatter 結構與檔案層級不破壞，現有使用者可無痛升級
- **v2.x** — 架構層重構才跳大版本，會在本檔以 `BREAKING` 標註並提供遷移指引
- **小數點後（v1.1 → v1.2）** — 內容修補、範例新增、踩坑補充、文件潤飾

## [v1.2] — 2026-04-10

### 新增
- 補齊開源標配：LICENSE (CC BY 4.0)、CONTRIBUTING.md、CODE_OF_CONDUCT.md
- 新增 4 類 GitHub issue 樣板：錯字回報、踩坑回報、新範例提案、案例分享
- README 新增英文 TL;DR、一句話定位、與 LangChain / AutoGen / Custom GPT 的對比表
- README 新增維護承諾段落（更新頻率、回應時間、版本策略、破壞性變更處理）
- README 新增免責聲明段落
- 建置手冊新增 Step 4.5「建立 editor 作為 L2 審核員」

### 修正
- 全檔 frontmatter 版本號同步至 v1.2、日期更新為 2026-04-10
- 03 建置手冊 / 04 範例檔案庫的日期佔位符 (`{今日}` / `{today, YYYY-MM-DD}`) 填實
- README 路徑 B 的「前提」段落上移為共通前提，避免讀者讀到「一個下午完成」承諾後才發現門檻
- CHANGELOG 改為公開簡化版（原內部修改清單已退出發佈目錄）

## [v1.1] — 2026-04-08（公開發佈預備版）

### 新增
- README「私人前言」段落，以第一人稱說明寫作動機
- 02 架構章節新增 Layer 編號 vs 載入順序的明確說明
- 03 建置手冊新增 Step 3「前置確認：你的 runtime 支援 slash commands 嗎」段落 + 五種 runtime 對照表
- 03 建置手冊 Step 7「測試標記法」取代抽象的「問規則優先級」
- 01 PRD §10 D6 補「已知限制：L2 共謀風險」段落
- 04 範例庫範例 3 Sub-Agent 的 `agents-knowledge/` 引用改為條件啟用
- 06 踩坑 12/13 標註「環境特定」（Windows + iCloud）

### 修正
- 脫敏：個人化代號 / 真實 domain / 流量數字 / 合約金額 改為通用佔位符
- 補上完整 `editor.md` 建立步驟（原版只在 Checklist 提到 editor，從未教怎麼建）
- 範例與用語通用化，適合任何使用者

## [v1.0] — 2026-04-08

- 首版建立
- 基於一年實戰經驗 + 60+ 系統變更日誌整理
- 七層架構模型、建置手冊、範例檔案庫、踩坑經驗四大主幹

---

## 未來版本規劃（Roadmap）

以下是目前在想的方向，歡迎在 [Discussions](../../discussions) 提意見：

- **v1.3** — 補 03 建置手冊的「Step 0：環境前置檢查」；04 範例庫補 troubleshooting 章節
- **v1.4** — 新增「案例展示」章節，收錄真實使用者建成的 AI Team（歡迎投稿 Issue）
- **v1.5** — 英文翻譯（整份或摘要版）
- **v2.0** — 若出現架構層重構才啟動（目前無計畫）

承諾：不為了刷版本號而刷版本號。沒有值得發的變更，就不發。
