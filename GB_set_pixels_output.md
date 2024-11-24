## Definition

<tt>void GB_set_pixels_output([[GB_gameboy_t]] *gb, uint32_t *output);</tt>

In `display.h`

## Description

TBD

## Thread Safety

`GB_set_pixels_output` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
