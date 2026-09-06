# BLESC研究エンジン：設計とチーム実装の入口

> 公開設計案 / 2026-09-06 / 実装待ち。[同期元の版](https://github.com/jbjgjf/BLESC/blob/d176119/sentra/docs/world-model/README.md)・[文書PR](https://github.com/jbjgjf/BLESC/pull/157)。実装状況はIssueとPRで確認する。

## 実行と議論への入口

- [Project：7チームの実行ボード](https://github.com/users/jbjgjf/projects/4)
- [Epic：全タスク一覧](https://github.com/jbjgjf/BLESC/issues/156)
- [Discussion：設計変更・異論・担当の相談](https://github.com/jbjgjf/BLESC/discussions/160)
- 文書レビューPR：[foundation](https://github.com/jbjgjf/BLESC/pull/157) / [contracts](https://github.com/jbjgjf/BLESC/pull/158) / [delivery](https://github.com/jbjgjf/BLESC/pull/159)

実装14件と後続研究3件を登録済み。受付責任者はjbjgjf、実装担当は引受時に確定する。この公開はClaudeチームの起動や実装の完了を意味しない。

| Team | 担当指示 | 個別Issue |
| --- | --- | --- |
| T0 | [T0への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T0) | [#139](https://github.com/jbjgjf/BLESC/issues/139) / [#140](https://github.com/jbjgjf/BLESC/issues/140) |
| T1 | [T1への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T1) | [#141](https://github.com/jbjgjf/BLESC/issues/141) / [#142](https://github.com/jbjgjf/BLESC/issues/142) |
| T2 | [T2への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T2) | [#143](https://github.com/jbjgjf/BLESC/issues/143) / [#144](https://github.com/jbjgjf/BLESC/issues/144) |
| T3 | [T3への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T3) | [#145](https://github.com/jbjgjf/BLESC/issues/145) / [#146](https://github.com/jbjgjf/BLESC/issues/146) |
| T4 | [T4への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T4) | [#147](https://github.com/jbjgjf/BLESC/issues/147) / [#148](https://github.com/jbjgjf/BLESC/issues/148) |
| T5 | [T5への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T5) | [#149](https://github.com/jbjgjf/BLESC/issues/149) / [#150](https://github.com/jbjgjf/BLESC/issues/150) |
| T6 | [T6への依頼](https://github.com/jbjgjf/BLESC/wiki/Research-Team-T6) | [#151](https://github.com/jbjgjf/BLESC/issues/151) / [#152](https://github.com/jbjgjf/BLESC/issues/152) |


版: `research-plan-v1` / 2026-09-06。状態: **実装前の設計**。
コード確認基準: `main@7f5763d5adc3aff4d89d9e8ff1c478cc0b722777`。記載する新API・CLI・配置先は予定であり、現行機能ではない。

## 何を作るか

日記と補助観測から、将来の観測を予測する内部状態を学習する。その内部モデルから人が読めるグラフを取り出し、説明の忠実さと予測の誤差を別々に検証する。個人差、履歴、観測の欠落、構造の不確実性を保存する。神経回路の復元や診断を完成目標とはしない。

**3日間の目標は、合成データを使う研究用プロトタイプの統合と再現可能な評価である。** 全研究構想の完成、50人での有効性証明、参加者への公開を意味しない。高度な研究目標は維持し、実装済み・実験的・未検証を区別する。

## 読む順番

| 読者・目的 | 資料 |
| --- | --- |
| 全員：目的と再利用範囲を理解する | [全体設計](https://github.com/jbjgjf/BLESC/wiki/Research-Architecture) |
| 数式を理解したい | [数学入門](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Foundations) → [モデルの数学](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Models) |
| 先行研究と主張の限界を確認する | [研究根拠と訂正](https://github.com/jbjgjf/BLESC/wiki/Research-Evidence) |
| 実装者：入出力を揃える | [受け渡し仕様](https://github.com/jbjgjf/BLESC/wiki/Research-Contracts) |
| 評価者：何をもって成功とするか | [評価仕様](https://github.com/jbjgjf/BLESC/wiki/Research-Evaluation) |
| 統括：誰が何をいつ作るか | [72時間の実行計画](https://github.com/jbjgjf/BLESC/wiki/Research-Delivery) |
| Claudeへ担当作業を渡す | [共通指示とチーム別指示](https://github.com/jbjgjf/BLESC/wiki/Research-Team-Briefs) |

Wikiの入口は [Research-Engine](https://github.com/jbjgjf/BLESC/wiki/Research-Engine)。Wikiは読むための公開版、ここは変更履歴をレビューする版とする。Wikiページに同期元のコミットを残す。変更した仕様をIssue・PR・Discussionへリンクする。

## 既存の作業との関係

- 既存Epic [#102](https://github.com/jbjgjf/BLESC/issues/102)、未完了の [#99](https://github.com/jbjgjf/BLESC/issues/99)・[#100](https://github.com/jbjgjf/BLESC/issues/100) を参照する。新しい研究基盤ができても、これらを自動的に完了にはしない。
- パイロットは [Project 2](https://github.com/users/jbjgjf/projects/2)、運用判断は [Discussion 137](https://github.com/jbjgjf/BLESC/discussions/137) で管理する。
- [PR 138](https://github.com/jbjgjf/BLESC/pull/138) は、確認時点では未マージの同意・保存経路の修正。新チームはそのファイルを同時に変更しない。
- 50人×21日は最大1,050記録、各人の隣接した日次遷移は最大20組。大規模モデルのゼロからの学習データ量と同一視しない。
- 既存の `learning_stages_roadmap.md` は過去のコミットに基づく資料。現在の着手可否は最新mainとIssue/PRの状態を再確認する。

## 完了を表す言葉

`documented` は文書化済み、`implemented` は動作する実装、`synthetic-tested` は合成条件で検証、`empirically-validated` は別途定義した実観測で検証。四つを取り違えない。固定値だけの画面、インターフェースだけのクラス、未学習の重みを研究エンジンの完成として扱わない。
