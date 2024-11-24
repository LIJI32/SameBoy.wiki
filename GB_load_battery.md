## Definition

<tt>int GB_load_battery([[GB_gameboy_t]] *gb, const char *path);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_load_battery` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
