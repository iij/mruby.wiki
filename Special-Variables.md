MRI's Special Variables:

|scope|access||
|:---:|:----:|---|
|global|read/write| $" $, $/ $; $: $0 $> $@ $SAFE $\ |
|global|read-only | $$ $* $< $FILENAME |
|thread|read/write| (none) |
|thread|read-only | $! $? |
|local |read/write| $+ $_ |
|local |read-only | $& $' $` $~ $1 $2 $3... |