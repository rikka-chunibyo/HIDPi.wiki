# **HIDPi - Python HID Keyboard Library**

HIDPi is a simple Python library designed for interacting with HID (Human Interface Device) devices. It enables sending key presses, text input, and modifier key combinations to an HID device, such as a Raspberry Pi emulating a keyboard.

This library provides constants for key codes, modifiers, media keys, and functions for sending keys, texts, and common actions like `Enter`, `Space`, and `Escape`.

## **Installation**

To use the HIDPi library, ensure you have access to the HID device on your system. You can include `hidpi.py` in your project directory, or install it as a Python package if desired.

---

## **Key Mappings**

### **Modifiers**
Modifiers are special keys that modify the behavior of other keys, like Shift, Control, Alt, or GUI keys (e.g., Windows or Command key).

```plain
KEY_LEFT_SHIFT = 0x02
KEY_LEFT_CTRL = 0x01
KEY_LEFT_ALT = 0x04
KEY_LEFT_GUI = 0x08
KEY_RIGHT_SHIFT = 0x20
KEY_RIGHT_CTRL = 0x10
KEY_RIGHT_ALT = 0x40
KEY_RIGHT_GUI = 0x80
```

### **Alphanumeric Keys**
The following constants represent the alphanumeric keys:

```plain
KEY_A = 0x04
KEY_B = 0x05
KEY_C = 0x06
KEY_D = 0x07
KEY_E = 0x08
KEY_F = 0x09
KEY_G = 0x0A
KEY_H = 0x0B
KEY_I = 0x0C
KEY_J = 0x0D
KEY_K = 0x0E
KEY_L = 0x0F
KEY_M = 0x10
KEY_N = 0x11
KEY_O = 0x12
KEY_P = 0x13
KEY_Q = 0x14
KEY_R = 0x15
KEY_S = 0x16
KEY_T = 0x17
KEY_U = 0x18
KEY_V = 0x19
KEY_W = 0x1A
KEY_X = 0x1B
KEY_Y = 0x1C
KEY_Z = 0x1D

KEY_1 = 0x1E
KEY_2 = 0x1F
KEY_3 = 0x20
KEY_4 = 0x21
KEY_5 = 0x22
KEY_6 = 0x23
KEY_7 = 0x24
KEY_8 = 0x25
KEY_9 = 0x26
KEY_0 = 0x27
```

### **Special Characters & Keys**
The following constants represent special characters and keys:

```plain
KEY_ENTER = 0x28
KEY_ESC = 0x29
KEY_BACKSPACE = 0x2A
KEY_TAB = 0x2B
KEY_SPACE = 0x2C
KEY_MINUS = 0x2D
KEY_EQUAL = 0x2E
KEY_LEFT_BRACKET = 0x2F
KEY_RIGHT_BRACKET = 0x30
KEY_BACKSLASH = 0x31
KEY_SEMICOLON = 0x33
KEY_QUOTE = 0x34
KEY_COMMA = 0x36
KEY_PERIOD = 0x37
KEY_SLASH = 0x38
KEY_GRAVE = 0x35
```

### **Media Keys**
Media keys are used for controlling media playback (e.g., play/pause, volume up/down).

```plain
KEY_MEDIA_PLAY = 0xB0
KEY_MEDIA_PAUSE = 0xB1
KEY_MEDIA_STOP = 0xB2
KEY_MEDIA_NEXT = 0xB3
KEY_MEDIA_PREV = 0xB4
KEY_MEDIA_FAST_FORWARD = 0xB5
KEY_MEDIA_REWIND = 0xB6
KEY_MEDIA_VOLUME_UP = 0xE9
KEY_MEDIA_VOLUME_DOWN = 0xEA
KEY_MEDIA_MUTE = 0xEB
```

### **Key Mappings Dictionary**
The `KEY_MAPPINGS` dictionary is a convenient way to access keycodes for common characters.

```plain
KEY_MAPPINGS = {
    'a': KEY_A, 'b': KEY_B, 'c': KEY_C, 'd': KEY_D, 'e': KEY_E,
    'f': KEY_F, 'g': KEY_G, 'h': KEY_H, 'i': KEY_I, 'j': KEY_J,
    'k': KEY_K, 'l': KEY_L, 'm': KEY_M, 'n': KEY_N, 'o': KEY_O,
    'p': KEY_P, 'q': KEY_Q, 'r': KEY_R, 's': KEY_S, 't': KEY_T,
    'u': KEY_U, 'v': KEY_V, 'w': KEY_W, 'x': KEY_X, 'y': KEY_Y,
    'z': KEY_Z, '1': KEY_1, '2': KEY_2, '3': KEY_3, '4': KEY_4,
    '5': KEY_5, '6': KEY_6, '7': KEY_7, '8': KEY_8, '9': KEY_9,
    '0': KEY_0, '-': KEY_MINUS, '=': KEY_EQUAL, '[': KEY_LEFT_BRACKET, 
    ']': KEY_RIGHT_BRACKET, '\\': KEY_BACKSLASH, ';': KEY_SEMICOLON, 
    "'": KEY_QUOTE, ',': KEY_COMMA, '.': KEY_PERIOD, '/': KEY_SLASH, 
    '`': KEY_GRAVE, ' ': KEY_SPACE
}
```

---

## **Functions**

### `send_key(*keys)`
Sends one or more key presses to the HID device. Can accept modifier keys and regular key codes.

#### Example:
```python
send_key(KEY_LEFT_SHIFT, KEY_A)  # Sends Shift + 'A'
send_key(KEY_LEFT_CTRL, KEY_C)   # Sends Ctrl + 'C'
send_key(KEY_LEFT_CTRL, KEY_A, KEY_C)   # Sends Ctrl + 'A' + 'C' (can do up to 6 keys + modifiers)
send_key(KEY_LEFT_CTRL | KEY_LEFT_ALT, KEY_A, KEY_C)   # Sends Ctrl + Alt + 'A' + 'C'
```

### `send_text(text)`
Sends a string of text to the HID device. The function handles both uppercase and lowercase characters, as well as special characters.

#### Example:
```python
send_text("Hello, World!")  # Sends the text "Hello, World!"
```

### `send_enter()`
Sends the `Enter` key press.

#### Example:
```python
send_enter()  # Sends the Enter key
```

### `send_space()`
Sends the `Space` key press.

#### Example:
```python
send_space()  # Sends the Space key
```

### `send_tab()`
Sends the `Tab` key press.

#### Example:
```python
send_tab()  # Sends the Tab key
```

### `send_escape()`
Sends the `Escape` key press.

#### Example:
```python
send_escape()  # Sends the Escape key
```

---

## **Example Usage**

Here's an example script that sends text and media keys:

```python
from hidpi import *

# Send text
send_text("Hello, this is a test!")

# Press Shift + a
send_key(KEY_LEFT_SHIFT, KEY_A)

# Press Play media key
send_key(KEY_MEDIA_PLAY)

# Send Enter key
send_enter()
```