## Definition

```c
typedef enum {
    GB_RUMBLE_DISABLED,
    GB_RUMBLE_CARTRIDGE_ONLY,
    GB_RUMBLE_ALL_GAMES
} GB_rumble_mode_t;
```

<tt>void GB_set_rumble_mode([[GB_gameboy_t]] *gb, [[GB_rumble_mode_t]] mode);</tt>

In `rumble.h`

## Description

TBD

## Thread Safety

`GB_set_rumble_mode` is thread-safe and can be called from any thread and context.
