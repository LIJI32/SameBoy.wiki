## Definition

```c
typedef void (*GB_camera_update_request_callback_t)(GB_gameboy_t *gb);
```

<tt>void GB_set_camera_update_request_callback([[GB_gameboy_t]] *gb, [[GB_camera_update_request_callback_t]] callback);</tt>

In `camera.h`

## Description

TBD

## Thread Safety

If `callback` is not NULL, `GB_set_camera_update_request_callback` is thread-safe and can be called from any thread and context. Otherwise, it must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).
