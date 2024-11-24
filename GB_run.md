## Definition

<tt>unsigned GB_run([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_run` must not be called if the instance is being run in any thread, including the current one (via a callback).
