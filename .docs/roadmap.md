# 開發路線圖

> 完整 MVP 預計 **16 週**完成，各 Phase 可部分並行。

---

## 總覽時間線

```mermaid
gantt
    title MVP 開發路線圖
    dateFormat YYYY-MM-DD
    axisFormat %m/%d

    section Phase 0：環境搭建
    PyTorch + TensorRT-LLM 環境   :p0a, 2026-04-07, 7d
    安裝 CosyVoice2 + DAC         :p0b, after p0a, 7d

    section Phase 1：資料 Pipeline
    ASMR 抓取腳本                  :p1a, after p0b, 7d
    Pseudo-label 標注              :p1b, after p1a, 7d

    section Phase 2：可控聲學模型
    Style vector conditioning      :p2a, after p1b, 7d
    GRL 解耦實作                   :p2b, after p2a, 7d
    三階段訓練                     :p2c, after p2b, 14d

    section Phase 3：自動評測器
    WER + SER 評測建立             :p3a, after p2a, 7d
    PrefNet + Dashboard            :p3b, after p3a, 7d

    section Phase 4：偏好學習
    A/B 測試介面                   :p4a, after p2c, 7d
    DPO Pipeline                   :p4b, after p4a, 14d

    section Phase 5：推論加速
    NVFP4 PTQ + QAD               :p5a, after p4a, 14d
    串流 Pipeline                  :p5b, after p5a, 7d

    section Phase 6：整合 Demo
    端到端整合                     :p6a, after p4b, 14d
    使用者測試                     :p6b, after p6a, 7d
```

---

## 各階段詳情

### Phase 0：環境搭建（Week 1–2）

| 項目 | 驗收標準 |
|------|----------|
| PyTorch + TensorRT-LLM 環境 | 能正常 import 並執行推論 |
| CosyVoice2 安裝 | 能生成基線語音 |
| DAC codec 安裝 | encode → decode 後音訊正常 |
| 資料下載 | ESD + MELD + WhispSynth 格式確認 |

---

### Phase 1：資料 Pipeline（Week 2–4）

| 項目 | 驗收標準 |
|------|----------|
| ASMR 抓取腳本 | yt-dlp + WAD 分類器可執行 |
| Pseudo-label 標注 | ESD + MELD 補標 arousal/valence |
| 統一資料格式 | JSON schema 定義完成 |
| 角色對話合成 | LLM → CosyVoice2 配音 pipeline |

> 📄 詳見 [Phase 1 — 資料策略](./phase1-data-strategy.md)

---

### Phase 2：可控聲學模型（Week 4–8）

| 項目 | 驗收標準 |
|------|----------|
| 6-dim style vector | 能注入 CosyVoice2 |
| GRL 解耦 | 改變情緒時 speaker cosine sim > 0.85 |
| Stage 1 訓練 | 穩定多說話者合成 |
| Stage 2 訓練 | 可控情緒表達 |
| Stage 3 訓練 | breathiness/closeness 可控 |

> 📄 詳見 [Phase 2 — 可控聲學模型](./phase2-acoustic-model.md)

---

### Phase 3：自動評測器（Week 6–8，與 Phase 2 並行）

| 項目 | 驗收標準 |
|------|----------|
| WER 評測 | Whisper large-v3 部署完成 |
| Emotion SER | WavLM-SER 推斷可用 |
| Whisper Style Classifier | WAD 資料 binary 分類 AUC > 0.9 |
| PrefNet | Twin GRU 訓練完成 |
| Dashboard | W&B / MLflow 可視化 |

> 📄 詳見 [Phase 3 — 自動評測器](./phase3-evaluator.md)

---

### Phase 4：偏好學習（Week 8–12）

| 項目 | 驗收標準 |
|------|----------|
| A/B 測試介面 | FastAPI + 前端可用 |
| 偏好向量更新 | EMA 更新邏輯正確 |
| DPO pipeline | 200 pairs → auto fine-tune |
| 閉環驗證 | style parameter 顯著漂移 |

> 📄 詳見 [Phase 4 — 偏好學習](./phase4-preference-learning.md)

---

### Phase 5：推論加速（Week 10–14）

| 項目 | 驗收標準 |
|------|----------|
| NVFP4 PTQ | 量化損失 < 2% |
| QAD | 精度恢復至 99%+ |
| 串流 Pipeline | TTFA < 1 秒 |
| KV cache 量化 | 長對話記憶體可控 |

> 📄 詳見 [Phase 5 — 推論加速](./phase5-inference-acceleration.md)

---

### Phase 6：整合 Demo（Week 12–16）

| 項目 | 驗收標準 |
|------|----------|
| 端到端整合 | 完整 role dialogue agent |
| 角色預設 | 4–6 個角色可選 |
| 使用者測試 | 蒐集 100+ preference pairs |
| 閉環效果 | Before/after DPO 的 ELO 對比 |

---

## 研究貢獻定位

本 MVP 在以下四點有明確的研究新穎性：

| # | 貢獻 | 說明 |
|---|------|------|
| 1 | Whisper-style parametric control | 首個定義耳語/ASMR 可控軸（breathiness, closeness）並量化的 TTS 系統 |
| 2 | Preference-driven voice adaptation | ~200 pairs/round 的 iterative DPO 自動學習個人化偏好 |
| 3 | Multi-head preference vector | 5 維可解釋偏好向量，比單一 MOS 更豐富 |
| 4 | ASMR-specific evaluator | 基於 WAD + WhispSynth 的 whisper style classifier |
