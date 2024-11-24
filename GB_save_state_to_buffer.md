## Definition

<tt>void GB_save_state_to_buffer([[GB_gameboy_t]] *gb, uint8_t *buffer);</tt>

In `save_state.h`

## Description

TBD

## Thread Safety

`GB_save_state_to_buffer` must not be called if the instance is being run in any thread, including the current one (via a callback).
