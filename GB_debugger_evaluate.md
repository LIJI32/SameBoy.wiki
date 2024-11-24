## Definition

<tt>bool GB_debugger_evaluate([[GB_gameboy_t]] *gb, const char *string, uint16_t *result, uint16_t *result_bank);</tt>

In `debugger.h`

## Description

TBD

## Thread Safety

`GB_debugger_evaluate` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
