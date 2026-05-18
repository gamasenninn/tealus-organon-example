---
title: voice transcription による別人化 (青木建築の業界別再発火、6 例 + 3 sub-family、fictional showcase)
kind: meta
status: confirmed
schema_version: v0.1
source: 青木建築 bootstrap session (= fictional showcase)
observed_at: 2026-XX-XX (= fictional)
observers: [青木社長, organon bootstrap session]
related_entries: [大塚, 立花, 三浦, 内田, 横田建材, 山田]
---

# 青木建築 voice transcription 揺らぎ hazard

3 sub-family (= 固有名揺らぎ / 役職呼び短縮 / 合成全体誤変換) を業界別 incident で再発火。

## sub-family A: 固有名揺らぎ

| 例 | STT 出力 | 元発話 | 副次 hazard |
|---|---|---|---|
| 1 | 大田 | 大塚 | 「大田棟梁、取れますか?」を別人物 / 取引先と誤推定 |
| 2 | 沖田 | 三浦 | 「沖田部長」を別人物として entry 化候補化 |
| 3 | 木下 | 中島 (= 設計士) | パート 清掃 木下 との混同 (= organon 内 unique と思っていた「木下」が複数 surface) |

## sub-family B: 役職呼び短縮

| 例 | STT 出力 | 元発話 | 副次 hazard |
|---|---|---|---|
| 4 | 部長 | 工事部長 三浦 / 設計部長 立花 | 修飾語 (= 工事 / 設計) 脱落で 2 部長が曖昧化、誰呼びか不明 |
| 5 | 棟梁 | 大塚 棟梁 | 「棟梁」単独呼びで 大塚 entry に identify は organon active で可能だが、aliases 整合性必要 |

## sub-family C: 合成全体誤変換 (= 役職呼び + 個人名の音節塊全体置換)

| 例 | STT 出力 | 元発話 | 副次 hazard |
|---|---|---|---|
| 6 | タチコシ | 立花設計部長 | 7 音節 → 4 音節合成全体置換、organon 既知 identity と一致せず新規 candidate と誤推定 |

## 分析

sub-family C は最も検出困難 = 合成全体置換 = 個別音素類似性ベースの STT 訂正 vocabulary では捕捉不可。
**upstream pipeline rectification** (= 第 6 feedback layer、`upstream-pipeline-rectification-as-sixth-feedback-layer.md` 参照) のような round-trip closure が必要 layer。

## 対応 (= showcase 内 fictional)

- 大塚.yaml aliases に「大田」追加 (= 1 例目訂正)
- 立花.yaml aliases に「タチコシ」追加 (= sub-family C 6 例目訂正)
- 三浦.yaml aliases に「沖田」追加
- 議事録自動整形での identity consistency check 設計検討 (= 第 6 layer 候補)

## 本 example での発見の意義

建築業界 (= 物理現場 + 部材調達 + 設計部門) でも STT 揺らぎ 3 sub-family (= 固有名 / 役職呼び短縮 / 合成全体) が全て再発火 = identity 軸 family の **業界跨ぎでの再現性** demonstration。

特に sub-family C (= タチコシ → 立花設計部長) は **役職 + 個人名の音節塊全体置換** で、acoustic-only STT 訂正では捕捉できない最も検出困難な failure mode。採用者の自業界 organon 構築時、本 sub-family の検出 protocol は **第 6 layer (= upstream pipeline rectification)** の round-trip closure を設計する trigger となる。

## 参照

- `entries/role/大塚.yaml` / `立花.yaml` / `三浦.yaml` (= aliases に揺らぎ統合)
- `hazard-log/meta/upstream-pipeline-rectification-as-sixth-feedback-layer.md` (= sub-family C 対応 layer)
