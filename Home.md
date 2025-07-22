# Configuration

dual-key-remap.exe looks for `config.txt` in the same directory as the executable. Format:

```
remap_key=CAPSLOCK
when_alone=ESC
with_other=CTRL

remap_key=SHIFT
when_alone=SPACE
with_other=SHIFT

debug=1
```

Rules:
- Case sensitive
- No extra whitespace or special characters
- Empty lines and `#` comments allowed

## Config Options

Required for each remap:
- `remap_key` - key to remap
- `when_alone` - what to send when pressed alone
- `with_other` - what to send when held with another key

Optional:
- `debug` - set to `true` for logs, `false` to disable (also accepts `1`/`0`)

Each remap needs all three required fields before starting the next one.

# Key Names

Names are case-sensitive. Use exactly as shown below.

## Modifiers

Add `LEFT_` or `RIGHT_` prefix for specific sides. When not specified we assume you mean left.

```
CTRL, LEFT_CTRL, RIGHT_CTRL
SHIFT, LEFT_SHIFT, RIGHT_SHIFT
ALT, LEFT_ALT, RIGHT_ALT
WIN, LEFT_WIN, RIGHT_WIN
```

## Navigation

```
UP, DOWN, LEFT, RIGHT
INSERT, DELETE, HOME, END
PAGE_UP, PAGE_DOWN
```

## Standard Keys

```
ESCAPE, SPACE, CAPSLOCK, BACKSPACE, TAB, ENTER
NUMLOCK, SCROLLLOCK, PRINT_SCREEN, PAUSE
```

## Letters and Numbers

```
KEY_A to KEY_Z
KEY_0 to KEY_9
NUM0 to NUM9 (numpad)
NUM_ADD, NUM_SUBTRACT, NUM_MULTIPLY, NUM_DIVIDE, NUM_DECIMAL
```

## Function Keys

```
F1 to F24
```

## Symbols

```
PLUS, COMMA, MINUS, PERIOD
LBRACKET, RBRACKET, BACKSLASH, APOSTROPHE
US_SEMI, US_SLASH, US_TILDE (US keyboard layout)
```

## Media Keys

```
MEDIA_PLAY_PAUSE, MEDIA_NEXT_TRACK, MEDIA_PREV_TRACK, MEDIA_STOP
VOLUME_MUTE, VOLUME_DOWN, VOLUME_UP
```

## Special

```
APPS (menu key)
NOOP (do nothing)
```

Missing a key? Open an issue on GitHub.

# Behavior

## Startup

- Looks for `config.txt` in executable directory
- Validates all key names on startup
- Auto turns off CAPSLOCK state if remapping it
- Exits if another instance already running

## Runtime

- Runs at high priority to minimize input lag
- Uses low-level keyboard/mouse hooks
- Injects hardware scan codes for compatibility
- Works in games and DirectX applications

## Debug Mode

Set `debug=1` in config or `DEBUG` environment variable. Shows detailed activity logs, otherwise runs silently.
