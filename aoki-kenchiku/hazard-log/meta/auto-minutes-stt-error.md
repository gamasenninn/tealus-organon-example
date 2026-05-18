---
title: automated meeting minutes 内 STT 残存誤変換 (青木建築、fictional showcase)
kind: meta
status: confirmed
schema_version: v0.1
source: 青木建築 bootstrap session (= fictional showcase)
related_entries: [大塚, 三浦]
---

# 青木建築 auto-minutes STT 残存誤変換 hazard

## 観測 (= fictional incident)

青木建築の週次定例議事録 (= 自動整形済) で、同一人物が併記されるテキスト出力:

```
## 大田棟梁の進捗確認 ...
- 大塚棟梁、本日の現場 ...
- 大田が指示した部材発注 ...
```

= 「大田」「大塚」が同一議事録内併記、Whisper STT 揺らぎが自動整形 LLM で訂正されず残存。

## 分析

= **二次 source (= automated meeting minutes) 由来の identity 軸 hazard**、トランシーバー raw voice ではなく LLM 整形済議事録に STT 揺らぎが残存する cross-channel cascade。

問題:
- /light 議事録自動整形 LLM は文章可読性優先、identity consistency check 責務外
- organon Day N 分析時に「大田棟梁」を新規 identity 候補と誤推定

## 対応 (= showcase 内 fictional)

- 大塚.yaml aliases に「大田」追加 (= sub-family A 1 例目と統合)
- 議事録自動整形 LLM に identity consistency layer 追加検討 (= 第 6 layer round-trip 候補)

## 参照

- `entries/role/大塚.yaml` (= sub-family A 1 例目と統合された aliases)
- `hazard-log/meta/voice-transcription-persona-splitting.md` (= 一次 source 由来の STT 揺らぎとの差別化)
- `hazard-log/meta/upstream-pipeline-rectification-as-sixth-feedback-layer.md` (= 議事録自動化 pipeline 修正の第 6 layer round-trip 候補)
