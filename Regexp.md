# Regexp

## TODO
* Regexp#match の pos のサポート
* named capture
* String メソッドの実装
* $~ の類のローカル変数化


## やること
1. [[Regexp Engines]]: 正規表現エンジンを比較する。バイナリサイズ、実行時サイズ、オブジェクトの生成に伴うメモリ消費の増加、速度。
2. [[Regexp Specification]]: mruby Regexp 実装と CRuby / ISO Ruby との仕様の違いを調べる。メソッド数レベルの違いと、挙動の違い。
3. テストファーストで実装する。

## 実装

### Regexp クラス
Regexp:
```txt
 #new(string, option, code) -> Regexp : 保存しておく。
 .last_match : $~
 .last_match(n) : $&
 .try_convert : (いらない)
 .union : (いらない)
 #== : かんたんで後回し
 #hash : ...? てきとうにでっちあげれば良い?
 #inspect : なんとでもなるだろう
 #named_captures : REエンジンによっては書けるか? Posixでは無理。
 #names : Posix では無理
 #to_s : うーん...? 変化しないことの保証は厳しそう
 
 $& : Regexp.last_match[0] 実は「ローカルスコープ」。それ以外は難しくない。
 $'' : Regexp.last_match.post_match
 $+ : Regexp.last_match の最後のもの。
 $` : Regexp.last_match.pre_match
 $~ : Regexp.last_match
```

### MatchData

### リテラル
parse.y は "Regexp.compile(restr, optstr)" 相当のバイトコードにコンパイルする。optstr は常に付く。


## 実現すべき機能
* 正規表現リテラル入り .rb の .mrb へのコンパイル

## 要検討事項
* $1... はいくつまでサポートするか?
* pcre_malloc / pcre_free の置き換え


## mrbgem 化
* mruby 本家へ escape 処理の pull-req(Done)
* regexp のテスト
* mrbgem 化

## テスト
### オブジェクトを単体で作るケース
``` sh
#!/bin/sh

BEFORE_MRUBY="${HOME}/work/mruby-iij/bin/mruby"
AFTER_MRUBY="${HOME}/work/iij-mruby/bin/mruby"
TIME_CMD="/usr/bin/time -f %Mkb"
COUNT_LIST="3000 5000 10000 15000 20000 50000 100000 1000000"

for count in $COUNT_LIST
do
  # generate
  cat << EOS >> $count.rb
test = /abc/
$count.times{
  test =~ "abc"
}
EOS

  # run
  echo -n "$count (before)\t:"; ${TIME_CMD} ${BEFORE_MRUBY} $count.rb
  echo -n "$count (after)\t:"; ${TIME_CMD} ${AFTER_MRUBY} $count.rb

  # cleanup
  rm $count.rb
  echo "-----------------------------------"
done
```

### 大量のオブジェクトを生成して GC で回収させるケース
### それなりのサイズのテキストを用意して、1/2 くらいマッチするケース

## ベンチマーク
### コマンド
/usr/bin/time -f "%M kb" ../mruby-iij/bin/mruby bench_regex.rb

### ソースコード
```ruby
test = 0
t1 = Time.now
100.times {
  10000.times {
    test += 1
    re = Regexp.new(test.to_s)
    e = re.match(test.to_s)
  }
  GC.start
}
puts "Regexp #{Time.now - t1} sec"
```

### 結果
| repo | time | memory |
| ---- | ---- | ---- |
| iij/mruby | Regexp 45.655449 sec | 3164 kb |
| mruby-support-regexp | 10.551873 sec |1760 kb|
| ruby1.9.3 |  |