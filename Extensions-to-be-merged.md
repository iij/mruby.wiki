# Extensions to be merged

* 差分の調べ方(by kouki-o)
```
$ diff ~/(本家のmrblib)/(調べたいクラス).rb ~/(iij/mruby の iij branch の mrblib)/(調べたいクラス).rb
```
例
```
$ diff ~/mruby-mruby/mrblib/string.rb ~/mruby-iij/mrblib/string.rb
```
*pull-req 送る場合は test/t/ 以下のテストも忘れずに*

## Array
* #uniq #uniq! #- #| #& #flatten #flatten! #compact #compact!
  * https://github.com/mruby/mruby/pull/1044

## String
* #% #slice!

## Hash
* #merge!
  * https://github.com/mruby/mruby/pull/1045

## error.rb
* LoadError

## Numeric
* #div

## 他
ext/file.rb ext/io.rb ext/ipaddr.rb ext/socket.rb

## ...