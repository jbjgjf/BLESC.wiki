# モデルの数学：表現、記憶、説明、構造

> 公開設計案 / 2026-09-06 / 実装待ち。[同期元の版](https://github.com/jbjgjf/BLESC/blob/d176119/sentra/docs/world-model/math-models.md)・[文書PR](https://github.com/jbjgjf/BLESC/pull/157)。実装状況はIssueとPRで確認する。

数式はWiki上で読めるようSVGで表示しています。LaTeX原文は「同期元の版」から参照できます。

[入口](https://github.com/jbjgjf/BLESC/wiki/Research-Engine) / 前提は [数学入門](https://github.com/jbjgjf/BLESC/wiki/Research-Math-Foundations)。式は設計案であり、実装や実データでの妥当性の証明ではない。

## 表現学習とJEPA

エンコーダー <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/5864a2ca82e50724.svg" alt="E" width="15" height="13"> は観測をベクトルへ変換する関数。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/91bb3e9db4553a89.svg" alt="h_t=E(\mathcal H_t)" width="95" height="20"> とし、過去だけから作った <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/6a59abf1590da56e.svg" alt="h_t" width="18" height="17"> で将来観測の表現を予測する。

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/4d61b402e36ad608.svg" alt="L_{rep}=\sum_k\|P_k(E(\mathcal H_t))-\operatorname{sg}(\bar E(y_{t+k}))\|^2+\lambda R" width="371" height="42">

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/e98dc06ec262f43f.svg" alt="P_k" width="21" height="16"> はk先予測、<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/0cbf5aa67358636c.svg" alt="\bar E" width="15" height="18"> は目標側、sgはその計算経路へ勾配を流さない操作。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/b45559a58b73b5fa.svg" alt="R" width="15" height="14"> はすべてを同じベクトルにする崩壊を防ぐ制約。目標側の更新方法とRを実験設定に記録する。目標が将来にあることは教師信号として許されるが、推論入力へ将来を混ぜない。
事前学習は他の適法に使えるデータで共通表現を学ぶこと。微調整はその重みを対象データで更新すること。外部APIによる言語抽出と、自前の重みを更新する学習を区別する。
LeJEPAの識別理論には定常性や潜在分布等の条件がある。BLESCの心理的な軸が一意に回復できるという定理として使わない。Day 3の小型予測エンコーダーは、論文の完全再現と別に命名する。[理論研究](https://arxiv.org/abs/2605.26379)

## 射影と因果抽象化

射影 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/79a054aa0740dde8.svg" alt="\tau" width="10" height="9"> は詳細状態hを説明状態zへ写す関数。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/265659e4933da0c2.svg" alt="\omega" width="12" height="9"> は操作の対応。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/a6980d6fe3a980a9.svg" alt="\tau(F(h,a))\approx g(\tau(h),\omega(a))" width="213" height="20"> なら、詳細モデルを動かしてから要約する結果と、要約したモデルを動かす結果が一致する。
確率遷移では、分布を比較する。pushforward <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/bd91e329cbe44467.svg" alt="\tau_\#P" width="36" height="19"> はPから取った状態をすべて <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/79a054aa0740dde8.svg" alt="\tau" width="10" height="9"> で変換したときの分布。

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/f60f4fd5cad9521c.svg" alt="L_{abs}=\mathbb E_{h,a}\left[W_2^2(\tau_\#K_F(\cdot\mid h,a),K_g(\cdot\mid\tau(h),\omega(a)))\right]" width="419" height="24">

Wasserstein距離 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/a8ddc60460c54884.svg" alt="W_2" width="27" height="16"> は二つの分布の質量を運び合わせる最小の二乗移動コストの平方根。例として同じ幅の一次元正規分布では、平均差の絶対値に等しい。一般分布では計算方法が必要で、平均二乗誤差だけをWasserstein距離と呼ばない。
Day 3では平均の一致誤差とサンプルによる分布比較を別メトリクスにしてよい。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/79a054aa0740dde8.svg" alt="\tau" width="10" height="9"> を定数にするだけで一致を達成しないよう、zからの予測と独立した測定への対応も要求する。観測上の一致だけでは、未検証の操作の下で一致するとはいえない。[因果抽象化の理論](https://www.jmlr.org/papers/v26/23-0058.html)

## 圧縮すると記憶が必要になる理由

残す状態zと省略する状態wが <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/c53580c1ab1df077.svg" alt="\dot z=Az+Bw,\ \dot w=Cz+Dw" width="237" height="19"> に従うとする。第二式を解いて代入すると、

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/a22c1dc40013519d.svg" alt="\dot z(t)=Az(t)+Be^{Dt}w(0)+\int_0^tBe^{D(t-s)}Cz(s)ds" width="389" height="47">

となる。行列指数 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/4d7992365ad03a64.svg" alt="e^{Dt}" width="27" height="17"> は、スカラーの指数関数を行列へ拡張したもので、この線形系の時間発展を表す。積分項が過去の状態の影響を足し合わせる「記憶」。現在のzが同じでも、省略された状態や過去により将来は異なりうる。
実装候補は、減衰する複数の記憶状態、履歴を使うニューラルネット、連続時間の閉包モデル。Day 3では「同じ現在値・異なる履歴」の合成ペアで、記憶なしモデルとの差を測る。

## 状態の切り替わりとsemi-Markov

Markovモデルでは次の分布は現在の状態に依存する。switchingモデルは、モード <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/34f23ef5bb17d2d1.svg" alt="r_t" width="16" height="12"> に応じて <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/c23f5278a1edb60f.svg" alt="F_{r_t}" width="25" height="18"> を使い分ける。semi-Markovでは、今のモードにどれだけ長く滞在したかも次の切り替えに関係する。
モードを病名として解釈しない。複数の時間尺度を表現できるかを合成系列で試し、モード数や持続時間分布を選ぶ。神経活動を対象にした先行例を、日記での有効性の証明に置き換えない。[irSLDS, ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/7f64034009f4a5fa417a57e1a987c5cd-Abstract-Conference.html)

## ハイパーグラフ・疎な構造・ヤコビアン

通常の辺は二つのノードを結ぶ。ハイパーエッジは複数のノードの組を一つの関係として扱う。例 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/f7d9a9106937fc5f.svg" alt="\dot z_3=a z_1+b z_2+c z_1z_2" width="184" height="18"> のcが組合せの作用を表す。一般の非線形グラフでもこの関数は表現できるが、組合せを構造として取り出すと説明と比較がしやすい。
疎とは、候補のうち少数だけが作用するという仮定。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/81509253065f3bbe.svg" alt="\ell_1" width="17" height="17"> 正則化等で候補を絞るが、少なくすれば自動的に真になるわけではない。座標変換で相互作用の形は変わるため、変数の意味と尺度を固定して比較する。
ヤコビアン <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/c2d97fd37176f157.svg" alt="J_{jk}=\partial f_j/\partial z_k" width="115" height="20"> は、状態kを少し動かしたとき状態jの変化率がどれだけ変わるかの表。局所的なモデル感度であり、そのまま人への介入効果ではない。[高次構造推定](https://www.nature.com/articles/s41467-025-57664-2)

## 構造の分布とGFlowNet

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/5272eac0cde48926.svg" alt="p(G,\Theta,Z\mid\mathcal D)" width="116" height="20"> は、グラフ・係数・状態の不確実性を同時に保つ目標。構造の数は非常に多い。MCMCは候補間を移動して分布を近似する方法、GFlowNetは候補を順に組み立てる生成過程を学び、目的の分布に沿った候補を得る方法。
DAG-GFlowNetのDAGは有向非巡回グラフ。睡眠と負担の循環を扱うには、時間を展開する等の別の設計が必要。Day 3の複数seedやbootstrapによる候補頻度は `bootstrap_frequency` 等と命名し、事後確率に昇格させない。[DAG-GFlowNet](https://arxiv.org/abs/2202.13903)

## 部分識別・質問選択・報告過程

仮定と観測に合うモデル集合を <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/ddcf9c176e8a16e0.svg" alt="\mathcal M(\mathcal D)" width="53" height="20"> とし、知りたい効果Qについて <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/504897383da654ad.svg" alt="[\inf_M Q(M),\sup_M Q(M)]" width="207" height="20"> を考える。データだけでは決まらない範囲を表す部分識別で、事後信用区間とは異なる。有限データでの推定誤差も別に考慮する。[離散SCMでの研究](https://arxiv.org/abs/2608.20841)
質問選択は <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/00c44ffeea347ce6.svg" alt="q^*=\arg\max_q[I(Q;Y_q\mid\mathcal D)-\lambda\operatorname{Burden}(q)]" width="346" height="20">。argmaxは最も大きくする選択肢を返す記号。回答の予測モデルが誤れば選択も誤るので、固定質問との比較が必要。
記録の有無Mと内容yを <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/b2d8d92fbce50ade.svg" alt="p(M\mid h,\text{予定,負担})p(y\mid h,M=1,\text{質問})" width="332" height="20"> のように分ける。欠測が未知の状態に依存するMNARでは、同じ観測に合う別の欠測理由がありうる。共同モデルを置くことだけでは識別できず、補助情報・実験設計・感度分析が必要。[観測時刻も扱うLatent ODE](https://arxiv.org/abs/1907.03907)

## 複数の損失をどう使うか

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/9f375d0170cdcc72.svg" alt="L=L_{forecast}+\lambda_aL_{abs}+\lambda_zL_{anchor}+\lambda_rR" width="335" height="19"> は一つの設計候補。forecastは将来予測、absは説明の忠実さ、anchorは独立した測定との対応、Rは過度な複雑さ等への制約。
単位・尺度が異なるので、係数は訓練/検証だけで決め、実験に保存する。総損失だけを見ず、各項のトレードオフを報告する。Day 3はT2→T3→T4の順に重みを固定して学習し、全体同時学習は次段階とする。
