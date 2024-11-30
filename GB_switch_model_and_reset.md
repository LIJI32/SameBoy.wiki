## Definition

<tt>void GB_switch_model_and_reset([[GB_gameboy_t]] *gb, [[GB_model_t]] model);</tt>

In `gb.h`

## Description

This function will replace the emulator instance's [[model|GB_model_t]] and then perform a [[reset|GB_reset]].

## Thread Safety

`GB_switch_model_and_reset` must not be called if the instance is being run in any thread, including the current one (via a callback).

## See Also

* [[GB_model_t]]
* [[Instance Allocation (GB_init)|Instance Allocation]]
* [[GB_reset]]
* [[GB_quick_reset]]
