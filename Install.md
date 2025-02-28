### One-Liner
```sh
sudo apt update && sudo apt install libusb-1.0-0-dev libudev-dev -y && curl https://raw.githubusercontent.com/rikka-chunibyo/HIDPi/refs/heads/master/code/HIDPi_Setup.py -o HIDPi_Setup.py && sudo python3 HIDPi_Setup.py
```
It will reboot itself, and that's all! Take a look at [[Usage]] for an example on how to use HIDPi

### Casual
```sh
sudo apt update
sudo apt install libusb-1.0-0-dev libudev-dev -y
curl https://raw.githubusercontent.com/rikka-chunibyo/HIDPi/refs/heads/master/code/HIDPi_Setup.py -o HIDPi_Setup.py
sudo python3 HIDPi_Setup.py
```
It will reboot itself, and that's all! Take a look at [[Usage]] for an example on how to use HIDPi

### Troubleshooting and Customizing the Install
If the install fails for whatever reason you can try installing it by following the AI-generated guide [HIDPi_Setup.md](markdowns/HIDPi_Setup.md).

If you want to edit the reported device details, just edit these using nano before running the script. If using the tutorial you can easily change them before copying the commands.
https://github.com/rikka-chunibyo/HIDPi/blob/5d8923c2a563fd5d4f914b0e31c02b067eabf2c9/code/HIDPi_Setup.py#L75-L77

If `/dev/hidg0` doesn't exist, make sure to check under different numbers. If it still doesn't exist, more likely than not, something went wrong with the service, check the logs with this
```sh
journalctl -xeu HIDPi
```
It should look something like this
```
Feb 28 02:10:30 rikka python3[1914]: Creating systemd service...
Feb 28 02:10:30 rikka python3[1914]: HIDPi service installed. It will run on next boot.
Feb 28 02:10:30 rikka python3[1914]: Config already modified.
Feb 28 02:10:30 rikka python3[1914]: Setting up HID gadget...
Feb 28 02:10:30 rikka python3[1914]: Error: /bin/sh: 1: echo: echo: I/O error
Feb 28 02:10:30 rikka python3[1914]: Error: /bin/sh: 1: echo: echo: I/O error
Feb 28 02:10:30 rikka python3[1914]: Error: /bin/sh: 1: echo: echo: I/O error
Feb 28 02:10:30 rikka python3[1914]: Error: cat: write error: Device or resource busy
Feb 28 02:10:30 rikka python3[1914]: Error: ln: failed to create symbolic link '/sys/kernel/config/usb_gadget/hid_g>
Feb 28 02:10:30 rikka python3[1914]: Error: ls: write error: Device or resource busy
Feb 28 02:10:30 rikka python3[1914]: Creating udev rule for hidg...
Feb 28 02:10:30 rikka python3[1914]: Udev rules reloaded.
Feb 28 02:10:30 rikka python3[1914]: HIDPi Initialized
Feb 28 02:10:30 rikka systemd[1]: HIDPi.service: Deactivated successfully.
░░ Subject: Unit succeeded
░░ Defined-By: systemd
░░ Support: https://www.debian.org/support
░░
░░ The unit HIDPi.service has successfully entered the 'dead' state.
```
It's okay to have those errors, if anything more than that fails, and you don't know how to resolve it, create an issue with the logs. It's okay to have what is shown faling in my log to fail, I just didn't make it stop trying those on reboot, which could have some benifits like fixing itself if something corrupts or gets deleted ¯\\\_(ツ)\_/¯ All it's doing is rerunning the installer via a service on startup.