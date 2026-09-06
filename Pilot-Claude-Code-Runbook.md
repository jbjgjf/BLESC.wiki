# Claude Code 実装Runbook

## 作業順

1. [#162 protocol/data dictionary/同意文書](https://github.com/jbjgjf/BLESC/issues/162)を草案化し、人間の未決定事項を明示する。
2. 既存の[#134 同意](https://github.com/jbjgjf/BLESC/issues/134)と[#132 durable save](https://github.com/jbjgjf/BLESC/issues/132)を基盤にする。
3. [#163 invite/enrollment/RLS](https://github.com/jbjgjf/BLESC/issues/163)を実装する。
4. [#164 `/pilot/join` とguardian別経路](https://github.com/jbjgjf/BLESC/issues/164)を実装する。
5. 既存の[#131 原文](https://github.com/jbjgjf/BLESC/issues/131)、[#135 telemetry](https://github.com/jbjgjf/BLESC/issues/135)、[#133 follow-up/fixture除去](https://github.com/jbjgjf/BLESC/issues/133)を統合する。
6. [#165 collection-only](https://github.com/jbjgjf/BLESC/issues/165)でAI外部送信0件を証明する。
7. [#166 pilot専用環境とPR #138展開](https://github.com/jbjgjf/BLESC/issues/166)を行う。
8. [#167 仮名化export/monitor](https://github.com/jbjgjf/BLESC/issues/167)を実装する。
9. [#168 10名×3日dry run](https://github.com/jbjgjf/BLESC/issues/168)を実施する。

## 各Claude Codeセッションの開始文

> BLESCのIssue #NNNだけを担当してください。Issue本文、親Epic #161、依存Issue、既存PR #138を先に読んでください。Acceptance Criteriaを満たす最小の変更を行い、必要なテストを実行してください。DB変更はadditive migration、app deploy、privilege restrictionを分けてください。実データや秘密値を出力しないでください。PR本文に `Closes #NNN`、依存関係、migration順、テスト証拠、残るhuman actionを記載してください。倫理・学校承認や実地dry runをコードだけで完了扱いにしないでください。

各Issue末尾には、そのIssue固有の「Claude Codeへ渡す指示」がある。共通開始文の後にIssue本文をそのまま渡せばよい。

## PRの完了条件

- 対象Issue以外へ無関係な変更を入れない。
- RLS、未同意、未成年の保護者未確認、撤回、再送、別userを否定ケースとしてテストする。
- UIを隠すだけでなくAPI/DBでも拒否する。
- preview URL、commit SHA、CI、E2E結果をIssueへ残す。
- 残る作業は曖昧なTODOにせず、新Issueまたは `needs-human` の具体的な1アクションにする。

ProjectのStatusは、コードPRがmergeされただけで `Done` にしない。対象IssueのAcceptance Criteriaが本番相当環境で確認されて初めて `Done` にする。

