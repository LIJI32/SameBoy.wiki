## Definition

```c
typedef void (*GB_vblank_callback_t)(GB_gameboy_t *gb, GB_vblank_type_t type);
```

```c
typedef enum {
    GB_VBLANK_TYPE_NORMAL_FRAME,
    GB_VBLANK_TYPE_LCD_OFF,
    GB_VBLANK_TYPE_ARTIFICIAL,
    GB_VBLANK_TYPE_REPEAT,
} GB_vblank_type_t;
```

<tt>void GB_set_vblank_callback([[GB_gameboy_t]] *gb, [[GB_vblank_callback_t]] callback);</tt>

In `display.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_vblank_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
