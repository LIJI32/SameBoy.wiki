## Definition

<tt>void GB_gbs_switch_track([[GB_gameboy_t]] *gb, uint8_t track);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_gbs_switch_track` must not be called if the instance is being run in any thread, including the current one (via a callback).
