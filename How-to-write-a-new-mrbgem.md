新しい mrbgem の追加のしかた

0. サンプルを mrbgems/g の下にコピーする。拡張の実装が .c だけなら c_extension_example を、.rb だけなら ruby_extension_example を、.c と .rb の両方からなるなら c_and_ruby_extension_example をディレクトリごとコピーする。
0. ディレクトリをリネームする。
0. Makefile の先頭行を書き換える
0. GEMS.active にその拡張の名前を追加する (依存関係が無い限り、ソートしておくこと)

例:

```
$ cp -r doc/mrbgems/c_and_ruby_extension_example mrbgems/g
$ echo dir >> mrbgems/GEMS.active
$ cd mrbgems/g
$ mv -i c_and_ruby_extension_example dir
$ vi dir/Makefile
(先頭行だけ書き換える)
GEM := dir
$ vi dir/src/dir.c
(.c の実装を書く。エントリポイントとして mrb_XXX_gem_init を置くのを忘れない。)
$ vi dir/mrblib/dir.rb
(.rb の実装を書く)
```