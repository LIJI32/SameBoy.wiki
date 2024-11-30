## Definition

<tt>uint32_t GB_get_unmultiplied_clock_rate([[GB_gameboy_t]] *gb);</tt>

In `gb.h`

## Description

Returns the current clock rate of the emulator instance, in Hertz. The value returned by this function is not affected by the [[clock multiplier|GB_set_clock_multiplier]].

## Thread Safety

`GB_get_unmultiplied_clock_rate` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_get_clock_rate]]
* [[GB_set_clock_multiplier]]
