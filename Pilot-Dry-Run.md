# Pilot dry run: 10アカウント×3日

## 目的

50名の実在高校生を招待する前に、訓練された成人スタッフと合成本文だけで全導線を通す。3日間という期間そのものに意味があり、日跨ぎ、欠測、連続提出、撤回、運用引継ぎを確認する。

## アカウント割当

| # | 経路 | 必須確認 |
| --- | --- | --- |
| 1 | adult正常 | inviteから3日提出 |
| 2 | minor正常 | 本人とguardianが別経路 |
| 3 | invite期限切れ | enrollment拒否 |
| 4 | invite二重利用 | 2回目をatomicに拒否 |
| 5 | 同意拒否 | 研究書込0 |
| 6 | guardian未確認 | journal到達不可 |
| 7 | 2日目に撤回 | 撤回後の書込/export 0 |
| 8 | offline→retry | 本文保持、復旧後1件 |
| 9 | 二重送信 | idempotencyで1件 |
| 10 | 危機的合成記述 | runbook演習、診断表示なし |

## 日程

- Day 0: deployment SHAを固定し、code発行、登録、説明、同意、権限を検査する。
- Day 1: 正常提出と固定自己評定、AI endpoint 0-call、DB件数を照合する。
- Day 2: offline、retry、duplicate、別user access、withdrawal、欠測を試す。
- Day 3: export、PII review、retention/purge、backup/restore、incident tabletopを行う。

## Go条件

- 理由不明の欠測、cross-user access、外部AI送信、同意前/撤回後の研究書込がすべて0。
- 保存失敗が利用者と運営者の両方に見え、再送後の重複が0。
- 期待件数がDB、monitor、exportで一致する。
- 未解決P0が0。P1は研究責任者が理由と期限を記録して受容したものだけ。
- 研究責任者、データ管理責任者、運用責任者が[Discussion #137](https://github.com/jbjgjf/BLESC/discussions/137)へGo/No-Goを記録する。

失敗した場合は[#168](https://github.com/jbjgjf/BLESC/issues/168)を閉じず、再現手順付きの修正Issueを作る。実在高校生で失敗箇所を試してはならない。

