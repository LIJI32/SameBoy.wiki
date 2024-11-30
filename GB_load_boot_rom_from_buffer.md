## Definition

<tt>void GB_load_boot_rom_from_buffer([[GB_gameboy_t]] *gb, const unsigned char *buffer, size_t size);</tt>

In `gb.h`

## Description

Loads a boot ROM from a file into an emulator instance. If you're not using [[GB_set_boot_rom_load_callback]], this function (or [[GB_load_boot_rom]]) must be called with a boot ROM compatible with the currently selected [[model|GB_model_t]] before [[running|GB_run]] the instance.

## Thread Safety

`GB_load_boot_rom_from_buffer` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_set_boot_rom_load_callback]]
* [[GB_load_boot_rom]]
