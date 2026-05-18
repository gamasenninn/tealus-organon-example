---
title: whisper の prior 推論誤判定 (青木建築、人物 → 取引先 namespace cross-axis cascade、fictional showcase)
kind: meta
status: confirmed
schema_version: v0.1
source: 青木建築 bootstrap session (= fictional showcase)
related_entries: [立花, 内田, 横田建材, 北関東木材]
---

# 青木建築 whisper-prior cross-axis cascade hazard

## 観測 (= fictional incident)

### 例 1: 「立花さん」 → 「立花建設」誤推論
- 元発話: 「立花さん (= 立花設計部長) と打合せ予定です」
- Whisper output: 「立花建設と打合せ予定です」
- context prior overlay: 「打合せ」 + 業界 context → 取引先 「立花建設」(= 実在 / 架空問わず) prior が overlay されて、人物 → 法人誤推論

### 例 2: 「内田さん」 → 「内田建材」誤推論
- 元発話: 「内田部材調達さん、取れますか?」
- Whisper output: 「内田建材さん、取れますか?」
- context prior overlay: 「部材」+ 業界 → 取引先名 prior overlay、「部材調達」役職呼びが取引先名「[姓]建材」に redirect

## 分析

= identity 軸 cross-axis cascade pattern (= 人物 STT 揺らぎ + 文脈で取引先 namespace への prior overlay 併発)。

**建築業界では取引先名が「[姓]建材」「[姓]建設」「[姓]工務店」pattern で頻出** = whisper prior が overlay されやすい構造的 setup。本 example で identified された業界依存の cascade trigger。

## 対応 (= showcase 内 fictional)

- 立花.yaml hazard field に cross-axis cascade 注記
- 内田.yaml hazard field に同型注記
- schema v0.5 で organization kind 正式追加 (= 本 example では initial から organization kind 採用、cross-axis cascade を schema 強制で防御)

## 参照

- `entries/role/立花.yaml` / `内田.yaml` (= aliases に揺らぎ + cross-axis 注記統合)
- `schema/entry-schema-v0.5.md` (= organization kind 正式追加で role / organization 境界を schema 強制)
- `hazard-log/meta/voice-transcription-persona-splitting.md` (= sub-family A 単独現象との接続)
