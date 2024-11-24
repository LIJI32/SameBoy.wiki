## Definition

```c
typedef void (*GB_debugger_reload_callback_t)(GB_gameboy_t *gb);
```

<tt>void GB_debugger_set_reload_callback([[GB_gameboy_t]] *gb, [[GB_debugger_reload_callback_t]] callback);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_debugger_set_reload_callback` is thread-safe and can be called from any thread and context.
