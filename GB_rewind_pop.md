## Definition

<tt>bool GB_rewind_pop([[GB_gameboy_t]] *gb);</tt>

In `rewind.h`

## Description

TBD

## Thread Safety

`GB_rewind_pop` must not be called if the instance is being run in any thread, including the current one (via a callback).
