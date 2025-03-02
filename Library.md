
# HIDPi - Python HID Keyboard Library

This library is just an easier way to use `/dev/hidg0` to send key presses. If you want to do everything yourself, see [[Manual Usage]]. To test the library I find [[this|https://w3c.github.io/uievents/tools/key-event-viewer.html]] website works quite well, it supports F13-F24 which most others don't.

## Installation

Run this to install it globally. If you have a venv, you can remove `--break-system-packages`. If you are running python as root, you'll need to install as root as well.
```sh
sudo apt install git python3-pip -y
git clone https://github.com/rikka-chunibyo/HIDPi.git
cd HIDPi/code/library
pip install . --break-system-packages # it won't overwrite anything so it shouldn't do any harm
```
or download `hidpi.py` and `hidpi_keys.py` individually. They are located in the [[library|https://github.com/rikka-chunibyo/HIDPi/tree/master/code/library]] folder.

---

## Key Mappings

To see all of the supported keys, check out [[hidpi_keys.py|https://github.com/rikka-chunibyo/HIDPi/tree/master/code/library/hidpi_keys.py]]. Feel free to create a pull request adding more keys, an issue with the added keys, or an issue/discussion suggesting keys to add.

---

## Test Script

This is a simple script to test the `send_key` function. It also serves to test keycodes, as not all devices are the same. Simply type in a keycode. E.g. `04` or `0x04` if you want to type `a`.

```python
from hidpi import *
while True: send_key(0, int(input('Type a keycode: '), 16))
```

## Example Usage

Here's an example script that sends text and keys:

```python
from hidpi import *

# Send text
send_text("Hello, this is a test!")

# Press Shift + a
send_key(KEY_LEFT_SHIFT, KEY_A)

# Send Enter key
send_enter()
```

---

## UTiLiTY FUNCTiONS

### `char_to_keycode(char)`
Converts a character to a keycode. The result will always be lowercase.

#### Example:
```python
print(char_to_keycode('a')) # Prints the value of `KEY_A`, which is `0x04`
send_key(MOD_LEFT_SHIFT, char_to_keycode('a')) # Sends an uppercase A
```

### `test_hid()`
Sends `abcdefghijklmnopqrstuvwxyz1234567890-=[]\\;',./\`~!@#$%^&*()_+{}|:"<>?` to confirm the HID setup is working.

#### Example:
```python
test_hid() # Sends abcdefghijklmnopqrstuvwxyz1234567890-=[]\\;',./\`~!@#$%^&*()_+{}|:"<>?
```

---

## KEY REPORT FUNCTiONS

### `send_key(*keys, delay=0.1)`
Sends one or more key presses to the HID device. Can accept modifier keys and regular key codes. The limit is 6 keys and the modifier field.

#### Example:
```python
send_key(KEY_LEFT_SHIFT, KEY_A)  # Sends Shift + 'A'
send_key(KEY_LEFT_CTRL, KEY_C, delay=1)   # Holds Ctrl + 'C' for 1 second
send_key(KEY_LEFT_CTRL, KEY_A, KEY_C)   # Sends Ctrl + 'A' + 'C'
send_key(KEY_LEFT_CTRL | KEY_LEFT_SHIFT, KEY_A, KEY_C)   # Sends Ctrl + Shift + 'A' + 'C'
```

### `hold_key(*keys)`
Sends one or more key presses to the HID device, but doesn't clear the report, causing the key to be held down. Can accept modifier keys and regular key codes. The limit is 6 keys and the modifier field. To hold multiple keys at once, include them in the same report.

#### Example:
```python
hold_key(KEY_LEFT_SHIFT, KEY_A)  # Holds Shift + 'A'
hold_key(KEY_LEFT_CTRL, KEY_C)   # Stops holding Shift + 'A' and Holds Ctrl + 'C'
hold_key(0, KEY_A, KEY_B, KEY_C)   # Stops holding Ctrl + 'C' and Holds 'A' + 'B' + 'C'
```

### `release_keys()`
Releases all held keys.

#### Example:
```python
hold_key(0, KEY_ENTER)  # Holds the Enter key
time.sleep(0.5)
release_keys() # Releases the Enter key
```

### `send_text(text, delay=0.1)`
Sends a string of text to the HID device. The function handles both uppercase and lowercase characters, as well as special characters.

#### Example:
```python
send_text("Hello, World!")  # Sends the text "Hello, World!"
send_text("Hello, World!", delay=1)  # Sends the text "Hello, World!", but holds each key for 1 second
```

---

## SiNGLE KEY REPORT FUNCTiONS

These functions all have the `delay=0.1` parameter which changes how long in seconds the key is held for.

### `send_enter(delay=0.1)`
Sends the `Enter` key press.

#### Example:
```python
send_enter()  # Sends the Enter key
```

### `send_space(delay=0.1)`
Sends the `Space` key press.

#### Example:
```python
send_space()  # Sends the Space key
```

### `send_tab(delay=0.1)`
Sends the `Tab` key press.

#### Example:
```python
send_tab()  # Sends the Tab key
```

### `send_escape(delay=0.1)`
Sends the `Escape` key press.

#### Example:
```python
send_escape()  # Sends the Escape key
```