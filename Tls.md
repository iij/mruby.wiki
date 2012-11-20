## TCPSocket を継承したい
TCPSocket は IO を継承している。read, write を持っている。
read は外部仕様は少しややこしい。
BasicSocket#recv をプリミティブとして使って read を実装するのが良さそうだ。

TCPSocket < IPSocket < BasicSocket < IO
