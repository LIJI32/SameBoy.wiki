## Definition

<tt>bool GB_is_save_state(const char *path);</tt>

In `save_state.h`

## Description

Returns `true` if the file at `path` contains a SameBoy or [BESS](https://github.com/LIJI32/SameBoy/blob/master/BESS.md) save state.

## Thread Safety

`GB_is_save_state` is thread-safe and can be called from any thread and context.

## Notes

This function merely checks for header and footer magic values, it does not guarantee the file will successfully load with [[GB_load_state]], etc.

## See Also

* [[GB_get_state_model]]
* [[GB_get_state_model_from_buffer]]
