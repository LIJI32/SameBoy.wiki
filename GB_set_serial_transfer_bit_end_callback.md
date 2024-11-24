## Definition

```c
typedef bool (*GB_serial_transfer_bit_end_callback_t)(GB_gameboy_t *gb);
```

<tt>void GB_set_serial_transfer_bit_end_callback([[GB_gameboy_t]] *gb, [[GB_serial_transfer_bit_end_callback_t]] callback);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_serial_transfer_bit_end_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).

## See Also

* [[Serial Communication Between Instances]]