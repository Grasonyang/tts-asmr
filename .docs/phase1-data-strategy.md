# Phase 1 — 資料策略

> 🎯 **目標**：建立乾淨、多樣、標注完整的訓練資料 pipeline，為後續模型訓練提供穩固基礎。

---

## 為什麼資料最重要？

要做出好的角色互動 + ASMR 語音合成，我們需要三種不同類型的資料，但目前沒有任何一個公開資料集能同時滿足：

```mermaid
graph TB
    subgraph "三層資料策略"
        L1["🏗️ 底座資料<br/>穩定合成品質<br/>多說話者 · 清晰發音"]
        L2["🌬️ 風格資料<br/>耳語 · ASMR 風格<br/>親密感 · 氣聲"]
        L3["🎭 角色資料<br/>角色一致性<br/>個人化互動"]
    end

    L1 --> L2 --> L3

    style L1 fill:#e8f5e9
    style L2 fill:#e3f2fd
    style L3 fill:#fce4ec
```

**核心策略**：分層疊加。底座資料打穩基礎，風格資料加入耳語感，角色資料提供個人化能力。

---

## 1. 底座資料（Foundational Data）

### 目標

讓模型學會穩定、清晰的多說話者發音。不要求強烈情緒，只要**多樣的音色**與**清楚的韻律**。

### 推薦資料集

| 資料集 | 大小 | 情緒標籤 | 說話者 | 語言 | 適用場景 |
|--------|------|----------|--------|------|----------|
| ESD | 29+ hrs | 5 類 | 20 人 | EN/ZH | 情緒風格遷移底座 |
| MELD | 13k+ utterances | 7 類 | 多人 | EN | 對話情緒 · 多說話者 |
| IEMOCAP | ~12h | 9 類 | 10 actors | EN | 對話式情緒 · 交叉驗證 |
| Expresso | 高品質 | 多風格 | 4 人 | EN | Fine-tune 用 |
| EmoVoice-DB | 40h | 自然語言描述 | EN | EN | Prompt 驅動情緒合成 |

### 用這些資料做什麼？

- 訓練模型的 **speaker conditioning**（讓模型學會區分不同人的聲音）
- 建立 **emotion baseline**（正常語調下的各種情緒表達）

---

## 2. 耳語 / ASMR 風格資料

### 挑戰

公開的耳語語音資料非常稀少，因為高品質耳語錄音技術門檻高（低振幅、高敏感度麥克風需求）。

### 取得策略 A：ASMR YouTube 抓取

```mermaid
flowchart LR
    A["📺 YouTube ASMR 頻道"] --> B["yt-dlp 批次下載"]
    B --> C["WAD 分類器<br/>分離耳語片段"]
    C --> D["品質過濾<br/>DNSMOS > 閾值"]
    D --> E["人工 + 自動標注"]
    E --> F["✅ 乾淨耳語語料"]
```

**步驟**：
1. 用 `yt-dlp` 批次下載 ASMR 頻道音訊（優先 Creative Commons 授權）
2. 建立 Whispered Activity Detection（WAD）分類器，從 ASMR 錄音中分離純耳語片段
3. 過濾背景雜訊超過閾值的片段，只保留高 DNSMOS 分數的樣本
4. 對抽出片段做標注（情緒、強度、耳語程度）

### 取得策略 B：WhispSynth 合成路線

> 💡 **核心洞察**：可以不用大量真實耳語錄音，而是用現有 TTS 模型生成訓練語料。

WhispSynth 使用 DDSP 後處理將正常語音轉換為高品質耳語：

| 指標 | WhispSynth 合成 | 真人耳語 |
|------|----------------|---------|
| W-MOS | **4.53** | 4.33 |
| CER/WER | 降低 46% | — |
| DNSMOS | 提升 8% | — |
| 規模 | 118h / 479 speakers | 有限 |

**結論**：合成耳語在品質上甚至優於真人錄音，是非常實用的 bootstrapping 策略。

---

## 3. 角色對話語料

### SpeechRole-Data

大型角色語音 benchmark：98 個角色、111k 組角色對話，適合作為角色一致性的**測試集**。

### 合成角色對話

自己生成角色對話資料的 bootstrapping 流程：

```mermaid
flowchart LR
    A["🤖 LLM<br/>生成角色腳本"] --> B["📝 對話文本<br/>含情緒標注"]
    B --> C["🔊 CosyVoice2<br/>角色配音"]
    C --> D["🏷️ 標記<br/>角色ID · 情緒 · 耳語度"]
    D --> E["✅ 角色語料"]
```

- 用 LLM（Qwen3、LLaMA-3）生成不同角色設定下的對話腳本
- 用 CosyVoice2 配音
- 標記角色 ID、情緒意圖、與耳語程度

---

## 4. 標注擴充策略

原始資料通常只有離散標籤（happy/sad），但我們需要**連續維度**的標注（強度、親密感等）。

```mermaid
flowchart TB
    RAW["原始離散標籤<br/>happy · sad · neutral"] --> PS["Pseudo-labeling<br/>SER 模型推斷<br/>arousal · valence · dominance"]
    RAW --> SS["Semi-supervised<br/>大量未標注資料<br/>對比學習"]
    PS --> UNIFIED["統一標注空間<br/>EmoBox 標準化"]
    SS --> UNIFIED
    UNIFIED --> READY["✅ 訓練就緒資料"]
```

| 策略 | 方法 | 適用場景 |
|------|------|----------|
| Pseudo-labeling | 用 SER 模型推斷 arousal/valence/dominance | 快速為現有語音標注連續維度 |
| Semi-supervised | 未標注資料搭配對比學習 | 擴大資料量 |
| EmoBox 標準化 | 統一不同資料集的標籤空間 | 整合多個資料來源 |

---

## 統一資料格式

所有資料最終統一為以下格式，方便模型訓練：

```json
{
  "audio": "path/to/audio.wav",
  "text": "今天你還好嗎？我來陪你說說話。",
  "speaker_id": "spk_001",
  "emotion_label": "caring",
  "arousal": 0.3,
  "valence": 0.7,
  "breathiness": 0.6
}
```

---

## 本階段的里程碑

- [ ] 下載 ESD + MELD + WhispSynth 資料，確認格式
- [ ] 建立 ASMR 耳語資料抓取腳本（yt-dlp + WAD）
- [ ] 對 ESD + MELD 補標 pseudo arousal/valence
- [ ] 建立統一資料格式
- [ ] 合成角色對話腳本（LLM 生成 → CosyVoice2 配音）

> 📅 建議時程：**Week 1–4**
