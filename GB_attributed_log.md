## Definition

<tt>void GB_attributed_log([[GB_gameboy_t]] *gb, [[GB_log_attributes_t]] attributes, const char *fmt, ...) __printflike(3, 4);</tt>

In `gb.h`

## Description

A convenient function used to log a formatted string (following `printf` semantics), along with [[attributes|GB_log_attributes_t]] through an emulator instance's [[log callback|GB_set_log_callback]].

## Thread Safety

`GB_attributed_log` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_log]]
* [[GB_log_attributes_t]]
* [[GB_set_log_callback]]
