---
title: 立花設計部長 = 一級建築士 single point (青木建築 structural、fictional showcase)
kind: structural
status: confirmed
schema_version: v0.1
source: 青木建築 bootstrap session (= fictional)
related_entries: [立花, 中島, 青木建夫]
---

# 青木建築 structural hazard: 立花設計部長 = 一級建築士 single point

## 観測

立花健一 (= 設計部長、社歴 25 年、一級建築士) は青木建築の **唯一の一級建築士**:
- 公共物件は一級建築士の常駐が法令要件 → 立花不在期間 = 公共物件受注不能
- 中島 設計士は二級建築士 → 公共物件設計責任不可、代替不可
- 公共物件 = 年商 10% (= 約 8,000 万円) の収益源

## 分析

### 法令制約による Bus Factor

これは暗黙知系 single point (= 同 example 内 `single-point-otsuka-mokuzou-master.md` の大塚棟梁事例) より **structural にハード**:
- 暗黙知系 = 訓練で他者に transfer 可能
- **法令資格系 (= 本 file の立花)** = 法令資格 (= 数年単位の取得期間)、即時 transfer 不可

### 中島の昇格 path

中島 (= 二級建築士、社歴 8 年) が一級建築士取得を目指す path はあるが:
- 一級建築士試験合格率 = 約 10% (= 数年継続受験前提)
- 中島の現職務 + 受験勉強の両立 sustainability 不明

### 公共物件 + 立花不在の同時発生 risk

- 立花病気 / 退職 = 既受注公共物件の継続執行 risk
- 入札中の公共物件 = 立花不在で書類無効化

## 影響

- 立花退職 = 公共物件事業 (= 年商 10%) 即時消失
- 中島の一級建築士取得まで 3-5 年は受注空白期
- 顧客 (= 自治体) との関係性継承 risk

## 対応

### 即時 (= showcase 内 fictional)

- 立花.yaml hazard field に本 structural hazard cross-link
- 中島の一級建築士受験 sponsor 体制検討 (= 受験勉強時間確保 + 受験料補助)

### 中期

- 第 2 一級建築士の中途採用検討 (= 業界中堅人材市場)
- 外部協力建築士 ネットワーク構築 (= 立花不在期間の緊急対応)

### 長期

- 一級建築士 2 名体制を最低 default に
- 公共物件 dependency の事業 mix 再評価

## 法令資格系 single point の typology

| 暗黙知系 (= 大塚棟梁) | 法令資格系 (= 立花設計部長) |
|---|---|
| 木造判断 centralized expertise | 一級建築士法令資格 |
| 訓練で transfer 可能 (= 中期 mitigation) | 法令資格 (= 数年単位の取得期間、即時 transfer 不可) |
| 鈴木 / 高田 で specialty 分散 (= 部分緩和) | 中島の昇格 path のみ (= 緩和限定的) |
| 中期 mitigation 可能 | 中期計画 (= 受験 sponsor 等) で対応 |

→ **structural single point hazard には 2 種類ある**: 暗黙知 (= 訓練 transfer 可能) vs 法令資格 (= 制度的 transfer 困難)。

業界によって single point の **質** が異なる = organic ontology methodology 採用時、業界別 structural hazard typology を識別する必要。

## 参照

- `entries/role/立花.yaml`, `中島.yaml`, `青木建夫.yaml`
- `hazard-log/structural/single-point-otsuka-mokuzou-master.md` (= 同 example 内 structural 1 件目、暗黙知系)
