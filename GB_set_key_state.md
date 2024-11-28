## Definition

<tt>void GB_set_key_state([[GB_gameboy_t]] *gb, [[GB_key_t]] index, bool pressed);</tt>

In `joypad.h`

## Description

Sets the state for player 1's button `index` to value `pressed` (`true` means down, `false` means released).

## Thread Safety

`GB_set_key_state` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_key_t]]
* [[GB_set_key_state_for_player]]
* [[GB_set_key_mask]]
