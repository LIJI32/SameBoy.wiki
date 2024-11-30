## Definition

```c
typedef enum {
    GB_LOG_BOLD = 1,
    GB_LOG_DASHED_UNDERLINE = 2,
    GB_LOG_UNDERLINE = 4,
    GB_LOG_UNDERLINE_MASK = GB_LOG_DASHED_UNDERLINE | GB_LOG_UNDERLINE
} GB_log_attributes_t;
```

In `gb.h`

## Description

A bitfield of string attributes denoting the style of a string delivered to the [[log callback|GB_set_log_callback]].

## See Also

* [[GB_set_log_callback]]
* [[GB_attributed_log]]
