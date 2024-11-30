## Definition

<tt>void GB_set_key_mask([[GB_gameboy_t]] *gb, [[GB_key_mask_t]] mask);</tt>

In `joypad.h`

## Description

Sets the state for all of player 1's buttons using a [[mask|GB_key_mask_t]].

## Thread Safety

`GB_set_key_mask` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_key_mask_t]]
* [[GB_set_key_state]]
* [[GB_set_key_mask_for_player]]
* [[GB_get_player_count]]
