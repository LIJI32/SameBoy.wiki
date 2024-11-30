## Definition

```c
typedef struct GB_gameboy_s GB_gameboy_t;
```

In `defs.h`

## Description

An object representing an emulated Game Boy instance, normally passed as a reference (`GB_gameboy_t *`) to functions.

## Notes

The size of this struct changes between versions of SameBoy. If the version of SameBoy you're linking against is not known at compile time, you must not allocate the instance statically. See [[Instance Allocation]].

## See Also
* [[Instance Allocation]]
