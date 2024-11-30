## Definition

<tt>void GB_log([[GB_gameboy_t]] *gb, const char *fmt, ...) __printflike(2, 3);</tt>

In `gb.h`

## Description

A convenient function used to log a formatted string (following `printf` semantics) through an emulator instance's [[log callback|GB_set_log_callback]]. Calling this function is equivalent to calling [[GB_attributed_log]] with the `attributes` argument passed as `0`.

## Thread Safety

`GB_log` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_attributed_log]]
* [[GB_set_log_callback]]
