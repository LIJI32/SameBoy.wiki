## Definition

<tt>void GB_debugger_break([[GB_gameboy_t]] *gb);</tt>

In `debugger.h`

## Description

Breaks the debugger. This will cause the emulator instance to [[wait for the use to input a debugger command|GB_set_input_callback]] before [[GB_run]] executes the next instruction.

## Thread Safety

`GB_debugger_break` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_debugger_is_stopped]]
