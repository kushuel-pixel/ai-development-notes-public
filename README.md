# kushuel（クシュ）｜AIを使った研究・開発と検証

私は英語もプログラムコードも、自力では読み書きできません。AIと日本語で対話しながら、ソフトウェアを作り、仮説を試しています。

題材が変わっても、大切にしているのは「何を確かめれば、この結果を次の作業に使えるか」という問いです。

ゲーム用ツールの挙動を調べるときは、入力条件を変えて計算結果を見比べます。数学では、主張が成り立つ条件を明示し、証明をLean 4で検査します。このページでは、それぞれの題材で何を試し、どこまで確認できたかを紹介します。

*I rely on AI to read and write both English and code. I work with AI in Japanese to build software and test ideas. My work ranges from game tools to formal verification. I document what I checked and what remains open.*

**[将棋AIをもっと強くしたい。そこから、なぜ指し手が変わったのかを調べるまで](cases/shogi.md)**

同じ局面で違う手を選んだのは、より多く読めたからでしょうか。将棋ソフトの比較から始まった追試と、Codexに任せた候補探しを振り返ります。

## その他の研究テーマ

以下のテーマは、個別の活動記録を公開している事例を除き、項目名のみの紹介です。

- AIを使った仮説の検証と反証
- プログラミング言語とコンパイラ
- 既存ソフトウェアとAIの連携
- 経済シミュレーション

## 公開している活動記録

| 題材 | 取り組んだこと | 読める資料 |
|---|---|---|
| [ジャンケンゲーム](cases/janken.md) | 勝敗を表示する習作から、ライフ制と対戦履歴を備えた「三手決闘」へ | 試作の経緯 |
| [Path of Building](cases/pob.md) | フラスコの有効・無効など、入力の違いが計算結果にどう影響するかを調査 | 調査の概要 |
| [VLN](cases/vln.md) | ツールの試作と見直し | 開発を振り返った記録 |
| [将棋AIの比較実験](cases/shogi.md) | 指し手が変わる条件を調べ、強さを別の開始局面で再試験 | 実験の集計と人・AIの役割 |
| [数学と形式検証](cases/math.md) | パズルの最短手数や、指定した操作で目標に到達できる手数を検証 | [ACCの投稿12件と検証資料](cases/acc.md) · [小さなLean検証例](cases/math.md#小さなlean検証例) |

## 人とAIの役割

私は目的、調べる範囲、優先順位を決め、結果を採用するか判断します。調査、設計案、実装、証明候補の作成、検証、文書作成にはAIを活用しています。

[人間とAIの役割](AI_USE.md) · [活動年表](TIMELINE.md) · [公開資料と確認範囲](REPRODUCIBILITY.md)

## 手元で検証を試す

- [4×4ライツアウト](https://github.com/kushuel-pixel/lean-lights-out-4x4) — 代表盤面4種類で、解ける配置のうち最も手数がかかるものを調べます。Leanによる証明と、別の方法で検算する手順があります。
- [ダンス帽 × 閉区間](https://github.com/kushuel-pixel/lean-dunce-hat-collapse) — 既知の具体例で、131手の縮約手順と連続収縮を確認します。
- [指定した入力族の n+8 手上界](https://github.com/kushuel-pixel/acc-nplus8-lean) — 固定した操作モデルでの到達手順を示した部分成果です。最短性は主張していません。[ACC-P000019 の対象範囲と未確認事項](cases/math.md) · [投稿時の固定版](https://github.com/kushuel-pixel/acc-nplus8-lean/tree/3ce25bf13b32d31e6989ab663a913b65779624e4)

[SAIR ACCの研究記録](cases/acc.md)には、最短経路の比較や必要な操作回数の検証など、2026年10月〜12月に投稿した部分成果をまとめました。投稿の区分は著者による申告です。検証方法と適用範囲は各項目に記載しています。

## ご質問・改善案

公開資料へのご質問や改善案は [GitHub Issues](https://github.com/kushuel-pixel/ai-development-notes-public/issues) にお寄せください。投稿は公開されますので、個人情報や非公開資料は載せないでください。

[公開範囲とライセンス](PUBLICATION_POLICY.md) · 2026年12月23日更新（日本時間）

Copyright 2026 kushuel
