## Definition

```c
typedef void (*GB_sample_callback_t)(GB_gameboy_t *gb, GB_sample_t *sample);
```

<tt>void GB_apu_set_sample_callback([[GB_gameboy_t]] *gb, [[GB_sample_callback_t]] callback);</tt>

In `apu.h`

## Description

TBD

## Thread Safety

`GB_apu_set_sample_callback` is thread-safe and can be called from any thread and context.
