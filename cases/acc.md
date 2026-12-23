# Andrews–Curtis 予想をめぐる研究記録

[SAIR ACC Proof Track](https://competition.sair.foundation/competitions/acc/proof-track) に投稿した **12件の部分成果**を、問いごとにまとめました。2026年10月24日〜12月1日（日本時間） · [SAIRで新しい順に見る](https://competition.sair.foundation/contributor-network?search=kushuel) · [活動年表](../TIMELINE.md)

2つの記号列（語）を、決められた操作で目標の組に変える問題を調べています。例えば、ある条件で最短経路をすべて数えると、119,880本が同じ一手を通りました。**途中で少し長い語を許したら、その一手を避けられるでしょうか。** 11月の投稿では、迂回できるようになる条件と、最短手数そのものが減る条件が違うことが分かりました。

| 調べたこと | 関連する投稿（公開IDの末尾） |
|---|---|
| [構成した手順は最短か](#distances) | 019 → 020 → 030 |
| [途中の長さの制限を緩めると何が変わるか](#paths) | 024・026・029・034 |
| [長さを制限せずに必要な操作を絞れるか](#bounds) | 034 → 039 → 040、041 |
| [操作や分岐を限定すると何が言えるか](#branches) | 059・060 |

各項目の英題から投稿本文へ進めます。SAIR に GitHub の固定版が登録されている10件には資料へのリンクも付けました。024 と 030 は投稿本文に検証方法の記載があります。

<a name="distances"></a>

## 1　構成した手順は最短か

### 10/24　019　n+8 手で到達できるか

指定した初期状態の族から目標の組 `(x, y)` まで、すべての自然数 n（0 を含む）に対して n+8 手の手順を構成した。Lean 4 で手順の長さと到達を確認した。ここで得たのは手数の上界。

[ACC-P000019 · A Lean 4 Formalization of an n+8-Move Upper Bound for a Rank-Two Family](https://competition.sair.foundation/contributor-network/acc/ACC-P000019) · [提出時の資料（3ce25bf1）](https://github.com/kushuel-pixel/acc-nplus8-lean/tree/3ce25bf13b32d31e6989ab663a913b65779624e4)

### 10/30　020　操作を制限したときの最短手数の候補

組の片方を直接反転する操作を除いた NoFlip モデルで、n ≥ 3 なら最短手数は n+8 という候補を提示した。証明案、有限計算の記録、部分的な Lean 資料を収録。一般式は未証明の前提に依存する。

[ACC-P000020 · A conditional n+8 minimality candidate (NoFlip)](https://competition.sair.foundation/contributor-network/acc/ACC-P000020) · [提出時の資料（24db93d0）](https://github.com/kushuel-pixel/vesta-noflip-minimality-candidate/tree/24db93d0827383fb415a6ac9678949bc4d5f2a77)

### 11/23　030　小さい6例で最短手数を確定

NoFlip で n = 0, 1, 2, 3, 4, 5 の最短手数は、順に **4, 7, 9, 11, 12, 13**。020 の未証明の前提を使わず、各例を個別に Lean で証明した。6例だけから一般式は結論できない。

[ACC-P000030 · Exact NoFlip Distances for n = 0, …, 5](https://competition.sair.foundation/contributor-network/acc/ACC-P000030)

<a name="paths"></a>

## 2　途中の長さの制限を緩めると何が変わるか

ここからは Akbulut–Kirby の例 AK(3) を扱います。各地点で、逆元同士を打ち消した後の2つの語の長さを足します。経路の「高さ」は、始点と終点を含む全地点でのこの値の最大です。S は途中の目標として固定した語の組です。

### 11/08　024　42手の最短経路すべてが同じ一手を通る

慣用表記の始点 A から中間地点 S まで、高さの上限を22にすると最短は42手。幅優先探索で数えた最短の操作列119,880本はすべて36手目に同じ遷移を通った。別の操作体系では両方向とも45トークン。距離の Lean 検証はネイティブ計算を信頼する。

[ACC-P000024 · From AK(3) to a fixed relator pair under length cap 22: 42 moves and 45 tokens](https://competition.sair.foundation/contributor-network/acc/ACC-P000024)

### 11/15　026　中間地点から先へ進むには

目標まで進める十分条件を示し、S から特定の終点へ向かう経路で、2つの語を掛け合わせる回数を制限したときの必要条件を調べた。Lean、有限列挙、数学的な論証を併用。S からその十分条件を満たす地点への経路はこの投稿では得ていない。

[ACC-P000026 · Entry criteria and scoped path obstructions for AK(3) and explicit trivializable families](https://competition.sair.foundation/contributor-network/acc/ACC-P000026) · [提出時の資料（30477ecd）](https://github.com/kushuel-pixel/ak3-connection-013/tree/30477ecd1079420481de7569136badc44d194669)

### 11/21　029　必ず通る一手は、どこで迂回できるか

024 と同じ A から S までを比較した。上限23で初めて、36手目に共通していた遷移を避けても42手で着く。上限25で初めて41手で着く。経路の再生には Lean を使い、下界にはネイティブ計算や C++ による探索も使った。上限30での探索結果は Lean 側で仮定している。

[ACC-P000029 · Bypassing the cap-22 bottleneck for AK(3) and testing shorter paths through cap 30](https://competition.sair.foundation/contributor-network/acc/ACC-P000029) · [提出時の資料（906baa95）](https://github.com/kushuel-pixel/ak3-connection-013/tree/906baa95d8a76691b0f2b828e49aedd6b5fbb621)

### 11/27　034　大会の公式始点からも同じ地点へ

公式の `ac-00399` から S への44手の経路を示した。この経路の高さは22で、S 自身の長さの和も22なので、これが高さの最小値になる。44手の最短性は主張していない。さらに共通の商群で2つの語が共役でないことを示し、特定の経路を排除した。Lean 定理と Python の再生記録を収録。

[ACC-P000034 · The minimum peak from the official AK(3) start to S, and nonconjugacy in a common quotient](https://competition.sair.foundation/contributor-network/acc/ACC-P000034) · [提出時の資料（52a3ab75）](https://github.com/kushuel-pixel/ak3-scored399-submission/tree/52a3ab75fdc9a35edd794ad485db2240ba9dcc15)

<a name="bounds"></a>

## 3　長さを制限せずに必要な操作を絞れるか

### 11/28　039　8回未満なら、交互に6回だけ

034 の固定端点 S と `(a, b)` を使い、片方の語の右にもう片方の語かその逆元を掛ける操作を数えた。どちらの語を変えたかを A、B で表すと、8回未満で残るのは `ABABAB` と `BABABA` のみ。高さにも総手数にも上限を置かず Lean で証明した。

[ACC-P000039 · AK(3) Paths from S to (a, b) Require Six Alternating Right Multiplications or at Least Eight](https://competition.sair.foundation/contributor-network/acc/ACC-P000039) · [提出時の資料（f778250b）](https://github.com/kushuel-pixel/ak3-fixed-endpoint-right-multiplication/tree/f778250bd0d4f8dd33f338599d0e1089e3e55b97)

### 11/28　040　残った2通りを排除

039 の2通りを排除し、同じ端点を結ぶ経路には右乗算が**少なくとも8回**必要と示した。Lean による帰着と条件付きの結論、数学的な論証、Python・C++ の計算を組み合わせた。経路が存在するか、8回で足りるかはこの結果からは分からない。

[ACC-P000040 · AK(3) Paths from S to (a, b) Require at Least Eight Right Multiplications](https://competition.sair.foundation/contributor-network/acc/ACC-P000040) · [提出時の資料（67fcdfbc）](https://github.com/kushuel-pixel/ak3-fixed-endpoint-right-multiplication-lower-bound-8/tree/67fcdfbc14e70574dd05209465452440e37c7d3f)

### 11/29　041　どの共役を選んでも可換にならない例

明示的に定義した群 Q_f で、指定した元 P と、もう一つの元 V の任意の共役が可換でないことを Lean で示した。元の群からの商写像の構成と7本の関係式の導出は形式化の範囲外。

[ACC-P000041 · A Noncommutation Obstruction for Arbitrary Conjugators in an AK(3) Quotient](https://competition.sair.foundation/contributor-network/acc/ACC-P000041) · [提出時の資料（2d87c5ab）](https://github.com/kushuel-pixel/ak3-qf-arbitrary-conjugator/tree/2d87c5ab02e1f5f1d00d27fcd9500e9a17ec239d) · [Lean 全ソース](https://github.com/kushuel-pixel/ak3-qf-arbitrary-conjugator/tree/56f1a4e2d5ca151a7c9e4e9a9461c849fa3594a8)

<a name="branches"></a>

## 4　操作や分岐を限定すると何が言えるか

059 は第2の語への操作だけを数え、060 は語を変換した後の長さを測ります。040 では両方の語への右乗算を合計していました。

### 12/01　059　第2の語に右からちょうど3回掛ける場合

`(w, b₄)` から E₃ へ戻る経路の存在を、商群での4条件と同値にした。最後の条件に `xⁿy` を入れると、条件が成立するのは n が 2 の非負整数乗（1, 2, 4, 8, …）のとき、かつそのときに限る。両定理は Lean で確認。別の長さ評価には Python の列挙とその網羅性に関する仮定を使った。

[ACC-P000059 · Three Second-Row Multiplications in AK(3): Four Quotient Conditions and Powers of Two](https://competition.sair.foundation/contributor-network/acc/ACC-P000059) · [提出時の資料（8370d236）](https://github.com/kushuel-pixel/ak3-three-return-four-conditions/tree/8370d23695f78988c2a37ac68bfb128a7d11b89f)

### 12/01　060　固定した分岐で長さ12以下を排除

固定した分岐から得た方程式について、入力語から生成元2とその逆元を消し、自由簡約した後の長さを測った。解があればこの長さは **13以上**になることを Lean で示した。AC 操作の手数や、他の分岐の下界には適用できない。

[ACC-P000060 · A Lean-Verified Projected-Cost Lower Bound for a Fixed AK(3) Branch](https://competition.sair.foundation/contributor-network/acc/ACC-P000060) · [提出時の資料（737b7a76）](https://github.com/kushuel-pixel/ak3-fixed-branch-cost13/tree/737b7a7611722336a6538ba7ea33fcbfe6bbf3c7)

## 確認範囲

12件とも SAIR 上の表示は **Proof of AC / Partial result** です。区分は投稿者による申告で、SAIR は内容を検証していません。ここで扱ったのは特定の入力、操作、端点や分岐についての結果です。Andrews–Curtis 予想全体の解決は主張していません。

検証方法は投稿時の記録に基づきます。この一覧の作成時には計算や証明を再実行していません。第三者による独立再現や専門家の査読の有無は、この一覧では確認していません。

[数学とLean 4](math.md) · [人とAIの役割](../AI_USE.md) · [公開資料と確認範囲](../REPRODUCIBILITY.md) · [活動紹介](../README.md)
