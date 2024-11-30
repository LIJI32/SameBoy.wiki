## Definition

<tt>bool GB_debugger_is_stopped([[GB_gameboy_t]] *gb);</tt>

In `debugger.h`

## Description

Returns `true` if the debugger has stopped (due to a [[break|GB_debugger_break]] or a stop condition) and has not been resumed by a command yet.

## Thread Safety

`GB_debugger_is_stopped` is thread-safe and can be called from any thread and context.

## See Also

* [[GB_debugger_break]]
