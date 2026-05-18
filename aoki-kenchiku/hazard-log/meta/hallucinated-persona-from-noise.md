---
title: noise-induced LLM hallucination による存在しない人物の生成 (青木建築、fictional showcase)
kind: meta
status: confirmed
schema_version: v0.1
source: 青木建築 bootstrap session (= fictional showcase)
related_entries: [大塚, 三浦]
---

# 青木建築 noise-induced hallucination hazard

## 観測 (= fictional incident)

トランシーバー無音 / ノイズで以下が捏造された 2 例:

### 例 1: 「現場、田中です」
- 実音声: ノイズのみ
- Whisper output: 「現場、田中です」
- 「田中」は organon 内未登録 (= 実在しない)
- typical pattern「[location]、[name]です」の典型 trope を Whisper LLM が幻覚

### 例 2: 「設計部長、加納です」
- 実音声: 無音
- Whisper output: 「設計部長、加納です」
- 「加納」は実在せず、立花設計部長 entry との不整合 trigger

## 分析

= identity 軸 family の **systematic pipeline failure** (= 無音 / ノイズ → STT が「[location/役職]、[name]です」typical pattern を幻覚生成)。

特に注意: **organon が育つほど LLM の hallucination prior も高度化** = organon active aliases が増えると、その既知 identity を合成した「自然っぽい」捏造が surface しやすくなる adversarial dynamic。青木建築でも organon が育てば「青木社長、Lコ橋です」のような **organic な合成捏造** が surface する想定。

## 対応 (= showcase 内 fictional)

- entries/role/田中.yaml は **作成しない** (= hallucination を実在 entry 化することを避ける)
- entries/role/加納.yaml も同様
- transcription pipeline で hallucination filter 検討 (= 「[location/役職]、[name]です」typical pattern で name が organon active aliases に存在しない場合 warning)

## 参照

- `entries/role/田中.yaml` / `加納.yaml` (= **作成しない**、hallucination を実在 entry 化しない原則)
- `hazard-log/meta/upstream-pipeline-rectification-as-sixth-feedback-layer.md` (= hallucination filter は第 6 layer の対応 path)
