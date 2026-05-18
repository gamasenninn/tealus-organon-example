# 青木建築 hazard log

12 hazard 軸 family を業界別 context で再発火させた事例集 (= fictional showcase)。

本 example では **核心 6 軸 + structural 2 件** を full file で記録、残り 6 軸は本 README で参照 only。

## 完全 record (= meta 6 軸 + structural 2 件)

### meta/ (= 観測 pipeline 系)
- `voice-transcription-persona-splitting.md` (= 軸 #2、業界別 STT 揺らぎ 6 例 + 3 sub-family)
- `hallucinated-persona-from-noise.md` (= 軸 #5、業界別 noise hallucination)
- `whisper-prior-misinference-to-vendor.md` (= 軸 #9、人物 → 取引先 namespace cross-axis cascade)
- `auto-minutes-stt-error.md` (= 軸 #10、自動議事録内 STT 残存誤変換)
- `stale-role-designation-in-roster.md` (= 軸 #11、過去職位の roster 残存)
- `upstream-pipeline-rectification-as-sixth-feedback-layer.md` (= 軸 #12、第 6 feedback layer = 本 example では reference のみ、showcase 内では trigger 未発火)

### structural/ (= 業務継続系)
- `single-point-otsuka-mokuzou-master.md` (= 大塚棟梁 = 木造判断 single point)
- `single-point-tachibana-class-1-architect.md` (= 立花設計部長 = 一級建築士 single point、公共物件依存)

## 参照のみ (= meta 6 軸、本 example では reference のみ、full record は v0.6+ で追加予定)

| 軸 # | 名称 | 本 example での想定 incident |
|---|---|---|
| #1 | role-axis-discovery | bootstrap 時「鈴木 = 内装」だけ捉えて「鈴木 = 外構もできる」を見落とし pattern |
| #3 | person-vs-organization-conflation | 「横田 = 横田建材 (会社)」vs「横田 (個人姓、架空)」混同 pattern |
| #4 | example-conflation-distinct-persons | 林様 + 林様紹介の別客 を同一案件で連結 pattern |
| #6 | observer-organizational-position-misattribution | bootstrap 時「user = 青木社長」と推定したが実は OB 顧問だった pattern |
| #7 | structural single point | (= structural/ 配下に full record、大塚 / 立花 の 2 件) |
| #8 | evaluation-dialogue-as-fifth-feedback-layer | 採用検討者が「organon 構築の途中で評価対話を持つ」example として記録 (= positive pattern) |

## hazard 軸 family は organic ontology の核心知財

12 軸全部の業界別再発火 pattern が確認できることが、organic ontology の **universality 経験的根拠**。

採用者が自社版を構築する際は、本 example の hazard log を参考に **自社の context での再発火 pattern** を inductive に発見していくことが期待される。
