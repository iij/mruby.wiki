# Regexp

## やること
1. [正規表現エンジンを比較する](/Regexp Engines/)。バイナリサイズ、実行時サイズ、オブジェクトの生成に伴うメモリ消費の増加、速度。
2. mruby Regexp 実装と CRuby / ISO Ruby との仕様の違いを調べる。メソッド数レベルの違いと、挙動の違い。
3. テストファーストで実装する。



## 仕様調査
### vs ISO Ruby


### vs CRuby
http://doc.ruby-lang.org/ja/2.0.0/class/Regexp.html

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

## 正規表現エンジンの比較
```txt
                 onigmo   posix oniguruma  pcre
binary size:       213K    122K      200K  163K
runtime size:       360     284       356   292

binary size は ls -l
runtime size は ./regexp lynx /etc/lynx.cfg & した時の ps l の RSS
```

### oniguruma
* http://www.geocities.jp/kosako3/oniguruma/

### onigmo
* oniguruma の後継(fork)
* https://github.com/k-takata/Onigmo
* https://bugs.ruby-lang.org/issues/5820
 
### pcre
* Perl5 互換の正規表現をC言語で実装したライブラリ
  * 機能は一部足りない?
* http://www.pcre.org/
* http://perldoc.perl.org/perlre.html


### glib/gregexp
(pcre のラッパーなので除外)
### Google re2
(C++ なので除外)
### Henry Spencer's
(これの改良版が 4.4BSD に入ったそうなのでたぶん libc regexp のサブセット)
### regen
(C++ なので除外)
https://github.com/sinya8282/Regen
### t-rex
(小さすぎ機能が足りない)
### tre
(機能が足りないため除外)
https://github.com/laurikari/tre/
