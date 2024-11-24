## Definition

```c
typedef enum {
    GB_HIGHPASS_OFF,
    GB_HIGHPASS_ACCURATE,
    GB_HIGHPASS_REMOVE_DC_OFFSET,
    GB_HIGHPASS_MAX
} GB_highpass_mode_t;
```

<tt>void GB_set_highpass_filter_mode([[GB_gameboy_t]] *gb, [[GB_highpass_mode_t]] mode);</tt>

In `apu.h`

## Description

TBD

## Thread Safety

`GB_set_highpass_filter_mode` is thread-safe and can be called from any thread and context.
