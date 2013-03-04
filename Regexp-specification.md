# 正規表現の仕様調査

## vs ISO Ruby

## vs CRuby
http://doc.ruby-lang.org/ja/2.0.0/class/Regexp.html

| Feature          | iij/mruby       | Memo |
| ---------------- | --------------- | ---- |
| オプション i, x, m | o               | |
| オプション o       | x               | |
| **Regexp**           |                 | (t=testあり) |
| .compile .new    | o               | t |
| .escape .quote   | o                | t |
| .last_match      | o               | t, ローカルスコープが難しい |
| .try_convert     | x               | |
| .union           | x               | |
| #== #eql?        | o               | t |
| #===             | o               | t |
| #=~              | o               | t |
| #casefold?       | o               | t |
| #encoding        | x               | 後回し |
| #fixed_encoding? | x               | 後回し |
| #hash            | x               | |
| #inspect         | x               | テストを足すと abort |
| #match           | o               | t |
| #named_captures  | x               | |
| #names           | x               | |
| #options         | o               | t? |
| #source          | o               | |
| #to_s            | o               | |
| #~               | x               | |


## 注意点
* オプションは i, o, x, m が定義されている。