## Definition

<tt>int GB_load_gbs([[GB_gameboy_t]] *gb, const char *path, [[GB_gbs_info_t]] *info);</tt>

In `gb.h`

## Description

TBD

## Thread Safety

`GB_load_gbs` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
