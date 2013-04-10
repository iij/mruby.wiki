iij ブランチを直す。

# 目的
master からのマージがだいたい成功していた過去の状態に戻す。

# 工程
0. 作業ブランチを切る。
0. 差分を下記に記録しつつ、分担できるよう、とりあえず commit する。
0. conflict を潰す。デグレードはメモりつつ許容する。
0. その他マージされた内容を確認する。
0. master からマージできることを確認する (master に差分が出た後で)。
0. 機能的にアッパーコンパチなところまで持ってゆく。

# 差分
```
kadath% git merge master                                       ~/src/iij-repair
Auto-merging .gitignore
CONFLICT (content): Merge conflict in .gitignore
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Auto-merging Rakefile
CONFLICT (content): Merge conflict in Rakefile
Auto-merging build_config.rb
CONFLICT (content): Merge conflict in build_config.rb
Auto-merging include/mrbconf.h
CONFLICT (content): Merge conflict in include/mrbconf.h
Auto-merging include/mruby.h
CONFLICT (content): Merge conflict in include/mruby.h
Auto-merging include/mruby/class.h
CONFLICT (content): Merge conflict in include/mruby/class.h
Auto-merging include/mruby/compile.h
CONFLICT (content): Merge conflict in include/mruby/compile.h
Auto-merging include/mruby/dump.h
CONFLICT (content): Merge conflict in include/mruby/dump.h
Auto-merging include/mruby/string.h
CONFLICT (content): Merge conflict in include/mruby/string.h
Removing include/mruby/struct.h
Auto-merging mrbgems/mruby-math/src/math.c
Removing include/mruby/struct.h                                         [55/194]
Auto-merging mrbgems/mruby-math/src/math.c
Auto-merging mrbgems/mruby-sprintf/src/sprintf.c
Auto-merging mrbgems/mruby-struct/src/struct.c
Auto-merging mrbgems/mruby-time/src/time.c
Auto-merging mrblib/array.rb
Auto-merging mrblib/error.rb
Auto-merging mrblib/hash.rb
Auto-merging mrblib/init_mrblib.c
CONFLICT (content): Merge conflict in mrblib/init_mrblib.c
Auto-merging mrblib/numeric.rb
Auto-merging mrblib/string.rb
CONFLICT (content): Merge conflict in mrblib/string.rb
Auto-merging src/codegen.c
CONFLICT (content): Merge conflict in src/codegen.c
Auto-merging src/dump.c
CONFLICT (content): Merge conflict in src/dump.c
CONFLICT (delete/modify): src/encoding.h deleted in master and modified in HEAD.
 Version HEAD of src/encoding.h left in tree.
Auto-merging src/error.c
Auto-merging src/error.h
CONFLICT (content): Merge conflict in src/error.h
Auto-merging src/gc.c
CONFLICT (content): Merge conflict in src/gc.c
Auto-merging src/hash.c
Auto-merging src/init.c
Auto-merging src/load.c
CONFLICT (content): Merge conflict in src/load.c
Removing src/name2ctype.h
CONFLICT (content): Merge conflict in src/load.c                        [28/194]
Removing src/name2ctype.h
Auto-merging src/node.h
CONFLICT (content): Merge conflict in src/node.h
Auto-merging src/numeric.c
Auto-merging src/object.c
CONFLICT (content): Merge conflict in src/object.c
Removing src/oniguruma.h
Auto-merging src/parse.y
CONFLICT (content): Merge conflict in src/parse.y
CONFLICT (delete/modify): src/re.c deleted in master and modified in HEAD. Versi
on HEAD of src/re.c left in tree.
Auto-merging src/re.h
CONFLICT (content): Merge conflict in src/re.h
CONFLICT (delete/modify): src/regcomp.c deleted in master and modified in HEAD. 
Version HEAD of src/regcomp.c left in tree.
CONFLICT (delete/modify): src/regenc.c deleted in master and modified in HEAD. V
ersion HEAD of src/regenc.c left in tree.
Removing src/regenc.h
Removing src/regerror.c
Removing src/regex.h
CONFLICT (delete/modify): src/regexec.c deleted in master and modified in HEAD. 
Version HEAD of src/regexec.c left in tree.
CONFLICT (delete/modify): src/regint.h deleted in master and modified in HEAD. V
ersion HEAD of src/regint.h left in tree.
CONFLICT (delete/modify): src/regparse.c deleted in master and modified in HEAD.
 Version HEAD of src/regparse.c left in tree.
Removing src/regparse.h
Removing src/st.c
Removing src/regparse.h                                                  [1/194]
Removing src/st.c
Removing src/st.h
Auto-merging src/state.c
Auto-merging src/string.c
CONFLICT (content): Merge conflict in src/string.c
Auto-merging src/variable.c
CONFLICT (content): Merge conflict in src/variable.c
Auto-merging tasks/mruby_build.rake
Auto-merging tasks/mruby_build_commands.rake
Auto-merging tasks/toolchains/gcc.rake
CONFLICT (content): Merge conflict in tasks/toolchains/gcc.rake
Auto-merging test/assert.rb
CONFLICT (content): Merge conflict in test/assert.rb
Auto-merging test/driver.c
Auto-merging test/mrbtest.rake
CONFLICT (content): Merge conflict in test/mrbtest.rake
Auto-merging test/t/array.rb
Auto-merging test/t/exception.rb
CONFLICT (content): Merge conflict in test/t/exception.rb
Removing test/t/math.rb
Auto-merging test/t/string.rb
CONFLICT (content): Merge conflict in test/t/string.rb
Auto-merging tools/mirb/mirb.c
Auto-merging tools/mrbc/mrbc.c
CONFLICT (content): Merge conflict in tools/mrbc/mrbc.c
Auto-merging tools/mruby/mruby.c
CONFLICT (content): Merge conflict in tools/mruby/mruby.c
Automatic merge failed; fix conflicts and then commit the result.
```
