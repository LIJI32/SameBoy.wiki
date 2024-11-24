## Definition

<tt>void GB_set_rewind_length([[GB_gameboy_t]] *gb, double seconds);</tt>

In `rewind.h`

## Description

TBD

## Thread Safety

`GB_set_rewind_length` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
