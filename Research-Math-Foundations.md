# 数学入門：高校数学からモデルを読む

> 公開設計案 / 2026-09-06 / 実装待ち。[同期元の版](https://github.com/jbjgjf/BLESC/blob/d176119/sentra/docs/world-model/math-foundations.md)・[文書PR](https://github.com/jbjgjf/BLESC/pull/157)。実装状況はIssueとPRで確認する。

数式はWiki上で読めるようSVGで表示しています。LaTeX原文は「同期元の版」から参照できます。

[入口](https://github.com/jbjgjf/BLESC/wiki/Research-Engine) / このページは用語を「意味 → 例 → BLESCでの用途」の順に説明する。

## ベクトル・行列・次元

ベクトルは数を順に並べたもの。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/8123a1831fe37887.svg" alt="z=(2,5)" width="77" height="20"> なら2次元で、仮に疲労2・負担5を表す。実際の単位と尺度は測定契約で定義する。高次元の学習表現は単なる数の列であり、各成分に心理学的意味があるとは限らない。
行列はベクトルを変換する数の表。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/0c0bee76fa66b814.svg" alt="A=\begin{pmatrix}0.8&amp;0.1\\0&amp;0.6\end{pmatrix}" width="136" height="46"> なら <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/b1cdd06b5ad524d6.svg" alt="Az=(2.1,3)" width="106" height="20">。この例の数は説明用で、実際の心理係数ではない。非対角成分は別の変数との関係を表現できるが、因果の証明にはならない。
実装では `values` と同じ順番の `feature_names`・`units` を保存する。順番の取り違えは、式が同じでも別モデルになる。

## 確率分布・条件付き確率・期待値

確率分布は複数の結果にどの程度の可能性を置くか。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/d6edf351f7fd1e33.svg" alt="p(y\mid h)" width="61" height="20"> は「状態hを仮定したときの観測yの分布」。期待値 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/869213452f543119.svg" alt="\mathbb E[Y]=\sum_y yp(y)" width="138" height="23"> はその重み付き平均で、必ず起こる結果ではない。連続値では和を積分へ置き換える。
平均が同じでも分布の広さは異なりうる。BLESCでは平均値に加え、予測区間とその計算方法を返す。観測不能を平均0で代用しない。

## 分散・共分散・ガウス分布

分散は <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/837b30e917a89e49.svg" alt="\operatorname{Var}(Y)=\mathbb E[(Y-\mathbb E[Y])^2]" width="208" height="21">。共分散は二変数が一緒にどの程度変わるかを表す。共分散行列の対角は各分散、非対角は組合せの共分散。
ガウス分布 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/722fb6b47102c83d.svg" alt="\mathcal N(\mu,\Sigma)" width="68" height="20"> は平均 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/15cfec7431c10969.svg" alt="\mu" width="12" height="13"> と共分散 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/0e4b6f49b9b46533.svg" alt="\Sigma" width="14" height="13"> で決まる分布。数学的に扱いやすい選択で、人間の状態が常にガウス分布であるという主張ではない。
実装では共分散が対称で、どの方向の分散も負にならないことを確認する。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/ad0c9bf40df57472.svg" alt="\Sigma=LL^\top+\varepsilon I" width="119" height="18"> と構成する方法がある。ここで <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/442a2ca066b044f8.svg" alt="I" width="10" height="13"> は単位行列、<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/597a7d5d8d56b152.svg" alt="\varepsilon&gt;0" width="44" height="14"> は数値安定用。

## ベイズ推定・尤度・事後分布

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/b6533a47e0eef699.svg" alt="p(\theta\mid\mathcal D)=\frac{p(\mathcal D\mid\theta)p(\theta)}{p(\mathcal D)}" width="195" height="46">

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/75e51a37244b90e1.svg" alt="\theta" width="9" height="14"> は未知の係数、<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/2b3c541de896d8bc.svg" alt="\mathcal D" width="15" height="13"> は観測。事前分布は観測前の仮定、尤度はその係数がデータをどれだけ説明するか、事後分布はデータを見た後の不確実性。分母は全体が確率になるための調整。
事後確率0.9は、置いたモデル・事前分布・観測過程の下での値。現実に90%の確率で真という無条件の保証ではない。複数初期値によるばらつきやbootstrapの頻度を、そのままベイズ事後確率と呼ばない。

## 階層モデル・部分プーリング

例として <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/e89a0bfd40293c60.svg" alt="\theta_i\sim\mathcal N(\mu,\tau^2)" width="113" height="21">。個人iの係数を完全に共通にも完全に独立にもしないで、共有する分布から学ぶ。データの少ない人ほど共有分布の影響を受ける傾向がある。
共有分布を集団の真実と固定しない。合成で学んだ分布を実参加者の基準値として導入しない。BLESCでは既存Issue #99の実データ・評価条件に接続する。

## 損失・勾配・正則化

損失はモデルの誤りを一つの数にする関数。平均二乗誤差は <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/538c26d87b90aadf.svg" alt="L=\frac1n\sum_i(\hat y_i-y_i)^2" width="162" height="24">。勾配 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/419672b270aa004f.svg" alt="\nabla_\theta L" width="37" height="16"> は、各係数を少し動かしたとき損失がどちらへどの程度変わるかを並べたもの。
勾配降下は <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/9e037eb74dad8cce.svg" alt="\theta\leftarrow\theta-\eta\nabla_\theta L" width="117" height="18">。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/4cd8ffe0cb9f013f.svg" alt="\eta" width="10" height="13"> は一歩の大きさ。正則化は過度に複雑な解や無意味な解を抑える追加項。例えば <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/7a3a819eba882625.svg" alt="\lambda\sum_j|\theta_j|" width="72" height="23"> は多くの係数を小さくする方向に働く。
学習用の損失が下がっただけでは未知データへの改善を証明できない。評価セットを学習・係数選択に使わない。

## 微分方程式・確率微分方程式・時間尺度

<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/00c9fe1fb7fc0035.svg" alt="\dot z=f(z)" width="69" height="20"> は「現在のzに対し、一瞬あたりどれだけ変わるか」。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/1fa63d89740eb3e9.svg" alt="\dot z=-\lambda z" width="69" height="17"> の解は <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/766936350c38cbba.svg" alt="z(t)=z(0)e^{-\lambda t}" width="123" height="21">。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/e8ade2bd8f89c717.svg" alt="1/\lambda" width="31" height="20"> は変化が減衰する時間尺度。tが日なら <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/8e48694841afa98a.svg" alt="\lambda" width="12" height="14"> の単位は1/日。
<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/325ec9b4a0c0398b.svg" alt="dz=f(z)dt+L\,dW_t" width="169" height="20"> は、規則的な変化に連続時間のランダムな揺らぎを足す確率微分方程式。<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/6474e613eb948842.svg" alt="W_t" width="25" height="16"> はブラウン運動で、小時間 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/0ccef5ec70f42d6c.svg" alt="\Delta t" width="23" height="14"> の増分の標準偏差は <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/19f14f6a7ae6b82b.svg" alt="\sqrt{\Delta t}" width="39" height="21">。日記の欠測をこの揺らぎで「観測済み」に変えることはできない。
数値解法は小刻みな計算による近似。刻み幅の変更で結果が大きく変わらないか調べる。Day 3では離散時間モデルを選んでもよいが、連続時間SDEを実装したとは呼ばない。

## エントロピー・相互情報量

エントロピー <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/34d95cd15d5e60bd.svg" alt="H(X)=-\sum_xp(x)\log_2p(x)" width="233" height="20"> は不確実性の量。半々の二択は1 bit、確実な結果は0 bit。相互情報量 <img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/4ec7661c138c2ff4.svg" alt="I(X;Y)=H(X)-H(X\mid Y)" width="239" height="20"> は、Yを知ってXの不確実性がどれだけ減るか。
質問選択では、回答前後で知りたい量の不確実性がどれだけ減るかを予測する。回答を得る前なので期待値で比べる。LLMが自分で宣言した「自信」を、測定済みの情報量として使わない。

## 評価の確率：区間・較正・bootstrap

90%予測区間は将来観測の範囲についての主張。ベイズ信用区間はパラメータ等の事後分布の範囲。頻度論の信頼区間は反復標本での手続きの性質。何に対する区間かと方法を表示する。
較正とは、例えば90%区間に実際の観測がおおむね90%入るかを調べること。区間を極端に広くすれば被覆率は上がるため、幅と予測誤差も評価する。
bootstrapはデータの単位を再抽出して推定のばらつきを調べる手法。縦断データでは日記を独立な点として再抽出せず、参加者や連続ブロックなど依存関係を考慮した単位を選ぶ。

## 識別可能性・交絡・介入

識別可能とは、仮定の下で観測分布から知りたい量が一意に定まること。予測が同じでも、隠れた変数の意味や因果の向きが異なるモデルはありうる。
交絡は、別の要因が二つの変数へ影響すること。試験予定が睡眠と負担の双方に関われば、両者の相関だけでは一方から他方への作用を決められない。
<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/059cf211bf96a47b.svg" alt="p(y\mid x)" width="61" height="20"> はxを観測した条件、<img src="https://raw.githubusercontent.com/wiki/jbjgjf/BLESC/assets/math/feca387a2631ebfd.svg" alt="p(y\mid do(x))" width="95" height="20"> はxを設定する操作の条件。両者の一致には追加仮定がいる。アプリ内でノード値を変更した結果は「モデル内シミュレーション」として扱う。
