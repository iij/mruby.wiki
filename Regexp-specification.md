# 正規表現の仕様調査

## vs ISO Ruby

## vs CRuby
http://doc.ruby-lang.org/ja/2.0.0/class/Regexp.html

| Feature          | iij/mruby       | Memo |
| ---------------- | --------------- | ---- |
| オプション i, x, m | o               | |
| オプション o       | x               | |
| Regexp           |                 | |
| .compile .new    | x               | test |
| .escape .quote   | x               | なくても良い  |
| .last_match      | o               | ローカルスコープが難しい |
| .try_convert     | x               | |
| .union           | x               | |



## 注意点
* オプションは i, o, x, m が定義されている。