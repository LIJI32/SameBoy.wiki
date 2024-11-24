## Definition

```c
typedef char *(*GB_input_callback_t)(GB_gameboy_t *gb);
```

<tt>void GB_set_async_input_callback([[GB_gameboy_t]] *gb, [[GB_input_callback_t]] callback);</tt>

<tt>void GB_set_input_callback([[GB_gameboy_t]] *gb, [[GB_input_callback_t]] callback);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_input_callback` and `GB_set_async_input_callback` are thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
