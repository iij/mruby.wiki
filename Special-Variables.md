MRI's Special Variables:

|scope|access||
|:---:|:----:|---|
|global|read/write| $" $, $/ $: $DEBUG $-i $VERBOSE $-v $-w $. $0 $> $\ $stderr $stdin |
|global|read-only | $$ $* $-W $-a $-l $-p $< $FILENAME |
|thread|read/write| $@ $SAFE |
|thread|read-only | $? |
|local/thread|read/write | $_ |
|local/thread|read-only  | $! $& $' $+ $1 $` $~ |
($KCODE and $= are deprecated)

- Grouping by Module

|module|variables|
|------|---------|
|(Core)| $! $, $DEBUG $VERBOSE $@ $SAFE $\ |
|IO | $/ $. $> $_ $stderr $stdin |
|Regexp| $& $' $+ $; $1 $` $~ |
|Process| $$ $0 $? |
|String | $; |
|require| $" $: |
|bin/mruby| $* $-a $-i $-l $-p $-v $-w $0 $< $FILENAME |
(Note: $; is in both String and Regexp.  $0 is in both Process and bin/mruby)

- aliases:
  - $" = $LOADED_FEATURES
  - $/ = $-O
  - $; = $-F
  - $: = $LOAD_PATH = $-I
  - $DEBUG = $-d
  - $0 = $PROGRAM_NAME
  - $> = $stdout

## Global Variables

- stored in `(struct iv_tbl *)mrb->globals`
