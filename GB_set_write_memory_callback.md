## Definition

```c
typedef bool (*GB_write_memory_callback_t)(GB_gameboy_t *gb, uint16_t addr, uint8_t data);
```

<tt>void GB_set_write_memory_callback([[GB_gameboy_t]] *gb, [[GB_write_memory_callback_t]] callback);</tt>

In `memory.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_write_memory_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
