## Definition

<tt>void GB_connect_workboy([[GB_gameboy_t]] *gb, [GB_workboy_set_time_callback_t](GB_workboy_set_time_callback_t.gb) set_time_callback, [GB_workboy_get_time_callback_t](GB_workboy_get_time_callback_t.gb) get_time_callback);</tt>

In `workboy.h`

## Description

TBD

## Thread Safety

`GB_connect_workboy` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
