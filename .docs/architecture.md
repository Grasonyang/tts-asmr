# 系統架構

本文件描述 MVP 的整體系統架構、模組關係與資料流。

---

## 分層架構圖

系統由五個水平分層模組組成，上層依賴下層，但每層可獨立開發與測試。

```mermaid
graph TB
    subgraph "Layer 5 — 使用者介面"
        UI["🎭 對話管理<br/>角色設定 · 對話流程 · A/B 偏好蒐集"]
    end

    subgraph "Layer 4 — 偏好學習"
        PREF["❤️ Preference Model<br/>偏好向量 · DPO 更新 · 個人化"]
    end

    subgraph "Layer 3 — 自動評測"
        EVAL["📊 Evaluator<br/>WER · Emotion SER · Whisper Style · PrefNet"]
    end

    subgraph "Layer 2 — 可控聲學模型"
        TTS["🔊 Acoustic Model<br/>CosyVoice2 Backbone · Style Controller · GRL 解耦"]
    end

    subgraph "Layer 1 — 資料層"
        DATA["💾 Data Pipeline<br/>底座語音 · 耳語/ASMR · 角色對話 · 標注"]
    end

    UI --> PREF
    PREF --> TTS
    EVAL --> PREF
    EVAL --> TTS
    TTS --> DATA
```

---

## 各模組的角色

### Layer 1：資料層

> 目標：提供乾淨、多樣、標注完整的訓練資料

- **底座資料**：多說話者、多情緒的清晰語音（ESD、MELD 等）
- **風格資料**：耳語 / ASMR 語音（YouTube 抓取 + WhispSynth 合成）
- **角色資料**：角色對話腳本 + 配音（LLM 生成 + CosyVoice2 合成）

### Layer 2：可控聲學模型

> 目標：在穩定的 TTS backbone 上，加入可解釋的風格控制

- 選用 CosyVoice2 作為 backbone（串流支援、中英雙語）
- 定義六個連續控制軸（breathiness / closeness / warmth / pitch / rate 等）
- 用 GRL 解耦 speaker identity 和 emotion

### Layer 3：自動評測器

> 目標：快速、自動化地評估每次模型迭代的品質

- **客觀層**：WER、Prosody Score、Speaker Consistency、Emotion Match
- **偏好代理層**：PrefNet（pairwise）、MOS Reward、ASMR 風格分數

### Layer 4：偏好學習

> 目標：從使用者回饋中自動學習個人化語音偏好

- 使用者透過 A/B 選擇表達偏好
- 系統推斷多維偏好向量，並用 DPO 微調模型

### Layer 5：使用者介面

> 目標：提供流暢的角色互動體驗

- 角色預設選擇（caretaker / companion / calm narrator 等）
- 即時語音串流播放
- 偏好蒐集介面

---

## 串流 Pipeline

即時對話的延遲要求嚴格，以下是端到端的串流架構設計：

```mermaid
sequenceDiagram
    participant User as 使用者
    participant ASR as 語音辨識
    participant LLM as 語言模型
    participant TTS as 語音合成
    participant Speaker as 播放器

    User->>ASR: 語音輸入
    Note over ASR: ~100ms
    ASR->>LLM: 文字串流
    Note over LLM: ~500ms (first token)
    LLM->>TTS: token 串流 (prefix-to-prefix)
    Note over TTS: ~200ms (first chunk)
    TTS->>Speaker: 音訊 chunk
    Note over Speaker: ~50ms
    Note over User,Speaker: 總 TTFA ≈ 850ms ✅
```

### 延遲預算

| 階段 | 延遲 | 說明 |
|------|------|------|
| ASR 處理 | ~100ms | Streaming ASR |
| LLM first token | ~500ms | 使用 NVFP4 可進一步縮短 |
| TTS first chunk | ~200ms | Prefix-to-prefix 架構 |
| 音訊播放延遲 | ~50ms | 固定開銷 |
| **預估總 TTFA** | **~850ms** | ✅ 低於 1 秒目標 |

### Prefix-to-Prefix 運作方式

LLM 與 TTS 並行執行，不需等待 LLM 完成整段回覆：

```
LLM:  [t1 t2 t3 t4 t5] [t6 t7 t8 t9 t10] [t11 t12...]
                  ↓                  ↓
TTS:              [chunk 1]         [chunk 2]
                     ↓                  ↓
Play:                [🔊]              [🔊]
```

> 詳細推論加速設計請見 [Phase 5 — 推論加速](./phase5-inference-acceleration.md)

---

## Audio Codec 中間表示

TTS 系統透過 Neural Audio Codec 將音訊壓縮為離散 token 序列，作為模型的中間表示：

```mermaid
graph LR
    A["🎵 Waveform<br/>24kHz"] --> B["CNN Encoder<br/>降採樣至 50Hz"]
    B --> C["RVQ 量化<br/>N 組 Codebook"]
    C --> D["離散 Token 序列<br/>C1, C2, ..., CN"]
    D --> E["LLM / Transformer<br/>序列建模"]
    E --> F["CNN Decoder"]
    F --> G["🔊 重建 Waveform"]
```

**建議選用**：DAC（Descript Audio Codec）或其 speech fine-tuned 版本
- 每幀 50Hz × 4 codebooks = 每秒 200 個 token
- 3000 bps 即可達到感知透明品質
