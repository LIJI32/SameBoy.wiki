## Definition

<tt>void GB_write_memory([[GB_gameboy_t]] *gb, uint16_t addr, uint8_t value);</tt>

In `memory.h`

## Description

TBD

## Thread Safety

`GB_write_memory` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
