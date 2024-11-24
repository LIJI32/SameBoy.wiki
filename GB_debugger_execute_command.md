## Definition

<tt>GB_debugger_execute_command([[GB_gameboy_t]] *gb, char *input);</code>

In `debugger.h`

## Description

TBD

## Thread Safety

`GB_debugger_execute_command` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
