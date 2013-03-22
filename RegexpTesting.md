
## テスト
### オブジェクトを単体で作るケース
``` sh
#!/bin/sh

BEFORE_MRUBY="${HOME}/work/mruby-iij/bin/mruby"
AFTER_MRUBY="${HOME}/work/iij-mruby/bin/mruby"
TIME_CMD="/usr/bin/time -f %Mkb"
COUNT_LIST="3000 5000 10000 15000 20000 50000 100000 1000000"

for count in $COUNT_LIST
do
  # generate
  cat << EOS >> $count.rb
test = /abc/
$count.times{
  test =~ "abc"
}
EOS

  # run
  echo -n "$count (before)\t:"; ${TIME_CMD} ${BEFORE_MRUBY} $count.rb
  echo -n "$count (after)\t:"; ${TIME_CMD} ${AFTER_MRUBY} $count.rb

  # cleanup
  rm $count.rb
  echo "-----------------------------------"
done
```

### 大量のオブジェクトを生成して GC で回収させるケース
### それなりのサイズのテキストを用意して、1/2 くらいマッチするケース

## ベンチマーク
### コマンド
/usr/bin/time -f "%M kb" ../mruby-iij/bin/mruby bench_regex.rb

### ソースコード
```ruby
test = 0
t1 = Time.now
100.times {
  10000.times {
    test += 1
    re = Regexp.new(test.to_s)
    e = re.match(test.to_s)
  }
  GC.start
}
puts "Regexp #{Time.now - t1} sec"
```

### 結果
| repo | time | memory |
| ---- | ---- | ---- |
| iij/mruby | Regexp 45.655449 sec | 3164 kb |
| mruby-support-regexp | 10.551873 sec |1760 kb|
| ruby1.9.3 |  |