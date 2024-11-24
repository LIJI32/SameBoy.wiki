## Definition

<tt>const [[GB_palette_t]] *GB_get_palette([[GB_gameboy_t]] *gb);</tt>

<tt>void GB_set_palette([[GB_gameboy_t]] *gb, const [[GB_palette_t]] *palette);</tt>

In `display.h`

## Description

TBD

## Thread Safety

`GB_set_palette` and `GB_get_palette` are thread-safe and can be called from any thread and context.
