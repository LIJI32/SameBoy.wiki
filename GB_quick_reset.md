## Definition

<tt>void GB_quick_reset([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_quick_reset` must not be called if the instance is being run in any thread, including the current one (via a callback).
