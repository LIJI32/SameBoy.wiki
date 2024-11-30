## Definition

<tt>void GB_clear_joyp_accessed([[GB_gameboy_t]] *gb);</tt>

In `joypad.h`

## Description

Resets the value returned by [[GB_get_joyp_accessed]] back to `false`. See [[GB_get_joyp_accessed]] for more information.

## Thread Safety

`GB_clear_joyp_accessed` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_get_joyp_accessed]]
