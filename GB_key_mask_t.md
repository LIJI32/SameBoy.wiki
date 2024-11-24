## Definition

<pre>
typedef enum {
    GB_KEY_RIGHT_MASK = 1 << <a href="GB_key_t.md">GB_KEY_RIGHT</a>,
    GB_KEY_LEFT_MASK = 1 << <a href="GB_key_t.md">GB_KEY_LEFT</a>,
    GB_KEY_UP_MASK = 1 << <a href="GB_key_t.md">GB_KEY_UP</a>,
    GB_KEY_DOWN_MASK = 1 << <a href="GB_key_t.md">GB_KEY_DOWN</a>,
    GB_KEY_A_MASK = 1 << <a href="GB_key_t.md">GB_KEY_A</a>,
    GB_KEY_B_MASK = 1 << <a href="GB_key_t.md">GB_KEY_B</a>,
    GB_KEY_SELECT_MASK = 1 << <a href="GB_key_t.md">GB_KEY_SELECT</a>,
    GB_KEY_START_MASK = 1 << <a href="GB_key_t.md">GB_KEY_START</a>,
} GB_key_mask_t;

#define GB_MASK_FOR_PLAYER(mask, player) ((x) << (player * 8))
</pre>

In `joypad.h`

## Description

TBD