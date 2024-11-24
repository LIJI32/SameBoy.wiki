## Definition

```c
typedef void (*GB_lcd_status_callback_t)(GB_gameboy_t *gb, bool on);
```

<tt>void GB_set_lcd_status_callback([[GB_gameboy_t]] *gb, [[GB_lcd_status_callback_t]] callback);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_lcd_status_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
