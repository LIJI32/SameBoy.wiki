## Definition

<tt>int GB_get_state_model(const char *path, [[GB_model_t]] *model);</tt>

In `save_state.h`

## Description

Retrieves the [[model|GB_model_t]] used by a a save state file stored under `path`. Populates `model` and returns 0 on success. Returns a positive `errno` value on a POSIX failure, and -1 on other failures.

## Thread Safety

`GB_get_state_model` is thread-safe and can be called from any thread and context.

## Notes

This function also works on save states created by other emulators if they follow the [BESS](https://github.com/LIJI32/SameBoy/blob/master/BESS.md) specification.

## See Also

* [[GB_get_state_model_from_buffer]]
