(汎例: I = irep, Rn = R1, 2, ...)

OP  | Arguments | Description
--- | --------- | -----------
OP_EPUSH | I | I を呼ぶクロージャ``RProc``を生成し、ensure スタックに積む。
OP_LOADSELF | Rn | self を Rn にロードする。
OP_RESCUE | Rn | 現在の例外``mrb->exc``を Rn にロードし、例外をクリアする。
