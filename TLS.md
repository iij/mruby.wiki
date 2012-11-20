## TCPSocket を継承したい
TCPSocket は IO を継承している。read, write を持っている。
read は外部仕様は少しややこしい。
BasicSocket#recv をプリミティブとして使って read を実装するのが良さそうだ。

OpenSSL::SSL::SSLSocket は TCPSocket を継承していない。

TCPSocket < IPSocket < BasicSocket < IO

http://doc.ruby-lang.org/ja/1.9.3/class/OpenSSL=3a=3aSSL=3a=3aSSLSocket.html