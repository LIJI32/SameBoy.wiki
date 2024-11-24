## Definition

```c
typedef void (*GB_execution_callback_t)(GB_gameboy_t *gb, uint16_t address, uint8_t opcode);
```

<tt>void GB_set_execution_callback([[GB_gameboy_t]] *gb, [[GB_execution_callback_t]] callback);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_execution_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
