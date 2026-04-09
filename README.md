---
title: AI Team Build Guide
version: v1.2
date: 2026-04-10
authors: Leevent
status: living document
license: CC-BY-4.0
tags: [AI-Team, PRD, build-guide, architecture, markdown-agents]
---

# AI Team Build Guide

> **Build your own AI agent team with just markdown files — no framework, no code, no vendor lock-in.**
> 用純 markdown 檔案建立你自己的 AI agent 團隊 — 不寫框架、不寫程式、不綁平台。

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)
[![Docs: Traditional Chinese](https://img.shields.io/badge/docs-zh--TW-blue.svg)](README.md)
[![Status: Living Document](https://img.shields.io/badge/status-living%20document-brightgreen.svg)](CHANGELOG.md)

---

## English TL;DR

This is a practical guide to building a personal "AI Agent Team" on top of runtimes like Claude Code, Cursor, or Aider. The core idea is radical in its simplicity:

**An agent is a markdown file. A skill is a markdown file. A rule is a markdown file. Everything lives in git.**

No Python framework. No orchestration layer. No vendor dashboard. Just folders, files, and a disciplined loading order. The guide distills one year of real-world iteration (60+ change logs) into a seven-layer architecture, a step-by-step build manual, a template library, and a curated list of pitfalls.

The main content below is in **Traditional Chinese** (no English translation yet — contributions welcome via [Issues](../../issues)).

### Why this exists

Most "multi-agent framework" tutorials push you into Python boilerplate before you've validated whether you actually need multi-agent at all. This guide takes the opposite path: **start with files, see if it works for your workflow, then decide what to automate.**

### Who it's for

- Solo consultants, founders, freelancers doing 5+ context switches a day
- People already using Claude Code / Cursor / Aider ≥ 2 weeks
- Anyone tired of losing good prompts in Notion / bookmarks / chat history

### Who it's NOT for

- Absolute beginners who've never edited a local file
- Teams looking for an enterprise-grade multi-agent SaaS
- People who expect full automation with zero human review

---

## 一句話定位（中文）

> **「把 agent、skill、rule、memory 全部塞進 markdown 檔，再用載入順序把它們串起來。」**
> 不寫框架、不綁平台、git 可追蹤、IDE 可直接開。

---

## vs 其他方案（為什麼選這個）

| 方案 | 需要寫程式 | 版本控制 | 跨工具遷移 | 學習曲線 | 成本 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| **AI Team Build Guide（本方案）** | ❌ | ✅ git 原生 | ✅ 任何 runtime | 低（會 markdown 就能開始） | 僅 runtime 訂閱費 |
| LangChain / AutoGen | ✅ Python | ⚠️ 程式碼 + 設定分離 | ❌ 綁 framework | 中高 | runtime + 開發時間 |
| Custom GPT / Claude Project | ❌ | ❌ GUI 綁定 | ❌ 綁單一平台 | 低 | 綁訂閱 |
| Notion AI / 筆記軟體 AI | ❌ | ❌ SaaS 黑盒 | ❌ 綁單一平台 | 低 | 綁訂閱 |
| 自建 Prompt 資料夾 | ❌ | ✅ | ✅ | 極低 | 免費 | 但沒調度、沒執行層、沒記憶 |

**核心差異**：本方案是「檔案系統 + 載入順序」就是架構本身，沒有黑盒。任何時候你都可以 `cat` 看清楚 agent 為什麼這樣行動。

---

## 私人前言（先讀這個）

有人在 Messenger 上問我：「你的 AI agent 是一個 md 檔，然後會調用 skill，這樣的設計嗎？」

我想了一下發現，這個問題沒辦法三句話說清楚。

於是有了這份文件。

它不是什麼最佳實踐，也不是業界標準。它是我自己過去一年踩坑、推翻、重來、再踩坑的紀錄。我把每次「啊原來是這樣」的瞬間寫進系統變更日誌，現在只是把那 60 幾篇日誌的精華整理出來，讓你不用走我一樣的彎路。

讀的時候有兩件事想先說：

第一，**這不是要你照抄**。每個人的工作流不一樣，硬抄別人的架構會卡。請把這份文件當「思考框架」而不是「複製清單」。看到「我寫了哪些 sub-agent」的時候，不是要你也建一樣的，而是想：「我每天反覆做哪些事？這些事可以怎麼角色化？」

第二，**這份文件本身就是一個小型 AI Team**。README 是入口層、01-06 是領域章節、範例庫是 skill library、踩坑紀錄等同 memory + rules。如果你看完還是覺得抽象，可以反過來看「這份文件是怎麼組織的」——它本身就是答案的縮影。

如果你照著做，做了不滿意，那也很正常。我自己也是改了 8 次架構才有現在這個樣子。

開工愉快。

---

## 這份文件要解決什麼

你已經會用 ChatGPT/Claude，但發現：

- 單次對話無法累積知識，每次都要重講脈絡
- 角色混淆：同一個 Agent 一下當行銷、一下當工程師，品質不穩
- Prompt 散落各處：有的在收藏夾、有的在筆記、有的在 Notion
- 品質把關靠直覺：不知道什麼時候該回頭檢查
- 複製貼上疲勞：重複性工作越來越多，但工具化沒起色

**AI Team 的核心主張**：**把「Agent」視為 md 檔 + 調用 Skill**，用檔案系統取代散落的 prompt，用檔案層級取代隨意的 prompt 嵌套，用組織架構取代工具膠水。

---

## 核心設計哲學（一句話）

> **「全部塞進 md 檔，但記得梳理先後邏輯」**

這句話拆開來看：

| 子句 | 含義 |
| ---- | ---- |
| 全部塞進 md 檔 | 身份、流程、規則、記憶、人格，都是 markdown — 人類可讀、Git 可追蹤、LLM 可直接載入 |
| 梳理先後邏輯 | frontmatter → 啟動步驟 → 呼叫 skill → L1 自檢 → L2 交叉 → L3 人工 → 寫入記憶，每一步有嚴格順序 |
| 檢查前後邏輯判定問題 | 同一個 Agent 讀到 A 規則和 B 規則衝突時，必須有明確的優先級（規則層 > skill 層 > 記憶層） |

---

## 閱讀導航

| 章節 | 適合讀者 | 核心產出 |
| ---- | ---- | ---- |
| [01 PRD 產品需求文件](01_PRD_產品需求文件.md) | 決定「要不要做」的人 | 目標、非目標、使用者、功能清單、成功指標 |
| [02 架構設計 — 核心概念與七層模型](02_架構設計_核心概念與七層模型.md) | 想理解為什麼這樣設計的人 | 七層架構圖、載入順序、檔案職責對照 |
| [03 建置手冊 — 從零到一](03_建置手冊_從零到一.md) | 想動手做的人 | 10 個步驟、每步可驗收、checklist |
| [04 範例檔案庫](04_範例檔案庫.md) | 不想從頭寫的人 | 7 種檔案範本（CLAUDE.md、主管、Sub-agent、Skill、Persona、Rule、Memory） |
| [05 進階 — 審核機制與自主學習](05_進階_審核機制與自主學習.md) | 已經跑起來想深化的人 | L1/L2/L3 審核、學習閉環、記憶分層 |
| [06 踩坑經驗與最佳實踐](06_踩坑經驗與最佳實踐.md) | 想少走彎路的人 | 基於 60+ 真實變更日誌的經驗清單 |

---

## 三種建議閱讀路徑

> **共通前提（路徑 B/C 必讀）**：你必須是已經在使用 Claude Code、Cursor、Aider 之一的人，且至少跑過幾次 sub-agent 委派或 custom prompt。完全新手請先走路徑 A 評估，或先補基礎工具教學再回來。路徑 A 無此限制。

### 路徑 A：決策型（15 分鐘）

我只想評估要不要花時間建這個：

1. 讀 01 PRD 的「背景」「目標」「非目標」三節
2. 跳讀 02 的「七層架構圖」
3. 直接看 06 的「常見錯誤」前 5 條

### 路徑 B：實作型（一個下午）

我想今天就開始跑第一個版本：

1. 快速掃 02 架構設計（20 分鐘）
2. 跟著 03 建置手冊的 Step 1-5 做一遍（一小時）
3. 從 04 範例庫複製對應範本（30 分鐘）
4. 跑通第一個 Sub-agent 任務
5. 遇到問題查 06

### 路徑 C：系統型（一週）

我要建完整架構，包含自主學習：

1. 全讀 01、02（半天，打底）
2. 03 建置手冊做完 Step 1-8（三天，主體）
3. 讀 05 進階，補 L2 自動化與記憶分層（一天）
4. 回頭讀 06，回顧設計決策（半天）
5. 跑一週後做第一次盤點

---

## 維護承諾（Maintenance Commitments）

這是一份「活的文件」，承諾如下：

| 項目 | 承諾 |
| ---- | ---- |
| **更新頻率** | 每季度（3 個月）做一次審核，修補壞連結、更新過時內容、加入新踩坑 |
| **回饋回應時間** | Issues 7 天內首次回應；PR 14 天內 review |
| **版本策略（semver-lite）** | `v1.x` 穩定期不破壞 frontmatter 結構與檔案層級；`v2.x` 才跳大版本；小數點後是內容修補 |
| **破壞性變更** | 若 `v2.x` 發生，會在 CHANGELOG 明確標註 `BREAKING` 並提供遷移指引 |
| **回饋管道** | GitHub Issues / GitHub Discussions |
| **維護者** | [@Leevent](https://github.com/Leevent)（個人維護，不是團隊） |

---

## 如何貢獻

任何形式的貢獻都歡迎——錯字修復、踩坑補充、新範例、翻譯、案例分享。

請先讀 [CONTRIBUTING.md](CONTRIBUTING.md) 與 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。

**快速入口**：

- 🐛 [錯字 / 死連結 / 事實錯誤](../../issues/new?template=bug_or_typo.yml)
- 🕳️ [踩坑回報](../../issues/new?template=pit_report.yml)
- ✨ [新範例 / 新章節提案](../../issues/new?template=feature_request.yml)
- 🌱 [案例分享](../../issues/new?template=case_study.yml)
- 💬 [開放式討論 (Discussions)](../../discussions)

---

## 版本紀錄

| 版本 | 日期 | 變更 | 備註 |
| ---- | ---- | ---- | ---- |
| v1.0 | 2026-04-08 | 首版建立 | 基於一年實戰經驗整理 |
| v1.1 | 2026-04-08 | 公開發佈預備版 | 脫敏 + 新手體驗修補 + 私人前言 |
| v1.2 | 2026-04-10 | 第二輪審核修補 + 公開化 | 版本號同步、佔位符填實、前提段落上移、補齊開源標配、README 雙語化 + 對比表 + 維護承諾 |

完整變更見 [CHANGELOG.md](CHANGELOG.md)。

---

## 授權

本專案採用 **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)** 授權。

你可以自由：

- **分享** — 以任何媒介或格式複製、發行本作品
- **改作** — 重混、轉換本作品、依本作品建立新作品（可商業使用）

惟需遵守以下條件：

- **標示姓名** — 引用時請標註 "AI Team Build Guide" 並連回本 repo

不適用「禁止原樣轉售」的額外限制——CC BY 4.0 允許商業使用，請尊重原作者標示即可。

---

## 免責聲明

這份文件紀錄的是**一個人**的建置經驗，不是業界標準，也不是最佳實踐。請把它當「參考框架」而非「照抄清單」。你的工作流、產業、runtime 可能需要不同的調整。作者不對照著做後的任何結果負責——包括但不限於時間浪費、成本爆炸、或架構打掉重練。

有疑慮先在 Issue 問清楚再動手。
