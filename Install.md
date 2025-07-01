### One-Liner
```sh
sudo apt update && sudo apt install libusb-1.0-0-dev libudev-dev -y && curl https://raw.githubusercontent.com/rikka-chunibyo/HIDPi/refs/heads/master/HIDPi_Setup.py -o HIDPi_Setup.py && sudo python3 HIDPi_Setup.py
```
It will reboot itself, and that's all! Take a look at [[Library]].

### Casual
```sh
sudo apt update
sudo apt install libusb-1.0-0-dev libudev-dev -y
curl https://raw.githubusercontent.com/rikka-chunibyo/HIDPi/refs/heads/master/HIDPi_Setup.py -o HIDPi_Setup.py
sudo python3 HIDPi_Setup.py
```
It will reboot itself, and that's all! Take a look at [[Library]].

### Troubleshooting
If `/dev/hidg0` doesn't exist, make sure to check under different numbers. If it still doesn't exist, more likely than not, something went wrong with the service, check the logs with this
```sh
journalctl -xeu HIDPi
```
It should look something like this
```
Jul 01 02:14:47 hidpi python3[607]: Creating systemd service...
Jul 01 02:14:47 hidpi python3[607]: HIDPi service installed. It will run on next boot
Jul 01 02:14:47 hidpi python3[607]: Config already modified
Jul 01 02:14:47 hidpi python3[607]: Setting up HID gadget...
Jul 01 02:14:47 hidpi python3[607]: Found UDC device: fe980000.usb
Jul 01 02:14:47 hidpi python3[607]: Bound gadget to UDC: fe980000.usb
Jul 01 02:14:47 hidpi python3[607]: Creating udev rule for hidg...
Jul 01 02:14:47 hidpi python3[607]: Udev rules reloaded
Jul 01 02:14:47 hidpi python3[607]: HIDPi Initialized
Jul 01 02:14:47 hidpi systemd[1]: Finished HIDPi.service - HIDPi Initialization.
```
Otherwise, if it's an error you recognize, and know how to fix, please do so and open a pull request. If you need assistance, feel free to open an issue.