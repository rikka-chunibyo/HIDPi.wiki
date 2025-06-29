
# HIDPi - Python HID Library for Raspberry Pi

This library is just an easier way to use `/dev/hidg*` to send HID reports. To test the library I find [[this|https://w3c.github.io/uievents/tools/key-event-viewer.html]] website works quite well, it supports F13-F24 which most others don't.

If you would like a test script, take a look at [[test.py|https://github.com/rikka-chunibyo/HIDPi/blob/master/code/library/test.py]].

## Installation

Run this to install it globally. If you have a venv, you can remove `--break-system-packages`. Install the library using whatever user you are planning on running it with.

```sh
sudo apt install git python3-pip -y
git clone https://github.com/rikka-chunibyo/HIDPi.git
cd HIDPi/code/library
pip install . --break-system-packages # it won't overwrite anything so it shouldn't do any harm
```
or download the [[hidpi|https://github.com/rikka-chunibyo/HIDPi/tree/master/code/library/hidpi]] folder.

## Docs - HIDPi Library Methods

Docs are located [[here|https://rikka-chunibyo.github.io/hidpi-docs/hidpi.html]]. There's also some examples projects located in [[Example Projects]].