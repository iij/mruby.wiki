## 実装の方針

 * IOのバッファリング等を FILE* に任せる (iij/mrubyのIO実装)
 * バッファリングをCでスクラッチ実装する
 * バッファリング無しのIO(sysread,syswrite)をRubyメソッドで提供する。バッファリングはmrubyで実装する(かもしれない)

### そもそも

 * mrubyの用途として、IOバッファリングってどんなものが求められてる？
 * IOの上に乗っかるSocketはバッファリング欲しがるかも
 * 小さなデバイスの場合には、そもそもFILE*使えないかもしれない
 * 大きなリソースがある場合には、バッファリング云々よりも、全部読んじゃう/行単位で読み進める、でも良いのか。

## 調べること / 決めたこと

 * fptr->f2 の使われ方 (後で泣かないように!)
   * pipeでread/writeが使えるときに、write用に利用している
   * select の writers
 * バッファリングはmrubyで実装する。IO.syswrite, sysread C言語で実装して提供する。
 * IO.new と IO.popen の挙動から確認していく
 * 書く側は、IO#write がバッファされるOutputのプリミティブなメソッド。
   * write buffer を用意するならば、IO#writeで考慮すれば良い
   * だけど、たぶん write buffer は要らない (?)
 * 読む側は、バッファされるプリミティブなメソッドが示されていない
   * IO#gets, IO#getc, IO#readlines, ... etc は、バッファリングしつつ IO#sysread を呼べばOK
   * IO#read も IO#sysread を呼べばOK
   * IO#read(size) は、 sizeに達するまで待つ
   * バッファリングしつつIO#sysreadを呼ぶ、ユーティリティメソッドを用意する。
     * IO#read(size) との違いは、 sizeが maxlength である点
     * (maxlengthに達していなくても、読めるだけ読んだら、ブロックせずに返す)

### IO#_read(maxlength)
 * 指定されたmaxlengthを上限に、IO#sysreadを使ってデータを読み込む
   * IO#read(size) と違って、 size に達していなくても、読み込むデータが無くなれば、そこまでのデータを返す
 * EOFに達した時は EOFError を返す (IO#sysreadと同じ)
 * maxlengthは、バッファサイズ(BUF_SIZE)以下でなければならない (maxlength <= BUF_SIZE)

