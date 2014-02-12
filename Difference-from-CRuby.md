## Features missing

 - Operators
   - `defined?`
     - Workaround: can be replaced with `const_defined?` etc.
     - https://github.com/mruby/mruby/issues/1696

## Different behavior

 - Integer#/ always returns a Float value
   - CRuby returns an Integer value (with rounding)
   - Wordaround: appy Float#round or other rounding methods
   - https://github.com/mruby/mruby/issues/1431
