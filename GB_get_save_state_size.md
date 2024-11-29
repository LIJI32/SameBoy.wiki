## Definition

<tt>size_t GB_get_save_state_size([[GB_gameboy_t]] *gb);</tt>

In `save_state.h`

## Description

Returns the save state size required by the emulator instance's current [[model|GB_model_t]] and loaded ROM.

## Thread Safety

`GB_get_save_state_size` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_save_state_to_buffer]]
* [[GB_load_state_from_buffer]]
