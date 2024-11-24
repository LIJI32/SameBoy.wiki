## Definition

<tt>void GB_rewind_reset([[GB_gameboy_t]] *gb);</tt>

In `rewind.h`

## Description

TBD

## Thread Safety

`GB_rewind_reset` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
