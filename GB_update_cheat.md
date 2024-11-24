## Definition

<tt>void GB_update_cheat([[GB_gameboy_t]] *gb, const [[GB_cheat_t]] *cheat, const char *description, uint16_t address, uint16_t bank, uint8_t value, uint8_t old_value, bool use_old_value, bool enabled);</tt>

In `cheats.h`

## Description

TBD

## Thread Safety

`GB_update_cheat` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
