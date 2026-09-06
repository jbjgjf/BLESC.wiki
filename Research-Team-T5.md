# T5：独立評価・反証

[全体設計](https://github.com/jbjgjf/BLESC/wiki/Research-Architecture) / [数学入門](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Foundations) / [モデルの数学](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Models) / [契約](https://github.com/jbjgjf/BLESC/wiki/Research-Contracts) / [評価](https://github.com/jbjgjf/BLESC/wiki/Research-Evaluation) / [72時間計画](https://github.com/jbjgjf/BLESC/wiki/Research-Delivery)

> 担当Claudeへ、このページ全体と担当Issueを渡してください。実装担当はまだ未割当です。

担当Issue: [#149](https://github.com/jbjgjf/BLESC/issues/149) / [#150](https://github.com/jbjgjf/BLESC/issues/150)

## 共通指示

```text
あなたはBLESC研究エンジンの担当チームです。担当Issueの成果と受け入れ条件まで実装してください。
この会話を知らない前提で、Wiki Research-Engine、全体設計、数学入門、モデルの数学、受け渡し仕様、評価仕様、72時間計画、担当Issueを読んでください。
リポジトリのCONTRIBUTING.mdと適用されるAGENTS.mdを読み、最新mainと既存PRを確認してください。文書の予定パスを実装済みと誤認しないでください。
目的は、合成観測→学習表現→履歴を使う予測→学習する説明グラフ→独立評価をつなぐことです。3日間で人の全精神状態や因果を解明したとは主張しません。
独立したbranch/worktreeを用意し、担当チームの所有範囲で変更してください。共有schema/依存/CI/API登録の変更はT0へ提案します。PR #138の保存・同意経路を同時に編集しません。
入力と出力はresearch-plan-v1の契約に合わせます。依存実装がまだない場合は版付きfixtureで開発を進め、最後に本物の出力へ差し替えます。
未学習の重み、固定された数値、ランダムな出力を成功として扱わないでください。未対応、データ不足、失敗は型で返します。機能フラグを正直に記録します。
観測とモデルの候補、モデル内操作と現実の因果、bootstrap頻度と事後確率、合成評価と実参加者評価を区別してください。
raw journal、参加者識別情報、認証情報をGitHubへ書かないでください。初回は合成データだけを扱い、API/クラウド費用が必要な拡張はT0へ実測可能な計画を渡します。
各式について「変数・単位・仮定・目的・実装箇所・破綻条件」を短く説明してください。高校数学を超える語は数学解説へリンクし、未掲載なら説明案を添えます。
PRを小さく分け、担当Issue、動作例、意味のあるテスト、再現コマンド、AI使用、残る制約を記載してください。自分だけでレビュー完了にしません。
最後にcommit SHA、契約版、artifactの場所、実際に実行した検証、未完了事項をIssueへ残してください。コマンドを実行していない場合はその旨を書いてください。
```

## このチームの作業

```text
担当はT5aとT5b、所有範囲はresearch_engine/evaluationと独立した合成fixtureです。
評価仕様のS1〜S5を用意し、H6までに生成器、分割、seed、比較、測定値と解釈を固定してください。真の潜在状態と構造は学習側へ渡しません。
T1には観測と分割規約を渡します。T2〜T4の出力に対し同じtarget・単位・splitで比較し、悪化や未対応もC5へ出します。
最低3seedの実測値、予測誤差、区間の被覆率/幅、説明忠実度、合成構造回復、計算量を報告してください。該当しない指標はnullと理由にします。
未来の一行を入れる、未学習重みを使う、schemaを入れ替える等の故障を注入し、評価が拒否できることを確かめてください。
予測台帳はcutoff、発行時刻、model/input/output hashを持ち、historical_simulationとprospectiveを分けます。hashだけで改ざん不能とは説明しません。
受け入れ：漏洩検査と反例が失敗を捕捉／実baselineと新モデルの同一report／再実行コマンド、利用量、限界が揃う。
モデル作者が最終テストを見てから条件を変更した場合は新しい実験版にし、既存結果を消さないでください。
```

[同期元](https://github.com/jbjgjf/BLESC/blob/f72b97d/sentra/docs/world-model/team-briefs.md) / [変更提案](https://github.com/jbjgjf/BLESC/discussions/160)
