## Definition

<tt>void GB_connect_printer([[GB_gameboy_t]] *gb, [[GB_print_image_callback_t]] callback, [[GB_printer_done_callback_t]] done_callback);</tt>

In `printer.h`

## Description

TBD

## Thread Safety

`GB_connect_printer` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
