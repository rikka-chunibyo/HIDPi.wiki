## Test Script
If you're here just to test it, or see every method, check out [[test.py|https://github.com/rikka-chunibyo/HIDPi/blob/master/code/library/test.py]].

## Keyboard Remapper

A very basic keyboard remapper. This can be used to turn extra keyboards or anything that registers as a keyboard into a macropad. It allows you to remap keys, specifically to F13-F20 (and F21-F24 once that's fixed).  You can remap to other keys but I find those to be the most useful. Macros/key-combos can be added fairly easily. Any modifier keys or generally any key that's not a character will register as `0x00`, since it's using the `char_to_keycode` function, but you can still use them. I provided some examples in the keymap on how to use them when working with the `keyboard` library.

```python
import keyboard
from hidpi import Keyboard
from hidpi.keyboard_keys import *

key_map = {
    'q': KEY_F13,
    'w': KEY_F16,
    'e': KEY_F17,
    'r': KEY_F18,
    't': KEY_F19,
    'y': KEY_F20,
    'enter': KEY_1,
    'alt gr': KEY_2, # right alt
    'ctrl': KEY_3 # both left and right
}

# KEY_F14 brightness down
# KEY_F15 brightness up

def on_press(event):
    key = event.name
    if key in key_map:
        Keyboard.send_key(0x00, key_map[key])
        print(f"Remapped {key} -> {hex(key_map[key])}")
        event.block()
    else:
        keycode = char_to_keycode(key)
        print(f"Pressed {key}, keycode: 0x{keycode:02x}")

def main():
    print("Listening for key presses... Press ESC to exit.")
    keyboard.on_press(on_press)
    keyboard.wait('esc')

if __name__ == "__main__":
    main()
```

You can add `sudo python3 /path/to/python/file` to the end of `/etc/profile` if you would like to have the script run at login. You can then use `sudo raspi-config` to enable auto-login by clicking `1'System Options' -> S5'Boot / Auto Login' -> B2'Console Autologin'`