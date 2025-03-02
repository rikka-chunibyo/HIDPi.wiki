# DEPRECATED - WiLL NOT GET UPDATES

# Manual Examples

Since it's so basic of an implementation, the code is slightly more in-depth than your common HID libraries, but it's still really simple. Anything here requires adding keycodes yourself. [[This|https://usb.org/sites/default/files/documents/hut1_12v2.pdf#10%20Keyboard/Keypad%20Page%20(0x07)]] ([[backup|https://github.com/rikka-chunibyo/HIDPi/blob/master/assets/hut1_12v2.pdf]] page 53) table contains keycodes, but not all of them work with this. If you want as many working keycodes as possible, use the [[library|Library]].

> [!TIP]
> If you're looking for a simpler way, check out the [[library|Library]]

## Python

A simple way to send HID commands, is via Python.

#### Example:
```python
HID_DEVICE = "/dev/hidg0"

def send_key(*keys):
    """Sends key presses, supporting 6 keys at once as well as modifiers (to use multiple modifiers separate them via pipe (|))"""
    report = [0, 0, 0, 0, 0, 0, 0, 0]
    
    for i, key in enumerate(keys):
        if isinstance(key, int):
            report[2 + i] = key
    
    with open(HID_DEVICE, "rb+") as fd:
        fd.write(bytes(report)) 
        fd.write(bytes(8))

KEY_A = 0x04
KEY_B = 0x05
KEY_ENTER = 0x28
MOD_LEFT_CTRL = 0x01
MOD_LEFT_ALT = 0x04

send_key(0, KEY_A) # a
send_key(0, KEY_A, KEY_B) # a + b
send_key(MOD_LEFT_CTRL, KEY_A) # ctrl a
send_key(MOD_LEFT_CTRL | MOD_LEFT_ALT, KEY_A) # ctrl alt a
send_key(0, KEY_ENTER) # enter
```

Sendkey format is very simple. You can also edit the script to support sending more keys at once, take the `send_key` function from the [[library|Library]] if you want to do that.

[[https://raw.githubusercontent.com/rikka-chunibyo/HIDPi/refs/heads/master/assets/sendkey.png]]

A simpler `send_key` function if you are having trouble understanding the above one, is this. It simply sends the key, there's no extra features like clicking 6 keys at once.

```python
HID_DEVICE = "/dev/hidg0"

def send_key(modifier, key):
    report = bytes([modifier, 0, key, 0, 0, 0, 0, 0])
    with open(HID_DEVICE, "rb+") as fd:
        fd.write(report)  # press
        fd.write(bytes(8))  # release

KEY_A = 0x04
KEY_ENTER = 0x28
MOD_LEFT_CTRL = 0x01
MOD_LEFT_ALT = 0x04

send_key(0, KEY_A) # a
send_key(MOD_LEFT_CTRL, KEY_A) # ctrl a
send_key(MOD_LEFT_CTRL | MOD_LEFT_ALT, KEY_A) # ctrl alt a
send_key(0, KEY_ENTER) # enter
```

## Terminal

You can echo the required bytes using `-ne`.

#### Example:
```sh
echo -ne '\x00\x00\x00\x00\x00\x00\x00\x00' > /dev/hidg0
```

The first byte is the modifier, the second is reserved for HID (always 0), and the rest are keys, you can have 1-6 keys pressed at once.