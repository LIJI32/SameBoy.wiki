## Definition

<tt>void GB_load_battery_from_buffer([[GB_gameboy_t]] *gb, const uint8_t *buffer, size_t size);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_load_battery_from_buffer` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
