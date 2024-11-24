## Definition

<tt>void GB_serial_set_data_bit([[GB_gameboy_t]] *gb, bool data);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_serial_set_data_bit` is thread-safe and can be called from any thread and context. However, this function should generally be used from outside the [[GB_run]] loop to avoid serial timing bugs.

## See Also

* [[Serial Communication Between Instances]]