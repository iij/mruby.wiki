Socket クラスを作っていて思った IO クラスの直したいところ

## 先に直しておきたいもの
* File::Constants で値をベタ書きしているのを直す
  * http://doc.ruby-lang.org/ja/2.0.0/class/File=3a=3aConstants.html
  * LOCK_* は直した
  * open の引数の RDONLY 等は... LOCK_ 同様 C から作る。
* mrb_io_wrap は短い上に一カ所でしか使われていないので消したい
  * → [ec40825](https://github.com/iij/mruby/commit/ec40825345b1db071ccb8b2498bb724fa2c99f24) で消した
* io_open も同様
* mrb_io_init も同じく
* fptr, DATA_hoge の初期化が何箇所かに見えるのをまとめる
  * mrb_io_init
  * mrb_io_bless
  * mrb_io_s_for_fd
* mrb_io_free から呼ばれる fptr_finalize で例外を上げて良いのかの確認。
GC から呼ばれているタイミングでそんな複雑な処理をしてはいけないのではないか?
  * たぶん良い。ダメなケースがあったら、たぶんそちらを直すべき。
  * ファイルの close(2) はあまり失敗しないが、socket の close(2) は失敗しやすい。
  * fd2 がそもそも close(2) されてないじゃん!
    * → [ec40825](https://github.com/iij/mruby/commit/ec40825345b1db071ccb8b2498bb724fa2c99f24) で直した

## 後で良いもの
* fptr->pid は iv にできないか?
* NOFILE は危険。あれば closefrom() を使うなりしたい。
  * が、configure が必要か...
* file.c は NUL 文字対策の見直しが必要そう。ぱっと見で、mrb_file_size は大丈夫?
* flock が無くなってる
* バグ?
```
% bin/mruby -e 'IO.open("/etc/myname"){|f| p f.read}'
trace:
        [0] -e:1
-e:1: can't convert String into Integer (TypeError)
zsh: segmentation fault (core dumped)  bin/mruby -e 'IO.open("/etc/myname"){|f| p f.read}'
```
  * → [ec40825](https://github.com/iij/mruby/commit/ec40825345b1db071ccb8b2498bb724fa2c99f24) で直した
* include/.../io.h 消せるのでは?
* FMODE_READABLE とかは消す