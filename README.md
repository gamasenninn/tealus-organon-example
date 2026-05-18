# tealus-organon-example

採用検討者向けの **organic ontology showcase** 集。複数業種の fictional な完成形 organon を見比べることで、organic ontology methodology の **universality (= 業界跨ぎ適用可能性) + 業界別 typology** を理解できる cookbook。

## 何が見られるか

各 `<organization-name>/` 配下には、その業種の **完全な organic ontology 実装例** が格納されています:

- `entries/` (= 6 種類 entry kind: role / organization / polyseme / protocol / shared-kernel / unit)
- `hazard-log/` (= 識別軸 / 観測軸 / 構造軸の hazard family、業界別 incident で再発火)
- `schema/` (= entry schema 定義)
- `versions/` (= bootstrap → 完成形の release history)
- `simulation/` (= organon の generative capability demonstration、典型的な 1 日 sim)
- `CLAUDE.md` (= 業種別 organic structure tree + 採用者向け navigation)
- `business-context.md` (= 業種前提・組織概要)

## 収録例

### `aoki-kenchiku/` (= 地域工務店「青木建築」)

- 業種: 注文住宅 + リフォーム + 小規模公共物件
- 規模: 25 名 (= 正社員 18 + パート 5 + 契約 2)
- 拠点: 単一拠点 (= 事務所 + 加工場 + 倉庫兼用)
- 特徴: **物理現場系第 1 例**、structural single point hazard 2 種類 (= 暗黙知系 = 大塚棟梁 / 法令資格系 = 立花設計部長) を identify、universality 経験的根拠の representative case

## 採用検討者の使い方

1. **`<organization-name>/CLAUDE.md` から読み始める** (= 業種別 navigation + organic structure tree)
2. `business-context.md` で組織前提を把握
3. `entries/` の YAML files を kind 別に読む (= role → organization → polyseme → protocol → shared-kernel の順推奨)
4. `hazard-log/` で **何が surface する hazard か** を理解
5. `simulation/` で **organon が育つと何が generate できるか** を体験
6. 自社版の構築 path は `<organization-name>/CLAUDE.md` 末尾参照

## organic ontology methodology の根本 (= 5+1 原則)

1. **verbatim 保持**: 一度書いた entry / hazard / example は削除しない、deprecated 化 + 追記
2. **inductive schema**: 帰納的に発見した pattern を後付けで crystallize、top-down 設計しない
3. **lazy migration**: 旧 schema 残す、新 schema は新 entry のみ適用、強制移行しない
4. **追記型 hazard**: hazard は時系列で追記 (= 組織の失敗の正典)
5. **stub 運用**: 確定情報不足は `status: candidate` or `needs-human-review`、勝手に埋めない
6. **identity 一次確認 Q0**: role entry confirm 時、Q0 で「identity 正確? STT 揺らぎ / 別人連結 / 人物 vs 組織混同 / hallucination / stale roster / auto-minutes STT 残存 / whisper-prior cross-axis cascade なし?」を必ず確認

## 注意

- **全 organization は完全 fictional**。人物名 / 会社名 / 取引先名は架空、実在組織との関連性は否定
- 本 repo は organic ontology の **教材**、実 trace は一切含まない
- 業種別 showcase 間の比較で発見される **typology** (= 暗黙知 vs 法令資格 / B 区分逆流 vs 非逆流 / etc.) は organic ontology 一般理論の経験的根拠
- 各 showcase 内の content は **その organization 内で self-contained**、他 showcase へのcross-reference なし

## 今後の予定

- phase 2: `hidamari-en/` (= 介護施設「ひだまり苑」)、`yayoi-shokuhin/` (= 食品加工「やよい食品」)
- phase 3: `docs/comparison.md` (= 12 hazard 軸 × 3 業種 交差比較)、`docs/methodology.md` (= 5+1 原則 + step-by-step bootstrap)

## License

MIT (= `LICENSE` 参照)
