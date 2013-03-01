## 実装のメモ

parse.y は "Regexp.compile(restr, optstr)" 相当のバイトコードにコンパイルする。optstr は常に付く。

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

## 実現すべき機能
* 正規表現リテラル入り .rb の .mrb へのコンパイル

## 要検討事項
* $1... はいくつまでサポートするか?

## ライブラリ
### oniguruma
### onigmo
* oniguruma の後継のようだ。oniguruma を使う理由は無いか?
* http://www.ruby-forum.com/topic/3313606
 
### pcre

### tre
* "lightweight" と言っているので機能が足りなさそうな雰囲気。
* https://github.com/laurikari/tre/

### glib/gregexp
(pcre のラッパーなので除外)
### Google re2
(C++ なので除外)
### Henry Spencer's
(これの改良版が 4.4BSD に入ったそうなのでたぶん libc regexp のサブセット)