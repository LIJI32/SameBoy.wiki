## Definition

<tt>int GB_load_cheats([[GB_gameboy_t]] *gb, const char *path, bool replace_existing);</tt>

In `cheats.h`

## Description

TBD

## Thread Safety

`GB_load_cheats` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
