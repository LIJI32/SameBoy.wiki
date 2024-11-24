## Definition

<tt>void GB_disconnect_serial([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_disconnect_serial` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
