# 数学とLean 4による形式検証

**[SAIR ACCの研究記録 · 公開投稿12件](acc.md)**　手順の構成から、最短経路の比較、特定の操作が何回必要かの検証まで、問いごとに投稿本文と検証資料をまとめました。

このページでは最初の投稿と、[小さなLean検証例](#小さなlean検証例)を紹介します。

## 最初の投稿で示した n+8 手の上界

固定した操作モデルのもとで、指定した入力族から目標の順序付きの組(x, y)へ、すべての自然数n（0を含む）についてn+8手で到達する構成をLean 4で形式化しました。これは上界の構成です。この投稿では最短性を扱っていません。

### 公開資料

- [公開リポジトリ：acc-nplus8-lean](https://github.com/kushuel-pixel/acc-nplus8-lean)
- [投稿で参照する固定commit](https://github.com/kushuel-pixel/acc-nplus8-lean/tree/3ce25bf13b32d31e6989ab663a913b65779624e4)
- [対象命題・操作・再実行手順](https://github.com/kushuel-pixel/acc-nplus8-lean/blob/3ce25bf13b32d31e6989ab663a913b65779624e4/README.md)

2026-10-23のローカル再実行記録を公開資料に収録しています。第三者による独立再現と、人間専門家の査読は未確認です。

### SAIRへの投稿

- 投稿先：SAIR ACC Proof Track
- 公開ID：[ACC-P000019](https://competition.sair.foundation/contributor-network/acc/ACC-P000019)
- タイトル：*A Lean 4 Formalization of an n+8-Move Upper Bound for a Rank-Two Family*
- 表示区分：**Proof of AC / Partial result**
- 参照commit：`3ce25bf13b32d31e6989ab663a913b65779624e4`

これは指定した族の上界に関する部分成果であり、Andrews–Curtis予想全体を解決したという主張ではありません。SAIRも、主張区分と完全性は著者の申告であり、投稿をプラットフォームでは検証していないと表示しています。

## 小さなLean検証例

- [ダンス帽 × 閉区間：日本語の案内](https://github.com/kushuel-pixel/lean-dunce-hat-collapse/blob/6e22ef5d8454b8c3a7c96f640ea6791713ee7191/README.ja.md)：既知の具体例の131手の縮約手順と連続収縮をLeanで確認しています。一般のZeeman予想の解決は主張していません。
- [4×4ライツアウト：日本語の案内](https://github.com/kushuel-pixel/lean-lights-out-4x4/blob/1606c1627682ebe7965fb1ce5baa7b60e474c639/README_ja.md)：穴なし・角・辺・内側に穴がある4種類の代表盤面で、解ける配置の最短手数の最大値をLeanで確認しています。回転・反転による盤面の分類や、実際の操作列から形式モデルへの帰着は案内文で別に説明しています。

具体例に対象を絞った検証資料として、証明コードと再現手順を公開しています。

## 利用許諾

n+8手上界の資料では、対象として列挙したコード・設定23ファイルはApache-2.0、説明文・検証記録はCC BY 4.0です。対象ファイルと第三者の権利の扱いは[同資料の利用許諾](https://github.com/kushuel-pixel/acc-nplus8-lean/blob/3ce25bf13b32d31e6989ab663a913b65779624e4/LICENSING.md)を参照してください。

小例2点の利用条件は、それぞれのリポジトリのLICENSEと依存ライブラリのライセンスを参照してください。

[年表へ戻る](../TIMELINE.md)
