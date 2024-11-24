## Definition

```c
typedef enum {
    GB_RTC_MODE_SYNC_TO_HOST,
    GB_RTC_MODE_ACCURATE,
} GB_rtc_mode_t;
```

<tt>void GB_set_rtc_mode([[GB_gameboy_t]] *gb, [[GB_rtc_mode_t]] mode);</tt>

In `timing.h`

## Description

TBD

## Thread Safety

`GB_set_rtc_mode` is thread-safe and can be called from any thread and context.
