## Definition

<tt>#define GB_inline_const(type, ...) (*({static const typeof(type) _= __VA_ARGS__; &_;}))</tt>

In `defs.h`

## Description

TBD