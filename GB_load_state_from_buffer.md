## Definition

<tt>int GB_load_state_from_buffer([[GB_gameboy_t]] *gb, const uint8_t *buffer, size_t length);</tt>

In `save_state.h`

## Description

TBD

## Thread Safety

`GB_load_state_from_buffer` must not be called if the instance is being run in any thread, including the current one (via a callback).
