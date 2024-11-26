## Definition

<tt>void GB_set_pixels_output([[GB_gameboy_t]] *gb, uint32_t *output);</tt>

In `display.h`

## Description

Sets a buffer that will be filled with a single frame of video data by the emulator instance. When the emulator instance finishes rendering a frame, the [[vblank callback|GB_set_vblank_callback]] will be called. Each pixel always takes 4 bytes, and is encoded using the [[RGB encode callback|GB_set_rgb_encode_callback]]. The buffer must be large enough to contain [[GB_get_screen_width(...) times GB_get_screen_height(...)|GB_get_screen_width and GB_get_screen_height]] pixels. You must either call this function with a valid buffer or [[GB_set_rendering_disabled]] with `true` before first calling `GB_run`.

## Thread Safety

`GB_set_pixels_output` must not be called if the instance is being run in another thread, but may be called from the current one (via a callback).

## See Also

* [[GB_set_vblank_callback]]
* [[GB_set_rgb_encode_callback]]
* [[GB_get_screen_width and GB_get_screen_height]]
