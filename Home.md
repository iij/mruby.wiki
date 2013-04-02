## mruby CI
- http://m.ruby.iijgio.com

## 拡張モジュール
- [[Dir]], [[Errno]], [[ipaddr]], [[require]], [[TLS]]
- [[Extensions to be merged]]

## 開発参考情報
- [[How to write a new mrbgem]] : mrbgem の書き方
- [[How to write a new extension]] : 拡張モジュールの書き方
- [[Pitfalls]] : mruby 開発の落とし穴
- [[Tips]] : mruby 開発のヒント

## 開発のルール
0. 本家にマージするかもしれないコードの commit log やドキュメントは英語で書く
0. 本家にマージしないつもりのコードやドキュメントは日本人にわかりやすく日本語で書く
0. テストが書けるコードにはテストを書く。なおテストコードの commit は後回しにしても良いが、
その場合はテストを書くというタスクを issue に登録しておく。
0. issue は好きに登録して良い。また issue は日本語で書く。commit hook による issue クローズは、推奨されるが強制はしない。
0. 他者のコードを持ってくる時は commit する者の責任でライセンスを確認しておくこと。
mruby ライセンスと矛盾するコードは入れてはならない。