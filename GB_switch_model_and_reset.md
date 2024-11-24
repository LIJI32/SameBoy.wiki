## Definition

<tt>void GB_switch_model_and_reset([[GB_gameboy_t]] *gb, [[GB_model_t]] model);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_switch_model_and_reset` must not be called if the instance is being run in any thread, including the current one (via a callback).
