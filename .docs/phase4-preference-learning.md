# Phase 4 — 偏好學習

> 🎯 **目標**：透過使用者的 A/B 選擇，自動學習個人化的語音偏好，並用 DPO 持續優化模型表現，形成閉環迭代。

---

## 核心思路

不追求一步到位的「最佳語音」，而是建立一個**持續學習的閉環**：

```mermaid
flowchart LR
    GEN["🔊 生成兩段語音<br/>不同 style 參數"] --> LISTEN["👂 使用者聽比較"]
    LISTEN --> CHOOSE["👆 選 A 或 B"]
    CHOOSE --> UPDATE["📊 更新偏好向量"]
    UPDATE --> DPO["🧠 DPO Fine-tune<br/>（累積到一定量）"]
    DPO --> GEN

    style DPO fill:#e8eaf6
```

每一輪使用者回饋，都讓系統更了解這位使用者喜歡什麼樣的聲音。

---

## 1. 偏好向量

把使用者的偏好分解為五個可解釋的維度：

| 維度 | 代號 | 衡量什麼 |
|------|------|----------|
| 自然度 | `p_natural` | 語音聽起來自不自然 |
| 親密感 | `p_intimate` | 是否有「靠近耳邊」的感覺 |
| 角色一致性 | `p_character` | 聲音是否符合角色設定 |
| ASMR 風格 | `p_ASMR` | 耳語/氣聲/低語的程度 |
| 情緒契合 | `p_emotion_match` | 情緒表達是否合適 |

**重點**：不要求使用者直接打分！每個維度都是從 pairwise A/B 選擇中**隱式推斷**出來的。

---

## 2. Pairwise 偏好蒐集

### 互動介面概念

```
┌─────────────────────────────────────────────────────┐
│  💬 「今天你還好嗎？我來陪你說說話。」                    │
│                                                     │
│  ┌─────────────────┐  ┌─────────────────┐          │
│  │  ▶ 版本 A        │  │  ▶ 版本 B        │          │
│  │  breathiness=0.7 │  │  breathiness=0.4 │          │
│  │  closeness=0.8   │  │  closeness=0.5   │          │
│  │  rate=0.8        │  │  rate=1.0         │          │
│  └─────────────────┘  └─────────────────┘          │
│                                                     │
│       [ 🅰️ 比較喜歡 A ]  [ 🅱️ 比較喜歡 B ]  [ 差不多 ]  │
└─────────────────────────────────────────────────────┘
```

### 訊號來源

| 訊號 | 類型 | 可靠度 |
|------|------|--------|
| A/B 直接選擇 | 顯式 | ⭐⭐⭐ 最高 |
| Replay 次數 | 隱式 | ⭐⭐ 中等 |
| 停留時長 | 隱式 | ⭐ 較低 |
| 跳過率 | 隱式 | ⭐ 較低 |

---

## 3. Preference Model 架構

### PrefNet（Twin Neural Network）

```mermaid
flowchart TB
    A["Mel Spectrogram A"] --> EA["GRU / Transformer<br/>Encoder"]
    B["Mel Spectrogram B"] --> EB["GRU / Transformer<br/>Encoder<br/>(共享權重)"]
    EA --> DIFF["反對稱比較<br/>f(A,B) = -f(B,A)"]
    EB --> DIFF
    DIFF --> PROB["P(A ≻ B)<br/>偏好機率 0–1"]
```

**反對稱性保證**：`f(A,B) = -f(B,A)`，確保比較結果不受輸入順序影響。

---

## 4. DPO（Direct Preference Optimization）

收集到足夠的偏好對後，用 DPO 微調 TTS 模型：

### 什麼是 DPO？

一種不需要額外訓練 reward model 的偏好優化方法：

```mermaid
flowchart LR
    PAIRS["200+ 偏好對<br/>A ≻ B"] --> DPO["DPO 訓練"]
    REF["Frozen 參考模型"] --> DPO
    DPO --> BETTER["更新後模型<br/>生成分佈向偏好靠攏"]
```

### 所需資料量

> 💡 只需要 **~200 preference pairs/round** 的 iterative DPO，就能顯著提升語音自然度。

### FPO 改進

相比 utterance-level（整句）DPO，**Fine-grained PO** 把問題定位到 segment 級別：

| 方法 | 粒度 | 效率 | 效果 |
|------|------|------|------|
| DPO | 整句 | 一般 | NMOS 基線 |
| FPO | 片段（哪幾秒） | 更高 | NMOS +0.10 |

---

## 5. 完整更新流程

```mermaid
stateDiagram-v2
    [*] --> 生成語音對
    生成語音對 --> 使用者選擇
    使用者選擇 --> 更新偏好向量: online Bayesian / EMA

    更新偏好向量 --> 採樣Style: 以 p_u 為 condition
    採樣Style --> 生成語音對

    更新偏好向量 --> 累積判斷: 是否達到 batch size?
    累積判斷 --> DPO微調: ✅ 達到 200 pairs
    累積判斷 --> 生成語音對: ❌ 繼續蒐集

    DPO微調 --> 模型更新
    模型更新 --> 生成語音對: 新模型上線
```

### 流程說明

1. 每次使用者做選擇，立即用 EMA（指數移動平均）更新偏好向量
2. 根據更新後的偏好向量，調整下一輪語音生成的 style 參數
3. 偏好對累積到 200 對時，觸發一輪 DPO fine-tune
4. 模型更新後，生成分佈往使用者偏好的方向移動

---

## 本階段的里程碑

- [ ] 建立 pairwise A/B 測試介面（FastAPI + 簡易前端）
- [ ] 實作偏好向量 EMA 更新
- [ ] 建立 DPO 訓練 pipeline（200 pairs → trigger fine-tune）
- [ ] 驗證：多輪對話後，style parameter 是否漂移至偏好區

> 📅 建議時程：**Week 8–12**
