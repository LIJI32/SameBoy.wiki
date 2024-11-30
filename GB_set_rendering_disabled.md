## Definition

<tt>void GB_set_rendering_disabled([[GB_gameboy_t]] *gb, bool disabled);</tt>

In `gb.h`

## Description

Call this function with `true` to disable video output in an emulator instance. This action will cause the [[run loop|GB_run]] of the emulator instance to consume less CPU usage. This is useful in scenarios where video output is unnecessary (e.g., sound-only applications or automations).

## Thread Safety

`GB_set_rendering_disabled` is thread-safe and can be called from any thread and context.
