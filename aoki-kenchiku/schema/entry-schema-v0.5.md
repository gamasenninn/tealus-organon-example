# 青木建築 organon entry schema v0.5

**注意**: 本 schema は架空組織「青木建築」用、organic ontology methodology の minimal 版 (= 6 種類 entry kind の典型構造)。

## 6 種類の entry kind

| kind | 用途 | 必須 field |
|---|---|---|
| **role** | 人物 (= 社員) | `term` / `kind` / `status` / `affiliation` / `not_in` |
| **organization** | 法人 (= 顧客 / 取引先 / 同業) | `term` / `kind` / `status` / `vendor_class` / `not_in` |
| **polyseme** | 多義語 (= 文脈で意味が変わる業務語) | `term` / `kind` / `status` / `meanings[]` |
| **protocol** | 業務 protocol (= 「取れますか?」等) | `term` / `kind` / `status` / `usage_pattern` / `hazard` |
| **shared-kernel** | 共有概念 (= 「設計-現場」場所論等) | `term` / `kind` / `status` / `participants` |
| **unit** | 単位 / 数量概念 | (= 必要に応じ) |

## status 値

- `confirmed` (= user voice 確認済)
- `candidate` (= 情報あり、未確認)
- `needs-human-review` (= 要 user 直接確認)
- `deprecated` (= 訂正で別 entry に移管、verbatim 保持)

## organization kind の vendor_class enum

`vendor` / `customer` / `peer` / `subsidiary` / `own_business` / `other`

## 5+1 原則 (= 本 example でも遵守)

1. verbatim 保持
2. inductive schema
3. lazy migration
4. 追記型 hazard
5. stub 運用
6. identity 一次確認 Q0

詳細は本 example の各 entry hazard field + `hazard-log/` 配下を参照。
