## Definition

```c
typedef enum {
    GB_BORDER_SGB,
    GB_BORDER_NEVER,
    GB_BORDER_ALWAYS,
} GB_border_mode_t;
```

<tt>void GB_set_border_mode([[GB_gameboy_t]] *gb, [[GB_border_mode_t]] border_mode);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_set_border_mode` is thread-safe and can be called from any thread and context.
