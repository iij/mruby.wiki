C で拡張を実装する際の注意事項

# "arena overflow error"

C関数から多数の mruby オブジェクトを生成した場合にこのエラーが発生することがある。
対処としては、オブジェクトをたくさん生成する前後を mrb_gc_arena_save() と mrb_gc_arena_restore() でくくれば良い。
```
int ai = mrb_gc_arena_save(mrb);
...たくさんのオブジェクトを生成するコード...
mrb_gc_arena_restore(mrb, ai);
```

# mrb_yield を使う時の注意点

C関数の中から mrb_yield を呼び、その中でオブジェクトが生成される場合も "arena overflow error" と同様の対処が必要となるようだ。こちらは "arena overflow error" よりわかりにくいため注意すること。
