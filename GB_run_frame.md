## Definition

<tt>uint64_t GB_run_frame([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_run_frame` must not be called if the instance is being run in any thread, including the current one (via a callback).
