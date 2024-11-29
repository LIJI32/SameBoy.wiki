## Definition

<tt>void GB_set_clock_multiplier([[GB_gameboy_t]] *gb, double multiplier);</tt>

In `gb.h`

## Description

Controls overclocking and underclocking of the emulator instance by multiplying its clock rate by a given factor. The clock rate can be reset back to its default value by calling this function with `1.0` as the `multiplier` argument.

## Thread Safety

`GB_set_clock_multiplier` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).

## See Also

* [[GB_get_clock_rate]]
* [[GB_get_unmultiplied_clock_rate]]