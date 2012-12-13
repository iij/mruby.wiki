新しい mrbgem の追加のしかた

dir モジュールの例:
```-
$ cp -r doc/mrbgems/c_and_ruby_extension_example mrbgems/g
(拡張の実装が .c だけなら c_extension_example を、.rb だけなら ruby_extension_example を、.c と .rb の両方からなるなら c_and_ruby_extension_example)
(XXX: Makefile 以外はコピーする必要もないか?)

$ echo dir >> mrbgems/GEMS.active
(実際にはちゃんと依存関係を考慮しつつソートしておくこと)
$ mkdir mrbgems/g/dir
$ cd mrbgems/g/dir
$ cp -i ../../../doc/mrbgems/c_and_ruby_extension_example/Makefile .
(拡張の実装が .c だけなら c_extension_example から、.rb だけなら ruby_extension_example からコピる)
(両方あるなら↑の通り)
$ vi dir/Makefile
(先頭行を書き換える)
GEM := dir
$ mkdir src
$ vi src/dir.c
(.c の実装を書く。エントリポイントとして mrb_XXX_gem_init を置くのを忘れない。)
$ mkdir mrblib
$ vi mrblib/dir.rb
(.rb の実装を書く)
$ touch test/dir.rb 
(何も無いとエラーになるため空ファイルを作っておく)
$ make clean
(GEMS.active を変更した後は clean が必要)
$ make
$ make test
```

古い拡張の削除:
```
$ vi include/mrbconf.h
(DISABLE_DIR の類を削除する)
$ vi src/init_ext.c
(mrb_init_dir の類を削除する)
$ rm -r src/ext/dir
$ rm mrblib/ext/dir.rb
```