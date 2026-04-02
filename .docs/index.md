# 🎙️ Preference-Driven Role Interactive Whisper TTS — MVP 技術文件

歡迎來到 **TTS ASMR** 專案文件中心。

本專案的目標是打造一個 **角色互動式、ASMR/耳語風格、偏好驅動** 的語音合成系統。
我們不從零開始訓練大型 TTS 模型，而是在成熟的開源模型之上，搭建控制層、偏好層與評測層，快速驗證概念。

---

## 📐 系統架構總覽

系統由五個水平分層模組組成，每層可獨立開發與驗證：

| 層級 | 模組 | 說明 |
|------|------|------|
| Layer 5 | 使用者介面 & 對話管理 | 角色設定、對話流程 |
| Layer 4 | 偏好學習模組 | Preference Model + DPO |
| Layer 3 | 自動評測器 | Objective + Proxy Evaluator |
| Layer 2 | 可控聲學模型 | Backbone + Style Controller |
| Layer 1 | 資料層 | 底座語音 + 耳語風格 + 角色資料 |

> 詳細架構圖與說明請見 [系統架構](./architecture.md)

---

## 📚 文件導覽

### 核心模組文件

| # | 文件 | 說明 |
|---|------|------|
| 0 | [系統架構](./architecture.md) | 整體架構、模組關係圖、串流設計 |
| 1 | [Phase 1 — 資料策略](./phase1-data-strategy.md) | 資料來源、標注方法、資料 pipeline |
| 2 | [Phase 2 — 可控聲學模型](./phase2-acoustic-model.md) | Backbone 選型、風格控制軸、訓練策略 |
| 3 | [Phase 3 — 自動評測器](./phase3-evaluator.md) | 客觀指標、偏好代理、評測 Dashboard |
| 4 | [Phase 4 — 偏好學習](./phase4-preference-learning.md) | 偏好向量、DPO、個人化閉環 |
| 5 | [Phase 5 — 推論加速](./phase5-inference-acceleration.md) | NVFP4 量化、串流架構、延遲設計 |

### 專案管理

| 文件 | 說明 |
|------|------|
| [開發路線圖](./roadmap.md) | 各 Phase 的時間線、里程碑、驗收標準 |
| [風險管理](./risks.md) | 技術風險與對應緩解策略 |

---

## 🔗 連結

- [GitHub Repository](https://github.com/Grasonyang/tts-asmr)
