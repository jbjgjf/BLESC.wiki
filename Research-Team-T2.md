# T2：学習する表現

[全体設計](https://github.com/jbjgjf/BLESC/wiki/Research-Architecture) / [数学入門](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Foundations) / [モデルの数学](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Models) / [契約](https://github.com/jbjgjf/BLESC/wiki/Research-Contracts) / [評価](https://github.com/jbjgjf/BLESC/wiki/Research-Evaluation) / [72時間計画](https://github.com/jbjgjf/BLESC/wiki/Research-Delivery)

> 担当Claudeへ、このページ全体と担当Issueを渡してください。実装担当はまだ未割当です。

担当Issue: [#143](https://github.com/jbjgjf/BLESC/issues/143) / [#144](https://github.com/jbjgjf/BLESC/issues/144)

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
担当はT2aとT2b、所有範囲はresearch_engine/representationです。
C1を入力し、C2のEncodedSequenceを返す小型の予測encoderを実装してください。Day 3は合成の数値観測を使い、外部APIなしで本当に重みを更新します。
過去から将来の観測/表現を予測する目標を用意し、constant representationへの崩壊を検査します。使用する目標側の更新法と正則化を説明してください。
真の潜在状態やheldoutを教師に混ぜず、各時点でavailable_atまでの履歴だけをencodeします。JEPA論文を完全再現していなければ別のmodel_kindにします。
fit、encode、save/loadを用意し、artifactにschema、normalizer、設定、seed、データhashを含めてください。ロード後の出力を比較します。
受け入れ：更新が生じた学習ログとcheckpoint／漏洩と崩壊を検出する試験／未学習・不一致を拒否する再読込試験。
T3/T4へ凍結したencoder版と実際のEncodedSequenceを渡してください。潜在軸を未検証の感情名に置き換えません。
```

[同期元](https://github.com/jbjgjf/BLESC/blob/f72b97d/sentra/docs/world-model/team-briefs.md) / [変更提案](https://github.com/jbjgjf/BLESC/discussions/160)
