## Definition

```c
typedef void (*GB_lcd_line_callback_t)(GB_gameboy_t *gb, uint8_t line);
```

<tt>void GB_set_lcd_line_callback([[GB_gameboy_t]] *gb, [[GB_lcd_line_callback_t]] callback);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_lcd_line_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
