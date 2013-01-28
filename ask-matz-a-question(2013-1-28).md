matz さんに聞いておきたいこと、確認していきたいことをまとめておくページ

* 正規表現
  * 現行の pull-request についてどう思いますか?
  * 正規表現クラスの拡張ポリシー
  * parse.y を触る拡張の方針について

* require 系
  * メモリ上(char)の .mrb を読み書きする関数が欲しい
    * Kernel#compile, Kernel#load_mrb_str を実現するためのユーティリティとなる
  * Kernel#compile, Kernel#load_mrb_str の実装は mrbgem で?
  * .mrbのバイナリ化の予定/展望

* 自動テスト
  * 14プラットホームでやってます (うち2つは製品で使っている)
  * MTest: failしたときに原因を追いかけやすいので、標準で入れたい (mrbtestだけでも)

* misc
  * irep の単位で自分自身を操作するクラスってどう思いますか?
  * コンパイラは今後もCで書くつもりですか? 最適化コンパイラを作る予定などはありませんか?
  * mrbgems をどうまとめるか?
  * 軽量 Ruby フォーラム
