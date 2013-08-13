mruby プログラムの制御フローはたくさんのスタックで実現されている。
このページではそれらのスタックについてまとめる。

mruby には、いわゆる「スタック」のように実行フローを制御する構造は 5つある。

1. Stack
2. Callinfo
3. Rescue
4. Ensure
5. C スタック

以降、これらを順に見てゆく。

## Stack : 変数を格納する領域としてのスタック

mruby のソースコードにおいて単に "stack" と言う場合は struct mrb_context の ``stack`` メンバが
示す mrb_value の配列のことを示す。
この配列はメソッドの引数やローカル変数、プログラム上には表れないがコンパイラが生成する一時変数の置き場所として使われる。
mruby VM はこの "stack" 上の領域をそのままレジスタ(R0,R1,...)としてアクセスする。

``stack`` は現在の VM の R0 の位置を表す(?)。
``stbase`` がスタック領域のベース。上方伸張で ``stend`` が上限(``*stend`` はスタックの外のひとつ上のアドレスを示す)。

mrb->stack は irep ブロック単位で確保される。
Ruby メソッド実行中は mrb->stack[0] = R0, mrb->stack[1] = R1 である。 
ブロックごとに、irep->nregs + 2 が確保される。
ここで ci->argc < irep->nregs となる場合があることに注意。
argc より多く余分に確保されたスタック領域は、ローカル変数として使われる。

|offset|value 
|:----:|------
|argc+1| メソッドがブロック付きで呼ばれた場合はそのブロック。そうでなければ nil。
| argc | 最後の引数 = argv[argc-1]
| ...  | ...
|  2   | 2つ目の引数 = argv[1]
|  1   | 1つ目の引数 = argv[0]
|  0   | メソッドのレシーバオブジェクト = self

スタックはふつうは mrb->stbase からの配列だが、別途 mrb_malloc で確保される領域がスタックとして使われることもあることに注意。
つまり mruby の「スタック」は一本ではない。

## Callinfo : メソッドからのリターンを実現するためのコールスタック
```C
 typedef struct {
   mrb_sym mid;
   struct RProc *proc;
   int stackidx;
   int nregs;
   int argc;
   mrb_code *pc;
   int acc;
   struct RClass *target_class;
   int ridx;
   int eidx;
   struct REnv *env;
 } mrb_callinfo;
```

- メンバ
  - mid : メソッドのシンボル mrb_sym
  - proc
  - stackidx : 呼び出し元に戻る時に stack を復帰するためのインデックス。呼び出し元における mrb->stack - mrb->stbase。
    値は常に 0 以上。
  - nregs : 最小2。callee の irep の nregs + 2. callee が cfunc の場合は argc + 2. cfunc はローカル変数領域を必要としないから。
  - argc : 呼び出されたメソッドの引数の数。ただしC言語で実装されたメソッドの場合は -1 になる。
  - acc : 呼び出し元のスタックにおいて、保存されたレジスタの数。acc+1 番目のレジスタが呼び出されたメソッドの self
    である (self = R[acc])。それ以降のレジスタについては「Stack」節を参照のこと。
  - ridx: rescue スタックのインデックス。rescue 付きの begin がある度に OP_ONERR で積まれてゆく。OP_POPERR で戻る。
  - env : 環境。初期値は NULL。
- cipush
  - cipush は callinfo のメンバのうち nregs=2, eidx, ridx, env=0 のみ設定する。eidx, ridx はひとつ下(現行)の callinfo と同じ値になる。
- cipop
  - 基本的に ciidx を戻すだけ。ただし ci->env がある場合は...

## REnv : 環境
include/mruby/proc.h の struc REnv 。
```C
 struct REnv {
   MRB_OBJECT_HEADER;
   mrb_value *stack;
   mrb_sym mid;
   int cioff;
 };
```
- メンバ
  - stack は...
  - mid
  - cioff : 負の値の場合は Callinfo から独立した環境であることを意味する。その場合、stack は stbase 内には無く、別途 mrb_malloc() で確保された領域である。
  - c (in MRB_OBJECT_HEADER) : 親環境へのポインタ。(struct REnv *)env->c 。
- uvenv(mrb, up) は OP_GETUPVAR 等で使われる。up+1 個上の環境を得る
  - mrb->ci->proc->env をたどる。&color(red){mrb->ci->envではない};ことに注意。
- 現在の ci が ci->env を持つ時に cipop されると、その環境が切り離されるように見える。それ以外に cioff が -1 になるケースは無いようだ。

## Rescue
rescue ブロックは begin ブロックと同一の irep 内にコンパイルされる。

## Ensure
ensure ブロックは別 irep としてコンパイルされる。
したがって ensure 内から同一 begin ブロック内のローカル変数を参照する場合は OP_GETUPVAR/OP_SETUPVAR を使う必要がある。

## C スタック : 実 CPU のスタック
mruby では C言語ルーチンから例外を発して脱出することができる。
これは setjmp(3) と longjmp(3) のペアによって実現されている。


## メモ
mruby コマンドのバックトレースは、Ruby プログラム内でキャッチされない例外が発生した時に表示される。
mruby.c に戻ってきたところで mrb->exc からたどって表示している。

メソッドが call される時は... callinfo ci を作って cipush する。
cipush() は mrb->ci に積む。mruby に戻ってきた時は cibase=ci
なのは妥当だろう。ciend はどこまで伸びている?