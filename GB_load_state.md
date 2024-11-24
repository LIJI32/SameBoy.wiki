## Definition

<tt>int GB_load_state([[GB_gameboy_t]] *gb, const char *path);</tt>

In `save_state.h`

## Description

TBD

## Thread Safety

`GB_load_state` must not be called if the instance is being run in any thread, including the current one (via a callback).
