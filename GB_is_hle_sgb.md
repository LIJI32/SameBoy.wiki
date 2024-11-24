## Definition

<tt>bool GB_is_hle_sgb([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

Returns `true` if the emulator instance emulates a variant of the Super Game Boy, and also emulates the SFC or SNES side via high-level-emulation.

## Thread Safety

`GB_is_hle_sgb` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_model_t]]
* [[GB_get_model]]
* [[GB_is_sgb]]
* [[GB_is_cgb]]