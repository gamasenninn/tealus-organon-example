# 青木建築 organon — 採用者向け readme

**注意**: 本 file は架空組織「青木建築」用の organic ontology showcase。実在組織とは無関係。

採用検討者が tealus-organon methodology を学ぶための **完全 fictional な完成形 example**。

---

## 何を見るべきか

### 1. business-context.md
青木建築の業種・組織・規模の前提。**ここから読み始める** ことを推奨。

### 2. entries/
25 entries の正典 (= role 13 + organization 5 + polyseme 5 + protocol 2 + shared-kernel 1)。

業種を変えても **同型 entry 構造で organic ontology が構築できる** ことを demonstrate。

### 3. hazard-log/
12 軸 family の業界別再発火事例 + structural 2 件。

特に注目:
- **meta/voice-transcription-persona-splitting.md** = STT 揺らぎ 6 例 (= 大田→大塚 / タチコシ→立花設計部長 etc.)
- **structural/single-point-otsuka-mokuzou-master.md** = 暗黙知 Bus Factor (= 大塚棟梁 = 木造判断 single point、訓練 transfer 可能系)
- **structural/single-point-tachibana-class-1-architect.md** = 法令資格 Bus Factor (= 立花 = 一級建築士 single point、制度的 transfer 困難系)

### 4. versions/v0.5.md
完成形 snapshot。

### 5. simulation/typical-weekday/
青木建築の **典型的な平日** 1 日 sim (= 朝礼 + トランシーバー + 終礼 + self-feedback)。
generative capability の demonstration。

---

## organic structure tree (v0.5 完成形)

```
社長 青木建夫 (= 2 代目、創業 31 年目)
  ├ 専務 青木和子 (= 経理 + 総務)
  │   └ 事務 山田
  │
  ├ 設計部長 立花健一 (= 一級建築士) ⚠ Bus Factor (法令資格)
  │   └ 設計士 中島
  │
  ├ 工事部長 三浦隆志
  │   ├ 大工頭 大塚義之 (= 木造 master) ⚠ Bus Factor (暗黙知)
  │   │   ├ 大工 鈴木 (= 内装)
  │   │   ├ 大工 高田 (= 外構)
  │   │   ├ 大工 佐藤 (= 若手)
  │   │   └ 大工 田島 (= 若手)
  │
  ├ 営業 古川
  └ 部材調達 内田

[organization]
- 林様 / 川口様 (customer)
- 北関東木材 / 横田建材 / 緑山設備 (vendor)
```

---

## 5+1 原則 (= 採用者が遵守すべき organic ontology の根本)

1. **verbatim 保持**: 一度書いた entry / hazard / example は **削除しない**、deprecated 化 + 追記
2. **inductive schema**: 帰納的に発見した pattern を後付けで crystallize、top-down 設計しない
3. **lazy migration**: 旧 schema 残す、新 schema は新 entry のみ適用、強制移行しない
4. **追記型 hazard**: hazard は時系列で追記 (= 組織の失敗の正典)
5. **stub 運用**: 確定情報不足は `status: candidate` or `needs-human-review`、勝手に埋めない
6. **identity 一次確認 Q0**: role entry confirm 時、Q0 で「identity 正確? STT 揺らぎ / 別人連結 / 人物 vs 組織混同 / hallucination / stale roster / auto-minutes STT 残存 / whisper-prior cross-axis cascade なし?」を必ず確認

---

## 採用者の自社版 構築 path

1. 自社の typical 1 日の朝礼 + トランシーバー (= 無線 / Slack / メール) trace を 3-5 日蓄積
2. trace に登場した polyseme / protocol / 場所論 を抽出 (= 5-10 entries の bootstrap)
3. trace に登場した人物 / 法人を role / organization で entry 化 (= 8-15 entries)
4. 訂正発生時に hazard log に追記 (= 5+1 #4)
5. 月次で hazard 軸 family 整理 + schema 進化判断 (= 5+1 #3 lazy migration)

= 本 example を参考に、**自業界の context で再発火する hazard family** を inductive に発見していく。

---

## structural single point hazard の業界別 typology

本 example で identified された insight: **structural single point hazard には 2 種類 (= 暗黙知 vs 法令資格) ある**:

- **暗黙知系** (= 大塚棟梁 = 木造判断 master): 訓練で他者に transfer 可能、中期 mitigation で緩和可能
- **法令資格系** (= 立花 = 一級建築士): 法令資格 (= 数年単位の取得期間)、即時 transfer 不可、structural にハード

業界によって single point の **質** が異なる。採用者が自業界で構築する際は、両 typology を意識して identify することを推奨。

---

## 関連 showcase

本 repo `tealus-organon-example` には今後、他業種の showcase も追加予定:

- 介護施設「ひだまり苑」(= 顧客密接 + シフト + 多領域)
- 食品加工「やよい食品」(= 製造 + 検査 + 出荷 + ファーム連携)

各業種で 12 hazard 軸 family がどう再発火するか、structural single point hazard の業界別 typology がどう surface するかを比較検討可能になる予定。
