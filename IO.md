## 実装メモ

 - iij/mrubyの実装は MRB_TT_FILE で作っているが、 MRB_TT_DATA に置き換える
 - MRB_TT_DATA に置き換えて、 IO#newしたオブジェクトがGCに回収されて動くところまでは試作した https://github.com/iij/mruby-io
 - IO, File のメソッドのうち、rubyで記述できるものはできるだけrubyで記述する
 - 既存のIO, Fileのコードはなるべく持って行かない :p
 - 細々とした(似た名前の) Cのユーティリティ関数は減らしたい
 - libc依存 (FILE構造体を持つ) の解消までは目指さない (MRB_TT_DATA で、 FILE構造体を持ち続ける)
 - テスト書く

## 実装の手順

 - MRB_TT_DATAに変えて、IO#newしたオブジェクトがGCに回収されて動くところまで作る
 - テスト書く
 - IOのメソッドを１個ずつ移植する。Rubyで書ける部分はRubyで書く。テストも書く。
 - テストは正常系と異常系のテストをセットにして書く。
 - mrbtestで書きにくいテストは、crubyのminitestなり使ってテストする
 - 本家mrubyでIO, Fileが使えるところがゴール

## 必要なメソッド
 - `*` が付いているメソッドから実装していく

### cで書くもの
```
* IO#new
* IO#close
* IO#closed?
  IO.__popen__  : IO.popen のブロック非対応版
  IO.select :あとまわし？
* IO#read
* IO#write
* IO#sync
* IO#sync=
  IO#flush
  File.umask
* File.unlink, delete
  File.rename
* File.exist?, exists?
* File.dirname  : rubyで書ける?
  File.basename : rubyで書ける?
  File.realpath
  File.size
  File._getwd   : File.expand_path用のutil
  File._gethome : File.expand_path用のutil
  File#flock
```

### rubyで書く
```
* IO.open
  IO.popen
* IO#gets
* IO#puts
* IO#print
* IO#each, #each_line
  IO#readline
  IO#readlines
* File.open
  File.expand_path
  File#path
```