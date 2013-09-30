- mrb_check_convert_type : ``mrb_value mrb_check_convert_type(mrb_state *mrb, mrb_value val, enum mrb_vtype type, const char *tname, const char *method);``
  - mrb_convert_type とほぼ同じだが例外を上げる代わりに nil を返す。
- mrb_class_get : ``struct RClass *mrb_class_get(mrb_state *mrb, const char *name)``
  - ``name`` という名前のクラスの struct RClass * を得る。
- mrb_convert_type : ``mrb_value mrb_convert_type(mrb_state *mrb, mrb_value val, enum mrb_vtype type, const char *tname, const char *method);``
  - 値 val を type で表される型に変換する。変換できない場合は TypeError 例外を上げる。
    tname は変換先の型(type)のC文字列表現で例外メッセージの作成に使われる。
    method は変換に使うメソッド名を指定する(つまり適切なメソッドを選んでよろしく変換してくれるわけではない)。
- mrb_intern_cstr : ``mrb_sym mrb_intern_cstr(mrb_state *mrb, const char *str)``
  - 文字列 str に対応するシンボルを得る。
- mrb_method_search : ``struct RProc *mrb_method_search(mrb_state *mrb, struct RClass *c, mrb_sym mid)``
  - シンボル mid で表される、クラス c のメソッドを得る。見つからなければ NameError 例外を上げる。
- mrb_method_search_vm : ``struct RProc *mrb_method_search(mrb_state *mrb, struct RClass **cp, mrb_sym mid)``
  - シンボル mid で表される、クラス *cp のメソッドを得る。見つかった場合、そのメソッドを実装しているクラスを *cp に入れて返す。
    メソッドが元の *cp の親クラスなどの別のクラスで定義されている場合に *cp の値が書き変わる。
- mrb_str_new : ``mrb_value mrb_str_new(mrb_state *mrb, const char *p, size_t len);``
  - ポインタ p と長さ len で表される C 言語文字列から Ruby の String を作る。
- mrb_str_new_cstr : ``mrb_value mrb_str_new_cstr(mrb_state *mrb, const char *p);``
  - C言語文字列から Ruby 文字列を作る。内部的に strlen() を呼ぶため、長さがわかっている場合は mrb_str_new の方が効率が良い。
    NULL を渡すと空の String が作られる。
- mrb_str_new_static : ``mrb_value mrb_str_new_static(mrb_state *mrb, const char *p, size_t len);``
  - mrb_str_new とほぼ同じだが、mrb_str_new と異なり p で示されるC言語文字列のコピーをつくらず、直接参照する。
    特殊な String となるため基本的に使わない方が無難。Symbol の実装で利用されている。