**汎例: i=(整数値), I=irep, s=シンボル, Ra/Rb = R1,R2,...**
- s は現在の irep のシンボルリストのインデックス値である整数である。

OP  | Arguments | Description
--- | --------- | -----------
OP_EPOP | i | ensure スタックから i 個のクロージャを POP し、実行する。
OP_EPUSH | I | I を呼ぶクロージャ``RProc``を生成し、ensure スタックに積む。
OP_GETUPVAR | Ra Rb i | i+1 個上の Callinfo の Rb の値を Ra にロードする。
OP_LOADSELF | Ra | self を Ra にロードする。
OP_METHOD | Ra b | クラス Ra に、手続き R(a+1) を、メソッド名 syms(b) として定義する。
OP_MOVE | Ra Rb | Rb の値を Ra にコピーする。Ra ← Rb 方向のロード。
OP_ONERR | pc | rescue スタックに pc を積む。
OP_RESCUE | Rn | 現在の例外``mrb->exc``を Rn にロードし、例外をクリアする。
OP_SEND | Ra s i | オブジェクト Ra の、シンボル s で表されるメソッドを呼ぶ。引数は Ra 以降の i 個のレジスタである (Ra 自身を含まない)。
OP_SETUPVAR | Ra Rb i | Ra の値を i+1 個上の Callinfo の Rb にストアする。
OP_STRING | Ra i | 現在の irep の pool の i 番目の文字列を `mrb_str_dup` した String オブジェクトを Ra にロードする。
OP_TCLASS | Ra | 現在の `target_class` (うまい定義がわからないが、その場のスコープにおいて def した時のターゲット) を Ra にストアする。
