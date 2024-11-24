## Definition

<tt>int GB_save_battery_to_buffer([[GB_gameboy_t]] *gb, uint8_t *buffer, size_t size);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_save_battery_to_buffer` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
