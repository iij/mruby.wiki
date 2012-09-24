# Errno モジュールの設計メモ

Errno::EPERM 等、Errno::(名前) クラスが Errno モジュールの主要なクラスである。
Errno::EXXX クラスは SystemCallError クラスのサブクラス。
そしてこの親子関係はたいへんややこしい。

SystemCallError.initialize の実装がたいへんやっかい。

1. new(errno) - errno は数値 - は子クラスを生成しなければならない。initialize の中で他のクラスに化ける実装とした。
しかし errno がそのプラットホームでは未定義の場合は SystemCallError のインスタンスになる。
2. 

Errno::EXXX の仕様もややこしい。

1. 「そのプラットホームで定義されている EXXX に対応する」クラスだけが生成される。そしてそのプラットホームでどの EXXX が定義されているかは、コンパイル時にしかわからない。
2. しかも「errno の値が同じだが EXXX のシンボルが違うクラス」にも対応しなければならない。

...つづく
