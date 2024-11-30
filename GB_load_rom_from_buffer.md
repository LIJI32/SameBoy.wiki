## Definition

<tt>void GB_load_rom_from_buffer([[GB_gameboy_t]] *gb, const uint8_t *buffer, size_t size);</tt>

In `gb.h`

## Description

Loads ROM data into an emulator instance. Warning messages may be output to the [[log|GB_set_log_callback]] upon loading.

## Thread Safety

`GB_load_rom_from_buffer` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).

## See Also 

* [[GB_load_rom]]
* [[GB_load_gbs_from_buffer]]
