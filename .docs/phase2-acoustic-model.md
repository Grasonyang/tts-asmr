# Phase 2 — 可控聲學模型

> 🎯 **目標**：在成熟的 TTS backbone 上加入可解釋的風格控制層，實現對耳語 / ASMR 風格的精細調節，同時保持音色一致性。

---

## 核心策略

不從零訓練 TTS backbone，而是：

```mermaid
graph LR
    A["成熟開源模型<br/>(CosyVoice2)"] --> B["加入 Style<br/>控制層"]
    B --> C["GRL 解耦<br/>音色 vs 情緒"]
    C --> D["三階段<br/>漸進訓練"]
    D --> E["🎙️ 可控 ASMR<br/>語音合成"]
```

---

## 1. Backbone 選型

### 候選模型比較

| 模型 | 架構 | 情緒控制 | 串流支援 | 授權 |
|------|------|----------|----------|------|
| **CosyVoice2** ✅ | LLM + Flow Matching | 參考音訊遷移 | ✅ | Apache 2.0 |
| IndexTTS2 | AR + Non-AR | GRL 解耦 | 部分 | 研究授權 |
| GLM-TTS | LLM + Flow | RL 增強 | ✗ | 開源 |
| StyleTTS2 | Diffusion + WavLM | Style vector | ✗ | MIT |

### 為什麼選 CosyVoice2？

- ✅ **串流支援好** — 即時互動場景必備
- ✅ **中英文雙語** — 符合產品需求
- ✅ **社群活躍** — 問題容易找到解答
- ✅ **Apache 2.0** — 商業授權友善

> 搭配 IndexTTS2 的 GRL 解耦概念，加入情緒/音色分離層。

---

## 2. 可控參數空間

定義六個可解釋的連續控制軸，而不是黑盒 embedding：

```mermaid
graph TB
    subgraph "六軸控制空間"
        B["🌬️ breathiness<br/>0–1<br/>氣聲比例 · 耳語感核心"]
        C["🎧 closeness<br/>0–1<br/>近耳 vs 遠場"]
        W["🔥 warmth<br/>0–1<br/>低頻豐富度"]
        PM["🎵 pitch_mean<br/>Hz offset<br/>聲線高低"]
        PV["📈 pitch_variance<br/>0–1<br/>音高起伏"]
        SR["⏱️ speaking_rate<br/>0.5–2.0<br/>語速"]
    end
```

### 各軸詳細說明

| 參數 | 範圍 | 聽覺效果 | ASMR 場景建議 |
|------|------|----------|---------------|
| `breathiness` | 0–1 | 氣聲比例，聲帶鬆緊 | 0.6–0.9（核心控制項） |
| `closeness` | 0–1 | 感知距離（近耳感） | 0.7–1.0（靠近耳邊） |
| `warmth` | 0–1 | 共振峰偏移，低頻豐富度 | 0.5–0.8 |
| `pitch_mean` | Hz offset | 基準音高 | 偏低（-30~0 Hz offset） |
| `pitch_variance` | 0–1 | 音高起伏幅度 | 0.1–0.3（平靜穩定） |
| `speaking_rate` | 0.5–2.0 | 語速 | 0.7–0.9（緩慢柔和） |

### 角色預設

除了連續軸，也定義幾個常用的角色預設：

| 角色 | breathiness | closeness | warmth | pitch | rate | 風格 |
|------|------------|-----------|--------|-------|------|------|
| 🧸 caretaker | 高 | 高 | 高 | 低 | 低 | 照顧型 |
| 💬 companion | 低 | 高 | 中 | 中 | 中 | 陪伴型 |
| 📖 calm_narrator | 中 | 中 | 中 | 中 | 中 | 冷靜敘述 |
| 🌙 sleepy_lullaby | 高 | 高 | 高 | 低 | 低 | 睡前陪伴 |

---

## 3. Speaker 與 Emotion 解耦（GRL）

### 為什麼需要解耦？

如果不做解耦，改變情緒時音色也會跟著變。例如讓角色從「平靜」切換到「興奮」時，聽起來像換了一個人。

### GRL（Gradient Reversal Layer）原理

```mermaid
flowchart TB
    Audio["輸入音訊"] --> SP["Speaker Perceiver<br/>學習音色 embedding c"]
    Audio --> EP["Emotion Perceiver<br/>學習情緒 embedding e"]

    SP --> TTS["TTS Decoder"]
    EP --> TTS

    EP --> GRL["⚡ GRL<br/>梯度反轉"]
    GRL --> SC["Speaker Classifier<br/>（對抗訓練）"]

    style GRL fill:#ffcdd2
```

**關鍵**：GRL 會反轉梯度，強迫 Emotion embedding 對 Speaker identity **不敏感**。這樣一來：
- Speaker embedding `c` 只負責音色
- Emotion embedding `e` 只負責情緒和韻律
- 改變情緒不會改變音色 ✅

### 訓練 Loss

```
L = L_TTS + λ_GRL × L_GRL-speaker + λ_emo × L_emo
```

---

## 4. 三階段訓練策略

循序漸進地把不同能力注入模型：

```mermaid
gantt
    title 三階段訓練
    dateFormat X
    axisFormat %s

    section Stage 1
    大量中性語音 建立穩定 Speaker Conditioning : 0, 3

    section Stage 2
    135h 情緒語音 訓練 Emotion Perceiver : 3, 5

    section Stage 3
    耳語/ASMR 資料 Fine-tune 風格控制 : 5, 7
```

| 階段 | 資料 | 訓練重點 | Freeze / Unfreeze |
|------|------|----------|-------------------|
| Stage 1 | 大量中性語音 | 穩定 speaker conditioning | 全部 unfreeze |
| Stage 2 | 135h 高品質情緒語音 | 情緒表達能力 | 凍結 speaker perceiver |
| Stage 3 | 耳語 / ASMR 資料 | breathiness, closeness 控制 | 只微調 style 控制層 |

---

## 本階段的里程碑

- [ ] 安裝 CosyVoice2，確認基線語音生成可用
- [ ] 加入 6-dim style vector conditioning
- [ ] 實作 GRL-based speaker/emotion 解耦
- [ ] Stage 1 訓練：中性語音 → 穩定 timbre conditioning
- [ ] Stage 2 訓練：情緒語音 → fine-tune emotion perceiver
- [ ] Stage 3 訓練：耳語資料 → fine-tune breathiness/closeness

> 📅 建議時程：**Week 4–8**
