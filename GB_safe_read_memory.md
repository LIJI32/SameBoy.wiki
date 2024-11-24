## Definition

<tt>uint8_t GB_safe_read_memory([[GB_gameboy_t]] *gb, uint16_t addr);</tt>

In `memory.h`

## Description

TBD

## Thread Safety

`GB_safe_read_memory` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
