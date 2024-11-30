## Definition

<tt>void GB_debugger_set_disabled([[GB_gameboy_t]] *gb, bool disabled);</tt>

In `debugger.h`

## Description

Call this function to disable debugging capabilities in an emulator instance. This will prevent existing breakpoints and watchpoints, as well as pending `finish` commands`, from stopping the debugger.

After disabling the debugger, this function may be called again with `false` to re-enable debugging capabilities. Existing breakpoints and watchpoints will be preserved.

## Thread Safety

`GB_debugger_set_disabled` is thread-safe and can be called from any thread and context.
