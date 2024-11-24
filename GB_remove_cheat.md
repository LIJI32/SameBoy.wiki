## Definition

<tt>void GB_remove_cheat([[GB_gameboy_t]] *gb, const [[GB_cheat_t]] *cheat);</tt>

In `cheats.h`

## Description

TBD

## Thread Safety

`GB_remove_cheat` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
