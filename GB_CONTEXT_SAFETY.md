## Definition

```c
#ifndef NDEBUG
#define GB_CONTEXT_SAFETY
#endif
```

In `gb.h`

## Description

When this macro is defined, SameBoy is built with thread-safety assertions. It is implicitly defined in release builds where `NDEBUG` is not defined. 
