新しい mrbgem の追加のしかた

0. サンプルを mrbgems/g の下にコピーする。拡張の実装が .c だけなら c_extension_example を、.rb だけなら ruby_extension_example を、.c と .rb の両方からなるなら c_and_ruby_extension_example をディレクトリごとコピーする。
0. ディレクトリをリネームする。
0. Makefile の先頭行を書き換える
0. GEMS.active にその拡張の名前を追加する (依存関係が無い限り、ソートしておくこと)

dir モジュールの例:

```-
$ cp -r doc/mrbgems/c_and_ruby_extension_example mrbgems/g
$ echo dir >> mrbgems/GEMS.active
$ cd mrbgems/g
$ mv -i c_and_ruby_extension_example dir
$ vi dir/Makefile
(先頭行だけ書き換える)
GEM := dir
$ rm dir/src/example.c
$ vi dir/src/dir.c
(.c の実装を書く。エントリポイントとして mrb_XXX_gem_init を置くのを忘れない。)
$ rm dir/mrblib/example.rb
$ vi dir/mrblib/dir.rb
(.rb の実装を書く)
$ rm test/example.rb 
$ touch test/dir.rb 
(何も無いとエラーになるため空ファイルを作っておく)
$ make clean
(GEMS.active を変更した後は clean が必要)
$ make
$ make test

$ vi include/mrbconf.h
(DISABLE_DIR の類を削除する)
$ vi src/init_ext.c
(mrb_init_dir の類を削除する)
$ rm -r src/ext/dir
$ rm mrblib/ext/dir.rb
```