## Definition

<tt>void GB_remove_all_cheats([[GB_gameboy_t]] *gb);</tt>

In `cheats.h`

## Description

TBD

## Thread Safety

`GB_remove_all_cheats` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
