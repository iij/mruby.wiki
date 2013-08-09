**汎例: i = (整数値), I = irep, Rn = R1, 2, ...**

OP  | Arguments | Description
--- | --------- | -----------
OP_EPOP | i | ensure スタックから i 個のクロージャを POP し、実行する。
OP_EPUSH | I | I を呼ぶクロージャ``RProc``を生成し、ensure スタックに積む。
OP_GETUPVAR | Rn Rm i | i+1 個上の Callinfo の Rm の値を Rn にロードする。
OP_LOADSELF | Rn | self を Rn にロードする。
OP_MOVE | Rn Rm | Rm の値を Rn にコピーする。
OP_ONERR | pc | rescue スタックに pc を積む。
OP_RESCUE | Rn | 現在の例外``mrb->exc``を Rn にロードし、例外をクリアする。
OP_SETUPVAR | Rn Rm i | Rn の値を i+1 個上の Callinfo の Rm にストアする。