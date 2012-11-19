C言語拡張を新規追加する時の手順のメモ

0. include/mrbconf.h にコメントアウトした DISABLE_XXX マクロと、ENABLE_XXX マクロを追加する。
0. src/init_ext.c に mrb_init_XXX を追加する。
0. src/ext に XXX ディレクトリを掘る (既存のディレクトリに .c を追加する場合は不要)
0. src/ext/XXX/XXX.c を書く。
0. mrblib/ext/XXX.rb を書く (必要なら)。
0. test/t/XXX.rb または test/posix/XXX.sh を書く。
0. 以上

## .rb モジュールを書く時の注意
DISABLE_XXX でモジュールが外されていても問題がないようにすること。
例えば Digest モジュールなら、.rb 全体を ``if Object.const_defined? :Digest`` と ``end`` で囲う。
