## Definition

```c
typedef uint32_t (*GB_rgb_encode_callback_t)(GB_gameboy_t *gb, uint8_t r, uint8_t g, uint8_t b);
```

<tt>void GB_set_rgb_encode_callback([[GB_gameboy_t]] *gb, [[GB_rgb_encode_callback_t]] callback);</tt>

In `display.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_rgb_encode_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
