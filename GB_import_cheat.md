## Definition

<tt>const [[GB_cheat_t]] *GB_import_cheat([[GB_gameboy_t]] *gb, const char *cheat, const char *description, bool enabled);</tt>

In `cheats.h`

## Description

TBD

## Thread Safety

`GB_import_cheat` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
