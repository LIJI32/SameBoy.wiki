## Definition

<tt>void GB_set_sample_rate([[GB_gameboy_t]] *gb, unsigned sample_rate);</tt>

<tt>void GB_set_sample_rate_by_clocks([[GB_gameboy_t]] *gb, double cycles_per_sample);</tt>

<tt>unsigned GB_get_sample_rate([[GB_gameboy_t]] *gb);</tt>

In `apu.h`

## Description

TBD

## Thread Safety

`GB_set_sample_rate` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
