# 招待制パイロット参加設計

## 結論

50名×21日の参加者には、通常の公開signupを入口にせず、`/pilot/join` の招待コードから研究専用の参加フローへ入ってもらう。招待コードは研究参加資格を示すだけで、ログイン認証や同意の代わりにはしない。

```mermaid
stateDiagram-v2
  [*] --> Invited: code発行
  Invited --> AccountBound: code検証 + login/signup
  AccountBound --> InformationRead: 説明文を最後まで確認
  InformationRead --> Assented: 本人が個別に同意
  Assented --> GuardianPending: 18歳未満
  GuardianPending --> Enrolled: 保護者が別経路で確認
  Assented --> Enrolled: 18歳以上
  Enrolled --> Collecting: 研究期間開始
  Collecting --> Withdrawn: いつでも撤回
  Collecting --> Completed: 21日終了
```

各遷移はサーバーが検証する。URL直打ちやcookie変更だけでは次へ進めない。本人assentと保護者確認は別actor・別時刻・別tokenで保存する。

## データの分離

| 領域 | 含むもの | 研究export |
| --- | --- | --- |
| 認証 | email、login user id | 含めない |
| enrollment identity map | user id ↔ participant id | 限定管理者のみ |
| 研究dataset | participant id、相対日、固定自己評定、本文参照、provenance | 仮名化して出力 |
| 運用monitor | 成功、欠測、失敗、撤回、purge状態 | 本文を表示しない |

招待コードはDBへ平文保存しない。hash、期限、最大利用回数、study/cohort、失効日時だけを保持する。本文と認証IDをapplication log、analytics、error reportで同居させない。

## 収集専用モード

最初の50名は基礎データ収集が目的なので、日記本文とversion固定の自己評定を保存する。AIチャット、生成助言、adaptive follow-up、参加者向けグラフ、教員向け推論を停止し、OpenAI/embedding endpointへ本文を送らない。これにより介入がbaselineを変えることと、未評価のAI出力を未成年者へ返すことを避ける。

日次の固定項目は研究protocolで確定する。最低限、気分・ストレス・睡眠・出来事強度などの観測anchorを本文と同じsubmissionへ結び付ける。本文だけではモデルの「正しさ」を独立に評価しにくいためである。

## 実装の正本

- [親Epic #161](https://github.com/jbjgjf/BLESC/issues/161)
- [Pilot Launch Project](https://github.com/users/jbjgjf/projects/2)
- [運用判断 Discussion #137](https://github.com/jbjgjf/BLESC/discussions/137)
- [Claude Code実行順](https://github.com/jbjgjf/BLESC/wiki/Pilot-Claude-Code-Runbook)
- [Dry run判定表](https://github.com/jbjgjf/BLESC/wiki/Pilot-Dry-Run)

コード完了、研究・学校側の承認、10名×3日のdry runは別の証拠として扱う。三つが揃うまで実在高校生の募集を開始しない。

