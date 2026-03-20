# Configuration

dual-key-remap.exe looks for `config.txt` in the same directory as the executable. Format:

```
remap_key=CAPSLOCK
when_alone=ESCAPE
with_other=CTRL

remap_key=SHIFT
when_alone=SPACE
with_other=SHIFT
```

Rules:
- Key names are case-insensitive
- No extra whitespace or special characters
- Empty lines and `#` comments allowed

## Config Options

Required for each remap:
- `remap_key` - key to remap
- `when_alone` - what to send when pressed alone
- `with_other` - what to send when held with another key

Optional:
- `debug` - set to `true` for logs, `false` to disable (also accepts `1`/`0`)
- `show_tray` - set to `false` to hide the system tray icon (also accepts `1`/`0`, default: `true`)
- `timeout_ms` - suppress `when_alone` if key held longer than this many milliseconds (e.g. `timeout_ms=500`)

Each remap needs all three required fields before starting the next one.

## Simple Remapping

Use `to` to remap one key to another without any dual behavior:

```
remap_key=CAPSLOCK
to=ESCAPE
```

CapsLock becomes Escape, always. No "when alone" vs "with other" logic.

`to` supports chords (`to=CTRL+ALT+DELETE`) and sequences (`to=CTRL+KEY_K,CTRL+KEY_C`). A single key acts as a held substitution (held down while you hold the key). Multiple keys fire as a macro on each press.

`remap_key` must come before `to`. You cannot use `to` together with `when_alone` or `with_other` on the same remap.

## Multi-key Chords

Use `+` to press multiple keys simultaneously. All keys are pressed down together and released in reverse order (like holding modifiers):

```
# Hyper key: Ctrl+Alt+Shift modifier
remap_key=RIGHT_WIN
when_alone=NOOP
with_other=CTRL+ALT+SHIFT

# Open Start Menu with Ctrl+Escape
remap_key=CAPSLOCK
when_alone=CTRL+ESCAPE
with_other=CTRL
```

Works in both `when_alone` and `with_other`. Note: `with_other` only supports `+` (chords), since modifiers need to stay held.

## Sequential Steps

Use `,` in `when_alone` to send keys in sequence. Each step is pressed and released before the next:

```
# Double-tap Escape
remap_key=CAPSLOCK
when_alone=ESCAPE,ESCAPE
with_other=CTRL
```

Can be combined with chords: `when_alone=CTRL+KEY_K,CTRL+KEY_C` sends Ctrl+K then Ctrl+C.

## Modifier Suppression

Use `-` after `remap_key` to suppress companion modifiers. Useful if your laptop has a Copilot key that sends `LEFT_WIN+LEFT_SHIFT+F23` as three separate events. By the time we intercept F23, the modifiers already leaked through:

```
# Copilot key: release Win and Shift, send Ctrl on its own
remap_key=F23-LEFT_WIN-LEFT_SHIFT
when_alone=NOOP
with_other=CTRL
```

When the remap activates, we send UP for each suppressed key to cancel it out. Works for any key that ships with unwanted modifier side-effects.

## Tap Timeout

Suppress the `when_alone` action if a key is held too long:

```
timeout_ms=500
remap_key=CAPSLOCK
when_alone=ESCAPE
with_other=CTRL
```

If you hold CapsLock for more than 500ms without pressing another key, releasing it will send nothing (instead of Escape).

`timeout_ms` can be configured globally or per-key. When set before any `remap_key`, it sets the global default. When set after `remap_key` but before the next one, it applies only to that specific key.

# Key Names

Names are case-insensitive (`ESCAPE`, `Escape`, and `escape` all work).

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

## System Tray

Dual Key Remap shows a tray icon by default. Right-click (or left-click) to access:

- **Pause/Resume** - temporarily disable all remappings
- **Edit config** - open config.txt in your default editor
- **Show config folder** - reveal config.txt in Explorer
- **Reload config** - apply config changes without restarting
- **Start/Stop debug mode** - toggle debug logging
- **Check updates** - open the latest release page
- **Exit** - quit dual-key-remap

Set `show_tray=0` in config to hide the tray icon.

## Runtime

- Runs at high priority to minimize input lag
- Uses low-level keyboard/mouse hooks
- Injects hardware scan codes for compatibility
- Works in games and DirectX applications

## Debug Mode

Set `debug=1` in config or `DEBUG` environment variable. Shows detailed activity logs, otherwise runs silently. Can also be toggled from the tray icon.
