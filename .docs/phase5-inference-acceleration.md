# Phase 5 — 推論加速

> 🎯 **目標**：透過 NVFP4 量化與串流架構，讓語音生成的 TTFA（Time to First Audio）控制在 1 秒以內，提供即時互動體驗。

---

## 為什麼需要加速？

即時角色互動中，人對 pause 的容忍上限約 200ms。若延遲太長，使用者會感覺「卡頓」，互動感大打折扣。

---

## 1. NVFP4 是什麼？

NVFP4 是 NVIDIA Blackwell 架構引入的 4-bit 浮點格式，用更少的位元儲存模型權重，換取更快的推論速度。

### 格式：E2M1

```
┌─────┬──────────┬──────────┐
│ Sign│ Exponent │ Mantissa │
│  1  │    2     │    1     │
└─────┴──────────┴──────────┘
      共 4 bits
```

### Hierarchical Scaling（解決精度問題）

普通的 4-bit 很容易丟失精度，NVFP4 用兩層 scale 解決：

```mermaid
flowchart LR
    FP4["FP4 值<br/>x_FP4"] --> MUL1["× FP8 block scale<br/>每 16 值共享"]
    MUL1 --> MUL2["× FP32 tensor scale<br/>整個 tensor 共享"]
    MUL2 --> REAL["真實數值<br/>x_real"]
```

```
x_real = x_FP4 × S_FP8_block × S_FP32_tensor
```

### 效能提升

| 比較對象 | 壓縮比 | 推論加速 |
|----------|--------|----------|
| vs. FP16 | ~3x 更小 | — |
| vs. FP8 | 1.5–1.8x 更小 | — |
| vs. A100（FP16） | — | 2x+ 吞吐量 |
| MR-GPTQ（B200） | — | 端到端 2.2x |
| MR-GPTQ（RTX 5090） | — | 端到端 4x |

---

## 2. 如何做 NVFP4 量化

### 工具鏈

```mermaid
flowchart TB
    MODEL["原始模型<br/>(BF16/FP16)"] --> PTQ["Post-Training Quantization<br/>TensorRT Model Optimizer"]
    PTQ --> TEST{"精度可接受？"}
    TEST -->|✅ 是| DEPLOY["部署到 vLLM"]
    TEST -->|❌ 否| QAD["QAD 蒸餾<br/>BF16 teacher → FP4 student"]
    QAD --> DEPLOY
```

### Step 1：PTQ（訓練後量化）

最簡單的起點，不需要重新訓練：

```python
import modelopt.torch.quantization as mtq

quant_cfg = mtq.NVFP4_DEFAULT_CFG

def forward_loop(model):
    for data in calib_set:
        model(data)

model = mtq.quantize(model, quant_cfg, forward_loop)
```

### Step 2：如果精度不夠 → QAD

QAD（Quantization-Aware Distillation）用原始模型作為 teacher：

| 角色 | 精度 | 用途 |
|------|------|------|
| Teacher | BF16（原始模型） | 提供 soft target |
| Student | NVFP4（量化模型） | 學習接近 teacher 的輸出 |

QAD 可以把精度恢復到原始模型的 **99.4%**。

### Step 3：KV Cache 量化

長對話中，KV cache 是記憶體主要瓶頸。可進一步把 KV cache 量化到 FP4：

| 配置 | 適用場景 |
|------|----------|
| FP8 weights + FP4 KV cache | 長對話 · 大 batch |
| FP4 weights + FP4 KV cache | 極致壓縮 |

---

## 3. 對語音模型的效益

語音生成模型（CosyVoice2 等）的核心也是 Transformer-based LLM，NVFP4 直接適用。

已有研究顯示，4-bit 量化對語音模型的效果：

| 指標 | 數值 |
|------|------|
| 模型壓縮率 | 7.6x |
| 推論加速 | 3.4x |
| WER 退化 | 不顯著 |

---

## 4. 串流架構設計

### Prefix-to-Prefix 機制

LLM 與 TTS 並行執行，不需等待 LLM 生成完整回覆：

```mermaid
sequenceDiagram
    participant LLM as 語言模型
    participant TTS as 語音合成
    participant Play as 播放器

    LLM->>LLM: 生成 token 1–5
    LLM->>TTS: 前綴傳送
    LLM->>LLM: 生成 token 6–10
    TTS->>TTS: 合成 chunk 1
    TTS->>Play: 播放 chunk 1
    LLM->>TTS: 前綴傳送
    TTS->>TTS: 合成 chunk 2
    TTS->>Play: 播放 chunk 2
```

### NVFP4 在串流中的作用

```mermaid
graph LR
    subgraph "NVFP4 加速的部分"
        PF["Prefill Phase<br/>矩陣運算為主<br/>⚡ 大幅加速"]
    end

    subgraph "較少增益"
        DC["Decode Phase<br/>記憶體頻寬瓶頸<br/>增益較小"]
    end

    subgraph "記憶體節省"
        KV["KV Cache<br/>NVFP4 壓縮<br/>💾 長對話友善"]
    end
```

- **Prefill phase**：矩陣運算密集，NVFP4 效果最明顯 → 壓縮 LLM first token time
- **Decode phase**：記憶體頻寬為瓶頸，增益較小
- **KV cache**：NVFP4 壓縮讓長對話的記憶體佔用大幅降低

---

## 本階段的里程碑

- [ ] 用 TensorRT Model Optimizer 對 LLM backbone 做 NVFP4 PTQ
- [ ] 執行 QAD（BF16 teacher → NVFP4 student），恢復精度
- [ ] 實作串流 TTS pipeline，測量 TTFA
- [ ] 整合 NVFP4 KV cache 量化

> 📅 建議時程：**Week 10–14**
