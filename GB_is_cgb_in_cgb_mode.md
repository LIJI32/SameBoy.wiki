## Definition

<tt>bool GB_is_cgb_in_cgb_mode([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

Returns `true` if the emulator instance currently emulates a Game Boy Color or a newer model, and it is not currently in DMG compatibility mode.

## Thread Safety

`GB_is_cgb_in_cgb_mode` is thread-safe and can be called from any thread and context.

## See Also 

* [[GB_is_cgb]]