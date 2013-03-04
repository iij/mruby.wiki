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
| #inspect         | o               | テストを足すと abort |
| #match           | o               | t |
| #named_captures  | x               | |
| #names           | x               | |
| #options         | o               | t? |
| #source          | o               | |
| #to_s            | o               | |
| #~               | x               | |

### MatchData
| Method           | iij/mruby       | Memo |
| ---------------- | --------------- | ---- |
| #[]              | o               | |
| #begin           | o               | |
| #captures        | o               | |
| #end             | o               | |
| #length #size    | o               | |
| #names           | x               | .regexp.names で実装できる |
| #offset          | o               | |
| #post_match      | o               | |
| #pre_match       | o               | |
| #regexp          | x               | easy |
| #string          | o               | |
| #to_a            | o               | |
| #to_s            | o               | |
| #values_at       | x               | #[] から容易に実装できる |


## 注意点
