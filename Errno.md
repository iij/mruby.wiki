# Errno モジュールの設計メモ

Errno::EPERM 等、Errno::(名前) クラスが Errno モジュールの主要なクラスである。
Errno::EXXX クラスは SystemCallError クラスのサブクラス。
そしてこの親子関係はたいへんややこしい。

## SystemCallError.initialize

引数の仕様がややこしい。

1. new(errno), new(message), new(message, errno) の 3通りの呼び方がある。
1引数の場合は引数の型(String or Fixnum)によって動作が変わる。
2. errno が指定されており、しかもそれがそのプラットホームで EHOGE で define されている場合、SystemCallError.new は SystemCallError のインスタンスではなく Error::EHOGE のインスタンスを生成する。なお、SystemCallError と Error::EHOGE のインタフェースは違う(!)ことに注意。
3. errno が指定されており、しかしそれがそのプラットホームで EHOGE で define されていない場合、SystemCallError.new は SystemCallError のインスタンスを生成する。
そしてその message は format("Unknown error: %d", errno) から始まる文字列となる。
4. errno と message の両方が指定されている場合、2,3 の動作に加え、
message が返す文字列の末尾に "- #{message}" が付加される。
5. errno が指定されていない場合(= message のみ指定されている場合)、message は "unknown error - #{message}" となる。

SystemCallError#message メソッドが返す文字は初期化のしかたによって変わり、
しかもインスタンスが生成された後は変化しないため、
message メソッドが返すべき文字列も SystemCallError.initialize で作成する。




。errno は数値 - は子クラスを生成しなければならない。initialize の中で他のクラスに化ける実装とした。
しかし errno がそのプラットホームでは未定義の場合は SystemCallError のインスタンスになる。
2. 

Errno::EXXX の仕様もややこしい。

1. 「そのプラットホームで定義されている EXXX に対応する」クラスだけが生成される。そしてそのプラットホームでどの EXXX が定義されているかは、コンパイル時にしかわからない。
2. しかも「errno の値が同じだが EXXX のシンボルが違うクラス」にも対応しなければならない。

...つづく