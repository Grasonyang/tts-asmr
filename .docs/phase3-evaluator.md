# Phase 3 — 自動評測器

> 🎯 **目標**：建立自動化的品質評估系統，讓每次模型迭代都能快速得到多維度的回饋，減少對人工聽測的依賴。

---

## 為什麼需要自動評測？

| 問題 | 只靠人工聽測 | 加入自動評測 |
|------|------------|------------|
| 速度 | 太慢（每次需要人聽） | ⚡ 批次自動計算 |
| 成本 | 太貴（無法批次測試） | 💰 幾乎零成本 |
| 一致性 | 不同人偏好差異大 | 📏 客觀評分穩定 |

但要注意：自動評測器**不能取代人工評估**，它的定位是「快速篩選明顯失敗案例」。

---

## 雙層評測架構

```mermaid
graph TB
    subgraph "Objective Layer（自動計算）"
        WER["📝 WER/CER<br/>聽懂率"]
        PS["🎼 Prosody Score<br/>韻律品質"]
        SC["🎤 Speaker Consistency<br/>音色一致性"]
        EA["😊 Emotion Match<br/>情緒準確度"]
        WS["🌬️ Whisper Style<br/>耳語風格評分"]
    end

    subgraph "Preference Layer（代理人類）"
        PN["🔄 PrefNet<br/>A/B 偏好預測"]
        MR["⭐ MOS Reward<br/>自然度評分"]
        AS["✨ ASMR Score<br/>親密感評分"]
    end

    WER & PS & SC & EA & WS --> Dashboard["📊 Dashboard"]
    PN & MR & AS --> Dashboard
```

---

## Objective Layer（客觀指標）

這些指標可以完全自動計算，不需要任何人工介入：

### 📝 語意可懂度（WER/CER）

- **量什麼**：合成語音是否能被正確辨識
- **工具**：Whisper large-v3 / faster-whisper
- **閾值**：WER < 5% 為合格

### 🎼 韻律品質（TTScore）

- **量什麼**：不需參考音訊的韻律智能度評估
- **特色**：Reference-free，適合大規模使用

### 🎤 音色一致性（Speaker Consistency）

- **量什麼**：改變情緒後，音色是否仍然像同一個人
- **方法**：用 SpeakerEncoder 提取 embedding，計算前後 cosine similarity
- **閾值**：cosine sim > 0.85 為合格

### 😊 情緒準確度（Emotion Match）

- **量什麼**：合成語音的 arousal/valence/dominance 是否符合目標
- **工具**：WavLM-based SER 模型（如 wav2small）
- **方法**：比較目標情緒向量與 SER 推斷結果的距離

### 🌬️ 耳語風格（Whisper Style）

- **量什麼**：是否具備 whisper-like 聲學特徵
- **方法**：用 WAD + WhispSynth 資料訓練二元分類器
- **特徵**：低 F0 能量、高 turbulence、低 harmonic-to-noise ratio

---

## Preference Layer（偏好代理）

這些指標嘗試模擬人類的主觀判斷：

### 🔄 PrefNet（Pairwise Preference Score）

- **量什麼**：給兩段音訊，預測人類更偏好哪一段
- **架構**：Twin GRU / Twin Transformer，確保反對稱性 `f(A,B) = -f(B,A)`

```mermaid
flowchart LR
    A_audio["音訊 A"] --> EncA["Encoder"]
    B_audio["音訊 B"] --> EncB["Encoder<br/>(共享權重)"]
    EncA --> Compare["比較層<br/>(反對稱)"]
    EncB --> Compare
    Compare --> Score["P(A ≻ B)<br/>0–1 機率值"]
```

### ⭐ MOS Reward（自然度評分）

- **量什麼**：單段語音的整體自然度
- **方法**：用 semi-scalar MOS 模型預測

### ✨ ASMR Perceptual Score

- **量什麼**：耳語親密感的主觀品質
- **方法**：針對 ASMR 風格特化訓練的 MOS 預測器

---

## 評測 Dashboard

每次 DPO fine-tune 後，自動對固定測試集生成語音並計算所有指標：

```mermaid
flowchart LR
    FT["DPO Fine-tune<br/>完成"] --> GEN["生成語音<br/>50 條固定測試句"]
    GEN --> EVAL["計算所有指標"]
    EVAL --> RADAR["Radar Chart<br/>各維度視覺化"]
    EVAL --> TRACK["W&B / MLflow<br/>版本間追蹤"]
```

### Dashboard 包含什麼？

| 項目 | 說明 |
|------|------|
| Radar Chart | 一張圖看各維度強弱 |
| 趨勢圖 | 各指標隨版本變化的走勢 |
| Failure Case | 自動標記分數異常低的樣本 |
| A/B 比較 | 前後版本的 side-by-side 聽測 |

---

## ⚠️ Goodhart's Law 警告

> 當一個指標變成優化目標時，它就不再是一個好指標。

如果直接把 SER classifier accuracy 當作 reward 最大化：
- ❌ 模型可能學會「誇張表演」來欺騙分類器
- ❌ 生成的語音聽起來不自然但分數很高

**正確做法**：
- ✅ 自動評測器用於**篩選明顯失敗案例**
- ✅ 最終品質仍需**週期性人工 A/B 評估**
- ✅ 不要只依賴單一指標

---

## 本階段的里程碑

- [ ] 部署 WER 評測（Whisper large-v3 / faster-whisper）
- [ ] 整合 WavLM-SER 作為 emotion match 評分
- [ ] 訓練 Whisper Style Classifier
- [ ] 建立 PrefNet（twin GRU）
- [ ] 建立評測 Dashboard（W&B / MLflow）

> 📅 建議時程：**Week 6–8**（可與 Phase 2 並行）
