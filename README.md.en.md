(README in English)

# A mruby fork implements unix-dependent features

## Features (another version)

  * Improvements added to language core
    * Array : ``#uniq`` ``#flatten`` etc.
    * Kernel : ``.require`` ``.system`` ``.rand``
      * see https://github.com/iij/mruby/wiki/require (Japanese) for the details of ``require`` and ``load``
      * ``.rand``/``.srand`` is a simple implementation based on rand(3) in stdlib.
    * Regexp : regular expression literals, ``#sub`` ``#match`` ``$1``...``$9`` etc.
    * String : ``#sub`` ``#scan`` ``#strip`` etc.

  * Extension Modules
   * digest : secure hash ``Digest::MD5`` ``Digest::SHA1`` ``Digest::SHA256`` ``Digest::HMAC`` and more.
   * dir : directory manipulation ``Dir``
   * env : environmental variable ``ENV``
   * errno : error number for library or system call ``Errno`` ``SystemCallError`` ``Errno::Exxx``
   * io : handling I/O and files ``File`` ``IO``
   * ipaddr : utility about IP address ``IPAddr``
   * pack : ``Array#pack`` ``String#unpack``
   * process : Unix process ``Process``
   * socket : socket API ``TCPSocket`` ``UDPSocket`` and more.
   * syslog : interface to syslog(3) family ``Syslog``

Library reference is here: http://iij.github.com/mruby/lib/
(classes/methods with highlight are implemented).


## Features

 * Added Classes/Modules
   * Digest::MD5/RIPEMD160/SHA1/SHA256/SHA384/SHA512
   * Digest::HMAC: #reset 以外
   * Dir: ::[] ::chdir ::chroot ::glob ::home #path #to\_path #inspect 以外
   * ENV: ::[] ::[]= ::clear ::delete ::inspect ::keys ::size ::store
          ::to\_a ::to\_hash ::to\_s ::values
   * Errno::EXXX
   * File: ::open ::umask ::unlink ::delete ::rename ::exist? ::exists?
           ::dirname ::basename ::size #path
   * IO: ::open ::sysopen ::popen ::select
         #close #closed? #each #each_byte #each_line #read #sync #sync=
         #write #to_io
   * IPAddr: ::new #<=> #family #hton #inspect #ipv4? #ipv6? #mask #to\_s #| #~
   * Process: ::kill ::pid ::ppid
   * Regexp: ::compile ::last\_match #match
   * TCPSocket: ::new ::open
   * UNIXSocket: #addr ::new ::open #peeraddr
   * Syslog: ::open ::close ::log ::opened? ::ident ::options ::facility
   * SystemCallError

 * Extended Classes/Modules
   * Array: #- #& #| #pack #uniq #uniq! #flatten #flatten!
   * Kernel: #exit #load #require #sleep #system #rand #srand
     * load, require については https://github.com/iij/mruby/wiki/require も参照してください
     * rand/srand call rand(3)/srand(3) internally
   * String: #lstrip #rstrip #strip #unpack #gsub #gsub! #sub #sub! #scan
     * Array#pack, String#unpack で利用できるテンプレート文字列は "m"(base64) 、"H"(16進文字列/上位ニブルが先)と"C"(8bit 符号なし整数) のみです。

 * その他の拡張
   * 正規表現リテラル
   * C + Ruby の両方の言語で実装可能な拡張モジュール

http://iij.github.com/mruby/lib/ からリファレンス形式でも参照できます。
ハイライトされているクラス/メソッドが iij/mruby で利用可能なものです。


## Branch Policy

 * master : tracking upstream (mruby/mruby), synchronized every morning.
 * iij : our main development branch, based on master and includes a lot of improvements we made.
 * pr-hogehoge : branches solely to make pull-requests, based on master (not iij).  we make a pr-hogehoge branch for each pull-request we send.

## Tests for unix-dependent features


UNIX 環境に依存する機能のテストコードは test/posix ディレクトリにあり、
以下のコマンドで実行できます。

```
$ cd test/posix   # go to test/posix directory
$ sh all.sh       # run all tests in test/posix
```

 * 各種OSでのテスト結果を http://iij.github.com/mruby/report/ で公開しています
 * test reports are available: http://iij.github.com/mruby/report/
   * current targets: CentOS6/i386, CentOS6/x86_64, MacOS10.?/ppc, MacOS10.?/x86_64, NetBSD5/i386, NetBSD5/amd64, OpenBSD5.1/i386, OpenBSD5.1/amd64, Ubuntu/i386, Ubuntu/x86_64

## Sample Applications

There are some of sample applications in ``app`` directory. Each of app uses enhancements in our repository.

## License

This software is licensed under the same license terms of the original mruby.

## Acknowledgement
 * We use a part of code in following repository as Regexp literals.
    * https://github.com/junjis0203/mruby