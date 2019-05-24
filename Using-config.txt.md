Whenever dual-key-remap.exe is run, it will look for a file called `config.txt` in the same directory. An example of this file looks like this:
```
remap_key=KEY_NAME
when_alone=KEY_NAME
with_other=KEY_NAME

remap_key=KEY2_NAME
when_alone=KEY2_NAME
with_other=KEY2_NAME

debug=0
```
This file is case sensitive and does not allow extraneous characters (except empty lines).

The following configuration options are available (they are required unless noted otherwise):

`remap_key`: Key name that will trigger the dual key functionality.<br/>
`when_alone`: Key name that will triggered when `remap_key` is pressed alone.<br/>
`with_other`: Key name that will be triggered if another key is pressed while `remap_key` is held down.<br/>
`debug`: (Optional) Either 1 or 0. If enabled the application will log all monitored and sent key inputs.<br/>

You may remap any amount of keys by simply declaring the `remap-key, when_alone, with_other` settings multiple times, as seen in the example above.

`KEY_NAME` refers to the names of the keys as specified below.

## Key Names

Certain modifiers have left and right variations (i.e. Shift). If you do not specify the which key you're remapping, `remap_key` will remap both left and right modifiers and `when_alone`/`with_other` will trigger the left key by default.

```
# Modifiers
CTRL
SHIFT
ALT
WINDOWS
LEFT_CTRL
RIGHT_CTRL
LEFT_SHIFT
RIGHT_SHIFT
LEFT_ALT
RIGHT_ALT
LEFT_WINDOWS
RIGHT_WINDOWS

# The following can be referred to literally:
A through Z
0 through 9
F1 through F24
Punctuation characters: !@#$%^&*()_+-=[{]};:'"'`\|,<.>/?

# Common keys
ESCAPE
SPACE
CAPSLOCK
BACKSPACE
TAB
ENTER

UP
LEFT
RIGHT
DOWN
HOME
PAGEUP
PAGEDOWN
END
INSERT
DELETE

NUMLOCK
SCROLLLOCK
PRTSC

# Numpad keys
NUM_0 through NUM_9
NUM_*
NUM_-
NUM_+
NUM_.
NUM_Enter
NUM_/
```

## Virtual Key Names
By default dual-key-map simulates real hardware key inputs, **which is what's best in almost all cases**. However, in the rare event that you have an incompatible hardware setup, virtual key codes can be used as an alternative. To use them simply refer to the keys by their [virtual key names](). All virtual codes are prefixed with `VK_`, e.g. `VK_8`, `VK_Y`, `VK_SHIFT`, `VK_CAPITAL`. These keys will be ignored by certain applications (mostly games relying on DirectX).