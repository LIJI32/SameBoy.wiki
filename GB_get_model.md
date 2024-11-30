## Definition

<tt>[[GB_model_t]] GB_get_model([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

Returns the currently emulated [[model|GB_model_t]] of an emulator instance.

## Thread Safety

`GB_get_model` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_model_t]]
* [[Instance Allocation (GB_init)|Instance Allocation]]
* [[GB_switch_model_and_reset]]
* [[GB_get_state_model]]
* [[GB_is_cgb]]
* [[GB_is_hle_sgb]]
* [[GB_is_sgb]]
