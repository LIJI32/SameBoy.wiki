## Definition

<tt>bool GB_is_cgb(const [[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

Returns `true` if the emulator instance currently emulates a Game Boy Color or a newer model.

## Thread Safety

`GB_is_cgb` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_model_t]]
* [[GB_get_model]]
* [[GB_is_hle_sgb]]
* [[GB_is_sgb]]
